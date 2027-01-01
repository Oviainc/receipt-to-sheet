# Receipt to Sheet

Receipt to Sheet turns a receipt photo or pasted receipt text into a checked expense sheet row with CSV export, for small businesses and solo operators.

![Preview of the tool: an expense sheet with three receipt rows and a totals row](assets/preview.svg)

**Try it:** https://oviainc.github.io/receipt-to-sheet/

## What we built

We built this tool for the pile every small business knows: paper receipts in a drawer, in a glove box, in a coat pocket, each one a small expense the books need and nobody wants to type. Here a receipt becomes a row in under a minute, and the sheet is ready to download whenever the books need it.

With this tool, we:

- Open on a **fictional demo business**, Verano Studio, whose three fictional receipts already sit extracted as rows on the sheet, under a plainly labelled banner, so the totals and the CSV download already have something to work on; one click clears the demo permanently and starts empty
- Add a receipt **photo** and read its text on the device where the browser supports it (the Tesseract.js reading engine runs in the page, loaded from a public content network), or **paste the receipt text** directly; the photo itself is never stored and never leaves the device
- **Extract the receipt into one sheet row**: store, date, an items summary, subtotal, a first tax column, a second tax column, total, payment method and category, read from the receipt text in English, French or Spanish, with comma or point decimals
- Keep **fields a receipt does not show empty, never invented**: a missing tax line leaves its tax column empty, a receipt with no date leaves the date empty, and every figure on the sheet can be checked against the paper before the row goes anywhere
- Keep **every cell on the sheet editable in place**: select a cell and type to correct it, add a row by hand, or delete a row; the totals row re-sums the subtotal, the two tax columns and the total from the rows as they stand
- **Keep the currency on the row**: every receipt row carries its own three-letter currency code, filled from the receipt when the receipt names one and left blank when the receipt does not, and the code travels in the CSV and the JSON backup
- **File every receipt under its month**, read from the date already on its row, with no change to how the record is stored: a month picker above the sheet shows one month at a time or all months, a summary strip gives each month its receipt count, subtotal, taxes and total, and picking a month narrows the sheet, the at a glance figures and the totals row to that month; editing a row date re-files the row at once, and a receipt with no date sits in a plainly labelled No date group, last in the list
- **Flag the receipt that may be on the sheet twice**: two rows with the same store, the same date, the same total and the same currency are listed in a Duplicate check section with the amount counted extra, and a row that matches one already on the sheet is flagged the moment it is extracted; the check only flags, a person decides, and nothing is removed or merged, because two real purchases can match
- **Read the sheet back by category**: a By category section groups every row by the category written on it, with the receipt count, subtotal, taxes and total in each category and each category’s share of the sheet total, largest first; a row with no category written on it stands in its own group, so uncategorised spending is a number read at the close, not a surprise in it
- **Read the sheet back by store**: a By store section groups every row by the store written on it, with the receipt count, subtotal, taxes and total at each store and each store’s share of the sheet total, largest first; a row with no store written on it stands in its own group, so spending with no store on record is a number read at the close, not a missing name in it
- **Read the sheet back by payment method**: a By payment section groups every row by the payment method written on it, with the receipt count, subtotal, taxes and total paid each way and each method’s share of the sheet total, largest first; a row with no payment method written on it stands in its own group, so spending with no way of paying on record is a number read at the close, not a gap found in it
- **Read the sheet back by currency**: a By currency section groups every row by the currency written on it, with the receipt count, subtotal, taxes and total in each currency, each total in that currency only and never added to another, most receipts first; a row with no currency written on it stands in its own group, so spending with no currency on record is a number read at the close, not a silent addition to a total it does not belong to
- **Check the sheet for completeness**: a Completeness check section reads every row back by what it is still missing, counting the rows missing each essential field, store, date, items, subtotal, total, category, payment method and currency, and the rows that carry them all, so an incomplete row is a number read at the close, not a gap found by the bookkeeper
- **Read the sheet back by month**: a By month section groups every row by the month its date falls in and by the currency written on it, with the receipt count, its share of the receipts on the sheet, the subtotal, the taxes and the total in each month and currency, each total in that currency only and never added to another, newest month first; a row with no date on it stands in its own group at the close, and a row with no currency written on it stands apart in its month, so spending with no date or no currency on record is a number read at the close, not a silent addition to a month or a total it does not belong to
- **Read the sheet back by year**: a By year section groups every row by the year its date falls in and by the currency written on it, with the receipt count, its share of the receipts on the sheet, the subtotal, the taxes and the total in each year and currency, each total in that currency only and never added to another, newest year first; a row with no date on it stands in its own group at the close, and a row with no currency written on it stands apart in its year, so spending with no date or no currency on record is a number read at the close, not a silent addition to a year or a total it does not belong to
- **Download the sheet as CSV at any time**: the whole sheet, or the month on view when a month is picked, one row per receipt, accountant-ready columns, and a totals row, ready for bookkeeping; the file name carries the month when a single month is downloaded (for example receipt-to-sheet-2026-12.csv)
- Export and import a **JSON backup** of everything, in the same family format the other OVIA tools use, so the record can move to another device or between tools
- Work in the full OVIA language set from one **76-language picker**, with exports and the CSV headings written in English, French, or Spanish

## Who we built it for

Small businesses, trades, field crews, studios and solo operators who spend real money on paper receipts every week and hand the pile to a bookkeeper, an accountant, or a spreadsheet at the end of the month, in one language or in three.

## Languages, properly

