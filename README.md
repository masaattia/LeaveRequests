# LeaveRequests - UiPath REFramework (VB.NET, Windows)

Processes Delta Trading leave requests, one request per transaction.

- `Framework/GetTransactionData.xaml` - reads `Data/Input/LeaveRequests.xlsx` once, returns Nothing after the last row.
- `DecideRequest.xaml` - decision rules (arguments only).
- `Framework/Process.xaml` - invokes DecideRequest and records the result before the next request.
- `SendSummaryEmail.xaml` - one summary email per successful run.
- `Data/Config.json` - paths, email settings, retry limits. The password is in the Orchestrator credential asset `LeaveRobot_Email`.

Before running: create the asset and set `ManagerEmail` in `Data/Config.json`.

Based on the UiPath REFramework template (see LICENSE).
