# An Integrated IoT-to-Cloud Data Pipeline Based on MQTT Messaging and Edge Computing

**Architecture and Qualitative Analysis**

Ali Mohammad Abesi · Department of Computer Engineering · Iran University of Science and Technology · Autumn 2026

This repository hosts the research paper, the accompanying conference-style presentation, and supporting materials for an architecture-centered study of an integrated IoT-to-cloud data pipeline in which devices publish telemetry over MQTT, computationally significant processing is placed at the network edge, and data flows through a cloud MQTT broker, a backend ingestion service, a time-series database, and an API into a dashboard.

## Repository Structure

```text
iot-mqtt-edge-data-pipeline/
├── README.md                                  ← You are here
├── paper/
│   └── An-Integrated_IoT-to-Cloud_Data_Pipeline_Based_on_MQTT_Messaging_and_Edge_Computing.pdf
├── presentation/
│   └── IoT_MQTT_Edge_Presentation.pptx        ← 15-slide talk based on the paper
├── figures/
│   └── architecture.png                        ← Fig. 1, extracted from the paper
└── references/
    └── REFERENCES.md                           ← Full reference list, reproduced from the paper
```

## About the Paper

The study combines a narrative literature review with qualitative architectural analysis. It reports **no new experimental measurements**; every factual claim is attributed to verified published sources, and the authors' own synthesis is explicitly labeled as such throughout the paper.

A research gap documented across the reviewed corpus — protocol studies, edge surveys, and system deployments that treat MQTT delivery semantics and pipeline-level guarantees in isolation — motivates three research questions:

- **RQ1** — How can MQTT provide lightweight and reliable communication in IoT architectures, and what are the limits of the guarantees it provides?
- **RQ2** — Under which conditions does introducing an edge tier reduce latency and bandwidth consumption in an MQTT-based pipeline, and what preconditions and limits follow from an analytical decomposition?
- **RQ3** — What benefits and residual limitations does an integrated IoT-to-cloud architecture exhibit across the evaluation criteria, and which of its benefits are conditional on deployment engineering rather than inherent?

### Contributions

The paper's contribution is deliberately integrative rather than instrumental, and is fourfold:

1. **C1 — Critical comparative analysis.** A verified-bibliography comparison of protocol studies, edge surveys, and recent system work (Table I of the paper), from which the research gap is derived.
2. **C2 — Integrative reference architecture.** An explicit component-level architecture for the device-to-dashboard pipeline unifying the telemetry path, the reverse command path, two security domains, and outage behavior — an organization of established mechanisms, not new mechanisms.
3. **C3 — Analytical modeling.** Assumption-bounded first-order models of local edge response latency (Eq. 1), end-to-end dashboard latency (Eq. 2), and uplink bandwidth (Eq. 3) that make the preconditions of the edge tier's benefits explicit and double as a measurement plan.
4. **C4 — Design guidance.** Conditional engineering rules — per-message-class QoS, durable edge buffering, the limits of shared subscriptions, per-link authentication — distilled as auditable deployment requirements.

No new measurements, protocol, or algorithm are reported, and combining MQTT with edge computing is not claimed as novel.

### Reference Architecture

The pipeline studied in the paper:

![Integrated IoT-to-cloud data pipeline](figures/architecture.png)

*Fig. 1: Integrated IoT-to-cloud data pipeline. Solid arrows: telemetry (uplink); dashed arrows: downlink control path. TLS terminates at the edge broker (device–edge link) and at the cloud broker (bridge link). The bridge holds the deployment-engineered durable local buffer (store-and-forward with backfill on reconnect); downlink commands return through the cloud broker, the bridge, and the edge broker to the actuators.*

The stage-by-stage data flow comprises six stages: (1) acquisition and publishing, (2) edge subscription and processing, (3) uplink bridging, (4) backend ingestion and persistence, (5) presentation and alerting, and (6) downlink control.

### Key Takeaways

- **MQTT:** the weakest hop sets the guarantee — the minimum-of-endpoints QoS rule means a multi-hop delivery chain is only as strong as its weakest negotiated hop, and protocol-level exactly-once delivery must be complemented by application-level idempotent processing.
- **Edge:** the edge tier helps only with real filtering and buffering — if the edge merely forwards everything, the architecture degenerates to the cloud-centric case with added complexity.
- **Pipeline:** benefits are engineered, not automatic — durable local buffering, disciplined topic and QoS design, and explicit security configuration must be built into the deployment.

The paper distills four deployment rules: QoS per message class · durable edge buffer · TLS + topic ACL · versioned schemas.

## Contents in Detail

| Path | Description |
| --- | --- |
| [`paper/`](paper/) | The full research paper (PDF, 10 pages) — narrative literature review, MQTT communication analysis, edge computing discussion, the integrated pipeline, architectural analysis, and conclusions. |
| [`presentation/`](presentation/) | A 15-slide presentation covering the same material: cloud vs. edge comparison, the edge tier, bandwidth effects, MQTT broker semantics, QoS levels, protocol comparison, guarantee limits, the integrated pipeline, security domains, outage handling, latency equations, and takeaways. |
| [`figures/architecture.png`](figures/architecture.png) | The reference architecture diagram (Fig. 1), extracted at full resolution (3000 × 1600 px) from the paper PDF. |
| [`references/REFERENCES.md`](references/REFERENCES.md) | The complete reference list of 21 works (2008–2026), reproduced from the paper with DOIs where available. |

## How to Cite

```bibtex
@misc{abesi2026iotmqtt,
  author       = {Ali Mohammad Abesi},
  title        = {An Integrated IoT-to-Cloud Data Pipeline Based on MQTT Messaging and Edge Computing: Architecture and Qualitative Analysis},
  year         = {2026},
  month        = {autumn},
  institution = {Department of Computer Engineering, Iran University of Science and Technology},
  address      = {Tehran, Iran},
  url          = {https://github.com/alimhmdabesi/iot-mqtt-edge-data-pipeline}
}
```

*(Replace `alimhmdabesi` with the actual GitHub account this repository is published under.)*

## Notes for Readers

- The qualitative comparisons in the paper (e.g., Table III) are the author's synthesis, not experimental results, and are labeled as such in the original text.
- Illustrative numeric values used in the presentation (e.g., the bandwidth example on slide 4) are assumed for demonstration, not measured data.
- The paper's future work is to measure the filtering ratio and overhead terms of Eq. (3) in real deployments.

## License

No open-source license has been declared for this repository's contents. The paper, presentation, and figures are the author's research materials — please contact the author before redistributing or reusing them beyond fair academic citation.
