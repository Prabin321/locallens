# LocalLens

**In-browser CSV profiling and data cleaning.** Built for the #BuildHybridAI 2026 Devpost hackathon. **Status: in development.**

LocalLens lets analysts and researchers explore a tabular dataset entirely in the browser. You upload a CSV and get a column-by-column profile, a data quality score and an interactive cleaning workspace; the data is parsed and processed on your machine and is not uploaded to a server.

The hackathon goal is a *hybrid AI* tool, in which an on-device model (Gemini Nano) and a cloud model (via Firebase AI Logic) would explain the data and suggest cleaning steps. **That AI layer is not built yet.** Everything described as implemented below is deterministic code with no AI involved.

![Upload screen with demo datasets](docs/screenshots/upload.png)

## Feature status

### Implemented and tested

These run in the current build and are covered by 49 unit tests in `src/lib/` (`profiler`, `quality`, `cleaner` and `workflow`).

* **CSV loading:** drag-and-drop or file picker, parsed in the browser with PapaParse. Two built-in demo datasets.
* **Profiling:** schema inference (numerical, categorical, boolean, date), missing-value rates, min, max, mean, median and standard deviation, histograms, category frequencies, and a searchable, paginated data preview.
* **Data quality score (0–100):** a weighted combination of completeness (35%), uniqueness (25%), validity (25%) and consistency (15%). The formula for each part is shown in the app. The weights are my own design choice, not an external standard.
* **Cleaning workspace:**
  * Duplicates: exact or key-based, keeping the first or last copy, or removing all copies.
  * Missing values: fill with the mean, median, mode, a constant, or forward or backward fill; or drop rows or columns.
  * Outliers: IQR (Tukey's fences) or z-score detection, then cap (winsorize) or remove.
  * Text: trim whitespace, normalize case, find inconsistent category variants, and find and replace.
  * Validation rules: numeric ranges, allowed categories, required fields and regex patterns.
  * Undo, redo, reset to the original file, and an audit log of applied steps.
* **Export:** cleaned CSV (cells that could be read as spreadsheet formulas are escaped), a Markdown quality report and a JSON report.

![Data quality dashboard](docs/screenshots/data-quality.png)

![Cleaning workspace](docs/screenshots/cleaning-workspace.png)

*Screenshots of the production build, taken with the built-in "E-Commerce Store Orders" demo dataset.*

### Working, but limited

* **Firebase connection:** the Firebase Web SDK is initialized once and a "Firebase Status" badge shows whether the configuration loaded. It is not used for any feature yet. Without a `.env.local` file the app still works; the badge reports the missing configuration.
* **JSON report "for AI":** the export is structured so a future model could read it, but no model reads it yet.

### Planned (not implemented)

* Firebase AI Logic (`firebase/ai`) with on-device Gemini Nano in Chrome and a cloud Gemini fallback.
* Generated plain-language summaries of the dataset and suggested cleaning steps.

Some interface text already mentions these features (for example "Upcoming Checkpoint 3" in the app and "firebase/ai (ready)" in the status badge). They are placeholders; no AI request is made anywhere in the code.

## Limitations

* Everything runs in browser memory, so very large CSV files will be slow or may not load. Performance on large files has not been measured.
* Type inference is rule-based and can misclassify columns such as numeric IDs or mixed-format dates.
* Tests cover the profiling, quality and cleaning logic in `src/lib/`; the React interface has no automated tests.
* Not deployed; run it locally (below).

## Tech stack

React 19, TypeScript, Vite 8, PapaParse, Firebase Web SDK (initialization only), Vitest, Oxlint.

## Getting started

Requires Node.js 20 or newer and npm.

```bash
git clone https://github.com/Prabin321/locallens.git
cd locallens
npm install
npm run dev
```

Optional: to see the Firebase status badge connect, copy `.env.example` to `.env.local` and fill in the values from your own Firebase web app. `.env.local` is git-ignored; never commit it.

```bash
cp .env.example .env.local
```

Other commands:

```bash
npm test          # 49 unit tests (Vitest)
npm run lint      # Oxlint
npm run build     # type-check and production build
```

All four commands (`npm ci`, `npm test`, `npm run lint`, `npm run build`) were run successfully on Node.js v22.23.5 with the committed `package-lock.json`.

## License

[MIT](LICENSE)
