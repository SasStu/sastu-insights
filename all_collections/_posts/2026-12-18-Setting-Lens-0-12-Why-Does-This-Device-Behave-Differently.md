---
title: "Setting Lens 0.12.2: Why Does This Device Behave Differently?"
date: "2026-12-18T08:00:00+01:00"
author: "Sascha Stumpler"
layout: post
categories:
  - Intune
tags:
  - "Intune"
  - "Troubleshooting"
  - "Settings Catalog"
  - "Windows Update"
  - "Microsoft Edge"
  - "Google Chrome"
  - "Browser Extension"
  - "Open Source"
image: /assets/images/2026/12/setting-lens-012-header.jpg
show_image: true
header_title: "Setting Lens 0.12.2: Works on Mine"
header_cont: "Compare a device with a reference device"
---
"It works on my laptop, but not on hers." Every Intune admin knows this ticket. Both devices are in the same groups, or so everybody thinks, and somewhere between them there is one setting, one profile or one assignment that is different. Finding it meant two portal tabs and a lot of scrolling.

With 0.12.2, [Setting Lens for Intune](https://sastu-insights.com/posts/The-GPResult-I-Missed-in-Intune-Introducing-Setting-Lens/) compares the device you have open with a **reference device**: setting by setting, profile by profile, assignment by assignment. In [0.11](https://sastu-insights.com/posts/Setting-Lens-0-11-How-Far-Is-This-Device-From-the-Baseline/) the panel learned to compare a device with a Microsoft baseline template. Now the other side of the comparison can be a real device.

As before, there is no new Graph permission, so your app registration stays as it is.

A customer rollout this week added three more things to this release: an easier setup, a zoom for the panel and buttons that look like buttons. More on that [below](#feedback-from-a-customer-rollout).

**Prefer to watch?** The [short demo on YouTube](https://www.youtube.com/watch?v=EViC-5KDoJw) shows the device comparison in action.

---

## Table of Contents

- [Pin a Reference Device](#pin-a-reference-device)
- [Labels and Filters](#labels-and-filters)
- [Profiles and Assignments, Too](#profiles-and-assignments-too)
- [Export the Comparison](#export-the-comparison)
- [Smaller Changes and a Fix for Update Profiles](#smaller-changes-and-a-fix-for-update-profiles)
- [Feedback from a Customer Rollout](#feedback-from-a-customer-rollout)
- [How to Get It](#how-to-get-it)
- [References](#references)

## Pin a Reference Device

There are two ways to get a comparison.

**One click.** Open the device that works, then open the device with the problem in the Intune admin center. Under the blue "Another device is open" bar there is now an orange area: **Use as reference and compare**. It pins the device that is shown, loads the new one and compares them. You can click it while the first device is still loading; the panel then waits for it.

![The orange area offers to compare the new device with the device that is shown](/assets/images/2026/12/setting-lens-012-compare-offer.png){: width="420"}

**By hand.** **Use as reference**, a new button in the device header, pins the open device once it has fully loaded. Open any other device of the same platform, and **Compare with** picks the reference device by itself. You can still switch to a baseline template or to None; the pin stays.

While a device is pinned, a bar above the header names it with the time it was loaded, and offers **Reload** and **Unpin**. The reference only lives in the panel's memory. Close the panel, and it is gone; nothing about it is stored.

The comparison only makes sense within one platform, so the orange area is not offered for a macOS device while a Windows device is shown. If you open a device of another platform while a reference is pinned, the bar says so, and the pin waits for the next device of its platform.

---

## Labels and Filters

Every setting of the open device gets a label, and below the row you see the reference device's side: its value, status, profiles and groups.

![Comparing CONTOSO-PC-002 with the reference device CONTOSO-PC-001: one setting has a different value](/assets/images/2026/12/setting-lens-012-reference-settings.png){: width="420"}

| Label | What it means |
| --- | --- |
| Same | Same value and, where both devices report a final status, the same status |
| Different | Another value, or a conflict on only one of the two devices |
| Different status | Same value, but another final status, for example Succeeded on one and Not applicable on the other |
| Only on reference | The reference device has the setting, this device does not |
| Only on this device | The other way round |
| Not compared | The data of one device is incomplete, so the panel cannot tell |
{: .nowrap-first}

Two rules make the labels trustworthy:

- **Missing data is never a difference.** If a profile could not be read or a section is not loaded yet, the setting is "Not compared", not "Only on reference". Otherwise one failed Graph call would look like a missing profile.
- **Secrets stay secret.** A secret value is masked in the panel, and it is never compared either.

When the two devices have different primary users, the count line says so. User settings can then differ for that reason alone.

Every label is also a filter, and **All differences** shows them all at once except Same and Not compared. The filters work together with the search and the chips you already know, such as **Conflicts**, **Errors** or **Multiple profiles**.

**Start with Different.** A device that reports little, or has not synced for a while, has many settings whose status is still open or not applicable. If those counted as "Different", the two or three settings that are really configured differently would get lost in between. That is why Different status is a label of its own: **Different** is about what is configured, **Different status** only about what the device reported for it.

---

## Profiles and Assignments, Too

A setting that is missing usually has a reason one level up: the device does not get the profile. So the comparison does not stop at settings. Profiles and every entry in **Assignments** are matched by their Intune ID and get the same labels, by assignment and reported state. **Apps** and **Scripts and remediations** load for the reference device as well when you open them.

![The Assignments tab with the same filter group: the compliance policy applies on both devices, but reports another state](/assets/images/2026/12/setting-lens-012-reference-assignments.png){: width="420"}

The filter group also shows in **Assignments** and **Issues**. You choose the comparison in **Settings**, and a filter picked in one tab is picked in all three. In **Issues**, the panel says how many issues the filter hides, while the counters at the top keep counting everything.

This works for the baseline templates from 0.11 too. With a template picked, **Different** in Assignments shows the profiles whose own value differs from the template. With two profiles setting the same setting, only the one that differs shows up.

---

## Export the Comparison

All exports carry the labels and name the reference device. In the **Export** menu, **Only the device comparison** takes the place of "Only the template comparison" and limits the report to the settings of the two devices. The HTML report has the same filter group as the panel, so whoever opens the file can jump straight to the differences without having the extension:

![The HTML report of a device comparison with its filter group](/assets/images/2026/12/setting-lens-012-report.png)

That is the report I would attach to the ticket: "this is the working device, this is the broken one, here are the three settings that differ". An [example report](https://settinglens.sastu-insights.com/examples/SettingLens_CONTOSO-PC-002_device-comparison_example.html) with test data shows the result.

Keep in mind what it is not: **not a compliance result**, and there is no score. The panel compares what Intune configures and reports for the two devices, not what is actually set on them.

---

## Smaller Changes and a Fix for Update Profiles

- **Load apps** and **Load scripts** are now buttons in the device header. They load those sections of Assignments without leaving the tab you are on.
- **Fixed: update profiles.** Feature update, quality update and driver update profiles that target the device, and their settings, used to show only with the **Show not reported** chip, because Intune's device report never has a status for them. They now show by default, and the profile says that Intune reports no status for its type.

---

## Feedback from a Customer Rollout

This week I rolled out Setting Lens at one of my longest-standing customers. Watching admins set it up and use it for the first time is the best review a tool can get, and they had three clear points. All three are in this release.

**The setup was hard to follow.** The Setup steps listed the Graph permissions in one block, and it was not clear which ones are optional. Now every permission has its own line, in the options page and in the README. The optional ones are grouped by the section that needs them: Apps and App protection, Scripts and remediations, and Enrollment. A click on a permission name selects all of it, so you can paste it into the app registration without picking it out by hand. The options page also marks **Save** with a ring and "Unsaved changes" as long as a change is not saved, so nobody closes the page and wonders why nothing happened. Undo the change, and the mark goes away.

**There was no zoom.** The browser zoom does not reach the side panel, and on a high resolution screen or a projector the text was too small. The panel now zooms on its own: **Ctrl** and **plus**, **minus** or **0** (**Cmd** on a Mac), or **Ctrl** and the mouse wheel, in steps from 80% to 150%. Like the theme, the size is kept per browser.

**The buttons did not look like buttons.** **Expand all**, **Collapse all** and **Export** were plain text, and people missed them. They now have an outline, and so do the toolbar buttons of the HTML report. They also line up with the filter chips and the search box.

The privacy policy now names the zoom level next to the theme as the only things kept in local storage.

Thank you to the team for the honest feedback. If you have the same kind of feedback, an [issue on GitHub](https://github.com/SasStu/setting-lens-for-intune/issues) is all it takes.

---

## How to Get It

- **Stores:** installs from [Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/setting-lens-for-intune/mgdllinncocoihfghcaeaegklackdjhj) and the [Chrome Web Store](https://chromewebstore.google.com/detail/setting-lens-for-intune/laffggcndpfiefkcphfdmndahkibldab) update themselves. Edge Add-ons already has 0.12.2, the Chrome Web Store follows after its review.
- **GitHub build:** extract the [latest release](https://github.com/SasStu/setting-lens-for-intune/releases/latest) over your existing folder and select **Reload** on the extension's card.
- **New here?** The [launch article](https://sastu-insights.com/posts/The-GPResult-I-Missed-in-Intune-Introducing-Setting-Lens/#before-you-start-the-app-registration) covers the app registration, the install options and the rollout with Intune.

If two devices come out "Different" where you are sure they are the same, or the other way round, please open an [issue on GitHub](https://github.com/SasStu/setting-lens-for-intune/issues). The name of the setting and the label you got are enough to start with.

---

## References

- [Changelog](https://github.com/SasStu/setting-lens-for-intune/blob/main/CHANGELOG.md)
- Video: [Setting Lens for Intune 0.12: compare a device with a reference device](https://www.youtube.com/watch?v=EViC-5KDoJw)
- [Compare with a reference device in the README](https://github.com/SasStu/setting-lens-for-intune#compare-with-a-reference-device)
- Example device comparison: [HTML](https://settinglens.sastu-insights.com/examples/SettingLens_CONTOSO-PC-002_device-comparison_example.html), [PDF](https://settinglens.sastu-insights.com/examples/SettingLens_CONTOSO-PC-002_device-comparison_example.pdf), [Markdown](https://github.com/SasStu/setting-lens-for-intune/blob/main/docs/examples/SettingLens_CONTOSO-PC-002_device-comparison_example.md)
- [Setting Lens 0.11: How Far Is This Device From the Baseline?](https://sastu-insights.com/posts/Setting-Lens-0-11-How-Far-Is-This-Device-From-the-Baseline/)

*Setting Lens for Intune is an independent project and is not affiliated with or endorsed by Microsoft.*
