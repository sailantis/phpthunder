# Getting started

Welcome to PhpThunder, a PHP language server, debugger, and workflow extension for VS Code. This quick start covers the shortest path from installation to the first useful result.

## What is needed

| Requirement  | Why it matters                                                   |
| ------------ | ---------------------------------------------------------------- |
| VS Code      | The extension host                                               |
| A PHP binary | Required for debugging, tests, profiling, and Composer tasks     |
| Xdebug       | Required for debugging and profiling                             |
| Composer     | Required when the project uses `vendor/` packages or autoloading |

Code intelligence, diagnostics, and formatting work as soon as the extension activates. A fully configured PHP binary is not required for the first scan.

## First run

Follow these steps the first time a PHP project is opened with PhpThunder:

1. Install the extension from the VS Code marketplace.
2. Open the project folder that contains the PHP sources.
3. Run `PhpThunder: Select PHP Version` and choose the version the project targets.
4. Run `PhpThunder: Configure PHP Interpreters` when a specific PHP binary is needed. If the system `php` is already correct, this step can wait.
5. Open a PHP file and let the initial scan finish.
6. Run `PhpThunder: Reindex Workspace` if you encounter issues after making changes via Composer, or regarding include path settings or the workspace structure in general.

> **Tip:** When the project uses Composer, run `composer install` before opening the folder so `vendor/` symbols are available from the first scan.

![Completion and hover in action](assets/screenshots/v2/open-settings-panel.gif)

## What should appear

Once the initial index is complete, the editor should show:

- **Completion** for classes, functions, constants, members, imported namespaces, and PHPDoc-backed types such as templates, array shapes, aliases, and callback parameters
- **Hover documentation** for symbols and inferred types, including PHPDoc from dependencies and higher-order callback inference
- **Diagnostics** for syntax errors, type mismatches, array-shape key issues, and selected PHPDoc issues
- **Import assistance** that suggests and inserts `use` statements for unresolved short names
- **Test Explorer entries** when PHPUnit or Pest tests exist in the standard locations
- **Todo treeview** that displays project-specific Todo items and related quick actions
- **A status-bar entry** showing the current access state (Free, Trial, or Pro)

## Commands worth memorizing

- `PhpThunder: Select PHP Version` — sets the language level for the current folder
- `PhpThunder: Configure PHP Interpreters` — adds and manages PHP binaries
- `PhpThunder: Reindex Workspace` — rebuilds the index of every project in the workspace
- `PhpThunder: Reindex This Project` (or right-click a folder in the Explorer) — rebuilds only the project that owns the clicked folder

For the detailed setup path, including Composer, include paths, and licensing, see [Installation and activation](02-installation-and-activation.md).

## When to reindex

Run `PhpThunder: Reindex Workspace` when the project structure changes in ways that the extension is unable to detect automatically. For example, when running `composer install` or `composer update` for long-running operations, or when moving or renaming a large number of files outside the editor. Most changes are picked up automatically. You can also reopen the VS Code window to trigger a reindex.

With many folders open, prefer **Reindex This Project** from the Explorer context menu: it only rebuilds the project you clicked, which takes seconds instead of the time a whole-workspace reindex needs for every project.

Folders that contain no PHP files (a Rust crate, a Python SDK, a documentation site) are not indexed at all, so they no longer cost anything on startup. A PHP file that appears in such a folder later still opens a project on demand.

## The indexing status bar

While the server is indexing, the status bar shows how far it has got:

- `PHP Indexing 3/30 · 120/500 files` — project 3 of 30, with 120 of 500 files parsed across the projects currently being scanned
- `PHP Reindexing Project · 45/90 files` — a single project reindex

Hover the entry to see the project root being worked on.

## Next steps

- [Installation and activation](02-installation-and-activation.md) — detailed workspace setup and activation
- [Editor features](03-editor-features.md) — day-to-day editing workflows in detail
- [Debugging](04-debugging.md) — Xdebug setup and launch configurations
