OpenCV + PaddleOCR Automation Test Platform

This is a local automated testing platform. You can configure workflows and test cases via web pages, and form a complete automated testing closed loop with OpenCV template matching, PaddleOCR text recognition, pyautogui mouse & keyboard control and pytest-html test reports.

All test cases are stored locally as YAML files, which is suitable for local automated verification, functional demonstration and small-scale regression testing.

1. Core Functions

- Create, edit, duplicate and delete automated test cases on the web page
- Configure multiple execution steps for each test case
- Support uploading up to 3 reference template images for each step
- For common actions: positioning succeeds once any template image is matched
- For Fail actions: record failure reasons when any template image is matched without interrupting subsequent steps
- Record exceptions and continue execution when common steps are blocked or abnormal
- Automatically execute the preset Exit App Case to restore the environment if a test case fails or gets blocked during batch execution, then proceed with the next case
- Generate standard English HTML test reports via pytest with fixed platform info marked as spark
- Support online preview and one-click download of test reports

1. Operating Environment Requirements

- System: Windows 10 / Windows 11
- Python Version: Python 3.10 or above
- Browsers: Chrome / Microsoft Edge
- Permissions: Normal mouse & keyboard control access, screen screenshot permission
- Network: Accessible to official PaddleOCR model download resources for first-time initialization

This project controls local mouse and keyboard through pyautogui. Please do not manually operate mouse and keyboard during automated execution.

1. Dependency Installation

Enter the project root directory and execute the following commands in sequence:

