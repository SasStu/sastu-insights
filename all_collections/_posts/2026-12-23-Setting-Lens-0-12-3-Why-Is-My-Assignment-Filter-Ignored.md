---
title: "Setting Lens 0.12.3: Why Is My Assignment Filter Ignored?"
date: "2026-12-23T12:03:15+01:00"
author: "Sascha Stumpler"
layout: post
categories:
  - Intune
tags:
  - "Intune"
  - "Assignment Filters"
  - "Troubleshooting"
  - "Settings Catalog"
  - "macOS"
  - "Microsoft Defender"
  - "Browser Extension"
  - "Open Source"
image: /assets/images/2026/12/setting-lens-0123-header.jpg
show_image: true
header_title: "Setting Lens 0.12.3: Check Your Filters"
header_cont: "Find assignment filters that Intune overrules"
---
You assign a policy to All devices with an include filter for laptops. Then you find it on a desktop. The filter is correct, and Intune even says that the device does not match. Still, the policy is there.

The reason is usually a second assignment. When several assignments of the same policy or app reach a device, Intune does not check them one by one. It follows an order, and some filters lose.

[Setting Lens for Intune](https://sastu-insights.com/posts/The-GPResult-I-Missed-in-Intune-Introducing-Setting-Lens/) 0.12.3 follows the same order now and marks every assignment whose filter is overruled with **Check filters**. It is a bug fix release: in some of these cases, earlier versions got the result wrong too. The other fixes are about conflicts that were none and about secrets in exports. If you have shared exports before, please read [that part](#check-your-older-exports) first.

There is no new Graph permission, so your app registration stays as it is.

---

## Table of Contents

- [Which Filter Wins](#which-filter-wins)
- [Apps Decide the Intent First](#apps-decide-the-intent-first)
- [Check Filters in the Panel](#check-filters-in-the-panel)
- [How to Fix a Marked Assignment](#how-to-fix-a-marked-assignment)
- [Check Your Older Exports](#check-your-older-exports)
- [Conflicts That Were None](#conflicts-that-were-none)
- [Comparing Apple Devices](#comparing-apple-devices)
- [Smaller Changes](#smaller-changes)
- [How to Get It](#how-to-get-it)
- [References](#references)

## Which Filter Wins

Microsoft documents the [order](https://learn.microsoft.com/en-us/intune/fundamentals/filters/troubleshoot) for a device that gets the same policy through several assignments:

1. **Exclude** wins over no filter and over Include.
2. **No filter** wins over Include.
3. **Include** only counts when nothing else is left.

Filters of the same mode are combined with OR, so one match is enough. In practice, that means:

| Assignments that reach the device | Result |
| --- | --- |
| No filter + include filter that does not match | Applies, the include filter is ignored |
| Exclude filter that does not match + include filter that does not match | Applies, the include filter is ignored |
| Exclude filter that matches + any other assignment | Does not apply, the other assignment is blocked |
| Two include filters, one of them matches | Applies |

The first row is the desktop from the beginning. Somebody added a pilot group without a filter, the desktop is in that group, and the include filter on All devices no longer matters for it.

The third row is the one Setting Lens got wrong. If an exclude filter matched, but another assignment had no filter or a matching include filter, the panel said "Applies". Now it says "Filtered out". I checked the order on Windows with two device groups, and Intune does what the documentation says.

---

## Apps Decide the Intent First

Apps have one more step. An app can be assigned as Required, Available or Uninstall, and Intune [decides the intent before it looks at the filters](https://learn.microsoft.com/en-us/intune/app-management/deployment/assign-groups#how-conflicts-between-app-intents-are-resolved). Only the filters of the winning intent count. An app that is Required and Uninstall for the same device resolves to Required. If the filter then removes the Required assignment, the app is not uninstalled instead. Setting Lens showed "Uninstall" here, and now shows the app as filtered out.

**Required and Available** is the special case, because both can win together. According to Microsoft, the device then evaluates the filters of both assignments. I tested this on Windows with a Win32 app: Required with an include filter that does not match, and Available without a filter.

| Assigned to | What happened |
| --- | --- |
| Both to user groups with the same user | The filters are merged. The app **installs by itself**, although the Required filter leaves the device out |
| Required to All devices, Available to All users | The filters are not merged. The app does not install and is only offered in Company Portal |

The first row is the surprising one. You make an app available to everybody and required for laptops only, and it ends up on every device of those users. A colleague ran into exactly this almost two years ago, and I wrote about it in [Sherlock Intune and the case of the not applying filters](https://sastu-insights.com/posts/Sherlock-Intune-And-the-Case-of-the-not-applying-filters/). Back then you had to compare the assignments by hand to find the cause. Now the panel tells you, shown here with test data: the include filter for laptops does not match, and the app is installed as Required anyway.

![Contoso CAD is installed as Required, although its Required filter does not match the device](/assets/images/2026/12/setting-lens-0123-app-installed.png){: width="420"}

Setting Lens follows this result: it merges the filters when both intents reach the device in the same way, through its user or through the device itself. I have not tested iOS, macOS and Android, or two intents that both go to device groups. If you see something else there, please tell me.

---

## Check Filters in the Panel

An overruled filter is not an error. Intune does what it should, but it is rarely what the admin wanted. So the panel does not call it an error either, it asks you to check it.

As soon as there is one, a **Check filters** counter shows at the top. Click it, and **Issues** lists all of them under **Filters to check**, with the assignment and the reason:

![The Check filters counter and the list of filters to check on my test device](/assets/images/2026/12/setting-lens-0123-filters-to-check.png)

This is my test device, with the names changed. The three profiles are the three ways a filter can be overruled: ignored because of an assignment without a filter, ignored because of an exclude filter, and blocked by an exclude filter that matches. Freeplane is the app from the test above, Required and Available for the same user.

In **Assignments**, the row has the same mark, and the opened row explains it. This is the case from the beginning, a second assignment without a filter:

![A compliance policy with an ignored include filter on All devices](/assets/images/2026/12/setting-lens-0123-policy-check-filters.png){: width="420"}

This works for profiles, compliance policies, apps and scripts, and it is part of all exports. Two details to know:

- Apps and scripts only count once they are loaded. Click **Load apps** and **Load scripts** first if you want the full list.
- Intune often reports "Not evaluated" for a filter that is overruled. The panel shows that as "unknown" and marks it too, because the filter has no effect either way.

---

## How to Fix a Marked Assignment

- **An include filter is ignored:** find the assignment without a filter, the opened row shows it. Give it the same filter, or take the device out of that group.
- **A device must never get the policy:** use an exclude filter. It wins over everything else, so one is enough.
- **An exclude filter blocks too much:** it also blocks the assignments of other groups. If it was only meant for one group, turn the rule around and use an include filter there. Make sure that no assignment without a filter reaches the same devices.
- **An app is Required and Available:** put the same filter on both, or assign Required to devices and Available to users if you want them to be separate. As written above, I only tested that on Windows.

---

## Check Your Older Exports

Setting Lens masks secret values as `***`. Until now, it relied on Intune to mark most of them as secret, and Intune does not do that for everything. The **Microsoft Defender onboarding package**, for example, was readable in the panel and in the exports. The same was true for activation, license, product and API keys, and for registration and enrollment tokens.

They are masked now, in all kinds of profiles. **An export from an earlier version may still contain them.** If you attached one to a ticket or sent it to somebody, have a look at it, delete it where you can, and renew the key or token if it went to the wrong people.

The panel recognizes these values by the name of the setting. A key in a setting whose name does not say so stays readable, so still look through an export before you share it.

The opposite was wrong too: rules about passwords, such as "Password minimum length", were masked only because of their name. They are readable now, and they are compared like any other setting. Passwords themselves stay hidden.

---

## Conflicts That Were None

Two profiles with two different values look like a conflict, but some settings are made to add up. These no longer show as a conflict:

| Setting | What happens on the device |
| --- | --- |
| Defender Antivirus exclusions | Intune merges the lists of several Antivirus policies. The panel shows the combined list with the outcome "Merged", and each policy's own entries below |
| macOS firewall | Apple applies the most restrictive settings of all firewall payloads |
| Declarative software updates | Combined by Apple's rules, the longest deferral for example. The panel shows the value that counts |
| macOS privacy access controls | In Device restrictions profiles, matched by app. Only the same app with different settings is a conflict |
| Other Apple payloads | A device can hold several system extensions, single sign-on extensions, content filters or accounts, so they are kept per profile |

For Defender exclusions in other profile types, Microsoft's documentation does not say if they are merged. There, the panel shows them as merged only when Intune reports the setting as succeeded in every profile. Otherwise they stay a conflict.

---

## Comparing Apple Devices

[0.12](https://sastu-insights.com/posts/Setting-Lens-0-12-Why-Does-This-Device-Behave-Differently/) added the comparison with a reference device. On Apple devices, it reported too many differences. If two Macs got the same single sign-on or privacy access setting from two different profiles, it showed up twice: as "Only on reference" and as "Only on this device".

These settings are now paired by app, service or extension. The result is "Same, set by another profile", or "Different" if the value really differs. The CSV export has a new column **Profiles on reference**, and when both devices have the same name, as iPhones often do, the serial number of the reference device is added.

---

## Smaller Changes

- **Load apps** and **Load scripts** can be clicked while the device is still loading. They then read "Apps queued" or "Scripts queued" and load as soon as the profiles are done. Before, the click did nothing.
- A profile you click in **Issues** always opens in **Assignments** and scrolls into view. Before, it closed if it was already open.
- CSV exports name the values of a conflict, "Conflict: 0 \| 10" instead of only "Conflict", and use the same status words as the panel.
- Settings for which the Intune portal only shows a grey dot now read "No status in Intune (8)" instead of "Unknown(8)".

The full list is in the [changelog](https://github.com/SasStu/setting-lens-for-intune/blob/main/CHANGELOG.md).

---

## How to Get It

- **Stores:** installs from [Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/setting-lens-for-intune/mgdllinncocoihfghcaeaegklackdjhj) and the [Chrome Web Store](https://chromewebstore.google.com/detail/setting-lens-for-intune/laffggcndpfiefkcphfdmndahkibldab) update themselves. Edge Add-ons already has 0.12.3, the Chrome Web Store follows after its review.
- **GitHub build:** extract the [latest release](https://github.com/SasStu/setting-lens-for-intune/releases/latest) over your existing folder and select **Reload** on the extension's card.
- **New here?** The [launch article](https://sastu-insights.com/posts/The-GPResult-I-Missed-in-Intune-Introducing-Setting-Lens/#before-you-start-the-app-registration) covers the app registration, the install options and the rollout with Intune.

If the panel marks a filter that is fine, or misses one that is not, please open an [issue on GitHub](https://github.com/SasStu/setting-lens-for-intune/issues). The assignments with their filter modes and what the device really got are enough to start with.

---

## References

- [Troubleshoot assignment filters: filter mode and conflict resolution](https://learn.microsoft.com/en-us/intune/fundamentals/filters/troubleshoot)
- [How conflicts between app intents are resolved](https://learn.microsoft.com/en-us/intune/app-management/deployment/assign-groups#how-conflicts-between-app-intents-are-resolved)
- [Antivirus policy: policy merge for settings](https://learn.microsoft.com/en-us/intune/intune-service/protect/endpoint-security-antivirus-policy)
- [Apple's schema for software update settings](https://github.com/apple/device-management/blob/release/declarative/declarations/configurations/softwareupdate.settings.yaml)
- [Sherlock Intune and the case of the not applying filters](https://sastu-insights.com/posts/Sherlock-Intune-And-the-Case-of-the-not-applying-filters/)
- [Setting Lens changelog](https://github.com/SasStu/setting-lens-for-intune/blob/main/CHANGELOG.md)
- [Setting Lens 0.12.2: Why Does This Device Behave Differently?](https://sastu-insights.com/posts/Setting-Lens-0-12-Why-Does-This-Device-Behave-Differently/)

*Setting Lens for Intune is an independent project and is not affiliated with or endorsed by Microsoft.*
