---
title: "How to deploy Claude Desktop Enterprise using Intune"
date: 2026-12-29
categories:
  - Intune
tags:
  - Intune
  - Claude
  - Claude Desktop
  - Win32 Apps
  - PowerShell
  - ADMX
---

More and more of my customers are asking for Claude Desktop on their managed devices. If you leave users to it, they will happily install it themselves, and you end up with a mix of versions, no policies and Cowork not working on half of them. In this blog post we will go through how to deploy it properly with Intune.

![Thumbnail](/assets/images/2026-12-29-HowTo-InstallClaudeEnterprise/Thumbnail.png?raw=true "How to deploy Claude Desktop Enterprise using Intune")

My approach follows [Anthropic's own deployment guide](https://support.claude.com/en/articles/12622703-deploy-claude-desktop-for-windows), and consists of 3 parts:

1. Enable the Virtual Machine Platform feature, which Claude Cowork depends on
2. Deploy Claude Desktop itself as a Win32 app
3. Manage the Claude policies natively in Intune, using ADMX templates

You can find all the scripts I use in [my GitHub repository](https://github.com/thisisevilevil/IntunePublic/tree/main/Packages/Claude%20Desktop%20Enterprise):

![GitHub](/assets/images/2026-12-29-HowTo-InstallClaudeEnterprise/RootFolder-Github.png?raw=true "Claude Desktop Enterprise folder in my GitHub repository")

## Step 1: Enable the Virtual Machine Platform

Cowork runs its local sessions inside a virtual machine on the device, so it needs the Windows feature "Virtual Machine Platform" (VMP). Claude Desktop will install without it, but **Cowork will not work correctly until the feature is enabled and the device has been rebooted**.

>Cowork also needs nested virtualization if the device is a virtual machine itself. Keep that in mind for VDI environments, as local Cowork sessions aren't supported without it.
{: .notice--info}

### Create the package

Create a PowerShell script called `Install-VirtualMachinePlatform.ps1` with the following line:

```powershell
Enable-WindowsOptionalFeature -Online -FeatureName VirtualMachinePlatform -All -NoRestart
```

Make sure to include the `-NoRestart` switch. We want Intune to handle the reboot, not the script.

Package the script with the [Microsoft Win32 Content Prep Tool](https://github.com/microsoft/Microsoft-Win32-Content-Prep-Tool), and create a new Win32 app in Intune with these settings:

**Install command:**

```text
%SystemRoot%\Sysnative\WindowsPowerShell\v1.0\powershell.exe -ExecutionPolicy Bypass -NoProfile -File .\Install-VirtualMachinePlatform.ps1
```

**Uninstall command:**

```text
%SystemRoot%\Sysnative\WindowsPowerShell\v1.0\powershell.exe -ExecutionPolicy Bypass -NoProfile -Command "Disable-WindowsOptionalFeature -Online -FeatureName VirtualMachinePlatform -NoRestart"
```

**Install behavior:** System

**Device restart behavior:** Intune will force a mandatory device restart

The `Sysnative` path makes sure the script runs in 64-bit PowerShell. The Intune Management Extension is a 32-bit process, and enabling Windows features from 32-bit PowerShell on a 64-bit device might cause DISM to not behave correctly, based on previous observations.

![VMP](/assets/images/2026-12-29-HowTo-InstallClaudeEnterprise/VMP-Win32App-1.png?raw=true "Virtual Machine Platform Win32 app properties")

The mandatory restart is what makes sure users are nudged to reboot, so the feature actually takes effect:

![VMP](/assets/images/2026-12-29-HowTo-InstallClaudeEnterprise/VMP-Win32App-0.png?raw=true "Device restart behavior")

### Detection rule

Select "Use a custom detection script" and upload my detection script: [Detect-VMP.ps1](https://github.com/thisisevilevil/IntunePublic/blob/main/Packages/Claude%20Desktop%20Enterprise/Detect-VMP.ps1). Leave both toggles set to "No".

![VMP](/assets/images/2026-12-29-HowTo-InstallClaudeEnterprise/VMP-Win32App-4-Detection.png?raw=true "Custom detection script")

The script also reports the app as installed when the feature is enabled but still waiting for a reboot. Otherwise Intune would report the installation as failed until the user gets around to rebooting.

### Enable the restart grace period

This is the important part, so don't skip it. When you assign the app, make sure **Restart grace period** is set to **Enabled**:

![VMP](/assets/images/2026-12-29-HowTo-InstallClaudeEnterprise/VMP-Win32App-2.png?raw=true "Restart grace period on the assignment")

>If the package has a mandatory restart and the grace period is disabled, the device can restart without any warning. Your users will not be happy, and they will know where to find you.
{: .notice--warning}

By default, users get 1440 minutes (24 hours) before the device restarts, with a countdown for the last 15 minutes. They can also snooze the notification for 240 minutes at a time. I also recommend setting **End user notifications** to "Show toast notifications for computer restarts", so users don't get a toast for the installation itself, only for the restart.

Consider raising the grace period to whatever suits your environment. In the example below I've set it to 2400 minutes (40 hours), and [the maximum is 2 weeks](https://learn.microsoft.com/en-us/intune/app-management/deployment/win32).

![VMP](/assets/images/2026-12-29-HowTo-InstallClaudeEnterprise/VMP-Win32App-3.png?raw=true "Restart grace period settings")

## Step 2: Deploy Claude Desktop

### Get the installation script

Grab `Install-Claude.ps1` from [my GitHub](https://github.com/thisisevilevil/IntunePublic/tree/main/Packages/Claude%20Desktop%20Enterprise/Claude). If you want a desktop shortcut as well, download `Claude.lnk` from the same folder.

![Claude](/assets/images/2026-12-29-HowTo-InstallClaudeEnterprise/Install-Claude-1.png?raw=true "Installation script and shortcut")

Besides installing Claude for all users on the device, the script does 2 things. Remove whatever you don't need:

1. **Cleans up versions of Claude that users have installed themselves.** At one of my customers, users who had already installed the .exe version ran into a few snags when we rolled out the MSIX version in the summer of 2026.
2. **Copies the Claude shortcut to the public desktop**, so it shows up for all users. If you leave this out, users can still find Claude in the Start menu.

### Download the MSIX

Head on over to [Anthropic's deployment page](https://support.claude.com/en/articles/12622703-deploy-claude-desktop-for-windows) and download the x64 version of the MSIX:

![Claude](/assets/images/2026-12-29-HowTo-InstallClaudeEnterprise/Install-Claude-0.png?raw=true "Download the Claude MSIX")

Save it as `Claude.msix` in the same folder as the script, as that's the file name the script is looking for.

**Why not let the script download it during installation?** You can, and it saves you from maintaining the package. But at the time of writing the MSIX is around 300 MB, and if every device downloads it straight from the internet, you bypass your Delivery Optimization policies. For most environments, you will want the MSIX inside the package to save precious bandwidth.

>Anthropic also provides [their own Intune scripts](https://downloads.claude.ai/releases/enterprise/intune/Claude-Intune-README.md), which can do either. They are worth a look if you don't need the extras in my script.
{: .notice--info}

### Create the Win32 app

Your folder should now look like this:

```text
Claude
├── Claude.lnk
├── Claude.msix
└── Install-Claude.ps1
```

Package it with the Win32 Content Prep Tool, with `Install-Claude.ps1` as the setup file, and create the app in Intune:

**Install command:**

```text
PowerShell.exe -ExecutionPolicy Bypass -File Install-Claude.ps1 -Install
```

**Uninstall command:**

```text
PowerShell.exe -ExecutionPolicy Bypass -File Install-Claude.ps1 -Uninstall
```

**Install behavior:** System

**Device restart behavior:** Determine behavior based on return codes

**Requirements:** x64 only, and Windows 10 2004 or later

![Claude](/assets/images/2026-12-29-HowTo-InstallClaudeEnterprise/Install-Claude-3.png?raw=true "Claude Desktop Enterprise Win32 app properties")

### Add a dependency on the Virtual Machine Platform app

On the "Dependencies" tab, click "Add" and select the Virtual Machine Platform app you created in step 1. Leave **Automatically install** set to **Yes**. That way, Intune makes sure the feature is enabled on the device before it installs Claude, and nobody ends up with a Claude installation where Cowork doesn't work.

![Claude](/assets/images/2026-12-29-HowTo-InstallClaudeEnterprise/Install-Claude-2.png?raw=true "Dependency on the Virtual Machine Platform app")

>Intune installs a dependency even if the app isn't assigned to the user or device. But the restart grace period is configured on the **assignment**, so still assign the Virtual Machine Platform app to the same group as Claude, with the grace period enabled. Otherwise you risk the abrupt reboot we just avoided in step 1.
{: .notice--warning}

### Detection rule

Use a custom detection script again, this time [Detect-ClaudeDesktopVersion.ps1](https://github.com/thisisevilevil/IntunePublic/blob/main/Packages/Claude%20Desktop%20Enterprise/Detect-ClaudeDesktopVersion.ps1). Before you upload it, change the version at the top, so it matches the MSIX you're deploying:

```powershell
$MinVersion = [version]'20.3155.2.0'      # Set to the version of the MSIX in your Intune package
```

Not sure which version you downloaded? Double-click the MSIX, and the version is shown in the installer window. Just don't click install.

Claude updates itself, so the script checks for "this version or newer". I recommend updating the package and the detection script about once a month, so new devices don't start out with an old version. You can automate this, but we'll do it manually here to keep it simple.

### What about ARM devices?

If you have ARM devices in your estate, I recommend creating a separate app with the arm64 version of the MSIX, and setting the requirement to ARM64. You could combine both into one package and let the script pick the right one, but then every device has to download both, and the package is roughly twice the size.

## Step 3: Manage Claude policies with ADMX

You could set the Claude policies with registry keys in a script, but you don't want to repackage an app or maintain a pile of remediations every time you change a policy. Luckily, you can export an official ADMX template directly from Claude Desktop, and import it into Intune.

### Get the ADMX template

On a device with Claude Desktop installed, click the menu (☰) in the top left corner, and go to **Help → Troubleshooting → Enable Developer Mode**:

![Claude](/assets/images/2026-12-29-HowTo-InstallClaudeEnterprise/Claude-GenerateADMX-0.png?raw=true "Enable Developer Mode")

You now have a "Developer" menu. Go to **Developer → Export Configuration Template...**:

![Claude](/assets/images/2026-12-29-HowTo-InstallClaudeEnterprise/Claude-GenerateADMX-1-redacted.png?raw=true "Export Configuration Template")

Select **Group Policy template (ADMX)** as the format, and click "Export template":

![Claude](/assets/images/2026-12-29-HowTo-InstallClaudeEnterprise/Claude-GenerateADMX-2.png?raw=true "Export the ADMX template")

If you use Claude through Anthropic, and not through your own provider such as Amazon Bedrock, you can untick "Third-party inference". That leaves you with a shorter list of settings to go through in Intune.

You now have a `Claude-ADMX.zip` file, containing `Claude.admx` and `en-US\Claude.adml`. Extract it before you continue. You can read more about the export in [Anthropic's documentation](https://claude.com/docs/third-party/claude-desktop/mdm).

>**Don't want to export it yourself?** For your convenience, I've also uploaded the ADMX templates to [my GitHub](https://github.com/thisisevilevil/IntunePublic/tree/main/Packages/Claude%20Desktop%20Enterprise/ADMX%20Templates). Mine are exported from Claude Desktop 20.3155.2 and include the third-party settings. **The templates can be updated regularly**, so export a fresh copy if you're missing a setting.
{: .notice--info}

### Import it into Intune

Go to Intune -> Devices -> Configuration, click the "Import ADMX" tab and then "Import":

![Claude](/assets/images/2026-12-29-HowTo-InstallClaudeEnterprise/Claude-ImportADMX-Intune-0.png?raw=true "Import ADMX in Intune")

Select `Claude.admx` as the ADMX file, and `Claude.adml` from the en-US folder as the ADML file. Then hit next and create.

![Claude](/assets/images/2026-12-29-HowTo-InstallClaudeEnterprise/Claude-ImportADMX-Intune-1.png?raw=true "Select the Claude ADMX and ADML files")

>**The upload can take 30-60 seconds to finish.** The status doesn't update on its own, so hit "Refresh" until it changes from "Upload in progress" to "Available".
{: .notice--info}

![Claude](/assets/images/2026-12-29-HowTo-InstallClaudeEnterprise/Claude-ImportADMX-Intune-2.png?raw=true "Claude ADMX upload in progress")

### Create the policy

Once the template shows as "Available", go to Configuration -> Policies -> Create -> New policy. Select "Windows 10 and later" as platform, "Templates" as profile type and then "Imported Administrative templates":

![Claude](/assets/images/2026-12-29-HowTo-InstallClaudeEnterprise/Claude-ImportADMX-Intune-3.png?raw=true "Create a profile - Imported Administrative templates")

You will find all the settings under Computer Configuration -> **Claude Desktop**:

![Claude](/assets/images/2026-12-29-HowTo-InstallClaudeEnterprise/Claude-ImportADMX-Intune-4.png?raw=true "Claude Desktop settings in Intune")

Configure the settings you need, and assign the policy to your devices.

>Some of the settings are for running Claude through a third-party provider, and can switch the app over to that mode. Read the help text on each setting before you configure it.
{: .notice--warning}

These are some of the policies I recommend going through with your security team:

| Setting in Intune | Policy key | What it controls |
| --- | --- | --- |
| Block auto-updates | `disableAutoUpdates` | Whether Claude updates itself. Leave it not configured, unless you want to push every new version from Intune |
| Allow desktop extensions | `isDesktopExtensionEnabled` | Desktop extensions |
| Show extension directory | `isDesktopExtensionDirectoryEnabled` | Access to the extension directory |
| Allow local MCP servers | `isLocalDevMcpEnabled` | Local MCP servers |
| Allow Code | `isClaudeCodeForDesktopEnabled` | Claude Code in the desktop app |
| Secure VM features | `secureVmFeaturesEnabled` | Cowork tasks running on the device |

Check [Anthropic's documentation](https://support.claude.com/en/articles/12622667-enterprise-configuration-for-claude-desktop) for all the available policies.

>Policies in HKLM win over the matching settings in your Claude Organization settings, **even when they are less strict**. If you've blocked desktop extensions in the Claude admin portal, but allow them in your Intune policy, they are allowed on that device. Only set what you need.
{: .notice--warning}

A few things to be aware of:

* **Stick to Computer Configuration.** As soon as there is a single value in HKLM, Claude ignores everything in HKCU.
* **Setting any policy locks the device to the Stable release channel.** Users can no longer switch to Latest themselves.

### Updating the ADMX templates later

>**Imported ADMX templates in Intune have a known limitation: you can't update them in place.** You have to delete every policy that uses the template, before you can delete the template itself.
{: .notice--warning}

When you need a newer version of the template, the process looks like this:

1. Write down the settings and assignments in your existing Claude policies. You will need them in step 5.
2. Delete **all** policies that reference the Claude ADMX template.
3. Delete the existing Claude ADMX template under "Import ADMX".
4. Import the updated ADMX and ADML files, and wait for the status to show "Available".
5. Recreate your policies and assign them again.

Your Claude policies can be removed from devices that check in while you're doing this, so plan it accordingly. And only do it when you actually need one of the new settings. [Microsoft has documented the process here](https://learn.microsoft.com/en-us/mem/intune/configuration/administrative-templates-import-custom).

## Verify the deployment

On a test device, run the following from an elevated PowerShell prompt:

```powershell
# Should return "Enabled". "EnablePending" means the device still needs a reboot
(Get-WindowsOptionalFeature -Online -FeatureName VirtualMachinePlatform).State

# The installed version of Claude
Get-AppxPackage -Name Claude -AllUsers | Select-Object Name, Version

# The policies that have been applied
Get-ItemProperty -Path "HKLM:\SOFTWARE\Policies\Claude"
```

If a user is signed in while Claude is being installed, they might have to sign out and back in before it shows up.

If Cowork complains about missing HCS services, the Virtual Machine Platform isn't ready. Check the feature, and use **Restart** rather than shutting down and powering on again. With Fast Startup enabled, a shutdown isn't always enough.

Once you start rolling it out, you can follow the progress on the app's overview page in Intune. This is from one of my customers, with Claude installed on more than 4500 devices:

![Claude](/assets/images/2026-12-29-HowTo-InstallClaudeEnterprise/Install-Claude-LastScreenshot.png?raw=true "Claude Desktop Enterprise device status in Intune")

## Final words

That's it! You now have Claude Desktop deployed, Cowork working, and policies you can manage from Intune. Start with a small pilot group, especially because of the reboot, before you unleash it on everyone.

That's all for now folks, I hope you found this useful. Have a nice day :)
