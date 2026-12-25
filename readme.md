# Personal Archive Manager (PAM) v0.5 Beta RC1

## Overview
Personal Archive Manager (PAM) is a Windows desktop application for indexing, searching and analysing personal file archives. It uses a simple launcher-and-sidecar interface, with local SQLite storage and no cloud service requirement.

PAM is being developed in stages. **This release focuses on search, safe indexing, saved index archives and statistics.** Organisation, consolidation and assisted file operations remain future work.

## Features in RC1

### Search
* Search indexed filenames and paths, including partial matches.
* Search extractable document contents in supported text, PDF and Microsoft Word files.
* Choose a search scope in the Search window, including filename, filename and path, and contents.
* Browse results from the local index.

**Note on content search limitation:** PAM searches only text it can extract. Image-only scanned PDFs cannot be searched unless they already contain a searchable text layer. PAM does **not** currently perform optical character recognition (OCR). A missing result does not necessarily mean a document lacks the term; extraction and indexing limitations can also affect results.

### Indexing and reliability

* Index a selected directory, optionally including its subdirectories.
* Build and rebuild a SQLite-backed file index.
* Reuse indexed information where possible during incremental re-indexing.
* Show indexing progress and an estimated time remaining. Early estimates can fluctuate considerably.
* Stop an indexing operation safely. Interrupted indexing never activates a partially built database. The previous valid index is preserved, if one exists. Build a replacement database separately and validate it before activation, retaining a previous-index backup for recovery.
**Note on Scope:** PAM indexes one selected root per active index. Saved index archives allow users to retain and switch between indexed roots; this is not simultaneous multi-root searching.

### Indexing Performance Note
Indexing time depends on several factors, including the number and types of files, document complexity, and storage performance. Archives stored on external USB drives may take longer to index than those on internal drives, depending on the connection and hardware. The estimated time remaining (ETA) may fluctuate during indexing, particularly while PAM is processing files of varying complexity. This is normal and does not necessarily indicate a problem.

### Saved index archives

* Save the current index as a named archive.
* Load a saved archive, restoring its database, settings and associated reports.
* Reset the active index without deleting saved archives.
* Use validation and rollback handling when restoring saved archives.
**Note:** These features manage index snapshots and reports, not copies of every original document in the indexed folders.

### Statistics and archive analysis
PAM generates a self-contained HTML statistics report with:
* Indexed file and folder counts.
* Empty-folder and single-file-folder counts.
* Largest file and largest folders.
* File-type and extension breakdowns.
* Files per folder.
  
* **Direct and recursive** file counts and sizes for indexed folders.
* Similar-folder *candidates* based on matching folder names.
* Indexing duration when generated after an indexing operation. The initial report is saved as `statistics.html`. Subsequent re-indexing writes `statistics_reindex.html`, preserving the initial report. Both identify their indexing type.
**Note:** Recursive sizes describe indexed files within each folder and its descendants. A single overall archive-size figure is not yet displayed as a separate headline statistic.

### Interface
PAM uses a launcher with dedicated sidecar windows for functions such as Search, Index, Statistics and Settings. Some launcher entries (with grey icons) represent areas still under development and are not implemented in RC1.

## Not yet implemented / parked for later
*These features are not in this release*

### Archive management
* Advanced directory comparison and merging, including duplicate and unique-file analysis.
* Analysis of unusual files and extensions.
* More comprehensive similar-folder comparison.
* Archive organisation suggestions.
* Assisted archive actions and restructuring.

### Search and reporting improvements
* Selectable search modes such as Starts With, Ends With, Exact Match and Extension.
* Configurable search-result opening behaviour.

### Advanced features
* OCR indexing for scanned PDFs.
* AI-assisted categorisation.
* AI image recognition and tagging.

## Design philosophy

**Search → Analyse → Organise → Consolidate → Act**

PAM is being built around reliable indexing and search first. Later stages will help users understand, organise and eventually act on their archive structure, while keeping file-management decisions under user control.

## Technical notes
* Python desktop application using Tkinter and SQLite.
* Local-first operation; no cloud dependency for core indexing and search.
* HTML reports are self-contained and can be opened in a browser.
* Source files are not automatically moved, merged or deleted by the search and analysis features.

## Project goal
Make large personal file archives easier to search, understand and maintain without requiring users to manage a complex database system.

PAM's core roadmap is intended to remain free/donationware. RC1 is a **release candidate**, not a declaration that every future roadmap feature is complete.

