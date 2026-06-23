# Examples

Runnable, end-to-end scripts that combine several phppdf subsystems into a
realistic document. Each script lives next to its generated PDF in the
[`examples/`](https://github.com/dragonofmercy/php-pdf/tree/main/examples)
directory of the repository.

> The examples are kept out of the Composer package (`composer require` does not
> download them). To run them, clone the repository.

## Running

```bash
git clone https://github.com/dragonofmercy/php-pdf.git
cd php-pdf
composer install
php examples/example-invoice.php   # writes examples/example-invoice.pdf next to the script
```

## Catalogue

The **PDF** link opens the rendered result directly in GitHub's viewer, so you
can see what each script produces before running it.

| Example | PDF | Scenario | Subsystems shown |
|---------|-----|----------|------------------|
| [example-invoice.php](https://github.com/dragonofmercy/php-pdf/blob/main/examples/example-invoice.php) | [view PDF](https://github.com/dragonofmercy/php-pdf/blob/main/examples/example-invoice.pdf) | Commercial invoice | Metadata, margins, header/footer with page numbers, [table](Tables) (fixed + fill columns, zebra), totals via [cells](Cells) |
| [example-report.php](https://github.com/dragonofmercy/php-pdf/blob/main/examples/example-report.php) | [view PDF](https://github.com/dragonofmercy/php-pdf/blob/main/examples/example-report.pdf) | Multi-page report | Flowing [Markdown](Markdown) with automatic page breaks, header/footer, [bookmarks](Bookmarks-and-Hyperlinks) |
| [example-labels.php](https://github.com/dragonofmercy/php-pdf/blob/main/examples/example-labels.php) | [view PDF](https://github.com/dragonofmercy/php-pdf/blob/main/examples/example-labels.pdf) | Shipping labels | Custom page dimensions, Code 128 + QR [barcodes](Barcodes-and-QR-Codes), tight text layout |
| [example-catalog.php](https://github.com/dragonofmercy/php-pdf/blob/main/examples/example-catalog.php) | [view PDF](https://github.com/dragonofmercy/php-pdf/blob/main/examples/example-catalog.pdf) | Product catalogue | Card grid of [cells](Cells), embedded [raster image](Images) reused across cards, clickable [links](Bookmarks-and-Hyperlinks) |
| [example-svg-poster.php](https://github.com/dragonofmercy/php-pdf/blob/main/examples/example-svg-poster.php) | [view PDF](https://github.com/dragonofmercy/php-pdf/blob/main/examples/example-svg-poster.pdf) | Vector poster | Full-page inline [SVG](SVG-Support): gradients, shapes, selectable text |
| [example-financials.php](https://github.com/dragonofmercy/php-pdf/blob/main/examples/example-financials.php) | [view PDF](https://github.com/dragonofmercy/php-pdf/blob/main/examples/example-financials.pdf) | Quarterly financials | [Table](Tables) cell spanning: grouped headers (H1 / H2 band over quarter columns, rising "Item" header) and full-width section banners via `colSpan` |
| [example-rtl.php](https://github.com/dragonofmercy/php-pdf/blob/main/examples/example-rtl.php) | [view PDF](https://github.com/dragonofmercy/php-pdf/blob/main/examples/example-rtl.pdf) | Right-to-left showcase | Hebrew, Arabic and Persian on one page with [RTL](Right-to-Left-Text) base direction, Arabic / Persian cursive shaping, mixed bidi runs, and an RTL [table](Tables) column |

## See also

- [Getting Started](Getting-Started)
