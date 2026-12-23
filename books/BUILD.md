# How the books were built

Damon Smith wrote the five volumes of *The Living Soil Encyclopedia*. Each book has two complete reader editions. Together the five books contain 1,099 PDF pages in either edition.

## From manuscript to reader editions

The original working manuscripts used HTML and print stylesheets. The repository’s earlier WeasyPrint tools document that stage. Subsequent editorial review, artwork, typesetting, safety additions, navigation and accessibility work were completed separately for each volume. Running the earlier build script alone will produce different files from these editions.

| Book | Edition | Production notes |
|---|---|---|
| 1 · The Living Soil | Public 13 | The standard PDF uses Ghostscript compression. The larger archive retains the full-resolution illustrations. Each PDF has 209 pages, including the enlarged views. |
| 2 · Inputs and Amendments | Revision 2 | The manuscript was typeset with ReportLab. The six approved vector drawings were placed in the chapters and the enlarged views. The revision incorporates the six approved safety additions. The standard file uses lossless compression and reuses drawing streams. |
| 3 · Crops and Guilds | Release 03 | The last revision added the cross-reference to page 144 from pages 28 and 28A. Both files contain 207 PDF pages. |
| 4 · Plant Health and Defense | Release 01 | The final editorial corrections were applied before the two tagged editions were prepared. Both contain 232 PDF pages. |
| 5 · Field Companion | Release 02 | The final corrections on pages 125 and 127 were incorporated, including the link from page 127 to page 124. Both editions contain 138 PDF pages. |

The final packaging step copied the approved reader PDFs byte for byte. Only their filenames changed. Each copy was checked against its original SHA-256 record. PDFium extracted and compared the text of each pair page by page, ignoring differences in whitespace. All five pairs matched. Private proofs, editorial correspondence and production masters are excluded.

## Download and verify

Download the PDFs individually from the [book list](README.md). The full-resolution edition of Book 1 uses Git Large File Storage. When using Git, install Git LFS and run `git lfs pull` from the repository root. The full PDF is 223,019,725 bytes. A small text pointer in its place means the download is incomplete.

The [edition inventory](editions.csv) records the PDF filenames, source filenames, editions, page counts, byte counts and SHA-256 hashes. Verification covers these exact files. Source layouts and private editorial records are outside this distribution.

From the folder containing the ten PDFs and the checksum file, run the following in PowerShell.

```powershell
$checks = Import-Csv -LiteralPath .\editions.csv
if ($checks.Count -ne 10) { throw 'Expected ten editions' }
foreach ($row in $checks) {
    $file = Get-Item -LiteralPath $row.filename -ErrorAction Stop
    $hash = (Get-FileHash -LiteralPath $file.FullName -Algorithm SHA256).Hash
    if ($hash -ne $row.sha256 -or $file.Length -ne [long]$row.bytes) {
        throw "Check failed for $($file.Name)"
    }
    Write-Output "Verified $($file.Name)"
}
```

On Linux, run `sha256sum -c SHA256SUMS.txt`. On macOS, run `shasum -a 256 -c SHA256SUMS.txt`. To check an individual file, compare its SHA-256 with the matching line in the checksum file.
