## Generate a list of all computers in Active Directory

`Get-ADComputer -Filter * | select Name > computers.txt`

## Create a key in the registry of these computers remotely (Option 1)

`ForEach ($system in Get-Content "computers.txt")`

`{`

`Invoke-Command { reg add "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Image File Execution Options\malware.exe"`
 `/V Debugger /t REG_SZ /d "C:\folder\rvaccine.exe" } -ComputerName $system`

`}`
## Create a key in the registry of these computers remotely (Option 2)
`$credential = Get-Credential -Credential DOMAINNAME\Administrator`

`ForEach ($servers in Get-Content "computers.txt"){`

`Invoke-Command -ComputerName $servers -Credential $credential -ScriptBlock`
`write-output "Working on $servers"`
`New-Item -Path "HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Image File Execution Options" -Name malware.exe`
`New-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Image File Execution Options\malware.exe" -Name Debugger -Value “C:\folder\rvaccine.exe”`
`}`

