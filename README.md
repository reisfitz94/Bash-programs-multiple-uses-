# Bash Programs Multiple Uses

This repository contains Bash-first automation scripts (plus a few Python helpers) for system administration, monitoring, backups, CI checks, and data workflows.

## Quick Start

- Bash: 5+
- Python: 3.9+
- Optional Python deps for stock analytics: `yfinance`, `pandas`, `numpy`, `ta`

```bash
pip install yfinance pandas numpy ta
```

## Stock Trend Analyzer

Run from repository root:

```bash
./stock-trend-analyzer.sh --symbols AAPL,MSFT,GOOG --days 180 --min_gain 2.0
./stock-trend-analyzer.sh --help
```

The root entrypoint forwards to `scripts/stock-trend-analyzer.sh` for compatibility.

## Repository Layout

```text
.
├── *.sh                          # Standalone Bash tools
├── stock_trend_engine.py         # Analytics engine
├── stock-trend-analyzer.sh       # Canonical stock analyzer entrypoint
├── scripts/
│   ├── stock-trend-analyzer.sh   # Analyzer implementation
│   └── stock_trend_engine.py     # Engine compatibility shim
├── SECURITY.md                   # Vulnerability reporting policy
└── SECURITY_BASELINE.md          # Hardening summary
```

## Security

- See `SECURITY.md` for vulnerability reporting.
- See `SECURITY_BASELINE.md` for the current hardening baseline.

## Notes

- Most scripts log to `/var/log/...`; run with suitable permissions.
- Several scripts use strict Bash mode (`set -euo pipefail`).

## How to run (canonical)

Prerequisites: Bash 5+ on Linux/macOS (or WSL on Windows). Individual scripts may also need tools such as `curl`, `jq`, `docker`, or `aws` — check the script header / `--help` output first, and review any script before running it (several are system-administration, backup, or security utilities). Python 3.10+ is only needed for the stock helper.

```bash
git clone https://github.com/reisfitz94/Bash-programs-multiple-uses-.git
cd Bash-programs-multiple-uses-
chmod +x ./*.sh scripts/*.sh
./stock-trend-analyzer.sh --help
./system-admin-toolkit.sh --help
./bioinfo-utility-belt.sh --help
./api-stress-tester.sh --help
./local-ci-pipeline.sh --help
```

Stock helper Python dependencies:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
./stock-trend-analyzer.sh --symbols AAPL,MSFT --days 180 --min_gain 2.0
```

Do not commit `.venv/`, `.vscode/`, logs, or generated outputs — they are git-ignored.
