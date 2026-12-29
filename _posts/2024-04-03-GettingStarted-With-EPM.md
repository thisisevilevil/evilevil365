---
title: "Getting started with EPM - Endpoint Privilege Management"
date: 2024-04-03
last_modified_at: 2026-12-28
categories:
  - Microsoft Intune Suite
  - Getting Started
tags:
  - Intune Suite
  - Endpoint Privilege Management
  - Local Admin
  - Endpoint Security
---

>**Updated December 2026:** A lot has happened with EPM since I first published this post in April 2024. EPM is now included in Microsoft 365 E5, there are new elevation types ("Elevate as current user" and "Deny"), you can create rules straight from reports, .ps1 files are supported, and standard users can even change their own network settings. The post has been updated to reflect all of this. The screenshots are still from 2024, so the portal will look slightly different on your end, e.g. there are more elevation types to choose from today.
{: .notice--success}

EPM, short for [Endpoint Privilege Management](https://learn.microsoft.com/en-us/intune/epm/overview), is Microsoft's Intune tool to control, audit and manage administrator rights on Windows endpoints (macOS is not supported as of yet). It falls under a category we refer to as a [PAM solution for endpoints](https://www.microsoft.com/en/security/business/security-101/what-is-privileged-access-management-pam#:~:text=Privileged%20access%20management%20(PAM)%20is,privileged%20access%20to%20critical%20resources). Having a PAM solution for your endpoints is absolutely vital to control and audit the use of elevated processes.

Some organizations have chosen to remove local admin rights altogether, but there are times when users need admin rights to do their job, e.g. changing system settings for development purposes, installing apps that aren't in the existing app catalogs, or just general supportability - the list can be endless.

If we don't have a good and secure way to facilitate elevated privileges on behalf of the end user, guess what? They are going to log a ticket with the ServiceDesk, or they are going to resort to shadow IT. That's where a good PAM solution comes in. Not only does it eliminate the need to log a ticket with the ServiceDesk, it also facilitates the elevation without compromising security.

EPM is ever-changing, and we can expect more changes over time as the product matures, so keep checking back on this blog as new features get added, as I will keep this post updated :)

>LAPS is not a PAM solution. From a security perspective, it is highly undesirable to use LAPS as a general means to elevate processes on end users' devices, unless it's for emergency/break-glass purposes.
{: .notice--warning}

**At its core, EPM gives you the following functionality:**

- Allow standard users to elevate processes in a guarded environment
- Reduce the number of tickets for one-time software installs
- Reporting/auditing of administrator usage across your estate
- Support for Windows - macOS is not supported as of yet

## Getting started with EPM

Getting started with EPM is very simple and only takes a few clicks. Before we do anything, let's make sure the licensing and prerequisites are in place.

### Licensing

EPM requires a license on top of Intune Plan 1. You are covered if you have one of the following:

