# Project Tracker + Master Resume Automation System

## Objective

Build a local, zero-cost Python CLI tool that monitors a user's Documents folder for new project folders, enforces a structured requirements file for each project, tracks progress against defined milestones, and automatically aggregates skills and self-written resume bullet points into a centralized `master_resume.json` file. The system runs as a background daemon and periodic cron job with a pluggable notification interface (implementation of specific notification channels is deferred).

The master resume serves as the single source of truth for a separate downstream agent that tailors resumes to specific job descriptions. This system's job is only to keep that source of truth current and to hold the user accountable for finishing what they start.

---

## Tech Stack

- **Language:** Python 3.10+
- **Filesystem monitoring:** `watchdog` (pip package)
- **Scheduling:** `schedule` (pip package) for the daemon's internal periodic checks
- **Everything else:** Python standard library only (`json`, `pathlib`, `os`, `datetime`, `argparse`, `logging`, `hashlib`, `shutil`)
- **No external APIs, no databases, no LLM calls.** Everything runs locally and is free.

---

## Directory Structure

```
~/Documents/
├── .resume-tracker/                    # Hidden root config directory
│   ├── master_resume.json              # The master resume (source of truth)
│   ├── config.yaml                     # User settings
│   ├── project_registry.json           # Index of all tracked projects
│   └── logs/
│       └── tracker.log                 # Rotating log file
│
├── some-project/
│   ├── .tracker/
│   │   ├── status.json                 # Auto-generated progress snapshot
│   │   └── history.json                # Array of daily snapshots for trend tracking
│   ├── requirements.md                 # User-authored project contract
│   └── ... (user's actual project files)
```

---

## Data Models

### 1. `config.yaml`

```yaml
watch_directory: "~/Documents"
scan_interval_minutes: 60              # How often the progress tracker runs
stale_threshold_days: 3                # Days of no file activity before "stale" flag
ignored_folders:                       # Folders to never track
  - ".resume-tracker"
  - "node_modules"
  - ".git"
  - "__pycache__"
  - ".venv"
ignored_patterns:                      # Glob patterns to ignore
  - ".*"                               # All hidden folders (except .tracker which is internal)
file_extension_to_skill_map:           # Maps file extensions to technology/skill names
  ".py": "Python"
  ".js": "JavaScript"
  ".ts": "TypeScript"
  ".jsx": "React"
  ".tsx": "React + TypeScript"
  ".java": "Java"
  ".cpp": "C++"
  ".c": "C"
  ".rs": "Rust"
  ".go": "Go"
  ".sql": "SQL"
  ".html": "HTML"
  ".css": "CSS"
  ".scss": "SASS/SCSS"
  ".ipynb": "Jupyter Notebooks"
  ".r": "R"
  ".swift": "Swift"
  ".kt": "Kotlin"
  ".dart": "Dart"
  ".sh": "Bash/Shell Scripting"
  ".tf": "Terraform"
  ".yml": "YAML Configuration"
  ".yaml": "YAML Configuration"
  ".docker": "Docker"
  ".proto": "Protocol Buffers"
dependency_file_to_skill_map:          # Maps dependency/config files to skills
  "Dockerfile": "Docker"
  "docker-compose.yml": "Docker Compose"
  "requirements.txt": "pip (Python)"
  "setup.py": "Python Packaging"
  "pyproject.toml": "Python Packaging"
  "package.json": "Node.js/npm"
  "Cargo.toml": "Rust/Cargo"
  "go.mod": "Go Modules"
  "Makefile": "Make"
  "CMakeLists.txt": "CMake"
  ".github/workflows": "GitHub Actions"
  "Jenkinsfile": "Jenkins CI"
  ".gitlab-ci.yml": "GitLab CI"
  "terraform.tfvars": "Terraform"
  "mlflow": "MLflow"
  "dvc.yaml": "DVC (Data Version Control)"
notification_method: "log"             # "log" only for now; pluggable later
```

### 2. `requirements.md` Template

When a new project folder is detected, this template is created at `<project_folder>/requirements.md`:

