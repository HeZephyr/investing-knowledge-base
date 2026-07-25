# Ruff CI Compatibility Design

## Context

The repository's development dependency declares `ruff>=0.6`. CI passed with
Ruff 0.15.22 on 2026-07-19, but a clean install resolved Ruff 0.16.0 on
2026-07-25. The newer release enabled diagnostics that report 81 existing
violations, so both Python matrix jobs stopped before tests even though the
repository tree was unchanged.

## Decision

Constrain Ruff to the last verified compatible minor series:

```toml
dev = ["pytest>=8", "pytest-cov>=5", "ruff>=0.15.22,<0.16"]
```

This is a compatibility stabilization, not a permanent rejection of Ruff
0.16. A separate migration issue may upgrade Ruff deliberately, apply and
review the new diagnostics, and remove the upper bound.

## Alternatives considered

1. **Adopt Ruff 0.16 immediately.** This would require reviewing 81 diagnostics,
   including non-mechanical timezone changes and deliberate tests of naive
   datetimes. It is too broad for restoring a broken main branch.
2. **Pin exactly to Ruff 0.15.22.** This is reproducible but prevents compatible
   patch-level fixes. A bounded minor range preserves safe patch upgrades.
3. **Bound Ruff below 0.16 (selected).** This is the smallest change that
   restores the previously verified lint contract while allowing 0.15.x
   patches.

## Verification

- Demonstrate that Ruff 0.16.0 fails on the unmodified tree.
- Demonstrate that Ruff 0.15.22 passes on the same tree.
- Run the full test suite, coverage validation, publication boundary audit,
  raw/wiki integrity checks, offline backtest generation, and strict site
  build.
- Merge through Issue #50 and a pull request; delete the temporary branch after
  merge.
