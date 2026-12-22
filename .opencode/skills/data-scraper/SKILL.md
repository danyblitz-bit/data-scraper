---
name: data-scraper
description: >
  Use when working in the Odd Studios DataScraper repository.
  Covers the Rust and egui project structure,
  build commands, MSVC linker setup, and egui 0.35 API conventions.
---

# DataScraper for Windows

High-performance Windows data scraper with native GUI, async I/O, parallel processing, and SQLite storage.

## Tech Stack
- **GUI**: egui 0.35 + eframe 0.35
- **Async**: tokio 1.53
- **HTTP**: reqwest 0.13 (gzip, brotli, SOCKS, JSON, streaming)
- **HTML parsing**: scraper 0.27 (CSS selectors)
- **DB**: rusqlite 0.40 (bundled, WAL mode)
- **Concurrency**: Tokio tasks and a shared semaphore for HTTP requests
- **Serialization**: serde / serde_json / serde_yaml / csv
- **Config persistence**: YAML

## Project Structure
```
src/
├── main.rs              — entry point, tokio runtime, native options
├── app.rs               — DataScraperApp (eframe::App impl), view routing
├── engine/
│   ├── mod.rs
│   ├── http_client.rs   — pooled HTTP clients, retry logic
│   ├── parser.rs        — CSS selectors for HTML and path extraction for JSON
│   ├── scraper.rs       — ScraperEngine (semaphore throttled)
│   └── scheduler.rs     — interval-based job scheduler
├── gui/
│   ├── mod.rs
│   ├── dashboard.rs     — stat cards view
│   ├── scraper_panel.rs — job CRUD + editor dialog
│   ├── results_panel.rs — results listing with filtering
│   └── settings.rs      — config grid (concurrency, timeout, theme)
├── storage/
│   ├── mod.rs
│   ├── sqlite.rs        — SQLite storage for jobs and results
│   └── export.rs        — CSV/JSON export
└── types/
    ├── mod.rs
    └── config.rs        — ScrapeJob, ScrapeResult, AppConfig, enums
```

## Build & Run

Use a Visual Studio Developer PowerShell with the MSVC C++ tools and Windows SDK installed.
Run the commands from the repository root. If Git for Windows also provides
`link.exe`, check that PowerShell finds the MSVC linker first.

```powershell
Get-Command link.exe -All
cargo test --locked
cargo build --locked
cargo run --locked
```

## egui 0.35 API Notes
- `eframe::App` trait uses `fn ui(&mut self, ui: &mut egui::Ui, frame: &mut eframe::Frame)` — NOT `update()`
- Panels: `egui::Panel::top("id")`, `egui::Panel::bottom("id")`, `egui::CentralPanel::default()` — `TopBottomPanel` was removed
- `Frame::corner_radius()` replaces `Frame::rounding()`
- `ComboBox::from_id_salt()` replaces `ComboBox::from_id_src()`
- `egui::Id::new()` expects `impl Into<Id>` — String no longer works directly
- Grid: use `egui::Grid::new("id").num_columns(n).spacing([x,y]).min_col_width(w)`

## Git
- Keep databases, generated exports, private job definitions and credentials out of commits.
- Commit convention: English, imperative mood, detailed multi-line messages
