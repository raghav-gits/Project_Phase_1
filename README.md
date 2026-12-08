# Graph Convolutional Network Based Framework for Detection of Lateral Movement in Enterprise Networks from Real-Time NetFlow Data

A streaming, payload-agnostic detection pipeline that converts raw NetFlow/IPFIX telemetry into explainable Security Operations Center (SOC) incidents. Enterprise traffic is modelled as a time-windowed directed host-communication graph, and a Graph Convolutional Network (GCN) with a direction-aware edge classifier scores every flow for lateral-movement risk.

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [System Architecture](#system-architecture)
- [Pipeline Stages](#pipeline-stages)
- [Feature Engineering](#feature-engineering)
- [Model Details](#model-details)
- [Performance](#performance)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [Author](#author)

---

## Overview

Lateral movement is the stage of an attack in which an adversary pivots from one compromised host to others, typically abusing legitimate remote-administration protocols. Because this traffic often looks like normal administration, per-flow rules and signature-based tools struggle to catch it.

This project addresses the problem from a graph perspective. Each host is a node, each flow is a directed edge, and the model learns how a host's behaviour and its neighbourhood together distinguish an attacker's pivot from a legitimate administrative server. Detection relies only on flow metadata, so no packet payloads are decrypted or inspected.

## Key Features

- **Real-time streaming ingestion** from Apache Kafka using overlapping sliding windows
- **Directed host-communication graphs** built with NumPy and SciPy sparse structures
- **Lateral-movement-specific features**, including time-ordered administrative chain depth
- **Two-layer spatial GCN** (PyTorch Geometric) for neighbourhood-aware host embeddings
- **Direction-aware edge classifier** that preserves attacker-to-victim directionality
- **Explainable SOC incidents** with top contributing feature deviations
- **Concept-drift monitoring** using Population Stability Index (PSI) and analyst feedback for automatic recalibration and retraining
- **Decoupled, modular Python services** for easy experimentation and production deployment

## System Architecture

The system is a decoupled, seven-stage streaming pipeline:

```
 NetFlow v9 / IPFIX
        │
        ▼
┌─────────────────────────────┐
│ 1. Kafka Ingestion +        │   60 s window, 10 s stride
│    Sliding-Window Buffering │
└──────────────┬──────────────┘
               ▼
┌─────────────────────────────┐
│ 2. Directed Graph           │   G_t = (V_t, E_t)
│    Construction             │
└──────────────┬──────────────┘
               ▼
┌─────────────────────────────┐
│ 3. Node & Edge Feature      │   X_V, X_E
│    Engineering              │
└──────────────┬──────────────┘
               ▼
┌─────────────────────────────┐
│ 4. 2-Layer Spatial GCN      │   node embeddings z_u, z_v
└──────────────┬──────────────┘
               ▼
┌─────────────────────────────┐
│ 5. Direction-Aware Edge     │   risk score per flow
│    Classification (MLP)     │
└──────────────┬──────────────┘
               ▼
┌─────────────────────────────┐
│ 6. Alert Consolidation &    │   explainable incidents
│    SOC Incident Generation  │
└──────────────┬──────────────┘
               ▼
┌─────────────────────────────┐
│ 7. Drift Monitoring &       │   PSI + analyst feedback
│    Feedback Retraining      │
└─────────────────────────────┘
```

## Pipeline Stages

### 1. Telemetry Ingestion and Sliding-Window Buffering

Routers, switches, and firewalls export NetFlow v9 / IPFIX records to an Apache Kafka bus. A Python ingestion service consumes them and groups records into overlapping windows (**Δ = 60 s**, **stride s = 10 s**), preserving temporal continuity across window boundaries while keeping latency low.

### 2. Directed Host-Communication Graph Construction

For each active window, a graph-builder service creates a directed graph `G_t = (V_t, E_t)` using NumPy and SciPy sparse adjacency structures.

- **Nodes:** active internal hosts (workstations, application servers, domain controllers) plus two aggregate external nodes for inbound and outbound internet traffic
- **Directed edges:** aggregated or individual flows `(u → v)` capturing communication direction between source and destination hosts

### 3. Behavioural Node and Edge Feature Engineering

Modular Python routines compute features targeting remote-administration abuse without inspecting payloads. See [Feature Engineering](#feature-engineering).

### 4. Neighbourhood Representation Learning

The window graph `(A_t, X_V)` is passed into a two-layer spatial GCN. Using symmetric degree normalisation, each host aggregates behavioural signals from its immediate and 2-hop neighbours to produce dense embeddings `z_u` and `z_v`.

### 5. Direction-Aware Edge Classification

A PyTorch MLP edge head concatenates the source embedding, destination embedding, and flow feature vector:

```
h_uv = [ z_u ‖ z_v ‖ x_f ]
```

It outputs a lateral-movement risk probability `ŷ_uv ∈ [0, 1]` for every flow. Training uses class-weighted cross-entropy (or focal loss) with adversarial evasion augmentation to handle the severe benign-to-malicious class imbalance.

### 6. Alert Consolidation and Explainable SOC Incident Generation

Edges above the calibrated detection threshold are passed to an alert service that correlates related flows across consecutive windows and shared pivot hosts into unified incidents. Each incident lists its top contributing feature deviations (for example, a spike in peer novelty, chain depth ≥ 2, or anomalous RDP/SMB fan-out) so analysts can triage quickly.

### 7. Concept-Drift Monitoring and Feedback Retraining

Analyst dispositions (true positive vs. false positive) and feature distribution shifts, measured via **Population Stability Index (PSI)**, feed a drift monitor. When PSI breaches its stability threshold or rejection rates rise, the pipeline recalibrates classification thresholds and triggers incremental fine-tuning on updated enterprise traffic.

## Feature Engineering

Remote-administration ports monitored:

| Protocol | Port(s)     |
|----------|-------------|
| SMB      | 445         |
| WMI      | 135         |
| RDP      | 3389        |
| WinRM    | 5985 / 5986 |
| SSH      | 22          |

**Node (host) features, `X_V`**

- Inbound and outbound degree
- Distinct destination fan-out
- Administrative-port initiation count
- Byte transfer mean and variance
- Failed / short-connection ratio
- Peer novelty against trailing host history
- Cold-start flag
- One-hot device role
- **Time-ordered chain depth:** the longest time-respecting administrative hop sequence terminating at the host

**Edge (flow) features, `X_E`**

- TCP protocol indicator
- Administrative destination port flag
- Log-duration
- Directional byte and packet counts
- TCP flag bitmask count
- Mean packet size
- Byte rate
- New source-destination pair novelty

## Model Details

| Component            | Configuration                                             |
|----------------------|-----------------------------------------------------------|
| GCN depth            | 2 spatial graph-convolution layers                        |
| Hidden units         | 32                                                        |
| Activation           | ReLU                                                      |
| Dropout              | 0.3                                                       |
| Normalisation        | Symmetric degree: D̃^(-1/2) Ã D̃^(-1/2)                    |
| Edge head            | MLP over `[z_u ‖ z_v ‖ x_f]`                              |
| Loss                 | Class-weighted cross-entropy (or focal loss)              |
| Augmentation         | Adversarial evasion augmentation                          |

## Performance

| Metric                  | Result                         |
|-------------------------|--------------------------------|
| Throughput              | 500,000 flows per window       |
| Processing time         | ~0.38 s per window             |
| Hardware                | 2 CPU cores                    |

## Tech Stack

- **Language:** Python
- **Streaming:** Apache Kafka
- **Data and graph processing:** NumPy, SciPy (sparse matrices)
- **Deep learning:** PyTorch, PyTorch Geometric
- **Dashboard:** Streamlit
- **Input telemetry:** NetFlow v9 / IPFIX

## Project Structure

> Update this section to match your repository layout.

```
.
├── ingestion/          # Kafka consumer and sliding-window buffering
├── graph/              # Directed graph construction
├── features/           # Node and edge feature engineering
├── models/             # GCN encoder and edge classifier
├── alerts/             # Alert consolidation and SOC incident generation
├── monitoring/         # PSI drift monitor and retraining loop
├── dashboard/          # Streamlit dashboard
├── requirements.txt
└── README.md
```

## Getting Started

### Prerequisites

- Python 3.9+
- Apache Kafka (running broker for streaming mode)
- PyTorch and PyTorch Geometric

### Installation

```bash
git clone <your-repository-url>
cd <your-repository-folder>

python -m venv venv
source venv/bin/activate        # On Windows: venv\Scripts\activate

pip install -r requirements.txt
```

### Running the Pipeline

```bash
# 1. Start the Kafka broker and create the NetFlow topic
# 2. Start the pipeline services
python main.py

# 3. Launch the dashboard
streamlit run app.py
```

> Replace the file names above with your actual entry points.

## Configuration

| Parameter          | Default | Description                                  |
|--------------------|---------|----------------------------------------------|
| `WINDOW_SECONDS`   | 60      | Sliding-window duration                      |
| `STRIDE_SECONDS`   | 10      | Window advance interval                      |
| `HIDDEN_UNITS`     | 32      | GCN hidden dimension                         |
| `DROPOUT`          | 0.3     | Dropout rate                                 |
| `PSI_THRESHOLD`    | -       | Drift threshold that triggers recalibration  |

## Author

**Gururaghav V**

---

*This project analyses flow metadata only. No packet payloads are decrypted or inspected.*
