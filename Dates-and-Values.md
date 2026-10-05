# Dates and Values

jasem never guesses: the text you give an entry is stored exactly as typed, and
every other field is set with an option. This page documents what those options
accept — **dates** (`-d`), **priorities** (`-p`), **tags** (`-t`), and the
**durations** and **amounts** that `track` and `acc` start with.

## Options in general

* Options can go anywhere after the subcommand:
  `jasem todo -p high "pay rent"` and `jasem todo "pay rent" -p high` are the same.
* Each option takes **one** shell word as its value. Quote values with spaces:
  `-d "next friday"`. The long form can attach its value: `--due="next friday"`.
* Unquoted words that aren't options are joined into the text, so
  `jasem todo pay rent -d fri` adds "pay rent".
* `--` ends the options: `jasem todo -- -v flag is broken` adds "-v flag is broken".
* An unknown option or a value jasem can't read is reported and **nothing is
  saved** — no half-read entries.

## Dates (`-d`)

The same grammar everywhere: a task's deadline, and the day a time or spending
entry happened. The resolver tries these forms, in priority order:

| You write | Resolves to |
|-----------|-------------|
| `2026-07-01` | that exact date |
| `+3d`, `+2w`, `+1m` | 3 days / 2 weeks / 1 month from today |
| `-2d`, `-1w`, `-1m` | 2 days / 1 week / 1 month ago |
| `"in 3 days"`, `"in 2 weeks"`, `"in 1 month"` | offset from today |
| `"next friday"`, `"next fri"` … | the next such weekday — never today |
| `"last monday"`, `"last mon"` … | the previous such weekday — never today |
| `tomorrow` | today + 1 |
| `yesterday` | today − 1 |
| `today`, `tonight`, `now` | today |
| `"next week"` | today + 7 |
| `"next month"` | one month ahead (day clamped to month length) |
| `eow`, `"end of week"`, `"this week"` | the coming Friday |
| `friday`, `mon`, `"this tuesday"` … | the next occurrence of that weekday — **today counts** if it matches |
| `"june 20"`, `"20 june"`, `"june 20 2027"` | that calendar date; **rolls to next year** if the date has already passed and no year was given |

Weekday and month **names and common abbreviations** are recognised
(`mon`/`monday`, `jun`/`june`). Month offsets clamp the day (`+1m` from Jan 31
is Feb 28/29).

For **time and spending**, which usually happened in the past, prefer `-1d`,
`yesterday`, or `last mon` — a bare `mon` means the *next* Monday.

### Clearing a deadline

`-d none` removes a task's deadline (on `edit`), or adds a task with none. Any of
`none`, `no`, `clear`, `remove`, `-`, `n/a`, `na`, `null`, `someday`,
`"no deadline"` work. Time and spending entries always have a date, so there
`none` is refused.

### How dates are displayed

Stored dates are absolute (`2026-07-01`) but **shown relative** so lists stay
scannable:

* **Deadlines:** `overdue`, `yesterday`, `today`, `tomorrow`, `in 4d`, then
  `in 2w` (up to ~10 weeks), then `in 3mo`.
* **Age** (when a task was created): `today`, `6d`, `3w`, `5mo`, `2y`.

## Priorities (`-p`, tasks only)

`high`, `medium` (the default), or `low` — or just `h`, `m` (also `med`), `l`.
A priority can't be cleared; every task has one.

## Tags (`-t`)

* **Tasks** can have several: repeat the option or separate with commas —
  `-t work -t urgent` and `-t work,urgent` are the same. On `edit`, `-t`
  replaces the whole set and `-t none` clears it.
* **Time** and **spending** entries have one tag. `-t none` resets it to the
  default (`work` for time, `general` for spending).
* In `list`, views, and reports, `-t` filters. A task view keeps tasks that have
  **all** the tags given.

## Durations (`jasem track`)

The first argument of `jasem track` is the duration, and it must be a duration
**on its own** — `jasem track 1h30m code review`, not `jasem track "1h30m code
review"`. It's one or more *number + unit* pieces, summed:

| Unit | Spellings |
|------|-----------|
| hours | `h`, `hr`, `hrs`, `hour`, `hours` |
| minutes | `m`, `min`, `mins`, `minute`, `minutes` |

```text
2h            -> 120 min
45m           -> 45 min
1h30m         -> 90 min
1h 30min      -> 90 min    (quote it: "1h 30min")
1.5h          -> 90 min
90            -> 90 min    (a bare number is read as minutes)
```

Durations are stored in a canonical `1h 30min` form. The same values work for
`jasem track edit <id> --time …`.

## Amounts (`jasem acc`)

The first argument of `jasem acc` is the amount, again on its own:

| You write | Amount |
|-----------|--------|
| `50000` | 50,000 |
| `50k` | 50,000 |
| `1.5m` | 1,500,000 |
| `2b` | 2,000,000,000 |
| `1,200` | 1,200 (comma = thousands separator) |

Magnitude suffixes are `k` (thousand), `m` (million), `b` (billion). Amounts are
stored with thousands separators (`50,000`). The same values work for
`jasem acc edit <id> --amount …`.

jasem never assumes a currency — it sums plain numbers. Pick a unit and stay
consistent.

## Quoting

* Quote any text or value with spaces or shell characters (`& ! * ( )`).
* A task title that starts with a command word (`list`, `done`, `edit`, `rm`, …)
  needs `add`: `jasem todo add "done the dishes"`. Time and spending entries
  start with a duration or amount, so they never clash with a command.

## See also

* [[Jalali Calendar]] — typing and showing dates in the Persian calendar
* [[Command Reference]] — every command and option on one page
