# bobmath

**bobmath — the math/numerics category library** of the b[lib] family.

Status: **STAGING (2026-12-18)** — repository created and reference submodules
pinned under Robert's Dec 18, 2026 direction. No combining work has been
done; it follows the stabilization gate (library/tooling/language first).

One category library per domain, each combining that category's major
libraries as pinned reference submodules — these become "the libs for the
other software eventually": the standard library layer the rest of the stack
(btk/bobui, blang, bobwm, bobos) builds on. Registry:
`~/workspace/explorer-os-split/SPLIT-REGISTRY.md`, §8. Build instructions:
[BUILDER-PROMPT.md](BUILDER-PROMPT.md).

## Reference submodules (`libs/`)

| Path | Source | Pin |
|---|---|---|
| libs/eigen | eigen-mirror/eigen | ac7b60a9172c66aa802a6f65f424c01c1a3183c9 |
| libs/glm | g-truc/glm | 6f14f4792a0cde5d0cf2c910506724d61cb95834 |
| libs/cgal | CGAL/cgal | 8e9518abd173254d54f6beed0dda150a1a86bd2f |
| libs/boost-math | boostorg/math | 19936002ec5ad4f06af88361a8d4cd7da65d1581 |
| libs/fftw | FFTW/fftw3 | a7b679c528330cf6258253d6dcf5ec90552e6c93 |
| libs/openblas | OpenMathLib/OpenBLAS | 1c73375cbae5ab393f8a714a83b81f6428aa3099 |
| libs/gsl | ampl/gsl | cf180cd7fbd06039a577f9c9ff0b428784765ac1 |

Eigen is pinned from its GitHub mirror (eigen-mirror) of the canonical GitLab home; GSL from the ampl/gsl mirror.