```markdown
# Project: [FILL IN PROJECT NAME]

## Description
[What is this project? 1-2 sentences.]

## Goals & Milestones
<!-- Add milestones with target dates. The tracker checks these. -->
<!-- Format: - [ ] Milestone description (target: YYYY-MM-DD) -->

- [ ] [Milestone 1] (target: YYYY-MM-DD)
- [ ] [Milestone 2] (target: YYYY-MM-DD)
- [ ] [Milestone 3] (target: YYYY-MM-DD)

## Completion Criteria
<!-- How does the tracker know this project is "done"? -->
[Define what "finished" means for this project.]

## Technologies & Skills
<!-- List the technologies/skills you expect to use or learn. -->
<!-- The tracker also auto-detects from file extensions, but this is your explicit list. -->

- [Skill 1]
- [Skill 2]

## Resume Bullets
<!-- When you hit a milestone, write 1-2 bullet points here. -->
<!-- These get pulled into your master resume automatically. -->
<!-- Format: - Bullet point describing accomplishment (YYYY-MM-DD) -->

## Status
<!-- Do not edit manually. The tracker updates this. -->
- **Status:** not_started
- **Created:** [auto-filled]
- **Last Updated:** [auto-filled]
```

### 3. `project_registry.json`

```json
{
  "projects": [
    {
      "id": "uuid-string",
      "name": "project-folder-name",
      "path": "/absolute/path/to/project",
      "status": "active",
      "created_at": "2026-05-23T10:00:00Z",
      "last_activity": "2026-05-23T10:00:00Z",
      "requirements_filled": false,
      "milestones_total": 0,
      "milestones_completed": 0,
      "detected_skills": [],
      "declared_skills": [],
      "resume_synced": false
    }
  ]
}
```

Valid statuses: `not_started`, `active`, `stale`, `overdue`, `completed`, `abandoned`

### 4. `master_resume.json`

```json
{
  "meta": {
    "last_updated": "2026-05-23T10:00:00Z",
    "version": 1
  },
  "education": [],
  "experience": [],
  "projects": [
    {
      "source_project_id": "uuid-string",
      "title": "Project Name",
      "date_range": "May 2026 - Present",
      "description": "Short description from requirements.md",
      "technologies": ["Python", "Docker", "FastAPI"],
      "bullets": [
        "Built a real-time data pipeline processing 10K events/sec",
        "Implemented CI/CD with GitHub Actions reducing deploy time by 40%"
      ],
      "status": "in_progress"
    }
  ],
  "skills": {
    "languages": ["Python", "JavaScript"],
    "frameworks": ["FastAPI", "React"],
    "tools": ["Docker", "Git"],
    "other": []
  }
}
```

Note: `education` and `experience` are manually populated by the user. Only the `projects` and `skills` sections are auto-managed by the tracker.

### 5. Per-project `status.json`

```json
{
  "last_scan": "2026-05-23T10:00:00Z",
  "file_count": 42,
  "file_types": { ".py": 15, ".md": 3, ".yml": 2 },
  "last_file_modified": "2026-05-23T09:30:00Z",
  "days_since_activity": 0,
  "status": "active",
  "milestones": {
    "total": 5,
    "completed": 2,
    "overdue": 1,
    "next_due": "2026-06-01"
  },
  "detected_skills": ["Python", "Docker", "YAML Configuration"],
  "requirements_complete": true
}
```

---

## Component 1: Folder Watcher

### Purpose
Monitor `~/Documents` for new top-level folder creation and bootstrap tracking infrastructure.

### Features

**F1.1 - Filesystem Monitoring**
- Use `watchdog.observers.Observer` with a custom `FileSystemEventHandler`
- Watch for `DirCreatedEvent` at the top level of the configured watch directory only (not recursive for folder creation detection)
- Ignore folders matching `ignored_folders` or `ignored_patterns` from config
- Run as a background daemon process

**F1.2 - Project Bootstrapping**
- On new folder detection:
  1. Create `.tracker/` subdirectory inside the new folder
  2. Create `requirements.md` from the template (auto-fill created date and folder name as project name)
  3. Create `.tracker/status.json` with initial state
  4. Create `.tracker/history.json` as empty array
  5. Register the project in `project_registry.json`
  6. Dispatch a notification: "New project detected: [folder_name]. Fill out requirements.md to start tracking."

