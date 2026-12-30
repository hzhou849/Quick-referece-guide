# Windows Notes

1. [Initial Setup](#initial-setup)
  - [Create Local Only Account](#create-local-only-account)
* [Powershell help](#powershell-help)
    - [Allow script execution](#allow-script-execution)
    - [Aliases](#aliases)

2. [Wake Sleep](#wake-sleep)


## Initial Setup

### Create Local Only Account
To create a local account during Windows 11 setup, open the Command Prompt during Out-of-Box Experience (OOBE) by pressing Shift + F10 (or Shift + Fn + F10 on some laptops) and running start ms-cxh:localonly.

Method 1: Local Account Command (ms-cxh:localonly)

1. Proceed through the initial language, region, and keyboard prompts until you reach the network or Microsoft account sign-in screen.
2. Press Shift + F10 to open Command Prompt.
3. Type start ms-cxh:localonly and press Enter.
4. Enter a username and an optional password (if you set a password, fill out the security questions).
5. Select your privacy settings and finis


## Powershell help

## Allow Script Execution
Whether in an ssh session or local powershell session, if you have trouble running .ps1 scripts
you may have to enable permissions first with:
* I think this is a one-time activation
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

## Aliases
To create alias run:
```powershell
edit $PROFILE
```
Example of alias:
```powershell
Set-PSReadlineOption -BellStyle None
function goto-python { Set-Location "C:\Development\python" }
# function goto-proj { Set-Location "C:\Development\python\tb_server_project\mdt_csr_generator" }
# function goto-proj { Set-Location "C:\Development\python\tb_server_project\tb_server_tester_v3_mdt" }
function goto-proj { Set-Location "C:\Development\python\AI_project\test_script_excel_converter" }
function goto-dev-git { Set-Location "C:\Development\ENG_SERVICES\" }
```

## 2. Wake Sleep 
Open a termianl with admin privileges

i. basic commands
```powershell
powercfg /lastwake
powercfg /devicequery wake_armed
```
* Find the item in the list that is armed
```powershell
powercfg /devicedisablewake "MediaTek Wi-Fi 7 MT7927 Wireless LAN Card"
```
