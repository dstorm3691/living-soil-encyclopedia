# How the books were built

Damon Smith wrote the five volumes of *The Living Soil Encyclopedia*. Each book has two complete reader editions. Together the five books contain 1,148 PDF pages in either edition.

## From manuscript to reader editions

The original working manuscripts used HTML and print stylesheets. The repository’s earlier WeasyPrint tools document that stage. Subsequent editorial review, artwork, typesetting, safety additions, navigation and accessibility work were completed separately for each volume. Running the earlier build script alone will produce different files from these editions.

| Book | Edition | Production notes |
|---|---|---|
| 1 · The Living Soil | Public 13 | The standard PDF uses Ghostscript compression. The larger archive retains the full-resolution illustrations. Each PDF has 209 pages, including the enlarged views. |
| 2 · Inputs and Amendments | Revision 2 | ReportLab typesetting, six vector drawings in the chapters and enlarged views, and six safety additions. The 313 original pages and 14 visual plates give 327 pages. |
| 3 · Crops and Guilds | Release 03 | Pages 28 and 28A retain the cross-reference to page 144. The 207 original pages and 12 visual plates give 219 pages. |
| 4 · Plant Health and Defense | Release 01 | Both tagged editions retain the final editorial corrections. The 232 original pages and eight visual plates give 240 pages. |
| 5 · Field Companion | Release 02 | The corrections on pages 125 and 127 and the link from page 127 to page 124 remain in place. The 138 original pages and 15 visual plates give 153 pages. |

## Illustrated editions of Books 2–5

The build started with the approved Standard and Full Resolution PDFs of each book. ReportLab produced the new artwork and page layouts. Using pypdf, the build appended the plates in reading order and added page labels, bookmarks, links and accessibility tags. Readers can follow **Open plate** from the original page and **Back to page** from the plate. Original page numbers still work for cross-references.

The full-resolution files preserve the source image data for the added photographs. The standard files use smaller versions where this reduces download size. The build considers the largest view of each image, including details, and targets 200 pixels per inch when reducing resolution. Vector artwork remains scalable.

The [plate index](Plates.csv) maps the 44 subjects to 49 pages. The `page` column identifies the original page, `plate` gives the printed plate label and `pdf_page` counts from the first page of the PDF. Match the book number and plate label to the [image and label register](Image_and_label_sources.csv) for 62 source records, including credits, licenses and details of the selections. The register covers the additions. The original credits remain in each volume.

## Quality checks

Across Books 2–5, all 890 original pages retained their content streams byte for byte. New navigation was added separately. The checks compared extracted text across each edition pair, ignoring whitespace, and verified the destinations of 1,789 existing links in each set. They also checked the new shortcuts, return links and source links. Book 1 remains at Public 13.

The [inventory](editions.csv) retains the original source filenames and revision names. The byte counts and hashes describe the distributed PDFs. The link counts cover Books 2–5. A blank count means that the link audit did not cover that edition. Private proofs, editorial correspondence and production masters are excluded.

## Download and verify

Download the PDFs individually from the [book list](README.md). The full-resolution edition of Book 1 uses Git Large File Storage. When using Git, install Git LFS and run `git lfs pull` from the repository root. The full PDF is 223,019,725 bytes. A small text pointer in its place means the download is incomplete.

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
