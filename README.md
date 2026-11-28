# FKFC Miner

Binary releases of FKFC Miner, a GPU miner for AMD cards that mines **HTN** (HooHash v1.1.0, Hoosat) and
**NEB** (nebhash v2), on its own or both at once (dual) on the same GPUs. Downloads: [Releases](../../releases).

| package | for |
|---|---|
| `fkfc-dual-<ver>.tar.gz` | HiveOS custom miner (HTN, NEB or dual) |
| `fkfc-miner-<ver>-linux-x64.tar.gz` | Linux (ROCm or AMDGPU-PRO OpenCL) |
| `fkfc-miner-<ver>-windows-x64.zip` | Windows 10/11 (Adrenalin driver) |

* **Dual mining:** NEB on TESS blocks, HTN the rest of the time; the switch takes well under a second.
* **Exact:** every share is re-checked on the CPU against the reference algorithm before it is sent.
* **RX 6700 XT:** HTN 15.2 MH/s at stock or ~9 MH/s at 40 W undervolted (1600 MHz, 735 mV); NEB TESS ~1,020 MH/s at stock.
* **Dev fee: 1%** (60 s every 100 minutes, on your own pool, logged as `devfee:`).

## HiveOS

Flight sheet: Coin HTN with your `hoosat:` wallet, Pool "Configure in miner", Miner "Custom":

* Miner name `fkfc-dual`, Installation URL: the `fkfc-dual-<ver>.tar.gz` link from the release, Hash algorithm `hoohash`
* Wallet and worker template `%WAL%.%WORKER_NAME%`, Pool URL `<htn-bridge-or-pool>:<port>`, Pass `x`
* Extra config arguments (leave out for HTN only):

```
NEB_POOL=au.lproute.com:3370
NEB_USER=neb1<your-address>.%WORKER_NAME%
```

NEB only: leave the HTN pool URL empty. Optional lines: `NEB_ARGS=`, `HTN_ARGS=` (e.g. `-d 0,2`).
HiveOS shows HTN as the first algorithm and NEB as the second.

## Windows and Linux

Edit and run `start-dual.bat` (Windows), or:

```
./nebminer --dataset neb-datasets.bin --pool <pool>:<port> --user neb1<address>.<worker> --skip0 --scan1 2 --cap1 2 --state-file nebstate &
./fkfcminer -o <htn-bridge-or-pool>:<port> -u hoosat:<address>.<worker> -yield nebstate
```

Single coin: run just one of them (`nebminer` without `--skip0` mines every NEB block).

## Licence

Proprietary freeware: you may run the unmodified binaries; copying, modifying, decompiling or redistributing
needs the owner's written consent. See [LICENSE](LICENSE) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
