## Generate a list of all computers in Active Directory

`Get-ADComputer -Filter * | select Name > computers.txt`

## Create a key in the registry of a local romputer
Only usable when you are already authenticated on the host

`ForEach ($servers in Get-Content "computers.txt")`

`{`

`Invoke-Command -ComputerName $servers`
`New-Item -Path "HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Image File Execution Options" -Name ransomware.exe`

`New-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Image File Execution Options\ransomware.exe" -Name Debugger -Value “C:\folder\rvaccine.exe”`

`}`
## Create a key in the registry of the remote computers
`$credential = Get-Credential -Credential DOMAINNAME\Administrator`

`ForEach ($servers in Get-Content "computers.txt")`

`{`

`Invoke-Command -ComputerName $servers -Credential $credential -ScriptBlock`

`New-Item -Path "HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Image File Execution Options" -Name ransomware.exe`

`New-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Image File Execution Options\ransomware.exe" -Name Debugger -Value “C:\folder\rvaccine.exe”`

`}`
