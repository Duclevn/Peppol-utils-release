# Peppol-utils 2.2.0 User Guide

Peppol-utils opens an electronic invoice on your computer. You can read it, edit its XML, validate it, convert it between UBL and CII, save it, look up the buyer's or seller's Peppol registration, and search the Peppol Directory.

It opens a **Factur-X PDF** (a PDF that carries the invoice XML) or a standalone **`.xml`** invoice in CII or UBL syntax.

## Install

Peppol-utils runs on Windows, macOS and Linux. Every download is the same app.

### Windows

- **Microsoft Store (recommended).** Install [Peppol-utils from Microsoft Store](https://apps.microsoft.com/detail/9n5h0wng3qsj). Microsoft Store handles updates. No Java is needed.

  <a href="https://apps.microsoft.com/detail/9n5h0wng3qsj"><img src="https://get.microsoft.com/images/en-us%20dark.svg" alt="Get it from Microsoft" width="200"></a>

- **Installer.** Download `Peppol-utils-<version>-windows-x64-setup.exe` from the [latest release](https://github.com/Duclevn/Peppol-utils-release/releases/latest) and run it. Start Peppol-utils from the Start menu. No Java is needed.

Both are for Windows x64.

### macOS and Linux

Download `peppol-utils-<version>.jar` from the [latest release](https://github.com/Duclevn/Peppol-utils-release/releases/latest). Install Java 25 or newer, then run `java -jar peppol-utils-<version>.jar`. It runs on macOS (Apple Silicon, with an ARM64 build of Java) and Linux (x64 and ARM64). The same file also runs on Windows x64 if you prefer it to the Store app or the installer.

## Open an invoice

Click `Open invoice`, choose `File` > `Open...`, or press `Ctrl+O`. In Windows you can also right-click a `.pdf` or `.xml` file and choose `Open with` > `Peppol-utils`.

Opening an invoice never validates it and never uses the network.

## The window

On Windows systems that support the combined title bar, the app icon, File, Tools and About menus, Peppol search field, theme button and window buttons share one bar. Drag an empty part of the bar to move the window, or double-click it to maximize or restore the window.

![The window with the Overview and the invoice rendered from its XML.](docs/images/invoice-tab.png)

The row at the top shows your file, its format, `Saved` or `Unsaved`, and the `Convert` and `Validate` buttons. Each result you create with `Convert` gets a tab in that row after your file, with a dot while it is unsaved and a `×` to close it. Below the row are the Overview and Document panels. With the Peppol lookup open, it sits beside the Document panel in a wide window and takes its place in a narrow window; the search field in the title bar stays and shows the same text as the panel's field.

- `Overview`: invoice number, type, date, amounts, seller, buyer, and the detected format, profile and validation rules (VESID).
- `Document`: has tabs `Original PDF` (a Factur-X file only), `XML` and `Visualize from XML`. A standalone XML opens on `Visualize from XML`. The PDF and the rendering show all pages in one column: scroll through them, and the arrows jump to the previous or next page. The zoom (`−`, percentage, `+`) is at the right of the tab row; above 100% the page grows past the card and scrolls sideways. On the `XML` tab the same row holds `Save` (enabled when there are unsaved changes, like `Ctrl+S`), `Pretty print`, `Copy` (the whole XML), Find and the text size of the XML. When the card is narrow, the page controls fold into `⋯` (`More page controls` for the PDF; for the rendering it also holds `Render again` and `Save PDF as…`). The `XML` tab's controls fold the same way into `More XML tools`: Find and Replace first, then the text size.

## Command palette

Press `Ctrl+Shift+P`, or choose `Tools` > `Command palette…`, to reach every command from the keyboard. Type a few letters, choose with the up and down arrows and press Enter. `Esc` closes the palette.

- Letters find a command: `val` lists the two ways to validate, `ubl` the conversions, `theme` the themes. The commands you used last come first. A command that cannot run now is dimmed and says why, for example `Open an invoice first`.
- `#` searches the Peppol code lists that come with the app: `#0225` or `#siret`. Enter opens the code on the `Peppol code lists` page.
- `@` starts a Peppol lookup: `@0225:123456789` looks up a participant ID, and `@company name` searches the Peppol Directory. Nothing is sent while you type, only when you press Enter. The result opens in the Peppol lookup panel.

![The command palette over an open invoice, listing commands with their shortcuts.](docs/images/command-palette.png)

## Light, Dark, Dimmed and Xmas themes

The button at the right end of the title bar, beside the window buttons, shows the current theme: a sun for **Light**, a moon for **Dark**, a half-filled circle for **Dimmed** and a tree for **Xmas**. Click it and choose a theme. **Tools > Appearance** has the same list. You can also type `theme` in the command palette. **Dimmed** uses Monokai Dimmed greys across the window, including the title bar, with blue XML tags and gold attributes. Light is the default; its Document panel (the XML, the PDF and the rendering) has a dark ground. The window remembers your choice the next time you open Peppol-utils. PDF pages and **Visualize from XML** keep their white paper. Windows High Contrast takes precedence while it is on: the button is then unavailable, and your chosen theme returns when you turn High Contrast off.

![The Dark theme, with a UBL invoice converted to CII.](docs/images/dark-theme.png)

![The Dimmed theme, with a UBL invoice validated.](docs/images/dimmed-theme.png)

**Tools > Appearance > Xmas** is a festive version of the Light theme: a cranberry top bar with frosted pines, gold bells and Santa's sleigh, pine-green accents on a warm snow-white ground, gold `Validate` and `Open invoice` buttons, a string of lights over the status bar and, while no invoice is open, a winter scene with a snowman. Error, warning and success colours are the same as in Light. Snow falls in the top bar and on the start screen; turn it off with **Tools > Appearance > Falling snow**. The snow moves only when Windows' *Animation effects* are on (**Settings > Accessibility > Visual effects**) and stays still otherwise, and it pauses while the window is minimized or another window is in front.

![The Xmas theme, with a UBL invoice validated.](docs/images/christmas-theme.png)

## The XML tab

`Visualize from XML` draws the invoice from its XML as a readable PDF with the header, seller and buyer, invoice lines, VAT breakdown, totals and payment details. The PDF can include a payment QR code when the XML has the required payment details. Labels and country names are in English, and dates read like `19 Aug 2025`. Characters outside the Latin, Greek and Cyrillic scripts, such as Japanese or Arabic, show as `?` in the rendering. The XML itself is unchanged.

The `XML` tab of the Document card holds the invoice XML. Edit it directly, save your changes with `Save` (or `Ctrl+S`), indent it with `Pretty print`, search with `Ctrl+F` (the search bar floats over the top right corner of the editor and does not move the text), or copy it all with `Copy`. `Ctrl+H`, or the arrow to the left of the search field, adds a `Replace` field: `Replace` changes the selected match and moves to the next one (the first press only selects the next match), and `Replace all` changes every match at once, so one `Ctrl+Z` undoes it. Searching ignores upper and lower case, and the replacement is put in exactly as typed. The Replace controls are off while the XML cannot be edited. Edits stay unsaved until you save (see below), and `Visualize from XML` shows how your edits render: after an edit it draws the invoice again from the XML as it is now, so `Save PDF as…` never saves an older version. `Ctrl+Z` undoes your edits, never back to another invoice you had open.

To hide the inside of an element, a long start tag or a comment, click the arrow between its line number and its text. The line then ends in `⋯`; click that or the arrow to open it again. `Ctrl+Shift+[` collapses the element at the caret and `Ctrl+Shift+]` opens the one on its line. `Collapse all elements` and `Expand all elements` are in the command palette. Collapsing only changes what you see: `Save`, `Copy` and `Validate` use the whole XML, and the line numbers stay. Find and the findings open a collapsed element when they lead into it, and a collapsed line shows the mark of the findings inside it. An element of more than 3,000 lines has no arrow.

## Validate

Click `Validate`, or press `F5`. It validates the document whose tab is selected in the top row: your invoice, or a result of `Convert`. Each document keeps its own result, and selecting its tab shows it again. Its arrow picks the rule set:

- `Auto`: the rules that the invoice declares for its syntax and profile, for example EN 16931, Factur-X, XRechnung or Peppol BIS. France PPF Flux 1 and Flux 10 documents are checked here too.
- `France CTC`: the `Auto` rules plus the latest matching France CTC rule set. Flux 1 and Flux 10 use the same rules under either selection.

For a Factur-X PDF, validation also checks the PDF container and PDF/A-3.

The result appears in the validation line at the bottom: `Passed`, `Passed with warnings · 5 warnings` or `Failed · 2 errors`, with the rule set and the time while the drawer is closed. The drawer opens by itself, just tall enough for its findings, up to five lines; click the line to close or open it again. Drag its top edge (it turns blue under the mouse), or the empty middle of its header, to make it taller or shorter, and it keeps that height.

`Auto` runs the latest rules for the invoice's syntax and profile. After a run, the drawer's blue `Select version` list names the rules that ran, for example `EN 16931 CII 1.3.17 (latest)`. If your receiver's Peppol access point has not installed the newest rules yet, choose its version in that list: the invoice is validated again with it and the list turns yellow. Later runs of that invoice keep that version until you choose the latest again. Only versions included in the app are listed (every Peppol BIS and XRechnung version; older Factur-X and France CTC versions are left out). Changing the rule set or opening another invoice goes back to the newest.

![The validation drawer listing findings in a table.](docs/images/validation-drawer.png)

- The drawer is a table with one line per finding: its rule ID, message, element and XML line. With several validation sets (for example France CTC) the findings are grouped under one header per set. The chips `All`, errors and warnings filter the list.
- On the original invoice tab, select a finding (click it, or use the arrow keys) and the XML tab opens on its line, with a **finding card** under it, marked by a red bar on its left for an error and a yellow one for a warning: the full message, the element, the allowed values when the validator gives them, and `Technical details` (collapsed) for the validator's own data. `F8` and `Shift+F8` go to the next and previous finding, `Enter` moves into the card, and `Esc` closes it. A finding that has no place in the XML opens under its row instead, with a note saying why.
- `Copy report` and `Copy finding` put the text on the clipboard.
- After any edit to the XML, even one you undo, the result is marked `Out of date` until you validate again. A restored report also shows `Out of date` if it used a different validation profile. After you save the original invoice, the drawer shows the result of the save's own check (the `Auto` rules, run on the XML that was written), and its findings still lead to their lines.

### A missing element

On the original invoice tab, when a finding is about a business term that is not in the XML (for example `BT-27 Seller name`), the XML tab shows a **ghost line** where that element belongs: a line outside the text with the expected start tag and `Missing: BT-27 Seller name · BR-06`. It is light red for an error and light yellow when only warnings point there; the `Missing` tag in the drawer and on the card takes the same colour. Selecting the finding puts its card under that line. Nothing is added to your XML.

![A ghost line for the missing seller name (BT-27), with the finding in the drawer.](docs/images/missing-element-ghost-line.png)

## Convert

The `Convert` menu works on the XML of the selected tab, including unsaved edits. Each result opens in its own tab; your invoice is not changed.

- `UBL to CII` and `CII to UBL` change the syntax.

An item that cannot run for the selected XML is greyed out and says why. In a result tab, use `Pretty print` or `Save as...`, or close it with the `×` beside its name. `Validate` checks the result itself; select a finding to highlight its XML location, or place the caret where a missing element belongs. Read the message in the drawer. Finding cards and ghost lines are available only on the original invoice tab. Saving a result keeps its existing validation report and stale status. `Ctrl+S` (`File > Save changes`) asks where to save a result the first time and then saves to that file; `Save as...` always asks. Neither ever writes over your invoice or another file open in the app.

## Save

With your invoice's tab selected, choose `File > Save changes`, click `Save` in the XML tab, or press `Ctrl+S`. The app asks `Replace the original invoice?`. Choose `Save changes` to replace it, or `Cancel`. To keep the original and write a copy, use `File > Save as…`. Saving makes no backup, so keep your own copy of important invoices.

Saving is strict:

- The XML is validated first with the `Auto` rules. For a PDF, the XML is put back into the PDF and the rewritten PDF is checked again before it replaces the original.
- If the XML has errors, the app lists them and offers `Review findings`, `Save anyway` or `Cancel`. For a Factur-X PDF, `Save anyway` is possible only when the XML is well-formed and the PDF container stays valid. For a standalone XML file, `Save anyway` writes your XML as it is, even when it is not well-formed (useful for test files); the app cannot open such a file again, so keep it open until it is fixed.
- If the file cannot be saved safely, the original is left as it was.

If only the PDF's Factur-X container is invalid, open the drawer and choose `⋯` > `Repair PDF container…`. It writes a separate `-repaired.pdf`.

## Save an anonymized copy

To prepare an anonymized invoice for sharing, for example in a bug report, choose `Tools` > `Save anonymized copy…` and pick where to save it.

- Names, addresses, contacts, identifiers, bank accounts, document numbers, references and notes are replaced by placeholder values. Amounts, tax rates, currencies, countries, dates, quantities, item names and the profile stay. Validation findings can change after anonymization.
- An XML invoice (CII or UBL) is saved as XML. A Factur-X PDF is saved as a new Factur-X PDF whose page is drawn from the anonymized XML; the original pages are not kept, because they show the real names. Choose `XML invoice (*.xml)` in the save dialog to save only the anonymized XML.
- The copy never replaces the open invoice. Before it writes, the app checks that no name, address or identifier it replaced is still in the copy as a whole value, and makes no copy if one is.
Look through the copy before you send it: text the rules keep, such as item names, is not replaced, so a name written there stays.

## Peppol lookup and Directory search

Check whether a participant is registered on the Peppol network, or find one by name.

- Click `Peppol lookup` beside the Seller or Buyer in the `Overview`, or type in the top bar's `Search Peppol` field (`Ctrl+L`) and press Enter.
- A participant ID such as `0225:123456789` is looked up live. The panel checks Production and Test separately (each card says `Registered` or `Not registered`) and shows the invoice document types the participant publishes and their endpoints, plus the Business Card when there is one.
- Any other text, such as a company name or a VAT number, searches the Peppol Directory at directory.peppol.eu for Production and test-directory.peppol.eu for Test. `All countries` and `Receives invoices` under the field narrow the search. Changing a filter reruns the last search. New text in the field waits for Enter or Search. Each result shows the country, published name, participant ID and document type count. The `Billing invoice` label can also cover credit notes and formats such as Factur-X. The copy button beside a result copies its participant ID. A check mark and a `Copied` note at the foot of the panel confirm it. `Show 20 more` loads the next results. The Directory serves the first 1,000 of a search.
- Click a result to look it up live. `‹ Directory results for …` takes you back to the list without searching again.
- When a participant ID is registered on neither network, `Search the Peppol Directory for …` searches its value: the participant may be registered under another scheme.
- A Seller or Buyer without a usable participant ID shows `Search Directory` instead of `Peppol lookup` when the invoice gives its name. It puts the name in the field; nothing is sent until you press Search.

Directory results are what participants last published to the Directory, which can lag behind their SMP, and not every participant publishes there. The results say so. For live data, open a result or look up the exact participant ID.

![The Peppol lookup panel showing Peppol Directory results for "Peppol", with the note that they come from the Directory.](docs/images/peppol-directory-search.png)

![The Peppol lookup panel showing a participant registered in Production and Test, with its document types.](docs/images/peppol-lookup.png)

A result says what was published, not that delivery works. A lookup or search that fails (no internet, a firewall) is not the same as an unregistered participant: try again. When the Directory asks you to wait, the panel says when to search again. Every lookup queries the network again; nothing is cached. A firewall that blocks the plain HTTP downloads of certificate revocation lists (see Privacy) can also make a lookup fail.

## Peppol code lists

`Tools` > `Peppol code lists` opens the OpenPeppol code lists v9.8, which come with the app and need no internet: document types, participant identifier schemes (for example `0009` SIRET or `0208` Belgian KBO), processes, transport profiles and SPIS use cases.

- Type in the search box to filter the list; every word must match. The lists next to it filter by state (`Active`, `Deprecated`, `Removed`) and, depending on the list, by category, community, country or scheme. The country filter reads the code with its name, for example `DE - Germany`, and the details card names the country the same way, so searching for `germany` also finds the German schemes.
- Select a row to see all its details. `Copy` (or `Ctrl+C` in the table) copies the code. A document type links to its processes, and a process to the document types that use it.
- `Ctrl+Tab` and `Ctrl+Shift+Tab` move to the next or previous list, and `Ctrl+F` goes to the list's search box.
- `Deprecated` means: do not use it for new documents; it is still accepted until it is removed.
- `Esc` clears the search when the search box has focus and contains text. Otherwise, `Esc` closes the page. Click `Close` to return to your invoice at any time.

## Privacy

Invoices are processed on your computer only. The app uses the network only when you start a Peppol lookup or a Peppol Directory search. A lookup uses the participant identifier you type or the seller's or buyer's electronic address when you use that party's `Peppol lookup` button. The Peppol SML is asked, through DNS, for a name made from a hash of the identifier, and the participant's SMP receives the identifier. A Directory search sends the search text, the country and `Receives invoices` filters, and the requested results page to the Peppol Directory (directory.peppol.eu and test-directory.peppol.eu). `Search Directory` on a party only puts its name in the field. The name is sent when you submit the search. Nothing else from the open invoice is sent. The app has no other online feature. Point at or click the shield at the end of the lookup field for its privacy details.

To check that the certificates of a participant's SMP have not been revoked, a lookup also downloads the certificate revocation lists that those certificates name, for example from `c.pki.goog`. Certificate authorities publish these signed lists over plain HTTP (port 80) because an HTTPS download would itself need a revocation check, so the app cannot use HTTPS for them. The requests hold no invoice data, but the authority's server sees your IP address and the time of the lookup. If your firewall blocks port 80 to that host, the lookup can fail.

## License

Peppol-utils is free to use, for personal and commercial purposes. It is licensed to you under the End User License Agreement, `EULA.txt`: the Windows installer shows it before installing and puts it in the application folder, and the jar carries it under `META-INF/legal/`. `THIRD-PARTY-NOTICES.txt`, next to it, lists the open-source components Peppol-utils contains and their licenses. Peppol-utils is an independent tool, not affiliated with OpenPeppol or any standards body, and its results are information, not legal or tax advice.

## Shortcuts

| Keys | Action |
| --- | --- |
| `Ctrl+Shift+P` | Command palette: every command, Peppol codes (`#`) and lookups (`@`) |
| `Ctrl+O` / `Ctrl+S` | Open / save |
| `F5` or `Ctrl+Enter` | Validate |
| `Ctrl+F` / `Ctrl+H` | Search / search and replace in the XML |
| `Ctrl+Shift+[` / `Ctrl+Shift+]` | Collapse / expand the XML element at the caret |
| `Ctrl+L` | Peppol search field |
| `Ctrl+=` / `Ctrl+-` / `Ctrl+0` | Larger / smaller / normal interface |
| `Esc` | Cancel the running operation |

## Troubleshooting

- **The jar does not start:** run `java -version`; Peppol-utils needs Java 25 or newer.
- **"The native component of Peppol-utils could not start":** Peppol-utils could not start its invoice worker. If a security policy blocks `Peppol-utils.exe`, ask your administrator to allow it. You can also reinstall the app or use the universal JAR.
- **Save fails:** read the message. Common causes are invalid XML, a file open in another program, or a read-only folder.

## Report a problem

Open an issue at [github.com/Duclevn/Peppol-utils-release/issues](https://github.com/Duclevn/Peppol-utils-release/issues) with your version (`About` > `About Peppol-utils`), what you did and what you saw. Do not attach real customer invoices; use an anonymized copy (`Tools` > `Save anonymized copy…`).
