# My-Custome-Laam-barcoding-etc

Personal-use barcode label tools. Both tools run in a web browser and process selected files locally.

## Open the tools

Start at [index.html](./index.html) to choose a tool. The same responsive Bootstrap navbar is available on all pages and links to both generators.

## Custom barcode labels

Open [custom-barcodes-upload-print.html](./Custome%20Barcode%20HTML/custom-barcodes-upload-print.html), upload a CSV with `SKU` and `Barcode` columns, review the labels, and print. Label size, SKU font size, gaps, and sticker alignment can be adjusted before printing.

Keep barcode values as text in the spreadsheet before exporting to CSV so leading zeroes are preserved.

## A4 PDF barcode stickers

Open [a4-barcode-sku-generator.html](./A4%20PDF%20File%20Genrator/a4-barcode-sku-generator.html):

1. Use the folder icon to select the local `barcodes Stickers` folder containing one-page barcode sticker PDFs.
2. Use the Excel icon to upload a workbook whose first sheet has `Barcode` and `SKU` columns.
3. Open settings, check the detected columns, then choose **Match and build A4 sheets**.
4. Review the 3-column by 4-row A4 preview. Choose the printer icon, then select **Save as PDF** in the print dialog.

The barcode text in each PDF is matched to the Excel `Barcode` column; the corresponding `SKU` is added at the bottom of that sticker. Unmatched PDFs prevent printing. Keep barcode values as text to preserve leading zeroes.

The PDF.js and SheetJS browser libraries are included in [vendor](./A4%20PDF%20File%20Genrator/vendor), so the generator does not require an internet connection.

## Deploy to Vercel

This is a static HTML project. Import the repository into Vercel, use the repository root as the project root, choose the **Other** framework preset, leave the build command empty, and set the output directory to `.`. Vercel serves `index.html` as the home page and the two generator pages from their folders. Keep the included `vendor` files in place so the A4 generator can load PDF.js, its worker, and SheetJS.

## Local input data

Barcode PDFs are personal input data and are intentionally not included in this repository. Put them in the A4 generator's `barcodes Stickers` folder on your own computer; PDFs in that folder are ignored by Git.
