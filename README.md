# XL File Care

A small Windows program that finds and removes the things that make Excel files slow. It shows every problem first, and you choose what to remove.

**Current version:** 1.6.1.0

## Download

Open the [Releases](Releases) folder and download `XLFileCare.exe`. There is nothing to install.

SHA-256 of version 1.6.1.0:

```
136b4fb7c13a123097dcd8ee899fc19982b3bbf58c65eff3102b0a14902caacb
```

## What it finds

| Advice | Problems |
|---|---|
| **Safe** (already ticked) | Dead links to other Excel files, broken names, hidden broken names, extra blank rows and columns |
| **Check first** | Links still in use, data far from the rest, healthy names that nothing uses (visible and hidden) |
| **Information** | Hidden names that are kept |
| **Do it in Excel** | Broken names used by a formula, too many cell styles, too many shapes, far pictures, too many formatted blank cells, protected sheets, files that cannot be cleaned |

## How to use it

1. Copy your Excel file to another folder as a backup. Then save and close it in Excel.
2. Open `XLFileCare.exe` and click **1. Add files**.
3. Click **2. Choose what to clean**. Click a line to read what it means.
4. Keep the lines marked **Safe** ticked. Tick other lines or single items only if you are sure.
5. Click **Clean what is ticked**, read the summary and click **Yes**.
6. Open the new file, which has `_cleaned` in its name. Compare totals, formulas and drop-down lists with the original.

The original file is never changed. Before saving, the program checks that every cell you kept has the same value as before.

## Requirements

- Windows 10 or 11 (.NET Framework 4.5 or newer, already included in Windows)
- File types: `.xlsx`, `.xlsm`, `.xltx`, `.xltm`
- Excel is not needed for cleaning, only to open the result

## Limits

- Password-protected, `.xls` and `.xlsb` files cannot be read.
- Shared Workbooks must be unshared first. Digitally signed files are not cleaned.
- It does not correct wrong formulas or speed up slow calculations.
- The program is not digitally signed, so Windows may show a warning. Right-click the file, choose **Properties** and tick **Unblock**.
