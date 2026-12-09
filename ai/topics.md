# Topic Tracker

Purpose: before writing a new quiz, check this file and pick something that
hasn't been touched recently (or at all), instead of repeating the last
theme/category. Update it after each new day is added.

## Format A days (weeks 1–3, legacy 15-question rotation)

These didn't have a single "theme" per day beyond a broad category:

| Date | Week | Category |
|---|---|---|
| 2026-10-01 | 1 | mixed basics (no fixed category yet) |
| 2026-10-02 | 1 | mixed basics (no fixed category yet) |
| 2026-10-05 | 2 | numbers & basics |
| 2026-10-06 | 2 | strings & words |
| 2026-10-07 | 2 | lists & sets |
| 2026-10-08 | 2 | matrices, vectors & stats |
| 2026-10-09 | 2 | dates, dicts, tables & number theory |
| 2026-10-12 | 3 | numbers & number theory |
| 2026-10-13 | 3 | strings & words |
| 2026-10-14 | 3 | lists & sets |
| 2026-10-15 | 3 | matrices, vectors & stats |
| 2026-10-16 | 3 | dates, dicts, tables & parsing |

## Format B days (weeks 4–7, current standard — one dataset, 10 functions)

| Date | Week | Theme | Dataset shape | Category |
|---|---|---|---|---|
| 2026-10-19 | 4 | trade blotter analytics | single table | single-table analytics (finance) |
| 2026-10-20 | 4 | nested dictionaries | dict of dicts | nested structure |
| 2026-10-21 | 4 | joining tables | 2 tables | multi-table join |
| 2026-10-22 | 4 | time-series readings | single table, irregular stream | time-series |
| 2026-10-23 | 4 | parsing raw logs | raw string list → table | text parsing → table |
| 2026-11-02 | 5 | restaurant tab analytics | single table | single-table analytics (retail) |
| 2026-11-03 | 5 | nested lists (student grades) | dict of lists | nested structure |
| 2026-11-04 | 5 | joining across three tables | 3 tables | multi-table join |
| 2026-11-05 | 5 | quotes, trades & as-of joins | 2 tables, asof | time-series / asof join (finance) |
| 2026-11-06 | 5 | parsing a clickstream | raw string list → table, funnel | text parsing → table |
| 2026-11-09 | 6 | banking transactions & fraud flags | single table | single-table analytics (banking; `bin`, `fby`, per-account `prev`/`next`) |
| 2026-11-10 | 6 | social graph (followers) | dict of symbol lists (adjacency list) | nested structure / graph traversal (`over`/`scan`, fixed point) |
| 2026-11-11 | 6 | football league | 4 tables (teams, players, games, goals) | multi-table join (scores derived from goal log) |
| 2026-11-12 | 6 | order book depth & window joins | 2 tables, nested-list columns | time-series / `aj` + `wj`/`wj1` (finance) |
| 2026-11-13 | 6 | parsing a support-ticket log | pipe-delimited string list → table | text parsing → table (`vs`, `like`, `ssr`, SLA) |
| 2026-11-23 | 7 | flight delays & connections | single table (date + minute columns, cancellations) | single-table analytics (aviation; date+time arithmetic, `xbar` slots, crossing midnight, null-compare gotcha) |
| 2026-11-24 | 7 | inventory & reordering | keyed table with nested 7-day forecast column | nested structure / functional amend (`.`/`@` deep amend, `scan` stock simulation) |
| 2026-11-25 | 7 | project timesheets & functional queries | 3 tables (people, projects, hours) | multi-table join + functional forms (`?[t;c;b;a]`, `![t;c;b;a]`, dynamic pivot) |
| 2026-11-26 | 7 | delivery routes & time windows | keyed table of stops + dict of routes | routing / scheduling (each-prior legs, `scan` clock with waits, permutations brute force) |
| 2026-11-27 | 7 | parsing hotel booking requests | key=value string list → table | text parsing → table (`0:` key-value, `'` signal, `@` protected eval, occupancy, `over` request processing) |

## One-liner days (Format A revived on request, week 8+)

Independent quick questions, no shared dataset, 1-line answers.

