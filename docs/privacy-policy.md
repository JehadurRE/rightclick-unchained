# Privacy Policy for RightClick Unchained

**Last updated:** 22 November 2026  
**Developer:** JehadurRE  
**Extension:** RightClick Unchained (Chrome, Manifest V3), version 1.0.0  
**Source:** [https://github.com/JehadurRE/rightclick-unchained](https://github.com/JehadurRE/rightclick-unchained)

This policy describes what the RightClick Unchained Chrome extension does with data on your computer. It is based on the extension's source code.

## Summary

The extension does not collect, transmit, sell, or share your personal information. It does not contact any server, does not load remote scripts, and does not use analytics or advertising. Settings stay in your browser.

## What the extension does not collect

- Names, email addresses, account credentials, IP addresses, or device identifiers
- Page content, form fields, or password values (these are not stored or sent anywhere)
- A log of every site you visit
- Clipboard text, except for the brief, local use described below
- Analytics, crash reports, or advertising identifiers

The extension JavaScript does not call `fetch`, `XMLHttpRequest`, or other network APIs. It does not embed third-party scripts.

## Data stored on your device

The extension uses `chrome.storage.local` on this browser profile only. It stores:

1. **Preferences** you set in the popup or options page, such as whether unblocking is on, Smart or Absolute mode, and which features (right-click, selection, copy, paste) are enabled.
2. **Per-domain rules** you create or toggle, including the site's hostname, the mode, an enabled flag, and a timestamp.
3. **Local counters** used by the popup's "events unblocked" display: a total count, plus a count keyed by hostname when the content script reports that a blocked action was bypassed (for example a blocked right-click, copy, or a Force Copy / Text Lasso action).

This data does not leave your device. It is not sent to the developer or to any third party. Chrome may sync `chrome.storage.local` only within this browser profile on this computer; the extension does not use `chrome.storage.sync`.

You can export, import, or erase this data from the extension's options page (Backup & Privacy). Uninstalling the extension also removes it.

## Clipboard and page text (used locally, not collected)

When you copy, use **Force Copy**, or use **Text Lasso**, the extension may read the current selection or the visible text in the area you chose and write it to the clipboard on your device, so you can paste it yourself. That text is not stored in `chrome.storage` and is not transmitted.

## Permissions and why they exist

- **storage** — to save the local preferences, domain rules, and counters above.
- **contextMenus** — to add "Toggle Unblock for This Site", "Force Copy Selection", "Launch Smart Text Lasso", and a link to Settings on the browser context menu.
- **Host access (`<all_urls>`)** — so the extension can run on websites that block right-click, selection, copy, or paste, and so the toolbar badge can reflect the current site's rule. The extension does not need this access to send data off the device.

The published manifest also lists `activeTab` and `scripting`. The current source does not call `chrome.scripting` or rely on the temporary `activeTab` grant. Those two entries should be removed before a store update if they are still present.

## Third parties

There are no analytics, advertising, crash-reporting, or other third-party services in the extension. No data is sold or shared.

## Children

The extension is a general-purpose browser tool. It does not knowingly collect data from anyone, including children.

## Changes

If this policy changes, the date at the top will be updated and the revised text will be published at the same URL.

## Contact

Questions about this policy or the extension can be filed as a GitHub issue:  
[https://github.com/JehadurRE/rightclick-unchained/issues](https://github.com/JehadurRE/rightclick-unchained/issues)

Developer profile: [https://github.com/JehadurRE](https://github.com/JehadurRE)
