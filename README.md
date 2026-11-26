<!-- One readme for GitHub and the packages. DevTools --render-readme writes the algorithm table below and, from this
file, package/windows/readme.txt and package/linux/readme.txt (shipped next to the executable). Markers, each on its
own line: github-only ... /github-only (GitHub only), windows-only ... /windows-only and the same for linux (GitHub
and that package), a comment starting "package-only" (every package, hidden on GitHub) or "package-only windows" /
"package-only linux" (one package). Edit this file, then run it; a test fails while they are out of step.
tools/README.md, DevTools "r", has the details. -->
<!-- github-only -->
<p align="center">
  <img src="images/amazingminer-logo.svg" alt="Amazing Miner" width="128" height="128">
</p>

<h1 align="center">Amazing Miner</h1>

<h3 align="center">Next-generation mining software for NVIDIA and AMD GPUs</h3>

<p align="center">
  Top performance, set up in your browser in one minute.<br>
  <i>Why settle for anything less than Amazing?</i>
</p>

<!-- BEGIN GENERATED coins: DevTools --render-readme, from config/algorithms.json, config/coins.json and config/devfee-targets.json. Do not edit. -->

<p align="center">
  Abelian&nbsp;· Conflux&nbsp;· Decred&nbsp;· Epic&nbsp;Cash&nbsp;· Ergo&nbsp;· Ethereum&nbsp;Classic&nbsp;· EthereumPoW&nbsp;· Firo&nbsp;· Kaspa&nbsp;· Neoxa&nbsp;· Neurai&nbsp;· Neural&nbsp;Engine&nbsp;Byte&nbsp;· Nexa&nbsp;· OctaSpace&nbsp;· Parano1d&nbsp;· Pearl&nbsp;· Proxima&nbsp;· Quai&nbsp;· Quantus&nbsp;· QuarkChain&nbsp;· Qubitcoin&nbsp;· Ravencoin&nbsp;· Tari&nbsp;· XELIS&nbsp;· Zano
</p>

<p align="center">
  <sub>25 coins · 20 algorithms · no dev fee on 9 of them</sub>
</p>

<!-- END GENERATED coins -->

<p align="center">
  <a href="https://github.com/intellibreeze/AmazingMiner/releases/latest"><b>Download the latest release</b></a>
  ·
  <a href="#mine-from-your-browser">Web interface</a>
  ·
  <a href="#why-amazing-miner">Why Amazing Miner</a>
  ·
  <a href="#supported-algorithms">Algorithms</a>
  ·
  <a href="#supported-gpus">GPUs</a>
  ·
  <a href="#driver-requirements">Drivers</a>
  ·
  <a href="#usage">Usage</a>
  <!-- · <a href="#hiveos">HiveOS</a> -->
</p>

---
<!-- /github-only -->
<!-- package-only windows
# Amazing Miner for Windows
-->
<!-- package-only linux
# Amazing Miner for Linux
-->
<!-- package-only
The newest release and this readme: https://github.com/intellibreeze/AmazingMiner
-->

## Mine from your browser

No batch files to edit, no options to look up. Start `amazingminer` (on Windows, double-click it) and its web page
opens in your browser. Three steps later you are mining. The page comes with the miner and needs no internet
connection and no account.

### 1. Pick your coin

Every coin Amazing Miner mines, with its logo and algorithm. Before you choose, each coin says whether your GPUs can
mine it: the miner has already checked every GPU's free memory, so you never pick a coin your card cannot run.

<!-- github-only -->
<p align="center">
  <img src="images/web-setup-coin.png" alt="Choosing the coin on the web page" width="800">
</p>
<!-- /github-only -->

### 2. Pick your pool

The pools for that coin are ready to choose, with their servers and backup servers filled in, or type in any other
pool. Enter your wallet: the page tells you what the pool expects. **Test connection** logs in to the pool and waits
for work before you start, so a wrong address or port shows up at once. The page also shows your settings as a command
line, ready to copy into a script or onto your next rig.

