---
title: "Letting users help themselves - without needing local admin rights"
date: 2024-04-06
last_modified_at: 2026-12-28
categories:
  - Intune Configuration Profiles
  - User self-service
tags:
  - Intune
  - Configuration Profiles
  - Self-Service
  - Microsoft 365 Apps
  - Visual Studio
  - Visual Studio Code
---

>**Updated December 2026:** The first version of this post said that the Visual Studio setting below also lets users update Visual Studio Code. That was wrong - it only applies to Visual Studio, which is a different product. I have corrected that section, and added what to do for VS Code instead. I have also added more details about time settings and network settings.
{: .notice--success}

Did you know there are some cool settings in the settings catalog that make things much easier for your end users, and for yourself as an IT admin? There are a few settings you can enable to let users perform actions on their devices that usually require administrator rights. Sounds too good to be true? Well, read on and find out :)

## Office language packs

Instead of spending time on preparing and assigning the Office suite with extra language packs for users in different countries, it's much easier to let end users do it themselves, rather than maintaining language packs and proofing tools in IT. Especially in large multinational orgs, this can be very time-consuming.

You can allow users who are not local administrators to add language packs in Office. This works with Microsoft 365 Apps:

1. Open up Intune and create a new settings catalog policy.
2. Search for "allow users who aren". That should give you 1 search result: "Microsoft Office 2016\Language Preferences\Display Language". Don't worry about the "2016" in the name, it also applies to Microsoft 365 Apps.
3. Select "Allow users who aren't admins to install language accessory packs (User)" and enable the setting.

![OfficeLP](/assets/images/2024-04-06-AllowUsers-WhoArentAdmin/SettingsCatalog-OfficeAppInstall.png?raw=true "Intune Settings Catalog")

Then assign the policy to a group of your choice. Once deployed, users can open Word, Excel, PowerPoint, Outlook or OneNote, go to File > Options > Language and click "Add a Language". They can also tick "Store my authoring languages in the cloud for my account" to make their choice of language follow them to other devices.

Once you have set this up, the ideal choice for most would be to deploy an English version of Office, then create self-help guides to let end users know they can install their own language packs, and voila! You just saved you and your colleagues a bunch of time managing Office installations in your org!

![OfficeLP](/assets/images/2024-04-06-AllowUsers-WhoArentAdmin/InstallLanaugagePack-Word.png?raw=true "Office Language Pack")

## Visual Studio updates

You can allow end users to update their own Visual Studio, even though the installer normally requires admin rights:

1. Create a new settings catalog policy and search for "visual studio".
2. Select "Visual Studio Install and Update Settings" and tick "Allow standard users to execute installer operations".
3. Enable the setting, and then decide how much your users are allowed to do. With "Enabled for all installer operations", they can do everything in the Visual Studio Installer, including adding workloads and installing other Visual Studio products. If you only want them to update and roll back updates, leave that option off.

![VisualStudioUpdate](/assets/images/2024-04-06-AllowUsers-WhoArentAdmin/SettingsCatalog-VisualStudioCodeUpdates.png?raw=true "Visual Studio Updates")

Then assign the policy to a group of your choice. Once deployed, your users can update Visual Studio from the Visual Studio Installer without local admin rights. Visual Studio must already be installed on the device, and the Visual Studio Installer has to be up to date. You can read more in [Microsoft's documentation](https://learn.microsoft.com/en-us/visualstudio/install/configure-policies-for-enterprise-deployments).

### What about Visual Studio Code?

The setting above does nothing for VS Code. Here it all depends on [which installer you use](https://code.visualstudio.com/docs/setup/windows):

- **User setup**: Installs in the user's own profile and doesn't need admin rights, neither for the installation nor for updates. If you want your users to handle updates themselves, this is the one to go for.
- **System setup**: Installs in Program Files, and updates require admin rights. If you use this one, you need to handle the updates from IT, e.g. by deploying new versions with Intune.

## Other honorable mentions

### Let standard users manage network connections

Consider this for developers or other special users. You can find these in the settings catalog as well:

- "Ability to Enable/Disable a LAN connection (User)"
- "Ability to rename LAN connections (User)"
- "Ability to rename LAN connections or remote access connections available to all users (User)"

These don't let users change IP or DNS settings. If you need that and you have a license for Endpoint Privilege Management (EPM), take a look at the new [elevation system settings policy](https://learn.microsoft.com/en-us/intune/epm/manage-system-settings).

### Allow standard users to change the system time

Before you deploy this one, make sure it's really the system time your users need to change, and not the time zone. Standard users are already allowed to change the time zone in Windows by default.

If you do need it, create a custom profile in Intune with these values:

- **OMA-URI**: `./Device/Vendor/MSFT/Policy/Config/UserRights/ChangeSystemTime`
- **Data type**: String
- **Value**: The SIDs for LOCAL SERVICE, Administrators and Users. We are using SIDs instead of names to support Windows devices that don't use English as the base language.

The SIDs must be separated by a special character (0xF000), which is invisible in most browsers and editors. The easiest way to get it right is to let PowerShell build the value and copy it to your clipboard:

```powershell
$sids = '*S-1-5-19', '*S-1-5-32-544', '*S-1-5-32-545'
$sids -join [char]0xF000 | Set-Clipboard
```

Paste it into the value field. It should look something like this, where the separator is shown as a small square:

![TimezoneOmaURI](/assets/images/2024-04-06-AllowUsers-WhoArentAdmin/TimeZone-OMAURI.png?raw=true "System time OMA-URI")

>Only assign this to users who really need it. A wrong system time can cause sign-in problems and makes your event logs unreliable. Also be aware that the policy replaces the existing list of who has this right, so never leave out LOCAL SERVICE or Administrators.
{: .notice--warning}

If someone has removed the default time zone permission in your environment, you can use the exact same value with `./Device/Vendor/MSFT/Policy/Config/UserRights/ChangeTimeZone` to give it back. This requires Windows 11 24H2 or later, or 22H2 with KB5053657 installed.

## When settings are not enough

These settings only cover a few specific scenarios. If your users need admin rights for other things, take a look at EPM, which lets standard users elevate the specific files you allow. I have written a blog post about it here: [Getting started with EPM]({% post_url 2024-04-03-GettingStarted-With-EPM %}).

That's it. I hope you found it useful :)
