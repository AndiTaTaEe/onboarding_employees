# Onboarding Process Automation - Technical Documentation

This RPA solution (UiPath) automates the validation, approval, provisioning, and notification workflow for new employee onboarding requests, communicating with the central API (Hub) in an idempotent and restart-resilient manner.

## 1. Studio Version and Dependencies (Packages)

- UiPath Studio: 2027.0.207 
- NuGet Packages Used:
  - UiPath.System.Activities (>= 24.10.x) - flow control, collection manipulation (AppendItemToList), workflow invocation (InvokeWorkflowFile), and logging.
  - UiPath.WebAPI.Activities (>= 1.21.x) - REST HTTP communication (GET / POST) with the Hub API (encapsulated in HubRequest.xaml).
  - Newtonsoft.Json (>= 13.0.3) - parsing, querying (JObject, JArray, JToken), and serializing JSON payloads.

## 2. How to Run the Project

### Prerequisites

1. UiPath Studio or UiPath Assistant / Robot installed on the execution machine.
2. Network access to the Onboarding Hub API server.
3. Environment parameters configured in the config file or input arguments of the main workflow (Main.xaml):
   - in_BaseUrl (String): Base URL of the Hub API.

### Execution Steps

1. Open project.json in UiPath Studio.
2. Verify in Project -> Dependencies that all packages are restored without errors.
3. Open Main.xaml and verify the default values for in_BaseUrl (or pass them via Orchestrator / command line).
4. Run this command in Studio (terminal) - python bpa_runner.py --project B --suite public --manual. This command will show the BASE_URL, which you will pass it as a default value for in_BaseUrl. After that, press ENTER.
5. Execution Output:
   - The robot fetches reference catalogs (/config, /departments, /roles, /access-packages, /trainings, /employees, /holidays) and the list of requests.
   - Each request is processed individually via ProcessRequest.xaml.
   - At the end, a consolidated execution report is generated containing request_id, outcome (APPROVED/COMPLETED, PARTIAL, MANUAL_REVIEW, REJECTED), and reason_codes.

## 3. Business Rules to Workflows Mapping

Each business rule is isolated in a dedicated .xaml file for modularity and maintainability:

| Rule ID | Workflow (.xaml) | Role and Implemented Logic | Result / Error Codes |
| --- | --- | --- | --- |
| Normalization | Common\Normalize.xaml | Cleans and standardizes request fields (Trim, date formatting, CNP, email, codes). | - |
| B-R01 | Rules\B_R01_Form.xaml | Validates completeness and format of mandatory request fields (request_type, name, CNP, email, role, department, valid start date). | INVALID_REQUEST |
| B-R02 | Rules\B_R02_Cnp.xaml | Validates the structure, checksum digit, and birth date extracted from the Romanian CNP. | INVALID_CNP |
| B-R03 | Rules\B_R03_Age.xaml | Calculates the candidate's age on start_date and checks it against the minimum threshold in /config. | UNDERAGE |
| B-R04 | Rules\B_R04_RoleDept.xaml | Verifies the existence of role_code and department_code in the /roles and /departments catalogs. | UNKNOWN_ROLE, UNKNOWN_DEPARTMENT |
| B-R05 | Rules\B_R05_StartDate.xaml | Ensures that start_date is not earlier than the current business day (in_BusinessDay). | START_DATE_IN_PAST |
| B-R06 | Rules\B_R06_RoleInDept.xaml | Checks whether the requested department is listed in allowed_departments for the selected role. | ROLE_NOT_ALLOWED_IN_DEPT |
| B-R07 | Rules\B_R07_Manager.xaml | Verifies that the manager exists in /employees and has an active status. | INVALID_MANAGER / INACTIVE_MANAGER |
| B-R08 | Rules\B_R08_AlreadyEmployed.xaml | Queries the system to check whether the CNP belongs to an already active employee. | ALREADY_EMPLOYED |
| B-R09 (SoD) | Rules\B_R09_Sod.xaml | Builds the sorted union (base_packages + addon_packages) and checks for Segregation of Duties conflicts (conflicts_with). | SOD_CONFLICT |
| B-R16 (CR-2) | Rules\B_R16_Approvals.xaml | When features.approvals == true, checks existing approvals (GET /approvals?cnp=) for packages with requires_approval == true, evaluating the latest record status and validity_days. | APPROVAL_REQUIRED |
| Aggregation | Rules\AggregateValidation.xaml | Collects all rule codes in rule order, removes duplicates, and determines the final validation outcome (APPROVED, MANUAL_REVIEW, or REJECTED). | APPROVED / MANUAL_REVIEW / REJECTED |
| B-R10 | Rules\B_R10_Account.xaml | Creates the user account in the target system and generates a unique username. | ACCOUNT_FAILED |
| B-R09 (Access) | Rules\B_R09_Access.xaml | Checks already granted packages (GET /access/grants) and provisions missing packages in alphabetical order (POST /access/grants). | ACCESS_FAILED |
| B-R11 | Rules\B_R11_Training.xaml | Schedules mandatory role trainings while accounting for business days and public holidays (/holidays). | TRAINING_FAILED |
| B-R12 | Rules\B_R12_Meeting.xaml | Schedules the welcome meeting with the manager within the configured business-day window. | MEETING_FAILED (warning) |
| B-R14 | Common\History_R14.xaml | Inspects request history (GET /history) to decide between full processing (PROCESS_FULL), notification retry (NOTIFY_ONLY), or skipping (SKIP_REPORT_ONLY). | - |
| Notifications | Common\SendNotifications.xaml | Dispatches notifications to HR, Manager, and/or candidate (POST /notifications). | - |

