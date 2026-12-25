---
title: "Where did my Power Apps images go? Meet Local Network Access"
date: 2026-12-25
categories:
  - Intune
tags:
  - Intune
  - Microsoft Edge
  - Power Apps
  - Local Network Access
  - Troubleshooting
---

In early December, users of a few business-critical Power Apps at one of my customers suddenly lost all their product images. The apps still worked, the data was there, but every image column was just... empty. Nothing had changed in the apps, so of course everyone blamed the browser. For once, everyone was right.

![Thumbnail](/assets/images/2026-12-27-PowerApps-LocalNetworkAccess/Thumbnail.png?raw=true "Thumbnail")

## The symptoms

The images are served from an internal web server (think `images.corp.contoso.com`) that resolves to a private IP. Open DevTools on an affected machine and the console is a wall of red:

```text
Access to image at 'https://images.corp.contoso.com/raw/12345.jpg' from origin
'https://<env>.environment.api.powerplatformusercontent.com' has been blocked by CORS policy:
Permission was denied for this request to access the `local` address space.

Failed to load resource: net::ERR_FAILED
```

A HAR trace confirmed it: every image request failed with status 0, no DNS lookup, no connection, zero bytes. The browser killed the requests before they ever left the machine.

## What changed: Local Network Access

[Starting with **Edge 143** (Chrome 142)](https://learn.microsoft.com/en-us/deployedge/ms-edge-local-network-access), Chromium enforces **Local Network Access (LNA)**. A public website can no longer quietly make requests to private IP ranges or localhost. It needs permission from the user, or an exception from the admin. Firefox has the same feature, and it's on by default since Firefox 153. We reproduced the issue in Firefox as well, so this isn't an Edge thing.

From the browser's point of view, `apps.powerapps.com` is a public website, and the image server is on the local network. Blocked.

## "But we already allowed it!"

The customer had already added the Power Apps URLs to `LocalNetworkAccessAllowedForUrls`:

```text
https://apps.powerapps.com
https://make.powerapps.com
https://runtime-app.powerplatform.com
https://images.corp.contoso.com
```

`edge://policy` showed the policy applied without errors. Still no images.

Two things I learned the hard way:

1. **The allow list is about the website you're on, not the server you're reaching.** Adding the image server itself does nothing (unless a page hosted *on* that server needs to reach other internal hosts).
2. **The allow list is evaluated against the top-level site**, the one in the address bar. Here that's `apps.powerapps.com`, which was already on the list. So why wasn't it working?

## The real culprit: the iframe

### Wait, what's an iframe?

An iframe (short for "inline frame") is a web page embedded inside another web page. Think of it as a picture-in-picture for websites: the page you see in the address bar is the frame, and inside it there's a window showing a completely separate page, often from a completely different website. Embedded YouTube videos, maps on a "contact us" page and the Teams tabs you open in a browser all work this way.

When the embedded page comes from a different site than the page around it, it's called a **cross-origin** iframe. Browsers deliberately keep the two apart: the outer page can't read what's inside the iframe and vice versa, and the iframe doesn't automatically get the permissions the outer page has. If the outer page wants to share a permission, like camera, microphone or now local network access, it has to hand it over explicitly with the `allow` attribute on the iframe:

```html
<iframe src="https://other-site.example" allow="camera; local-network-access"></iframe>
```

### Back to Power Apps

A canvas app doesn't run on `apps.powerapps.com`. That page is just the outer shell with the header and the menu. The app itself runs inside a cross-origin iframe (`runtime-app.powerplatform.com` and/or `*.powerplatformusercontent.com`, Microsoft seems to switch between them). So it's actually the iframe that requests the images, not `apps.powerapps.com`. With LNA, that iframe can only use local network access if the outer page **delegates** it, using `allow="local-network-access"` on the iframe.

You can check this in a few seconds. Open DevTools on the app, set the console context to **top**, and run:

```javascript
document.querySelectorAll('iframe').forEach(f => console.log(f.src, '| allow =', f.allow))
```

The result:

```text
https://runtime-app.powerplatform.com/publishedapp/... | allow = geolocation; microphone; camera; fullscreen; clipboard-write
```

No `local-network-access`. Because of that, the iframe never inherits the permission granted to `apps.powerapps.com`, and the allow list never gets a say. Only Microsoft can change that attribute.

## The fix: a new Edge policy, deployed with Intune

Luckily, Edge 146 and later come with a policy for exactly this: **`LocalNetworkAccessPermissionsPolicyDefaultEnabled`**. When enabled, cross-origin iframes inherit the LNA permission that `LocalNetworkAccessAllowedForUrls` grants to the top-level site. Microsoft recommends this combination in their article [Adapting your website for new Local Network Access restrictions in Microsoft Edge](https://learn.microsoft.com/en-us/deployedge/ms-edge-local-network-access) for the scenario where "the cross-origin iframe does not include the local-network-access iframe permission".

So you need both:

| Policy | Value |
| --- | --- |
| `LocalNetworkAccessAllowedForUrls` | `https://apps.powerapps.com` |
| `LocalNetworkAccessPermissionsPolicyDefaultEnabled` | Enabled |

In the Intune Settings Catalog, you'll find them under **Microsoft Edge → Network settings** as **"Allow sites to make requests to local network endpoints"** and **"Allow Local Network Access (LNA) requests in subframes without explicit delegation"**.

![Intune](/assets/images/2026-12-27-PowerApps-LocalNetworkAccess/Intune-SettingsCatalogPolicy.png?raw=true "Intune Settings Catalog Policy")

After deploying the policy and restarting Edge, the images were back, problem resolved!

The policy only covers Edge. If your users also run Firefox, they'll still be affected.
{: .notice--info}

## Security considerations

This policy isn't free:

* Any cross-origin iframe on an allow-listed site now gets the same local network access as the site itself, without a prompt. Think SharePoint pages with embedded content, or Power BI custom visuals. Keep your allow list tight.
* Iframes on sites that aren't allow-listed can now *trigger* the LNA permission prompt, instead of being silently denied. The user still has to click Allow.

It's still far more locked down than before Edge 143, when any website could talk to your internal network without asking anyone.

## Other things worth knowing

* **`LocalNetworkAccessRestrictionsTemporaryOptOut`**, the big "turn it all off" switch, was scheduled for removal after Edge 156. Don't count on it.
* **`InsecurePrivateNetworkRequestsAllowedForUrls`** is gone. If it's still in your Edge policy, `edge://policy` will show it as "Unknown policy", and those exceptions no longer do anything. Move them to `LocalNetworkAccessAllowedForUrls`.
* **Read the "from origin" part of the error.** It tells you which site is making the request. It took me a while to stop staring at the image URL.

That's all for now folks, I hope you found this useful. Have a nice day :)
