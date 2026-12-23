# AMS compatible schedule generator

Use the password provided by the application owner. Keep it out of commits, issues, logs and screenshots.

## Using the app

Open the published page in a current version of Chrome or Edge. You can also download the raw `index.html` file and open the downloaded copy in your browser. The static release includes its own PDF reader and runs locally without a database.

1. Unlock the app, choose **Daily schedule generator**, then select **Maldivian**.
2. Upload the complete, text-based iFlight Daily OPS Schedule in local time. Choose one operating day per PDF. Scans, encrypted PDFs, files over 15 MB and reports over 40 pages are unsupported.
3. Select **Convert**. Check the date, movement counts, unpaired movements and any notices. Expand **Review Excel rows** to check individual flights.
4. Select **Download Excel (.xls)**. Verify your first export in a test environment before operational use. Keep the workbook in its original Excel 97–2003 format.

Open **Base data** for qualifiers and terminals. Use **Maldivian → Settings** to change the rules. Settings are specific to this browser and page. Saving them clears a previous conversion. To undo changes, choose **Restore defaults** and then **Save settings**.

If conversion fails, review the listed cause. Check the PDF layout, flight times, missing pages and rule settings. The download stays disabled until conversion succeeds. Exclude sensitive information from any support screenshot.

The seasonal schedule generator, Manta Air and Villa Air are marked **Coming soon**.

## GitHub Pages

In the repository's **Settings → Pages**, choose **Deploy from a branch**, select **main** and **/ (root)**, and save. The root HTML file is the entire release. No extra build or external dependencies are required.

## Privacy and access

This static release processes the selected PDF in memory on the device. Only settings are saved by the app in browser storage. Use **Lock** when finished. Downloaded files stay on the device.

The static bundle is password-encrypted. People who can unlock a browser application can inspect its running code. A public encrypted file can also be copied for offline password guessing. Use a unique, strong password. For deployments that must withhold the conversion engine from authorized visitors, use the separate server edition and restrict access. Never commit that edition or operational data to this repository.

## Third-party software

The encrypted bundle includes Mozilla PDF.js 5.6.205 (Apache License 2.0), with its license included. See [PDF.js](https://github.com/mozilla/pdf.js) and [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).
