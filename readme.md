# Fakt-utils 2.4.3

Open, validate, edit and convert e-invoices offline. Fakt-utils reads **Factur-X / ZUGFeRD PDFs** and **CII or UBL invoices** saved as `.xml`.

[Install](#install) · [Check an invoice](#check-an-invoice) · [Edit and save](#edit-and-save) · [Convert](#convert) · [Peppol](#peppol-lookup) · [Test invoice](#make-a-test-invoice) · [Anonymize](#anonymize) · [Shortcuts](#shortcuts) · [Privacy](#privacy) · [Help](#troubleshooting)

## Install

| Your computer | Get Fakt-utils |
| --- | --- |
| Windows x64 | [Install from Microsoft Store](https://apps.microsoft.com/detail/9n5h0wng3qsj) for automatic updates. No separate Java installation is needed. |
| macOS (Apple Silicon), Linux (x64 or ARM64), Windows x64 | [Download the universal JAR](https://github.com/Duclevn/Fakt-utils-release/releases/download/v2.4.3/fakt-utils-2.4.3.jar). Install Java 25.0.5.1 or newer for your system. On a Mac, choose ARM64. |

Run this command in the folder where you downloaded the JAR.

```sh
java -jar fakt-utils-2.4.3.jar
```

Use **About → Check for updates** to check for a [newer release](https://github.com/Duclevn/Fakt-utils-release/releases/latest). If you used Peppol-utils, your settings and recent files carry over.

## Check an invoice

1. Choose **Open invoice** (`Ctrl+O`) or pick a file from **Recent files**. You can also [create a sample](#make-a-test-invoice).
2. Check the parties and amounts in **Overview**. Choose **Visualize from XML** to read the invoice as a page. For a hybrid PDF, compare it with **Original PDF**.
3. Click **Validate** (`F5`). **Auto** uses the rules in force for the invoice’s format and profile. For a hybrid PDF, Fakt-utils also checks the PDF itself.
4. Select a warning or error to read the full message. When a line is available, the **XML** tab takes you there. Use `F8` and `Shift+F8` to move between findings.

![An XRechnung invoice with one warning below the XML. Overview stays on the left and the optional Peppol lookup is open on the right.](docs/images/validation-drawer.png)

*This invoice passed with one warning. Select **BR-DE-TMP-32** to review the delivery date on line 93.*

### Read the results

| You see | What to do |
| --- | --- |
| **Passed** or **Passed with 1 warning** | The checks found no errors. Review any warnings before sharing the invoice. |
| **Errors** | Select a finding, correct the XML and press `F5` to check your changes. |
| **Missing** | The editor marks where the element belongs. Add it in **XML** and validate again. |
| **Rules not run** | Fix the **XSD** errors in the XML structure first. Press `F5` again to run the remaining checks. |
| **Out of date** | The XML or validation profile changed. Choose **Validate again** for a current report. Copied findings and **Copy previous report** include the reason. |

Drag the top edge of the results to resize them. You can also maximize the list while keeping **Overview** visible.

Use **All sets** to filter findings or **Copy report** to copy the results. In a narrow window, look for these commands under **⋯** (More validation actions).

<details>
<summary><strong>Choose a different rule set or run France CTC checks</strong></summary>

- **Auto** recognizes profiles such as EN 16931, Peppol BIS and XRechnung. For additional French checks, use the arrow beside **Validate** and choose **France CTC**. Both options recognize Flux 1 and Flux 10 automatically.
- If several versions are available, open **Rule set** in the results. Select the version your receiver uses. Validation runs again automatically. **Older** and **newer** compare it with the default.
- With **France CTC 1.3.1**, only the French rules change. The base EN 16931 or Factur-X checks stay current. For a Factur-X PDF, version 1.3.1 uses the French CII rules.
- PDF checks follow the validation date and the parties’ countries. When both parties are in Germany, some PDF issues count as warnings.

</details>

## Edit and save

Choose **XML** to edit. Use `Ctrl+F` to find text, `Ctrl+H` to replace it and **Pretty print** to indent the XML. A dot on a document tab marks unsaved changes.

> [!IMPORTANT]
> To keep the original, choose **File → Save as** (`Ctrl+Shift+S`) and pick a new name. **Save changes** (`Ctrl+S`) asks before replacing the original. **There is no backup.**

Fakt-utils validates before saving. Choose **Review findings** to inspect errors. **Save anyway**, when available, can leave invalid XML in the file. If only the PDF container needs repair, choose **⋯ → Repair PDF container** in the results to create a separate file.

## Convert

Select the document tab you want to convert and open **Convert**. Conversion uses your current edits and leaves the source file untouched.

| Choose | What you get |
| --- | --- |
| **UBL to CII** or **CII to UBL** | A new XML tab. Validate it and save it as an `.xml` file. |
| **To Factur-X / ZUGFeRD PDF** | A new PDF with embedded CII XML and pages drawn from that XML. |
| **To ZUGFeRD XRECHNUNG PDF** | A PDF for German public buyers. The invoice must meet XRechnung 3.0. |

**Review any missing values or profile changes before using the result.** For example, UBL to CII keeps only one reference to an earlier invoice. Open the output and validate it.

<details>
<summary><strong>Why is a conversion unavailable?</strong></summary>

- Factur-X MINIMUM and BASIC WL have no invoice lines to convert to UBL.
- Both PDF options reject UBL with sub-lines, line references to other lines or invoices, prepaid payment details or references to several earlier invoices.
- The XRECHNUNG option excludes extensions, MINIMUM and BASIC WL. If a required value is missing, such as the buyer reference or seller contact, add it in **XML** and try again.

</details>

## Peppol lookup

Choose **Tools → Peppol lookup** (`Ctrl+L`). Opening the panel sends nothing. Type a value and press `Enter`.

| What you enter | What happens |
| --- | --- |
| Participant ID, such as `0225:123456789` | A live lookup checks **Production** and **Test** separately. Select an environment to see registration, supported documents and endpoints. |
| Company name or VAT number | The Peppol Directory lists matches. Filter by country or **Billing invoice** for Peppol BIS Billing 3.0 UBL invoices. Open a result to check it live. |

In **Overview**, **Peppol lookup** next to a seller or buyer runs a live check immediately. **Search Directory** fills in the name and waits for you to press **Search**.

The Directory can lag behind or omit participants. A failed lookup leaves registration unknown. Try again later.

<details>
<summary><strong>Small windows, XML selections and offline code lists</strong></summary>

- In a narrow window, lookup temporarily replaces the document. Validation or **Review findings** brings the document back. Press `Ctrl+L` to return to your search. **Card** and **Documents** open the business card and document types.
- In **XML**, select a value and right-click for a Peppol lookup. A four-digit `schemeID` on the line can supply the ID prefix.
- **Tools → Peppol code lists** opens the bundled OpenPeppol lists offline.

</details>

## Make a test invoice

1. Choose **File → New test invoice (beta)** (`Ctrl+N`). Select a country, format, process and **Invoice** or **Credit note**.
2. Edit the sample lines, discounts or charges. Enter dates as `YYYY-MM-DD`. **Go to field** takes you to an invalid entry.
3. Choose **Create and open** and save the file. Fakt-utils opens and validates it automatically.

**Use these files for testing only.** The country sets the fictional parties, currency and available VAT rates.

<details>
<summary><strong>Which countries and formats can I try?</strong></summary>

Choose Austria, Belgium, France, Germany, Italy, Poland, Spain or the United Kingdom. Austria offers Peppol BIS Billing 3.0 UBL in EUR. Germany also offers ZUGFeRD XRECHNUNG PDF. The form excludes FatturaPA, KSeF and Facturae.

</details>

## Anonymize

Choose **Tools → Save anonymized copy** to replace names, addresses, identifiers, bank details, references and notes. Factur-X copies get new PDF pages drawn from the anonymized XML.

> [!WARNING]
> **Read the copy before sharing it.** Amounts, dates and item names can still identify a transaction.

## Shortcuts

On macOS, use `Cmd` in place of `Ctrl`.

Press `Ctrl+Shift+P` to find a command by name. Type `#` to search code lists or `@` for Peppol.

| Action | Keys |
| --- | --- |
| Open · create test invoice · open Peppol lookup | `Ctrl+O` · `Ctrl+N` · `Ctrl+L` |
| Validate · next finding · previous finding | `F5` · `F8` · `Shift+F8` |
| Find · replace in XML | `Ctrl+F` · `Ctrl+H` |
| Collapse · expand an XML element | `Ctrl+Shift+[` · `Ctrl+Shift+]` |
| Save changes · save as | `Ctrl+S` · `Ctrl+Shift+S` |
| Zoom in · zoom out · reset zoom | `Ctrl+=` · `Ctrl+-` · `Ctrl+0` |
| Cancel a running operation | `Esc` |

For **Light**, **Dark**, **Dimmed** or **Xmas**, use the theme button in the title bar or **Tools → Appearance**. You can turn off **Falling snow** there.

## Privacy

Invoice files stay on your computer. Only these actions start network requests.

| Action | What leaves your computer |
| --- | --- |
| Live lookup | DNS receives a hash of the participant ID. The participant’s Peppol service (SMP) receives the ID. Certificate checks download revocation lists over plain HTTP (port 80). Those servers see your IP address. |
| Directory search | Your search text, filters and page number go to `directory.peppol.eu` and `test-directory.peppol.eu`. |
| Check for updates | GitHub sees your IP address. The request includes no invoice data or installed version. You choose whether to open the download page. |

**Recent files** stores the last three file paths locally. Hover over a file and choose **×** to remove it from the list, or choose **Clear** to remove all three.

## Troubleshooting

| Problem | Try this |
| --- | --- |
| The JAR won’t start | Run `java -version` and check for Java 25.0.5.1 or newer. |
| The native component won’t start | Ask your administrator to allow `Fakt-utils.exe`, reinstall the app or use the JAR. |
| Saving fails | Close the file in other apps or use **Save as** in a writable folder. |
| The preview shows `?` for some characters | Check **XML**. The preview supports Latin, Greek and Cyrillic. The XML keeps the original characters. |
| Every lookup fails | Ask your administrator to check DNS, HTTPS and HTTP port 80. |

[Report a problem](https://github.com/Duclevn/Fakt-utils-release/issues) with your version from **About** and the steps to reproduce it. Use a fictional example. Never attach a real invoice.

## License

Free for personal and commercial use under the bundled `EULA.txt`. See `THIRD-PARTY-NOTICES.txt` for open-source components. Fakt-utils is independent of OpenPeppol and other standards bodies. Its results do not constitute legal or tax advice.
