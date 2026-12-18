# Personal Finance Dashboard

A lightweight, single-page finance dashboard that runs in your browser.

## Privacy model
- The repository contains generic code and zero personal account balances.
- Financial entries are saved in the browser's local storage on the device where you use the dashboard.
- The app does not send your entered balances to a server or sync them between devices.
- Local storage is not encrypted. Anyone with access to your unlocked browser profile may be able to inspect it.
- Use **Export backup** to save a JSON copy and **Import backup** to restore it on another device or browser.

## Use
Open `index.html` in a modern browser. Internet access is required for the optional live Bitcoin spot-price lookup. The app tries public price endpoints and stores the last successful spot price locally.

## Important
This is a personal tracking and projection tool, not a bank connection, tax system, or investment recommendation. Check your own statements and assumptions.