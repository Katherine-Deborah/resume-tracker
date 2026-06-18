# Session Context — Project Tracker + Master Resume Automation System

## What This File Is
Running handoff document. Updated at the end of every session. Read this at the start of each new session instead of re-reading REQUIREMENTS.md from scratch.

---

## Project Goal
Build a local, zero-cost Python CLI tool (`tracker`) that watches `~/Documents` for new project folders, bootstraps a `requirements.md` template per project, periodically scans for file activity and milestone progress, and syncs resume bullets + skills into `~/Documents/.resume-tracker/master_resume.json`. No APIs, no databases, no LLM calls — pure Python standard library + `watchdog`, `schedule`, `pyyaml`, `colorama`.

The master resume feeds a separate downstream JD-tailoring agent (already built separately). This system only keeps the source of truth current.

---

## Current State

**Sessions complete: 1 + 2 + 3 + 4 + 5 — PROJECT COMPLETE**

```
pip install -e .             ✓
tracker --help               ✓
tracker init                 ✓  (already run — .resume-tracker/ exists at ~/Documents/.resume-tracker/)
tracker watch                ✓  (foreground; runs scan every scan_interval_minutes via schedule)
tracker watch --daemon       ✓  (writes PID to watcher.pid, detaches on Windows)
tracker watch --stop         ✓  (taskkill on Windows)
tracker scan                 ✓  (runs scan + syncs resume)
tracker status               ✓  (colored summary table: green=active, yellow=stale, red=overdue, dim=completed/abandoned)
tracker status <name>        ✓  (colored detail view from .tracker/status.json)
tracker resume               ✓  (raw JSON dump of master_resume.json)
tracker resume export        ✓  (writes master_resume.md)
python -m pytest tests/ -v   ✓  109/109 tests pass (101 original + 8 E2E)
```

**What exists in `~/Documents/.resume-tracker/` right now:**
```
~/Documents/.resume-tracker/
├── config.yaml
├── master_resume.json
├── project_registry.json
└── logs/              (tracker.log written here when watcher runs)
```

**Project root now also contains:**
```
C:\Users\Katherine\Documents\resume\automated-resume-tracker\
├── README.md                        ← Session 5 (complete)
└── tests/test_e2e.py                ← Session 5 (8 E2E tests)
```

---

## Full Directory Structure

```
C:\Users\Katherine\Documents\resume\automated-resume-tracker\
├── REQUIREMENTS.md                  ← full spec (source of truth)
├── SESSION_CONTEXT.md               ← this file
├── pyproject.toml
├── resume_tracker/
│   ├── __init__.py                  (empty)
│   ├── cli.py                       ← all 11 subcommands; fully wired
│   ├── config.py                    ← load/save/validate config.yaml; FRAMEWORK_SKILLS set
│   ├── models.py                    ← all dataclasses
│   ├── notifier.py                  ← Notifier base + LogNotifier
│   ├── resume_updater.py            ← sync_resume(), export_markdown(), skill categorization
│   ├── scanner.py                   ← run_scan(), display_status(), all helpers
│   ├── utils.py                     ← parsers, locking, timestamps
│   └── watcher.py                   ← watchdog observer + reconciliation
├── tests/
│   ├── __init__.py
│   ├── test_config.py               ← 8 tests
│   ├── test_resume_updater.py       ← 23 tests
│   ├── test_scanner.py              ← 27 tests
│   ├── test_utils.py                ← 28 tests (incl. 3 init integration tests)
│   └── test_watcher.py              ← 15 tests
```

**Not yet created:**
- `README.md`                        (Session 5 — TODO)

---

## Key Design Decisions

### File Locking — Cross-Platform Sentinel File
`REQUIREMENTS.md` mentioned `fcntl` (Unix-only). Decision: use a `.lock` sibling file instead.
- `utils.file_lock(path)` context manager
- Creates `<filename>.lock` on acquire (atomic `O_CREAT | O_EXCL`)
- Deletes on release; stale lock (>60s old) is auto-removed
- Timeout: 10 seconds, then raises `TimeoutError`
- **`write_json` already handles locking internally — never double-lock.**

