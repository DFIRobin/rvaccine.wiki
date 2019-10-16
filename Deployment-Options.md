## Generate a list of all computers in Active Directory

`Get-ADComputer -Filter * | select Name > computers.txt`

## Modify the registry of the other hosts in your AD remotely

`ForEach ($system in Get-Content "computers.txt")`

`{`

`Invoke-Command { reg add "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Image File Execution Options\malware.exe"`
 `/V Debugger /t REG_SZ /d "C:\folder\rvaccine.exe" } -ComputerName $system`

`}`

