# croniter-port-blood: a port of the Python library croniter in Blood

This is a small port. [croniter-blood](https://github.com/Angroys/croniter-blood) is the fuller version.

croniter-port-blood is an independent port of part of the Python library [croniter](https://github.com/pallets-eco/croniter) 8.0.1 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: the next and previous times of a cron expression. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/dates.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

`croniter` with all its iteration methods, `is_valid`, `match`, `match_range` and `croniter_range`, for 5, 6 and 7 fields with names, ranges, steps, `L`, `W`, `#` and aliases

**Limits:** No time zones with daylight saving time, only naive times and fixed offsets. No hashed or random fields, no `strict` and no `expand_from_start_time`.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/croniter-port-blood.git
cd croniter-port-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("croniter")
```

## Tests

3 tests in Blood, and 6307 cases with the same result as the original. The port refused 6 more cases, because it does not cover them.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| 200 times of a weekday schedule | 4.46 | 0.782 | 5.7 times faster |
| Next time of 70 expressions | 5.17 | 0.624 | 8.3 times faster |
| Next five leap days | 0.323 | 0.0288 | 11 times faster |
| Check 70 expressions | 2.58 | 0.145 | 18 times faster |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can croniter-port-blood replace the Python library croniter?

Only for the part it covers: `croniter` with all its iteration methods, `is_valid`, `match`, `match_range` and `croniter_range`, for 5, 6 and 7 fields with names, ranges, steps, `L`, `W`, `#` and aliases. No time zones with daylight saving time, only naive times and fixed offsets. No hashed or random fields, no `strict` and no `expand_from_start_time`. For input it does not cover it stops with an error. You build it yourself, and importing croniter still loads the original.

### Is croniter-port-blood faster than croniter?

In the main task (200 times of a weekday schedule) this project measured 4.46 ms for the original and 0.782 ms for the Blood version, which is 5.7 times faster. No measured task was slower.

### Does croniter-port-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under MIT, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
