# Product Definition

## Status

This is a provisional product definition to guide future development, not a finalized technical specification. It describes product intent and boundaries; implementation choices remain open.

## Purpose

Provide a composable, read-only way to search, retrieve, and display information from a user's existing Markdown notes. The product is intended to serve as one component of a larger personal knowledge management (PKM) system, not to replace or own that system.

## Scope and requirements

- Search, retrieve, and display content from existing Markdown files.
- Treat the user's Markdown files as the source of truth. Reading notes must not modify them.
- Support use through a command-line interface, machine-readable JSON output, and a programmatic API.
- Keep core product capabilities usable independently of any particular user interface, so different interfaces can present them.
- Permit disposable internal indexes or caches to support retrieval. These are derived from the Markdown files, are not authoritative, and may be rebuilt or discarded.

## Non-goals

- Authoring, editing, or managing the user's notes.
- Replacing the user's Markdown files with a separate authoritative content store.
- Requiring a particular PKM workflow, note organization, or user interface.
- Committing to a programming language, framework, database, or specific architecture in this definition.

## Architectural principles

- **Preserve user ownership:** Treat notes as user-owned files and leave them unchanged.
- **Keep derived state disposable:** Internal indexes and caches may aid search, but must remain secondary to the Markdown source.
- **Separate capabilities from presentation:** CLI, JSON, API, and any future interface should access the same product capabilities rather than define separate behavior.
- **Enable composition:** Keep the product's responsibilities bounded so it can fit into a larger PKM system.
- **Make retrieval inspectable:** Results should remain grounded in the source notes and provide a way to identify the relevant source.

## Possibilities and future considerations

A graphical interface may be added in the future, using the same capabilities as the CLI and programmatic API. This is a possibility, not a current requirement. Other integrations and retrieval enhancements may also be considered later, provided they preserve the product's read-only relationship to user notes and keep derived state non-authoritative.