The interface carries the full OVIA language set: a **76-language picker**, English as the source, the French and Spanish interface wording written by hand, and the other 73 languages running through the same translate flow as the OVIA site. The extraction reads receipt text in **English, French and Spanish** from the start, including the tax labels those languages print, IVA included on Spanish receipts, and the CSV headings and the sheet wording are written in **English, French, or Spanish**, in the hand-set language chosen. Nothing here is passed through word-for-word machine translation in those three languages.

## How the moat works

- **Your data accumulates here.** Every receipt checked into the sheet adds to a structured expense archive: stores, dates, categories, taxes and totals that can be searched, summed and handed over. That growing record is a switching cost no shoebox of paper can match.
- **Language depth is the niche.** Global expense tools read English receipts and treat French and Spanish ones as an afterthought. We read all three from the start, comma decimals included, with the two tax columns kept apart the way the receipts print them, and the interface carries 76 languages.
- **The weekly expense routine is the habit.** Receipts arrive every week, and the sheet is where they land: scan, check, download. A tool that sits in the weekly rhythm stays.
- **Categories are where the money story is read.** A sheet that only sums everything says what was spent, never on what. The By category view reads the accumulated rows back by the category on each one, so the biggest categories, and the rows still carrying no category at all, are visible at every close, and the categories the Ledger Estimate import books against are checked before the rows leave.
- **Stores are where the money concentrates.** A sheet that only sums everything says what was spent, never where. The By store view reads the accumulated rows back by the store on each one, so the stores carrying the most spending, and the rows still carrying no store at all, are visible at every close, ready for the monthly supplier reading and for matching against the statement.
- **Payment methods are where the statement match happens.** A sheet that only sums everything says what was spent, never how it was paid. The By payment view reads the accumulated rows back by the payment method on each one, so the total paid on each card or account, and the rows still carrying no method at all, are visible at every close, ready to filter and compare against the bank and card statements.
- **Currencies are never added together.** A total that mixes currencies is a number in no currency at all. The By currency view reads the accumulated rows back by the currency on each one, so what was spent in each currency stands in that currency, ready to match against the statement that was charged in it, and the rows still carrying no currency at all are visible at every close instead of hiding inside a mixed total.
- **Time is read back, not totalled.** A single total for the whole sheet flattens time, and a slow month hides inside a busy one. The By month view reads the accumulated rows back by the month each date falls in, split by currency, so each month stands against the month before in the same layout at every close, and the rows still carrying no date at all stand apart instead of being filed into a month they do not belong to.
- **Years are closed from the record, not from memory.** A single total for the whole sheet flattens the years into each other, and a receipt filed in the wrong year changes two years at once. The By year view reads the accumulated rows back by the year each date falls in, split by currency, so each year stands against the year before in the same layout at every close, ready to hand to the books as the year it belongs to, and the rows still carrying no date at all stand apart instead of being filed into a year they do not belong to.
- **What is missing is named, not discovered.** A record that cannot say who was paid, when, for what, how much, or how it was paid is a question waiting at the close. The Completeness check reads the accumulated rows back field by field, so the rows still missing a store, a date, their items, a subtotal, a total, a category, a payment method or a currency are visible at every close, while the purchase is still fresh enough to complete.
- **A duplicate caught is money counted once.** The same receipt arrives by photo, by paper and by email, and each route can land it on the sheet again. The duplicate check reads the rows already on the sheet, so the longer the archive grows, the more the check has to compare against.
- **Nothing invented is the trust.** A scanner that guesses a figure poisons the books quietly. Here an unread field stays empty and visible, so the sheet can be trusted row by row, and the check takes seconds because only the doubtful cells need eyes.
- **The sheet travels.** The CSV drops into the bookkeeping work in Ledger Estimate, and the same rows move by the shared JSON backup format, so a receipt captured on a phone can end the month in the books without being typed twice.

## Integration with the other tools

The CSV from this sheet drops straight into the bookkeeping work in **Ledger Estimate**, where bills, payments and statements are kept. The expense totals on this sheet feed the same record that **Quote Invoice Chase** chases payment for, so money out and money owed sit in one story. Rows move between tools by CSV and by the shared JSON backup format.

## Local-first and private

There is no account and no server for the record. Everything is stored only in the browser's local storage on the device where it is used. Receipt photos are read on the device and are never stored or sent anywhere by this tool. One honest exception: when a language outside the three hand-set ones is picked, the interface text runs through the same translate flow as the OVIA site, which can call a web translation service for the interface wording only, never for receipt data. Export a backup regularly, and import it on another device whenever needed.

## Honest limits

OCR accuracy depends on the photo: a sharp, flat, well-lit receipt reads well, and a faded or crumpled one can read badly. Photo reading also depends on the browser; where the reading engine is unavailable or a read fails, the app says so plainly and the pasted-text path still works. Extraction is a draft for checking, not a final ledger: the sheet is built so every extracted row is checked by the user, cell by cell, before export.

## Use it

Open the tool, add a receipt photo or paste the receipt text, extract, check the row on the sheet, and download the CSV whenever the books need it. No sign-up step stands in the way.

## The managed version: Get Paid and Stop Leaking

We built Receipt to Sheet as the free front door to **Get Paid and Stop Leaking**, the OVIA system for money in and money out. The sheet stays free either way, and the record stays yours. When the weekly pile of receipts outgrows a hand-checked sheet, the managed system takes the same rhythm over: receipts read as they arrive, rows checked and filed, expense totals ready for the books, and the follow-up on money owed running beside it. The system is simply there when the work is better handed over.

## Licence

MIT, see `LICENSE`.