**F1.3 - Requirements Completion Detection**
- On file modification events inside tracked project folders, check if `requirements.md` has been edited (no longer matches the raw template)
- When the template placeholders are replaced with actual content, update `requirements_filled: true` in the registry
- Parse the filled requirements to extract declared skills and milestone count

**F1.4 - Unfilled Requirements Reminder**
- During each scan cycle (see Component 2), check all projects where `requirements_filled == false`
- If `requirements.md` has been unfilled for more than 24 hours since folder creation, dispatch a reminder notification
- Repeat reminder every 24 hours until filled, up to a configurable maximum (default: 5 reminders), then stop nagging but flag in the registry as `requirements_stale`

### Edge Cases

- **Folder renamed:** Treat as deletion of old + creation of new. The watcher should handle `DirMovedEvent` by updating the path in the registry.
- **Folder deleted:** On `DirDeletedEvent`, mark the project as `abandoned` in the registry. Do NOT delete its entry from the registry or remove its data from `master_resume.json` (user may want to reference it later).
- **Rapid folder creation:** Debounce events. If multiple `DirCreatedEvent` events fire within 2 seconds for the same path, process only once.
- **Watcher restart:** On startup, scan the watch directory for any folders that exist but are not in the registry. Bootstrap them as if they were just created, but check if a `requirements.md` or `.tracker/` already exists before overwriting.
- **Permission errors:** Log and skip folders the process cannot read/write. Do not crash.
- **Symlinks:** Do not follow symlinks. Log a warning if a symlink is detected at the top level.

---

## Component 2: Progress Tracker

### Purpose
Periodically scan all tracked projects, assess progress against requirements, update status, and dispatch reminders.

### Features

**F2.1 - Periodic Scanning**
- Run on the interval defined in `config.yaml` (`scan_interval_minutes`, default 60)
- Iterate over all projects in `project_registry.json` that are not `completed` or `abandoned`
- For each project, perform the full scan described below

**F2.2 - File Activity Analysis**
- Recursively walk the project directory (excluding `.tracker/`, `.git/`, `node_modules/`, `__pycache__/`, `.venv/`)
- Count files by extension
- Find the most recently modified file and its timestamp
- Calculate `days_since_activity` from the most recent file modification
- Compare file count and types against the previous scan (stored in `status.json`) to detect meaningful changes

**F2.3 - Skill Detection**
- Map file extensions to skills using `file_extension_to_skill_map` from config
- Check for presence of dependency/config files using `dependency_file_to_skill_map`
- Optionally: parse `requirements.txt`, `package.json`, `Cargo.toml` etc. to extract specific library names (e.g., "fastapi", "torch", "react") as additional skills
- Merge detected skills with declared skills from `requirements.md` (union, no duplicates)

**F2.4 - Milestone Tracking**
- Parse `requirements.md` for milestone lines matching the pattern: `- [ ] ... (target: YYYY-MM-DD)` (incomplete) or `- [x] ... (target: YYYY-MM-DD)` (complete)
- Count total, completed, and overdue milestones
- Determine the next upcoming due date
- A milestone is "overdue" if its target date is in the past and it is not checked off

**F2.5 - Status Determination**
Apply in this priority order:
1. All milestones checked off AND completion criteria section is non-empty → `completed`
2. Any milestone overdue → `overdue`
3. `days_since_activity` > `stale_threshold_days` → `stale`
4. `requirements_filled == false` → `not_started`
5. Otherwise → `active`

Note: `abandoned` is only set manually by the user via CLI or when the folder is deleted.

**F2.6 - Status Snapshot & History**
- Write current scan results to `.tracker/status.json` (overwrite)
- Append a timestamped summary to `.tracker/history.json` (one entry per scan, capped at 365 entries, oldest dropped)
- Update `project_registry.json` with latest status, last_activity, milestone counts, detected skills

