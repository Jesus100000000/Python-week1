Here is a clear 7-day Python plan for **6–8 hours/day**, with checklists and day-end proof-of-work. Tools: Linux + VS Code already set. All resources free.

# Week 1 — Python Foundations, Git, I/O, and a small API project

## Global setup (once, before Day 1)

* [ ] Create a GitHub repo `python-week1`.
* [ ] Create folder structure:

```
python-week1/
  day1_basics/
  day2_conditions/
  day3_loops/
  day4_functions/
  day5_collections/
  day6_files_json_errors/
  day7_currency_converter/
```

* [ ] Install helper tools:

```bash
python3 -m pip install --user black flake8 requests
```

* [ ] Add a root `.gitignore` (Python template).

---

## Day 1 — Types, I/O, arithmetic, REPL discipline (6h core + 2h stretch)

**Resources**

* Video: freeCodeCamp “Python for Beginners” 0:00 → 28:50
* Reference: W3Schools Python “Data Types”, “Input”, “Casting”

**Tasks**

* [ ] Write `day1_basics/main.py` that demonstrates: `int, float, str, bool, list, dict, set, tuple`, arithmetic `+ - * / % **`, `input()`, `print()`, `type()`, f-strings.
* [ ] Script `age_calc.py`: read name and birth-year, print age.
* [ ] Script `mini_calc.py`: read 2 numbers and op, compute result, handle non-numeric input.

**Quality gates**

* [ ] Code formatted: `black .`
* [ ] Basic tests in `tests_day1.py` using `assert` for `mini_calc` pure functions.
* [ ] Commit: `feat(day1): types + io + mini calc`

**Stretch (up to +2h)**

* [ ] `strings_lab.py`: reverse string, count vowels, is-palindrome.

**Proof of day**

* Run: `pytest` not required; executing `python tests_day1.py` prints nothing and exits 0.
* Repo contains ≥3 runnable scripts and tests.

---

## Day 2 — Conditions and boolean logic (6h + 2h)

**Resources**

* Video: 28:50 → 48:00
* Reference: W3Schools “If…Else”, “Operators”

**Tasks**

* [ ] `discount.py`: function `discount(age)->str` returning "0%"/"20%"/"30%".
* [ ] `leap_year.py`: determine leap year.
* [ ] `password_validator.py`: rules: length≥8, ≥1 digit, ≥1 uppercase; print all failed rules.
* [ ] Mini-project `guess_number.py`: random 1–100, hints higher/lower, attempts counter, replay prompt.

**Quality gates**

* [ ] Unit tests for `discount` and `leap_year`.
* [ ] CLI UX: clear prompts, graceful invalid input.
* [ ] Commit: `feat(day2): conditions + guess game`

**Stretch**

* [ ] Add difficulty levels to the game (attempts vary).
* [ ] Log each game result to `day2_conditions/guess.log`.

**Proof of day**

* Tests pass. Game runs and logs results.

---

## Day 3 — Loops, ranges, control flow (6h + 2h)

**Resources**

* Video: 48:00 → 1:06:30
* Reference: W3Schools “For Loops”, “While Loops”, “Break/Continue”

**Tasks**

* [ ] `tables.py`: print 1–10 multiplication table, aligned columns.
* [ ] `sum_1_100.py`: three versions: loop, `sum(range())`, arithmetic series formula.
* [ ] `odds_upto_n.py`: print odd numbers to N; add generator `odd_gen(n)`.
* [ ] `primes_100.py`: list primes to 100 (trial division).

**Mini-project**

* [ ] `hangman.py`: simple word list, 5 mistakes allowed, display masked word and used letters.

**Quality gates**

* [ ] `primes_100.py` has pure function `is_prime(n)` with tests.
* [ ] Commit: `feat(day3): loops + hangman`

**Stretch**

* [ ] Replace word list with loading from a text file.

**Proof of day**

* All scripts run; tests for `is_prime` and sum variants.

---

## Day 4 — Functions, parameters, return, basics of testing (6h + 2h)

**Resources**

* Video: 1:06:30 → 1:30:00
* Reference: W3Schools “Functions”, “Lambda”

**Tasks**

* [ ] `calc_func.py`: `calc(x,y,op)` supporting `+ - * /`; raise `ValueError` on bad op; `ZeroDivisionError` on `/0`.
* [ ] `even_filter.py`: `even_numbers(lst)->list` and generator `even_iter(lst)`.
* [ ] `factorial.py`: iterative and recursive `factorial(n)` with input validation.

**Mini-library**