### `tracker init` Target Directory
Creates `.resume-tracker/` inside `~/Documents/`. Already run — **do not re-run in future sessions.**

### Existing Folders on First `tracker watch`
On startup reconciliation, all untracked top-level folders in `~/Documents` are bootstrapped automatically. Existing `.tracker/` or `requirements.md` are never overwritten.

### `config.yaml` — Extra Keys Beyond Spec
- `max_nag_count: 5` — max unfilled-requirements reminders
- `daily_summary_hour: 9` — hour for daily summary notification

### `pyproject.toml` Build Backend
Using `setuptools.build_meta` (not `setuptools.backends.legacy:build`).

### Test Monkeypatching for Home Directory
`Path("~/Documents").expanduser()` uses `os.environ['USERPROFILE']` on Windows. Tests that redirect `tracker init` must use:
```python
monkeypatch.setenv("USERPROFILE", str(tmp_path))
monkeypatch.setenv("HOME", str(tmp_path))
```
NOT `monkeypatch.setattr("pathlib.Path.home", ...)`.

### Recursive Observer with Depth Filtering (Session 2)
The watchdog `Observer` runs with `recursive=True`. Events are filtered by depth inside the handler:
- Dir events (`Created/Deleted/Moved`): only if `Path(event.src_path).parent == watch_dir`
- File events (modified `requirements.md`): only if `Path(event.src_path).parent.parent == watch_dir`

### PollingObserver in Tests (Session 2)
Tests use `watchdog.observers.polling.PollingObserver(timeout=0.1)` for reliability on Windows. Production uses native `Observer`. `start_watcher()` accepts an optional `observer_class` kwarg for injection.

### `_reconcile()` is Standalone (Session 2)
Startup reconciliation is a module-level function `_reconcile(watch_dir, tracker_root, cfg, notifier)` — directly testable and called once before the observer loop starts.

### Debounce (Session 2)
`_TrackerEventHandler._debounce: dict[str, float]` maps path → `time.monotonic()` of last event, protected by `threading.Lock`. `DirCreated` events for the same path within 2 seconds are silently dropped.

### Daemon Mode — Windows (Session 2)
```python
subprocess.Popen(
    [sys.executable, "-m", "resume_tracker.cli", "watch"],
    creationflags=0x00000008 | 0x00000200,  # DETACHED_PROCESS | CREATE_NEW_PROCESS_GROUP
    stdin=subprocess.DEVNULL, stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL,
)
```
Parent writes child PID to `tracker_root/watcher.pid` and returns. `stop_watcher()` uses `taskkill /PID <pid> /F` on Windows, `SIGTERM` on Unix.

### Registry Read-Modify-Write Pattern
Always: `read_json(path)` → modify in memory → `write_json(path, data)`. Never overwrite from scratch. `write_json` lock is implicit.

### UTF-8 BOM Handling (Session 4 fix)
Windows tools (PowerShell `Set-Content`, some editors) write UTF-8 BOM (`﻿`) into files. Two fixes applied:
- `read_json()` in `utils.py` uses `encoding="utf-8-sig"` — silently strips BOM from any JSON file.
- `_read_requirements()` in `scanner.py` and the `req_path.read_text()` call in `resume_updater.py` use `encoding="utf-8-sig"` — prevents BOM from breaking `parse_project_title()` and other parsers.
- **Never write tracker JSON files from PowerShell** (`Set-Content -Encoding utf8` adds BOM on PS5.1). Always use Python's `write_json()` or `write_text(encoding="utf-8")`.

### Ignore Logic Priority Order
`_should_ignore(name, path)` in `watcher.py`:
1. `path.is_symlink()` → skip (log warning)
2. `name == ".resume-tracker"` → skip (hard-coded)
3. `name in cfg["ignored_folders"]` → skip
4. `fnmatch.fnmatch(name, pattern)` for any `cfg["ignored_patterns"]` → skip

