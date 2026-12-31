# Zotero Version History

Changes in released versions of Zotero 11 are documented on this page. To follow development, see the [commit log on GitHub](https://github.com/zotero/zotero/commits/). More recent changes may be available in a [beta build](beta_builds).

## Changes in 11.0.1 (December 30, 2026)

- [Security] Fixed multiple security issues
- [Mac] Fixed extra spaces in Word citations inserted after punctuation (since 11.0)
- Fixed author-date citations showing the full date for dates without leading zeros (e.g., "2010-8-1") (since 11.0)
- [Windows/Linux] Fixed empty squares next to menu items without icons (since 11.0)
- [Mac] Fixed icons appearing in context menus (since 11.0)
- [Mac] Fixed scrollbar covering close buttons in tabs menu
- [Mac/Linux] Fixed `file:` links to folders not opening
- [Windows] Fixed some `file:` links to network locations in notes and the reader being blocked

## Changes in 11.0 (December 21, 2026)

**See the [Zotero 11 announcement](/blog/zotero-11) for more details.**

- **Multiple windows and library tabs**
    - Open multiple main windows, each with its own tabs (File → New Window)
    - Open multiple library tabs, each showing its own collection, search, and item selection (File → New Library Tab)
    - Drag tabs between windows, or drag them out of the tab bar to open them in a new window
    - Opening a PDF or note in a new window opens a full main window
    - Tabs can now be pinned, and the library tab of the first window is pinned by default
    - Each window keeps its own item pane sections, quick search mode, and item tree columns
    - Drag items and collections onto a tab to switch to it, or drag them onto the tab bar to open them in a new tab
    - Shift-click the Advanced Search button to open the search in a new window
    - Reopen Closed Tab (Cmd/Ctrl-Shift-T) now also reopens a closed window with all of its tabs
    - New settings section General → Tabs and Windows
- **Search syntax in the quick search bar**
    - Type conditions directly into the search bar, either written out (`creator is smith and (tag is foo or bar)`) or with prefixes (`crispr by:smith after:2020 tag:"to read"`), with recognized conditions highlighted as you type
    - Autocomplete for condition names, item types, creators, and tags
    - Date and count ranges ("year:1970-2000", "added between 2024-02 and 2024-06", "number of tags between 2 and 5")
- **Automatic page numbers in citations**
    - Citation dialog suggests the current page as the locator when citing a document open in the reader
- **Extended date support**
    - Cite date ranges ("1995–1996", "2021/2026"), approximate dates ("ca. 1995", "~2002", "2004-06~"), and BCE dates ("429 BCE") from the Date field
    - Put a date in quotation marks to cite it exactly as written
- **Performance improvements**
    - Much faster loading for large libraries and up to 30% less memory use at startup
    - [Mac] Much faster Word integration — e.g., adding a citation to a 250-citation document when automatic citation updates are enabled now takes about a second instead of 15–30 seconds, and changing styles is two to three times faster
    - [Windows] Faster overall performance
    - Faster syncing of large numbers of downloaded changes
    - Syncing very large files no longer briefly freezes Zotero
    - [Mac] Fixed potential freeze at startup on disks with large numbers of changes
    - Much faster expanding and collapsing of rows with many items selected
    - Fixed high CPU usage and flickering in the items list and reader at certain pane sizes
- Citation and word processor improvements
    - Switching from Add Annotation to Add/Edit Citation turns selected annotations into citations with page locators
    - Remove the bibliography when the last citation is deleted from a document
    - [Mac] Fixed citations being inserted before the {Citation} placeholder when Word's "Typing replaces selected text" option was off
- Reader improvements
    - Reading Mode remembers appearance and zoom
    - Zoom Reading Mode, EPUBs, and snapshots up to 400%
    - Read Aloud automatically switches back to Premium voices when time is available again
    - Read Aloud falls back to current app language for documents in unsupported languages
    - Show reader actions (e.g., annotation changes) in Edit → Undo/Redo
- Search improvements
    - "is" search conditions now ignore case and accents
    - All date fields (e.g., Filing Date) can now be searched with date operators, and Original Date is now treated as a date field
    - Subcollections are shown in submenus in the Advanced Search Collection condition
    - Find attachments, notes, and annotations by key in Title, Creator, Year mode
- File sync improvements
    - Show Zotero Storage quota errors in a banner, with a link to manage storage
    - More reliable file syncing on unreliable connections
- Import from encrypted Mendeley Desktop databases by selecting the .sqlite file
- Broken or malicious plugins can now be blocked between releases
- Right-click and perform actions on unselected collections without selecting them, and drag unselected collections and items without changing the selection
- Exporting a collection now includes the collection itself and its items' memberships, and importing no longer adds every item to the top-level collection
- Added View on PubMed and View on PubMed Central to the Locate menu
- Match duplicate books by ISBN-10/13 equivalence
- Don't merge web link attachments with different URLs
- Convert LaTeX math pasted into notes to math node
- Added Unrelate Items to the item context menu
- Hidden retraction notices no longer reappear
- Show Trash and other special collections when they match the collections filter
- Fixed Software Update window getting stuck on "Applying update…"
- [Windows] Fixed duplicate taskbar pins after updates
- Fixed manual tags missing from tag selector when automatic tags were hidden
- Added Serbian (Latin) locale
- [Linux] 32-bit Linux is no longer supported
- [Security] Updated Mozilla platform to 153.9.0esr
- Various other improvements and bug fixes

### Developer-specific changes/fixes

- Local API improvements
    - Styles requested via the API are downloaded and cached without being installed
    - Added access to synced settings

For plugin-related changes, see [Zotero 11 for Developers](https://www.zotero.org/support/dev/zotero_11_for_developers).

## Older Changes

[View the Zotero 10 changelog](10.0_changelog)
