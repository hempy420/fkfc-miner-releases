# FKFC Miner
[![Discord](https://img.shields.io/badge/Discord-Join%20us-5865F2?logo=discord&logoColor=white)](https://discord.gg/ShtDCPuHDX)

**Last updated:** 2026-12-10 00:24
 NZDT (v0.7.9)
 NZDT (v0.7.8)

GPU miner for AMD cards. It mines **HTN** (Hoosat), **MCA** (Mercatura), **PEPEW** (PEPEPOW) and **NEB** (Neural Engine Byte), one coin on
its own, or HTN and MCA (or PEPEW and MCA) at the same time on the same cards (HiveOS / Linux, experimental).

* New in 0.7.9: PEPEW and MCA at the same time on the same cards (HiveOS, `COIN=pepew+mca`): per RX 6700 XT, undervolted, 16.7 MH/s PEPEW + 2.2 kH/s MCA, the same as HTN + MCA.
* New in 0.7.8: PEPEPOW (PEPEW) mining, 36.5 MH/s on a stock RX 6700 XT, on every supported card; MCA up to 9.5% faster on RX 6000 cards when mined on its own (RX 6700 XT, undervolted: 3.79 kH/s, up from 3.46); and a start-up check that picks a smaller MCA batch when video memory is short.
* New in 0.7.7: much faster HTN on BC-250 boards and on Radeon VII / PRO VII / MI50 cards, MCA mining on BC-250 boards, the `FOCUS` setting for HTN + MCA, and NEB mining working again (NEB pools changed their connection format; earlier versions can no longer connect).
* NEB dual mining is removed in 0.7.6. Since the NEB network fork, TESS blocks can no longer be mined on their own, so NEB can no longer be mined next to HTN or MCA. A HiveOS flight sheet that still has the NEB lines keeps mining its other coin(s) full time.
* HTN + MCA together (EXPERIMENTAL, HiveOS / Linux): both coins mined at the same time on the same cards. 10-card RX 6800 XT / 6900 XT rig: HTN 209.7 MH/s + MCA 40.0 kH/s together, at about 1,080 W against about 650 W on HTN alone. Per card: RX 6900 XT about 23.5 MH/s + 4.0 kH/s, RX 6800 XT about 20 MH/s + 4.0 kH/s, RX 6700 XT about 11.5 MH/s + 2.4 kH/s (measured before 0.7.5); RX 6700 XT from 0.7.6, undervolted: 16.4 MH/s + 2.2 kH/s.
* `FOCUS=mca` (HiveOS, HTN + MCA, from 0.7.7) puts MCA first; without it nothing changes. RX 6700 XT, undervolted: 3.2 MH/s + 3.2 kH/s in place of 16.4 MH/s + 2.2 kH/s. On Radeon VII / PRO VII / MI50 cards current results do not support using it: 4.1 MH/s + 2.2 kH/s in place of 21.3 MH/s + 1.8 kH/s.
* Backup pools with automatic fail-over: give more than one pool, best first.
* Every share is checked on the CPU before it is sent.
* RX 6700 XT: HTN 29.1 MH/s at stock (measured before 0.7.5), or at least 9 MH/s at 40 W undervolted (core 1600 MHz, 735 mV).
* MCA, undervolted on HiveOS (core 1600 MHz, about 715 mV, memory clock at default): RX 6900 XT 5.7 kH/s at about 100 W, RX 6800 XT 4.8 kH/s at about 85 W, RX 6700 XT 3.6 kH/s at about 70 W. RX 6700 XT at stock on Windows: 5.5 kH/s (177 W).
* Radeon VII / PRO VII / MI50: HTN 35.3 MH/s at about 79 W from 0.7.7 (PRO VII, undervolted on HiveOS; 19.8 MH/s at about 70 W with 0.7.6 on the same card and settings). MCA 2.3 kH/s at about 110 W (1600 MHz). Radeon VII, MI50 and other Vega 20 cards use the same kernels.
* AMD BC-250 (Linux with Mesa OpenCL), from 0.7.7: HTN 14.4 MH/s at about 65 W, or MCA 3.1 kH/s at about 69 W (board power; the board idles at about 32 W). Mining one coin per board is recommended: a board that mines both loses most of each (2.4 kH/s + 3.5 MH/s). The test board:

  | | |
  |---|---|
  | Board | AMD BC-250, 16 GB shared memory, 512 MB set as dedicated video memory in the BIOS |
  | Compute units | 40 unlocked, with a patched `amdgpu` kernel module |
  | GPU clock | 500 to 1200 MHz, set by `cyan-skillfish-governor-smu` (maximum 1200 MHz) |
  | System | Fedora 43, kernel 6.19, Mesa 25.3.6 (rusticl OpenCL on radeonsi) |
  | Kernel options | `ttm.pages_limit=3670016 ttm.page_pool_size=3670016` (lets the GPU use 14 GiB of the shared memory; MCA needs it) |
  | Environment | `RUSTICL_ENABLE=radeonsi RUSTICL_FEATURES=fp64` |

  A board with fewer compute units or a lower clock is slower in proportion. MCA uses about 9.4 GiB of memory on a 16 GB board.
* Dev fee: 1% (HTN, MCA and PEPEW). MCA on BC-250 boards: 2.5%.

Downloads are on the [Releases](../../releases) page:

| file | use it on |
|---|---|
| `fkfc-dual-0.7.9.tar.gz` | HiveOS |
| `fkfc-miner-0.7.9-linux-x64.tar.gz` | Linux |
| `fkfc-miner-0.7.9-windows-x64.zip` | Windows 10 / 11 |

In the commands below, replace the parts in CAPITALS with your own:

| replace | with | example |
|---|---|---|
| `HTN_ADDRESS` | your Hoosat wallet address | `hoosat:qr...` |
| `HTN_POOL:PORT` | your HTN pool or Stratum bridge | `192.168.1.50:5555` |
| `MCA_ADDRESS` | your Mercatura wallet address | `mca1...` |
| `MCA_POOL:PORT` | your MCA pool or solo bridge | `mca.suprnova.cc:8494` |
| `NEB_ADDRESS` | your NEB wallet address | `neb1...` |
| `NEB_POOL:PORT` | your NEB pool | `au.lproute.com:3370` |
| `WORKER` | a name for this computer | `rig1` |

Backup pools: wherever a pool goes, you can give a list, best first (`HTN_POOL:PORT,BACKUP_POOL:PORT`).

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

### MCA (Mercatura)

* **Wallet:** your address starts with `mca1`.
* **Pool:** for example Suprnova, `mca.suprnova.cc:8494` (GPU port).
* **Solo, with your own node:** run [mercabridge](https://github.com/hempy420/mercabridge) next to your Mercatura node and
  use its address as `MCA_POOL:PORT`.

---

## HiveOS

1. **Flight sheets** → **Create new**.
2. **Coin:** HTN. **Wallet:** your HTN wallet. **Pool:** Configure in miner. **Miner:** Custom → **Setup Miner Config**.
3. Fill in the custom configuration like this:

```
Miner name:                  fkfc-dual
Installation URL:            https://github.com/hempy420/fkfc-miner-releases/releases/download/v0.7.9/fkfc-dual-0.7.9.tar.gz
Hash algorithm:              hoohash
Wallet and worker template:  HTN_ADDRESS.%WORKER_NAME%
Pool URL:                    stratum+tcp://HTN_POOL:PORT
Pass:                        x
Extra config arguments:      (empty)
```

4. **Apply Changes**, **Create flight sheet**, and apply it to your rig.

Backup pools: put more than one pool in the Pool URL box, best first (commas, or one per line).

**Updating from 0.7.5 or older with NEB lines in Extra config arguments:** you do not have to change anything. The
`NEB_POOL=` and `NEB_USER=` lines are ignored from 0.7.6 and the rig mines HTN (or MCA) full time. You can delete them.

### PEPEPOW (PEPEW) flight sheet

Same steps, with your PEPEPOW wallet and a PEPEPOW Hoohash pool. A wallet that starts with `P` makes the miner mine PEPEPOW (or add `COIN=pepew` to Extra config arguments):

```
Miner name:                  fkfc-dual
Installation URL:            https://github.com/hempy420/fkfc-miner-releases/releases/download/v0.7.9/fkfc-dual-0.7.9.tar.gz
Hash algorithm:              any (HiveOS shows hoohash)
Wallet and worker template:  PEPEW_ADDRESS.%WORKER_NAME%
Pool URL:                    stratum+tcp://hoohash-pepew.eu.mine.zpool.ca:8335
Pass:                        c=PEPEW
Extra config arguments:      (empty)
```

Use the same overclock profile as for HTN.

**PEPEW + MCA at the same time:** add these lines to Extra config arguments of the PEPEW flight sheet:

```
COIN=pepew+mca
MCA_POOL=MCA_POOL:PORT
MCA_USER=MCA_ADDRESS.%WORKER_NAME%
```

### Mercatura (MCA) flight sheet

Same steps, with your Mercatura wallet and pool. A wallet that starts with `mca1` makes the miner mine Mercatura:

```
Miner name:                  fkfc-dual
Installation URL:            https://github.com/hempy420/fkfc-miner-releases/releases/download/v0.7.9/fkfc-dual-0.7.9.tar.gz
Hash algorithm:              any (HiveOS shows mercahash)
Wallet and worker template:  MCA_ADDRESS.%WORKER_NAME%
Pool URL:                    stratum+tcp://MCA_POOL:PORT
Pass:                        x
Extra config arguments:      (empty)
```

**Overclock profile for MCA:** leave the memory clock at its default (Mem clock `1000` or empty). An HTN profile with
Mem clock `1` makes MCA about 8 times slower. The core settings of an HTN profile can stay.

### HTN + MCA at the same time (EXPERIMENTAL)

Use the HTN flight sheet above and add these lines to Extra config arguments:

```
Extra config arguments:      COIN=htn+mca
                             MCA_POOL=MCA_POOL:PORT
                             MCA_USER=MCA_ADDRESS.%WORKER_NAME%
```

HTN and MCA run together on every card. HiveOS shows two rows: **hoohash** (HTN) and **mercahash** (MCA). The cards
work harder than on one coin: leave the memory clock at its default and use more core voltage than an HTN-only
undervolt (one of our RX 6900 XT cards stopped at 725 mV and ran at 800 mV). Start with one rig and watch it. Not
available on Windows.

### NEB only

Leave Pool URL empty and put these two lines in Extra config arguments (not re-tested since the NEB network fork):

```
Extra config arguments:      NEB_POOL=NEB_POOL:PORT
                             NEB_USER=NEB_ADDRESS.%WORKER_NAME%
```

Logs on the rig: `/var/log/miner/fkfc-dual/fkfc-dual.log` and, in the HTN + MCA mode,
`/var/log/miner/fkfc-dual/fkfc-dual-mca.log` (MCA).

---

## Windows

1. Download `fkfc-miner-0.7.9-windows-x64.zip` and unzip it (for example to `C:\fkfc-miner`).
2. Open the folder, right-click `start-htn.bat` → **Edit**, and change these two lines:

```
set HTN_POOL=HTN_POOL:PORT
set HTN_USER=HTN_ADDRESS.WORKER
```

3. Save, then double-click `start-htn.bat`.

For Mercatura, edit the two lines in `start-merca.bat` and double-click it. For PEPEPOW, edit `start-pepew.bat` the same way.

Or open **Command Prompt** and type:

**HTN**

```
cd C:\fkfc-miner
fkfcminer.exe -o HTN_POOL:PORT -u HTN_ADDRESS.WORKER
```

**MCA**

```
cd C:\fkfc-miner
mercaminer.exe -o MCA_POOL:PORT -u MCA_ADDRESS.WORKER
```

**NEB** (not re-tested since the NEB network fork)

```
cd C:\fkfc-miner
nebminer.exe --dataset neb-datasets.bin --pool NEB_POOL:PORT --user NEB_ADDRESS.WORKER
```

---

## Linux

Download and unpack:

```
wget https://github.com/hempy420/fkfc-miner-releases/releases/download/v0.7.9/fkfc-miner-0.7.9-linux-x64.tar.gz
tar -xzf fkfc-miner-0.7.9-linux-x64.tar.gz
cd fkfc-miner-linux
```

**HTN**

```
./fkfcminer -o HTN_POOL:PORT -u HTN_ADDRESS.WORKER
```

**MCA**

```
./mercaminer -o MCA_POOL:PORT -u MCA_ADDRESS.WORKER
```

**NEB** (not re-tested since the NEB network fork)

```
./nebminer --dataset neb-datasets.bin --pool NEB_POOL:PORT --user NEB_ADDRESS.WORKER
```

Linux needs the AMD OpenCL driver (ROCm or AMDGPU-PRO).

---

## Community

Questions, help and news: join the [FKFC Discord](https://discord.gg/ShtDCPuHDX).

## Dev fee

1% on every coin. The miner keeps a second connection to your pool for the developer and gives it 1% of the work all the time.
It will not start without that connection, and every dev fee message in the log starts with `devfee:`.

## Licence

Free to use: you may run the unmodified miner. Copying, modifying, decompiling or redistributing it needs the
owner's written consent. See [LICENSE](LICENSE) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
