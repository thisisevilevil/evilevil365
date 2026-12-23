---
title: "The case of the missing Intune devices (spoiler: it was me)"
date: 2026-12-23
categories:
  - Intune
tags:
  - Intune
  - SCCM
  - Co-management
  - Remediations
  - PowerShell
  - Troubleshooting
---

This is a story about a small group of laptops that disappeared from Intune, a support ticket that went nowhere, and a detective who followed the evidence all the way back to his own front door.

![Thumbnail](/assets/images/2026-12-23-TheCase-OfTheLaptops-MissingFromintune/Thumbnail.png?raw=true "The case of the missing Intune devices")

## The crime scene

One of my customers had a group of ~100 co-managed laptops that just wouldn't show up in Intune. SCCM could see them just fine, but in Intune: nothing.

The strange part was the `CoManagementHandler.log`, which kept insisting that everything was great: "Machine is already enrolled with MDM". No it isn't. Yes it is. No it ISN'T.

So we did what everyone does:

* `dsregcmd /leave`, followed by a fresh join
* Reinstalled the SCCM agent
* Deleted registry keys with enrollment GUIDs, with increasing levels of aggression

Nothing worked.

I've worked on plenty of these issues before, and there's a plethora of ways a device can be blocked from enrolling into Intune. But a device that's convinced it's already enrolled, while being nowhere to be found in the portal? That's not normal, unless someone manually had deleted it or similar.

## The support ticket

We also opened a ticket with Microsoft Support. Logs were collected. Logs were sent. For 2-3 weeks we went back and forth, and we ended up exactly where we started, just with more log files. By then the customer had been living with the problem for more than a month.

In all fairness to Microsoft, we were all investigating the wrong thing. We kept asking "why won't it enroll?", when the log had been telling the truth all along: the laptops **were** enrolled. They just couldn't sync.

## Down the rabbit hole

I finally sat down with Claude and the same bundle of logs, went back and forth a lot between analysing logs, consulting Claude, back to analysing them again. One laptop had tried to sync more than 1000 times since July, and every single attempt had failed with the same error: `0x800706d9` - "There are no more endpoints available from the endpoint mapper".

From there, it went like this:

1. Intune sync depends on a service called `dmwappushservice`.
2. That service was hanging on startup. Everything pointed to it waiting for another service: `SmsRouter`.
3. `SmsRouter` couldn't start, because it was denied access to its own folder.

Yes, SMS. As in text messages. These laptops couldn't talk to Intune because the Windows SMS service was locked out of its own mailbox.

The fun part: Windows doesn't list `SmsRouter` as a dependency of `dmwappushservice` anywhere. It just seems to quietly wait 5 minutes for it, and then give up??

The folder is `C:\ProgramData\Microsoft\SmsRouter\MessageStore`, and only Administrators had access to it. We gave the service its access back, and the first laptop came back to life. Then another. We've fixed more than 15 of them so far.

## So who changed the locks?

I could have stopped there. The problem was fixed, after all, but this one really bugged me. Folders don't change their own permissions like that, and definitely not to Administrators only, with even `NT AUTHORITY\SYSTEM` left out. This had to be man-made. The customer checked their change logs, but found no major changes.

So we compared a broken laptop to 2 healthy ones, and counted the folders under `C:\ProgramData` that only Administrators (and not NT AUTHORITY\SYSTEM etc.) could access:

| Laptop | Locked folders |
| --- | --- |
| Healthy #1 | 0 |
| Healthy #2 | 0 |
| Broken | 145 |

Ouch. Another broken laptop had 489, and 319 of those were changed within the same minute, at 01:40 at night. No human is that productive at 01:40.

After that, we went looking for scripts on the laptops that could change permissions, and one kept showing up: an Intune remediation that cleans up laptops running low on disk space. I opened it up to see which maniac had written it.

It was mine! :( I've written it several months earlier, to deal with several hundreds devices not feature updating to 25H2 because they were low on disk space.

## The smoking gun

When the script couldn't delete a leftover Windows upgrade folder, it had a fallback:

```powershell
takeown /f 'C:\$WINDOWS.~BT' /a /r /d y
```

Looks harmless, right? It's only a leftover folder. Except:

* A leftover upgrade folder can contain links that point back to the **live** system, such as "All Users", which leads to `C:\ProgramData`.
* `takeown /r` happily follows those links, unless you add `/skipsl`.
* `/d y` doesn't just mean "yes, take ownership". According to [Microsoft's documentation](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/takeown), it also **replaces the permissions** on folders it can't read.

I rebuilt the scenario in a test folder, and it left the exact same odd-looking permissions as on the broken laptops.

It also explains why only a small group was hit: you needed to be low on disk space **and** have a leftover upgrade folder.

The best part? I had built that script with the help of Claude, over several iterations. So the same AI helped me create the problem and then helped me solve it. That's what I call job security. The script even had a note in it, proudly stating that the fallback "never actually ran". Oh, it ran.

## Are you affected?

If you have devices that are seemingly enrolled, according to the device, not showing up in Intune, check the permissions on the folder:

```powershell
icacls "$env:ProgramData\Microsoft\SmsRouter\MessageStore"
```

If `NT SERVICE\SmsRouter` isn't on the list, you can give it access again:

```powershell
icacls "$env:ProgramData\Microsoft\SmsRouter\MessageStore" /grant 'NT SERVICE\SmsRouter:(OI)(CI)M'
```

Then give the device a reboot and check if it syncs.

**Did you also delete the Intune enrollment registry keys?** Then you might run into a second problem, where the device can't enroll again and fails with `0x80190190`. In our case, the value `MmpcEnrollmentFlag` under `HKLM\SOFTWARE\Microsoft\Enrollments` was stuck at 2. Setting it to 0 and restarting the SCCM client fixed it followed by a restart of the SCCM Agent.
{: .notice--info}

> **DISCLAIMER:** Test this on a single device first. If the folder has the wrong permissions, others probably do too, so find out what changed them before you call it a day.

## Lessons learned

* **Never point `takeown /r` or `icacls /t` at a folder that might contain links.** If the folder contains junctions or symbolic links (reparse points), these recursive commands can follow them into the folders they point to. That way, you can accidentally overwrite the ownership and permissions on completely unrelated system folders, which is what all the evidence points to here. If you just want the folder gone, use `rd /s /q` instead, since it removes the links without following them.
* **"No major changes" doesn't mean no changes.** Sometimes the change is a scheduled script nobody thinks about anymore. Including the person who wrote it.

The script has been paused until it learns to behave, and I've had a stern talk with the author.

That's all for now folks. Now go check your cleanup scripts! :)
