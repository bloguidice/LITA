# LITA™ v3.0 — Loguidice Interactive Text Analyzer

**LITA™ (Loguidice Interactive Text Analyzer)** is a self-contained, browser-based text analysis workbench designed to help writers, students, editors, and technical communicators audit their writing in real time for accuracy, readability, rhythm, and style.

## Live Web Versions

- **itch.io:** https://bill-loguidice.itch.io/lita-loguidice-interactive-text-analyzer
- **Armchair Arcade:** https://armchairarcade.com/perspectives/loguidice-interactive-text-analyzer/
- **fullSTEAMahead365:** https://fullsteamahead365.com/loguidice-interactive-text-analyzer/

## Quick Start

LITA™ v3.0 is packaged as a single standalone HTML file (`LITA.HTML`) with zero external runtime dependencies:

1. Download `LITA.HTML` from this repository.
2. Double-click it to open directly in any modern desktop or mobile web browser—no server, build step, or internet connection required.

## Core Functionality

- **Real-Time, Privacy-First Analysis:** Instantly calculates metrics as you type or paste text, with zero server-side processing. Everything stays locally in your browser.
- **Three View Modes:**
  - **Write Mode:** A distraction-free editor with a Sans/Monospace font toggle, drag-and-drop `.txt`/`.md` file import, live selection word/character counts, and a customizable **Word Goal** progress tracker.
  - **Highlight Mode:** Visually highlights passive voice, adverbs, long and very long sentences, and clicked keywords directly inside your text, with toggleable filters and hover notes.
  - **Markdown Preview:** A safe GitHub Flavored Markdown renderer supporting headings, lists, tables, code blocks, and formatting.
- **Auto-Save:** Automatically persists your draft, word goal, counting preferences, and Light/Dark theme to your browser's `localStorage` so your work survives refreshes and closed tabs.

## Detailed Metrics Dashboard

### Standard-Accurate Counts
- **Words:** Matches standard word processors (Microsoft Word and Google Docs) by preserving contractions (`don't`, `it's`), possessives (`daughter's`), hyphenated compounds (`well-known`), formatted numbers (`3.14`, `$1,250.50`), abbreviations (`Dr.`, `U.S.A.`), and URLs as single words.
- **Characters:** Tracks both total characters (with spaces) and characters without spaces.
- **Letters, Sentences & Paragraphs:** Full international/Unicode letter counting, abbreviation- and decimal-safe sentence detection, and accurate single- or double-newline paragraph counting.
- **Vocabulary & Syllables:** Tracks unique words, vocabulary richness (lexical diversity %), total syllables, average word length, average sentence length, and longest word.

### Readability & Flow
- **Flesch-Kincaid Grade Level:** Estimates U.S. school grade level (e.g., `Grade 10`, `College`).
- **Flesch Reading Ease:** 0–100 readability score paired with a plain-English rating.
- **Gunning Fog Index:** Evaluates prose complexity based on sentence length and multi-syllable words.
- **Reading & Speaking Time:** Estimates silent reading time (default 225 WPM) and speaking time (default 130 WPM), both adjustable to match your pace.

### Smarter Stylistic Checks
- **Passive Voice:** Detects regular and irregular passive constructions (e.g., *"was written"*, *"is often overlooked"*) while filtering out common adjective false positives (such as *"is tired"* or *"was excited"*).
- **Adverbs (`-ly`):** Tracks `-ly` adverbs to help tighten prose while ignoring non-adverbs like *family*, *early*, *only*, and *friendly*.

## Visualizations & Auditing

- **Interactive Sentence Rhythm Graph:** A color-coded bar chart with an average-length reference line visualizes the word count of every sentence. Hover any bar to inspect a sentence, or click it to highlight that sentence inside the editor.
- **Keyword & Phrase Density:** Tracks top **Single Words**, **2-Word Phrases**, and **3-Word Phrases** (excluding common stop words) for SEO and repetition checks. Click any entry to highlight every occurrence in your text.
- **Counting Rules & Accuracy Audit:** Toggle whether hyphenated compounds count as one word or two, optionally strip Markdown syntax before counting, adjust reading/speaking WPM, and inspect a live breakdown of contractions, hyphens, numbers, abbreviations, and URLs—including a comparison against the legacy v2.0 word counter.

## Utilities & Export

- **Find & Replace:** Built-in search and replace bar with match-case and whole-word options.
- **Text Cleanup Tools:** One-click utilities to fix extra spaces, straighten curly quotes, and convert to Sentence Case or Title Case, with Undo support.
- **Import & Multi-Format Export:** Import `.txt` or `.md` files via button or drag-and-drop, copy reports to the clipboard, or download full analysis reports as **Plain Text (`.txt`)**, **Markdown (`.md`)**, or **JSON (`.json`)**.
- **Theme Support & Safety:** Persistent Light/Dark Mode toggle and a confirmation dialog before clearing text to prevent accidental data loss.

## What's New in v3.0

- Rebuilt tokenization engine to eliminate word-count inflation on contractions, possessives, hyphenated words, numbers, and abbreviations.
- Added **Highlight Mode**, **Word Goal Tracker**, **Live Selection Counter**, **Flesch Reading Ease**, **Gunning Fog Index**, **Speaking Time**, **2- and 3-Word Phrase Density**, **Find & Replace**, **Text Cleanup Tools**, and the **Counting Rules & Accuracy Audit** panel.
- Upgraded Sentence Rhythm into an interactive chart with hover previews and click-to-highlight.
- Replaced raw HTML Markdown rendering with a safe GitHub Flavored Markdown preview and added `.md` and `.json` exports alongside `.txt`.

---

&copy; 2026 Armchair Creative Services, LLC
