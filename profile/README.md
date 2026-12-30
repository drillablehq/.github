# Drillable

Drillable is an independent computational research and engineering lab building machine-verified algorithms for grid optimization, public-data auditing, and formal software verification.

- Website: [drillable.com](https://drillable.com/)
- Operational Optimization: [drillable.com/ops/](https://drillable.com/ops/)
- Partner Data Feeds: [drillable.com/feeds/](https://drillable.com/feeds/)
- Open Research Archive: [drillable.com/research/](https://drillable.com/research/)
- Frontier Atlas: [frontier.drillable.com](https://frontier.drillable.com/)

## Verified Open-Source Spines

Public repositories mirror the same verification discipline used in commercial operations.

### Optimization and Numerics
- [`vipr-fast`](https://github.com/drillablehq/vipr-fast): Parallel Rust integer-program proof checker with a Lean 4 modular arithmetic core (29.66x over `viprchk`).
- [`klu-frontal-avx512`](https://github.com/drillablehq/klu-frontal-avx512): Adaptive-width C11 sparse LU refactorizer backed by a Lean 4 panel proof (2.47x to 2.74x over SuiteSparse on grid matrices).
- [`core-special`](https://github.com/drillablehq/core-special): Deterministic C99, Rust `no_std`, and Python special functions and monotone quantiles with bit-identical cross-architecture outputs.

### High-Throughput Data and Systems Verification
- [`fsst-avx512`](https://github.com/drillablehq/fsst-avx512): Wire-compatible C11 columnar string decoder with a Lean 4 escape-parity proof (1.90x aggregate speedup across 23 database columns).
- [`systems`](https://github.com/drillablehq/systems): Minimal reproducible upstream bug reports for SQLite, SciPy, WebKit, ripgrep, Stalwart mail-auth, and Thunderbird `ical.js`.

### Formal Proofs and Quantum Codes
- [`proofs`](https://github.com/drillablehq/proofs): Machine-checked Lean 4 theorems with standalone reproducible verification scripts.
- [`qldpc-formal-certs`](https://github.com/drillablehq/qldpc-formal-certs): Exact formal distance certificates merged across 113 quantum error-correcting codes in `unitaryfoundation/qldpc-challenge`.

## Attribution and Contact

Public research packages ship under **Drillable (AI-Assisted Research)** with deterministic verification scripts.

For asset replays, channel-partner data feeds, or hard verification instances, contact `jared@drillable.com`.
