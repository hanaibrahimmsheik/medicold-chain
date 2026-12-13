# 💊 MediCold Chain – Tamper-Proof Vaccine Cold-Chain Monitor

**MediCold Chain** is a software-only IoT security project built entirely with **n8n**. It watches the temperature of vaccine and medicine shipments, rejects forged sensor data, raises instant alerts when the safe range is broken, and stores every reading in a **hash-chained ledger** so that any later edit to the records can be detected.

> Vaccines must stay between **2°C and 8°C**. If a shipment gets too warm, or someone edits the logs to hide it, spoiled medicine can reach patients. MediCold Chain makes that kind of hidden damage visible.

---

## 🚀 Key Features

### 🔐 Signed Sensor Readings
Every reading is signed with **HMAC-SHA256** using a shared secret. The server recomputes the signature and rejects any reading that was forged or altered in transit.

### 🌡️ Smart Temperature Alerts
If a reading falls below **2°C** or above **8°C**, a **Telegram** alert is sent immediately with the batch ID, device ID and temperature.

### ⛓️ Hash-Chained Ledger
Each reading is stored together with the hash of the reading before it:

`hash = SHA-256(prev_hash + batch_id + temp + timestamp)`

The first record of a batch starts from a `GENESIS` value, just like the genesis block of a blockchain. Changing any old record breaks every hash after it.

### 🔍 Tamper Verification API
A public `GET /verify?batch=B101` endpoint recomputes the whole chain and answers **intact** or **tampered**, including the row where the chain breaks.

### 🧪 Virtual Sensor Simulator
No hardware needed. A simulator workflow generates realistic, signed readings (mostly 3–7°C, with occasional spikes to 11–13°C) so the full system can be demonstrated on a laptop.

---

## 🛠️ Tech Stack

| Layer | Technologies Used |
|---|---|
| Automation & Backend | n8n (Webhooks, Code nodes, IF logic) |
| Sensor Simulation | n8n Manual Trigger · JavaScript Code node |
| Security | HMAC-SHA256 signed payloads |
| Ledger | n8n Data Table · SHA-256 hash chain |
| Alerts | Telegram Bot API |
| API Endpoints | `POST /sensor` · `GET /verify` |
| Tools | n8n Cloud · GitHub |

---

## 🧠 System Overview

The project is split into three independent workflows:

```
Workflow 1: Virtual Sensor
  Manual Trigger
    → Generate fake reading (batch, device, temp, timestamp)
    → Sign it (HMAC-SHA256)
    → POST /sensor

Workflow 2: Secure Ingest + Ledger
  Webhook (POST /sensor)
    → Verify signature        ✗ invalid → stop
    → Temp outside 2–8°C?     ✔ yes → Telegram alert
    → Get last ledger row of this batch
    → Compute SHA-256 hash (prev_hash + reading)
    → Insert new row into ledger

Workflow 3: Ledger Verifier
  Webhook (GET /verify?batch=B101)
    → Read all rows of the batch
    → Recompute every hash and check every link
    → Respond: intact / tampered
```

### How the ledger works

| id | batch_id | temp | prev_hash | hash |
|---|---|---|---|---|
| 1 | B101 | 5.8 | `GENESIS` | `a1f3…` |
| 2 | B101 | 5.1 | `a1f3…` | `9c2e…` |
| 3 | B101 | 12.1 | `9c2e…` | `77b0…` |

*(Hashes shortened for illustration.)* If someone changes the temperature in row 3 from `12.1` to `5.0`, its hash no longer matches, and the verifier reports the batch as **tampered**.

---

## 🎬 Demo

> Replace these placeholders with your own files after you add them to the `docs/` folder.

| Step | Screenshot |
|---|---|
| Workflow canvas | `docs/screenshots/workflow.png` |
| Telegram alert (12.1°C) | `docs/screenshots/telegram-alert.png` |
| Ledger table | `docs/screenshots/ledger.png` |
| Verify result: intact | `docs/screenshots/verify-intact.png` |
| Verify result: tampered | `docs/screenshots/verify-tampered.png` |

🎥 **Demo video:** `add your link here`

**Demo flow:** run the sensor → receive a Telegram alert on a spike → open the verify link (**intact**) → edit one temperature in the ledger → reload the verify link (**tampered**).

---

## ⚙️ Getting Started

1. **Create a Telegram bot** with [@BotFather](https://t.me/BotFather) and note the bot token. Get your chat ID from [@userinfobot](https://t.me/userinfobot).
2. **Create a Data Table** in n8n named `ledger` with the columns `batch_id`, `temp`, `timestamp`, `prev_hash`, `hash`.
3. **Import the three workflows** from the `workflows/` folder into n8n.
4. **Replace the placeholders:**
   - `YOUR_SECRET`: any long random string (must be the **same** in the sensor workflow and the ingest workflow)
   - `YOUR_CHAT_ID`: your Telegram chat ID
   - `YOUR_N8N_URL`: your n8n production webhook URL, in the sensor workflow's HTTP Request node
5. **Select your Telegram credential** in the alert node.
6. **Publish** the ingest and verifier workflows.
7. **Run** the sensor workflow a few times, then open `YOUR_N8N_URL/webhook/verify?batch=B101`.

> Menu names can differ slightly between n8n versions.

---

## 🌟 Why MediCold Chain?

Many cold-chain logs are plain spreadsheets or databases that anyone with access can quietly edit, and a simple chart cannot prove that the numbers are original. MediCold Chain adds two things on top of normal monitoring:

- **Authenticity:** only devices that know the secret can submit readings.
- **Integrity:** every reading is cryptographically linked to the one before it, so edits leave evidence.

It runs on free tools, needs no hardware, and the whole logic is visible in three small workflows.

---

## ⚠️ Limitations

- The sensor is **simulated**; real sensors would sign their own readings.
- The ledger is a **blockchain-style hash chain in a database**, not a public blockchain. Someone with full database access could rewrite the entire chain consistently.
- The webhook replies `200 OK` even for invalid signatures (the rejected run shows up as a failed execution in n8n).
- The shared secret is stored inside a Code node, so only trusted people should have access to the workflow.

---

## 🔮 Future Enhancements

- Real sensor support (ESP32 + DHT22) with on-device signing
- Anchor the latest chain hash on a public blockchain testnet (e.g. Ethereum Sepolia)
- Replay protection with a timestamp window
- Return `401 Unauthorized` for invalid signatures
- Scheduled readings with a timer trigger
- Multi-batch and multi-device dashboard
- SMS and email alerts alongside Telegram
- Move secrets into n8n credentials

---

## 📁 Repository Structure

```
medicold-chain/
├── README.md
├── workflows/
│   ├── 1-sensor-simulator.json
│   ├── 2-sensor-ledger.json
│   └── 3-ledger-verifier.json
└── docs/
    ├── screenshots/
    └── demo-link.md
```

---

## 👤 Author

Built by **Hana Ibrahim Sheik** as a cybersecurity + blockchain + IoT project for healthcare safety.

> 🔒 **Never commit real secrets.** Keep `YOUR_SECRET`, your Telegram token and your chat ID out of this repository.