**F2.7 - Resume Bullet Extraction**
- Parse the "Resume Bullets" section of `requirements.md`
- Extract any lines matching: `- <bullet text> (YYYY-MM-DD)`
- On each scan, compare extracted bullets against what's already in `master_resume.json` for this project
- If new bullets are found, append them to the project's entry in `master_resume.json`
- If bullets are edited or removed in `requirements.md`, sync the changes to `master_resume.json`
- The bullet text is taken as-is (user-authored, no AI rewriting)

**F2.8 - Skills Aggregation to Master Resume**
- After scanning all projects, rebuild the `skills` section of `master_resume.json`
- Union of all declared + detected skills across all non-abandoned projects
- Categorize into `languages`, `frameworks`, `tools`, `other` using the config mappings
  - Skills from `file_extension_to_skill_map` → `languages`
  - Skills from `dependency_file_to_skill_map` → `tools` (unless they map to a framework)
  - Declared skills that don't match any mapping → `other`
- Skills from `completed` projects are kept. Skills from `abandoned` projects are excluded.

**F2.9 - Notifications**
- **Stale project:** "Project [name] has had no activity for [N] days. Your next milestone '[milestone]' is due [date]."
- **Overdue milestone:** "Project [name] has [N] overdue milestone(s). Earliest overdue: '[milestone]' was due [date]."
- **Project completed:** "Project [name] marked complete! [N] resume bullets synced to master resume."
- **Daily summary:** Once per day (at a configurable time), produce a summary across all active projects: total active, total stale, total overdue, list of upcoming milestones in the next 7 days.
- All notifications go through a `Notifier` base class with a `send(title, body, priority)` method. The default implementation writes to the log file. Other implementations (macOS notifications, email, Slack, etc.) can be plugged in later by subclassing.

### Edge Cases

- **Empty project folder:** If a tracked folder has no files other than `.tracker/` and `requirements.md`, status is `not_started` regardless of time elapsed.
- **Very large projects:** Cap the recursive file walk at 10,000 files. If exceeded, log a warning and use partial results.
- **Binary files:** Only count them; do not attempt to read content. Skill detection is extension-based only.
- **Milestone date parsing failures:** If a milestone line doesn't match the expected format, skip it and log a warning. Don't crash the entire scan.
- **Concurrent access:** Use file locking (fcntl or a .lock file) when writing to `project_registry.json` and `master_resume.json` to prevent corruption if the watcher and scanner run simultaneously.
- **Clock skew:** Use UTC everywhere internally. Convert to local time only for display in notifications.

---

## Component 3: Resume Updater

### Purpose
Keep `master_resume.json` in sync with data from all tracked projects. This is not a standalone service; it runs as part of the progress tracker's scan cycle (F2.7 and F2.8).

### Features

**F3.1 - Project Entry Management**
- When a new project is registered and its `requirements.md` is filled, create an entry in the `projects` array of `master_resume.json`
  - `title`: from the `# Project:` line in requirements.md
  - `date_range`: "[created month/year] - Present"
  - `description`: from the `## Description` section
  - `technologies`: union of declared + detected skills
  - `bullets`: empty array initially
  - `status`: mirrors the project status

**F3.2 - Ongoing Sync**
- Each scan cycle, for each project:
  - Update `technologies` if new skills are detected
  - Sync `bullets` from the Resume Bullets section of requirements.md
  - Update `status` to match current project status
  - When a project becomes `completed`, update `date_range` to "[start] - [completion month/year]"

**F3.3 - Skills Section Rebuild**
- After all projects are scanned, rebuild the top-level `skills` object
- Deduplicate across all projects
- Maintain categorization as described in F2.8

**F3.4 - Version Bumping**
- Increment `meta.version` on every write to `master_resume.json`
- Update `meta.last_updated` timestamp

### Edge Cases

- **Duplicate projects:** If two folders declare the same project name, use the folder path as a disambiguator. Each gets its own entry in the resume.
- **Abandoned projects:** Keep the entry in `master_resume.json` but set `status: "abandoned"`. The downstream JD-tailoring agent can decide whether to include it.
- **Manual edits to master_resume.json:** The system only touches the `projects` and `skills` sections. `education` and `experience` are user-managed and never overwritten. On write, read the existing file first and merge, don't overwrite the whole file.

---

