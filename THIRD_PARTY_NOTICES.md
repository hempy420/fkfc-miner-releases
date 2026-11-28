# Third-party notices

FKFC Miner is proprietary (see LICENSE). These components keep their own licences:

| Component | Where | Licence |
|---|---|---|
| NEB reference implementation (nebhash v2, shares, ChaCha8, BLAKE3 helpers), from github.com/SilasEigen/neb | `neb/ref/` | Apache License 2.0, see `neb/ref/LICENSE-APACHE-2.0` |
| Go standard library `math` (Sin, Cos, Payne–Hanek reduction, Exp), ported operation by operation | `ref/gomath.c`, `kernels/gomath.cl` | BSD 3-Clause, see `ref/LICENSE-GO` |
| Khronos OpenCL-Headers | `third_party/OpenCL-Headers/` (build only, not shipped in binaries) | Apache License 2.0, see `third_party/OpenCL-Headers/LICENSE` |
| HTND (Hoosat node), htn-stratum-bridge | fetched separately, not part of the miner | their own licences |

Binary releases must ship this file, `LICENSE-APACHE-2.0` and `LICENSE-GO` with them.