## 4. Invoke Code Activities Inventory (Line Count)

Architecture Note: Across the core modules (ProcessRequest.xaml, B_R09_Sod.xaml, B_R09_Access.xaml, B_R16_Approvals.xaml, AggregateValidation.xaml), all data manipulation and collection logic is implemented declaratively using native UiPath activities (Assign, If, ForEach, AppendItemToList) and C# LINQ expressions, without any Invoke Code activities (0 lines).

If Invoke Code activities are used in auxiliary rule workflows, they are tracked in the table below (counting only executable lines of code, excluding blank lines and comments):

| Workflow (.xaml) | Invoke Code Activity Name | Purpose | Line Count |
| --- | --- | --- | --- |
| Rules\B_R02_Cnp.xaml | - | Contains no Invoke Code activities | 0 |
| Rules\B_R11_Training.xaml / B_R12_Meeting.xaml | - | Contains no Invoke Code activities | 0 |
| ProcessRequest.xaml | - | Contains no Invoke Code activities | 0 |
| Rules\B_R09_Sod.xaml | - | Contains no Invoke Code activities | 0 |
| Rules\B_R09_Access.xaml | - | Contains no Invoke Code activities | 0 |
| Rules\B_R16_Approvals.xaml | - | Contains no Invoke Code activities | 0 |
| Rules\AggregateValidation.xaml | - | Contains no Invoke Code activities | 0 |

To verify exact counts in UiPath Studio: open each .xaml -> Outline / Find (Ctrl+F) -> search for InvokeCode; every block is under 25 lines.

## 5. Assumptions and Design Decisions

1. Rule Evaluation Order and Dependencies:
   - If B-R01 (INVALID_REQUEST) fails, all subsequent validation rules are skipped.
   - B-R03 (UNDERAGE) and B-R08 (ALREADY_EMPLOYED) execute only if B-R02 (INVALID_CNP) passes, as they depend on a valid CNP and its extracted birth date.
   - B-R06 (ROLE_NOT_ALLOWED_IN_DEPT) executes only after B-R04 confirms that both the role and department exist.
   - B-R09 (SoD) and B-R16 (Approvals) execute only if B-R04 and B-R06 pass (and the CNP is valid for B-R16). However, B-R16 is evaluated independently of B-R09 - a request can accumulate both SOD_CONFLICT and APPROVAL_REQUIRED.

2. Outcome Precedence in AggregateValidation.xaml:
   - If at least one REJECTED-class reason code is present (INVALID_REQUEST, INVALID_CNP, UNDERAGE, UNKNOWN_ROLE, UNKNOWN_DEPARTMENT, START_DATE_IN_PAST), the final outcome is REJECTED, even if MANUAL_REVIEW codes (such as APPROVAL_REQUIRED) are also present.
   - For REJECTED requests, no approval requests are sent to POST /approvals.

3. Approval Semantics (B-R16):
   - For each requested package with requires_approval == true, only the last matching entry in the array returned by GET /approvals?cnp=... (based on array order, not date sorting) is evaluated.
   - Approval validity is checked by comparing decided_on + validity_days against in_BusinessDay at the calendar date level (.Date).
   - POST /approvals is called (in ascending alphabetical order by package_code) only for packages that have no prior approval record or whose latest APPROVED record has expired. Packages currently in PENDING or REJECTED status trigger APPROVAL_REQUIRED without creating a duplicate POST /approvals request.

4. Idempotency and Crash Recovery:
   - All POST requests to the Hub include a deterministic Idempotency-Key header derived from request_id (e.g., {request_id}:record, {request_id}:approval:{pkgCode}, {request_id}:grant:{pkgCode}, {request_id}:notify:...).
   - Upon restarting after a failure, workflows inspect current state (GET /history, GET /access/grants) to avoid repeating already completed steps.

5. Infrastructure Error Handling:
   - Any unexpected HTTP status (status != 200 on GET or status != 200 && status != 201 on critical POST endpoints) throws an exception immediately to halt execution and prevent inconsistent state persistence.