## Component 4: CLI Interface

### Purpose
Provide a command-line interface for manual operations and overrides.

### Commands

```
tracker init                          # Initialize .resume-tracker/ in ~/Documents (or configured dir)
tracker status                        # Show summary of all tracked projects
tracker status <project-name>         # Show detailed status for one project
tracker scan                          # Run a progress scan immediately (don't wait for schedule)
tracker complete <project-name>       # Manually mark a project as completed
tracker abandon <project-name>        # Manually mark a project as abandoned
tracker reactivate <project-name>     # Reactivate a completed or abandoned project
tracker resume                        # Pretty-print the current master_resume.json
tracker resume export                 # Export master_resume.json to a human-readable markdown file
tracker config                        # Show current configuration
tracker config set <key> <value>      # Update a config value
tracker watch                         # Start the folder watcher daemon in the foreground
tracker watch --daemon                # Start the folder watcher as a background process
tracker watch --stop                  # Stop the background watcher
tracker ignore <folder-name>          # Add a folder to the ignore list
tracker unignore <folder-name>        # Remove a folder from the ignore list
```

### Edge Cases

- **No .resume-tracker/ found:** All commands except `init` should print a helpful error: "Run `tracker init` first to set up the tracker."
- **Project name ambiguity:** If multiple projects match a partial name, list them and ask the user to be more specific.
- **Completing a project with no bullets:** Warn the user: "Project [name] has no resume bullets. Add some to requirements.md before or after marking complete."

---

## Session Breakdown for Implementation

### Session 1: Foundation + Data Layer
**Goal:** Set up the project structure, config management, data models, and CLI skeleton.

**Tasks:**
1. Create the Python package structure (`resume_tracker/` with `__init__.py`, `cli.py`, `config.py`, `models.py`, `utils.py`)
2. Implement `config.py`: load/save/validate `config.yaml` with defaults
3. Implement `models.py`: dataclasses or typed dicts for ProjectEntry, MasterResume, StatusSnapshot, MilestoneEntry
4. Implement `utils.py`: file locking, UTC timestamp helpers, template rendering, requirements.md parser
5. Implement `cli.py` skeleton with `argparse`: register all commands, wire up `init` command fully
6. Implement `tracker init`: create `.resume-tracker/` directory, write default `config.yaml`, empty `project_registry.json`, empty `master_resume.json` scaffold
7. Write unit tests for config loading, requirements.md parsing, milestone regex matching, and the init command

**Deliverables:** A working `tracker init` command. All data model classes defined. Requirements parser tested. Config loader tested.

**Estimated scope:** ~400-500 lines of Python + ~150 lines of tests.

---

### Session 2: Folder Watcher + Project Bootstrapping
**Goal:** Implement the watchdog-based folder monitor and the project bootstrapping pipeline.

**Tasks:**
1. Implement `watcher.py`: set up `watchdog` Observer with custom EventHandler
2. Handle `DirCreatedEvent`: bootstrap `.tracker/`, `requirements.md`, register in project_registry
3. Handle `DirDeletedEvent`: mark project as abandoned in registry
4. Handle `DirMovedEvent`: update path in registry
5. Implement event debouncing (2-second window for same path)
6. Implement startup reconciliation: scan watch directory, bootstrap any untracked folders, skip already-tracked ones
7. Implement `FileModifiedEvent` listener for `requirements.md` changes (detect when template is filled)
8. Wire up CLI commands: `tracker watch`, `tracker watch --daemon`, `tracker watch --stop`
9. Implement the `Notifier` base class and `LogNotifier` default implementation
10. Write integration tests: create a temp directory, spin up watcher, create/delete/rename folders, verify registry and file creation

**Deliverables:** A working folder watcher that detects new projects, creates tracking infrastructure, and logs notifications. Daemon mode functional.

**Estimated scope:** ~400-500 lines of Python + ~100 lines of tests.

---

### Session 3: Progress Tracker + Scanning Engine
**Goal:** Implement the periodic scanner that analyzes project progress and updates status.

