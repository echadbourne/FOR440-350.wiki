
`Get-CimInstance Win32_Process -Filter "Name='powershell.exe'" | Select-Object ProcessId, CommandLine | Format-Table -wrap`
- Remove with `Stop-Process -ID [ID] -Force`

Remove a service with `sc delete [ServiceName]`

Task and service hunting - search for "Custom"

Tasks - with no task path

Task Details - `Get-ScheduledTask -TaskName "SystemMaintenanceTask" | Select-Object *`
 - (command).Actions
 - (command).Triggers
 - (command).Principal
 - 2-3am might be a suspicious time

Legitimate Tasks are in \Microsoft\Windows\

Check when a task is created - `Get-ScheduledTask -TaskName "TaskName" | Select-Object Date, Author, TaskName`