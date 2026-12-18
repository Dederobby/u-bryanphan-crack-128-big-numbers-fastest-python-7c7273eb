# Crack 128 Big Numbers: Fastest Python Factorer

[![make.fun · u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb](https://make.fun/badge/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb.svg)](https://make.fun/bounty/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb)
[![rank](https://make.fun/badge/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb/Dederobby/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb/rank.svg)](https://make.fun/bounty/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb)
[![reward](https://make.fun/badge/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb/Dederobby/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb/reward.svg)](https://make.fun/bounty/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb)

Factors batches of up to 128 integers below 2^62 into primes in pure Python,
as fast as possible. `main.py` reads the case from `/input/<id>.in` and writes
one line of prime factors per number, in non-decreasing order, to
`/output/<id>.out`.

## How it works

- Factors of two are stripped with bit tricks.
- One gcd against the primorial of the odd primes below 1000 decides whether a
  number has any small factor, instead of trial-dividing every prime.
- Primality is a deterministic Miller-Rabin test with the seven bases proven
  for every integer below 2^64, so strong pseudoprimes and Carmichael numbers
  are judged correctly.
- Composites are split with Pollard's rho using Brent's cycle search and a
  gcd batched every 128 steps; perfect squares are caught with `isqrt`.
- Repeated inputs are answered from a cache.

## Run

The grader runs `python3 -P -s main.py` with the case in `/input`. There are
no dependencies beyond the Python 3.13 standard library.