* [ ] `utils/` package with `math_utils.py`:

  * `sum_range(a,b)`, `mean(lst)`, `max_min(lst)->tuple`, `reverse_str(s)`, `chunk(lst, size)`
* [ ] `tests_utils.py` with asserts for all functions.

**Quality gates**

* [ ] Type hints and docstrings.
* [ ] `flake8` shows no errors of severity E/W.
* [ ] Commit: `feat(day4): functions + utils lib`

**Stretch**

* [ ] Add `median(lst)` and tests.

**Proof of day**

* Running `python tests_utils.py` yields success. Library functions imported cleanly.

---

## Day 5 — Collections deep dive: lists, dicts, sets, sorting (6h + 2h)

**Resources**

* Video: 1:30:00 → 1:58:00
* Reference: W3Schools “Lists”, “Dictionaries”, “Sets”, “Sorted”

**Tasks**

* [ ] `word_stats.py`: read a paragraph string, output word frequency dict, top-5 words.
* [ ] `set_ops.py`: union, intersection, difference demos with small datasets.
* [ ] `sort_filter.py`: sort list of dicts by key, filter by predicate, list/dict comprehensions.

**Mini-project**

* [ ] `phonebook_cli/`:

  * Commands: add, remove, find, list, import from CSV.
  * In-memory dict structure.
  * Clean CLI with help text.

**Quality gates**

* [ ] Separate `phonebook.py` (logic) and `cli.py` (interface).
* [ ] Tests for logic functions only.
* [ ] Commit: `feat(day5): collections + phonebook cli`

**Stretch**

* [ ] Add simple search by substring and sort by name.

**Proof of day**

* `python phonebook_cli/cli.py` works for all commands; tests cover add/remove/find.

---

## Day 6 — Files, JSON, exceptions, logging (6h + 2h)

**Resources**

* Video: 1:58:00 → 2:22:00
* Reference: W3Schools “File Handling”, “JSON”, Python docs “Exceptions”

**Tasks**

* [ ] `file_io_lab.py`: read/write text with `pathlib.Path`.
* [ ] `json_lab.py`: `save_json(obj, path)` and `load_json(path)` with errors handled.
* [ ] Add `try/except` patterns with `else/finally`.

**Mini-project**

* [ ] Upgrade `phonebook_cli` to persistent storage:

  * Data file `phonebook.json` auto-loads on start, saves on change.
  * Add a simple `logging` to `phonebook.log` for each operation.

**Quality gates**

* [ ] Corrupted JSON handled gracefully with backup and reset.
* [ ] Commit: `feat(day6): files+json+logging; phonebook persistence`

**Stretch**

* [ ] Create automatic timestamped backups in `backups/`.

**Proof of day**

* Start, add contacts, restart, data persists. Log contains operations.

---

## Day 7 — HTTP + JSON API project: currency converter (6h + 2h)

**Resources**

* Reference: W3Schools “Python Requests”, API docs for a free exchange-rate endpoint of your choice.

**Tasks**

* [ ] `api_lab.py`: GET request, status code check, parse JSON, handle network errors (`requests.exceptions`).
* [ ] `currency_converter/` console app:

  * Fetch latest rates once on start.
  * Commands: list currencies, convert `AMOUNT FROM TO`.
  * Validate currency codes; handle offline by caching last successful rates to `rates.json`.
  * Log conversions to `converter.log`.

**Quality gates**

* [ ] Separate modules: `api.py` (fetch/cache), `core.py` (convert), `cli.py` (I/O).
* [ ] Unit tests for `core.convert(amount, from_, to_, rates)` with a fixed sample rates dict.
* [ ] `black` and `flake8` clean.
* [ ] Commit: `feat(day7): currency converter with caching`

**Stretch**

* [ ] Add command `history FROM TO` that shows last N conversions from the log.
* [ ] Add `--amount` and `--from/--to` flags via `argparse`.

**Proof of day**

* Demo run recorded in README with example commands and outputs. Tests pass.

---

## Daily closure checklist (repeat every day)

* [ ] All new code is committed with a meaningful message.
* [ ] `black .` then `flake8` run clean in the day’s folder.
* [ ] At least one script has input validation and error handling.
* [ ] At least one pure function has an `assert` test.
* [ ] README updated with run instructions and sample I/O.

---

## End-of-week outcome

* One repo with 7 dated folders, 5+ tested pure functions, 2 mini-projects (`hangman`, `phonebook_cli`), and one API project (`currency_converter`) with caching and logging.
* You can read, process, and persist data, and call external APIs.
* Ready to start Week 2: Flask + parsing, or FastAPI CRUD + simple deployment.

If you want, I will generate Week 2 at the same detail level.
