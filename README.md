# Blockchain Storage System

> **System Design Mini Project** | Distributed Systems / Blockchain
>
> **Student:** Shivam Mishra &nbsp;|&nbsp; **Subject:** System Design

---

## Overview

A production-inspired blockchain-based storage system that demonstrates how data can be stored in a **decentralized, tamper-proof, and immutable** manner across multiple nodes.

The project implements a full distributed blockchain with cryptographic linking, Proof-of-Work mining, leader-based consensus, and live tamper detection — all wrapped in an interactive dark-themed dashboard.

---

## Features

- ✅ Block creation with SHA-256 cryptographic hashing
- ✅ Genesis block + chain linking via `previous_hash`
- ✅ Proof-of-Work mining with configurable difficulty (1–4 leading zeros)
- ✅ 3-node distributed network with leader-based consensus
- ✅ Broadcast record pool — all nodes receive pending records
- ✅ Tamper simulation — intentionally corrupt any block on any node
- ✅ Tamper detection — instant integrity check via hash comparison
- ✅ Node recovery — resync a compromised node from the leader chain
- ✅ Live block explorer in the browser (auto-refreshes every 1.5s)
- ✅ Thread-safe with `threading.Lock`
- ✅ REST API with 8 endpoints

---

## Project Structure

```
blockchain-storage-system/
│
├── blockchain_storage.py    # Main Flask application (blockchain + API + dashboard)
└── README.md
```

> The entire application — `Block`, `Blockchain`, `Network` classes, REST routes, and the HTML dashboard — lives in a single file for easy demonstration.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Python 3.8+ |
| Framework | Flask |
| Hashing | `hashlib` (SHA-256) |
| Frontend | Vanilla JS + SVG (served via `render_template_string`) |
| Concurrency | `threading.Lock` |
| Consensus | Leader-based replication (Node-1 mines, others sync) |

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/blockchain-storage-system.git
cd blockchain-storage-system
```

### 2. Install dependencies

```bash
pip install flask
```

### 3. Run the application

```bash
python blockchain_storage.py
```

### 4. Open the dashboard

```
http://127.0.0.1:5000
```

---

## REST API Reference

All endpoints are served on `http://127.0.0.1:5000`.

### Data & Mining

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/add_record` | Add a record to the pending pool on all nodes |
| `POST` | `/api/mine` | Mine a new block from the pending pool (leader + sync) |
| `GET` | `/api/status` | Full network status — all nodes, chain, consensus log |
| `GET` | `/api/verify` | Verify integrity of every node's chain |

### Configuration & Control

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/difficulty` | Set Proof-of-Work difficulty (1–4); body: `{"difficulty": 2}` |
| `POST` | `/api/tamper` | Corrupt a block on a node; body: `{"node":"Node-2","block_index":1}` |
| `POST` | `/api/recover` | Resync a node from Node-1; body: `{"node":"Node-2"}` |
| `POST` | `/api/reset` | Reset the entire network to genesis state |

### Example Requests & Responses

```jsonc
// POST /api/add_record
{ "type": "TRANSACTION", "author": "Alice", "payload": "Transfer 100 tokens to Bob" }
// → { "ok": true, "record": {...}, "pending": 1 }

// POST /api/mine
// → { "ok": true, "msg": "Block #1 added & synced to 3 nodes", "block": { "index": 1, "hash": "00a3f...", "nonce": 142, ... } }

// GET /api/verify
// → { "Node-1": { "valid": true, "msg": "Chain is valid", "length": 2 }, ... }

// POST /api/tamper { "node": "Node-2", "block_index": 1 }
// → { "ok": true, "msg": "Block 1 tampered (hash now invalid)" }
```

---

## Block Structure

Each block contains the following fields:

| Field | Type | Description |
|---|---|---|
| `index` | `int` | Position of the block in the chain |
| `timestamp` | `float` | Unix timestamp of block creation |
| `data` | `dict` | Payload — list of records + count (or genesis message) |
| `previous_hash` | `str` | SHA-256 hash of the preceding block |
| `nonce` | `int` | Proof-of-Work counter found during mining |
| `hash` | `str` | SHA-256 hash of all above fields combined |

### Record Structure (inside a block's `data`)

```jsonc
{
  "id": 1,
  "type": "TRANSACTION",          // TRANSACTION | LOG | DOCUMENT | EVENT
  "author": "Alice",
  "payload": "Transfer 100 tokens to Bob",
  "timestamp": 1712345678.123
}
```

---

## How It Works

### 1. Hashing & Immutability

Each block's hash is computed from all its fields serialized as a sorted JSON string:

```python
block_str = json.dumps({
    "index": self.index,
    "timestamp": self.timestamp,
    "data": self.data,
    "previous_hash": self.previous_hash,
    "nonce": self.nonce
}, sort_keys=True)
return hashlib.sha256(block_str.encode()).hexdigest()
```

