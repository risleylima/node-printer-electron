# node-printer

Native printer bindings for Node.js and Electron (POSIX via CUPS, Windows via Winspool).

Fork of [tojocky/node-printer](https://github.com/tojocky/node-printer) with Electron 42+/V8 13+ and C++20 support. See [ELECTRON.md](ELECTRON.md).

### Features

* native wrappers for Windows and POSIX ([CUPS](https://www.cups.org/)) APIs
* compatible with Node.js `>= 12` and modern Electron (rebuild with `@electron/rebuild` / `electron-builder install-app-deps`)
* `getPrinters()` — enumerate installed printers with jobs and statuses
* `getPrinter(printerName)` — specific/default printer info
* `getPrinterDriverOptions(printerName)` ([POSIX](https://en.wikipedia.org/wiki/POSIX) only) — driver options (paper size, etc.)
* `getSelectedPaperSize(printerName)` ([POSIX](https://en.wikipedia.org/wiki/POSIX) only) — default paper size
* `getDefaultPrinterName()` — default printer name
* `printDirect(options)` — send a job; supports [CUPS options](https://www.cups.org/doc/options.html) as a JS object
* `printFile(options)` ([POSIX](https://en.wikipedia.org/wiki/POSIX) only) — print a file
* `getSupportedPrintFormats()` — formats for `printDirect` (`RAW` and `TEXT` on all OSes)
* `getJob(printerName, jobId)` — job info and status
* `setJob(printerName, jobId, command)` — e.g. `'CANCEL'`
* `getSupportedJobCommands()` — supported `setJob` commands (`'CANCEL'` on all OSes)

### Install

```
npm install printer
```

Host Electron apps should rebuild natives with `electron-builder install-app-deps` or `@electron/rebuild` (see [ELECTRON.md](ELECTRON.md)).

### How to use

See [examples](./examples).

### Author(s)

* Ion Lupascu, ionlupascu@gmail.com

### Contributors

* Thiago Lugli, @thiagoelg
* Eko Eryanto, @ekoeryanto

### License

[BSD](http://opensource.org/licenses/BSD-2-Clause) (see `package.json` / LICENSE if present)
