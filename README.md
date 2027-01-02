# FKFC Miner
[![Discord](https://img.shields.io/badge/Discord-Join%20us-5865F2?logo=discord&logoColor=white)](https://discord.gg/ShtDCPuHDX)

**Last updated:** 2027-01-02 19:49 NZDT (v0.9.15)

GPU miner for **AMD** cards (Radeon RX 6000, Radeon VII / PRO VII / MI50, AMD BC-250). Coins: **HTN**, **MCA**,
**PEPEW**, **NEB**, **TRAI**, **z0**, **QBQ**, **IMN**, and, experimental, **QTC** and **NOID**. Two coins can
run on the same cards at the same time.

Problems and questions: [issues](https://github.com/hempy420/fkfc-miner-releases/issues),
[discussions](https://github.com/hempy420/fkfc-miner-releases/discussions) or Discord (see [Community](#community)).

## Download

From the [Releases](../../releases) page:

| file | use it on |
|---|---|
| `fkfc-dual-0.9.15.tar.gz` | HiveOS (see [HiveOS](#hiveos)) |
| `fkfc-miner-0.9.15-linux-x64.tar.gz` | Linux |
| `fkfc-miner-0.9.15-windows-x64.zip` | Windows 10 / 11 |

## Commands

One program, `fkfc`, mines every coin and pair. Windows: open Command Prompt in the miner folder and type `fkfc.exe`.
Linux: `./fkfc`. Replace the CAPITALS with your own (wallets and pools: see [Pools and wallets](#pools-and-wallets)).
On Windows you can also edit and double-click the `start-....bat` file for your coin.

**One coin**

| coin | command |
|---|---|
| HTN | `fkfc -a htn -o HTN_POOL:PORT -u HTN_ADDRESS.WORKER` |
| MCA | `fkfc -a mca -o MCA_POOL:PORT -u MCA_ADDRESS.WORKER` |
| PEPEW | `fkfc -a pepew -o PEPEW_POOL:PORT -u PEPEW_ADDRESS.WORKER -p c=PEPEW` |
| NEB | `fkfc -a neb -o NEB_POOL:PORT -u NEB_ADDRESS.WORKER` |
| TRAI | `fkfc -a trai -o TRAI_POOL:PORT -u TRAI_ADDRESS.WORKER` |
| z0 | `fkfc -a z0 -o https://pool.z0.network -u Z0_LONG_ADDRESS.WORKER` |
| QBQ | `fkfc -a qbq -o QBQ_POOL:PORT -u QBQ_ADDRESS.WORKER` |
| IMN (Linux) | `fkfc -a imn -o IMN_POOL:PORT -u IMN_ADDRESS.WORKER` |
| QTC (experimental) | `fkfc -a qtc -o QTC_POOL:PORT -u QTC_ADDRESS.WORKER` |
| NOID (experimental, Linux) | `fkfc -a noid -o stratum+ssl://eu.innovlab.cc:19601 -u NOID_ADDRESS.WORKER` |

**Two coins on the same cards** (`-o`/`-u` first coin, `-o2`/`-u2` second coin)

| pair | command |
|---|---|
| z0 + IMN (Linux) | `fkfc -a z0+imn -o https://pool.z0.network -u Z0_LONG_ADDRESS.WORKER -o2 IMN_POOL:PORT -u2 IMN_ADDRESS.WORKER` |
| QTC + IMN (Linux) | `fkfc -a qtc+imn -o QTC_POOL:PORT -u QTC_ADDRESS.WORKER -o2 IMN_POOL:PORT -u2 IMN_ADDRESS.WORKER` |
| z0 + QBQ | `fkfc -a z0+qbq -o https://pool.z0.network -u Z0_LONG_ADDRESS.WORKER -o2 QBQ_POOL:PORT -u2 QBQ_ADDRESS.WORKER` |
| QTC + QBQ | `fkfc -a qtc+qbq -o QTC_POOL:PORT -u QTC_ADDRESS.WORKER -o2 QBQ_POOL:PORT -u2 QBQ_ADDRESS.WORKER` |
| z0 + TRAI | `fkfc -a z0+trai -o https://pool.z0.network -u Z0_LONG_ADDRESS.WORKER -o2 TRAI_POOL:PORT -u2 TRAI_ADDRESS.WORKER -share 50` |
| QTC + TRAI | `fkfc -a qtc+trai -o QTC_POOL:PORT -u QTC_ADDRESS.WORKER -o2 TRAI_POOL:PORT -u2 TRAI_ADDRESS.WORKER -share 50` |
| QTC + MCA | `fkfc -a qtc+mca -o QTC_POOL:PORT -u QTC_ADDRESS.WORKER -o2 MCA_POOL:PORT -u2 MCA_ADDRESS.WORKER` |
| HTN + MCA (Linux) | `fkfc -a htn+mca -o HTN_POOL:PORT -u HTN_ADDRESS.WORKER -o2 MCA_POOL:PORT -u2 MCA_ADDRESS.WORKER` |
| PEPEW + MCA (Linux) | `fkfc -a pepew+mca -o PEPEW_POOL:PORT -u PEPEW_ADDRESS.WORKER -p c=PEPEW -o2 MCA_POOL:PORT -u2 MCA_ADDRESS.WORKER` |
| NEB + MCA (Linux) | `fkfc -a neb+mca -o NEB_POOL:PORT -u NEB_ADDRESS.WORKER -o2 MCA_POOL:PORT -u2 MCA_ADDRESS.WORKER` |
| NOID + QBQ (experimental, Linux) | `fkfc -a noid+qbq -o stratum+ssl://eu.innovlab.cc:19601 -u NOID_ADDRESS.WORKER -o2 QBQ_POOL:PORT -u2 QBQ_ADDRESS.WORKER` |
| NOID + TRAI (experimental, Linux) | `fkfc -a noid+trai -o stratum+ssl://eu.innovlab.cc:19601 -u NOID_ADDRESS.WORKER -o2 TRAI_POOL:PORT -u2 TRAI_ADDRESS.WORKER` |
| NOID + IMN (experimental, Linux) | `fkfc -a noid+imn -o stratum+ssl://eu.innovlab.cc:19601 -u NOID_ADDRESS.WORKER -o2 IMN_POOL:PORT -u2 IMN_ADDRESS.WORKER` (add `-share 70` for more IMN) |

**Options**

| option | what it does |
|---|---|
| `-share N` | z0 + TRAI, QTC + TRAI and NOID + TRAI: the part of each card Tenrai keeps, 10-100 (default 50). Lower = more of the other coin; with z0/QTC also less power. |
| `-eco` | z0 + QBQ, QTC + QBQ and NOID + QBQ: a lighter QBQ share, more of the other coin, cooler memory. |
| backup pools | give a list, best first: `-o POOL1:PORT,POOL2:PORT` |
| `-h` | lists every coin, pair and option |

## HiveOS

All coins use one custom miner. **Flight sheets** -> **Create new** -> Coin and Wallet: yours, Pool: Configure in
miner, Miner: **Custom** -> **Setup Miner Config**:

```
Miner name:                  fkfc-dual
Installation URL:            https://github.com/hempy420/fkfc-miner-releases/releases/download/v0.9.15/fkfc-dual-0.9.15.tar.gz
Hash algorithm:              any
Wallet and worker template:  ADDRESS.%WORKER_NAME%          (the first coin's address)
Pool URL:                    stratum+tcp://POOL:PORT         (the first coin's pool)
Pass:                        x                               (PEPEW: c=PEPEW)
Extra config arguments:      see the table
```

| coin or pair | Extra config arguments |
|---|---|
| HTN, MCA, PEPEW, NEB, TRAI, QBQ, IMN | nothing: the wallet picks the coin |
| z0 | nothing; Pool URL is `https://pool.z0.network`, wallet is your **long** z0 address |
| QTC / NOID | `COIN=qtc` / `COIN=noid` |
| z0 + IMN | `COIN=z0+imn` `IMN_POOL=IMN_POOL:PORT` `IMN_USER=IMN_ADDRESS.%WORKER_NAME%` |
| QTC + IMN | `COIN=qtc+imn` `IMN_POOL=...` `IMN_USER=...` |
| z0 + QBQ | `COIN=z0+qbq` `QBQ_POOL=QBQ_POOL:PORT` `QBQ_USER=QBQ_ADDRESS.%WORKER_NAME%` (optional `QBQ_ARGS=-eco`) |
| QTC + QBQ | `COIN=qtc+qbq` `QBQ_POOL=...` `QBQ_USER=...` |
| z0 + TRAI | `COIN=z0+trai` `TRAI_POOL=TRAI_POOL:PORT` `TRAI_USER=TRAI_ADDRESS.%WORKER_NAME%` (optional `TRAI_SHARE=40`) |
| QTC + TRAI | `COIN=qtc+trai` `TRAI_POOL=...` `TRAI_USER=...` |
| HTN + MCA / PEPEW + MCA / NEB + MCA | `COIN=htn+mca` (or `pepew+mca`, `neb+mca`) `MCA_POOL=MCA_POOL:PORT` `MCA_USER=MCA_ADDRESS.%WORKER_NAME%` |
| QTC + MCA | `COIN=qtc+mca` `MCA_POOL=...` `MCA_USER=...` |
| NOID + QBQ | `COIN=noid+qbq` `QBQ_POOL=QBQ_POOL:PORT` `QBQ_USER=QBQ_ADDRESS.%WORKER_NAME%` (optional `QBQ_ARGS=-eco`) |
| NOID + TRAI | `COIN=noid+trai` `TRAI_POOL=TRAI_POOL:PORT` `TRAI_USER=TRAI_ADDRESS.%WORKER_NAME%` |
| NOID + IMN | `COIN=noid+imn` `IMN_POOL=IMN_POOL:PORT` `IMN_USER=IMN_ADDRESS.%WORKER_NAME%` (optional `FOCUS=imn`) |

Put each setting on its own line. More HiveOS notes (overclocks, NEB memory, logs): [HiveOS details](#hiveos-details).

## Pools and wallets

### HTN (Hoosat)

* **Wallet:** [Hoosat Mobile](https://github.com/HoosatNetwork/hoosat_mobile) for Android and iOS, or `htnwallet`,
  which comes with the node in [HTND releases](https://github.com/HoosatNetwork/HTND/releases) (Windows, Linux).
  Your address starts with `hoosat:`.
* **Pools:** the current list, with fees and hashrate, is on
  [MiningPoolStats](https://miningpoolstats.stream/hoosat).
* **Solo, with your own node:** run [HTND](https://github.com/HoosatNetwork/HTND/releases) and the
  [htn-stratum-bridge](https://github.com/HoosatNetwork/htn-stratum-bridge) next to it, then use the bridge's
  address as `HTN_POOL:PORT` (for example `192.168.1.50:5555`). No pool fee; each block you find is yours.
* **More:** [Hoosat on GitHub](https://github.com/HoosatNetwork), [Telegram](https://t.me/HoosatNetwork),
  [Reddit](https://www.reddit.com/r/HoosatNetwork).

### MCA (Mercatura)

* **Wallet:** your address starts with `mca1`.
* **Pool:** for example Suprnova, `mca.suprnova.cc:8494` (GPU port).
* **Solo, with your own node: [mercabridge](https://github.com/hempy420/mercabridge)**, our stratum bridge for
  Mercatura. Run it next to your Mercatura node and use its address as `MCA_POOL:PORT`: no pool, and every block
  your rigs find pays to your own address. mercabridge has a 0.5% developer fee, on by default; one setting turns it
  off (see its README).

### PEPEW (PEPEPOW)

* **Wallet:** your address starts with `P`.
* **Pool:** a PEPEPOW Hoohash pool, for example zpool: `hoohash-pepew.eu.mine.zpool.ca:8335` with password `c=PEPEW`.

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
* **Sky search (optional, off unless you turn it on):** the NEB project's volunteer science job. Miners search NASA
  TESS images for planet transits and for faint moving objects, and the project's server checks each batch with two
  miners. It runs on processor threads beside mining, at a lower priority, and does not change your mining or your
  pool payouts. Add to the `nebminer` command line (HiveOS: one `NEB_ARGS=...` line in Extra config):

  ```
  --sky http://sky.neuralenginebyte.org --sky-address NEB_ADDRESS --sky-threads 2 --sky-light --sky-moving
  ```

  `--sky-threads` is the number of processor threads it may use (1 if not given). `--sky-light` leaves out the
  batches of full images, which download hundreds of MB each; `--sky-moving` adds the search for moving objects.
  The status line then shows `sky search: N light curves in M batches, ...`.
* **More:** [neuralenginebyte.org](https://neuralenginebyte.org).

### QTC (Quantus) - experimental

* **Wallet:** your Quantus wallet address.
* **Pool:** for example Suprnova, `quantus.suprnova.cc:7071` (low difficulty; `7072` farm, `7073` large farm), with
  `QTC_ADDRESS.WORKER` as the user and `x` as the password.

### TRAI (Tenrai)

* **Wallet:** your address starts with `trai1`.
* **Pool:** for example Suprnova, `trai.suprnova.cc:8684` (GPU port, plain `stratum+tcp`), with `TRAI_ADDRESS.WORKER`
  as the user (worker names: up to 24 letters, digits, `-` or `_`). Or a Tenrai stratum bridge next to your own node.

### z0 (QPoW)

* **Wallet:** use your **long** z0 address (about 2,870 characters). It works on every z0 pool. pool.z0.network does
  not accept the short `z01...` address (59 characters) and refuses the login; miners.science takes either.
* **Pool:** give the pool's **website**, not a stratum port: `https://pool.z0.network`, `https://miners.science/z0`
  or `https://miners.science/z0/solo`. The miner connects to the pool through it.

### QBQ (QUBIQOIN)

* **Wallet:** your address starts with `qbq1`.
* **Solo, with your own node:** run `qubiqoind` and [qubiqoin-bridge](https://github.com/MattF42/qubiqoin-bridge)
  next to it (no bridge fee), then use the bridge's address as `QBQ_POOL:PORT` (its default port is `3333`, for
  example `192.168.1.50:3333`), with `QBQ_ADDRESS.WORKER` as the user. Each block you find pays to that address.
* **Pool:** any QUBIQOIN stratum pool, with `QBQ_ADDRESS.WORKER` as the user.
* Each card needs a little over 2 GB of video memory for the QBQ dataset; it is built in a few seconds at the start.

### IMN (Internet Money)

* **Wallet:** your address starts with `imn:`.
* **Solo, with your own node:** run the Internet Money node and a stratum bridge next to it, for example
  [fkfc-imoney-bridge](https://github.com/hempy420/fkfc-imoney-bridge), then use the bridge's address as
  `IMN_POOL:PORT` with `IMN_ADDRESS.WORKER` as the user.
* **Pool:** any Internet Money stratum pool, with `IMN_ADDRESS.WORKER` as the user.
* Each card needs about 5 GB of free video memory for Internet Money. The miner prepares every card at the start
  (10 to 40 seconds).
* Linux and HiveOS only for now (not in the Windows download yet).

### NOID (ParanO(1)d) - experimental

* **Wallet:** your address starts with `o1`.
* **Pool:** a TLS pool, for example InnovLab: `stratum+ssl://eu.innovlab.cc:19601`.
* Linux and HiveOS only for now (not in the Windows download yet).

## HiveOS details

Backup pools: put more than one pool in the Pool URL box, best first (commas, or one per line).

**Two coins at the same time (experimental).** Use the HTN or PEPEW flight sheet and add to Extra config arguments:

```
COIN=htn+mca                       (or COIN=pepew+mca)
MCA_POOL=MCA_POOL:PORT
MCA_USER=MCA_ADDRESS.%WORKER_NAME%
FOCUS=mca                          (optional: MCA first)
```

HiveOS then shows two rows, **hoohash** and **mercahash**. NEB + MCA is set up differently: see NEB below. Leave the memory clock at its default. Our RX 6800 XT / 6900 XT cards run both coins at
1600 MHz and 725-775 mV; if a card stops or faults, give it a little more core voltage.

**Quantus (experimental).** Your Quantus address in the wallet template, your Quantus pool in Pool URL (for example
`stratum+tcp://quantus.suprnova.cc:7071`), and `COIN=qtc` in Extra config arguments. Optional: `QTC_ARGS=...` for
extra `qtcminer` options.

**Tenrai (TRAI).** Your Tenrai address (`trai1...`) in the wallet template and your Tenrai pool in Pool URL (for example
`stratum+tcp://trai.suprnova.cc:8684`). Optional: `TRAI_ARGS=...` for extra `tenqminer` options, for example
`TRAI_ARGS=-d 0,2` (only cards 0 and 2) or `TRAI_ARGS=-tag MyRig`. HiveOS shows **tenq**. Tenrai reads memory hard:
cards draw more power than on HTN, so check your power supply has headroom.

**z0.** Your **long** z0 address in the wallet template (`Z0_LONG_ADDRESS.%WORKER_NAME%`; not the short `z01...`
address) and the pool website in Pool URL (`https://pool.z0.network`, `https://miners.science/z0` or
`https://miners.science/z0/solo`). HiveOS shows **qpow**.

**Tenrai + z0 or Tenrai + Quantus (experimental).** Use the z0 (or Quantus) flight sheet above and add to Extra config
arguments `COIN=z0+trai` (or `COIN=qtc+trai`), `TRAI_POOL=TRAI_POOL:PORT` and `TRAI_USER=TRAI_ADDRESS.%WORKER_NAME%`.

`TRAI_SHARE=<percent>` (optional, in Extra config) splits each card between Tenrai and the other coin:

- Applies only to `COIN=z0+trai`, `COIN=qtc+trai` and `COIN=noid+trai` (and the Windows `start-z0-trai.bat` / `start-qtc-trai.bat`).
  It does nothing when one coin is mined on its own, and not in the Mercatura pairs.
- It is the part of every card Tenrai keeps; z0 or Quantus gets the rest. Values 10 to 100, default **50** (used when
  the line is left out or the value is outside 10-100).
- Lower = more z0/Quantus, less Tenrai, less power. Higher = more Tenrai, less z0/Quantus, more power. At 100 the other
  coin only gets what Tenrai leaves idle.
- A higher share keeps the cards' memory busier, so the rig draws more power: on our 10-card rig 50 drew about 6% more
  than 40 and earned about 8% more after power (December 2026 prices). If PSUs, wiring or cooling are the limit, use a
  lower number. The best split follows the two coins' prices: change it in steps of 10 and compare income after power.

**QUBIQOIN (QBQ).** Your QUBIQOIN address in the wallet template (`QBQ_ADDRESS.%WORKER_NAME%`) and your QUBIQOIN pool
or bridge in Pool URL (`stratum+tcp://QBQ_POOL:PORT`). HiveOS shows **kryptohash**.

**QUBIQOIN + z0 or QUBIQOIN + Quantus.** Use the z0 (or Quantus) flight sheet above and add to Extra config arguments:

```
COIN=z0+qbq                        (or COIN=qtc+qbq)
QBQ_POOL=QBQ_POOL:PORT
QBQ_USER=QBQ_ADDRESS.%WORKER_NAME%
QBQ_ARGS=-eco                      (optional: a lighter QBQ share, more z0/Quantus, cooler memory)
```

QUBIQOIN sets up the cards first (about 10 seconds), then z0 or Quantus starts. HiveOS shows two rows.

**Internet Money (IMN).** Your Internet Money address in the wallet template (`IMN_ADDRESS.%WORKER_NAME%`, it starts
with `imn:`) and your pool or bridge in Pool URL (`stratum+tcp://IMN_POOL:PORT`). HiveOS shows **hallmark**.

**Internet Money + z0 or Internet Money + Quantus.** Use the z0 (or Quantus) flight sheet above and add to Extra config arguments:

```
COIN=z0+imn                        (or COIN=qtc+imn)
IMN_POOL=IMN_POOL:PORT
IMN_USER=IMN_ADDRESS.%WORKER_NAME%
```

Internet Money prepares the cards first (10 to 40 seconds), then z0 or Quantus starts. HiveOS shows two rows.
Internet Money keeps 97 to 98% of its speed on RX 6000 cards (see [Performance](#performance)).

**NOID (experimental).** Your NOID address (`o1...`) in the wallet template, `eu.innovlab.cc:19601` in Pool URL, and
`COIN=noid` in Extra config arguments. Optional: `NOID_ARGS=...` for extra `noidminer-amd` options. To mine QBQ, Tenrai
or Internet Money on the same cards, use `COIN=noid+qbq`, `COIN=noid+trai` or `COIN=noid+imn` with the lines in the table
above. With `COIN=noid+imn`, the extra line `FOCUS=imn` gives Internet Money nearly all of its speed and NOID a smaller part.

**NEB.** Set it up like any other coin: your NEB pool in Pool URL and `NEB_ADDRESS.%WORKER_NAME%` as the wallet
template. Or leave Pool URL and the wallet empty and put these lines in Extra config arguments:

```
NEB_POOL=NEB_POOL:PORT
NEB_USER=NEB_ADDRESS.%WORKER_NAME%
```

**NEB + MCA at the same time (experimental).** Add these lines to the NEB flight sheet:

```
COIN=neb+mca
MCA_POOL=MCA_POOL:PORT
MCA_USER=MCA_ADDRESS.%WORKER_NAME%
```

MCA starts first; NEB follows when MCA is running and uses the video memory that is left. HiveOS shows **nebhash**
and **mercahash**.

**NEB memory (optional).** NEB uses spare video memory to mine faster. To limit it, add `NEB_ARGS=--nebmem MB`, where
MB is the most video memory NEB may use for this, in megabytes (1000 MB is about 1 GB):

| setting | effect |
|---|---|
| not set (normal) | the miner decides: spare memory, less when another miner on the card needs it |
| `NEB_ARGS=--nebmem 2000` | at most 2,000 MB (about 2 GB) |
| `NEB_ARGS=--nebmem 1000` | at most 1,000 MB (about 1 GB), for a card that runs short of memory |
| `NEB_ARGS=--nebmem 0` | no speed-up: slower, least memory |

More memory is usually faster.

**Overclocks.** HTN and PEPEW: the usual Hoohash undervolt. MCA (also in the two-coin modes): leave the memory clock at
its default (Mem clock `1000` or empty); an HTN profile with Mem clock `1` makes MCA about 8 times slower.

**Logs:** `/var/log/miner/fkfc-dual/fkfc-dual.log`, and `/var/log/miner/fkfc-dual/fkfc-dual-mca.log` for MCA in the
two-coin modes.

## Windows details

1. Download `fkfc-miner-0.9.15-windows-x64.zip` from the [Releases](../../releases) page and unzip it (for example to `C:\fkfc-miner`).
2. Right-click the start file for your coin → **Edit**, set the pool and wallet lines, save, and double-click it:

| coin | start file |
|---|---|
| HTN | `start-htn.bat` |
| MCA | `start-merca.bat` |
| PEPEW | `start-pepew.bat` |
| TRAI | `start-trai.bat` |
| QTC (experimental) | `start-qtc.bat` |
| z0 (long address) | `start-z0.bat` |
| TRAI + z0 / TRAI + QTC (experimental) | `start-z0-trai.bat` / `start-qtc-trai.bat` |
| QBQ | `start-qbq.bat` |
| QBQ + z0 | `start-z0-qbq.bat` |

Or from **Command Prompt**, in the miner folder, with one command for any coin or pair (`fkfc.exe -h` lists them):

```
fkfc.exe -a qbq -o QBQ_POOL:PORT -u QBQ_ADDRESS.WORKER
fkfc.exe -a z0+qbq -o Z0_POOL_WEBSITE -u Z0_LONG_ADDRESS.WORKER -o2 QBQ_POOL:PORT -u2 QBQ_ADDRESS.WORKER
fkfc.exe -a z0+trai -o Z0_POOL_WEBSITE -u Z0_LONG_ADDRESS.WORKER -o2 TRAI_POOL:PORT -u2 TRAI_ADDRESS.WORKER -share 50
```

The single-coin programs still work as before:

```
fkfcminer.exe -o HTN_POOL:PORT -u HTN_ADDRESS.WORKER
fkfcminer.exe -a pepew -o PEPEW_POOL:PORT -u PEPEW_ADDRESS.WORKER -p c=PEPEW
mercaminer.exe -o MCA_POOL:PORT -u MCA_ADDRESS.WORKER
nebminer.exe --dataset neb-datasets.bin --pool NEB_POOL:PORT --user NEB_ADDRESS.WORKER
qtcminer.exe -o QTC_POOL:PORT -u QTC_ADDRESS.WORKER
tenqminer.exe -o TRAI_POOL:PORT -u TRAI_ADDRESS.WORKER
```

Windows Defender may flag `tenqminer.exe` as a threat (a false positive on a new, unsigned program). If it does, allow it
in Windows Security (Protection history -> Allow on device) or add an exclusion for the file.

## Linux details

Needs the AMD OpenCL driver (ROCm or AMDGPU-PRO).

```
wget https://github.com/hempy420/fkfc-miner-releases/releases/download/v0.9.15/fkfc-miner-0.9.15-linux-x64.tar.gz
tar -xzf fkfc-miner-0.9.15-linux-x64.tar.gz
cd fkfc-miner-linux
./fkfc -a imn -o IMN_POOL:PORT -u IMN_ADDRESS.WORKER
./fkfc -a z0+imn -o Z0_POOL_WEBSITE -u Z0_LONG_ADDRESS.WORKER -o2 IMN_POOL:PORT -u2 IMN_ADDRESS.WORKER
./fkfc -a qbq -o QBQ_POOL:PORT -u QBQ_ADDRESS.WORKER
./fkfc -a z0+qbq -o Z0_POOL_WEBSITE -u Z0_LONG_ADDRESS.WORKER -o2 QBQ_POOL:PORT -u2 QBQ_ADDRESS.WORKER
./fkfc -a z0+trai -o Z0_POOL_WEBSITE -u Z0_LONG_ADDRESS.WORKER -o2 TRAI_POOL:PORT -u2 TRAI_ADDRESS.WORKER
./fkfcminer -o HTN_POOL:PORT -u HTN_ADDRESS.WORKER
./fkfcminer -a pepew -o PEPEW_POOL:PORT -u PEPEW_ADDRESS.WORKER -p c=PEPEW
./mercaminer -o MCA_POOL:PORT -u MCA_ADDRESS.WORKER
./nebminer --dataset neb-datasets.bin --pool NEB_POOL:PORT --user NEB_ADDRESS.WORKER
./qtcminer -o QTC_POOL:PORT -u QTC_ADDRESS.WORKER
./noidminer-amd -o stratum+ssl://eu.innovlab.cc:19601 -u NOID_ADDRESS.WORKER
./tenqminer -o TRAI_POOL:PORT -u TRAI_ADDRESS.WORKER
```

BC-250 boards (Mesa rusticl): from 0.9.12 Mercatura and Tenrai find the board by themselves. If a miner reports no GPU, set
`RUSTICL_ENABLE=radeonsi` in front of the command.

NEB on Windows and Linux takes the same optional `--nebmem MB` setting as on HiveOS (see the NEB memory table above),
for example `--nebmem 1000` at the end of the `nebminer` line.

## Performance

Measured on our own rigs. Undervolted means core 1600 MHz at about 715-775 mV. HTN and PEPEW: memory clock at its lowest; MCA: memory clock at default.
This table is from older versions: for the current speeds see 0.9.15, 0.9.14, 0.9.13 and 0.9.12 below.

**One coin**

| card | HTN | MCA | PEPEW | NEB |
|---|---|---|---|---|
| RX 6900 XT, undervolted | 39.7 MH/s, ~79 W | 5.7 kH/s, ~100 W (e) | | |
| RX 6800 XT, undervolted | 36.8 MH/s, ~74 W | 4.4 kH/s, ~81 W | | up to 440 MH/s, ~115 W (*) |
| 10-card rig (8x RX 6800 XT, 2x RX 6900 XT), undervolted | 373 MH/s, ~730 W (GPUs) | | | |
| RX 6700 XT, stock (Windows) | 38.2 MH/s, ~193 W | 5.95 kH/s, 177 W | 36.8 MH/s, 187 W | 180-370 MH/s, ~200 W (*) |
| RX 6700 XT, undervolted | | 4.3 kH/s, ~73 W | | up to 190 MH/s, ~74 W (*) |
| Radeon PRO VII, undervolted | 35.3 MH/s, ~79 W (e) | 2.3 kH/s, ~108 W | | 118-315 MH/s, ~140 W (*) |
| AMD BC-250, board power (e) | 14.4 MH/s, ~65 W | 3.1 kH/s, ~69 W | | |

(*) NEB speed depends on the network's current models, for every miner: it changes every few minutes, and on a hard
model it can drop to half of these figures or less. Example: the same RX 6700 XT (NEB + MCA) mined 44-114 MH/s within
one hour.

(e) Measured with an earlier version (0.7.5-0.7.8); not yet re-measured on 0.8.x. The other HTN and PEPEW figures are
from 0.7.9 (the same HTN code as 0.8.0-0.8.1); 0.8.2b mines HTN and PEPEW faster: RX 6700 XT (Windows, stock) 35.8 -> 38.2 MH/s,
Radeon PRO VII (Linux) 37.4 -> 42.1 MH/s against 0.8.1.

**0.9.15:** Adds a new pair, NOID + Internet Money on the same cards, makes z0 and Quantus about 3% faster beside Internet Money, and fixes Tenrai on PCs that also have an Intel graphics chip or an NVIDIA card.

**New pair: NOID + Internet Money on the same cards (HiveOS and Linux)**

| Card | Internet Money | NOID | Power | Combined |
|---|---|---|---|---|
| RX 6900 XT | 33.6 MH/s (87%) | 12.5 MH/s (82%) | 148 W | **168%** |
| RX 6800 XT | 30.7 MH/s (79%) | 11.4 MH/s (82%) | 137 W | **162%** |
| RX 6700 XT | 25.4 MH/s (85%) | 5.8 MH/s (78%) | 98 W | **164%** |
| Radeon PRO VII | 37.4 MH/s (89%) | 5.7 MH/s (84%) | 129 W | **172%** |

With `FOCUS=imn` (HiveOS) or `-share 70` (Linux), Internet Money keeps nearly all of its speed and NOID takes a smaller part:

| Card | Internet Money | NOID | Power | Combined |
|---|---|---|---|---|
| RX 6900 XT | 38.5 MH/s (99%) | 8.9 MH/s (58%) | 148 W | **158%** |
| RX 6800 XT | 38.3 MH/s (99%) | 8.0 MH/s (58%) | 141 W | **157%** |
| RX 6700 XT | 29.3 MH/s (99%) | 4.1 MH/s (55%) | 101 W | **154%** |
| Radeon PRO VII | 38.6 MH/s (91%) | 4.2 MH/s (61%) | 130 W | **152%** |

**Internet Money + z0 or Quantus: more z0 / Quantus**

| Card | Internet Money | z0 or Quantus | Power | Combined | 0.9.14 |
|---|---|---|---|---|---|
| RX 6900 XT | 38.0 MH/s (98%) | 194 MH/s (80%) | 151 W | **178%** | 38.1 + 184 MH/s |
| RX 6800 XT | 37.7 MH/s (97%) | 178 MH/s | 142 W | | 37.8 + 170 MH/s |
| RX 6700 XT | 28.9 MH/s (97%) | 91 MH/s (77%) | 102 W | **175%** | 28.8 + 86 MH/s |
| Radeon PRO VII | 34.4 MH/s (81%) | 126 MH/s (67%) | 130 W | **148%** | 34.4 + 124 MH/s |

The percentages are each coin's speed as a part of its speed on its own; "Combined" adds the two. This table was measured on z0; Quantus uses the same code. Compared directly on the same pool, z0 / Quantus gains about 3% on the RX 6800 XT and RX 6900 XT and about 1% on the RX 6700 XT; the rest of the difference to the 0.9.14 column comes from the pool used for the measurement.

**Fixes**
- Tenrai: the miner now uses AMD cards only. On a PC that also has an Intel graphics chip or an NVIDIA card, earlier versions tried to mine on that too, which could stop the miner.
- Tenrai on Windows: if a graphics driver crashes, the miner now prints what happened and what each card was doing, where before the window just closed.
- The launcher (`fkfc`) says why a miner ended.
- BC-250 boards: Internet Money beside z0 or Quantus now starts (in 0.9.14 it did not start there). It is not a gain on these boards yet (Quantus 35.8 MH/s + Internet Money 4.4 MH/s, against 40.2 and 32 MH/s on their own), so mine one coin at a time on a BC-250 for now.

**How to mine NOID + Internet Money**

- Linux: `./fkfc -a noid+imn -o NOID_POOL:PORT -u YOUR_NOID_ADDRESS.WORKER -o2 IMN_POOL:PORT -u2 imn:YOUR_ADDRESS.WORKER` (add `-share 70` for more Internet Money)
- HiveOS: keep your NOID flight sheet and add to Extra config arguments:
```
COIN=noid+imn
IMN_POOL=IMN_POOL:PORT
IMN_USER=imn:YOUR_ADDRESS.%WORKER_NAME%
```
Add the line `FOCUS=imn` for more Internet Money. HiveOS shows two rows. Internet Money prepares every card first (15 to 40 seconds), then NOID starts.

z0 or Quantus + Internet Money is set up as in 0.9.14 (`COIN=z0+imn` or `COIN=qtc+imn`); nothing to change, just update.

**Good to know**
- Each card needs about 5 GB of free video memory for Internet Money.
- Internet Money on its own is unchanged: 38.7 MH/s on the RX 6900 XT and RX 6800 XT, 29.7 MH/s on the RX 6700 XT, 42.3 MH/s on the Radeon PRO VII, 29 to 32 MH/s on a BC-250.
- All other coins and pairs: same speeds as 0.9.14 (Windows: as 0.9.13).
- Windows: the Windows package has the Tenrai fixes and is otherwise the same as 0.9.13. Internet Money and its pairs are for Linux and HiveOS in this version.
- Dev fee: 1% on every coin, as before (Mercatura on BC-250 boards: 2.5%).

All figures are measured on our own cards, before the dev fee, 2 January 2027, under HiveOS. RX 6000: core 1600 MHz, memory 1000 MHz. PRO VII: core 1250 MHz; in the pairs it runs at its power limit.

**0.9.14:** Adds Internet Money (IMN): 38.7 MH/s on the RX 6900 XT and RX 6800 XT at about 100 W. It can also be mined on the same cards at the same time as z0 or Quantus, and keeps 98% of its speed there.

**Internet Money on its own (HiveOS and Linux)**

| Card | Internet Money | Power |
|---|---|---|
| RX 6900 XT | 38.7 MH/s | 100 W |
| RX 6800 XT | 38.7 MH/s | 96 W |
| RX 6700 XT | 29.7 MH/s | 81 W |
| Radeon PRO VII | 42.3 MH/s | 111 W |
| BC-250 | 29 MH/s (32 MH/s on a cool board) | 68 W (board) |

**Internet Money + z0 or Quantus on the same cards (HiveOS and Linux)**

| Card | Internet Money | z0 or Quantus | Power | Combined |
|---|---|---|---|---|
| RX 6900 XT | 38.1 MH/s (98%) | 184 MH/s (76%) | 149 W | **174%** |
| RX 6800 XT | 37.8 MH/s (98%) | 170 MH/s | 141 W | |
| RX 6700 XT | 28.8 MH/s (97%) | 86 MH/s (73%) | 101 W | **170%** |
| Radeon PRO VII | 34.4 MH/s (81%) | 124 MH/s (66%) | 129 W | **147%** |

The percentages are each coin's speed as a part of its speed on its own; "Combined" adds the two. The z0 / Quantus column was measured on Quantus; z0 uses the same code.

**Good to know**
- Each card needs about 5 GB of free video memory for Internet Money.
- It works with Internet Money stratum pools and with a stratum bridge on your own node, for example ours: https://github.com/hempy420/fkfc-imoney-bridge
- Windows: Internet Money is not in the Windows package yet, and nothing else changed, so there is no Windows package for 0.9.14. Keep using 0.9.13 there.
- All other coins and pairs: same as 0.9.13. If you do not mine Internet Money, there is no need to update.
- Internet Money beside z0 or Quantus on BC-250 boards: not tested.
- Dev fee: 1% on every coin, as before (Mercatura on BC-250 boards: 2.5%).

All figures are measured on our own cards, before the dev fee, 2 January 2027, under HiveOS. RX 6000: core 1600 MHz, memory 1000 MHz. PRO VII: core 1250 MHz; beside z0 or Quantus it runs at its power limit.

**0.9.13:** Pairs with Mercatura earn more on RX 6000 cards (NOID + Mercatura 15%, z0 + Mercatura 8% on the RX 6900 XT), z0 beside Tenrai is 6 to 8% faster, and Mercatura is 2.7 times as fast on the Radeon PRO VII.

**Pairs on RX 6000 cards under HiveOS and Linux**

| Cards | Pair | 0.9.12 | 0.9.13 | Combined |
|---|---|---|---|---|
| 6 x RX 6900 XT | NOID + Mercatura | 72.2 MH/s + 27.4 kH/s | 62.5 MH/s + 43.6 kH/s | **+15%** |
| 6 x RX 6900 XT | z0 or Quantus + Mercatura | 1039 MH/s + 28.2 kH/s | 956 MH/s + 36.2 kH/s | **+8%** |
| 6 x RX 6900 XT | z0 or Quantus + Tenrai, share 50 | 738 + 21.7 MH/s | 781 + 21.5 MH/s | **+1.3%** |
| 8 x RX 6700 XT | z0 or Quantus + Tenrai, share 50 | 456 + 15.0 MH/s | 491 + 14.7 MH/s | **+2.5%** |

"Combined" adds what each coin reaches as a part of its speed on its own. The z0 / Quantus rows were measured on Quantus; z0 uses the same code.

- z0 beside Tenrai: **+6%** on the RX 6900 XT and **+8%** on the RX 6700 XT, for 1 to 2% less Tenrai.
- NOID + Tenrai and HTN + Mercatura: about 2% more combined on the RX 6900 XT.

**Radeon PRO VII under HiveOS and Linux**

| Coin | 0.9.12 | 0.9.13 | |
|---|---|---|---|
| Mercatura | 2.0 kH/s | 5.4 kH/s | **2.7 times** |
| HTN | 41.0 MH/s | 42.5 MH/s | **+3.5%** |

On this card Mercatura is best mined on its own: beside another coin it brings nothing extra.

**Good to know**
- Nothing to set: the miner picks the new settings by itself.
- If a rig of RX 6900 XT cards becomes unstable with z0, Quantus or NOID + Mercatura on this version, please tell us on Discord. 0.9.12 stays available.
- Coins on their own on RX 6000 cards, and everything on Windows: same speed as 0.9.12. If that is all you mine, there is no need to update.
- BC-250 boards: not tested with this version.
- NEB and QBQ: no changes.
- Dev fee: 1% on every coin, as before (Mercatura on BC-250 boards: 2.5%).

All figures are measured on our own cards, before the dev fee, 31 December 2026. RX 6000: core 1600 MHz, memory 1000 MHz. PRO VII: core 1250 MHz.

**0.9.12:** HTN and PEPEPOW are about a third faster on RX 6000 cards and about 70% faster on BC-250 boards, Mercatura is 27% faster there. z0 and NOID now work on BC-250 boards. Tenrai is 15% faster on the RX 6700 XT and 20% on the Radeon PRO VII, and can use backup pools, and z0 + Tenrai is 6.5% faster overall at `-share 40`.

**HTN and PEPEPOW: a third faster on RX 6000, 70% faster on BC-250**

| Cards | Coin | Before | 0.9.12 | |
|---|---|---|---|---|
| 8 x RX 6700 XT | HTN | 221 MH/s | 298 MH/s | **+35%** |
| 8 x RX 6700 XT | PEPEPOW | 224 MH/s | 299 MH/s | **+34%** |
| 6 x RX 6900 XT | HTN | 337 MH/s | 453 MH/s | **+34%** |
| 6 x RX 6900 XT | PEPEPOW | 344 MH/s | 459 MH/s | **+34%** |
| 8 x RX 6800 XT + 2 x RX 6900 XT | HTN | 519 MH/s | 699 MH/s | **+35%** |
| 8 x RX 6800 XT + 2 x RX 6900 XT | PEPEPOW | 531 MH/s | 707 MH/s | **+33%** |
| RX 6700 XT on Windows | HTN | 44.2 MH/s | 59.3 MH/s | **+34%** |
| RX 6700 XT on Windows | PEPEPOW | 45.1 MH/s | 59.3 MH/s | **+31%** |
| BC-250 board | HTN | 14.3 MH/s | 24.2 MH/s | **+69%** |
| BC-250 board | PEPEPOW | 14.3 MH/s | 24.5 MH/s | **+71%** |
| BC-250 board | Mercatura | 3.0 kH/s | 3.8 kH/s | **+27%** |
| Radeon PRO VII | HTN | 36.9 MH/s | 40.9 MH/s | **+11%** |
| Radeon PRO VII | PEPEPOW | 37.0 MH/s | 41.1 MH/s | **+11%** |

"Before" is 0.9.11, on Windows 0.9.10 (there was no 0.9.11 for Windows).

- HTN beside Mercatura (6 x RX 6900 XT): HTN 265 -> 329 MH/s (+24%), Mercatura unchanged within 1%.
- BC-250: the chip draws about 78 W on HTN and our board reached 85 C, where its governor lowers the clock. Good cooling keeps the full rate.
- RX 6000 on HiveOS: power rises by about 8 to 10%, so hashes per watt are up by about a fifth.

**BC-250 boards: z0 and NOID now work**
- Mercatura and Tenrai now find the board by themselves; before, `RUSTICL_ENABLE=radeonsi` had to be set by hand.
- z0: about 40 MH/s at 70 W. NOID: about 6.0 MH/s at 71 W.
- Earlier versions gave wrong results on these two coins there. Nothing to set.

**Backup pools for Tenrai**
- Give a list, best pool first: `-o pool1:port,pool2:port` (beside another coin: `-o2`). On HiveOS: the Pool URL box, or `TRAI_POOL=` beside another coin.
- The miner moves to the next pool when the current one sends no work, also when the connection stays open, and goes back to the first pool once that one has work again.

**Tenrai on the RX 6700 XT under HiveOS and Linux: 15% faster**
- Tenrai alone: 2.42 -> 2.79 MH/s per card (**+15%**, 8 cards). About a third of that is a loss in 0.9.11 that is now fixed; the rest is new speed.
- Beside z0 or Quantus at share 50 (the default): z0 432 -> 456 MH/s on 8 cards (about **+5%**), Tenrai as before.

**Tenrai on the Radeon PRO VII: 20% faster**
- Tenrai alone: 2.58 -> 3.10 MH/s. 0.9.11 was slower than it should have been on this card.

**Tenrai on the RX 6700 XT under Windows: faster**
- Tenrai alone: 2.71 -> 2.80 MH/s (**+3.4%**).
- Beside z0 or Quantus at share 50 (the default): Tenrai 2.38 -> 2.58 MH/s, the other coin about 87 MH/s as before, about **+5%** combined.

**z0 + Tenrai below share 50** (6 x RX 6900 XT)

| Share | | 0.9.11 | 0.9.12 | Combined |
|---|---|---|---|---|
| 40 | z0 | 940 MH/s | 898 MH/s | |
| 40 | Tenrai | 15.0 MH/s | 17.5 MH/s | **+6.5%** |

"Combined" adds what each coin reaches as a part of its speed on its own.

**z0 / Quantus: the displayed speed is now right on pools that send new work often**
- Up to 0.9.11 the miner showed too low a speed there. On pool.z0.network, z0 beside Tenrai showed about 660 MH/s where the cards did about 750 (6 x RX 6900 XT).
- This corrects the reading only. You were already paid for those hashes, so your earnings do not change.

**Good to know**
- Share 50 (the default), Tenrai on its own and z0 on its own: same real speed as 0.9.11, except on the RX 6700 XT and the Radeon PRO VII (above). If you mine only these at 50 with one pool on other cards, there is no need to update.
- Share 45 and some values above 60 also give Tenrai more than before, and z0 a little less.
- NEB and QBQ: no changes. Mercatura and NOID: no changes on cards other than the BC-250.
- The Windows package is part of this release again. It covers 0.9.11 and 0.9.12 (the last one was 0.9.10).
- Dev fee: 1% on every coin, as before (Mercatura on BC-250 boards: 2.5%).

All figures are measured on our own cards, before the dev fee, 30 and 31 December 2026. RX 6000 on HiveOS: core 1600 MHz, memory 1000 MHz. PRO VII: core 1250 MHz. Windows card and BC-250: default clocks.

**0.9.11:** Tenrai is about 5% faster on RX 6800 / 6900 cards on its own, and about 7% faster beside z0, with z0 a little faster too.

**Faster on RX 6800 / 6900 cards**

| Rig | Mining | 0.9.10 | 0.9.11 | Gain |
|---|---|---|---|---|
| 6 x RX 6900 XT | Tenrai on its own | 21.44 MH/s (3.57 per card) | 22.48 MH/s (3.75 per card) | **+4.9%** |
| 8 x RX 6800 XT + 2 x RX 6900 XT | z0 + Tenrai, share 50 | 1,111 MH/s z0 + 32.5 MH/s Tenrai | 1,129 MH/s z0 + 34.8 MH/s Tenrai | Tenrai **+7.0%**, z0 **+1.6%** |

Per card in the z0 + Tenrai pair, Tenrai went from 3.23 to 3.44 MH/s on the RX 6800 XT and from 3.34 to 3.63 MH/s on the RX 6900 XT.

**Good to know**
- The gains apply to Tenrai on its own and to z0 + Tenrai at `-share 50` (the default) or higher. Below 50 the speeds are the same as in 0.9.10.
- Other cards, including the RX 6700 XT and the Radeon VII family: no speed change expected, and 0.9.11 was not measured on them.
- z0 / Quantus on its own: unchanged (1,460 MH/s on 6 x RX 6900 XT). HTN, Mercatura, NEB, NOID, PEPEW and QBQ: no changes.
- Windows: 0.9.11 had no Windows package; its gains are in the 0.9.12 Windows package.
- Dev fee: 1% on every coin, as before (Mercatura on BC-250 boards: 2.5%).

All figures: our HiveOS rigs, core 1600 MHz, memory 1000 MHz, before the dev fee, both versions measured on the same rig on 30 December 2026.

**0.9.10:** z0 / Quantus about 2% faster on RX 6800 / 6900 cards, on its own and beside QBQ, and now within 1% of
SRBMiner-Multi 4.0.0 at half the dev fee. The Windows package is back.

**Faster (6 x RX 6900 XT)**

| Mining | 0.9.9 | 0.9.10 | Gain |
|---|---|---|---|
| z0 / Quantus on its own | 1,436 MH/s (239.3 per card) | 1,461 MH/s (243.6 per card) | **+1.8%** |
| z0 + QBQ | 1,101 MH/s z0 + 344.6 MH/s QBQ | 1,122 MH/s z0 + 344.6 MH/s QBQ | z0 **+2.0%** |
| z0 + Tenrai, share 50 | 659 MH/s z0 + 20.0 MH/s Tenrai | 667 MH/s z0 + 20.0 MH/s Tenrai | about the same |

**z0 / Quantus against SRBMiner-Multi 4.0.0 (same rig, same settings, same day)**

| | FKFC Miner 0.9.10 | SRBMiner-Multi 4.0.0 |
|---|---|---|
| Speed shown by the miner | 1,461 MH/s | 1,472 MH/s |
| Speed by shares counted at the pool | 1,458 MH/s (two 5-minute runs: 1,467 and 1,449) | 1,465 MH/s (three 5-minute runs: 1,457, 1,479 and 1,459) |
| Dev fee | 1% | 2% |
| Shown speed after the dev fee | 1,447 MH/s | 1,442 MH/s |
| Power at the cards | 624 W (104 W per card) | 620 W (103 W per card) |

The two miners are within 1% of each other before fees. A 5-minute share count moves by about half a percent from run to run, so by counted shares they are level within that margin.

**Fixed**
- z0 / Quantus: a found share could be lost when it arrived within a fraction of a second of another one. Rare on normal pools.

**Windows**
- The Windows package is part of this release again (`fkfc-miner-0.9.10-windows-x64.zip`). It carries everything from 0.9.9 and 0.9.10.
- RX 6700 XT on Windows, z0 / Quantus on its own: 182.5 MH/s with 0.9.8, 194.5 MH/s with 0.9.10 (**+6.5%**, same card, same day; this covers the 0.9.9 and 0.9.10 gains together).

**Good to know**
- The z0 / Quantus gain is for RX 6800 / 6900 class cards. The RX 6700 XT gains about 2% on z0 / Quantus alone.
- HTN, Mercatura, NEB, NOID, PEPEW, QBQ alone and Tenrai alone: speeds unchanged.
- Dev fee: 1% on every coin, as before (Mercatura on BC-250 boards: 2.5%).

All figures: our HiveOS rig, 6 x RX 6900 XT, core 1600 MHz, memory 1000 MHz, before the dev fee unless the row says otherwise, everything measured on the same rig on 27 December 2026. The pair figures are from short runs that include the start-up, so they read lower than a long run; the comparison between the versions holds.

**0.9.9:** z0 / Quantus about 5% faster on RX 6800 / 6900 cards, Mercatura about 9% faster and NOID about 14% faster on the
RX 6900 XT.

**Faster (6 x RX 6900 XT, each coin mined on its own)**

| Mining | 0.9.8 | 0.9.9 | Gain |
|---|---|---|---|
| z0 / Quantus | 1,364 MH/s (227.4 per card) | 1,431 MH/s (238.5 per card) | **+4.9%** |
| Mercatura | 45.9 kH/s | 50.2 kH/s | **+9%** |
| NOID | 65.9 MH/s | 75.0 MH/s | **+14%** |

**Pairs (6 x RX 6900 XT)**

| Pair | 0.9.8 | 0.9.9 | Gain |
|---|---|---|---|
| z0 + QBQ | 1,073 MH/s z0 + 344.6 MH/s QBQ | 1,097 MH/s z0 + 344.6 MH/s QBQ | z0 **+2.2%** |
| z0 + Tenrai, share 50 | 664 MH/s z0 + 20.0 MH/s Tenrai | 657 MH/s z0 + 20.0 MH/s Tenrai | unchanged |

All figures: our HiveOS rig, core 1600 MHz, memory 1000 MHz, before the 1% dev fee, both versions measured on the same rig on 26 December 2026. The NOID and pair figures are from short runs that include the start-up, so they read lower than a long run; the comparison between the versions holds.

**Changed**
- z0 + Mercatura and Quantus + Mercatura: z0 / Quantus now comes first by default and Mercatura uses the rest of the card. To put Mercatura first, add `FOCUS=mca` to the HiveOS Extra config, or use `-share` above 50 with the `fkfc` command: on an RX 6900 XT about 13% more Mercatura for about 5% less of the other coin.

**Good to know**
- The z0 / Quantus gain is for RX 6800 / 6900 class cards. The RX 6700 XT gains about 2% on z0 / Quantus alone.
- The Mercatura gain is for 16 GB RX 6000 cards mining Mercatura on its own on Linux and HiveOS.
- NOID is also faster on the RX 6700 XT and the Radeon VII family; those cards were not re-measured on this version.
- HTN, NEB, PEPEW, QBQ alone and Tenrai alone: speeds unchanged.
- Windows: 0.9.9 had no Windows package; its gains are in the 0.9.10 Windows package.
- Dev fee: 1% on every coin, as before (Mercatura on BC-250 boards: 2.5%).

**0.9.8:** NOID about 30% faster on RX 6000 cards, NOID + QBQ up to 1.80x, and z0 faster on its own and in every pair,
most of all beside Tenrai.

**Faster**

| Card | Mining | 0.9.7 | 0.9.8 | Gain |
|---|---|---|---|---|
| RX 6900 XT | NOID | 10.85 MH/s | 14.05 MH/s | **+30%** |
| RX 6700 XT | NOID | 5.3 MH/s | 6.9 MH/s | **+30%** |
| Radeon PRO VII | NOID | 6.2 MH/s | 6.67 MH/s | **+7%** |
| Radeon PRO VII | z0 / Quantus | 177 MH/s | 187 MH/s | **+5.7%** |
| RX 6900 XT | z0 / Quantus | 222.3 MH/s | 227.1 MH/s | **+2.2%** |
| RX 6700 XT (Windows, stock) | z0 / Quantus | 178 MH/s | 181 MH/s | **+1.7%** |

Per card, each coin mined on its own.

**Pairs**

| Cards | Pair | 0.9.7 | 0.9.8 | Gain |
|---|---|---|---|---|
| 6 x RX 6900 XT | z0 + Tenrai, share 50 | 659 MH/s z0 + 20.1 MH/s Tenrai | 715 MH/s z0 + 19.9 MH/s Tenrai | z0 **+8%** |
| 8 x RX 6700 XT + PRO VII | z0 + Tenrai, share 50 | 447 MH/s z0 + 17.2 MH/s Tenrai | 510 MH/s z0 + 16.3 MH/s Tenrai | z0 **+14%** (Tenrai -5%) |
| 6 x RX 6900 XT | z0 + QBQ | 1,120 MH/s z0 + 345 MH/s QBQ | 1,150 MH/s z0 + 345 MH/s QBQ | z0 **+2.5%** |
| Radeon PRO VII | z0 + QBQ | 120.7 MH/s z0 + 31.4 MH/s QBQ | 136.4 MH/s z0 + 33.3 MH/s QBQ | z0 **+13%**, QBQ **+6%** |

**NOID + QBQ (experimental, Linux and HiveOS), per card**

| Card | 0.9.7 | 0.9.8 | Each coin on its own (0.9.8) | Combined |
|---|---|---|---|---|
| RX 6900 XT | 6.21 MH/s NOID + 55.1 MH/s QBQ (1.53x) | 11.2 MH/s NOID + 57.6 MH/s QBQ | 14.05 / 57.7 MH/s | **1.80x** |
| RX 6700 XT | 2.74 MH/s NOID + 42.6 MH/s QBQ (1.47x) | 5.08 MH/s NOID + 42.6 MH/s QBQ | 6.9 / 45.7 MH/s | **1.67x** |

Combined = the share of each coin's own speed that you keep, added together (1.00x = one coin at full speed). On the RX 6900 XT QBQ now runs at its full speed beside NOID.

All figures: our HiveOS rigs, core 1600 MHz, memory 1000 MHz (PRO VII: 1250 / 801), before the 1% dev fee, 24 December 2026. z0 on the RX 6900 XT and the RX 6900 XT pairs: both versions measured on the same rig on the same day.

**More reliable (HiveOS)**
- If a card drops off the PCI bus, z0 keeps mining on the other cards. In 0.9.7 it could stop on all of them.
- If a card hangs and a miner gets stuck on it, the next start clears it and mining carries on with the remaining cards. Before, the miner could refuse to start again until the rig was rebooted.

**Good to know**
- The NOID gains switch on by themselves on RX 6000 cards and the Radeon VII family. Other cards mine NOID as before.
- NOID + QBQ draws about 156 W per RX 6900 XT (0.9.7: about 153 W). `-eco` was not re-measured. NOID + Tenrai keeps its settings: 4.48 MH/s NOID + 2.86 MH/s Tenrai per RX 6900 XT at share 50.
- The Radeon VII and Instinct MI50 use the same chip family as the PRO VII and should gain too, but we have not tested them.
- HTN, Mercatura, NEB, PEPEW, QBQ alone and Tenrai alone: speeds unchanged.
- NOID and its pairs are Linux and HiveOS only, as before.
- Every share is still checked on the CPU before it is sent. Dev fee: 1% on every coin, as before (Mercatura on BC-250 boards: 2.5%).

**0.9.7:** Tenrai about 30% faster on the Radeon PRO VII, small gains for z0, Quantus, PEPEW and Tenrai on RX 6000 cards,
and two new pairs: NOID + QBQ and NOID + Tenrai (Linux and HiveOS). Our rigs, HiveOS, core 1600 MHz, memory 1000 MHz
(PRO VII: 1250 / 801):

| Card | Mining | 0.9.6 | 0.9.7 | Gain |
|---|---|---|---|---|
| Radeon PRO VII | Tenrai | 2.36 MH/s | 3.08 MH/s | **+30%** |
| RX 6700 XT | Tenrai | 2.49 MH/s | 2.54 MH/s | **+2%** |
| RX 6900 XT | PEPEW | 56.97 MH/s | 58.04 MH/s | **+1.9%** |
| RX 6700 XT | z0 / Quantus | 102 MH/s | 103.5 MH/s | **+1.5%** |
| RX 6900 XT | z0 / Quantus | 209.6 MH/s | 211.5 MH/s | **+0.9%** |

**New pairs, per card**

| Card | Pair | Together | Each coin on its own | Combined |
|---|---|---|---|---|
| RX 6900 XT | NOID + QBQ | 6.21 MH/s NOID + 55.1 MH/s QBQ, ~153 W | 10.85 / 57.7 MH/s | **1.53x** |
| RX 6900 XT | NOID + QBQ, `-eco` | 9.06 MH/s NOID + 28.5 MH/s QBQ, ~136 W | 10.85 / 57.7 MH/s | **1.33x** |
| RX 6700 XT | NOID + QBQ | 2.74 MH/s NOID + 42.6 MH/s QBQ, ~106 W | 5.3 / 45.7 MH/s | **1.47x** |
| RX 6900 XT | NOID + Tenrai, share 50 | 4.31 MH/s NOID + 2.91 MH/s Tenrai | 10.85 / 3.57 MH/s | **1.21x** |

Combined = the share of each coin's own speed that you keep, added together (1.00x = one coin at full speed).

**0.9.6:** z0 and Quantus faster on Radeon RX 6000 cards, and one failed card no longer stops the others (z0, Quantus,
QBQ, HTN, Mercatura; Tenrai already worked this way). Our rigs, HiveOS, core 1600 MHz, memory 1000 MHz:

| Cards | Mining | 0.9.5 | 0.9.6 | z0 |
|---|---|---|---|---|
| 6 x RX 6900 XT | z0 | 1,259 MH/s | 1,306 MH/s | **+3.8%** |
| 8 x RX 6700 XT | z0 | 820 MH/s | 851 MH/s | **+3.8%** |
| 6 x RX 6900 XT | z0 + QBQ | 1,024 MH/s z0 + 345 MH/s QBQ | 1,065 MH/s z0 + 345 MH/s QBQ | **+4%** |
| 6 x RX 6900 XT | z0 + QBQ, `-eco` | 1,051 MH/s z0 + 317 MH/s QBQ | 1,138 MH/s z0 + 318 MH/s QBQ | **+8%** |
| 6 x RX 6900 XT | z0 + Tenrai, share 40 | 809 MH/s z0 + 15.6 MH/s Tenrai | 818 MH/s z0 + 16.0 MH/s Tenrai | **+1%** (Tenrai +2.5%) |

**Compared with Suprminer 1.9.111 (one RX 6900 XT each)**

| Coin | FKFC 0.9.6 | Suprminer 1.9.111 | FKFC |
|---|---|---|---|
| Quantus | **218.3 MH/s** | 101.1 MH/s | **2.16x** |
| Mercatura (MCA) | **7.45 kH/s** | 4.04 kH/s | **+84%** |
| Tenrai (TRAI) | **3.57 MH/s** | 3.36 MH/s | **+6%** |

Both miners ran at the same time on the same rig, then swapped cards: HiveOS, core 1600 MHz, memory 1000 MHz, default
settings, Suprminer's standard AMD (OpenCL) package, about 3.5 minutes per run, 2026-12-22. Speeds are those each miner
displays, before fees (FKFC 1%; Suprminer advertises 0%).

**0.9.5:** new coin QUBIQOIN (QBQ), on its own or together with z0 or Quantus on the same cards. One command (`fkfc`)
for every coin and pair. Other coins unchanged.

**QUBIQOIN (QBQ)**

| card | QBQ on its own | QBQ + z0 on the same cards |
|---|---|---|
| 6 x RX 6900 XT (HiveOS, core 1600 MHz, memory 1000 MHz) | 346 MH/s | 345 MH/s QBQ + 1,065 MH/s z0 |
| 6 x RX 6900 XT, with `-eco` | | 318 MH/s QBQ + 1,138 MH/s z0 |
| RX 6700 XT, stock (Windows) | 45.8 MH/s, ~171 W | |

The same six cards mine 1,306 MH/s z0 on their own: together they keep almost all of QBQ and about 80% of z0. QBQ
speed follows the memory clock; `-eco` gives up a little QBQ for more z0 and is easier on memory temperatures.

**0.9.3:** z0 / Quantus much faster when mined together with Tenrai or Mercatura; 10 x RX 6800 XT / 6900 XT (HiveOS, core 1600 MHz) at `TRAI_SHARE=50`: 32.5 MH/s Tenrai + 979 MH/s z0 (0.9.2: 33.0 + 555). Single-coin speeds unchanged.

**0.9.2:** new coin z0 (QPoW): RX 6900 XT about 200 MH/s (HiveOS, core 1600 MHz). New (experimental): Tenrai + z0 or Tenrai + Quantus on the same cards; 6 x RX 6900 XT (HiveOS, core 1600 MHz) at `TRAI_SHARE=40`: 16.2 MH/s Tenrai + 716 MH/s z0 (Tenrai alone 21.3 MH/s). Tenrai starts mining sooner after a restart; other coins unchanged.

**0.9.1:** Tenrai (TRAI) faster: RX 6900 XT 3.29 -> 3.51 MH/s (+6.7%, HiveOS, core 1600 MHz), RX 6700 XT 2.15 -> 2.49 MH/s (+16%, HiveOS, core 1600 MHz) and 2.48 -> 2.71 MH/s (+9%, Windows, stock clocks), Radeon VII / PRO VII / MI50 2.20 -> 2.48 MH/s (+13%, MI50 at a 130 W power limit), AMD BC-250 1.8 -> 2.1 MH/s (+17%). HTN, MCA, PEPEW, QTC, NEB and NOID unchanged.

**0.9.0:** new coin Tenrai (TRAI), see the table below. Quantus faster: RX 6700 XT 166 -> 172 MH/s (+3.8%, Windows), Radeon VII / PRO VII / MI50 about +6%. AMD BC-250 boards mine TRAI. HiveOS: a restart waits for the previous miner to let go of the cards. HTN, MCA, PEPEW, NEB and NOID unchanged.

**Tenrai (TRAI)**

| card | TRAI |
|---|---|
| RX 6900 XT (HiveOS, core 1600 MHz) | 3.51 MH/s |
| RX 6800 XT / 6900 XT, 10-card rig (HiveOS, core 1600 MHz) | 35.1 MH/s |
| RX 6700 XT, stock clocks (Windows) | 2.71 MH/s |
| RX 6700 XT (HiveOS, core 1600 MHz) | 2.49 MH/s |
| Radeon VII / PRO VII / MI50 (MI50 on HiveOS, 130 W power limit) | 2.48 MH/s |
| AMD BC-250 | 2.1 MH/s while the board is cool; less once the chip reaches 85 C and slows down |

Blocks you find show "FKFC-Miner" as the miner tag in the Tenrai explorer; `-tag text` sets your own (up to 20 characters).

**0.8.8:** Quantus (QTC) faster: RX 6900 XT about 175 -> 203 MH/s per card (+16%, HiveOS), RX 6700 XT 144 -> 165 MH/s (+15%, Windows); quicker job switching; Windows Quantus + MCA in one miner: Quantus +46%. HiveOS: a stuck screen window can no longer stall a miner. HTN, MCA, PEPEW, NEB and NOID unchanged.

**0.8.7:** HTN + MCA dual mining: HTN +7% (RX 6700 XT rig, MCA +3%) to +13% (RX 6900 XT rig, MCA -5%). MCA beside Quantus +14% (HiveOS); Windows MCA alone +2.4%; Radeon VII / MI50 MCA 0.9 -> 2.5-2.7 kH/s. Quantus +2-3% on RX 6000. NEB + MCA on 16 GB cards fixed. HTN switches to new jobs faster on pools that reject late shares.

**0.8.6 (please update if you mine MCA):** fixes MCA cards repeating work they had already done each time the pool re-sent the job or changed the share difficulty (on our dual-mining rig 0.8.5 delivered about a third of its MCA work as new work; 0.8.6 all of it). A share is never sent twice. MCA mined alone is about 9% faster on RX 6900 XT and RX 6700 XT (Linux and HiveOS).

**0.8.5:** MCA boost: on 16 GB cards Mercatura is about 15% faster (RX 6900 XT 6.71 -> 7.75 kH/s), automatic when MCA mines alone on Linux and HiveOS (`-nomcaboost` / `MCA_BOOST=0` turns it off). NEB about 1.5% faster on RX 6000.

**0.8.4a:** fixes Mercatura (MCA) shares rejected on public pools; mining MCA on a pool needs this version.

**0.8.4, MCA on RX 6000 (Linux and HiveOS):** HTN + MCA on a 10-card RX 6800 XT / 6900 XT rig: MCA about 28% faster
(26.1 -> 33.6 kH/s) with HTN about 4% lower. NEB + MCA on RX 6700 XT: MCA about 5% faster, NEB about 2% lower. MCA on
its own on RX 6800 XT: about 8% faster. Cards held at a power limit gain less. It draws a little more power (about 3%
on the 10-card rig). The MCA figures in the tables are from before 0.8.4.

**0.8.3, HTN on RX 6000:** about 15% faster on Windows (RX 6700 XT, stock: 38.2 -> 44.5 MH/s) and about 19% faster on
Linux (RX 6700 XT); RX 6800 XT / 6900 XT on Linux about 22% faster and about 17% more MH per joule. It uses about
0.5 GB more video memory per RX 6000 card. Other cards mine HTN as in 0.8.2b.

**Quantus and NOID (experimental)**

| card | QTC | NOID |
|---|---|---|
| RX 6800 XT (Linux) | about 143 MH/s | about 9.1 MH/s |
| RX 6700 XT, stock (Windows) | about 128 MH/s | |
| Radeon VII / PRO VII (Linux) | | about 4 MH/s |

RX 6000 cards get an extra-fast Quantus mode automatically; other cards use the standard one.

**Two coins on the same cards** (HiveOS, experimental; undervolted here = core 1600 MHz at 725-775 mV)

| card | HTN + MCA | PEPEW + MCA | NEB + MCA |
|---|---|---|---|
| RX 6900 XT, undervolted | 36.0 MH/s + 2.59 kH/s, ~126 W | | |
| RX 6800 XT, undervolted | 33.0 MH/s + 2.41 kH/s, ~111 W | | 300-345 MH/s + 3.3 kH/s, ~130 W, easy model (*) |
| RX 6700 XT, undervolted | 16.3 MH/s + 2.2 kH/s, ~80 W | 16.7 MH/s + 2.2 kH/s | 45-115 MH/s + 3.3-3.45 kH/s, ~88 W (*) |
| Radeon PRO VII, undervolted (120 W cap) | 21.0 MH/s + 1.8 kH/s, ~115 W | | |
| RX 6700 XT, undervolted, `FOCUS=mca` (e) | 3.2 MH/s + 3.2 kH/s | | |
| 10-card rig (8x RX 6800 XT, 2x RX 6900 XT), undervolted | 336 MH/s + 24.5 kH/s at ~1,140 W (GPUs) | | |

NEB + MCA needs video memory for both coins: 16 GB cards keep much more of their NEB speed than 12 GB cards.

`FOCUS=mca` puts MCA first in the two-coin mode. It does not pay on Radeon VII / PRO VII / MI50 cards (4.1 MH/s +
2.2 kH/s in place of 21.3 MH/s + 1.8 kH/s). On BC-250 boards mine one coin per board: a board that mines both loses
most of each (3.5 MH/s + 2.4 kH/s).

<details>
<summary>BC-250 test board</summary>

| | |
|---|---|
| Board | AMD BC-250, 16 GB shared memory, 512 MB set as dedicated video memory in the BIOS |
| Compute units | 40 unlocked, with a patched `amdgpu` kernel module |
| GPU clock | 500 to 1200 MHz, set by `cyan-skillfish-governor-smu` (maximum 1200 MHz) |
| System | Fedora 43, kernel 6.19, Mesa 25.3.6 (rusticl OpenCL on radeonsi) |
| Kernel options | `ttm.pages_limit=3670016 ttm.page_pool_size=3670016` (lets the GPU use 14 GiB of the shared memory; MCA needs it) |
| Environment | `RUSTICL_ENABLE=radeonsi RUSTICL_FEATURES=fp64` |

A board with fewer compute units or a lower clock is slower in proportion. MCA uses about 9.4 GiB of memory on a 16 GB
board.
</details>

## Dev fee

1% on every coin (MCA on BC-250 boards: 2.5%). The miner keeps a second connection to your pool for the developer and
gives it that share of the work all the time. It will not start without that connection, and every dev fee message in
the log starts with `devfee:`.

## Community

Questions, help and news: join the [FKFC Discord](https://discord.gg/ShtDCPuHDX) or use the
[Discussions](https://github.com/hempy420/fkfc-miner-releases/discussions) here.

**Found a problem?** Open an [issue](https://github.com/hempy420/fkfc-miner-releases/issues). It helps to include your
card, the AMD driver version, your system (HiveOS, Linux or Windows) and the whole output of `fkfc` from the start to
the stop.

## Licence

Free to use: you may run the unmodified miner. Copying, modifying, decompiling or redistributing it needs the
owner's written consent. See [LICENSE](LICENSE) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
