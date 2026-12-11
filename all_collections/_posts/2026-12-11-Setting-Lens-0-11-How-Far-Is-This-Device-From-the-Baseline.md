---
title: "Setting Lens 0.11: How Far Is This Device From the Baseline?"
date: "2026-12-11T17:12:00+01:00"
author: "Sascha Stumpler"
layout: post
categories:
  - Intune
tags:
  - "Intune"
  - "Security Baselines"
  - "Settings Catalog"
  - "Microsoft Defender"
  - "Microsoft Edge"
  - "Google Chrome"
  - "Browser Extension"
  - "Open Source"
image: /assets/images/2026/12/setting-lens-011-header.jpg
show_image: true
header_title: "What's New in Setting Lens for Intune"
header_cont: "Baseline comparison, better exports and device pages"
---
Ten days ago I introduced [Setting Lens for Intune](https://sastu-insights.com/posts/The-GPResult-I-Missed-in-Intune-Introducing-Setting-Lens/), the side panel that shows every setting a device gets from Intune and which profiles set it. Since then there have been three releases. The biggest news is in 0.11: the panel can now compare a Windows device with a Microsoft baseline template, setting by setting.

None of the new features needs a new Graph permission, so your app registration stays as it is.

**Prefer to watch?** The [short demo on YouTube](https://www.youtube.com/watch?v=I8PAiH-9n0s) shows the baseline comparison, the new exports and the device pages in action.

| Version | Released | What is new |
| --- | --- | --- |
| 0.9.1 | 2026-12-03 | **Multiple profiles** filter chip |
| 0.10.0 | 2026-12-04 | Device pages in Defender, Entra and the Azure portal |
| 0.11.0 | 2026-12-10 | **Compare with template**, exports that hold everything, filters in the HTML report |
{: .nowrap-first .nowrap-second}

---

## Table of Contents

- [Compare a Device With a Baseline](#compare-a-device-with-a-baseline)
- [Exports: Everything, or Only What You Need](#exports-everything-or-only-what-you-need)
- [Follow the Device From Defender and Entra](#follow-the-device-from-defender-and-entra)
- [One Chip for Multiple Profiles](#one-chip-for-multiple-profiles)
- [How to Get It](#how-to-get-it)
- [References](#references)

## Compare a Device With a Baseline

Setting Lens already answered "which profile sets this?". The next question is often "and is that what Microsoft recommends?". Until now that meant opening the baseline next to the device and comparing by hand.

In the **Settings** tab of a Windows device there is now a **Compare with template** list. It offers the active baseline templates in your tenant: Microsoft's security baselines for Windows, Defender for Endpoint, Microsoft 365 Apps, Edge, Windows 365 and more, and Microsoft's CIS template for Windows 11, which is still in preview. You do not need to create or assign a baseline profile for this.

![The Compare with template list with the baseline templates of my lab tenant](/assets/images/2026/12/setting-lens-011-template-list.png)

Pick a template, and each of its settings gets a label:

| Label | What it means |
| --- | --- |
| Same as template | Your profiles configure the recommended value |
| Different from template | Your profiles configure something else; the recommended value is shown below |
| Not set by Intune | No profile sets it |
| Compare manually | The template gives no value, or the panel cannot tell for sure |
{: .nowrap-first}

I compared one of my lab devices with the Windows security baseline, version 26H2. 454 settings are the same, 10 are different, 19 are not set by Intune, and 4 I have to compare myself.

The new filters **Different**, **Not set** and **Compare manually** take you to each group, and they work together with the search and the other chips. **Not set** is the one to look at for gaps, because it lists the settings that none of your profiles touch:

![The Not set filter: settings of the Windows security baseline that no profile sets, with the recommended value](/assets/images/2026/12/setting-lens-011-not-set.png)

**Compare manually** is for the cases the panel does not want to guess. On my device, these are the hardened UNC paths. The setting is a list with two entries, NETLOGON and SYSVOL, and the panel does not decide which of my entries belongs to which entry of the template. It shows both sides, so you can check them yourself:

![The Compare manually filter: the hardened UNC paths for NETLOGON and SYSVOL](/assets/images/2026/12/setting-lens-011-compare-manually.png)

When several profiles set the same setting, each one gets its own label. In this example with test data, three profiles set **Allow Archive Scanning**. Two match the template, and **Contoso Defender strict** is the one that does not:

![Three profiles set Allow Archive Scanning and one of them differs from the template](/assets/images/2026/12/setting-lens-011-multiple-profiles.png){: width="520"}

Three things to keep in mind:

- **It is not a compliance result**, and there is no score. "Different" does not mean better or worse; you may have a good reason for your value.
- **It compares what Intune configures, not what is on the device.** A setting that is "Not set by Intune" can still have the recommended value there, for example as a Windows default.
- **The CIS template is harder to match.** It has only recommendations with a title, no setting IDs and no values. The panel finds the setting by its name and reads the value from the title. Where that is not clear, it says "Compare manually" instead of guessing.

---

## Exports: Everything, or Only What You Need

In the first version, an export held what the panel showed. With a forgotten search term in the box, half of the report was missing. Since 0.11, an export holds **everything that is loaded**, whatever you filter. Three checkboxes in the **Export** menu change that:

![The Export menu with its three checkboxes](/assets/images/2026/12/setting-lens-011-export-menu.png){: width="520"}

| Checkbox | What it does |
| --- | --- |
| Only what the filters show | Limits the export to the current view, as before |
| Only the template comparison | Exports only the settings of the picked template, with the count per label |
| Load Apps, Scripts and remediations first | Loads the sections you have not opened yet, then exports |

They work for all five exports: HTML, Markdown, PDF, copy as Markdown and copy as CSV. **Only the template comparison** gives you a report you can hand to your security team or attach to a ticket. It lists every setting of the template with its label, also the ones that are not set.

The HTML report now also has the same filter chips as the panel. Whoever gets the file can filter for conflicts, errors or differences without having the extension, and printing the report prints what the chips show.

---

## Follow the Device From Defender and Entra

Not every investigation starts in Intune. Since 0.10, the panel can also follow a device you open in **Microsoft Defender**, the **Microsoft Entra admin center** or the **Azure portal**. The device header links to the same device in the other portals:

![The device header with links to Intune, Entra and Defender](/assets/images/2026/12/setting-lens-010-device-links.png){: width="520"}

Each portal is off until you switch it on under **Device pages** in the options, and the browser asks once for access to that site. In Defender, open the device's **Overview** tab first, because that is where the panel finds the Entra device ID. The details are in the [launch article](https://sastu-insights.com/posts/The-GPResult-I-Missed-in-Intune-Introducing-Setting-Lens/#device-pages-in-defender-and-entra).

---

## One Chip for Multiple Profiles

A small one from 0.9.1 that came right out of my Autopatch case: the **Multiple profiles** chip shows only the settings that two or more profiles set, whether their values agree or not. Today that is harmless duplication. It becomes a conflict on the day somebody changes only one of the profiles.

---

## How to Get It

- **Stores:** installs from [Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/setting-lens-for-intune/mgdllinncocoihfghcaeaegklackdjhj) and the [Chrome Web Store](https://chromewebstore.google.com/detail/setting-lens-for-intune/laffggcndpfiefkcphfdmndahkibldab) update themselves. At the time of writing, both stores still offer 0.10; 0.11 follows after their review.
- **GitHub build:** extract the [latest release](https://github.com/SasStu/setting-lens-for-intune/releases/latest) over your existing folder and select **Reload** on the extension's card.
- **New here?** The [launch article](https://sastu-insights.com/posts/The-GPResult-I-Missed-in-Intune-Introducing-Setting-Lens/#before-you-start-the-app-registration) covers the app registration, the install options and the rollout with Intune.

If a comparison looks wrong, or a setting lands in "Compare manually" although the answer looks obvious to you, please open an [issue on GitHub](https://github.com/SasStu/setting-lens-for-intune/issues). The template name and version and the name of the setting are enough to start with.

---

## References

- Video: [Setting Lens for Intune 0.11: Compare a Device with a Microsoft Security Baseline](https://www.youtube.com/watch?v=I8PAiH-9n0s)
- [Changelog](https://github.com/SasStu/setting-lens-for-intune/blob/main/CHANGELOG.md)
- [Compare with template in the README](https://github.com/SasStu/setting-lens-for-intune#compare-with-template)
- Example exports: [HTML](https://settinglens.sastu-insights.com/examples/SettingLens_CONTOSO-PC-001_example.html), [PDF](https://settinglens.sastu-insights.com/examples/SettingLens_CONTOSO-PC-001_example.pdf), [Markdown](https://github.com/SasStu/setting-lens-for-intune/blob/main/docs/examples/SettingLens_CONTOSO-PC-001_example.md)
- [Use security baselines in Intune](https://learn.microsoft.com/intune/intune-service/protect/security-baselines)

*Setting Lens for Intune is an independent project and is not affiliated with or endorsed by Microsoft.*
