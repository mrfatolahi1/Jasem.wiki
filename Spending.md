# Spending (`jasem acc`)

`jasem acc` is a spending log ("acc" as in *accounting*). Each record has an
**amount**, a **title**, an optional longer **note**, a **date**, and a **tag**;
you can then list and report on them.

## Recording spending

Give the amount first, then what it was for, then any options:

```text
$ jasem acc 50k "lunch with the team" -d yesterday -t food
✓ recorded #1 50,000 · lunch with the team · 2026-06-16 · #food

$ jasem acc 1.5m "new phone" -n "the old one finally died"
✓ recorded #2 1,500,000 · new phone · today · #general
  the old one finally died
```

| Option | Sets | Default |
|--------|------|---------|
| `-n`, `--note` | a longer note kept with the record | none |
| `-d`, `--date` | the day the money was spent | today |
| `-t`, `--tag` | the category | `general` |

* The **amount** is its own argument: `50000`, `50k` (50,000), `1.5m`
  (1,500,000), `1,200`. See [[Dates and Values]].
* The **title** is stored exactly as typed; unquoted words are joined.
* Recording prints the new entry's **id**.

If the first argument isn't an amount, or there's no title, jasem says so and
records nothing:

```text
$ jasem acc "50k lunch, food"
couldn't read an amount from '50k lunch, food'
  usage: jasem acc <amount> "<title>" [-n NOTE] [-d DATE] [-t TAG]
```

> jasem is currency-agnostic: it stores and sums plain numbers and never assumes
> a currency symbol. Use whatever units you like (toman, dollars, cents) as long
> as you're consistent.

## Listing records

```text
$ jasem acc list
 Spending ──────────────────────────────────────────
  1  2026-06-16     50,000  lunch with the team  #food
  2  2026-06-17  1,500,000  new phone            #general
```

`list` accepts an optional **period** and an optional `-t` **tag** filter:

```sh
jasem acc list                    # all records (the default period)
jasem acc list week               # last 7 days
jasem acc list month              # last 30 days
jasem acc list today              # just today
jasem acc list month -t food      # last 30 days, only #food
jasem acc list -t rent            # everything tagged rent
```

**Periods:** `today` · `week` (last 7 days) · `month` (last 30 days) · `all`.
For `list`, the default is **`all`**.

## Listing categories

```text
$ jasem acc tags
Categories — spending
    4  #food
    2  #transport
    1  #rent
```

## Reports

`report` aggregates a period into totals, a by-tag breakdown, a timeline, and
your top spends — with a period-over-period trend:

```sh
jasem acc report               # defaults to the last 7 days (week)
jasem acc report month         # last 30 days
jasem acc report today
jasem acc report all
jasem acc report month -t food # last 30 days, only #food
```

**Periods** are the same as for `list`, but `report` **defaults to `week`**. The
trend compares the chosen window against the equally long window just before it.

## Correcting records

### Edit a record

`edit` takes a record id and the options to change — `-n`, `-d`, and `-t` as
when recording, plus `--amount` and `--title`:

```sh
jasem acc edit 3 --amount 60k
jasem acc edit 3 --title "dinner out" -n "team celebration"
jasem acc edit 3 -d yesterday -t food
```

`--amount` is stored in the canonical `60,000` form. `-n none` empties the note,
and `-t none` resets the tag to the default `general`. Every value is checked
before anything is saved, so an unreadable one leaves the record unchanged.

### Delete records

```text
$ jasem acc rm 2
✓ removed 1 spending record(s)

$ jasem acc rm 2 3 4         # several at once
```

(`remove`, `del`, `delete` all work too.)

## Where spending is stored

Records live in `~/.jasem/spending.md` as a hand-editable Markdown table — see
[[Data Files]].

## See also

* [[Dates and Values]] — amounts and dates in detail
* [[Time Tracking]] — the parallel `jasem track` namespace works the same way
* [[Command Reference]] — the cheat-sheet
