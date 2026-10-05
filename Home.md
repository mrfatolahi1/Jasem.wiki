# jasem

A plain-text **task manager**, **time tracker**, and **spending log** for your
terminal. Short commands with flags, zero dependencies, fully offline, and your
data in human-readable Markdown.

```text
$ jasem todo "pay rent" -d fri -p high -t finance
✓ added #1: pay rent
  priority=high  deadline=2026-06-19  tags=finance

$ jasem todo
 Open tasks ──────────────────────────────────────────────
 ●  1  ⚑ high  in 4d  pay rent      #finance  today
 ●  2    med   today  call dentist  #health   2d
 ──────────────────────────── 2 open  ·  1 due today
```

The text you type is stored exactly as written; flags set the deadline,
priority, and tags. Everything is stored as Markdown in `~/.jasem/` — grep it,
edit it, version-control it, sync it however you like.

## The idea in one minute

Everything is organised into **three symmetric namespaces** that share the same
verbs and options:

| Namespace | What it tracks | Add example |
|-----------|----------------|-------------|
| **`todo`** | tasks / to-dos | `jasem todo "submit report" -d fri -t work` |
| **`track`** | time spent | `jasem track 1h30m "code review" -t work` |
| **`acc`** | money spent | `jasem acc 50k "lunch with the team" -t food` |

Adding takes the entry's text (after a duration or amount for `track`/`acc`)
plus options — `-d` for a date and `-t` for a tag everywhere. Then **`list`**,
**`tags`**, **`edit`**, and **`rm`** view and manage what you already have (plus
`report` for `track`/`acc`, and task-specific views for `todo`). Run
**`jasem`** alone for a one-screen [[Dashboard]].

## Start here

* **[[Installation]]** — install with pipx or pip (Python 3.8+)
* **[[Quick Start]]** — the core loop in five minutes

## Using jasem

* **[[Tasks]]** — `jasem todo`: add, view, search, complete, edit
* **[[Time Tracking]]** — `jasem track`: log time, list, report
* **[[Spending]]** — `jasem acc`: record spending, list, report
* **[[Dashboard]]** — the no-arguments home screen
* **[[Dates and Values]]** — what `-d`, `-p`, `-t`, durations, and amounts accept

## Configuration & internals

* **[[Configuration]]** — every environment variable and file location
* **[[Jalali Calendar]]** — working in the Persian (Shamsi) calendar
* **[[Data Files]]** — the on-disk Markdown format and hand-editing

## Reference

* **[[Command Reference]]** — a one-page cheat-sheet of every command
* **[[FAQ]]** — troubleshooting and common questions

---

jasem is MIT-licensed. Source: <https://github.com/mrfatolahi1/jasem>
