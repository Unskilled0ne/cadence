> **Moved.** This guard is now `cadence` in [appsec-gates](https://github.com/Unskilled0ne/appsec-gates), alongside the other application-security guards and an AST scanner. This repository is archived.

# cadence

**One-time TOTP verification — a 2FA code can't be replayed — proven both ways in CI.**

A TOTP (authenticator) code is valid for its whole time-step, and usually a
window either side. If the server only checks that a code is *currently valid*,
the same code works more than once in that window — so an attacker who phishes or
sniffs a code can replay it. `cadence` shows the replay **succeeding** against a
bare validity check, then shows the replay-guarded verifier accepting each code
exactly once — on every push, against a real `pyotp` TOTP.

```
verify_replayable(code, t)           ─► True, then True again (same code)  → REPLAY (the risk)
ReplayGuardedTOTP.verify(code, t)    ─► True once, then False (replay)      → ONE-TIME
ReplayGuardedTOTP.verify("000000")   ─► False                               → wrong code rejected
ReplayGuardedTOTP.verify(fresh, t2)  ─► True once (new step)                → OK
```

## How it works

[`cadence.py`](cadence.py):

- **`ReplayGuardedTOTP.verify(code, at)`** — first checks the code with `pyotp`
  (honouring the valid window), then records the accepted `(code, time-step)` and
  refuses any later use of the same pair. A valid code is therefore accepted
  exactly once; a fresh code at a new step still works.
- **`verify_replayable`** — a bare `pyotp` validity check, included only to
  demonstrate the replay in the tests.

The test pins `for_time` to fixed instants so the proof is deterministic.

## Run it

Requires Docker.

```bash
bash tests/run_totp.sh
```

Expected tail:

```
 cadence totp replay: 7 passed, 0 failed
```

## Layout

```
cadence.py            ReplayGuardedTOTP (one-time) + verify_replayable (the demo)
tests/test_cadence.py the two-way proof (replay demonstrated, then blocked; wrong code rejected; fresh code works once)
tests/run_totp.sh     runs it in a pinned Python image
.github/workflows/    CI: the TOTP-replay proof + shellcheck
```

## Limits (what this does and does not prove)

- **The consumed-code store must be shared and durable.** An in-memory set works
  for one process; across replicas and restarts the "used" record must live in a
  shared store (with a TTL covering the valid window) or the replay gap reopens.
- **Also rate-limit and lock out.** One-time use stops *replay* of a seen code;
  it does not stop online brute force of the 6-digit space. Pair it with
  attempt throttling and lockout (see the companion `weir` rate-limit repo).
- **Keep the window small and clocks in sync.** A large `valid_window` widens the
  replay/brute-force surface; use NTP and the smallest window your clock skew
  allows.
- **`verify_replayable` is a teaching device** — real code must consume the code,
  which is what `ReplayGuardedTOTP` does.

## License

MIT — see [LICENSE](LICENSE).
