# Fakt-utils 2.4.2

Open, check, edit and convert electronic invoices on your own computer. Fakt-utils reads **Factur-X PDFs** and **CII or UBL invoices** saved as `.xml`.

> Fakt-utils was called Peppol-utils until 2.3.3. Only the name changed: your settings and recent files carry over, and the Windows setup upgrades an installed Peppol-utils.

- **Validate** against EN 16931, Peppol BIS, XRechnung, Factur-X and France CTC rules, and jump from each finding to its line.
- **Edit** the XML and save it safely.
- **Convert** UBL to CII and CII to UBL.
- **Make a Factur-X / ZUGFeRD PDF** from a CII or UBL invoice, or a ZUGFeRD XRECHNUNG PDF for German public buyers.
- **Visualize** any invoice as a readable page.
- **Look up** a Peppol participant, or search the Peppol Directory by name.
- **Create a test invoice** (beta) for one of seven countries, with fictional companies.
- **Anonymize** an invoice before you share it.

![An open invoice: the Overview on the left, the rendered invoice on the right.](docs/images/invoice-tab.png)

## Contents

- [Install](#install)
- [Open](#open)
- [Validate](#validate)
- [Edit and save](#edit-and-save)
- [Convert](#convert)
- [Peppol lookup and Directory search](#peppol-lookup-and-directory-search)
- [Make a test invoice](#make-a-test-invoice)
- [Anonymize](#anonymize)
- [Shortcuts](#shortcuts)
- [Themes](#themes)
- [Privacy](#privacy)
- [Troubleshooting](#troubleshooting)
- [License](#license)

## Install

| System | Download | Needs |
| --- | --- | --- |
| Windows x64 | [Microsoft Store](https://apps.microsoft.com/detail/9n5h0wng3qsj) (recommended, updates itself) or `Fakt-utils-<version>-windows-x64-setup.exe` from the [latest release](https://github.com/Duclevn/Fakt-utils-release/releases/latest) | Nothing else |
| macOS (Apple Silicon), Linux (x64, ARM64) | `fakt-utils-<version>.jar` from the [latest release](https://github.com/Duclevn/Fakt-utils-release/releases/latest) | Java 25.0.5.1 or newer; on a Mac, its ARM64 build |

Start the JAR with `java -jar fakt-utils-<version>.jar`. `About` > `Check for updates…` tells you when a newer version is out.

<a href="https://apps.microsoft.com/detail/9n5h0wng3qsj"><img src="https://get.microsoft.com/images/en-us%20dark.svg" alt="Get it from Microsoft" width="200"></a>

## Open

![The start screen with the main commands and the recent files.](docs/images/start-screen.png)

On the start screen, choose `Open invoice` (`Ctrl+O`) or one of your last three files.

`Overview` shows the main data, the seller and the buyer: name, VAT ID (or tax number), country and Peppol participant ID. Hover over a label for its business term. The tabs beside it show:

- `Original PDF`: the PDF as you received it (Factur-X only).
- `XML`: the invoice data, which you can edit.
- `Visualize from XML`: a page drawn from the XML. Scripts other than Latin, Greek and Cyrillic show as `?` there; the XML keeps them.

## Validate

Press `F5` or click `Validate`. The arrow on the button chooses the rules:

- `Auto`: the rules in force for the format and profile that the invoice declares. A newer release registered before its start date can be chosen under `Select version`.
- `France CTC`: the same, plus the France CTC rules. Under `Select version` you can choose the earlier France CTC release 1.3.1. For a Factur-X PDF, 1.3.1 uses the French rules of 1.3.1 for CII invoices, because France CTC has had rules made for Factur-X only since 1.4-04; the Factur-X rules stay those of today. The EN 16931 rules stay those of today, so 1.3.1 here means today's EN 16931 rules plus the French rules of 1.3.1.

For a Factur-X / ZUGFeRD PDF, the PDF itself is checked too. Factur-X (France) and ZUGFeRD (Germany) are the same format under two names. The PDF rules are those in force on the day you validate: Factur-X 1.10 / ZUGFeRD 2.6 from 4 January 2027. When both the seller and the buyer are in Germany, the German exceptions apply and some PDF findings become warnings.

![The findings of a validation, listed under the invoice.](docs/images/validation-drawer.png)

- Select a finding to see its line in the XML and the full message. `F8` goes to the next one.
- If an element is missing, the editor shows where it belongs. Your XML is not changed.
- `rules not run` means that the XML does not match its schema (XSD), so some business rules were not checked. Correct the `XSD` errors and validate again: more findings can follow.
- If your receiver still uses older rules, choose them in `Select version`.
- After an edit, the result is `Out of date` until you validate again.

![The editor shows where the missing seller name belongs.](docs/images/missing-element-ghost-line.png)

## Edit and save

Edit in the `XML` tab. `Ctrl+F` finds, `Ctrl+H` replaces, `Pretty print` indents, and the arrows beside the line numbers collapse elements.

`Ctrl+S` replaces the original after asking you; `File` > `Save as…` writes a copy. **No backup is made.** The app validates before it saves. If there are errors, you can review them, cancel or `Save anyway`. If a file cannot be saved safely, the original stays as it was.

If only the Factur-X structure of a PDF is broken, use `⋯` > `Repair PDF container…` in the validation panel. It writes a separate file.

## Convert

The `Convert` menu never changes your invoice:

| Command | Result |
| --- | --- |
| `UBL to CII`, `CII to UBL` | The converted XML in a new tab, where you can validate and save it |
| `To Factur-X / ZUGFeRD PDF` | A new PDF file made from a CII or UBL invoice. It carries the invoice as CII XML, and its pages are those of `Visualize from XML` |
| `To ZUGFeRD XRECHNUNG PDF` | The same, with the ZUGFeRD profile XRECHNUNG that German public buyers take. The invoice must already meet XRechnung 3.0 |

**A conversion cannot keep everything.** `UBL to CII`, for example, keeps only one reference to an earlier invoice. The app compares both documents and lists the values it finds missing. Validate the result before you use it.

- Factur-X MINIMUM and BASIC WL invoices have no lines, so they cannot become UBL.
- A UBL invoice cannot become a Factur-X PDF if it has sub-lines, lines that refer to other invoice lines or to an earlier invoice, prepaid payment details, or references to several earlier invoices.
- The PDF may name another specification than your invoice: EN 16931 for Peppol BIS, Factur-X EXTENDED for France EXTENDED-CTC-FR, XRechnung 3.0 for a ZUGFeRD XRECHNUNG PDF. The app tells you.
- `To ZUGFeRD XRECHNUNG PDF` takes a Peppol BIS, EN 16931, XRechnung or Factur-X BASIC / EN 16931 invoice, never an extension, MINIMUM or BASIC WL. An invoice that names an older XRechnung release becomes XRechnung 3.0 and must meet its rules. It fills nothing in: if the invoice lacks what XRechnung needs, such as the buyer reference (Leitweg-ID) or the seller's contact, the app lists the rules it fails. Add the values in the `XML` tab and convert again. France does not take the XRECHNUNG profile.

## Peppol lookup and Directory search

Press `Ctrl+L`, type and press Enter:

- **A participant ID**, such as `0225:123456789`, is checked live in Production and Test. You see its registration, document types and endpoints.
- **A name or VAT number** searches the Peppol Directory. Click a result to check it live.

`Peppol lookup` beside the seller or buyer checks that party directly.

In the `XML` tab, select a value and right-click it for `Copy`, `Paste` and a Peppol lookup. If its line has a four-digit `schemeID`, as in `<ram:URIID schemeID="0225">123456789</ram:URIID>`, the app checks `0225:123456789` live. Other text searches the Directory. Nothing is sent before you choose the command.

| Live lookup | Directory search |
| --- | --- |
| ![A participant registered in Production and Test, with its document types.](docs/images/peppol-lookup.png) | ![Directory results for "Peppol".](docs/images/peppol-directory-search.png) |

The Directory can be out of date, and not every participant is in it. A failed lookup does not mean that the participant is unregistered: try again.

`Tools` > `Peppol code lists` opens the OpenPeppol code lists v9.8, offline.

## Make a test invoice

`File` > `New test invoice (beta)` (`Ctrl+N`) makes a sample invoice or credit note for Belgium, France, Germany, Italy, Poland, Spain or the United Kingdom. For Germany it can also be a ZUGFeRD XRECHNUNG PDF. The form makes basic invoices only and is still being developed.

![The New test invoice form with its two sample lines, the fictional companies and the totals.](docs/images/new-test-invoice.png)

1. Choose the country, the format and the process (BT-23). The country sets the fictional seller and buyer, the currency and the VAT rates.
2. Change the two sample lines if you want. `Add discount` and `Add charge` apply to one line or to the whole invoice. The totals follow.
3. Click `Create and open…` and choose where to save the file. It opens and is validated.

To add more information, or a deliberate error, edit the XML by hand afterwards. The companies are invented: use the file for tests only. Italian FatturaPA, Polish KSeF and Spanish Facturae are not available.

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

Choose Light, Dark, Dimmed or Xmas with the button beside the window buttons, or in `Tools` > `Appearance`. Xmas lets snow fall unless you turn off `Falling snow` there. With Windows' `Animation effects` off (Settings > Accessibility > Visual effects), the app shows no falling snow and no motion.

| Dark | Dimmed | Xmas |
| --- | --- | --- |
| ![The Dark theme.](docs/images/dark-theme.png) | ![The Dimmed theme.](docs/images/dimmed-theme.png) | ![The Xmas theme.](docs/images/christmas-theme.png) |

## Privacy

Invoices stay on your computer. The app uses the network only when you start a lookup, a Directory search or a check for updates:

- **A lookup** sends the participant ID to the participant's Peppol service (SMP), and a hash of it through DNS. It also downloads certificate revocation lists over plain HTTP (port 80), as certificate authorities publish them. Those servers see your IP address, but no invoice data.
- **A Directory search** sends your search text, the filters and the results page to directory.peppol.eu and test-directory.peppol.eu.
- **`About` > `Check for updates…`** asks github.com for the number of the newest release. It sends nothing about you, your version or your invoices; GitHub sees your IP address. The app never checks by itself and downloads nothing: a button opens the download page, or the Store page, in your browser.

**Recent files** keeps the paths of your last three invoices in the app's preferences on this computer. Point at a file and click ×, or click `Clear`, to forget them.

## Troubleshooting

- **Version 2.4.0 or 2.4.1 stops responding after `Open the Store page` or a link on the About page:** that is a bug of those versions, fixed in 2.4.2. Close the app and update it in the Microsoft Store app (`Library` > `Updates`), or download the new version yourself.
- **The JAR does not start:** run `java -version`. You need Java 25.0.5.1 or newer.
- **"The native component of Fakt-utils could not start":** ask your administrator to allow `Fakt-utils.exe`, reinstall the app, or use the JAR.
- **Saving fails:** the file may be open in another program, or its folder may be read-only.
- **Every lookup fails:** a firewall may block DNS, HTTPS or port 80.

**Found a problem?** [Open an issue](https://github.com/Duclevn/Fakt-utils-release/issues) with your version (see `About`) and the steps. Never attach a real invoice; use an anonymized copy.

## License

Free for personal and commercial use under the End User License Agreement (`EULA.txt`). `THIRD-PARTY-NOTICES.txt` lists the open-source components. Both come with the app. Fakt-utils is independent and not affiliated with OpenPeppol or any standards body. Its results are not legal or tax advice.