**Tasks:**
1. Implement `scanner.py`: the core scanning engine
2. Implement file activity analysis: recursive walk, file counting, last-modified detection
3. Implement skill detection: extension mapping, dependency file detection, optional dependency file parsing (requirements.txt, package.json)
4. Implement milestone parsing from requirements.md: regex for `- [ ]`/`- [x]` with date extraction
5. Implement status determination logic (priority-ordered rules from F2.5)
6. Implement status snapshot writing to `.tracker/status.json`
7. Implement history appending to `.tracker/history.json` with 365-entry cap
8. Implement registry update after each scan
9. Implement the scheduled scan loop using `schedule` library
10. Wire up CLI commands: `tracker scan`, `tracker status`, `tracker status <project-name>`
11. Write tests for: status determination logic, milestone parsing, skill detection, file activity analysis

**Deliverables:** A working scanner that produces accurate project status. `tracker scan` and `tracker status` commands functional.

**Estimated scope:** ~500-600 lines of Python + ~150 lines of tests.

---

### Session 4: Resume Updater + Bullet Sync
**Goal:** Implement the resume sync pipeline that keeps master_resume.json current.

**Tasks:**
1. Implement `resume_updater.py`: the sync engine
2. Implement resume bullet extraction from requirements.md
3. Implement project entry creation in master_resume.json (from requirements.md metadata)
4. Implement ongoing sync: detect new/changed/removed bullets, update accordingly
5. Implement skills aggregation across all projects with categorization
6. Implement version bumping and safe file writing (read-merge-write pattern)
7. Integrate the resume updater into the scanner's scan cycle (runs after all projects are scanned)
8. Wire up CLI commands: `tracker resume`, `tracker resume export`
9. Implement markdown export of master_resume.json
10. Write tests for: bullet extraction, skills aggregation, merge logic, export formatting

**Deliverables:** A working resume sync pipeline. master_resume.json stays current automatically. Export to readable markdown works.

**Estimated scope:** ~400-500 lines of Python + ~100 lines of tests.

---

### Session 5: CLI Polish + Notifications + Integration Testing
**Goal:** Complete all remaining CLI commands, notification dispatching, and end-to-end testing.

**Tasks:**
1. Wire up remaining CLI commands: `complete`, `abandon`, `reactivate`, `config`, `config set`, `ignore`, `unignore`
2. Implement the daily summary notification (aggregated across all projects)
3. Implement the unfilled-requirements reminder logic with nag counter and max limit
4. Implement stale/overdue notification dispatching during scan cycles
5. Add colored terminal output for `tracker status` (green=active, yellow=stale, red=overdue, gray=completed)
6. Add error handling and user-friendly error messages for all CLI commands
7. Write end-to-end integration tests: full lifecycle from init → folder creation → fill requirements → scan → milestone completion → resume sync
8. Write a README.md with installation instructions, usage guide, and config reference
9. Create a `setup.py` or `pyproject.toml` for installability (`pip install -e .`)

**Deliverables:** A fully functional, installable CLI tool. All commands working. E2E tests passing. README complete.

**Estimated scope:** ~400-500 lines of Python + ~200 lines of tests + README.

---

## Summary Table

| Session | Focus | Key Deliverables | Est. Lines |
|---------|-------|-----------------|------------|
| 1 | Foundation + Data Layer | `tracker init`, models, config, parsers | ~600 |
| 2 | Folder Watcher | Live folder monitoring, project bootstrapping | ~550 |
| 3 | Progress Tracker | Scanning engine, status logic, milestone tracking | ~700 |
| 4 | Resume Updater | Bullet sync, skills aggregation, master_resume.json | ~550 |
| 5 | CLI Polish + Integration | All CLI commands, notifications, E2E tests, README | ~650 |

**Total estimated:** ~3,050 lines of Python (implementation + tests) across 5 sessions.

---

## Out of Scope (Deferred)

- Specific notification channel implementations (macOS, Slack, email) beyond logging
- Git integration for richer progress tracking
- Auto-detection of project completion (user marks manually for now)
- LLM-powered bullet point polishing (handled by downstream JD-tailoring agent)
- Web UI or dashboard
- Multi-machine sync
- Dependency file deep parsing beyond top-level (e.g., parsing nested lock files)