If any field changes — even a single character — the SHA-256 output changes entirely. Because each block stores the previous block's hash, modifying one block invalidates every block that follows it. This is what makes the chain **tamper-evident**.

### 2. Proof-of-Work Mining

Before a block is accepted into the chain, it must be "mined" — the system increments `nonce` repeatedly until the block's hash starts with `difficulty` leading zeros:

```
difficulty=2  →  hash must start with "00..."
difficulty=3  →  hash must start with "000..."
```

This makes it computationally expensive to rewrite history, since an attacker would need to re-mine every subsequent block.

### 3. Consensus (Leader-Based Replication)

1. A new record is broadcast to all 3 nodes' pending pools simultaneously.
2. `POST /api/mine` triggers Node-1 (the leader) to mine the next block.
3. Once mined, the block is replicated to Node-2 and Node-3 synchronously.
4. A consensus event is logged with the block index, hash prefix, and synced node count.

### 4. Tamper Detection & Recovery

- **Detect:** `GET /api/verify` walks every block on every node, recomputes each hash, and checks that `block.hash == block.compute_hash()` and `block.previous_hash == chain[i-1].hash`.
- **Recover:** `POST /api/recover` replaces the compromised node's chain with a deep copy of Node-1's chain (longest valid chain wins — standard blockchain recovery rule).

---

## Sample Output

### Mining 5 Records (difficulty=2)

```
[Node-1] 5 records broadcast to pending pool
[Node-1] Mining block #1… nonce=142, hash=00a3f7c8…
[Node-2] Synced block #1 ✅
[Node-3] Synced block #1 ✅
→ Block #1 added & synced to 3 nodes
```

### Tamper & Detection

```
[Node-2] Block #1 tampered (hash now invalid)

GET /api/verify →
  Node-1: ✅ VALID  — Chain is valid   (2 blocks)
  Node-2: ❌ INVALID — Block 1 hash mismatch  (2 blocks)
  Node-3: ✅ VALID  — Chain is valid   (2 blocks)

POST /api/recover { "node": "Node-2" } →
  Node-2: ✅ Resynced from Node-1
```

---

## Architecture

```
                ┌─────────────────────────────────────────┐
                │             Flask REST API               │
                │  /add_record  /mine  /verify  /status   │
                └──────────────────┬──────────────────────┘
                                   │ broadcast
              ┌────────────────────┼────────────────────┐
              ▼                    ▼                    ▼
        ┌──────────┐         ┌──────────┐         ┌──────────┐
        │  Node-1  │ ──sync──│  Node-2  │         │  Node-3  │
        │ (Leader) │ ──sync──│          │         │          │
        │          │         │          │         │          │
        │ [G]→[1]→ │         │ [G]→[1]→ │         │ [G]→[1]→ │
        └──────────┘         └──────────┘         └──────────┘

  G = Genesis Block   [N] = Block N   → = cryptographic link (previous_hash)
```

---

## Non-Functional Design Targets

| Attribute | Design Approach |
|---|---|
| Immutability | SHA-256 hash chaining — any change invalidates downstream blocks |
| Fault Tolerance | 3-node replication; compromised nodes can resync from leader |
| Security | Proof-of-Work makes rewriting history computationally expensive |
| Scalability | Difficulty is configurable; chain can be pruned or sharded in production |
| Consistency | Thread-safe `Lock` on all chain mutations; atomic mine-then-sync flow |

---

## Student Design Answers

**Q: How does hashing ensure immutability?**
SHA-256 is a one-way function — given the same inputs you always get the same output, but you cannot reverse it. Since each block's hash covers the previous block's hash, changing any block invalidates its own hash and breaks the `previous_hash` pointer stored in every block after it. An attacker would need to re-mine the entire chain from the tampered block forward.

**Q: How will nodes agree on new blocks?**
This implementation uses leader-based replication: Node-1 mines the block and immediately pushes it to all other nodes. In a production permissionless blockchain, this would be replaced by a gossip protocol where any node broadcasts a candidate block and the network accepts the longest valid chain.

**Q: How will the system handle a growing blockchain size?**
Strategies include pruning old blocks and keeping only block headers (Simplified Payment Verification), archiving cold blocks to object storage, sharding the chain by record type, or using a Merkle tree inside each block so individual records can be verified without downloading the full chain.

---

## When to Use Blockchain Storage

**Use it when** you need a tamper-evident audit log across mutually distrusting parties — supply chain records, financial transaction history, document notarization, or multi-party event logs.

**Don't use it when** a standard database suffices — blockchain adds storage overhead, consensus latency, and operational complexity that is unnecessary if a single trusted authority controls the data.

---

## License

This project is submitted as an academic mini-project for the System Design subject. For educational use only.
