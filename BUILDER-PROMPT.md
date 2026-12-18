# bobmath Builder Prompt

> **Provenance — read first.** Robert (Dec 18, 2026) directed that this
> program's builder prompts follow the **bob prompt #1** pattern, same as
> btk's. That canonical text was searched for on Dec 18, 2026 — workspace
> files, saved memory and past conversations, and GitHub code search across
> robertpelloni's repositories — and **was not located**. It is NOT
> reproduced, paraphrased, or substituted here. The slot below stays
> reserved for it, exactly as in the btk builder prompt.

## BASE PROMPT SLOT — BOB PROMPT #1

[NOT LOCATED as of 2026-12-18 — awaiting Robert's canonical text. Do not
improvise a substitute and call it bob prompt #1.]

## Project build instructions (Robert, Dec 18, 2026)

You are building **bobmath** — the math/numerics category library of the b[lib]
family, under the same pattern as blib and btk.

1. **Combine the category.** Take each library under `libs/` as reference,
   extract what is best in it, unify overlapping ideas into one
   implementation per idea, and bring the result into the family under the
   family naming — the improve/mix/rename treatment Robert gave his own
   toolkit line.
2. **Port to the major languages, simultaneously** — C, C++, Rust, Go, C#,
   Java, TypeScript, Python — one language-neutral core contract,
   per-language shells, and a parity matrix kept current in the same
   commits as the code. blang is the language layer this work targets.
3. **These are the libs for the other software eventually.** bobmath is part
   of the standard library layer the whole stack builds on: generic first,
   standalone, reusable, minimal-assumption — never shaped around a single
   consumer.
4. **Licences are load-bearing.** Record provenance per component: source
   library, pin, licence, and what was taken (idea, behaviour, or code
   where permitted). Absorption never means licence-stripping.
5. **Honesty of state; working rhythm** — the same rules as the btk builder
   prompt: verified facts distinct from claims, tests asserting real
   behaviour, commit and push when automated checks pass, stop and report
   on any failure.
6. **Stabilization gate.** Combining work in this repo follows the gate
   Robert set Dec 18: library/tooling (btk/blib) and language (blang)
   stabilize first.

---

## Build instructions — added Dec 18, 2026 (documentation only; no build run)
## Toolchain
CMake + Ninja and a C++17 compiler cover every pin; CGAL additionally needs GMP/MPFR development packages on the host.

## Build order (against the pinned references)
1. `libs/openblas` (the BLAS/LAPACK base). 2. Header libraries `libs/eigen` and `libs/glm` — no build, but their test suites configure against the built BLAS. 3. `libs/gsl` and `libs/fftw` (CMake builds). 4. `libs/boost-math` (header-mostly; run its test suite against the system Boost headers it expects). 5. `libs/cgal` last — it configures against GMP/MPFR and optionally Eigen.

## Entry points
Per library: `cmake -S . -B build -G Ninja && ninja -C build`, run from each `libs/*` directory; the combined bobmath tree gets one top-level CMake superbuild when the combine starts.

## Verification a builder runs first
1. Pin audit against .gitmodules and registry §8. 2. Each library's own ctest suite green at its pin. 3. A cross-check harness: the same matrix/FFT problems through Eigen, GSL, and OpenBLAS with results diffed to tolerance — agreement is the pass, not compilation.

**Standing constraints on any future build:** the pinned references are
read-only inputs — never edit inside a submodule; all combined code lands in
this repo's own tree. Licences are load-bearing: record provenance per
component before absorbing anything. Any failure stops and is reported;
nothing is claimed built on the strength of a command merely having run —
verification output is the evidence.
