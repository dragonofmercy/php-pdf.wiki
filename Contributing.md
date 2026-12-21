# Contributing

Clone the repository and run every command from its root.

## Issue first

Open an issue before writing code. Most of the time a pull request is not needed: a clear issue is enough, and it is usually the faster way to get a fix or a feature released.

The project history shows this. Issue #3 (wrong glyphs when filling a form saved by Acrobat) came with PR #4, which was merged but still needed a follow-up commit. PR #5 (form flattening and signature fields) was closed and its features were reimplemented from scratch, with credit to the author in the CHANGELOG. In both cases, what helped most was the description of the problem and a file that reproduced it.

This is not about the quality of the PRs. A change to this library has to fit constraints that are hard to see from outside:

- Most tests compare the generated PDF byte for byte with a reference file, so a small change in the output means regenerating and checking golden fixtures.
- PHPStan runs at level max with no ignores.
- The public API follows SemVer since 1.0, so a new method or option is a long-term commitment and its name and shape get discussed before it lands.
- The code follows conventions (value objects, units, internal namespaces) that are described in [Architecture](Internals-Architecture) but are easy to miss.

A good issue gives:

- the PHP code that produces the problem, as short as possible;
- the PDF that shows it (input file for editing or form filling, output file for generation), or a link to one;
- the viewer it was seen in (Acrobat, Chrome, Firefox, macOS Preview...) and what you expected instead.

From there, I fix it or build it, and your report is credited in the CHANGELOG. If you still want to send a PR, say so in the issue first, so we can agree on the approach before you spend time on it.

## Setup

```bash
git clone https://github.com/dragonofmercy/php-pdf.git
cd php-pdf
composer install
```

## Commands

| Command | What it does |
|---|---|
| `composer check` | PHPStan level max + full PHPUnit suite (unit + golden) |
| `composer analyse` | PHPStan only |
| `composer test` | PHPUnit only (1,000+ tests across unit + golden) |

**Run a single test file:**

```bash
vendor/bin/phpunit tests/Unit/PageMarginsTest.php
```

**Run a single test by name:**

```bash
vendor/bin/phpunit --filter testSomeBehaviour
```

**Requirements:**

- PHP `^8.4`
- PHPStan runs at `level: max` on `src/` and `tests/`. New code must pass with zero errors. Do not add `@phpstan-ignore` to silence a finding - add a real accessor instead (e.g. if PHPStan reports an `onlyWritten` property, expose a getter).
- PHPUnit is configured with `failOnWarning="true"` and `failOnRisky="true"`: a warning counts as a test failure.

## Golden tests

Fixtures under `tests/Golden/fixtures/` are **byte-compared** to a fresh render on every test run. Any change to rendering output - even an apparently harmless refactor that leaves the PDF visually identical - breaks the suite. This is intentional:

- It catches accidental output drift (operator order changes, whitespace shifts in streams, etc.).
- It documents intended changes: when you do change rendering on purpose, you regenerate the fixtures and the commit diff shows exactly what bytes changed.

**Inputs** (fonts, raster images used by the generators) live under `tests/Golden/assets/`. The `fixtures/` directory is output-only. Fixtures are organised in sub-folders by category: `doc/`, `page/`, `markdown/`, `form/`, `barcode/1d/`, `barcode/2d/`, `svg/<topic>/`.

**When you intentionally change generator output**, rebuild the fixtures and commit them alongside the code:

```bash
php tests/Golden/regenerate.php
```

Each golden test also has a paired `qpdf --check` step. It auto-skips when `qpdf` is not on PATH, so the suite always passes on a minimal CI environment. When present, `qpdf` validates structural integrity: xref table, stream lengths, and object references. This means even a byte-identical fixture would be caught if you somehow produced a broken xref.

**Installing qpdf:**

- Linux: `sudo apt-get install qpdf`
- macOS: `brew install qpdf`
- Windows: `choco install qpdf`

## Generating the standard font metrics

The 12 PHP files in `src/Font/Metrics/` are generated from Adobe Type 1 AFM source files. Place the AFM files in `bin/afm-source/` (that directory is gitignored), then run:

```bash
php bin/generate-font-metrics.php
```

The script applies the WinAnsi glyph-name mapping and emits one PHP file per font. You only need this if you are modifying the Standard 14 font metric data.

## See also

- [Architecture](Internals-Architecture)
