# AISG Security Operations Center

AISG (AI Security Grid) is a cyber-security and fault-detection system for numerical relays on a smart grid. It trains models on three-phase voltage waveforms, keeps each relay’s raw measurements local with federated learning, and uses Krum’s defense to drop Byzantine (malicious) model updates before they poison the shared model.

The repository has two parts:

- **`AISG_EL.ipynb`** — the research notebook. It loads the voltage dataset, trains LSTM, GRU, and GRU+CNN classifiers, runs federated averaging, and measures those models under noise injection, bias injection, and a scaled-weight Byzantine attack.
- **This dashboard** — a security-operations-center interface for the same idea: a 13-node grid, live relay health, federated-learning metrics, security logs, and a Krum defense panel that can simulate an attack.

The dashboard does not call TensorFlow. `src/services/api.ts` simulates the backend in the browser and replays the behavior and headline metrics from the notebook. Refreshing the page resets that simulation. A longer walkthrough of every panel is in `MODEL_AND_OPERATION_GUIDE.txt`.

## Workflow

```mermaid
flowchart TB
  RAW["Three-phase voltage records<br/>1024 timesteps, phases A B C"]
  RAW --> FAULT["Faulty samples, 3872, label 1"]
  RAW --> HEALTH["Healthy samples, 352, label 0"]
  FAULT --> SPLIT["Stratified split, 80 percent train"]
  HEALTH --> SPLIT
  SPLIT --> TRAIN["Train set, 3379 samples"]
  SPLIT --> TEST["Test set, 845 samples"]

  TRAIN --> LSTM["LSTM, two layers of 64"]
  TRAIN --> GRU["GRU, two layers of 64, dropout 0.3"]
  TRAIN --> CNN["GRU plus CNN, Conv1D 64, pool 2"]
  LSTM --> HEAD["Sigmoid output, healthy 0 or faulty 1"]
  GRU --> HEAD
  CNN --> HEAD

  GRU --> PART["Split training rows across 10 clients"]
  PART --> LOCAL["Local training, 2 epochs, batch 32"]
  LOCAL --> UP["Upload model weights only"]

  UP --> HONEST["Honest client updates"]
  UP --> MAL["Byzantine clients, 2 of 10, weights times -10"]
  HONEST --> FEDAVG["FedAvg, average weighted by sample count"]
  MAL --> DIST["Pairwise Euclidean distance"]
  DIST --> SCORE["Krum score from nearest neighbors"]
  SCORE --> KEEP["Keep the closest 7 clients"]
  SCORE --> EXCL["Drop distant updates"]
  KEEP --> GKRUM["Global GRU protected by Krum"]
  FEDAVG --> GPLAIN["Global GRU from plain FedAvg"]

  TEST --> NOISE["Noise attack on 10 percent of features"]
  TEST --> BIAS["Bias attack, constant offset on 10 percent"]
  NOISE --> CENTRAL["Central GRU evaluated under attack"]
  BIAS --> CENTRAL
  NOISE --> FEDTEST["Federated GRU evaluated under attack"]
  BIAS --> FEDTEST

  GKRUM --> DEC{"Fault decision"}
  GPLAIN --> DEC
  CENTRAL --> DEC
  FEDTEST --> DEC

  DEC --> ALARM["Operator alarm"]
  DEC --> TRIP["Protection trip"]
  DEC --> MAINT["Maintenance log"]
  DEC --> SOC["Security operations dashboard"]

  SOC --> TOPO["13-bus network topology"]
  SOC --> FLVIEW["Federated learning rounds"]
  SOC --> LOGS["Security logs"]
  SOC --> RELAY["Relay health charts"]
  SOC --> KRUMPANEL["Krum simulator and sensitivity"]
```

The notebook executes the training path. The dashboard replays the same decisions: attack injection, Krum filtering, and the relay views on the right.

## What problem it addresses

Numerical relays detect faults and trip protection equipment. On a modern grid those relays also see distributed energy resources (solar, wind, storage) and they exchange data that an attacker can corrupt.

Two failure modes are studied here:

1. **Data-level attacks.** Noise or a constant bias is added to voltage samples, so a model trained in one place misclassifies faults.
2. **Model-level (Byzantine) attacks.** A few relays join federated training and send scaled or inverted weights, trying to drag the global model off course.

Federated averaging keeps raw waveforms on the relay. Krum then compares client updates by Euclidean distance and aggregates only the ones that agree with each other.

## Dataset

Waveforms are three-phase voltage traces (phases A, B, and C), stored as NumPy arrays and loaded in the notebook from Google Drive.

