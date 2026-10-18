# Features

## Accounts & passwords
Store the service name, username/email, password, URL, and notes for each account. Search by name, username, or URL. Copy the username or password with one tap; a copied password is cleared from the clipboard automatically after 30 seconds.

## Password generator
Generate strong random passwords (6–64 characters) using `SecureRandom`. Choose character types (uppercase, lowercase, digits, symbols) and optionally exclude look-alike characters (I, l, 1, O, 0). A strength meter shows an entropy estimate.

## Secure notes
Free-form notes whose content is stored encrypted.

## Tasks, subtasks & reminders
A task list with subtasks (checklists). A task auto-completes when all its subtasks are checked. Optional reminders fire as notifications, survive a reboot, and offer a "Mark done" action from the notification.

## Password expiry & notifications
Set an expiry per account — a fixed interval (30/60/90/180/365 days) or a specific date. A notification appears 2 days before a password expires and again once it has expired. Accounts expiring soon are marked orange; expired ones are marked red.

## Breach check
Check a password or email against known data breaches. See [[Breach Check]].

## Backup & restore
Export everything to a single encrypted `.svbk` file and restore it on the same or another phone. See [[Backup and Restore]].

## Privacy & protection
- Screenshots and screen recording are blocked (`FLAG_SECURE`); content is hidden in the Recent Apps list.
- The app auto-locks after 30 seconds in the background.
- All data stays on the device; the only internet access is the breach check you trigger.
