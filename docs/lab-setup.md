# Lab setup

## 1. Wazuh manager (Ubuntu Server)

```bash
curl -sO https://packages.wazuh.com/4.x/wazuh-install.sh
sudo bash ./wazuh-install.sh -a      # all-in-one: manager, indexer, dashboard
```

Copy the rules and validate:

```bash
sudo cp detections/wazuh/local_rules.xml /var/ossec/etc/rules/soc_lab_rules.xml
sudo chown wazuh:wazuh /var/ossec/etc/rules/soc_lab_rules.xml
sudo /var/ossec/bin/wazuh-analysisd -t
sudo systemctl restart wazuh-manager
```

## 2. Windows 11 endpoint

**Sysmon** (run as Administrator):

```powershell
.\Sysmon64.exe -accepteula -i sysmonconfig-export.xml
```

**PowerShell logging** (Group Policy or registry):

```powershell
New-Item -Path "HKLM:\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ScriptBlockLogging" -Force
Set-ItemProperty -Path "HKLM:\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ScriptBlockLogging" -Name EnableScriptBlockLogging -Value 1
New-Item -Path "HKLM:\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ModuleLogging" -Force
Set-ItemProperty -Path "HKLM:\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ModuleLogging" -Name EnableModuleLogging -Value 1
```

**Audit policy** (process creation with command line):

```powershell
auditpol /set /subcategory:"Process Creation" /success:enable
reg add "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System\Audit" /v ProcessCreationIncludeCmdLine_Enabled /t REG_DWORD /d 1 /f
```

**Wazuh agent**: install the MSI pointing at the manager, then add the channels to `C:\Program Files (x86)\ossec-agent\ossec.conf`:

```xml
<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
<localfile>
  <location>Microsoft-Windows-PowerShell/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```

Restart the agent: `Restart-Service -Name wazuh`

## 3. Kali Linux

Serve a harmless test file for the download techniques:

```bash
mkdir -p ~/lab-www && echo "lab test file" > ~/lab-www/test.txt
cd ~/lab-www && python3 -m http.server 8080
```

## 4. Snapshot

Take a clean snapshot of the Windows VM before running simulations, and revert after each session.
