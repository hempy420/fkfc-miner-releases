# Third-party notices

FKFC Miner is proprietary (see LICENSE). These components keep their own licences:

| Component | Where | Licence |
|---|---|---|
| NEB reference implementation (nebhash v2, shares, ChaCha8, BLAKE3 helpers), from github.com/SilasEigen/neb | `neb/ref/` | Apache License 2.0, see `neb/ref/LICENSE-APACHE-2.0` |
| NEB sky search (ported from the reference node/crates/neb-sky) and its test vectors, from github.com/SilasEigen/neb | `neb/src/nebsky.c`, `neb/src/nebsky.h`, `neb/testdata/sky/` | Apache License 2.0, see `neb/ref/LICENSE-APACHE-2.0` |
| MercaHash V2 reference and SHA3 (ports from Mercatura Core and Bitcoin Core / tiny_sha3) | `merca/ref/` | MIT, see `merca/ref/LICENSE-MIT` |
| Go standard library `math` (Sin, Cos, Payne–Hanek reduction, Exp), ported operation by operation | `ref/gomath.c`, `kernels/gomath.cl` | BSD 3-Clause, see `ref/LICENSE-GO` |
| Quantus (QTC) per-nonce hash core, ported from the official Quantus CUDA miner (crates/engine-cuda, crates/pow-core) | `qtc/kernels/qtc_core.h`, `qtc/kernels/qtc.cl` | Apache License 2.0, see `LICENSE-APACHE-2.0` |
| NOID: host (stratum client, failover, CPU re-check, test and bench modes) and GPU engine design of NoidMiner (github.com/gacanga/NoidMiner, Copyright 2026 gacanga); Poseidon2b constants and test vectors from ParanO(1)d (github.com/ignotusnemo/parano1d, Copyright (C) 2026 Paranoid Zero); OpenCL port and changes by FKFC | `noid/` (noidminer-amd) | Apache License 2.0, see `LICENSE-APACHE-2.0` and `NOTICE-NOID` |
| Tenrai TenQ: reference (tenq.cpp, tenq.h), OpenCL kernel and OpenCL loader of Tenrai (Copyright 2026 Tenrai Technologies), the kernel changed by FKFC | `third_party/tenq/`, `tenq/` (tenqminer) | Apache License 2.0, see `LICENSE-TENRAI` and `NOTICE-TENRAI` |
| OpenSSL, statically linked into the Linux noidminer-amd for TLS pools | linked from the build system | OpenSSL License and SSLeay License, see `LICENSE-OPENSSL`. This product includes software developed by the OpenSSL Project for use in the OpenSSL Toolkit (http://www.openssl.org/). This product includes cryptographic software written by Eric Young (eay@cryptsoft.com). |
| Khronos OpenCL-Headers | `third_party/OpenCL-Headers/` (build only, not shipped in binaries) | Apache License 2.0, see `third_party/OpenCL-Headers/LICENSE` |
| HTND (Hoosat node), htn-stratum-bridge | fetched separately, not part of the miner | their own licences |

Binary releases must ship this file, `LICENSE-APACHE-2.0`, `LICENSE-GO` and `LICENSE-MIT` with them; packages that contain noidminer-amd also ship `NOTICE-NOID` and `LICENSE-OPENSSL`, and packages that contain tenqminer ship `LICENSE-TENRAI` and `NOTICE-TENRAI`.
