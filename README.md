# FKFC Miner
[![Discord](https://img.shields.io/badge/Discord-Join%20us-5865F2?logo=discord&logoColor=white)](https://discord.gg/ShtDCPuHDX)

**Last updated:** 2026-12-07 18:05 NZDT (v0.7.4)

GPU miner for AMD cards. It mines **HTN** (Hoosat), **NEB** (Neural Engine Byte) and **MCA** (Mercatura): one coin on
its own, or NEB together with HTN or MCA on the same cards ("dual").

* Dual: NEB is mined on TESS blocks, HTN or MCA the rest of the time (the switch takes under a second).
* Three coins (EXPERIMENTAL, HiveOS / Linux; use 0.7.2 or newer, 0.7.1 could hang cards in this mode): HTN and MCA mined at the same time on the same cards, NEB on TESS blocks. 10-card RX 6800 XT / 6900 XT rig: HTN 209.7 MH/s + MCA 40.0 kH/s together (65% + 80% of each coin on its own), at about 1,080 W against about 650 W on HTN alone. Per card: RX 6900 XT about 23.5 MH/s + 4.0 kH/s, RX 6800 XT about 20 MH/s + 4.0 kH/s, RX 6700 XT about 11.5 MH/s + 2.4 kH/s.
* Every share is checked on the CPU before it is sent.
* RX 6700 XT: HTN 29.1 MH/s at stock, or at least 9 MH/s at 40 W undervolted (core 1600 MHz, 735 mV). NEB TESS ~1,020 MH/s.
* MCA, undervolted on HiveOS (core 1600 MHz, about 715 mV, memory clock at default): RX 6900 XT 5.7 kH/s at about 100 W, RX 6800 XT 4.8 kH/s at about 85 W, RX 6700 XT 3.6 kH/s at about 70 W. RX 6700 XT at stock on Windows: 5.5 kH/s (177 W).
* Radeon VII / PRO VII / MI50 (1600 MHz): HTN 24.2 MH/s, MCA 2.3 kH/s at about 110 W (0.7.3 or newer; MCA was 1.4 kH/s before). Radeon VII, MI50 and other Vega 20 cards use the same kernels.
* AMD BC-250 (EXPERIMENTAL, Linux with Mesa OpenCL): HTN ~9.4 MH/s at ~51 W, NEB TESS ~490 MH/s, dual works. Tested on one board with 40 CUs unlocked at 1200 MHz; see the v0.6.8 release notes.
* Dev fee: 1%.

Downloads are on the [Releases](../../releases) page:

| file | use it on |
|---|---|
| `fkfc-dual-0.7.4.tar.gz` | HiveOS |
| `fkfc-miner-0.7.4-linux-x64.tar.gz` | Linux |
| `fkfc-miner-0.7.4-windows-x64.zip` | Windows 10 / 11 |

In the commands below, replace the parts in CAPITALS with your own:

| replace | with | example |
|---|---|---|
| `HTN_ADDRESS` | your Hoosat wallet address | `hoosat:qr...` |
| `HTN_POOL:PORT` | your HTN pool or Stratum bridge | `192.168.1.50:5555` |
| `NEB_ADDRESS` | your NEB wallet address | `neb1...` |
| `NEB_POOL:PORT` | your NEB pool | `au.lproute.com:3370` |
| `MCA_ADDRESS` | your Mercatura wallet address | `mca1...` |
| `MCA_POOL:PORT` | your MCA pool or solo bridge | `mca.suprnova.cc:8494` |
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
Installation URL:            https://github.com/hempy420/fkfc-miner-releases/releases/download/v0.7.4/fkfc-dual-0.7.4.tar.gz
Hash algorithm:              hoohash
Wallet and worker template:  HTN_ADDRESS.%WORKER_NAME%
Pool URL:                    stratum+tcp://HTN_POOL:PORT
Pass:                        x
Extra config arguments:      NEB_POOL=NEB_POOL:PORT
                             NEB_USER=NEB_ADDRESS.%WORKER_NAME%
```

HiveOS then shows two rows: **hoohash** (HTN) and **nebhash** (NEB).

* **HTN only:** leave Extra config arguments empty.
* **NEB only:** leave Pool URL empty and keep the two NEB lines.

4. **Apply Changes**, **Create flight sheet**, and apply it to your rig.

### Mercatura (MCA) flight sheet

Same steps, with your Mercatura wallet and pool. A wallet that starts with `mca1` makes the miner mine Mercatura:

```
Miner name:                  fkfc-dual
Installation URL:            https://github.com/hempy420/fkfc-miner-releases/releases/download/v0.7.4/fkfc-dual-0.7.4.tar.gz
Hash algorithm:              any (HiveOS shows mercahash)
Wallet and worker template:  MCA_ADDRESS.%WORKER_NAME%
Pool URL:                    stratum+tcp://MCA_POOL:PORT
Pass:                        x
Extra config arguments:      (empty)
```

**MCA + NEB dual:** add your two NEB lines to Extra config arguments, the same lines as in the HTN flight sheet:

```
Extra config arguments:      NEB_POOL=NEB_POOL:PORT
                             NEB_USER=NEB_ADDRESS.%WORKER_NAME%
```

HiveOS then shows two rows: **mercahash** (MCA) and **nebhash** (NEB). NEB is mined on TESS blocks and MCA the rest
of the time. Leave Extra config arguments empty to mine MCA only.

**Overclock profile for MCA:** leave the memory clock at its default (Mem clock `1000` or empty). An HTN profile with
Mem clock `1` makes MCA about 8 times slower. The core settings of an HTN profile can stay.

### HTN + MCA at the same time, with NEB (EXPERIMENTAL)

Use the HTN flight sheet above and add these lines to Extra config arguments. Keep the two NEB lines to mine NEB on
TESS blocks as well; leave them out for HTN + MCA only.

```
Extra config arguments:      COIN=htn+mca
                             MCA_POOL=MCA_POOL:PORT
                             MCA_USER=MCA_ADDRESS.%WORKER_NAME%
                             NEB_POOL=NEB_POOL:PORT
                             NEB_USER=NEB_ADDRESS.%WORKER_NAME%
```

HTN and MCA run together on every card and both pause for NEB on TESS blocks. HiveOS shows **hoohash** (HTN) and
**mercahash** (MCA); NEB is in its log. The cards work harder than on one coin: leave the memory clock at its default
and use more core voltage than an HTN-only undervolt (one of our RX 6900 XT cards stopped at 725 mV and ran at
800 mV). Start with one rig and watch it. Not available on Windows.

Logs on the rig: `/var/log/miner/fkfc-dual/fkfc-dual.log` (HTN or MCA), `/var/log/miner/fkfc-dual/fkfc-dual-neb.log` (NEB)
and, in the three-coin mode, `/var/log/miner/fkfc-dual/fkfc-dual-mca.log` (MCA).

---

## Windows

1. Download `fkfc-miner-0.7.4-windows-x64.zip` and unzip it (for example to `C:\fkfc-miner`).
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

**MCA only**

```
cd C:\fkfc-miner
mercaminer.exe -o MCA_POOL:PORT -u MCA_ADDRESS.WORKER
```

Or edit the two lines in `start-merca.bat` and double-click it.

**MCA + NEB dual:** edit the four lines in `start-merca-dual.bat` and double-click it.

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
wget https://github.com/hempy420/fkfc-miner-releases/releases/download/v0.7.4/fkfc-miner-0.7.4-linux-x64.tar.gz
tar -xzf fkfc-miner-0.7.4-linux-x64.tar.gz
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

**MCA only**

```
./mercaminer -o MCA_POOL:PORT -u MCA_ADDRESS.WORKER
```

**Dual (HTN + NEB)**

```
./nebminer --dataset neb-datasets.bin --pool NEB_POOL:PORT --user NEB_ADDRESS.WORKER --skip0 --scan1 2 --cap1 2 --state-file nebstate.txt &
./fkfcminer -o HTN_POOL:PORT -u HTN_ADDRESS.WORKER -yield nebstate.txt
```

**Dual (MCA + NEB)**

```
./nebminer --dataset neb-datasets.bin --pool NEB_POOL:PORT --user NEB_ADDRESS.WORKER --skip0 --scan1 2 --cap1 2 --state-file nebstate.txt &
./mercaminer -o MCA_POOL:PORT -u MCA_ADDRESS.WORKER -yield nebstate.txt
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
