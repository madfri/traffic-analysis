# Traffic Feature Extractor & ML Toolkit

Extract flow-level, temporal, and routing features from PCAP files for machine learning analysis.

---

## Quick Start (with `uv`)

This project uses [`uv`](https://docs.astral.sh/uv/) for fast, reproducible Python package management.

### 1. Install `uv` (if you haven't)

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

### 2. Sync Dependencies

```bash
# Core dependencies only (Scapy, pandas, scikit-learn, etc.)
uv sync

# With all ML extras (XGBoost, HDBSCAN, matplotlib, seaborn)
uv sync --extra ml
```

No manual virtualenv activation needed — `uv` manages `.venv` automatically.

### 3. Extract Features from PCAP

```bash
# Single PCAP
uv run python extract_features.py capture.pcap -o flows.csv

# Directory of PCAPs (e.g., one link)
uv run python extract_features.py /data/link_a/ -o link_a.csv --label link_a

# With SPLT (Sequence of Packet Lengths & Times) for deep learning
uv run python extract_features.py capture.pcap -o flows.csv --splt 10
```

### 4. Train Models

```bash
# Supervised: Random Forest + XGBoost (requires labels)
uv run python train_model.py flows.csv --model rf

# Unsupervised: Anomaly detection
uv run python train_model.py flows.csv --model iforest

# Unsupervised: Clustering to discover traffic types
uv run python train_model.py flows.csv --model cluster

# Compare multiple links for similarity
uv run python train_model.py link_a.csv link_b.csv link_c.csv --model similarity

# Run everything
uv run python train_model.py flows.csv --model all --save-dir ./models
```

---

## Extracted Features (60+)

### Identity
- `src_ip`, `dst_ip`, `src_port`, `dst_port`, `protocol`, `ip_version`

### Volume & Timing
- `bidirectional_duration_ms`, `bidirectional_packets`, `bidirectional_bytes`
- `fwd_packets`, `bwd_packets`, `fwd_bytes`, `bwd_bytes`
- `flow_pkts_per_sec`, `flow_bytes_per_sec`

### Packet Size Statistics
- Bidirectional / Forward / Backward: `min_ps`, `max_ps`, `mean_ps`, `stddev_ps`

### Inter-Arrival Time (PIAT) Statistics
- Bidirectional / Forward / Backward: `min_piat_ms`, `max_piat_ms`, `mean_piat_ms`, `stddev_piat_ms`

### Burstiness
- `bidirectional_burstiness`, `src2dst_burstiness`, `dst2src_burstiness`
  - Computed as Coefficient of Variation: `stddev / mean` of PIAT

### Payload & Content
- `payload_entropy` (Shannon entropy, 0.0–8.0)
- `payload_ratio` (payload bytes / total bytes)

### TCP Flags
- `fwd_*_packets` / `bwd_*_packets` for FIN, SYN, RST, PSH, ACK, URG, ECE, CWR

### Routing / Path
- `ttl_min`, `ttl_max`, `ttl_mean`
- `mpls_label_depth`, `mpls_label_stack`
- `window_size_min`, `window_size_max`, `window_size_mean`, `window_size_std`

### Ratios
- `fwd_bwd_packet_ratio`, `fwd_bwd_byte_ratio`

### SPLT (Optional)
- `splt_pkt_size_0..N`, `splt_dir_0..N`, `splt_iat_ms_0..N`

---

## Recommended ML Models by Task

| Task | Recommended Model | When to Use |
|------|-------------------|-------------|
| **Traffic Classification** | **XGBoost** or **Random Forest** | You have labeled traffic types (e.g., HTTP, DNS, VPN). Tabular features work extremely well with tree ensembles. |
| **Anomaly Detection** | **Isolation Forest** | You want to find scans, DDoS, tunnels, or malware without labels. Assumes anomalies are rare (~5-10%). |
| **Traffic Clustering** | **HDBSCAN** | Discover natural traffic groups without knowing the number of classes. Handles noise much better than K-Means. |
| **Similarity Across Links** | **Cosine Distance on Normalized Means** | Compare if two network links carry similar traffic distributions. |
| **Deep Learning / Sequences** | **CNN-1D or LSTM** | Use if you extract `--splt N` sequences. Models packet length & timing patterns over flow lifetime. |

### Model Notes

- **Random Forest**: Best baseline. Robust, interpretable, gives feature importance. Start here.
- **XGBoost**: Often 2-5% higher accuracy than RF on traffic data. Slightly more tuning needed.
- **Isolation Forest**: Fast, scalable. Good first-pass anomaly detector. For production, consider autoencoders or deep SVM.
- **HDBSCAN**: Superior to K-Means for network flows because traffic naturally forms irregular-density clusters.

---

## Project Structure

```
.
├── extract_features.py    # PCAP → CSV feature extraction
├── train_model.py         # ML training & evaluation pipeline
├── pyproject.toml         # uv project config & dependencies
├── uv.lock               # Exact dependency lockfile (reproducible!)
└── README.md             # This file
```

---

## Adding Dependencies

```bash
# Add a core dependency
uv add nfstream

# Add an ML-only dependency
uv add --extra ml tensorflow

# Lock and sync
uv sync --extra ml
```

---

## Tips for Best Results

1. **Label your data**: If you know the traffic type per link or PCAP, pass `--label <name>` during extraction. This lets you train supervised models.
2. **Capture duration**: For temporal features (burstiness, IAT), capture at least 5-10 minutes of traffic per link.
3. **Flow timeout tuning**: Use `--idle-timeout 30` for short-lived traffic (DNS, scans). Use `--idle-timeout 300` for long-lived flows (video, VPN).
4. **Scale matters**: Tree-based models (RF/XGBoost) do not require feature scaling. Distance-based models (clustering, SVM, neural nets) do — the pipeline auto-scales for those.
5. **MPLS / BGP correlation**: MPLS labels are extracted per flow. For BGP path features, correlate `src_ip`/`dst_ip` prefixes with RouteViews/RIPE RIS data externally.
# traffic-analysis