### Test Polling Helper
Live observer tests use `_wait(condition, timeout=3.0, interval=0.1)` — polls every 100ms. Only "nothing happened" assertions use `time.sleep(1.0)`.

---

## Data Models (`resume_tracker/models.py`)

All models have `.to_dict()` and `.from_dict()` classmethods.

```python
MilestoneEntry(text, target_date, completed)

ProjectEntry(id, name, path, status, created_at, last_activity,
             requirements_filled, requirements_stale, nag_count, last_nag,
             milestones_total, milestones_completed,
             detected_skills, declared_skills, resume_synced)

StatusSnapshot(last_scan, file_count, file_types, last_file_modified,
               days_since_activity, status, milestones, detected_skills,
               requirements_complete)

SkillsSection(languages, frameworks, tools, other)

ResumeProject(source_project_id, title, date_range, description,
              technologies, bullets, status)

MasterResume(version, last_updated, education, experience, projects, skills)
  └── MasterResume.empty(timestamp)  ← factory for blank scaffold
```

Valid `ProjectEntry.status`: `not_started`, `active`, `stale`, `overdue`, `completed`, `abandoned`

---

## Config Schema (`resume_tracker/config.py`)

- `load_config(tracker_root=None) -> dict`
- `save_config(cfg, tracker_root=None)`
- `validate_config(cfg) -> list[str]`
- `set_config_value(cfg, key, value) -> dict`
- `get_tracker_root(config=None) -> Path` — resolves `watch_directory` + appends `.resume-tracker`
- `FRAMEWORK_SKILLS` set — skills from `dependency_file_to_skill_map` that are "frameworks" (used in Session 4 for categorization)

---

## Utility Functions (`resume_tracker/utils.py`)

### Timestamps
- `utc_now() -> str` — `"2026-05-24T10:00:00Z"`
- `days_since(utc_str) -> float`
- `utc_to_local_display(utc_str) -> str`
- `month_year(utc_str) -> str` — `"May 2026"`

### JSON I/O
- `read_json(path) -> dict | list`
- `write_json(path, data, *, lock=True)` — atomic write via `.tmp` rename, built-in locking

### `requirements.md`
- `render_requirements_template(created_at) -> str`
- `is_template_filled(content) -> bool`
- `parse_milestones(content) -> list[MilestoneEntry]`
- `parse_resume_bullets(content) -> list[str]`
- `parse_project_title(content) -> str`
- `parse_description(content) -> str`
- `parse_declared_skills(content) -> list[str]`
- `parse_completion_criteria(content) -> str`

---

## Notifier API (`resume_tracker/notifier.py`)

```python
class Notifier:
    def send(self, title: str, body: str, priority: str = "normal") -> None: ...

class LogNotifier(Notifier):
    def __init__(self, log_dir: Path) -> None: ...
    # RotatingFileHandler: tracker.log, 1MB max, 3 backups
    # priority="high" → WARNING; else → INFO
```

---

## Watcher API (`resume_tracker/watcher.py`)

```python
_initial_status(now: str) -> dict        # module-level helper
_reconcile(watch_dir, tracker_root, cfg, notifier) -> None
start_watcher(tracker_root, cfg, daemon=False, observer_class=None) -> None
stop_watcher(tracker_root) -> None

class _TrackerEventHandler(FileSystemEventHandler):
    _bootstrap_project(self, proj_path: Path) -> None   # idempotent
    _should_ignore(self, name: str, path: Path) -> bool
    _mark_abandoned(self, proj_path_str: str) -> None
    _update_path(self, old_path_str: str, new_path_str: str) -> None
```

Initial `status.json` shape written by `_initial_status()`:
```json
{
  "last_scan": "<utc_now>", "file_count": 0, "file_types": {},
  "last_file_modified": "", "days_since_activity": 0, "status": "not_started",
  "milestones": {"total": 0, "completed": 0, "overdue": 0, "next_due": null},
  "detected_skills": [], "requirements_complete": false
}
```

---

