# FKFC Miner
[![Discord](https://img.shields.io/badge/Discord-Join%20us-5865F2?logo=discord&logoColor=white)](https://discord.gg/ShtDCPuHDX)

**Last updated:** 2026-12-06 16:19 NZDT (v0.6.9)

GPU miner for AMD cards. It mines **HTN** (Hoosat) and **NEB** (Neural Engine Byte): one coin on its own, or
both at once on the same cards ("dual").

* Dual: NEB is mined on TESS blocks, HTN the rest of the time (the switch takes under a second).
* Every share is checked on the CPU before it is sent.
* RX 6700 XT: HTN 29.1 MH/s at stock, or at least 9 MH/s at 40 W undervolted (core 1600 MHz, 735 mV). NEB TESS ~1,020 MH/s.
* Radeon VII / PRO VII (1600 MHz): HTN 24.2 MH/s (Radeon VII, MI50 and other Vega 20 cards use the same kernel).
* AMD BC-250 (EXPERIMENTAL, Linux with Mesa OpenCL): HTN ~9.4 MH/s at ~51 W, NEB TESS ~490 MH/s, dual works. Tested on one board with 40 CUs unlocked at 1200 MHz; see the v0.6.8 release notes.
* Dev fee: 1%.

Downloads are on the [Releases](../../releases) page:

| file | use it on |
|---|---|
| `fkfc-dual-0.6.9.tar.gz` | HiveOS |
| `fkfc-miner-0.6.9-linux-x64.tar.gz` | Linux |
| `fkfc-miner-0.6.9-windows-x64.zip` | Windows 10 / 11 |

In the commands below, replace the parts in CAPITALS with your own:

| replace | with | example |
|---|---|---|
| `HTN_ADDRESS` | your Hoosat wallet address | `hoosat:qr...` |
| `HTN_POOL:PORT` | your HTN pool or Stratum bridge | `192.168.1.50:5555` |
| `NEB_ADDRESS` | your NEB wallet address | `neb1...` |
| `NEB_POOL:PORT` | your NEB pool | `au.lproute.com:3370` |
| `WORKER` | a name for this computer | `rig1` |

---

## Pools and wallets

### HTN (Hoosat)

* **Wallet:** [Hoosat Mobile](https://github.com/HoosatNetwork/hoosat_mobile) for Android and iOS, or `htnwallet`,
  which comes with the node in [HTND releases](https://github.com/HoosatNetwork/HTND/releases) (Windows, Linux).
  Your address starts with `hoosat:`.
* **Pools:** the current list of HTN pools, with their fees and hashrate, is on
  [MiningPoolStats](https://miningpoolstats.stream/hoosat). Use the pool's address and port as `HTN_POOL:PORT`.
* **Solo, with your own node:** run [HTND](https://github.com/HoosatNetwork/HTND/releases) and the
  [htn-stratum-bridge](https://github.com/HoosatNetwork/htn-stratum-bridge) next to it, then use the bridge's
  address as `HTN_POOL:PORT` (for example `192.168.1.50:5555`). No pool fee; each block you find is yours.
* **More:** [Hoosat on GitHub](https://github.com/HoosatNetwork), [Telegram](https://t.me/HoosatNetwork),
  [Reddit](https://www.reddit.com/r/HoosatNetwork).

### NEB (Neural Engine Byte)

* **Wallet:** `neb-wallet` from the [NEB repository](https://github.com/SilasEigen/neb). Create one with
  `neb-wallet --wallet wallet.txt new`: it asks for a password and prints your address, which starts with `neb1`.
  Keep a copy of `wallet.txt` and of the password.
* **Pool: [LuckyPool](https://neb.luckypool.io)**, port `3370`, 1% fee, payout from 1 NEB. Pick the server nearest
  to you as `NEB_POOL:PORT`:

| region | NEB_POOL:PORT |
|---|---|
| Australia | `au.lproute.com:3370` |
| Asia | `sg.lproute.com:3370`, `hk.lproute.com:3370`, `jp.lproute.com:3370`, `id.lproute.com:3370`, `in.lproute.com:3370` |
| Europe | `eu.lproute.com:3370`, `pl.lproute.com:3370`, `tr.lproute.com:3370`, `ru.lproute.com:3370` |
| North America | `us-east.lproute.com:3370`, `us-central.lproute.com:3370`, `us-west.lproute.com:3370`, `us-ord.lproute.com:3370`, `ca.lproute.com:3370` |
| South America | `br.lproute.com:3370` |

  Your earnings: `https://neb.luckypool.io/miner-stats/NEB_ADDRESS`.
* **More:** [neuralenginebyte.org](https://neuralenginebyte.org).

LuckyPool does not run an HTN pool: for HTN use one of the pools above or your own node.

---

## HiveOS

1. **Flight sheets** → **Create new**.
2. **Coin:** HTN. **Wallet:** your HTN wallet. **Pool:** Configure in miner. **Miner:** Custom → **Setup Miner Config**.
3. Fill in the custom configuration like this:

![HiveOS custom miner configuration for fkfc-dual](docs/hiveos-flight-sheet.jpg)

| field | what to type |
|---|---|
| Miner name | `fkfc-dual` |
| Installation URL | `https://github.com/hempy420/fkfc-miner-releases/releases/download/v0.6.9/fkfc-dual-0.6.9.tar.gz` |
| Hash algorithm | `hoohash` |
| Wallet and worker template | `HTN_ADDRESS.%WORKER_NAME%` |
| Pool URL | `stratum+tcp://HTN_POOL:PORT` |
| Pass | `x` |
| Extra config arguments | the two lines below |

```
NEB_POOL=NEB_POOL:PORT
NEB_USER=NEB_ADDRESS.%WORKER_NAME%
```

4. **Apply Changes**, **Create flight sheet**, and apply it to your rig.

HiveOS then shows two rows: **hoohash** (HTN) and **nebhash** (NEB).

* **HTN only:** leave Extra config arguments empty.
* **NEB only:** leave Pool URL empty and keep the two NEB lines.

Logs on the rig: `/var/log/miner/fkfc-dual/fkfc-dual.log` (HTN) and `/var/log/miner/fkfc-dual/fkfc-dual-neb.log` (NEB).

---

## Windows

1. Download `fkfc-miner-0.6.9-windows-x64.zip` and unzip it (for example to `C:\fkfc-miner`).
2. Open the folder, right-click `start-dual.bat` → **Edit**, and change these four lines:

```
set HTN_POOL=HTN_POOL:PORT
set HTN_USER=HTN_ADDRESS.WORKER
set NEB_POOL=NEB_POOL:PORT
set NEB_USER=NEB_ADDRESS.WORKER
```

3. Save, then double-click `start-dual.bat`.

Or run one coin on its own. Open **Command Prompt** and type:

**HTN only**

```
cd C:\fkfc-miner
fkfcminer.exe -o HTN_POOL:PORT -u HTN_ADDRESS.WORKER
```

**NEB only**

```
cd C:\fkfc-miner
nebminer.exe --dataset neb-datasets.bin --pool NEB_POOL:PORT --user NEB_ADDRESS.WORKER
```

**Dual (two Command Prompt windows)**

Window 1:

```
cd C:\fkfc-miner
nebminer.exe --dataset neb-datasets.bin --pool NEB_POOL:PORT --user NEB_ADDRESS.WORKER --skip0 --scan1 2 --cap1 2 --state-file nebstate.txt
```

Window 2:

```
cd C:\fkfc-miner
fkfcminer.exe -o HTN_POOL:PORT -u HTN_ADDRESS.WORKER -yield nebstate.txt
```

---

## Linux

Download and unpack:

```
wget https://github.com/hempy420/fkfc-miner-releases/releases/download/v0.6.9/fkfc-miner-0.6.9-linux-x64.tar.gz
tar -xzf fkfc-miner-0.6.9-linux-x64.tar.gz
cd fkfc-miner-linux
```

**HTN only**

```
./fkfcminer -o HTN_POOL:PORT -u HTN_ADDRESS.WORKER
```

**NEB only**

```
./nebminer --dataset neb-datasets.bin --pool NEB_POOL:PORT --user NEB_ADDRESS.WORKER
```

**Dual**

```
./nebminer --dataset neb-datasets.bin --pool NEB_POOL:PORT --user NEB_ADDRESS.WORKER --skip0 --scan1 2 --cap1 2 --state-file nebstate.txt &
./fkfcminer -o HTN_POOL:PORT -u HTN_ADDRESS.WORKER -yield nebstate.txt
```

Linux needs the AMD OpenCL driver (ROCm or AMDGPU-PRO).

---

## Community

Questions, help and news: join the [FKFC Discord](https://discord.gg/ShtDCPuHDX).

## Dev fee

1%. The miner keeps a second connection to your pool for the developer and gives it 1% of the work all the time.
It will not start without that connection, and every dev fee message in the log starts with `devfee:`.

## Licence

Free to use: you may run the unmodified miner. Copying, modifying, decompiling or redistributing it needs the
owner's written consent. See [LICENSE](LICENSE) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
