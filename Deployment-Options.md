## Generate a list of all computers in Active Directory

`Get-ADComputer -Filter * | select Name > computers.txt`

## Create a key in the registry of the remote computers (Option 1)
## Only usable when you are already authenticated on the remote host

`ForEach ($system in Get-Content "computers.txt")`

`{`

`Invoke-Command { reg add "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Image File Execution Options\ransomware.exe"`
 `/V Debugger /t REG_SZ /d "C:\folder\rvaccine.exe" } -ComputerName $system`

`}`
## Create a key in the registry of the remote computers (Option 2)
`$credential = Get-Credential -Credential DOMAINNAME\Administrator`

`ForEach ($servers in Get-Content "computers.txt")`

`{`

`Invoke-Command -ComputerName $servers -Credential $credential -ScriptBlock`

`New-Item -Path "HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Image File Execution Options" -Name ransomware.exe`

`New-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Image File Execution Options\ransomware.exe" -Name Debugger -Value “C:\folder\rvaccine.exe”`

`}`

