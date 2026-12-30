<!-- Amazing Miner's release notes, newest version first: the one place they are written (build/README.md "Release
notes"). Each version is a level-2 heading "## <version>", the date it is released in parentheses after it once it is
("## 0.3.5 (December 8, 2026)"), and its notes under it: one "- " line each, short, plain text (no Markdown, no HTML,
no subheadings). latest.json carries every version's notes up to the one published ("releases": the website's page
awesomeminer.com/amazingminer/release-notes, the partner brands' own pages); the version's notes are also the GitHub
release's text, and this file the repository's CHANGELOG.md. A public build is published only when this file has its
version. Partner brands publish these notes too, with "Amazing Miner" replaced by the brand's name: no links to
awesomeminer.com and no "amazingminer" command lines in the notes. -->
# Amazing Miner release notes

## 1.1.3 (December 30, 2026)
- New algorithms: TenQ (Tenrai) for NVIDIA and AMD GPUs, and RandomZecnero (Zecnero) for CPUs
- AMD RX 9000: higher hashrate on NEBHash, BTX MatMul, Tip5, Cuckaroo29 and NexaPow
- AMD RX 6000 and RX 7000 on Linux: higher hashrate on NEBHash and XelisHash v3
- NVIDIA: higher hashrate on NEBHash, most of all on GTX 10 and RTX 20
- Faster RandomX on Intel Core Ultra 200 (Arrow Lake)
- GPUs can be selected by PCI bus number, for example -d bus:4,bus:7
- Windows: AMD GPUs are detected when the miner is started by a Windows service
- Pearl: ready for the coming FP8 fork on NVIDIA RTX 50
- QHash no longer shows hardware errors on a stable GPU
- The log says when a pool doesn't answer a share, instead of showing it as rejected
- More pools and coins on the setup page

## 1.1.2 (December 24, 2026)
- AMD RX 9000 on Windows: higher hashrates on Pearl, Proxima, QPoW and QHash
- NVIDIA RTX 20: about 10 % more on Blake3DCR, and BTX MatMul no longer runs at half speed when the card is not the first in the computer
- Hashrate gains on NVIDIA GTX 10 and RTX 20, 30, 40 and 50 cards, among them Pearl, ProgPowZ, ProgPowEpic, FiroPow, Octopus, NexaPow, XelisHash v3 and Noid
- GPU numbers are the same as in Awesome Miner: Intel processor graphics no longer take a number. If you choose GPUs by number on a computer with Intel processor graphics, check the numbers
- A second miner started with --instance is now restarted after a crash or a lost GPU, like the first one
- The setup page says when no GPU can mine, and what to check
- AMD RX 400 and RX 500 on new Linux kernels: the miner stops with an error when the system ends its GPU work
- AMD RX 6000: a clear message when the graphics driver is too old for Pearl
- Connection errors name the SOCKS5 proxy when it is the one that does not answer
- SHA256SUMS.txt can be checked with sha256sum on Linux

## 1.1.1 (December 21, 2026)
- Improved hashrate performance, including Pearl
- Improved stability for pause and resume of individual GPUs
- Configuration of API password settings have been updated
- Updates to web interface

## 1.1.0 (December 17, 2026)
- Mine on your processor: RandomX (Monero, Tari's RandomX lane, Zephyr), RandomEpic (Epic Cash) and XelisHash v3 (XELIS), on its own or next to your GPUs (--instance cpu runs a second miner for the CPU).
- Windows: CPU mining comes in its own package, AmazingMiner-1.1.0-windows-x64-gpu-cpu.zip, which mines on GPUs and the CPU. The regular package stays GPU-only and contains no CPU mining code.
- Linux, HiveOS, mmpOS and Docker: CPU mining is included in every package.
- Huge pages, worth 20–50 % on RandomX, set up with one command: amazingminer --cpu-huge-pages-setup (Windows asks for administrator rights once; then sign out and in, or restart). Without huge pages the miner picks the fastest thread count by itself.
- The Setup page offers CPU coins when the CPU module is present, and the dashboard shows the CPU as its own device.
- IntelliTune boost: --intelli-tune 101 to 105 raises the hashrate on NVIDIA RTX 20 and newer with a safe core clock offset. --intelli-tune-mode aggressive goes further.
- Improved hashrate performance

## 1.0.1 (December 14, 2026)
- Much faster NEBHash: 2.5 to 3.5 times the hashrate on NVIDIA RTX 50 and AMD RX 6000 and RX 7000 cards, about 50 % more on RTX 30
- Higher hashrates on NVIDIA RTX 20, 30, 40 and 50 cards, among them Pearl, Proxima, QPoW, kHeavyHash, XelisHash, Tip5, Noid and NexaPow
- AMD Radeon VII: much higher hashrates on most algorithms
- Higher hashrates on other AMD cards (QHash, NexaPow, Cuckaroo29) and on older NVIDIA cards (kHeavyHash, NexaPow)

## 1.0.0 (December 11, 2026)
- The first public release of Amazing Miner
- 22 algorithms, all popular coins included
- NVIDIA, AMD and Intel Arc GPUs mine side by side in one rig, on Windows and Linux. The GPU driver is all you need: no CUDA toolkit, SDK or runtime to install
- Built-in web page: pick your coin and your pool, press Start and watch it mine. No batch files to edit
- Pause and resume in a second, from the web page or the HTTP API. The GPUs keep their memory and the pool stays connected
- Estimated earnings per day, in coins and in dollars, right next to the hashrate
- Every result is checked on the CPU before it goes to the pool: an unstable overclock shows up as hardware errors on that GPU, not as rejected shares
- GPU tuning per GPU: power limit, core and memory clocks, voltage offset and fan speed, set back when the miner exits
- IntelliTune: the miner finds the lowest core clock that keeps the share of the hashrate you choose, for less power and heat
- Monitoring of hashrate, temperatures (memory too), power, efficiency and clocks, with charts of the last hour
- Temperature limits pause a GPU that runs too hot and resume it once it has cooled down
- Failover pools, with retries spaced so that pools do not ban your IP. TLS and QUIC pools, a SOCKS5 proxy and DNS over HTTPS for networks that block pools
- Hashrate split: a share of the hashrate to a second pool or wallet, for a hosting fee or a shared rig
- Works with Awesome Miner: it can start, monitor and profit-switch the miner
- Ready-made packages for HiveOS and mmpOS, and a watchdog that restarts the miner after a lost GPU or a crash
- A 1 % dev fee, the same on every algorithm
