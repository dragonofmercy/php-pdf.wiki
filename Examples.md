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

| Example | Scenario | Subsystems shown |
|---------|----------|------------------|
| [example-invoice.php](https://github.com/dragonofmercy/php-pdf/blob/main/examples/example-invoice.php) | Commercial invoice | Metadata, margins, header/footer with page numbers, [table](Tables) (fixed + fill columns, zebra), totals via [cells](Cells) |
| [example-report.php](https://github.com/dragonofmercy/php-pdf/blob/main/examples/example-report.php) | Multi-page report | Flowing [Markdown](Markdown) with automatic page breaks, header/footer, [bookmarks](Bookmarks-and-Hyperlinks) |
| [example-labels.php](https://github.com/dragonofmercy/php-pdf/blob/main/examples/example-labels.php) | Shipping labels | Custom page dimensions, Code 128 + QR [barcodes](Barcodes-and-QR-Codes), tight text layout |
| [example-catalog.php](https://github.com/dragonofmercy/php-pdf/blob/main/examples/example-catalog.php) | Product catalogue | Card grid of [cells](Cells), embedded [raster image](Images) reused across cards, clickable [links](Bookmarks-and-Hyperlinks) |
| [example-svg-poster.php](https://github.com/dragonofmercy/php-pdf/blob/main/examples/example-svg-poster.php) | Vector poster | Full-page inline [SVG](SVG-Support): gradients, shapes, selectable text |

## See also

- [Getting Started](Getting-Started)