| Set | Shape | Meaning |
| --- | --- | --- |
| Faulty | 3,872 × 1,024 × 3 | Label `1` |
| Healthy | 352 × 1,024 × 3 | Label `0` |
| Train (80%, stratified) | 3,379 × 1,024 × 3 | |
| Test (20%, stratified) | 845 × 1,024 × 3 | |

Each sample is 1,024 timesteps and 3 phases. The set is heavily skewed toward faults (about 11 faulty samples for every healthy one). That imbalance is why several runs report very high recall: the model rarely misses a fault, and precision is the number that shows how often a “fault” call is correct.

## Models

All three networks are Keras `Sequential` models. They are compiled with Adam and binary cross-entropy, and they report accuracy, precision, and recall. The output is a sigmoid unit: healthy (`0`) or faulty (`1`).

**LSTM (centralized baseline)**

- LSTM 64, return sequences
- LSTM 64
- Dropout and a dense sigmoid output

**GRU (the model used for federated training)**

- GRU 64, return sequences
- Dropout 0.3
- GRU 64
- Dropout 0.3
- Dense sigmoid

**GRU+CNN (hybrid)**

- Conv1D, 64 filters, kernel size 3, ReLU
- Max pooling, size 2
- The same two GRU blocks and dropout as the GRU model
- Dense sigmoid

Federated experiments use the GRU. The GRU+CNN is trained as a stronger centralized feature extractor; the notebook’s attack comparison is reported on the GRU.

## Federated learning

The notebook simulates **Federated Averaging (FedAvg)** with these settings:

- 10 clients
- 10 communication rounds
- 2 local epochs per round
- Batch size 32
- Training data split into non-overlapping client subsets

Each round the server sends the global weights, every client trains on its own samples, and the server replaces the global model with a sample-weighted average of the client weights:

`global = Σ (n_i / N) × client_i`

`n_i` is the number of samples on client `i`, and `N` is the total. Only weights move. The voltage records stay on the client.

The dashboard’s federated-learning panel shows a simplified live view of this loop: round progress out of 10, accuracy, precision, recall, loss, and client counts. In the simulation those counts are **9 active clients and 2 Byzantine clients**, which is the operations view, not a second training run.

## Attacks

Three attacks are defined in the notebook and can be triggered from the dashboard’s Krum panel.

| Attack | Where it hits | What it does |
| --- | --- | --- |
| Noise injection | Test waveforms | Gaussian noise on 10% of features. In the notebook the noise standard deviation is 10,848.64. |
| Bias injection | Test waveforms | A constant offset on 10% of features. In the notebook that offset is 0.37, about 10% of the test-set mean. |
| Scaled Byzantine | Client weights during FedAvg | 2 of 10 clients multiply their weights by −10 before sending them. |

Noise and bias are data attacks. They imitate false measurements arriving at a relay. The scaled attack is a training attack: the measurements can be honest while the uploaded model update is not.

## Results from the notebook

Numbers below are the evaluation figures written up in `AISG_EL.ipynb`. They are test-set accuracy, precision, and recall.

**Noise injection**

| Model | Accuracy | Precision | Recall |
| --- | ---: | ---: | ---: |
| Central GRU | 10.30% | 100% | 2.19% |
| Federated GRU | 76.57% | 93.91% | 79.61% |

The central model collapses. High precision with very low recall means it almost stops calling faults.

**Bias injection**

| Model | Accuracy | Precision | Recall |
| --- | ---: | ---: | ---: |
| Central GRU | 11.24% | 100% | 3.23% |
| Federated GRU | 94.91% | 94.85% | 99.87% |

**Byzantine attack (2 clients, weights scaled by −10)**

| Model | Accuracy | Precision | Recall |
| --- | ---: | ---: | ---: |
| Federated GRU, plain FedAvg | 95.03% | 94.86% | 100% |
| Federated GRU with Krum | 91.72% | 91.72% | 100% |

On this particular scaled attack, plain FedAvg scored higher than Krum. Both still kept perfect recall. The notebook treats that as a reason to tune Krum (how many clients are kept, how strong the scaling is, how many clients are malicious), not as proof that defense is unnecessary. Krum is the mechanism that can reject an update once the malicious weights actually sit far from the honest cluster.

The dashboard’s starting accuracy (91.72%) is the Krum result from this table.

## Krum’s defense

Krum scores each client by how close its update is to the other updates.

1. Flatten every client’s weights and compute pairwise Euclidean distances.
2. For each client, sum the distances to its nearest neighbors (the closest `n − f − 2` others, where `n` is the number of clients and `f` is the number assumed Byzantine).
3. Keep the clients with the lowest scores. In the notebook that is `n − f − 1` clients: 7 kept when 2 of 10 are Byzantine.
4. Average only the kept updates.