- **Microsoft 365 E5**: EPM has been [included since July 1st, 2026](https://techcommunity.microsoft.com/t5/microsoft-intune-blog/advanced-microsoft-intune-capabilities-now-available-in/ba-p/4529335). Note that Microsoft 365 E3 also got some of the Intune Suite features, but EPM is not one of them.
- **Microsoft Intune Suite**
- **The standalone EPM add-on**

If you don't have any of these, you can start a 90-day trial for up to 250 users. Head to the Intune admin center > Tenant administration > Intune add-ons to start a trial, or to check what your tenant is already eligible for.

### Prerequisites

- A supported 64-bit version of Windows 11, including Arm64. Windows 10 still works, but it reached end of support in October 2025, so Microsoft doesn't guarantee that everything works.
- Devices must be Entra joined or Entra hybrid joined, and either enrolled in Intune or co-managed. Devices that are only Entra registered (workplace joined) are not supported.
- No SSL inspection on the [EPM endpoints](https://learn.microsoft.com/en-us/intune/fundamentals/endpoints), otherwise the devices won't receive any EPM policies.

You can find the full list, including minimum Windows builds, in [Microsoft's planning guide](https://learn.microsoft.com/en-us/intune/epm/deployment-planning).

>Be careful with Administrator Protection in Windows 11! It doesn't currently support elevations started by EPM, so if you enable both on the same device, your EPM elevations will fail. Microsoft is working on a fix - see the [known issues for EPM](https://learn.microsoft.com/en-us/intune/epm/troubleshoot-known-issues).
{: .notice--warning}

### Create an elevation settings policy

With the licensing in place, you will find "Endpoint Privilege Management" under Endpoint security in the Intune admin center.

![EPM](/assets/images/2024-04-01-GettingStarted-With-EPM/EPM-Button_Small.png?raw=true "EPM Button in Intune")

Head over to the Endpoint Privilege Management section, select the "Policies" tab and click "Create Policy". Choose "Windows" as the platform and "Windows elevation settings policy" as the profile. This is the policy that enables EPM on your devices. Give it a friendly name, e.g. "Default EPM Elevation Policy".

![EPM](/assets/images/2024-04-01-GettingStarted-With-EPM/EPM-ElevationRules.png?raw=true "Create an Elevation Settings Policy")
![EPM](/assets/images/2024-04-01-GettingStarted-With-EPM/EPM-DefaultEPMElevationRules.png?raw=true "Name the Elevation Settings Policy")

The next section is basically the on/off lever for EPM. We leave all of the settings at their defaults. Most of them are self-explanatory, but the one to pay close attention to is the "Default elevation response", as it has a big effect on the end-user experience:

- **Not Configured**: Works the same way as "Deny all requests".
- **Deny all requests**: End users can't elevate anything, UNLESS an elevation rule has been crafted for the given process.
- **Require user confirmation**: The most relaxed option. The end user simply confirms the elevation and can then elevate any process - no specific elevation rule is needed, and no approval from IT is required. You can also require a business justification and/or Windows authentication.
- **Require support approval**: The end user can request elevation of any file, regardless of whether a rule has been crafted for it. Someone from IT with the necessary access can then approve or deny the request.

For now, let's choose "Not Configured" and leave everything else at the default. Assign a scope tag if required, and finally assign the policy to a test device of your choice using a group or a device filter.

![EPM](/assets/images/2024-04-01-GettingStarted-With-EPM/EPM-ConfigurationSettings.png?raw=true "EPM Policy")

>Microsoft recommends using either "Deny all requests" or "Require support approval" as the default elevation response, and to stay away from "Require user confirmation", as it lets users elevate any file that doesn't have a rule.
>
>Also be aware that the elevation settings policy applies to the whole device, even if you assign it to a user group. If you need different behaviour for different users, use elevation rules assigned to user groups instead.
{: .notice--info}

### The nuts and bolts

Shortly after you assign the EPM policy to your test device, the EPM client will be installed automatically. It works the same way as the Intune Management Extension, which installs automatically as soon as you assign PowerShell scripts, remediations, Win32 apps or Windows Store apps to a device. No need to maintain these binaries yourself - Microsoft does it for you!

Once the client is installed, the most obvious change is that users will see "Run with elevated access" when they right-click a file. The EPM client is installed in `C:\Program Files\Microsoft EPM Agent`, along with a service that also shows up as a process in Task Manager.

![EPM](/assets/images/2024-04-01-GettingStarted-With-EPM/EPM-Folder.png?raw=true "EPM Folder")
![EPM](/assets/images/2024-04-01-GettingStarted-With-EPM/EPM-Service.png?raw=true "EPM Service")
![EPM](/assets/images/2024-04-01-GettingStarted-With-EPM/EPM-RunWithElevatedAccess.png?raw=true "EPM RunWithElevatedAccess")

If you try to elevate anything at this stage, the user will simply be denied. Remember, we set the "Default elevation response" to "Not Configured", meaning users can only elevate apps that we have created specific rules for. We will get to crafting those rules in a moment.

![EPM](/assets/images/2024-04-01-GettingStarted-With-EPM/EPM-NotAllowed.png?raw=true "EPM Not Allowed")

>Microsoft uses a separate, super-fast channel for delivering EPM policies, called MMP-C! EPM was the first Intune feature to use this channel. Depending on who you ask, this is referred to as being "Dual Enrolled", since the device now has 2 separate channels for policies - super nice!
{: .notice--info}

## Crafting an elevation rules policy

### Craft an elevation rule to allow 7-Zip using a file hash

Now we will craft our first elevation rules policy to allow 7-Zip, using the file hash. A file hash gives you the strongest detection for a specific process, as the hash is unique for every single file. That way, we ensure only the exact file we specify is allowed to run with elevated rights.

First, download the current 64-bit .exe installer from the [7-Zip website](https://www.7-zip.org/download.html), so we have a file to build the rule from. My screenshots show the 24.03 beta I used when I first wrote this post, but the steps are the same for newer versions. Just remember that a hash only matches that exact file, so you need a new hash every time a new version comes out.

I will take you through every step of creating the policy.

Head over to Intune > Endpoint Security > Endpoint Privilege Management. Click "Create Policy", choose "Windows" as the platform and select "Windows elevation rules policy". Give it a nice name like "Default Elevation Rules" and click "Edit instance".

![EPM](/assets/images/2024-04-01-GettingStarted-With-EPM/EPM-ElevationRules-1.png?raw=true "EPM Elevation Rules")
![EPM](/assets/images/2024-04-01-GettingStarted-With-EPM/EPM-ElevationRules-2.png?raw=true "EPM Elevation Rules 2")

**In elevation type, we have the following options:**

1. **User Confirmed**: The user has to confirm when elevating an app.
2. **Automatic**: The app elevates without user confirmation. Best practice is to only use this for trusted legacy apps that don't work with the other types. Automatic rules require a file hash.
3. **Support approved**: IT Support has to approve the elevation request before the user can elevate the process.
4. **Elevate as current user**: The app runs elevated under the user's own account, instead of the virtual account EPM normally uses. The user has to authenticate first. Only use this for apps that break with the virtual account - more on that at the end of this post.
5. **Deny**: The file can never be elevated using EPM. Deny always wins over any other rule.

For now, let's choose User Confirmed.

**In validation, we have 2 optional boxes we can tick:**

1. **Business Justification**: The user has to provide a business justification before being allowed to elevate a process.
2. **Windows Authentication**: The user has to authenticate using their Windows login. This can be a password, but it also works with Windows Hello and FIDO keys.

For now, let's only choose Windows Authentication:

![EPM](/assets/images/2024-04-01-GettingStarted-With-EPM/EPM-ElevationRules-3.png?raw=true "EPM Elevation Rules 3")

To finish specifying our elevation conditions, we need to select the child process behaviour. Be careful with this option, as a lot of installers spawn child processes to install dependencies. The options are:

1. **Allow all child processes to run elevated**: All processes spawned by the elevated process are allowed to elevate. This is also the default in Windows when you right-click a file and select "Run as administrator". A lot of app installers rely on this behaviour, so if you choose anything else, be sure to test thoroughly! Be aware that EPM doesn't evaluate any rules for the child processes with this option, not even your deny rules.
2. **Require rule to elevate**: A child process needs its own elevation rule before it can run elevated. While this is more secure, I'd only use it for processes like `cmd.exe` or `PowerShell.exe` - otherwise you will find yourself crafting a lot more elevation rules than you initially signed up for.
3. **Deny All**: Child processes can still run, but never elevated. The most secure option, but see the notes for option 2.
4. **Not Configured**: Reverts to the default response, which is "Require rule to elevate".

Let's select "Allow all child processes to run elevated" for now:

![EPM](/assets/images/2024-04-01-GettingStarted-With-EPM/EPM-ElevationRules-4.png?raw=true "EPM Elevation Rules 4")

Finally, we need to provide the file information. Since we are using a file hash for this rule, set "Signature Source" to "Not Configured". With that set, we only need to provide a file name and a file hash. The file name is easy, and there are a few ways to get the file hash - the simplest is the `Get-FileHash` cmdlet in PowerShell:

![EPM](/assets/images/2024-04-01-GettingStarted-With-EPM/EPM-ElevationRules-6.png?raw=true "EPM Elevation Rules 6")
![EPM](/assets/images/2024-04-01-GettingStarted-With-EPM/EPM-ElevationRules-7.png?raw=true "EPM Elevation Rules 7")

Once you have added the file hash, your policy should look like this:

![EPM](/assets/images/2024-04-01-GettingStarted-With-EPM/EPM-ElevationRules-8.png?raw=true "EPM Elevation Rules 8")

Once you are satisfied, let's take the new elevation rule for a spin. Assign scope tags where required, then assign the policy to your test device. On the device, perform a sync from Company Portal. It can take 5-10 minutes before the policy is applied.

>EPM has its own PowerShell module for troubleshooting and debugging. Open an elevated PowerShell and run `Import-Module 'C:\Program Files\Microsoft EPM Agent\EpmTools\EpmCmdlets.dll'`, then run `Get-Policies -PolicyType ElevationRules` to check whether any elevation rules have been applied to the device. If nothing is returned, the policies haven't been applied yet. See [Microsoft's planning guide](https://learn.microsoft.com/en-us/intune/epm/deployment-planning) for more information about the EpmTools module.
{: .notice--info}

![EPM](/assets/images/2024-04-01-GettingStarted-With-EPM/EPM-GetPolicies-ElevationRules_extra.png?raw=true "EPM Elevation Rules PowerShell")

Now copy the exact same 7-Zip installer to a local folder on your test device - EPM can't elevate files from a network share. Right-click the file and select "Run with elevated access". The user will first be prompted to confirm the elevation (User Confirmed), and then asked to verify their identity (Windows Authentication), exactly as we configured in the rule. After that, the user should be able to install 7-Zip without a hitch :)

![EPM](/assets/images/2024-04-01-GettingStarted-With-EPM/EPM-Launch7Zip-3.png?raw=true "7-Zip installed")

>Files downloaded from the internet might need to be unblocked first. If you trust the file, use the `Unblock-File` cmdlet in PowerShell, or right-click the file > Properties and tick "Unblock" at the bottom of the dialog. If you don't, the elevation might fail! I have asked the EPM team at Microsoft to give a better error message for this particular scenario.
{: .notice--warning}

![EPM](/assets/images/2024-04-01-GettingStarted-With-EPM/EPM-UnblockFile.png?raw=true "EPM Blocked File")
![EPM](/assets/images/2024-04-01-GettingStarted-With-EPM/EPM-UnblockFile-1.png?raw=true "EPM UnblockFile")

### Craft an elevation rule to allow Adobe Reader using a signing certificate

For 7-Zip, we used a file hash. Now we are going to create an elevation rule using a signing certificate instead. A signing certificate adds an extra layer of security, as EPM calls a Windows API to verify the certificate's validity and revocation status.

Let's say we allow Adobe Reader to be elevated based on its certificate, and a week later, Adobe revokes that certificate for security reasons. EPM will then block any further elevations for all rules that use that signing certificate, until both the executable and the certificate are replaced. The same goes for expired certificates: once the certificate expires, rules based on it stop working, so keep an eye on the expiry dates.

So how do we know if an executable is signed? Right-click the file and select Properties. If a "Digital Signatures" tab is present, the file is signed.

Next, validate that it's signed with a valid certificate. Click "Details" and check that the "Digital signature information" says the signature is OK. Then check the validity period by clicking "View Certificate". In the example below, I have downloaded the English version of Adobe Reader, and everything looks OK.

![EPM](/assets/images/2024-04-01-GettingStarted-With-EPM/EPM-ElevationRules-Adobe-1.png?raw=true "Adobe Reader File information")

Now we need to craft a rule that allows this app based on its signing certificate. First, we import the signing certificate into Intune as a reusable setting, so we can reuse it across multiple rules without importing it over and over.

So what is the easiest way to export the signing certificate from a file? EPM PowerShell cmdlets to the rescue! Open an elevated PowerShell on a device with EPM installed, load the EPM module like before, and run the `Get-FileAttributes` cmdlet:

```powershell
Import-Module 'C:\Program Files\Microsoft EPM Agent\EpmTools\EpmCmdlets.dll'
Get-FileAttributes -FilePath C:\Users\ChristieCline\Downloads\Reader_en_install.exe -CertOutputPath C:\Users\ChristieCline\Downloads\
```

![EPM](/assets/images/2024-04-01-GettingStarted-With-EPM/EPM-ElevationRules-Adobe-2.png?raw=true "Adobe Reader File information")

Now we have what we need. Head back to Intune > Endpoint Security > Endpoint Privilege Management, click "Reusable settings" and then "Add". Name it "Adobe signing certificate" and import the exported Adobe signing certificate - in my case, it was the one ending with the number 4.

![EPM](/assets/images/2024-04-01-GettingStarted-With-EPM/EPM-ElevationRules-Adobe-3.png?raw=true "Adobe Reader Elevation Rules")
![EPM](/assets/images/2024-04-01-GettingStarted-With-EPM/EPM-ElevationRules-Adobe-4.png?raw=true "Adobe Reader Elevation Rules")
![EPM](/assets/images/2024-04-01-GettingStarted-With-EPM/EPM-ElevationRules-Adobe-5.png?raw=true "Adobe Reader Elevation Rules")

Time to craft the actual rule. Edit the "Default Elevation Rules" policy we created earlier and add a new entry with a nice name. Set Elevation Type to "User Confirmed", set Validation to "Business Justification" this time, and set Child Process Behaviour to "Allow all child processes to run elevated".

![EPM](/assets/images/2024-04-01-GettingStarted-With-EPM/EPM-ElevationRules-Adobe-7.png?raw=true "Adobe Reader Elevation Rules")

Now for the interesting bit - pay attention here, as this is really important!

1. In the certificate section, click "Add or remove a certificate". In the new view, select the signing certificate we imported earlier and click "Select" at the bottom.
2. In certificate type, select "Publisher". Remember, we imported Adobe's signing certificate, which is a publisher certificate. This is by far the most common scenario - you should very rarely allow a certificate authority, as this could cause unpredictable and unexpected elevations using EPM!
   - Once the signing certificate is added, you can already save the rule. But consider the impact: every file signed with this exact Adobe signing certificate can now be elevated with admin permissions using EPM. Is this what you want?
   - Consider adding more attributes. If you only want to allow Adobe Reader, you could add a file name as well. But be aware that a file name on its own is weak: the user could download another Adobe product, rename the installer to that file name, and elevate it. If you only want to allow one specific app, add more of the file's metadata - think `Get-FileAttributes` again.
3. For this demo, save and apply the elevation rule with only the certificate - no file name or path. For production, I recommend you always add more attributes, e.g. product name, internal name or a minimum version, and preferably a file path that standard users can't write to.

Sync from Company Portal and wait a few minutes for the new policy to arrive. Then right-click `Reader_en_install.exe` and select "Run with elevated access". If everything works, you will get the EPM prompt, but this time the user only needs to enter a business justification before they can complete the installation.

![EPM](/assets/images/2024-04-01-GettingStarted-With-EPM/EPM-ElevationRules-Adobe-8.png?raw=true "Adobe Reader Installation")

### The easy way: Create rules from reports

Now that you know how the rules work, here is a shortcut. You can create elevation rules directly from the EPM reports, so you don't have to collect file hashes by hand:

1. Go to Endpoint security > Endpoint Privilege Management > Reports and open the "Elevation report". You can also use the "Elevation requests" tab.
2. Click the file you want to create a rule for.
3. Click "Create a rule with these file details", and either create a new policy or add the rule to an existing one.
4. Choose the elevation type and the child process behaviour, and you are done.

This is also a great way to get started if your users are local admins today: Deploy only the elevation settings policy first, let it collect data on what your users elevate, and build your rules from that before you remove their admin rights.

### Wildcards and arguments

Two more options worth knowing about when you craft your rules:

- **Wildcards**: You can use `*` and `?` in the file name and `*` in the file path, e.g. `VSCodeSetup*.exe`. This is handy for installers with the version number in the file name. Combine it with a signing certificate and more file metadata, never the file name alone. Wildcards are not supported in automatic rules.
- **Arguments**: You can restrict which arguments a file may be elevated with. Microsoft's example is `dsregcmd`, where you can allow `/status` without also allowing `/leave`. The arguments are case sensitive.

## Wrapping up

In this blog post we covered:

- What EPM is and what it currently offers
- What a PAM solution is
- How EPM deploys and works on the Windows endpoint
- How to craft elevation rules using the different levers and toggles at our disposal
- How to create rules directly from reports

Thanks for sticking around, and I hope you found it useful :)

## Things I didn't cover in this blog that you can check out or should know

1. **Support Approved**: Try crafting an elevation rule with "Support approved" and go through an elevation so you can see the flow. It can save you valuable time on one-time configuration changes and one-time install requests - why have the ServiceDesk do this manually when end users can do it themselves? Read more in [Microsoft's documentation](https://learn.microsoft.com/en-us/intune/epm/manage-support-approvals). A few things to know:
   - An approval lasts for 24 hours. You can't change the duration, or cancel an approval early.
   - Any user on the device can submit a request, not just the primary user.
   - Intune doesn't notify your admins about new requests, so someone has to keep an eye on the "Elevation requests" tab.
   - Users get a notification when a request is approved, but not when it's denied.

2. **Reporting**: The "Overview" tab under Endpoint Privilege Management has a dashboard that helps you find users who are ready to move from local admin to standard user. Click "Reports" for the details. Data is processed once every 24 hours and kept for 30 days.
   - **Managed elevation**: An elevation rule facilitated an EPM elevation on an endpoint.
   - **Unmanaged elevation**: A local administrator on the device elevated a process without using EPM.

3. **Secure Virtual Account**: When you elevate a process, it runs in a virtual account that EPM creates, named like this: `MEM\<domain>_<username>_$`. This is done for security reasons, and it means the process runs with a separate user profile. Keep this in mind for apps that are installed in, or store settings in, the current user context - elevating them with EPM could cause issues. Elevated apps also can't access resources that require the user's sign-in, e.g. network shares, OneDrive and SharePoint.

   If an app breaks because of this, you can use the "Elevate as current user" elevation type, which was finally added in October 2025. It's less isolated from the user's data than the virtual account, so only use it for trusted apps that really need it.

4. **Missing elevation handlers in the OS**: The "Run with elevated access" option is currently only available when you right-click .exe, .msi or .ps1 files in File Explorer. You cannot elevate any other file types, and the option is not available from the Start menu or the taskbar. The workaround there is to choose "Open file location" and right-click the file itself. You also cannot uninstall programs from Add/Remove Programs, or change most system settings in the Settings app. For most of these shortcomings, you can run `PowerShell.exe` elevated and do what you need from there, but that is neither flexible nor user-friendly, and it basically hands the user full admin rights. A better option is to put the task in a .ps1 script and craft a rule for that specific script.

   One exception is network settings: With the new [elevation system settings policy](https://learn.microsoft.com/en-us/intune/epm/manage-system-settings), standard users can change IP and DNS settings from Company Portal. It's still rolling out, so you might not see it in your tenant yet.

5. **Windows Store apps requiring elevation don't work**: It's currently not possible to install most Windows Store apps that require local admin rights. Granted, not a lot of apps require this, so it's not a big deal unless you have very specific use cases.

6. **"Run with elevated access" is missing**: On Windows versions older than Windows 11 24H2, the right-click option doesn't always show up after the EPM client is installed. If you can't update the device to 24H2 or later, run `EpmShellExtension.msix` from `C:\Program Files\Microsoft EPM Agent\EPMShellExtension` to install it manually.

   ![EPM](/assets/images/2024-04-01-GettingStarted-With-EPM/EPM-MSIXShellExtension.png?raw=true "EPM Shell Extension")

7. **Keep an eye on the EPM client**: I have written 2 other blog posts that might come in handy once EPM is up and running: [EPM and MSI Shenanigans]({% post_url 2026-02-27-EPMandMSI-Shenanigans %}), about failed client updates eating up disk space, and [Add Microsoft EPM Agent version to your software inventory]({% post_url 2026-09-17-Add-Microsoft-EPM-Agent-version-to-your-software-inventory %}).