## CLI (`resume_tracker/cli.py`)

Entry point: `tracker = resume_tracker.cli:main`

**Fully wired:**
- `tracker init`
- `tracker watch [--daemon] [--stop]`
- `tracker complete <project>`
- `tracker abandon <project>`
- `tracker reactivate <project>`
- `tracker config` / `tracker config set <key> <value>`
- `tracker ignore <folder>` / `tracker unignore <folder>`

**Stubbed (prints helpful message if module missing):**
- `tracker status [project]` — needs `scanner.display_status`
- `tracker scan` — needs `scanner.run_scan`
- `tracker resume [export]` — needs `resume_updater.export_markdown`

**Helper:** `_find_project(registry, name)` — case-insensitive partial match.

---

## Resume Updater API (`resume_tracker/resume_updater.py`)

```python
# Public
sync_resume(tracker_root: Path, cfg: dict, registry: dict) -> None
  # Called at end of run_scan(). Updates master_resume.json.
  # Modifies registry project dicts in place: sets resume_synced=True.
  # Skips: requirements_filled==False, new abandoned projects.
  # Abandoned projects with existing entries: sets status="abandoned".
  # Completed projects: closes date_range ("Month YYYY - Month YYYY").

export_markdown(tracker_root: Path) -> None
  # Writes tracker_root/master_resume.md in human-readable markdown.
  # Called by `tracker resume export`.

# Private helpers
_sync_project_entry(...)  # called inside sync_resume
_rebuild_skills(resume, projects, cfg) -> None
_categorize_skill(skill: str, cfg: dict) -> str  # 'frameworks'|'languages'|'tools'|'other'
```

### Skill categorization priority (inside `_categorize_skill`)
1. `skill in FRAMEWORK_SKILLS` → `"frameworks"`
2. `skill in dependency_file_to_skill_map.values()` → `"tools"` (checked before ext map — "Docker" is in both)
3. `skill in file_extension_to_skill_map.values()` → `"languages"`
4. Otherwise → `"other"`

### Bullet handling
- `parse_resume_bullets()` already strips `(YYYY-MM-DD)` date suffix — bullets stored as plain text.
- Sync is full-replace: bullets in resume = current bullets in requirements.md.
- Completion date lives in `date_range`, not per-bullet.

### Integration with scanner
`scanner.py`'s `run_scan()` calls `sync_resume(tracker_root, cfg, registry)` BEFORE `write_json(registry_path, registry)`, so `resume_synced` flags are included in the single registry save.

---

## Scanner API (`resume_tracker/scanner.py`)

```python
# Public
run_scan(tracker_root: Path, cfg: dict) -> None
display_status(tracker_root: Path, cfg: dict, project_name: str | None = None) -> None

# Private helpers
_file_activity(proj_path) -> (file_count, file_types, last_modified_utc, days_since)
_detect_skills(proj_path, cfg) -> list[str]          # extension + dependency file maps
_milestone_summary(milestones) -> dict               # {total, completed, overdue, next_due}
_determine_status(req_filled, milestones, days, threshold, criteria) -> str
_update_history(history_path, snapshot) -> None      # append + cap at 365
_dispatch_notifications(notifier, results) -> None   # stale/overdue/completed
```

### Flaky test fix (Session 3 end-of-session):
`test_requirements_md_fill_detected` in `test_watcher.py` was intermittently failing in the full suite. Root cause: the PollingObserver might still be mid-cycle when `_wait` returns and the test immediately overwrites `requirements.md`. Fix: added `time.sleep(0.3)` between the two `_wait` calls so the observer has a stable snapshot baseline before we write the filled content. 78/78 now stable across 3 consecutive full-suite runs.

### Key scanner behaviors:
- `run_scan` re-parses `requirements.md` each run (catch-up if watcher was off) and updates `requirements_filled` in registry
- Skips `completed` and `abandoned` projects
- Saves registry once after all projects (not per-project)
- `_file_activity` excludes `.tracker/`, `.git/`, `node_modules/`, `__pycache__/`, `.venv/`; caps at 10,000 files
- Notifications fire on every scan (log-based; no deduplication needed)
- Schedule wiring into `start_watcher()` deferred to Session 5

