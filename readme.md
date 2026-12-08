# Peppol-utils 2.3.0

Open, check, edit and convert electronic invoices on your own computer. Peppol-utils reads **Factur-X PDFs** and **CII or UBL invoices** saved as `.xml`.

- **Validate** against EN 16931, Peppol BIS, XRechnung, Factur-X and France CTC rules, and jump from each finding to its line.
- **Edit** the XML and save it safely.
- **Convert** UBL to CII and CII to UBL, or either to a Factur-X PDF.
- **Visualize** any invoice as a readable page.
- **Look up** a Peppol participant, or search the Peppol Directory by name.
- **Anonymize** an invoice before you share it.

![An open invoice: the Overview on the left, the rendered invoice on the right.](docs/images/invoice-tab.png)

## Install

| System | Download | Needs |
| --- | --- | --- |
| Windows x64 | [Microsoft Store](https://apps.microsoft.com/detail/9n5h0wng3qsj) (recommended, updates itself) or `Peppol-utils-<version>-windows-x64-setup.exe` from the [latest release](https://github.com/Duclevn/Peppol-utils-release/releases/latest) | Nothing else |
| macOS (Apple Silicon), Linux (x64, ARM64) | `peppol-utils-<version>.jar` from the [latest release](https://github.com/Duclevn/Peppol-utils-release/releases/latest) | Java 25 or newer; on a Mac, its ARM64 build |

Start the JAR with `java -jar peppol-utils-<version>.jar`.

<a href="https://apps.microsoft.com/detail/9n5h0wng3qsj"><img src="https://get.microsoft.com/images/en-us%20dark.svg" alt="Get it from Microsoft" width="200"></a>

## Open

On the start screen, choose **Open invoice** (`Ctrl+O`) or select a file from **Recent files**. You can also make a test invoice, look up a Peppol participant, browse the bundled code lists, or open **All commands** (`Ctrl+Shift+P`). `Overview` shows the main data, the seller and the buyer. The tabs beside it show the `Original PDF` (Factur-X only), the `XML` and `Visualize from XML`, a page drawn from the XML. In that page, scripts other than Latin, Greek and Cyrillic show as `?`; the XML keeps them.

## Make a test invoice

`File` > `New test invoice (beta)` (`Ctrl+N`) makes a sample invoice or credit note for Belgium, France, Germany, Italy, Poland, Spain or the United Kingdom. The form makes basic invoices only and is still being developed.

![The New test invoice form with its two sample lines, the fictional companies and the totals.](docs/images/new-test-invoice.png)

1. Choose the country, the format and the process (BT-23). The country sets the fictional seller and buyer, the currency and the VAT rates.
2. Change the two sample lines if you want. `Add discount` and `Add charge` apply to one line or to the whole invoice. The totals follow.
3. Click `Create and open…` and choose where to save the file. It opens and is validated.

To add more information, or a deliberate error, edit the XML by hand afterwards. The companies are invented: use the file for tests only. Italian FatturaPA, Polish KSeF and Spanish Facturae are not available.

## Validate

Press `F5` or click `Validate`. The arrow on the button chooses the rules:

- `Auto`: the latest rules for the format and profile that the invoice declares.
- `France CTC`: the same, plus the France CTC rules.

For a Factur-X PDF, the PDF itself is checked too.

![The findings of a validation, listed under the invoice.](docs/images/validation-drawer.png)

- Select a finding to see its line in the XML and the full message. `F8` goes to the next one.
- If an element is missing, the editor shows where it belongs. Your XML is not changed.
- If your receiver still uses older rules, choose them in `Select version`.
- After an edit, the result is `Out of date` until you validate again.

![The editor shows where the missing seller name belongs.](docs/images/missing-element-ghost-line.png)

## Edit and save

Edit in the `XML` tab. `Ctrl+F` finds, `Ctrl+H` replaces, `Pretty print` indents, and the arrows beside the line numbers collapse elements.

`Ctrl+S` replaces the original after asking you; `File` > `Save as…` writes a copy. **No backup is made.** The app validates before it saves. If there are errors, you can review them, cancel or `Save anyway`. If a file cannot be saved safely, the original stays as it was.

If only the Factur-X structure of a PDF is broken, use `⋯` > `Repair PDF container…` in the validation panel. It writes a separate file.

## Convert

Choose `UBL to CII` or `CII to UBL` in the `Convert` menu. The result opens in a new tab, where you can validate and save it. Your invoice is not changed. A conversion cannot keep everything: `UBL to CII`, for example, keeps only one reference to an earlier invoice. The app compares both documents and lists the values it finds missing. Factur-X MINIMUM and BASIC WL invoices have no lines, so they cannot become UBL.

`To Factur-X PDF…` makes a Factur-X PDF from a CII or UBL invoice and saves it as a new file. The PDF carries the invoice as CII XML, and its pages are the ones `Visualize from XML` draws from that XML. A PDF made from a Peppol BIS invoice names EN 16931 as its specification, and one made from a France EXTENDED-CTC-FR invoice names Factur-X EXTENDED. The app tells you when that happens. A UBL invoice is refused when it has sub-lines, lines that refer to other invoice lines or to an earlier invoice, prepaid payment details, or references to several earlier invoices, because the PDF would not hold them. Other values that are missing are listed. Validate the PDF before you use it.

## Peppol lookup and Directory search

Press `Ctrl+L`, type and press Enter:

- **A participant ID**, such as `0225:123456789`, is checked live in Production and Test. You see its registration, document types and endpoints.
- **A name or VAT number** searches the Peppol Directory. Click a result to check it live.

`Peppol lookup` beside the seller or buyer checks that party directly.

| Live lookup | Directory search |
| --- | --- |
| ![A participant registered in Production and Test, with its document types.](docs/images/peppol-lookup.png) | ![Directory results for "Peppol".](docs/images/peppol-directory-search.png) |

The Directory can be out of date, and not every participant is in it. A failed lookup does not mean that the participant is unregistered: try again.

`Tools` > `Peppol code lists` opens the OpenPeppol code lists v9.8, offline.

## Anonymize

`Tools` > `Save anonymized copy…` replaces names, addresses, identifiers, bank accounts, references and notes. Amounts, dates and item names stay, so **read the copy before you send it**. A Factur-X PDF gets new pages drawn from the anonymized XML.

## Shortcuts

`Ctrl+Shift+P` opens the command palette, which finds every command. Type `#` to search the Peppol codes, or `@` to start a lookup.

| Keys | Action |
| --- | --- |
| `Ctrl+Shift+P` | Command palette |
| `Ctrl+O` / `Ctrl+S` / `Ctrl+Shift+S` | Open / save / save as |
| `Ctrl+N` | New test invoice (beta) |
| `F5` | Validate |
| `F8` / `Shift+F8` | Next / previous finding |
| `Ctrl+F` / `Ctrl+H` | Find / replace in the XML |
| `Ctrl+Shift+[` / `Ctrl+Shift+]` | Collapse / expand an XML element |
| `Ctrl+L` | Search Peppol |
| `Ctrl+=` / `Ctrl+-` / `Ctrl+0` | Larger / smaller / normal size |
| `Esc` | Cancel the running operation |

![The command palette over an open invoice.](docs/images/command-palette.png)

## Themes

Choose Light, Dark, Dimmed or Xmas with the button beside the window buttons, or in `Tools` > `Appearance`.

| Dark | Dimmed | Xmas |
| --- | --- | --- |
| ![The Dark theme.](docs/images/dark-theme.png) | ![The Dimmed theme.](docs/images/dimmed-theme.png) | ![The Xmas theme.](docs/images/christmas-theme.png) |

## Privacy

**Recent files** keeps up to three invoice paths in this computer’s app preferences, newest first. Opening the app or displaying the list reads only those stored paths. The app checks a listed file when you choose it. If the file is missing, its entry is removed. Use the × beside a file or **Clear** to forget paths. A path longer than the preferences value limit stays in the list for the current session only.

Invoices stay on your computer. The app uses the network only when you start a lookup, a Directory search or a check for updates:

- **A lookup** sends the participant ID to the participant's Peppol service (SMP), and a hash of it through DNS. It also downloads certificate revocation lists over plain HTTP (port 80), as certificate authorities publish them. Those servers see your IP address, but no invoice data.
- **A Directory search** sends your search text, the filters and the results page to directory.peppol.eu and test-directory.peppol.eu.
- **`About` > `Check for updates…`** asks github.com for the number of the newest release. It sends nothing about you, your version or your invoices; GitHub sees your IP address. The app never checks by itself and downloads nothing: a button opens the download page, or the Store page, in your browser.

## Troubleshooting

- **The JAR does not start:** run `java -version`. You need Java 25 or newer.
- **"The native component of Peppol-utils could not start":** ask your administrator to allow `Peppol-utils.exe`, reinstall the app, or use the JAR.
- **Saving fails:** the file may be open in another program, or its folder may be read-only.
- **Every lookup fails:** a firewall may block DNS, HTTPS or port 80.

**Found a problem?** [Open an issue](https://github.com/Duclevn/Peppol-utils-release/issues) with your version (see `About`) and the steps. Never attach a real invoice; use an anonymized copy.

## License

Free for personal and commercial use under the End User License Agreement (`EULA.txt`). `THIRD-PARTY-NOTICES.txt` lists the open-source components. Both come with the app. Peppol-utils is independent and not affiliated with OpenPeppol or any standards body. Its results are not legal or tax advice.
