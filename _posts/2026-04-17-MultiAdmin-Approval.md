---
title: "Multi-Admin Approval in Intune: What It Does (and Doesn't) Protect Against"
date: 2026-04-07
categories:
  - Intune
tags:
  - Intune
  - Multi Admin Approval
  - Security
  - Best Practices
  - Process
---

Recently there was a major hack: the Stryker incident. You can read more about it [here](https://www.stryker.com/us/en/about/news/2026/a-message-to-our-customers-03-2026.html).

The TL;DR version:

* Mass-wipe commands were sent to all Windows-based devices using Microsoft Intune
* Servers were also impacted, but not through Intune
* In total, around 200,000 devices were affected, including servers, laptops, desktops and mobile devices

A compromised admin account was the culprit (presumably a Global Admin, but we don't know yet). Over the past several years, there's been a strong push for fewer Global Admins, and for protecting them with Conditional Access policies and phish-resistant MFA. Hell, phish-resistant MFA should be implemented for everyone, but Global Admins should definitely be first in line.

As the incident unfolded, I noticed a seemingly knee-jerk reaction: enable MAA, because that would prevent incidents like these. But would it? Let's find out.

## Multi-Admin Approval overview

Multi-Admin Approval (MAA) is a relatively new Microsoft Intune feature that adds an extra approval layer for high-impact actions. It also supports a few other policy types, such as modifying applications, running scripts or modifying a role, and Microsoft is adding more. But the majority will probably look at enabling MAA for these device actions: **Delete**, **Retire** and **Wipe**.

Any MAA policy you create is a **tenant-wide policy**. Scope tags are not supported, and for now you can't scope a policy to certain devices or users either.

When you create the policy, you assign an Entra ID group whose members can approve requests. The policy itself must also be approved by another admin before it takes effect. Not even Global Admins can approve their own MAA requests.

Once another admin has approved the request, navigate back to the MAA pane in Intune and click "Complete request". The approach is the same for the other MAA actions, so let's break it down.

![MAAPolicy](/assets/images/2026-04-07-MAA/CreateNewPolicy-1.png?raw=true "MAAPolicy Creation")
![MAAPolicy](/assets/images/2026-04-07-MAA/CreateNewPolicy-2.png?raw=true "MAAPolicy Creation")
![MAAPolicy](/assets/images/2026-04-07-MAA/CreateNewPolicy-3.png?raw=true "MAAPolicy Creation")
![MAAPolicy](/assets/images/2026-04-07-MAA/CreateNewPolicy-4.png?raw=true "MAAPolicy Creation")

### How it works in practice

Let's run through a scenario where an admin wants to wipe a device. In this example we have 2 admins: **Admin 1 is Bob** and **Admin 2 is Rachel**.

1. Bob initiates a device wipe from Intune. Since an MAA policy is in place, he has to provide a justification, and a 2nd admin needs to approve the request.
2. Rachel approves the request from the MAA requests pane in Intune. Rachel also needs to provide a reason for the approval.
3. Bob goes to the same Multi-Admin Approval pane, clicks his request, and finally hits the "Complete request" button to actually initiate the wipe. He has to do this within 3 days of the approval, otherwise it expires.

If the approval expires before Bob clicks "Complete request", he'll have to initiate a new wipe request and get it approved again.

It's important to underline that the action doesn't complete automatically once it's approved. The requesting admin has to click that "Complete request" button, so it's essentially a 3-step process.

There is also no built-in notification system, so admins aren't notified when a request is submitted or approved. You can build your own, e.g., with Power Automate or an Azure Logic App that sends notifications via email or to a Teams channel.

>Based on learnings from the field, it can take 15-30 minutes for MAA to actually process a request. If you click "Complete request" to delete or wipe a device, don't expect it to happen immediately.
{: .notice--info}

## What it protects against

>I want to be clear: this does NOT protect against a compromised Global Administrator (GA) account.
{: .notice--warning}

In various posts on LinkedIn and Reddit, I saw the claim that simply implementing MAA protects you against these mass-wipe attacks. That is not the case if the compromised account is a GA. A GA has full administrative rights in the tenant, and can simply delete the MAA policy or create separate admin accounts to approve their own MAA requests.

An overprivileged app registration can also tamper with these settings, which is an additional blind spot that many companies are unaware of.

However, MAA does protect against the following:

* Accidental device wipes/deletions
* The disgruntled employee scenario: on their last day at work, someone could initiate mass-wipes before heading out the door
* A single compromised Intune Administrator or similar (think custom RBAC roles in Intune)

## A few gotchas

1. MAA does not protect against a compromised GA account.
2. If you use 3rd party or custom-written tools to process Intune device deletions or wipes, they will most likely stop working after you implement an MAA policy. Examples are custom PowerShell scripts or tools like IntuneOffboarding.
3. When deleting devices using a script, you need to put a justification for the request in the header when using `Remove-MgDeviceManagementManagedDevice`, or use one of the new Graph cmdlets for managing approval requests ([source](https://learn.microsoft.com/en-us/graph/api/intune-rbac-operationapprovalrequest-create?view=graph-rest-beta)). I also found a new tool from a fella named Mark Orr, who wrote a PowerShell module for handling all aspects of MAA. You should check it out [here](https://intune-maa.orr365.tech/).
4. Before implementing MAA, I strongly recommend reviewing your processes for actions like wipe and delete. They tie heavily into the device lifecycle, so MAA can have a big impact on the daily operations of an IT service desk, or an IT team managing devices in a multi-region company.
5. Currently you can't limit an MAA policy to specific devices, groups or scope tags. It's an all-or-nothing switch, so if you decide to enable MAA in your tenant, be sure to communicate it to all stakeholders in advance.
6. Processing an action like Delete or Wipe is not immediate. Be patient :)
7. If you use custom RBAC roles with groups via PIM, the MAA pane sometimes doesn't show all devices/requests, which can confuse support personnel. As a rule of thumb, wait 15 minutes after activating the group-based PIM role, and then reopen the Intune tab.

## Rounding off

There are definitely pros and cons to using MAA. Think it through before blindly enabling it, since it can heavily affect your device lifecycle process, and you can't try it out on a small group of test devices or users first.

As of this date, MAA is extremely rigid in its current shape and form. It's still very early days though, and I'm sure Microsoft will give it some love over the coming months.

That's all for now, I hope you found it useful. :)
