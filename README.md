# asdf-invoicesheet

[asdf](https://asdf-vm.com/) plugin for InvoiceSheet Lite (free): convert a
folder of supplier invoice PDFs into one clean Excel workbook locally.
Free lite tier: up to 10 PDF files per run. No uploads — your financial
files never leave your computer. Requires Python 3.10+.

## Install

```bash
asdf plugin add invoicesheet https://github.com/bailey3039/asdf-invoicesheet
asdf install invoicesheet 0.1.0
asdf global invoicesheet 0.1.0
invoicesheet-lite ./my-invoices -o invoices.xlsx
```

If `asdf plugin add` reports a permission error running the plugin scripts
(they were initially committed without the executable bit), run once:

```bash
chmod +x "$(asdf plugin list --urls | awk '$1=="invoicesheet"{print $2}' >/dev/null; echo ~/.asdf/plugins/invoicesheet)"/bin/*
# or, if your asdf data dir differs:
chmod +x "${ASDF_DATA_DIR:-$HOME/.asdf}/plugins/invoicesheet/bin/"*
```

then re-run `asdf install invoicesheet 0.1.0`.

## Free lite vs full toolkit

This plugin installs the free lite CLI (up to 10 PDF files per run, basic
fields, 100% local).

The full InvoiceSheet toolkit ($29 one-time) adds the Excel template,
step-by-step tutorial, sample invoices, totals reconciliation and duplicate
detection: https://payhip.com/b/RpDMK?utm_campaign=asdf_invoice

Bundle: InvoiceSheet + CSV Cleaner Toolkit $39
https://bailey3039.gumroad.com/l/pfjeif?utm_campaign=asdf_invoice

Also available via Homebrew (`brew tap bailey3039/tap && brew install
invoicesheet-lite`), PyPI (`pip install invoicesheet-lite`), Scoop, and
Docker (`docker pull ghcr.io/bailey3039/invoicesheet-lite:latest`).
