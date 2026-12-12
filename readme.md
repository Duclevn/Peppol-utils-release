# Fakt-utils 2.4.3

Open, visualize, validate, edit and convert e-invoices offline. Create test invoices, look up Peppol participants by ID or search the Peppol Directory by name, all within the app.

[Install](#install) · [Check an invoice](#check-an-invoice) · [Convert](#convert) · [Create a test invoice](#create-a-test-invoice) · [Peppol lookup](#peppol-lookup) · [Privacy](#privacy)

![The command palette lists invoice actions above the preview. Overview highlights the buyer, and Peppol lookup lists the buyer’s supported document types in Test.](docs/images/invoice-tab.png)

*Press `Ctrl+Shift+P` (`Cmd+Shift+P` on Mac) to open the command palette.*

## Install

- **Windows x64** — [Get Fakt-utils from Microsoft Store](https://apps.microsoft.com/detail/9n5h0wng3qsj). No separate Java installation needed.
- **macOS (Apple Silicon), Linux (x64 or ARM64) and Windows x64** — [Download the universal JAR](https://github.com/Duclevn/Fakt-utils-release/releases/download/v2.4.3/fakt-utils-2.4.3.jar). With Java 25.0.5.1 or newer, run `java -jar fakt-utils-2.4.3.jar` in the download folder.

## Check an invoice

1. Choose **Open invoice** and select a Factur-X / ZUGFeRD PDF or a CII or UBL `.xml` file. No file handy? [Create a sample](#create-a-test-invoice).
2. Click **Validate** (`F5`). **Auto** selects the rules for your invoice.
3. Select a finding to see where to edit the **XML**. In this example, the seller’s name is missing. After editing, choose **Validate again**.

![Selecting BR-06 highlights where the seller’s name belongs in the XML.](docs/images/missing-element-ghost-line.png)

> [!IMPORTANT]
> Choose **File → Save as** to keep the original. **Save changes** replaces it without a backup.

## Convert

Use **Convert** to switch between UBL and CII or create a Factur-X / ZUGFeRD PDF. For German public buyers, **To ZUGFeRD XRECHNUNG PDF** requires an invoice that meets XRechnung 3.0.

Review any missing values and validate the result before sharing it.

## Create a test invoice

Choose **File → New test invoice (beta)**. Pick a country and format. Try adding a discount and watch the totals change. **Create and open** saves and validates the sample. The companies are fictional.

![A French test invoice with editable lines, fictional companies and a live total.](docs/images/new-test-invoice.png)

## Peppol lookup

Choose **Peppol lookup** beside **Buyer** or **Seller** in **Overview**. In **XML**, you can also right-click a selected ID and choose **Peppol lookup**.

![The XML context menu adds the 9930 scheme prefix to the selected value for Peppol lookup.](docs/images/xml-peppol-lookup.png)

To search without an invoice, open **Tools → Peppol lookup** (`Ctrl+L` or `Cmd+L` on Mac), type your query and press `Enter`.

| Look up a participant | Search the Directory |
| --- | --- |
| Enter a **participant ID** to check registration and supported documents live in **Production** and **Test**. | Enter a **name or VAT number** to find matches. The Directory can lag behind. Open a result to check it live. |
| ![Sample buyer registration in Test with the ID hidden.](docs/images/peppol-lookup.png) | ![Sample Test Directory matches with participant IDs hidden.](docs/images/peppol-directory-search.png) |

*The screenshots use fictional companies and simulated Test results.*

## Privacy

Invoices stay on your computer. If you share a sample, use **Tools → Save anonymized copy** and review it first. Amounts, dates and item names stay visible.

<details>
<summary>What goes online?</summary>

Only these actions use the network, and only when you start them.

- **Participant lookup** sends a hash of the ID through DNS and the ID to the participant’s Peppol service. Certificate checks download revocation lists over plain HTTP. Those servers see your IP address.
- **Directory search** sends your text, filters and page number to `directory.peppol.eu` and `test-directory.peppol.eu`.
- **Check for updates** asks GitHub for the latest version. GitHub sees your IP address.

</details>

---

[Latest release](https://github.com/Duclevn/Fakt-utils-release/releases/latest) · [Report a problem](https://github.com/Duclevn/Fakt-utils-release/issues) · Free for personal and commercial use under the included EULA.
