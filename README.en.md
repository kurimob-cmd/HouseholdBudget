# HouseholdBudget

[English](README.en.md) | [日本語](README.md)

A household budget app that runs entirely in the browser, with no server. All data is stored in your browser (localStorage) and is never sent anywhere.

The app UI is available in Japanese and English — use the "日本語 / EN" toggle in the header to switch. (Stored data, such as category names and CSV files, stays in its original format regardless of the display language.)

**App: https://kurimob-cmd.github.io/HouseholdBudget/** (source: [index.html](index.html))

## Usage

Just open `index.html` in a browser. If you enable GitHub Pages, you can also open it from a URL (data is stored separately for each browser you open it in).

## Screens

- **Add**: Register the date (defaults to today), category (defaults are the Japanese 食費 "Food", 外食費 "Dining Out", 遊興費 "Entertainment", 服飾費 "Clothing", 雑費 "Miscellaneous" — category names are stored as-is and are not translated — plus your own), a tag (past tags appear as suggestions), the amount, and the payment method (Cash / Card / Points). Entries can also be edited and deleted
- **Monthly Summary**: Monthly total, breakdowns by category and by payment method, and a daily cumulative chart. For the current month, it shows an in-progress figure ("as of day N") and a pace comparison against the same day of the previous month
- **Compare Months**: Pick months to compare totals side by side in a category × month table
- **Categories**: Add and rename categories (renaming also updates past entries). Categories used by entries cannot be deleted; only unused categories can be deleted

## CSV Export

The "Export CSV" button in the top right downloads all entries as a CSV file (date, category, tag, amount, payment method). Useful as a backup or for analysis in a spreadsheet.

## CSV Import

The "Import CSV" button in the top right reads a file in the same format as CSV export. After loading a file, you choose how to import it:

- **Add**: Appends to your current data. Rows that exactly match an existing entry (date, category, tag, amount, and payment method) are skipped as duplicates (this is the normal choice when receiving data from someone you share with)
- **Replace**: **Deletes all current data and replaces it with the file's contents.** A confirmation alert appears before it runs. Export a backup CSV first if needed

Rows with an incompatible format are skipped, and the counts are shown in the result.

## Sharing data with someone else

Sharing is designed around manual hand-off, with no server involved:

1. The sender exports a file with "Export CSV" and sends it via LINE, email, etc.
2. The receiver picks that file with "Import CSV" and imports it with "Add"

If both of you register entries, doing this in both directions merges your data. Even if the same entry is imported twice by accident, duplicates are skipped automatically. Note that using "Replace" would erase the other person's entries, so always use "Add" when sharing.

## Notes

- Data is stored in the browser's localStorage. If you clear your browser data, your entries will be lost too, so back up with CSV export from time to time
- Opening the app from a different location (a different URL or file) uses a different storage area, so data does not carry over
