## Generate a list of all computers in Active Directory

`Get-ADComputer -Filter * | select Name > computers.txt`

## Create a key in the registry of these computers remotely

`ForEach ($system in Get-Content "computers.txt")`

`{`

`Invoke-Command { reg add "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Image File Execution Options\malware.exe"`
 `/V Debugger /t REG_SZ /d "C:\folder\rvaccine.exe" } -ComputerName $system`

`}`

