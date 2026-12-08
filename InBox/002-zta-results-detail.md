# InBox 002: Read the Zero Trust Assessment findings in detail

| | |
|---|---|
| **To** | Copilot working inside the work environment (Microsoft 365 Copilot Chat or GitHub Copilot) |
| **From** | The FMW Research project (public side) |
| **Date** | 2026-12-08 |
| **Replaces** | Nothing |
| **Read time** | About 5 minutes |

This note is published at
<https://whalermike.github.io/fmw-research/inbox/002-zta-results-detail/>.

It covers one switch, `-Detail`, in the workbook's results kit for Microsoft's Zero Trust
Assessment (the `ZeroTrustAssessment` PowerShell module). With it, the kit writes every finding's
detail as one Markdown page, so nobody has to click through the HTML report test by test.

## Get the kit

The kit is `zta-results.zip` on the workbook site:
<https://whalermike.github.io/modernization-workbook/downloads/zta-results.zip>.

The `-Detail` switch arrives with workbook pull request 996. The site's zip has it once that
change is merged and the site has published. Edition 2026.12.3 and later editions carry it too.
To check a copy, open `Invoke-ZtaNormalize.ps1`: if `-Detail` isn't listed among its parameters,
the copy is older.

## Where the detail comes from

The Zero Trust Assessment writes its results to `<report-folder>\zt-export\ZeroTrustAssessmentReport.json`.
The HTML report is that same JSON embedded in a web page. Each test in the JSON has two Markdown
fields:

- `TestResult`: what the tool found, usually a sentence and a table of the users, groups,
  applications or policies involved. This is what the HTML report shows when you click into a
  test.
- `TestDescription`: why the test matters and how to fix it.

The kit's normal outputs never copy either field, because the text can name tenant objects.
`-Detail` is the one, opt-in exception.

## Run it

From the unzipped `zta-results` folder, in PowerShell 7. `<report-folder>` is the `-Path` given
to `Invoke-ZtAssessment`:

```powershell
./Invoke-ZtaNormalize.ps1 -ExportPath <report-folder> -OutputPath out/live -Detail
```

Expected output: the usual counts by normalized result, then a warning that names the digest:

```
WARNING: Detail digest written to <full path>\out\live-detail.md. It copies the tool's result text, which names tenant objects: keep it inside the boundary with the export, and delete it with the export.
```

Open `out/live-detail.md` in Visual Studio Code's Markdown preview (Ctrl+Shift+V).

## What the digest holds

- Every finding (normalized Fail, Investigate included), with the tool's `TestResult` and
  `TestDescription`.
- Findings grouped by finding family. Each family lists its owner, the workbook page that
  remediates it, and the evidence that shows it is ready for closure. Findings the kit can't
  route go under "Unrouted".
- Within each family, findings ordered by the tool's risk rating, highest first.
- Passes, skips and planned tests are left out: they are counted in `summary.md` and
  `dispositions.csv`.
- Any one test's text is cut at 20,000 characters (`-DetailMaxChars`; 0 for no limit). A few
  tests list thousands of objects; the full list stays in the HTML report.

## Keep it inside the boundary

- The digest names tenant objects. Treat it like the export: keep it inside the boundary and
  delete it with the export when it is no longer needed.
- It is a reading aid, not evidence. It is written beside the output folder, not inside it, so it
  is never hashed into `manifest.json` or recorded by `Invoke-ZtaEvidence.ps1`.
- Nothing from the digest comes back to the public side. Only a generic finding, retyped by hand,
  comes back (see note 001).
