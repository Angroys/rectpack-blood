# rectpack-blood: a port of the Python library rectpack in Blood

rectpack-blood is an independent port of part of the Python library [rectpack](https://github.com/secnot/rectpack) 0.2.2 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: packing rectangles into larger ones, for example to cut boards. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/algorithms.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

`newPacker` with the five MaxRects methods, all built-in orders and the bin choices BNF, BFF and BBF

**Limits:** Only offline packing: no `Online` mode, no `Global` choice and no Guillotine or Skyline methods. Sizes are `int` or `float` up to 2**26, without `Decimal`. Bins have no `bid`.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/rectpack-blood.git
cd rectpack-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("rectpack")
```

## Tests

4 tests in Blood, and 322 cases with the same result as the original. The port refused 4 more cases, because it does not cover them.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| 150 rectangles, default options | 17.8 | 0.588 | 30 times faster |
| 150 rectangles, bottom left, first fit | 16.1 | 0.572 | 28 times faster |
| 6 rectangles | 0.174 | 0.0224 | 7.8 times faster |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can rectpack-blood replace the Python library rectpack?

Only for the part it covers: `newPacker` with the five MaxRects methods, all built-in orders and the bin choices BNF, BFF and BBF. Only offline packing: no `Online` mode, no `Global` choice and no Guillotine or Skyline methods. Sizes are `int` or `float` up to 2**26, without `Decimal`. Bins have no `bid`. For input it does not cover it stops with an error. You build it yourself, and importing rectpack still loads the original.

### Is rectpack-blood faster than rectpack?

In the main task (150 rectangles, default options) this project measured 17.8 ms for the original and 0.588 ms for the Blood version, which is 30 times faster. No measured task was slower.

### Does rectpack-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under Apache-2.0, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
