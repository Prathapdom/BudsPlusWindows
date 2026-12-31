# BudsPlus privacy policy

Last updated: 31 December 2026

BudsPlus is a free Windows app made by Prathap Dominicsavio. This policy says what the app keeps on your PC and what it sends.

**In short:** BudsPlus collects nothing about you and doesn't use the internet. It talks only to your earbuds, over Bluetooth.

BudsPlus is an unofficial app. It is not affiliated with or endorsed by Nothing Technology Limited.

## What it reads

BudsPlus asks Windows for the Bluetooth devices that are already paired with or known to your PC, so that you can pick your earbuds. From the earbuds you connect to, it reads details such as the model, firmware version, battery level and sound settings.

## What it keeps on your PC

BudsPlus keeps one settings file, `settings.ini`, in `%APPDATA%\BudsPlus`. It holds:

- your display and notification settings and window position
- the Bluetooth address of the last earbuds you connected to
- the Bluetooth address and model of each pair you have connected to

There is also a log for troubleshooting, which is off. It is written only if you set the `BUDSPLUS_LOG` environment variable to a file. It then holds the messages exchanged with the earbuds, with their times.

## What it sends

BudsPlus sends commands to your earbuds over Bluetooth, such as a change of noise control. It sends nothing else. It has no account, no advertising, no analytics and no crash reports, and it makes no internet connections.

## How to delete it

Close BudsPlus and delete the `%APPDATA%\BudsPlus` folder, and any log file that you asked for. Removing the app may leave that folder behind.

## Children

BudsPlus isn't aimed at children, and it doesn't ask anyone for their age or other personal details.

## Where you got the app

If you download BudsPlus from GitHub, through winget or from the Microsoft Store, those services handle your data under their own privacy policies.

## Changes to this policy

If BudsPlus starts to handle data differently, this page will be updated before or together with that version, and the date at the top will change.

## Contact

Questions about privacy in BudsPlus: open an issue at https://github.com/Prathapdom/BudsPlusWindows/issues. Issues are public, so please leave out anything private.
