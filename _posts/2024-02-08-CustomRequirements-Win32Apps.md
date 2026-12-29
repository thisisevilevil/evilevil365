---
title: "Custom requirements for Win32 apps using PowerShell"
date: 2024-08-02
last_modified_at: 2026-12-28
categories:
  - Intune
tags:
  - Intune
  - Win32 Apps
  - Requirement Rules
  - PowerShell
---

>**Updated December 2026:** Intune can now target ARM64 devices natively, so you no longer need a script for that. I have also rewritten the two "Update Only" examples. If you are using the old version check from this post, please replace it, as it also returned "1" on devices that didn't have the app installed at all!
{: .notice--success}

It's not uncommon for large companies to have issues with grouping, targeting and filtering when migrating from AD and SCCM to a cloud native setup. The number 1 complaint I usually hear is the lack of filtering options when assigning apps, which is particularly relevant for companies with very large and old SCCM installations, with the strangest collection queries you can imagine. This really sets the premise for an entire blog post about grouping, targeting and filtering.

For now, I will just highlight a simple feature that's been around for a while in Intune for Win32 apps: Requirements. When you create a Win32 app, you can choose requirements like OS version, architecture, disk space, CPU etc. But you can also add your own custom requirement rules. You can choose between File, Registry and Script, and the one I want to highlight is Script.

With some basic PowerShell, you can create any custom filtering you want for your apps. Want to see some examples? Well, glad you asked!

## How does it work?

When you add a custom requirement script to a Win32 app, the script decides whether the app is applicable to the device. If the requirement is not met, the device ends up as "Not applicable", just like we know from [filters](https://learn.microsoft.com/en-us/intune/intune-service/fundamentals/filters). If you navigate to "Device install status", all devices that don't meet the requirement in your script will show "PowerShell script requirement rule is not met."

![Win32Requirement](/assets/images/2024-08-03-Win32app-Requirements/Requirement-NotApplicable.png?raw=true "Win32 App Requirement Example 1")

![Win32Requirement](/assets/images/2024-08-03-Win32app-Requirements/Requirement-NotApplicable-1.png?raw=true "Win32 App Requirement Example 2")

### Check the built-in options first

Before you write a script, check if Intune can already do the job for you:

- **Architecture**: Under "Operating system architecture" on the Requirements tab, you can choose between x86, x64 and ARM64.
- **Filters**: Assignment filters support properties like manufacturer, model, OS version and [CPU architecture](https://learn.microsoft.com/en-us/intune/intune-service/fundamentals/filters-device-properties).

Scripts are great for everything else, e.g. checking for installed apps, specific hardware or settings on the device.

### Constructing a simple but useful requirement script

The script needs to output something that the Intune Management Extension can compare with the value you specify in Intune. If it matches, the requirement is met. If not, the app is "Not applicable". There are a few ways to do this, e.g. outputting a boolean or a specific string. The one I find the simplest is to output a specific integer: 1 if the requirement is met, and nothing if it isn't.

Let's take this example, where we only target Dell devices. You could use a filter for this one, but it's a nice and simple script to start with:

```powershell
if ((Get-CimInstance -ClassName Win32_BIOS).Manufacturer -like '*Dell*') {
    Write-Output "1"
}
```

Save the script as a .ps1 file. On the Requirements tab of your Win32 app, click "Add" under "Configure additional requirement rules" and select "Script" as the requirement type.

![Win32Requirement](/assets/images/2024-08-03-Win32app-Requirements/AddScript.png?raw=true "Add a requirement rule")

Upload your script and choose the following values:

- **Run script as 32-bit process on 64-bit clients**: No
- **Run this script using the logged on credentials**: No
- **Enforce script signature check**: No, unless you sign your scripts
- **Select output data type**: Integer
- **Operator**: Equals
- **Value**: 1

![Win32Requirement](/assets/images/2024-08-03-Win32app-Requirements/Requirement-Construct-1.png?raw=true "Requirement rule settings")

Click OK, review and save, and see your new custom requirement rule at work. That's it, it's that simple! Now it's only your PowerShell skills setting the boundaries for how you want to target your Win32 app.

>Leave "Run script as 32-bit process" set to "No" for the examples in this post. A 32-bit process sees a different part of the registry and reports a different processor architecture, so the scripts could give you the wrong result.
{: .notice--info}

## More examples

Here are a few more examples for inspiration.

### Requirement for a specific processor architecture

You can now do this natively, as mentioned above, but it's still useful if you want to combine it with other checks in the same script. Use `AMD64` for regular 64-bit Intel and AMD devices, and `ARM64` for ARM devices:

```powershell
if ($env:PROCESSOR_ARCHITECTURE -eq 'ARM64') {
    Write-Output "1"
}
```

### Requirement for a specific app installed

Great for "Update Only" apps, where you only want to patch existing installations of an app:

```powershell
$uninstallKeys = 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*',
                 'HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*'

$app = Get-ItemProperty -Path $uninstallKeys -ErrorAction SilentlyContinue |
    Where-Object { $_.DisplayName -eq 'GlobalProtect' }

if ($app) {
    Write-Output "1"
}
```

### Requirement for a specific app, older than a specific version

Same as above, but this one only targets devices where the installed version is older than the version you are deploying. Devices without the app, or with a newer version, are left alone:

```powershell
$uninstallKeys = 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*',
                 'HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*'
$targetVersion = [version]'6.3.0'

$outdated = Get-ItemProperty -Path $uninstallKeys -ErrorAction SilentlyContinue | Where-Object {
    $_.DisplayName -eq 'GlobalProtect' -and
    ($_.DisplayVersion -as [version]) -and
    [version]$_.DisplayVersion -lt $targetVersion
}

if ($outdated) {
    Write-Output "1"
}
```

Remember that the detection rule on the app must look for the new version. If it only checks that the app exists, Intune thinks it's already installed and the update never runs.

>Stay away from `Win32_Product` for checking installed apps - yes, I used it in the first version of this post! It only finds apps installed with an MSI, it's slow, and every query makes Windows [check and potentially repair all installed MSI packages](https://learn.microsoft.com/en-us/troubleshoot/windows-server/admin-development/windows-installer-reconfigured-all-applications). Query the registry instead, like in the examples above.
{: .notice--warning}

A few tips for the registry examples:

- The name must match exactly what is in `DisplayName`. If the name contains a version number, use `-like 'AppName*'` instead of `-eq`.
- Apps installed per user are not in these registry keys. You will find them under `HKCU` instead, and then the script has to run using the logged on credentials.

## That's it for now

Now that you are armed with all of this awesome knowledge, I'm confident you are ready to test all of these things out yourself. So what are you waiting for? :)