---

## ~~TODO — Session 3: Progress Tracker + Scanning Engine~~ DONE

**Files to create:**
- `resume_tracker/scanner.py`
- `tests/test_scanner.py`

**`run_scan(tracker_root, cfg)`** — called by `tracker scan`
- Load registry, iterate non-completed/non-abandoned projects
- Per-project pipeline:
  1. **File activity:** recursive walk excluding `.tracker/`, `.git/`, `node_modules/`, `__pycache__/`, `.venv/`; count by extension; find latest mtime; calculate `days_since_activity`; cap at 10,000 files (log warning if exceeded)
  2. **Skill detection:** map extensions via `cfg["file_extension_to_skill_map"]`; check for dependency/config files via `cfg["dependency_file_to_skill_map"]`
  3. **Milestone parsing:** use `parse_milestones()` from utils; count total, completed, overdue (past target date + not checked); find next due date
  4. **Status determination (priority order):**
     1. All milestones checked AND completion criteria non-empty → `completed`
     2. Any milestone overdue → `overdue`
     3. `days_since_activity > stale_threshold_days` → `stale`
     4. `requirements_filled == False` → `not_started`
     5. Otherwise → `active`
  5. **Write** `status.json` (overwrite) and append to `history.json` (cap at 365 entries, drop oldest)
  6. **Update** registry entry: status, last_activity, milestone counts, detected_skills
- After all projects: dispatch notifications (stale, overdue, completed)

**`display_status(tracker_root, cfg, project_name=None)`** — called by `tracker status`
- No `project_name`: summary table of all projects
- With `project_name`: detailed view for one project (from its `status.json`)

**`history.json` format:**
```json
[{"timestamp": "2026-05-24T10:00:00Z", "status": "active", "file_count": 42, ...}]
```

**Notification triggers (via `LogNotifier`):**
- Stale: "Project [name] has had no activity for [N] days. Next milestone: '[m]' due [date]."
- Overdue: "Project [name] has [N] overdue milestone(s). Earliest: '[m]' was due [date]."
- Completed: "Project [name] marked complete! [N] resume bullets synced."
- Daily summary: once per day at `cfg["daily_summary_hour"]` — total active/stale/overdue, upcoming milestones in 7 days

**Scheduled scan loop:**
- Use `schedule` library inside `tracker watch` (foreground); `tracker scan` runs a single immediate scan
- Wiring the scan loop into `start_watcher()` can wait until Session 5

**Tests:** status determination (all 5 cases), file activity analysis, skill detection, milestone counting, `status.json` written correctly, `history.json` appends + caps, registry updated.

---

## ~~TODO — Session 4: Resume Updater + Bullet Sync~~ DONE

**Files created:**
- `resume_tracker/resume_updater.py`
- `tests/test_resume_updater.py` (23 tests)

**Files modified:**
- `resume_tracker/scanner.py` — `sync_resume()` called at end of `run_scan()`, before registry save
- `resume_tracker/cli.py` — `tracker resume` and `tracker resume export` were already stubbed/wired

---

## ~~TODO — Session 5: CLI Polish + Integration Testing~~ DONE

**Files created:**
- `tests/test_e2e.py` — 8 E2E integration tests (scanner + resume pipeline)
- `README.md` — installation, usage, commands, config reference

**Files modified:**
- `resume_tracker/cli.py` — `colorama.init(autoreset=True)` in `main()`
- `resume_tracker/scanner.py` — color in display functions; nag counter in `run_scan()`; new `dispatch_daily_summary()`
- `resume_tracker/watcher.py` — `schedule` wiring for periodic scan + daily summary

---

## How To Resume Each Session

**Session 5:**
1. Read this file. Confirm all tests pass.
2. Polish CLI, add colors, wire E2E tests, write README.
3. Verify: `pip install -e .` fresh → run full lifecycle manually.