A client whose weights were multiplied by −10 lands far from the honest cluster, so its score is large and it is left out of the average.

On the dashboard the same idea is exposed as a sensitivity slider from 0.1 to 1.0 (default 0.7). The simulated threshold is `100 × sensitivity`. A node whose distance is above that threshold is excluded and the controller log explains why. Lower sensitivity filters more aggressively.

## From a model output to a relay action

The classifier’s binary decision is meant to sit inside relay logic:

- **Faulty** can raise an operator alarm, act as a trip condition, or be logged as a maintenance signal.
- **Healthy** leaves the protection scheme in normal service.

The notebook’s closing section also includes a small IEEE 13-bus controller (bus list, fault type, and a Krum “self-heal” action) and a relay-health check that compares a client update with the Krum global weights.

## Dashboard

Run it locally, then use the sidebar. The attack banner stays visible above the active view. Colors follow a control-room palette: neon green `#00ff41` for healthy, amber `#ffb800` for a physical fault, red `#ff0040` for an attack. Panels refresh about every 2 seconds. Technical values use a monospace face.

**Network topology.** Thirteen nodes in an IEEE 13-bus style layout: main grid, loads, solar PV, wind, and storage, some AC three-phase and some DC. Select a bus to see phase or DC voltage, temperature, latency, and health.

**Federated learning status.** Current round out of 10, accuracy, precision, recall, loss, and charts of those metrics across rounds.

**Security logs.** Events tagged attack, defense, fault, self-heal, or info, with severity and filters.

**Relay health.** Counts of healthy, faulted, and Byzantine nodes, then per-node charts for voltage, thermal, and latency. The data model also tracks relay-style fields (trip count, firmware, protection scheme, encryption, GRU status, transfer-learning status) used by the health and defense views.

**Krum defense.** Sensitivity slider, attack simulator (noise, bias, or scaled), a node heatmap, the distance table, how many clients are kept, which nodes were excluded, and a plain-language controller log.

**Attack monitor.** Turns red and pulses while a simulated Byzantine attack is active, and lists the attack type and affected nodes.

To try the loop: open Krum Defense, pick an attack, click Simulate, then watch the banner, the logs, and the topology. Stop restores the nodes.

## Tech stack

| Layer | Choice |
| --- | --- |
| Notebook | Python, NumPy, pandas, scikit-learn, TensorFlow/Keras, Matplotlib. Run in Google Colab with a GPU runtime. |
| Dashboard | React 18, TypeScript, Vite, Tailwind CSS, Recharts, Lucide icons |

## Project layout

```
AISG_EL.ipynb                  Notebook: data, models, federated training, attacks
MODEL_AND_OPERATION_GUIDE.txt  Longer operator guide for the dashboard
index.html
package.json
vite.config.ts
tailwind.config.js
src/
├── App.tsx
├── main.tsx
├── index.css
├── components/
│   ├── Dashboard.tsx                 Shell, sidebar, attack banner
│   ├── NetworkTopology.tsx           13-node grid
│   ├── FederatedLearningStatus.tsx   Round metrics and charts
│   ├── SecurityLogs.tsx              Filterable event log
│   ├── RelayHealthMonitor.tsx        Per-node health charts
│   ├── ByzantineDefender.tsx         Krum controls and simulator
│   └── AttackMonitor.tsx             Live attack banner
├── services/
│   └── api.ts                        In-browser simulation of the ML backend
└── types/
    └── index.ts                      Relay, attack, Krum, and learning types
```

`node_modules` is not part of the project. Install dependencies with npm.

## Run the dashboard

Requirements: Node.js 18 or newer, and a current Chrome, Firefox, Edge, or Safari.

```bash
npm install
npm run dev
```

Vite prints a local URL, usually `http://localhost:5173`.

```bash
npm run build
npm run preview
```

`build` typechecks with TypeScript and writes a production bundle. `preview` serves that bundle.

## Run the notebook

Open `AISG_EL.ipynb` in Google Colab, attach the Drive folder that contains the healthy and faulty voltage arrays, and run the cells from the top. The first cells mount Drive and set `DATA_PATH`. Later cells expect `X_faulty` and `X_healthy` with shape `(samples, 1024, 3)`. Training the LSTM and the federated GRU loops is the slow part; a GPU runtime is what the notebook was written for.

## Wiring a real backend later

`src/services/api.ts` is the only seam. Replace its methods with HTTP or WebSocket calls and keep the types in `src/types/index.ts`. A matching service would need node status, federated-learning metrics, security logs, per-node health history, attack simulation, and the Krum sensitivity setting. Until that exists, the page is a faithful operations view of the study, not a live training server.