```
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

If PaddlePaddle installation fails or runs slowly, install it separately according to your local Python version and CPU/GPU environment by referring to official PaddlePaddle installation documents.

1. Service Startup

Run commands in the activated virtual environment:

```
.\.venv\Scripts\Activate.ps1
python -m uvicorn main:app --reload --host 127.0.0.1 --port 8000
```

Open the browser and visit the address below:

```
http://127.0.0.1:8000
```

Common Access Pages

- Homepage: [http://127.0.0.1:8000](http://127.0.0.1:8000/) — Create and edit test cases
- Case List Page: <http://127.0.0.1:8000/cases> — Manage and run test cases in batches
- Test Report Page: /report/{report_name} — Auto-generated report access link after test execution

1. Project Directory Structure

   automation/ case_store.py Read, write, verify and configure local test cases runner.py Core execution logic: OpenCV matching, OCR recognition, input control

   templates/ index.html Test case creation & editing frontend page cases.html Test case management list page report.html Test report display page

   static/ app.js Interactive logic for case editing page cases.js Case management, duplication, deletion and batch running logic styles.css Global page style file

   test_cases/ Local storage directory for YAML test case files uploaded_templates/ Storage directory for uploaded template reference images reports/ Output directory for pytest HTML test reports tests/ Pytest core runtime entry directory automation_config.yaml Global configuration file for fixed Exit App Case

2. Create New Test Cases

Access the homepage: [http://127.0.0.1:8000](http://127.0.0.1:8000/)

Fill in basic case information:

- Test Case Name: Custom name for the test case
- Test Case Category: Classify by business modules, functional modules or regression scope
- Description: Optional remark information

Click Add Step to add new execution steps.

Built-in step adjustment functions:

- Add Above: Insert a new step above the current one
- Add Below: Insert a new step below the current one
- Move Up: Move current step upward
- Move Down: Move current step downward
- Delete: Delete the current step

Click Save Case to save configurations. The system will automatically generate or update corresponding YAML files under the test_cases folder.

1. Step Configuration Field Specification

7.1 Step Name

Custom step name for easy viewing and error location in test reports.

7.2 Supported Actions

- Click: Single left mouse click
- Double Click: Double left mouse click
- Right Click: Right mouse click
- Hold On: Long press mouse operation
- Swipe Up: Scroll upward
- Swipe Down: Scroll downward
- Scroll: Custom mouse wheel scrolling
- Input Text: Simulate keyboard text input
- Fail: Exception page judgment rule

7.3 Template Reference Images

Each step supports uploading up to 3 reference screenshots.

- Matching rule: Any successful match among all uploaded images equals positioning success
- Compatible with old single-image configuration field template_path
- Delete unnecessary images via the delete button on thumbnail previews

Optimization Suggestions:

Capture stable and fixed UI areas instead of dynamic text, real-time time, animation or flashing elements. Upload multiple images with slight style differences to improve matching success rate.

7.4 OpenCV Threshold

Confidence threshold for OpenCV template matching

- Default recommended value: 0.8
- Raise to 0.85~0.9 to avoid false matching
- Lower to 0.7~0.78 if matching fails frequently
- Execution rule: The case will be marked failed in pytest reports if the actual matching score is lower than the set threshold

7.5 Wait Time (seconds)

Fixed waiting duration after the current action is executed, default value is 0.

7.6 Hold On Duration (seconds)

Only visible for Hold On action, set the mouse long-press duration in seconds.

7.7 Scroll Parameter Settings

- Swipe Up / Swipe Down: Adjust Mouse Wheel Amount to control scrolling distance
- Scroll: Customize positive/negative values to set arbitrary scrolling direction and distance

7.8 Input Text Content

Fill in the text content to be entered. The system will first locate and click the target input box via template matching, then automatically input the preset content.

7.9 Enable PaddleOCR Check

Exclusive function for Input Text action.

Fill in expected target text after enabling. The platform will identify screen content via PaddleOCR after input operation. The step will be marked failed if target text is not detected, without blocking subsequent processes.

7.10 Custom Error Message

Custom failure prompt text for each step.

Mainly used for Fail action: The preset error message will be displayed in test reports once abnormal UI is matched.

1. Detailed Action Execution Rules
2. Click / Double Click / Right Click: Locate the center point of the matched template image and execute corresponding mouse operations
3. Hold On: Move mouse to target position, keep pressing for specified time then release
4. Swipe Up / Swipe Down: Click the target area first then perform directional mouse wheel scrolling
5. Scroll: Directly execute custom mouse wheel scrolling without fixed positioning
6. Input Text: Auto-click input box + simulate text input, support post-input OCR verification
7. Fail Judgment: Mark step failure when specified abnormal interface appears; pass the step if no matched abnormal interface is detected; mark the whole case as failed in the final report once any Fail rule is triggered
8. Test Case Management

Access case list page: <http://127.0.0.1:8000/cases>

- Search: Filter cases by name or category
- New Test Case: Quick create blank test case
- Edit: Modify existing case configurations
- Copy: Duplicate the whole workflow to generate a new case
- Delete: Permanently delete useless test cases
- Run Selected Cases: Batch execute checked cases
- Run All: Execute all valid common test cases
- Exit App Case: Preset global environment reset case

1. Exit App Case Mechanism

This mechanism is used for automatic environment recovery after test case exceptions in batch execution.

Usage Steps

1. Create an independent test case dedicated to closing apps or restoring initial status
2. Select the preset recovery case in the Exit App Case dropdown box on the case list page
3. Click Set Exit App Case to confirm the binding

Execution Rules

- Exit App Case will not be involved in ordinary full-volume test execution
- It cannot be selected and executed as a common business test case
- The system will automatically run the recovery case first once any business case fails or blocks, then continue remaining tests
- Original failed cases will still be recorded as failed in final reports
- The report will record recovery failure logs if the Exit App Case itself runs abnormally

1. Test Execution Methods

Web One-Click Execution (Recommended)

1. Check target test cases on the case list page
2. Click Run Selected Cases or Run All to start tests
3. Avoid any manual mouse and keyboard operation during running
4. Click Open English Test Report Page to view results after execution completes

Command Line Execution

Run all test cases:

```
python -m pytest tests --html reports/report.html --self-contained-html
```

Run specified single or multiple cases:

```
python -m pytest tests --case-paths test_cases/example.yaml --html reports/report.html --self-contained-html
```

Specify exclusive recovery case via command line:

```
python -m pytest tests --case-paths test_cases/case_a.yaml,test_cases/case_b.yaml --recovery-case-path test_cases/exit_app.yaml --html reports/report.html --self-contained-html
```

1. Test Report Specification

- All generated reports are standard English pytest HTML documents
- Fixed platform identification field: spark
- Support online preview, local download and quick return to test management page

Common Failure Reasons in Reports

- Case name + fail: Template matching confidence is lower than configured threshold
- Step N: Custom Error Message: Fail rule triggered and custom error content recorded
- Step N blocked and failed: Abnormal runtime error or execution timeout occurred

1. Project Data Migration to Other Devices
2. Copy all project source code files, exclude folders: .venv, **pycache**, .pytest_cache
3. Retain core data folders: test_cases (test cases), uploaded_templates (template images)
4. Copy automation_config.yaml to keep original Exit App Case settings
5. Old historical reports under reports can be discarded and regenerated on new devices
6. Recreate virtual environment and reinstall dependencies on the new device
7. Start service with the same startup command
8. Common Troubleshooting

14.1 Failed to open web pages

Check whether the uvicorn service is started normally and confirm the access address is 127.0.0.1:8000

14.2 Front-end modification does not take effect

Browser static resource cache problem, press Ctrl + F5 for forced refresh or restart the browser

14.3 Template image matching failure

- Use fixed and stable UI screenshots as templates
- Properly lower the OpenCV matching threshold
- Add multiple reference images of different display states
- Keep consistent system and browser scaling ratio during screenshot capture and test execution
- Ensure the target window is fully visible without being blocked

14.4 Invalid scrolling operation

- Confirm the scrolling area gains mouse focus first
- Add target positioning template images before scrolling steps
- Increase the scroll distance parameter appropriately
- Replace with other custom actions if the page only supports drag scrolling instead of mouse wheel

14.5 Slow first startup of PaddleOCR

The system will automatically download core model files for the first run, which is normal. The recognition speed will be greatly improved in subsequent executions.

14.6 Emergency stop automated tasks

The built-in pyautogui safety lock is enabled. Quickly move the mouse to the top-left corner of the screen to force terminate all automated operations.

1. Important Notes

- Do not manually control mouse and keyboard during automated testing
- Test execution depends on real-time screen display status; ensure target programs are fully displayed
- System scaling, browser scaling and template image quality will directly affect matching accuracy
- Do not arbitrarily delete folders storing core data: test_cases and uploaded_templates
- Clean up redundant historical reports in the reports folder regularly
- All newly added steps have default values of 0 for waiting time, pressing duration and scrolling parameters

## Connector-suite response validation

By default, connector-suite responses are validated with the earlier local
approach: hard-fail phrase checks + heuristic review of Qira's reply. OCR
screenshots remain as evidence.

```powershell
# Default: heuristic validation (no API key required)
python -m scripts.run_connector_suites
```

The suite runner now:
- exits non-zero if any connector fails to connect or any judged case FAILs
- auto-merges per-connector runs into one shareable consolidated report
  (`results/Workato_Full_Connector_Suite_<timestamp>/consolidated/...`)
- use `--no-merge` to skip the auto-merge step

Optional LLM validation:

```powershell
# Preferred for ambiguous replies: same Cursor key as qira-os-ui-jab
# pip install -r requirements-judge.txt
# copy .env.example -> .env and set CURSOR_API_KEY=...
$env:RESPONSE_JUDGE = "cursor"
.\.venv\Scripts\python.exe -m scripts.run_connector_suites

