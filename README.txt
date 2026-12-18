# HAPPII BILLING — Starter App

## Run
Open `index.html` in a modern browser. For install/offline PWA behavior, serve this folder from localhost or HTTPS (service workers do not work from `file://`).

## Included
- GST and Non-GST invoice modes
- Invoice preview and browser print / Save as PDF
- Product/stock list
- Bill history and basic sales/GST totals
- Local device storage
- JSON backup export and restore
- Basic offline cache when hosted over HTTPS

## Important limitations
- This is a starter version, not a finished commercial billing system.
- Data stays in the browser/device. There is no cloud sync, shared multi-device database, login, thermal-printer integration, or automatic stock deduction yet.
- Export backups regularly. Clearing browser data can remove local records.
- GST mode is a calculation/formatting aid only. Use it only with valid GST registration and correct tax classifications, place-of-supply and invoice particulars; verify compliance with an accountant.
- This package is source code, not an APK. To make an Android APK, it must be wrapped/built with Android tooling and tested on a device.
