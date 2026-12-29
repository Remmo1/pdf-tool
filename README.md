# Paperstack v2

Paperstack is a browser-based PDF page organizer. Combine PDFs, rearrange or rotate pages, and export a new file without uploading the originals.
Use it in your browser: https://remmo1.github.io/pdf-tool/

## Get started

1. Open **Paperstack v2.html** in a current desktop browser. The standard copy needs an internet connection to load its libraries.
2. Drop one or more PDFs into the workspace or click **Choose PDFs**. The grid shows pages in export order.
3. Use a page’s arrows to move it earlier or later, including across source files. Select thumbnails to rotate or remove pages in batches. Click **Undo** to reverse the last change.
4. Export before closing or reloading the tab. Workspace changes are not saved automatically and originals are not modified.

## Export options

| Option | Result |
| --- | --- |
| **Save all as one PDF** | One PDF with all pages still in the grid, in the order shown. |
| **Extract selected pages** | One PDF with only the checked pages, in grid order. |
| **Split into single-page PDFs** | One ZIP containing a separate PDF for each page still in the grid, regardless of selection. |

## Work offline

While connected, open the app and click **Save offline copy**. Open the downloaded copy in your browser. The offline copy includes the app and its libraries, but not any PDFs or workspace edits. The standard copy downloads libraries, not your documents; PDF processing happens in your browser.

## Current limitations

- Only PDFs are supported. JPG and Word conversion are not yet implemented.
- Password-protected PDFs, OCR, and editing existing page text are not supported.
- Exports may not preserve bookmarks, interactive form behavior, or digital signatures.

The app also includes a collapsible **README · How to use Paperstack** above the workspace.