# Or Gemini CLI (no Cursor key): reuse ~/.gemini auth
# $env:RESPONSE_JUDGE = "gemini-cli"
# Or Gemini HTTP API / OpenAI:
# $env:RESPONSE_JUDGE = "gemini"   # needs GEMINI_API_KEY
# $env:RESPONSE_JUDGE = "openai"   # needs OPENAI_API_KEY
```

Cursor/Gemini run **only on ambiguous cases** (`meta.ambiguous` /
`response_judge: llm` — e.g. AW/PX/GL/EX). Other cases stay heuristic-only.
`RESPONSE_JUDGE` picks the backend for those cases (`cursor` when
`CURSOR_API_KEY` is set). Cursor knobs: `CURSOR_API_KEY`, `CURSOR_JUDGE_MODEL`,
`CURSOR_JUDGE_TIMEOUT`, `CURSOR_JUDGE_MAX_RETRIES`. Gemini CLI knobs:
`GEMINI_CLI`, `GEMINI_CLI_MODEL` / `GEMINI_MODEL`, `GEMINI_CLI_TIMEOUT`,
`GEMINI_HOME`.

## Daily Qira sanity

Linear Sanity Case book (Ask bar + CN-01 connect + Taboola Catch Me Up), four
layers (UI map, MCP tools, heuristic/LLM reply, Helios/qira_logs timeline).
Missing MCP sessions are BLOCKED, not FAIL. Runbook: `docs/DAILY_SANITY.md`.

```powershell
$env:QIRA_DEBUG_CHAT_IO = "1"
python -m scripts.run_daily_sanity
# Weekday 07:30 interactive task:
# powershell -ExecutionPolicy Bypass -File .\scripts\register_daily_sanity_task.ps1
-\\\\jhwefrhjwerjhwerjhweuuuwej
wsehrwiuerwe
weuhrweuir\\\\\
```