<!-- github-only -->
<p align="center">
  <img src="images/web-setup-pool.png" alt="Choosing the pool and wallet on the web page" width="800">
</p>
<!-- /github-only -->

### 3. Watch it mine

Hashrate, shares, power, efficiency and what you earn per day, at a glance, with charts of the last hour. Every GPU
with its hashrate, core, hotspot and memory temperatures, fan, clocks and power. Pause and resume mining with one
click, or switch to another coin or pool from the top bar, without restarting the miner.

<!-- github-only -->
<p align="center">
  <img src="images/web-overview.png" alt="The mining overview on the web page" width="800">
</p>
<!-- /github-only -->

The next start mines at once with the same settings. Check on a rig without a screen from your phone or another
computer on your network, and sign in with a password to control it from there too (see [Web page](#web-page)). Light
and dark theme included.
Prefer the command line? Every setting is an option too: see [Usage](#usage).

## Why Amazing Miner

### Pause and resume in a second

Want to play a game, or is power expensive this hour? Press **Pause**: the GPUs drop to idle power at once, while the
miner keeps everything ready, DAG and pool connection included. Press **Start** and it is mining
again in about a second: no DAG to build again, no reconnecting, no waiting.

### See what you earn, live

The revenue per day, in coins and in dollars, right next to the hashrate: in the console and on the web page, updated
every hour. No profit calculator needed to know if your rig pays.

### Tuned for speed on every GPU generation

Every algorithm is optimized and benchmarked against the leading miners on NVIDIA from GTX 10 to RTX 50 and on AMD from
RX 5000 to RX 9000, with GPU kernels tuned for each generation.

### One miner for every rig

NVIDIA and AMD GPUs mine side by side in one process, from the GTX 750 to the RTX 50-series and from the RX 400 to the
RX 9000-series, on Windows and Linux. One file and the GPU driver are all you need: no CUDA toolkit, no AMD SDK, no
runtime to install.

### Only good shares reach the pool

The CPU checks every result before it goes to the pool. An unstable overclock shows up as a hardware error on that GPU,
not as rejected shares and a lower payout.

### GPU tuning and monitoring built in

Power limit, core and memory clocks, voltage offset and fan, per GPU, set back when the miner exits. Watch hashrate,
temperatures (memory too), power, efficiency and clocks on the web page, with charts of the last hour.

### Pools that never stop you

Backup pools take over when the main pool fails, and the miner goes back to it once it works again. Retries are spaced
so pools do not ban your IP. TLS and QUIC pools are supported, and a SOCKS5 proxy (Tor, an SSH tunnel) when your
network needs one.

### No dev fee on many algorithms

Many algorithms have no dev fee at all, the others 1–2 %. See [Supported algorithms](#supported-algorithms).

### From the makers of Awesome Miner

Amazing Miner is made by IntelliBreeze, the team behind [Awesome Miner](https://www.awesomeminer.com), the mining farm
management and profit-switching software. Awesome Miner can start, monitor and profit-switch Amazing Miner for you.

<!-- package-only windows
## Files

| File | What it is |
|---|---|
| `amazingminer.exe` | The miner |
| `amazingminer-*.dll` | The GPU engines: CUDA for NVIDIA, OpenCL for AMD. Keep them next to the miner |
| `msquic.dll`, `MsQuic.txt` | The QUIC library for QPoW pools that use QUIC, and its license notice |
| `pools\mine-*.bat` | Start scripts for mining pools: open one in a text editor, set `WALLET`, then run it |
| `license.txt` | The license |
| `readme.txt` | This file |
-->
<!-- package-only linux
## Files

| File | What it is |
|---|---|
| `amazingminer` | The miner |
| `libamazingminer-*.so` | The GPU engines: CUDA for NVIDIA, OpenCL for AMD. Keep them next to the miner |
| `pools/mine-*.sh` | Start scripts for mining pools: open one in a text editor, set `WALLET`, then run it |
| `license.txt` | The license |
| `readme.txt` | This file |
-->
<!-- github-only -->
## Download

Download from the [Releases](https://github.com/intellibreeze/AmazingMiner/releases/latest) page:

| File | Platform |
|---|---|
| `AmazingMiner-<version>-windows-x64.zip` | Windows 10 / 11, 64-bit |
| `AmazingMiner-<version>-linux-x64.tar.xz` | Linux x64 (Ubuntu 22.04 or newer) |
| `SHA256SUMS.txt` | SHA-256 checksums of both archives |
<!-- HiveOS package, when published: | `amazingminer_custom-<version>.tar.gz` | Custom miner package for HiveOS, see [HiveOS](#hiveos) | (and "checksums of the archives" above) -->

The Windows executables and libraries are code-signed. To check a download against
`SHA256SUMS.txt`:

```powershell
# Windows (PowerShell)
Get-FileHash .\AmazingMiner-<version>-windows-x64.zip -Algorithm SHA256
```

```bash
# Linux
sha256sum -c SHA256SUMS.txt --ignore-missing
```

> **Antivirus:** many antivirus products flag every cryptocurrency miner as a "potentially unwanted application",
> whoever made it. If yours removes `amazingminer.exe`, add an exclusion for the Amazing Miner folder. Download
> Amazing Miner only from this page.
<!-- /github-only -->

## Supported algorithms

<!-- BEGIN GENERATED algorithms: DevTools --render-readme, from config/algorithms.json, config/coins.json and config/devfee-targets.json. Do not edit. -->

| Algorithm | `-a` name (aliases) | Coins | Dev fee |
|---|---|---|---|
| AbelHash | `abelian` (`abel`, `abelhash`, `abelethash`) | Abelian (ABEL) | 0 % |
| Autolykos2 | `autolykos2` (`erg`, `autolykos`, `ergo`) | Ergo (ERG) | 1 % |
| Blake3DCR | `blake3dcr` (`dcr`, `decred`, `blake3decred`) | Decred (DCR) | 0 % |
| Cuckaroo29 | `cuckaroo29` (`xtm`, `c29`, `cr29`) | Tari (XTM) | 1 % |
| Etchash | `etchash` (`etc`) | Ethereum Classic (ETC) | 1 % |
| Ethash | `ethash` (`ethw`, `octa`, `qkc`) | EthereumPoW (ETHW), OctaSpace (OCTA), QuarkChain (QKC) | 1 % |
| FiroPow | `firopow` (`firo`) | Firo (FIRO) | 0 % |
| KawPow | `kawpow` (`rvn`, `neox`, `quai`, `xna`) | Ravencoin (RVN), Neoxa (NEOX), Quai (QUAI), Neurai (XNA) | 1 % |
| kHeavyHash | `kheavyhash` (`kas`, `kaspa`) | Kaspa (KAS) | 1 % |
| NEBHash | `nebhash` (`neb`, `nebhashv2`, `neb2`) | Neural Engine Byte (NEB) | 0 % |
| NexaPow | `nexapow` (`nexa`) | Nexa (NEXA) | 1 % |
| Noid | `noid` (`poseidon2b`, `parano1d`) | Parano1d (NOID) | 0 % |
| Octopus | `octopus` (`cfx`) | Conflux (CFX) | 1 % |
| PearlHash | `pearl` (`prl`, `pearlhash`) | Pearl (PRL) | 2 % |
| ProgPowEpic | `progpowepic` (`epic`, `progpow`) | Epic Cash (EPIC) | 0 % |
| ProgPowZ | `progpowz` (`zano`) | Zano (ZANO) | 0 % |
| Proxima | `proxima` (`prox`, `txidblake2b`) | Proxima (PROX) | 0 % |
| QHash | `qhash` (`qtc`, `qubitcoin`) | Qubitcoin (QTC) | 0 % |
| QPoW | `qpow` (`quan`, `quantus`) | Quantus (QUAN) | 1 % |
| XelisHash v3 | `xelishashv3` (`xel`, `xelishash`, `xelisv3`, `xelis`) | XELIS (XEL) | 1 % |

<!-- END GENERATED algorithms -->

Every algorithm runs on every supported NVIDIA and AMD GPU that has enough free
memory. `amazingminer --list-algorithms` shows, for each of your GPUs, which algorithms fit in its free memory today.

## Supported GPUs

| Vendor | Architecture | Cards |
|---|---|---|
| NVIDIA | Blackwell | RTX 5000-series |
| NVIDIA | Ada Lovelace | RTX 4000-series |
| NVIDIA | Ampere | RTX 3000-series |
| NVIDIA | Turing | RTX 2000-series, GTX 1600-series |
| NVIDIA | Volta | TITAN V, Tesla V100 |
| NVIDIA | Pascal | GTX 1000-series |
<!-- | NVIDIA | Maxwell | GTX 750 / 750 Ti, GTX 900-series |-->
| AMD | RDNA 4 | RX 9000-series |
| AMD | RDNA 3 | RX 7000-series |
| AMD | RDNA 2 | RX 6000-series |
| AMD | RDNA 1 | RX 5000-series |
| AMD | Vega | RX Vega 56 / 64, Radeon VII |
<!-- | AMD | Polaris | RX 400-series, RX 500-series | -->

## Driver requirements

| GPUs | Minimum driver | Recommended |
|---|---|---|
| NVIDIA Turing and newer (GTX 16, RTX 20–50) | 580 or newer | The latest Game Ready or Studio driver |
| NVIDIA Maxwell, Pascal, Volta (GTX 750–1080 Ti, TITAN V) | 528.33 (Windows), 525.60 (Linux) | The latest driver of the R580 branch. R580 is the last branch that supports these GPUs |
| Mixed rigs with both groups above | 580 | Stay on the R580 branch: it supports both groups |
| AMD on Windows | AMD Software: Adrenalin Edition | The latest Adrenalin driver |
| AMD on Linux, Vega and newer | amdgpu with the ROCm OpenCL runtime (`rocm-opencl-runtime`, or `amdgpu-install --usecase=opencl`) | |
| AMD on Linux, Polaris | amdgpu with AMD's legacy OpenCL runtime (ROCm no longer supports Polaris) | |

If the NVIDIA driver is too old, Amazing Miner logs a warning naming the installed driver and leaves the NVIDIA GPUs
out. AMD GPUs in the same rig still mine.

### Operating systems

- Windows 10 or Windows 11, 64-bit
- Linux x64: Ubuntu 22.04 or newer. QUIC pools (QPoW only) also need the distribution's `libmsquic` package; stratum
  pools work without it.

## Usage

### Quick start

The easiest way: extract the archive and start `amazingminer` without options (on Windows, double-click
`amazingminer.exe`). It opens its web page in your browser, `http://localhost:4025/`, where you choose the coin, the
pool, your wallet and the GPUs, and start mining. It remembers your choice: the next start without options mines with
it at once (`amazingminer --setup` to change it). On Linux the browser is not opened: open the address the miner prints.

From the command line:

1. Download and extract the archive for your platform.
2. List your GPUs and which algorithms they can mine:

   ```
   amazingminer --list-algorithms
   ```

3. Start mining with your pool and wallet:

   ```
   amazingminer -a kawpow -o stratum+tcp://rvn.kryptex.network:7031 -u YOUR_WALLET.rig1
   ```

### Examples

```bash
# Ethereum Classic, with the API open to the local network
amazingminer -a etchash -o stratum+tcp://etc.2miners.com:1010 -u 0xWALLET.rig1 --api-bind 0.0.0.0:4025

# A main pool with a TLS connection and a failover pool
amazingminer -a etchash -o stratum+ssl://pool-a:443 -u WALLET.rig1 -o stratum+tcp://pool-b:4444 -u WALLET.rig1

# Ravencoin on the first and third GPU only
amazingminer -a kawpow -o stratum+tcp://rvn.2miners.com:6060 -u RWALLET.rig1 -d 0,2

# Ergo
amazingminer -a autolykos2 -o stratum+tcp://erg.2miners.com:8888 -u 9WALLET.rig1

# Conflux
amazingminer -a octopus -o stratum+tcp://cfx-eu1.nanopool.org:10500 -u cfx:WALLET.rig1

# Quantus on a stratum pool, and on a QUIC pool with its published certificate fingerprint
amazingminer -a qpow -o stratum+tcp://eu.lproute.com:5660 -u QUANWALLET.rig1
amazingminer -a qpow -o quic://POOL:PORT -u QUANWALLET.rig1 --tls-cert-sha256 POOL_CERT_SHA256

# Zano on an EthProxy pool
amazingminer -a progpowz -o stratum1+tcp://POOL:PORT -u ZANOWALLET.rig1

# XELIS
amazingminer -a xelishashv3 -o stratum+tcp://xel.kryptex.network:7019 -u WALLET.rig1

# Kaspa, with a fixed pool difficulty in the password
amazingminer -a kheavyhash -o stratum+tcp://kas.kryptex.network:7011 -u WALLET.rig1 -p d=512

# Firo
amazingminer -a firopow -o stratum+tcp://pool.woolypooly.com:3104 -u FIROWALLET.rig1

# Epic Cash
amazingminer -a progpowepic -o stratum+tcp://epic.pool-pay.com:3333 -u WALLET@epicbox.epiccash.com+rig1

# Measure the hashrate without a pool
amazingminer -a etchash --benchmark
```

### Command-line options

```
Usage: amazingminer -a <algorithm> -o <pool url> -u <wallet.worker> [options]
```

**Mining**

| Option | Description |
|---|---|
| `-a, --algo <name>` | Algorithm, see [Supported algorithms](#supported-algorithms) |
| `-o, --pool <url>` | Pool URL. Repeat for failover pools, in priority order. See [Pool URLs](#pool-urls) and [Failover pools](#failover-pools) |
| `-u, --user <wallet.worker>` | Wallet and optional worker name. Give once for all pools, or once per pool |
| `-p, --pass <password>` | Pool password (default: `x`). Give once for all pools, or once per pool |
| `-d, --devices <list>` | GPUs to use, numbered in PCI bus order as `--list-devices` shows them, e.g. `-d 0,2` for the first and third GPU (default: all supported GPUs) |
| `--no-strict-ssl` | Accept invalid pool TLS certificates |
| `--tls-cert-sha256 <hex>` | Accept exactly the pool certificate with this SHA-256 fingerprint (QUIC pools publish it for their self-signed certificates). Give once for all pools, or once per pool; `-` for none |
| `--proxy <url>` | Connect to the pools through a SOCKS5 proxy (Tor, an SSH tunnel, a proxy on your network): `socks5h://[user:password@]host:port` (the proxy looks up the pool's name), `socks5://...` (this computer looks it up), or `host:port`. The dev fee and the coin data go through it too. Not for `quic://` pools. Through a proxy you do not run yourself, use a `stratum+ssl` pool
| `--coin <ticker>` | The coin you mine, e.g. `--coin RVN`, for the [estimated revenue](#estimated-revenue) next to the hashrate. Default: told by `-a` (`-a rvn`, or an algorithm with one coin) or by the pool |
| `--no-coin-data` | Do not download coin data: no revenue is shown. See [Estimated revenue](#estimated-revenue) |

**Monitoring**

| Option | Description |
|---|---|
| `--api-bind <ip:port>` | Read-only HTTP API and web page (default: `127.0.0.1:4025`). `0` disables it |
| `--setup` | Choose the coin, pool and GPUs on the web page and start mining from there (what a start without options does). Tuning options typed with it are kept |
| `--no-browser` | With `--setup`: do not open the browser |
| `--open` | Open the web page in the browser when mining starts (Windows) |
| `--api-password <password>` | Let other computers sign in to the web page and set up or control the miner (at least 8 characters, with `--api-bind 0.0.0.0:4025`). Also the `AMAZINGMINER_API_PASSWORD` environment variable |
| `--log-file <path>` | Log file (default: `amazingminer.log` next to the executable) |
| `--stats-interval <s>` | Seconds between the statistics tables in the log: hashrate, temperature, fan, power, clock (default: 30, 1 to 3600) |
| `--no-color` | No colored console output (the `NO_COLOR` environment variable also works) |
| `--debug` | Verbose logging |

**GPU tuning**

Leave these out when a management tool (Awesome Miner, HiveOS and the like) tunes the GPUs. Nothing is changed unless
one of them is given; the settings are set back when the miner exits.

| Option | Description |
|---|---|
| `--pl, --power-limit <value>` | Power limit in watts (`220`) or percent of the default (`85%`). AMD on Windows: percent only |
| `--cclock, --core-clock <MHz>` | Core clock: NVIDIA (RTX 20 and newer) locks it, AMD sets its maximum. A range `1200-1500` sets the minimum too |
| `--coff, --core-offset <±MHz>` | Core clock offset (NVIDIA) |
| `--mclock, --mem-clock <MHz>` | Maximum memory clock (AMD) |
| `--moff, --mem-offset <±MHz>` | Memory clock offset (NVIDIA), in Afterburner's unit |
| `--cvoff, --core-voltage-offset <±mV>` | Core voltage offset (AMD RX 6000 and newer). An NVIDIA undervolt: `--cclock 1500 --coff 150` |
| `--fan <percent\|auto>` | Fan speed |
| `--list-tuning` | Show what each GPU can tune (YES / NO), with ranges and current values, and exit. `--json` for tools |
| `--tune-only` | Apply the tuning options and exit, without mining; the settings stay |
| `--tune-reset` | Set every setting back to the driver's default and exit |
| `--tune-keep` | Keep the settings when mining ends |

One value applies to every GPU; `--pl 220,*,150` gives one per GPU in `-d` order, `--pl nvidia=250,amd=95%` one per
vendor. Tuning needs administrator or root rights, except AMD on Windows; `--list-tuning` shows what each GPU allows.

**Other**

| Option | Description |
|---|---|
| `--list-devices` | List the detected GPUs with their `-d` numbers and exit |
| `--list-algorithms` | List the detected GPUs and which algorithms each can mine in its free memory, and exit |
| `--json` | With `--list-devices`: print the list as JSON on stdout, for tools |
| `--monitor` | Print the GPUs' sensors (power, temperature, clocks, fan, load) as one JSON line per interval, without mining and without using the GPUs |
| `--monitor-interval <s>` | Seconds between `--monitor` lines (default: 1, at least 0.2) |
| `--monitor-seconds <n>` | Stop `--monitor` after n seconds (default: 0, run until stopped) |
| `--benchmark` | Hash a synthetic job without a pool and report the hashrate (also on the API) |
| `--benchmark-seconds <n>` | Benchmark duration (default: 60; 0 runs until stopped) |
| `--epoch <n>` | DAG epoch for the benchmark (default: the main coin's current DAG size). For autolykos2: the block height |
| `--no-watchdog` | Do not restart the miner after a lost GPU or a crash. For tools that restart it themselves, such as Awesome Miner and HiveOS |
| `-h, --help` | Show the help |
| `-v, --version` | Show the version |

### Pool URLs

| Scheme | Meaning |
|---|---|
| `stratum+tcp://host:port` | Plain TCP. The stratum dialect is detected automatically |
| `stratum+ssl://host:port` | TLS |
| `stratum1+tcp://...` | Force EthProxy (Ethash, Etchash, ProgPowZ) |
| `stratum2+tcp://...` | Force EthereumStratum/1.0.0 (Ethash, Etchash, ProgPowZ), as used by NiceHash |
| `quic://host:port` | QUIC (QPoW pools that use it) |

### Failover pools

Give `-o` more than once to add backup pools, in priority order:

```
amazingminer -a kawpow -o stratum+tcp://main-pool:7031 -o stratum+tcp://backup-pool:7031 -u WALLET.rig1
```

- **Retries:** when a pool refuses the connection or the login, Amazing Miner tries it again after 5 s, 20 s, 60 s
  and then every 2 minutes. The waits vary by ±10 % so that many rigs don't all reconnect at the same moment. Short
  intervals would get your IP banned by many pools.
- **Moving to a backup:** after 3 failures in a row, it moves to the next pool. A connection also counts as failed if
  it drops within 5 minutes, sends no work within 1 minute of the login, or sends no new work for 10 minutes.
- **Back to the main pool:** while mining on a backup, it checks the first pool every 10 minutes without interrupting
  mining. It switches back once that pool accepts the login and sends work.
- **Logins per pool:** `-u` and `-p` can be given once for all pools, or once per pool in the same order as `-o`.

### Exit codes

When a GPU stops responding or the miner crashes, Amazing Miner restarts itself (at most 5 times an hour).
`--no-watchdog` turns this off, for tools that restart the miner themselves; the codes below are then useful for
watchdog scripts:

| Code | Meaning |
|---|---|
| 0 | Normal exit |
| 1 | Invalid command line |
| 2 | No usable GPU |
| 3 | Integrity check failed |
| 4 | Fatal runtime error |
| 5 | A GPU was lost: it stopped responding, the driver reset it, or a GPU kernel crashed. Often caused by an unstable overclock. A new start usually works; sometimes a reboot is needed first |
| 6 | Shutdown did not finish within 30 s because a GPU driver call did not return. A reboot may be needed |
| 7 | `--tune-only` or `--tune-reset` could not apply every setting (no administrator or root rights, or the driver refused one) |

<!-- HiveOS: hidden until the custom miner package is published (build/Functions.ps1, Complete-Release).

## HiveOS

Amazing Miner runs on HiveOS as a custom miner, with per-GPU hashrate, temperature, fan and shares on the dashboard.
It needs a HiveOS image based on Ubuntu 22.04 (jammy) or newer.

In a flight sheet, choose your coin and wallet, set Pool to **Configure in miner** and Miner to **Custom**, then click
**Setup Miner Config**:

| Field | Value |
|---|---|
| Miner name | `amazingminer_custom` (exactly so: HiveOS takes it from the file name) |
| Installation URL | The `amazingminer_custom-<version>.tar.gz` link of a [release](https://github.com/intellibreeze/AmazingMiner/releases/latest), for example `https://github.com/intellibreeze/AmazingMiner/releases/download/v<version>/amazingminer_custom-<version>.tar.gz`. A new URL updates the miner |
| Hash algorithm | The algorithm (`-a`). HiveOS's names work too (`pearlhash`, `kaspa`, `quantus`). Can be left empty when the extra config has `-a` |
| Wallet and worker template | `%WAL%.%WORKER_NAME%` (`-u`) |
| Pool URL | The pool, e.g. `stratum+tcp://host:port`. Several URLs, one per line, are failover pools in that order (`-o` each) |
| Pass | `x`, or what the pool asks for (`-p`) |
| Extra config arguments | Optional: more [options](#command-line-options), e.g. `-d 0,2` |

Example, Ravencoin (KawPow) on Kryptex with a backup server: Hash algorithm `kawpow`, Wallet and worker template
`%WAL%.%WORKER_NAME%`, Pool URL

```
stratum+tcp://rvn.kryptex.network:7031
stratum+tcp://rvn-eu.kryptex.network:7031
```

and Pass `x`. The generated arguments are HiveOS's miner config, and `amazingminer.log` is HiveOS's miner log.
The API listens on `127.0.0.1:4025`, where HiveOS reads it; `--api-bind 0.0.0.0:4025` in the extra config opens it to
the network.

-->

## HTTP API

While mining, `http://127.0.0.1:4025/api` returns one JSON document with the miner's state: hashrate (current,
60-second and 15-minute averages), accepted, rejected and stale shares, hardware errors, every configured pool and its
connection, the dev fee, and each GPU's hashrate, temperature, fan, power, clocks and the tuning the miner applied,
and the coin mined with its estimated revenue.
The API is read-only. Use
`--api-bind 0.0.0.0:4025` to reach it from other computers, or `--api-bind 0` to turn it off.

## Estimated revenue

After each statistics table the miner shows what the hashrate earns per day, for example
`kawpow 39.18 MH/s · RVN ≈ 108 RVN / $0.172 per day`. It is an estimate before the pool's fee and after the dev fee,
from coin data (coins per hash and prices) that the miner downloads from Awesome Miner's cloud at start and then
every hour, in the background. Data more than 3 hours old is not used.

The miner works out the coin from `-a` (`-a rvn`, or an algorithm with one coin), from the pools it knows, or from the
pool's host name (`rvn.2miners.com`), and logs where it came from. If it cannot tell, or tells wrong, set it with
`--coin`. On NiceHash, and on pools that switch between coins (zpool, Mining-Dutch), there is no coin: the miner shows
the service instead, with its revenue in BTC once the coin data has its rates. It sends nothing but its version,
operating system and processor type (in the User-Agent), the algorithm and the coin: no wallet, worker, pool, host
name or hashrate. `--no-coin-data` turns the download off.

## Web page

Open `http://localhost:4025/` in a browser on the mining computer to watch the miner: hashrate, shares, power and
efficiency, the pool, and each GPU's hashrate, temperatures, fan, clocks and tuning, with charts of the last hour. It
comes with the miner (no internet connection needed) and is served on the address of `--api-bind`. Started without
options, the miner sets itself up on this page (see Quick start); the settings are saved in
`amazingminer-settings.json` next to the executable. While mining, **Change settings** stops mining and goes back to
the setup with the current settings.

Only a browser on the mining computer can set up or control the miner. To do it from another computer (a rig without
a screen, for example), start the miner with `--api-bind 0.0.0.0:4025 --api-password <password>` and sign in on the
page. The password is sent unencrypted: use it on your own network only.

## Using Amazing Miner with Awesome Miner

[Awesome Miner](https://www.awesomeminer.com) can start and monitor Amazing Miner for you, and adds remote
management of many rigs, overclocking profiles, rules and notifications. See the
[Awesome Miner website](https://www.awesomeminer.com) for details.

## Dev fee

Amazing Miner charges a dev fee of 0–2 % depending on the algorithm, as shown in
[Supported algorithms](#supported-algorithms). During the fee time it mines for the developer in short windows of
30 seconds: every 50 minutes at 1 %, every 25 minutes at 2 %. Algorithms at 0 % have no dev fee at all, and no
dev-fee pool is contacted for them. Your own pool connection stays open during the window. The startup log and the
API (`devFee`) show the active fee, and dev-fee shares are counted separately from yours.

## Support

- Website: [awesomeminer.com](https://www.awesomeminer.com)
- Report problems on the [Issues](https://github.com/intellibreeze/AmazingMiner/issues) page. Please include the
  Amazing Miner version, your GPUs and driver version, the command line, and `amazingminer.log`.

<!-- github-only -->
Amazing Miner is closed source. This repository contains the release binaries and this documentation only.
<!-- /github-only -->

© IntelliBreeze Software AB
