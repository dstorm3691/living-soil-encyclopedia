# How the books were built

Damon Smith wrote the five volumes of *The Living Soil Encyclopedia*. Each book has two complete reader editions. Together the five books contain 1,158 PDF pages in either edition.

## From manuscript to reader editions

The original working manuscripts used HTML and print stylesheets. The repository’s earlier WeasyPrint tools document that stage. Subsequent editorial review, artwork, typesetting, safety additions, navigation and accessibility work were completed separately for each volume. Running the earlier build script alone will produce different files from these editions.

| Book | Edition | Production notes |
|---|---|---|
| 1 · The Living Soil | Public 13 | The standard PDF uses Ghostscript compression. The larger archive retains the full-resolution illustrations. Each PDF has 209 pages, including the enlarged views. |
| 2 · Inputs and Amendments | Revision 2 | ReportLab typeset the manuscript. Both editions retain the six vector drawings, enlarged views and six safety additions. Each has 330 pages. |
| 3 · Crops and Guilds | Release 03 | Pages 28 and 28A retain the cross-reference to page 144. Each edition has 221 pages. |
| 4 · Plant Health and Defense | Release 01 | Both tagged editions retain the final editorial corrections. Each has 241 pages. |
| 5 · Field Companion | Release 02 | The corrections on pages 125 and 127 and the link from page 127 to page 124 remain in place. Each edition has 157 pages. |

## Illustrated editions of Books 2–5

The source PDFs were the illustrated Standard and Full Resolution editions of Book 2 Revision 2, Book 3 Release 03, Book 4 Release 01 and Book 5 Release 02. The redesign was applied to each edition separately.

The earlier illustration pass used ReportLab for the plate layouts. For Standard, the build considered the largest view of each photograph, including details, and targeted 200 pixels per inch when reducing resolution. Full Resolution preserved the source images. Vector drawings remain scalable.

### Layout

ReportLab set the three new covers in Baskerville Old Face and Georgia Italic with the border and ornament from the Book 3 design. The Standard edition uses JPEG compression where it reduces the size of new artwork. The full-resolution edition keeps the original RGB image data and transparency of the new covers. Existing photo streams on the plates remain unchanged in each edition.

The illustrated contents start on the original page 4 and continue on lettered pages. The original chapter pages keep their text and numbers. Book 2 adds photo details on pages 58, 138, 256 and 287. Plates follow their subject pages, with three adjustments to keep sentences and lists together. Book 3 places 92A after page 95 and 189A after page 190. In Book 5, plates 59A and 60A follow page 60. The two pages of 86B retain all seven repeated fire warnings.

pypdf kept page references intact during reordering, added links and bookmarks, and updated page labels and the document structure. The plate index records current PDF positions for both formats.

### Checks

The build checked the source PDFs against the prior inventory. It compared chapter content streams, existing link and bookmark destinations, page labels and embedded plate images with the prior editions. The split compost chart was checked for the full sequence of text, apart from whitespace and repeated navigation. PDFium rendered every page and compared the extracted text of each Standard and Full Resolution pair, ignoring whitespace. Poppler independently rendered selected pages in each PDF. External links were checked for preservation of their addresses only.

The final editions preserve the destinations of 2,041 prior links and add 139 links per four-book set. The [plate index](Plates.csv) covers 44 subjects on 50 pages. The `page` column gives the chapter page, `plate` gives the PDF label and `pdf_page` counts from the cover. The [image and label register](Image_and_label_sources.csv) contains 62 credit and source records for the photographs and product examples. Original credits remain in each book.

The [inventory](editions.csv) gives each download’s filename, source revision, original source filename, page count, byte count and SHA-256 hash. For Books 2–5, `original_pages` counts the pages before the plate additions. The first illustrated contents page uses the existing page 4. The remaining guide pages and the visual pages increase the total. Navigation counts apply to Books 2–5. Book 1 remains at Public 13.

### Final navigation and thumbnail checks

The last pass removed two unmarked links from the Book 2 cover. The numbered bookmarks for page 4 in Books 3–5 now say “Illustrated contents,” as does the running header on page 4 in Book 5. The contents thumbnails for plates 63A in Book 3 and 93A in Book 5 now show the complete labels. The full-page illustrations are unchanged.

PDFium rendered and compared all 1,898 pages in these eight PDFs with their previous editions. The only visible differences were the two thumbnail areas and the running header. Extracted text matched exactly apart from that header. Page labels, the remaining link destinations and bookmark destinations were preserved. Poppler provided a second visual check of the affected pages in both formats.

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