| Date | Week | Focus |
|---|---|---|
| 2026-12-03 | 8 | mixed one-liners: `maxs`, `vs` digits, clamp `\|`/`&`, month-end via `` `month$ ``, dense rank `?`, `group` inversion, sliding windows `+\:`, `differ`/`cut` RLE, weekday `mod 7`, turning points via `deltas`/`signum`, primes via `mod\:`, Pascal via `\` scan |
| 2026-12-04 | 8 | mixed one-liners, round two: `?`/`max` argmax, `desc distinct`, `2 sv` binary, round-to-multiple `floor`, dict `+` merge, `10 vs`/`sv` palindrome, `@[;0;upper]` title case, `flip reverse` rotation, anagrams via `group asc each`, age via `` `month$ ``/`` `dd$ ``, bracket balance via `sums`, two-sum with `,/:\:`, first Monday via `mod 7`, Collatz with while-scan `{cond}f\`, prime factors via `.z.s` recursion |
| 2026-12-05 | 8 | mixed one-liners, round three (10 questions): `,'` interleave, `sublist desc`, `.Q.a in` pangram, missing number via sum, `xbar` time buckets, diagonals via `@'`, distinct-so-far via `x?x`, vectorised FizzBuzz, consecutive ranges via `deltas`/`cut`, longest streak via seeded scan reset |
| 2026-12-07 | 9 | mixed one-liners, round four: vowel count via `in`, `avgs`, `abs deltas`, mode via `desc count each group`, `" " sv reverse`, digital root via converge `/`, identity `=/:`, Caesar via `.Q.a`/`mod`/`@` amend, `group first each string`, max subarray (Kadane) via `{y+0\|x}\` |
| 2026-12-08 | 9 | mixed one-liners, round five: `cut` chunks, min-max normalise, word count with `except enlist ""`, sorted check, weekdays in range via `mod 7`, values-once via `group`, run-length decode `#'`, max drawdown via `maxs`, spiral order via `.z.s` + `reverse flip`, balance index via `sums` |
| 2026-12-09 | 9 | mixed one-liners, round six: odd squares, `count each group` on chars, `3 mavg`, last index via `where`, stable two-key sort with `asc` then `iasc`, Hamming `<>`, leap-year rule, quarter via `` `mm$ ``, per-day running total via `differ`/`cut`/`sums each`, Josephus via `rotate` + `/` n times |
| 2026-12-10 | 9 | mixed one-liners, round seven: triangular `sums`, initials, permutation check via `asc`, dict filter `(where d>n)#d`, histogram via `bin` + `@[;;+;1]`, longest word, next business day via `mod 7`, row/col sums, power set via fold `x,x,\:y`, longest common prefix via `flip`/`distinct`/`mins` |
| 2026-12-11 | 9 | mixed one-liners, round eight: sign counts, long words filter, dict lookup default via `^` fill, compound growth `prds`, `3#desc` dict, checkerboard `+/:` `mod 2`, stable partition via `iasc` on booleans, `` `minute$ ``, deep flatten `raze/`, spreadsheet column names via while-scan `{0<x}f\` |

### Observed rotation

Weeks 4 and 5 both cycled through the same 5 category slots in the same
order: **single-table analytics → nested structure → multi-table join →
time-series → text-parsing-to-table**, each time with a different domain
(finance → retail, warehouse → grades, 2-table HR → 3-table
customers/products/orders, sensor stream → asof quotes/trades, server logs →
clickstream).

Week 6 kept the same 5 slots again (banking → social graph → football league →
order book → support tickets), but leaned on techniques from the pool below
(`bin`, `over`/`scan` traversal, `wj`/`wj1`, `like`/`ssr`).

Week 7 bent the slots towards the untouched techniques: flights (date/time
arithmetic) → inventory (functional amend + simulation) → timesheets
(functional select/update/delete) → delivery routes (scan-carried clock,
permutation search) → hotel bookings (key=value parsing + error trapping).

For week 8+: either keep rotating these 5 slots with a new domain each time,
or break the pattern and reach into the untouched categories/techniques
below so the series doesn't get formulaic.

## Domains used so far (don't reuse until the pool below is thin)

finance/trades, warehouse/stock, HR (employees/departments), IoT sensors,
server logs, restaurant orders, school grades, e-commerce (customers/
products/orders), market quotes/trades (asof), web clickstream, banking
transactions/fraud, social graph, sports league, order book depth, support
tickets, flights, inventory/reordering, project timesheets, delivery routes,
hotel bookings.

## Not yet touched — ideas pool

Domains (the original four were all used in week 7 — add new ones here):
- library loans (members, books, due dates, fines)
- energy metering (half-hourly readings, tariffs, peaks)
- recipe / ingredient scaling (nested quantities, unit conversion)
- elections / ranked-choice ballots (iterative elimination)

q-language techniques not yet deliberately exercised as the focus of a day
(weeks 4–5 lean heavily on `select`/`exec`/`by`/`fby`/joins — these would make
good standalone themes):
- functional forms of select/exec/update (`?[t;...]`, `![t;...]`) — covered 2026-11-25
- `each`, `each-left`/`each-right`/`each-prior`, `peach` semantics — each-both/each-prior pairing used 2026-11-26, not yet the focus of a day
- `scan`/`over` (`\`/`/`), recursion, fixed-point iteration — partly covered
  (graph traversal, 2026-11-10; stateful simulations 2026-11-24, 2026-11-26)
- vector conditionals: `?`, `within`, `in`, `bin` — `bin` banding covered 2026-11-09
- enumerations / symbol interning (`sym?`, `` `sym$ ``)
- functional amend (`@`, `.`, `amend at`) — covered 2026-11-24
- windowed joins (`wj`, `wj1`) beyond simple asof — covered 2026-11-12
- splayed/partitioned table basics, attributes (`` `s# ``, `` `g# ``, `` `p# ``)
- string handling: `like`, regex-ish matching, `ss`/`ssr` — `like`/`ssr` covered 2026-11-13
- error handling / protected evaluation (`@`/`.` with error trap, `signal`) — covered 2026-11-27
- IPC basics (`hopen`, sync vs async messages) — may be out of scope if quizzes
  must run standalone
- date/time arithmetic edge cases (month-end, DST-adjacent, `` `month$ ``) — midnight crossing / `date+minute` covered 2026-11-23; month-end still open
- random sampling (`?`, `deal` vs `roll`) and simulation-style questions
