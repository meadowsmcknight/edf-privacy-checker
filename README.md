# EDF Privacy Checker v0.1.0

A free, browser-only tool for reviewing one EDF or EDF+ file for possible patient identifiers, in the header **and** in the EDF+ annotation text. You review every flag and can save a reviewed copy. Your file is never uploaded.

- **Online:** https://meadowsmcknight.github.io/edf-privacy-checker/
- **Offline:** download `index.html` from this repository and open it in your browser. It works without an internet connection.
- **License:** Apache-2.0 (see `LICENSE`). Copyright 2026 Meadows McKnight LLC.

## What it does

- Scans the **fixed header**: patient identification (code, sex, birthdate, name), recording identification (Startdate, hospital/EEG/PSG number, investigator/technician, equipment), and start date/time.
- Scans the **signal headers**: label, transducer type, prefiltering, and reserved bytes, for names on your own names list.
- Scans **all annotation text** in every "EDF Annotations" signal, including text that follows the time-keeping annotation.
- Checks the **input file name** on screen only, and warns (never blocks) if it may identify someone. The file name is never written into the saved copy or used as the download name.
- Shows one review table. For each flag you choose **keep**, **blank**, or **replace**.
- Saves a reviewed copy under a neutral default name, `edf_reviewed_copy.edf`, which you can change.
- Before saving, checks that ordinary signal samples, annotation onsets and durations, separators, file size and the reserved field are unchanged. If a check fails, nothing is saved.
- **Never alters ordinary signal samples.**

## How to use it

1. Optionally enter a list of known names, one per line (for example the patient's name and initials). The list stays in the page only.
2. Choose one EDF or EDF+ file from your computer.
3. Review the flags, grouped into fixed header, signal headers and annotation text. Choose keep, blank or replace for each.
4. Save the reviewed copy, then open it yourself and check it.

The page's fold-out box "What this tool does and does not do" gives a short version of the limits below.

## Release version and verified hash

- Release: **v0.1.0**. The page header reads "EDF Privacy Checker v0.1.0 (early build, page polish)".
- `index.html` is byte-for-byte the page that passed the locked verification test.
- SHA-256 of `index.html`:

  ```
  a9b95b702d8d271491e2466ed987af33fc183f6adf8f4f55c1a256eedc22f157
  ```

- To check your copy:
  - Linux/macOS: `sha256sum index.html`
  - Windows (PowerShell): `Get-FileHash index.html -Algorithm SHA256`
- Checksums for every file in this release are in `SHA256SUMS.txt`.

## Verification summary

The locked verification test was run once, on synthetic test files only, against the locked plan `PLAN_v0.5.5` and the locked synthetic test set `testset_v5`.

| Check | Result on the synthetic test set |
|---|---|
| T1 byte comparison (67 files) | 0 failed |
| T2 re-read by independent readers (67 files) | 0 failed |
| T3 planted identifiers, fixed header | 60/60 caught (one-sided 95% lower bound 95.13%) |
| T3 planted identifiers, signal headers | 60/60 caught (one-sided 95% lower bound 95.13%) |
| T3 planted identifiers, annotation text | 60/60 caught (one-sided 95% lower bound 95.13%) |
| T3 planted items from the user's names list | 30/30 caught |
| T3 false positives on negative controls | 0 |
| T4 edge cases (12) | 0 failed |
| T5 residual rescan after blanking | 0 hits |
| File-name check | passed |

**These results describe this synthetic test set only.** They do not describe real clinical files, and they are not a guarantee for any particular file. The test set also included deliberately misspelled and split names, which were expected to be missed and were missed (see "Extras" in the report).

Full evidence is in `verification/`:

- `verification/REPORT.md`: the locked run report.
- `verification/results.json`: full results, including the per-rule breakdown `catching_rule_counts` for each location.
- `verification/PLAN_v0.5.5.md`: the locked test plan.
- `verification/POST_RUN_VERIFY.txt`: hashes showing these copies match the locked originals.

## Known limits: please read

1. **Scope.** This tool flags possible identifiers for you to review. It is not a certification or clearance tool, and a saved copy is not guaranteed to be free of identifiers. Always check the saved copy yourself.
2. **Encoding (UTF-8 vs. Latin-1).** Annotation text is read as UTF-8, as the EDF+ specification requires. Some files store accented text as Latin-1 instead. In such a file, an accented name on your names list may be shown with the replacement character "�" and may not match your names list. Such annotations are normally still flagged "review". Check them and blank them if needed.
3. **Case-sensitive annotation label.** Only a signal whose label is exactly `EDF Annotations` is read as annotation text. An EDF+ file that labels its annotation signal differently is refused. A plain EDF file that labels an annotation signal differently (for example `EDF annotations`) opens, but that signal is treated as an ordinary signal and its text is not scanned.
4. **Large files.** The tool was tested with synthetic files up to 500 MB in desktop Chrome. A 500 MB file used about 2–2.5 GB of extra browser memory. Very large files may be slow or fail on computers with limited memory.
5. **Network use.** The page itself makes no network requests and sends no file data anywhere. Its security policy (Content Security Policy `default-src 'none'`) blocks outside content. Your browser may still make its own normal background requests, such as update or settings checks; these do not include your file. Your names list is not saved.
6. **Unsupported or damaged files.** BDF/BDF+ files are not supported yet and are refused. Damaged files, and files with partial records (for example some Nihon Kohden exports with a partial last record), are refused rather than repaired.
7. **Review burden.** Any annotation whose text is not a common sleep/EEG term is flagged "review", even when it contains no identifier. In the synthetic test set, 94 of 126 annotation texts got a review flag. Expect to review flags that turn out not to be identifiers.
8. **Other limits.**
   - The start time, and dates inside annotation text, are flagged but not changed.
   - The 44-byte reserved field in the file header is never edited.
   - The raw signal samples are never scanned.
   - In signal headers, a name is found only if it is on your names list. The 8-byte physical-dimension field is not scanned.
   - Misspelled names, or names split across two annotations, can be missed.
   - One file at a time: there is no batch mode and no date shifting.

## Reporting a problem

Please open an issue in this repository. Do not attach real patient files.
