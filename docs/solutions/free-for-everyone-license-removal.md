---
module: Licensing (removed), Organizer, Settings, Auto-Organize, Website
tags: [licensing, pricing, free, paywall, website]
problem_type: product_decision
---

# Free for Everyone: Removing Licensing

## Decision
On 2026-12-06 Declutter Mac became free for everyone. The 2-free-folder-sort quota, 15-day trial, 2 GB free cleaning allowance, and $3.99 lifetime unlock were all removed.

## What changed
- Deleted `Sources/TidyMacCore/Licensing/` (`LicenseProvider`, `LocalLicenseProvider`, `DodoLicenseClient`) and `LicenseActivationTests`.
- Folder Organizer: removed the sort-count badge, the `canSortFolder()` check before applying moves, and the paywall sheet.
- Settings: removed the "License & Edition" section.
- Auto-organize: removed `AutoOrganizeSettingsStore.isAllowed(by:)`. Auto-organize now runs whenever it is enabled, both in-app and from the `--scheduled-run` LaunchAgent.
- Removed the unused `trial.*` localization keys from all 8 languages, and `AppState.trialDaysRemaining` / `freeAllowanceUsed`.
- Website: removed the Dodo Payments checkout, $3.99 pricing, and the "Enter your lifetime key" install step. The pricing card now says $0 / free forever.

## Notes
- Existing users may still have the old `TidyMac*` license keys in UserDefaults (`TidyMacFolderSortsCount`, `TidyMacLifetimeLicenseKey`, and others). Nothing reads them any more, so they are harmless.
- The Dodo Payments product still exists on the payment provider's side. Disable it there so nobody can buy a key that no longer does anything.
