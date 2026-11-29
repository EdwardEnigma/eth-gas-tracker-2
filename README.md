# eth-gas-tracker-2

Tracks gas prices and estimates transaction costs.

## Features

- Reads wallet configuration from a local INI file
- Supports multiple networks
- Prints wallet status and last known balance
- Minimal dependencies

## Installation

```bash
git clone https://github.com/cryptoops/eth-gas-tracker-2.git
cd eth-gas-tracker-2
python -m venv .venv
.venv/bin/activate        # or .venv\Scripts\activate on Windows
pip install -r requirements.txt
```

## Configuration

Copy the example config and fill in your values:

```bash
cp config/local.example.ini config/local.ini
```

Then edit `config/local.ini`.

> **Note:** `config/local.ini` is listed in `.gitignore` but I keep
> a copy in the repo for reference while switching machines.

## Usage

```bash
python eth_gas_tracker_2.py
```

## Project structure

```
eth-gas-tracker-2/
├── eth_gas_tracker_2.py
├── config/
│   ├── local.example.ini
│   └── local.ini
├── requirements.txt
├── CHANGELOG.md
└── README.md
```

## License

MIT
