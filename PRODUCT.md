# Product Definition

## Status

This is a provisional product definition, not a finalized technical specification. It describes product intent and boundaries while leaving implementation choices open.

## Purpose

Provide a composable, read-only way to search, retrieve, and display a user's existing Markdown files as one component of a larger personal knowledge management (PKM) system.

## Current requirements

- Search, retrieve, and display existing Markdown files without modifying them. The files remain the source of truth.
- Support literal text, regular expressions, and multiple search terms with AND/OR semantics.
- Provide CLI, machine-readable JSON, and programmatic access. Each JSON result must include a path, title, and excerpt.
- Support macOS and other Unix-like operating systems. Python 3 is an acceptable implementation requirement; the minimum supported version is undecided.
- Anticipate corpora of 2,000 or more Markdown files.
- Disposable internal indexes or caches may be used, but are derived, non-authoritative, and rebuildable.

## Performance hypotheses

Initial investigation targets are approximately 500 ms for 200 Markdown files and 3 seconds for 2,000 files. These are provisional hypotheses, not acceptance criteria; actual performance will depend on the corpus, hardware, and query complexity.

## Non-goals

- Authoring, editing, or managing the user's notes.
- Replacing Markdown files with a separate authoritative content store.
- Requiring a particular PKM workflow, note organization, search executable, database, or technical architecture.

## Architectural principles

- **Keep responsibilities separable:** Search backends, query interpretation, result normalization, and result ranking should be able to evolve independently.
- **Keep public contracts product-owned:** Do not expose a particular external search tool's output format or query semantics as PeterNote's API.
- **Separate capabilities from interfaces:** CLI, JSON, programmatic access, and future interfaces should use the same product capabilities.
- **Preserve user ownership:** Treat notes as read-only source material; derived state must remain secondary and disposable.
- **Enable composition:** Keep the product bounded so it can be used within a larger PKM system.

## Future capabilities

Anticipate fuzzy or approximate content matching that tolerates typographical errors, relevance ranking, and additional interfaces or integrations. A graphical interface is a possibility. These are future considerations, not current requirements.

## Unresolved decisions

The minimum supported Python version; exact query syntax and AND/OR precedence; how titles are determined when notes lack explicit titles; performance acceptance criteria and benchmark conditions; and when, if ever, to introduce persistent indexes.
