# AnonMixer DApp

> A Tornado Cash–inspired privacy-preserving transaction system built with Python (Flask) and vanilla JavaScript, featuring a simulated Zero-Knowledge Proof (ZKP) engine and Merkle tree–based anonymity set.

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [How It Works](#how-it-works)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Running the App](#running-the-app)
- [API Reference](#api-reference)
- [Limitations & Disclaimer](#limitations--disclaimer)
- [Future Improvements](#future-improvements)

---

## Overview

AnonMixer is an educational simulation of the core cryptographic concepts behind [Tornado Cash](https://tornado.cash/) — a privacy protocol originally built on Ethereum. This project demonstrates:

- **Commitment schemes** — hiding deposits behind a cryptographic hash
- **Merkle trees** — maintaining an auditable set of commitments with efficient membership proofs
- **Nullifiers** — preventing double-spending without revealing identity
- **Zero-Knowledge Proof (ZKP) simulation** — conceptually mimicking the zkSNARKs verification flow

The backend is a Python Flask server. The frontend is a lightweight HTML/CSS/JS DApp that communicates with the backend over REST.

---

## Features

- **Deposit** — submit a secret; a SHA-256 commitment is generated and added to the Merkle tree anonymity pool
- **Withdraw** — prove ownership of a secret via ZKP simulation; nullifier prevents double-spending
- **Merkle Tree** — dynamically rebuilt after each deposit; proofs of membership generated on withdrawal
- **ZKP Simulation** — conceptual stand-in for a real zkSNARKs circuit (Circom/snarkjs); validates commitment, Merkle root, and nullifier
- **System Status Dashboard** — live view of the Merkle root, commitment pool, used nullifiers, and transaction log
- **CLI Mode** — command-line interface for testing without a browser
- **Web UI Mode** — Flask-served DApp with auto-refreshing status every 5 seconds

---

## How It Works

### 1. Deposit (Commitment Phase)

```
secret  →  SHA-256(secret + SALT_COMMITMENT)  →  commitment_hash
commitment_hash  →  added to Merkle tree leaf set
```

The user's secret never leaves their browser in plaintext. Only the commitment hash is stored in the pool.

### 2. Withdraw (Proof & Verification Phase)

```
secret  →  SHA-256(secret + SALT_NULLIFIER)  →  nullifier
secret  →  commitment  →  Merkle proof generated
ZKP simulation checks:
  ✓ Commitment exists in pool (via Merkle proof)
  ✓ Merkle root in proof matches current global root
  ✓ Nullifier not previously used (double-spend check)
```

On success, the nullifier is recorded to prevent replay attacks.

### 3. Anonymity Set

All commitments in the pool are Merkle tree leaves. The larger the pool, the harder it is to link a specific deposit to a withdrawal — matching the core privacy guarantee of Tornado Cash.

---

## Project Structure

```
Tornado Cash/
├── anon_mixer.py        # Flask backend — core mixer logic, Merkle tree, ZKP simulation
├── index.html           # Frontend DApp shell
├── script.js            # Frontend API calls and UI updates
├── style.css            # DApp styling (Montserrat, dark theme)
└── .venv/               # Python virtual environment (not committed in production)
```

---

## Prerequisites

- Python 3.10+
- pip

---

## Installation

```bash
# Clone or extract the project
cd "Tornado Cash"

# Create and activate a virtual environment
python -m venv .venv

# Windows
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate

# Install dependencies
pip install flask flask-cors
```

---

## Running the App

### Web UI Mode

```bash
python anon_mixer.py
# Select option 1 when prompted
```

Open your browser at: [http://127.0.0.1:5000](http://127.0.0.1:5000)

The app pre-populates the anonymity pool with 5 simulated deposits on startup for a more realistic demo.

### CLI Mode

```bash
python anon_mixer.py
# Select option 2 when prompted
```

Available CLI options:
1. Deposit funds (generates a new random secret)
2. Withdraw funds (using your stored secret)
3. View system status
4. Add more simulated users to the anonymity pool
5. Exit

---

## API Reference

All endpoints are served by Flask at `http://127.0.0.1:5000`.

| Method | Endpoint       | Body / Params              | Description                            |
|--------|---------------|----------------------------|----------------------------------------|
| POST   | `/deposit`    | `{ "secret": "<string>" }` | Commit a secret to the anonymity pool  |
| POST   | `/withdraw`   | `{ "secret": "<string>" }` | Withdraw using your secret (ZKP flow)  |
| GET    | `/status`     | —                          | Current Merkle root, pool size, logs   |
| GET    | `/commitments`| —                          | Raw list of all commitments in pool    |

### Example: Deposit

```bash
curl -X POST http://127.0.0.1:5000/deposit \
  -H "Content-Type: application/json" \
  -d '{"secret": "my_super_secret_123"}'
```

Response:
```json
{
  "success": true,
  "message": "Deposit successful.",
  "commitment": "a3f9b2c1..."
}
```

### Example: Withdraw

```bash
curl -X POST http://127.0.0.1:5000/withdraw \
  -H "Content-Type: application/json" \
  -d '{"secret": "my_super_secret_123"}'
```

Response:
```json
{
  "success": true,
  "message": "Withdrawal successful."
}
```

---

## Limitations & Disclaimer

> **This project is purely educational and is NOT a real financial or cryptographic system.**

- **ZKP is simulated** — there is no actual zkSNARKs circuit. The "proof" is a SHA-256 hash check, not a cryptographic zero-knowledge argument.
- **No blockchain** — this runs entirely in-memory on a local Python server. State is lost on restart.
- **Secrets stored in memory** — `AnonMixer.commitments` maps secrets to commitments server-side, which a real system would never do.
- **Not production-safe** — CORS is open, `debug=True` is set, and static files are served insecurely.
- **`random` module** — Python's `random` is not cryptographically secure. A real system would use `secrets` or `os.urandom`.

---

## Future Improvements

- Replace simulated ZKP with a real [Circom](https://docs.circom.io/) circuit + [snarkjs](https://github.com/iden3/snarkjs) verifier
- Persist commitments to a database (SQLite or PostgreSQL)
- Deploy on a blockchain (Ethereum or a testnet) using Solidity smart contracts
- Use `secrets.token_hex()` instead of `random` for cryptographically secure secret generation
- Add a relayer pattern so withdrawal addresses are decoupled from deposit addresses
- Add denomination tiers (e.g., 0.1 ETH, 1 ETH, 10 ETH pools) to improve anonymity set quality
