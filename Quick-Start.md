# Quick Start

This page walks through the whole loop in a few minutes. If you haven't installed
jasem yet, see [[Installation]].

## 1. Add a task

Give the title, then set any fields with options:

```text
$ jasem todo "pay rent" -d "next friday" -p high -t finance
✓ added #1: pay rent
  priority=high  deadline=2026-06-19  tags=finance
```

`-d` is the deadline, `-p` the priority (`high`, `medium`, `low`), and `-t` a
tag. All are optional; the title is stored exactly as you typed it. See
[[Dates and Values]] for every date jasem understands (`fri`, `+3d`, `june 20`,
…).

> **Tip:** Quote the title and any value with spaces. It keeps shell characters
> like `&`, `!`, `*`, `(`, `)` literal and keeps multi-word text together.

## 2. See what's open

A bare `jasem todo` lists open tasks, soonest deadline first:

```text
$ jasem todo
 Open tasks ──────────────────────────────────────────────
 ●  1  ⚑ high  in 4d  pay rent      #finance  today
 ●  2    med   today  call dentist  #health   2d
 ──────────────────────────── 2 open  ·  1 due today
```

Deadlines show as relative time (`in 4d`, `today`, `overdue`); the last column is
each task's age. Other views: `today`, `week`, `overdue`, `all`. Full details on
the [[Tasks]] page.

## 3. Track some time

The duration comes first, then what you worked on:

```text
$ jasem track 1h30m "code review" -t work
✓ tracked #1 1h 30min · code review · today · #work
```

Review it later:

```sh
jasem track list            # the entries
jasem track report week     # per-day totals, by-tag, top activities
```

See [[Time Tracking]].

## 4. Log spending

The amount comes first, then what it was for:

```text
$ jasem acc 50k "lunch with the team" -t food
✓ recorded #1 50,000 · lunch with the team · today · #food
```

```sh
jasem acc list              # the records
jasem acc report month      # totals for the last 30 days
```

See [[Spending]].

## 5. Get the big picture

Run `jasem` with no arguments for a one-screen [[Dashboard]] — what needs
attention today plus the time and money you've logged, drawn straight from your
files and rendered fully offline.

```sh
jasem
```

## 6. Fix things

Everything is editable by id. The id is shown when you add an entry and in every
list.

```sh
jasem todo done 1                       # mark task #1 complete
jasem todo edit 2 -d tomorrow -p low    # change fields
jasem track edit 1 --time 2h            # correct a duration
jasem acc rm 1                          # delete a record
```

## The mental model

Three namespaces, the same verbs and options everywhere:

```text
jasem todo "<title>"             [-d DATE] [-p PRIO] [-t TAG]   add a task
jasem track <duration> "<work>"  [-d DATE] [-t TAG]             log time
jasem acc   <amount> "<title>"   [-d DATE] [-t TAG] [-n NOTE]   record spending
jasem <todo|track|acc> list      [-t TAG]                       view entries
jasem <todo|track|acc> tags                                     categories in use
jasem <todo|track|acc> edit <id> [options]                      change fields
jasem <todo|track|acc> rm   <id> …                              delete entries
jasem <track|acc>      report    [period] [-t TAG]              totals & charts
```

Plus task-only views (`today`, `week`, `overdue`, `all`, `find`, `done`) and the
no-args dashboard. The whole thing is on one screen: run `jasem help`.

Next: pick a namespace — [[Tasks]], [[Time Tracking]], [[Spending]] — or see
every option value in [[Dates and Values]].
