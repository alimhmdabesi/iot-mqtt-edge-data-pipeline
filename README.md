<div align="center">

# 🌐 An Integrated IoT-to-Cloud Data Pipeline
### Based on MQTT Messaging and Edge Computing

**Architecture and Qualitative Analysis**

[![Research](https://img.shields.io/badge/Type-Academic%20Research-2563eb?style=for-the-badge)](https://github.com/alimhmdabesi/iot-mqtt-edge-data-pipeline)
[![Domain](https://img.shields.io/badge/Domain-IoT%20%7C%20Edge%20Computing-0f766e?style=for-the-badge)](https://github.com/alimhmdabesi/iot-mqtt-edge-data-pipeline)
[![Protocol](https://img.shields.io/badge/Protocol-MQTT-7c3aed?style=for-the-badge)](https://mqtt.org/)

*A research-led exploration of MQTT communication and edge-side processing in an integrated IoT-to-cloud data pipeline.*

</div>

---

## 🧭 Table of Contents
- [📌 Project Overview](#-project-overview)
- [🎯 Research Motivation](#-research-motivation)
- [❓ Research Questions](#-research-questions)
- [🧩 Reference Architecture](#-reference-architecture)
- [🔍 Main Components](#-main-components)
- [💡 Key Takeaways](#-key-takeaways)
- [🧪 Methodology and Scope](#-methodology-and-scope)
- [📁 Repository Contents](#-repository-contents)
- [📚 How to Cite](#-how-to-cite)
- [📝 Notes for Readers](#-notes-for-readers)
- [📄 License](#-license)
- [👤 Author](#-author)

---

## 📌 Project Overview

This repository contains the research paper, its accompanying presentation, and supporting material for an architecture-centered study of an integrated **Internet of Things (IoT)-to-cloud data pipeline**.

The architecture examines how IoT devices publish telemetry through **MQTT**, how selected processing tasks can be performed closer to data sources at the **network edge**, and how information can then move through a cloud MQTT broker, backend ingestion service, time-series database, and API to a dashboard.

The study combines a **narrative literature review** with **qualitative architectural analysis**. It focuses on communication guarantees, edge processing, data movement, latency, bandwidth, reliability, and deployment considerations.

> **In a nutshell:** the project explores how an edge tier can complement MQTT-based communication in an IoT-to-cloud pipeline—and under which conditions the expected benefits may or may not materialize.

## 🎯 Research Motivation

As IoT deployments grow, continuously forwarding all device data to centralized cloud services can raise practical concerns around:

- ⏱️ **Latency:** the time required for data to travel to cloud services and for a response to return.
- 🌐 **Bandwidth:** the amount of telemetry that must traverse the network uplink.
- ⚙️ **Processing placement:** deciding which operations should run near devices and which belong in the cloud.
- 🔄 **Reliability:** handling temporary connectivity loss and preserving data for later delivery.
- 🔐 **Security:** protecting communication links and controlling access across different parts of the pipeline.

The paper examines an edge-augmented architecture as one way to address these concerns. Its benefits are treated as **conditional on deployment design**, rather than automatic properties of adding an edge layer.

## ❓ Research Questions

| ID | Research question |
|:---:|---|
| **RQ1** | How can MQTT provide lightweight and reliable communication in IoT architectures, and what are the limits of the guarantees it provides? |
| **RQ2** | Under which conditions does introducing an edge tier reduce latency and bandwidth consumption in an MQTT-based pipeline, and what preconditions and limits follow from an analytical decomposition? |
| **RQ3** | What benefits and residual limitations does an integrated IoT-to-cloud architecture exhibit across the evaluation criteria, and which benefits are conditional on deployment engineering rather than inherent? |

## 🧩 Reference Architecture

The pipeline studied in the paper connects device-side telemetry collection to cloud-side storage and visualization, while also accounting for a reverse command path.

<div align="center">

![Integrated IoT-to-cloud data pipeline](figures/architecture.png)

**Figure 1. Integrated IoT-to-cloud data pipeline**

</div>

**How to read the diagram**

- **Solid arrows** represent the telemetry (uplink) path.
- **Dashed arrows** represent the downlink control path.
- TLS terminates at the edge broker for the device–edge link and at the cloud broker for the bridge link.
- The bridge contains the deployment-engineered durable local buffer, supporting store-and-forward behavior and backfill after reconnection.
- Downlink commands travel back through the cloud broker, bridge, and edge broker to the actuators.

### 🔁 Data-flow stages

1. **Acquisition and publishing** — devices collect measurements and publish telemetry.
2. **Edge subscription and processing** — edge-side services subscribe to messages and perform selected processing.
3. **Uplink bridging** — messages are forwarded from the edge environment toward the cloud.
4. **Backend ingestion and persistence** — backend services ingest data and persist it in storage.
5. **Presentation and alerting** — APIs and dashboards expose information for monitoring.
6. **Downlink control** — commands return from cloud-side services toward actuators.

## 🔍 Main Components

| Component | Role in the architecture |
|---|---|
| 📟 **IoT devices** | Acquire sensor measurements and publish telemetry. |
| 📨 **Edge MQTT broker** | Handles device-side publish/subscribe communication. |
| ⚙️ **Edge processing engine** | Performs selected processing close to the data source. |
| 🌉 **MQTT bridge** | Connects edge-side messaging to the cloud-side broker and supports buffered forwarding. |
| ☁️ **Cloud MQTT broker** | Receives messages forwarded from the edge environment. |
| 🧰 **Backend ingestion service** | Receives and processes incoming data for persistence. |
| 🗄️ **Time-series database** | Stores time-indexed telemetry. |
| 📊 **API and dashboard** | Makes stored information available for visualization and monitoring. |
| 🎛️ **Actuators** | Receive commands through the downlink control path. |

## 💡 Key Takeaways

### 📨 MQTT: delivery guarantees have limits

The weakest hop can constrain the guarantee across a multi-hop delivery chain. The paper discusses the minimum-of-endpoints QoS rule and emphasizes that protocol-level exactly-once delivery does not, by itself, guarantee exactly-once processing in the application. Application-level idempotent processing remains important.

### ⚙️ Edge: processing must add value

An edge tier is useful when it performs meaningful local operations such as filtering or buffering. If it simply forwards all data without useful processing, the architecture may add complexity without realizing the intended edge-related benefits.

### 🛠️ Pipeline: benefits depend on engineering

The expected benefits are not automatic. They depend on deployment choices such as durable local buffering, appropriate topic and QoS design, and explicit security configuration.

### ✅ Four deployment rules highlighted by the paper

| Design area | Rule |
|---|---|
| Message delivery | Configure **QoS per message class**. |
| Connectivity outages | Provide a **durable edge buffer**. |
| Communication security | Use **TLS and topic-level access control (ACL)**. |
| Data consistency | Use **versioned schemas**. |

## 🧪 Methodology and Scope

The work combines:

- Narrative literature review.
- Qualitative architectural analysis.
- Comparative analysis of protocol and system approaches.
- Discussion of MQTT Quality of Service (QoS) and delivery semantics.
- Assumption-bounded analytical models for local edge response latency, end-to-end dashboard latency, and uplink bandwidth.
- Derivation of conditional engineering guidance from the reviewed literature and architectural analysis.

> **Research scope:** This is an architecture-centered review and qualitative analysis. It does not report new experimental measurements, introduce a new communication protocol, or claim a newly invented algorithm. The integration of MQTT and edge computing is not presented as a novel discovery.

The paper's qualitative comparisons are the author's synthesis, not experimental benchmark results. Any performance benefits discussed depend on the assumptions and deployment conditions described in the study.

## 📁 Repository Contents

```text
iot-mqtt-edge-data-pipeline/
├── README.md
├── paper/
│   └── An-Integrated_IoT-to-Cloud_Data_Pipeline_Based_on_MQTT_Messaging_and_Edge_Computing.pdf
├── presentation/
│   └── IoT_MQTT_Edge_Presentation.pptx
├── figures/
│   └── architecture.png
└── references/
    └── REFERENCES.md
```

| Resource | Description |
|---|---|
| 📄 [`Research Paper`](paper/An-Integrated_IoT-to-Cloud_Data_Pipeline_Based_on_MQTT_Messaging_and_Edge_Computing.pdf) | Full research paper (10 pages), covering the literature review, MQTT communication, edge computing, integrated architecture, analysis, and conclusions. |
| 🎤 [`Presentation`](presentation/IoT_MQTT_Edge_Presentation.pptx) | 15-slide presentation accompanying the paper. |
| 🖼️ [`Architecture Diagram`](figures/architecture.png) | Figure 1, extracted from the paper at 3000 × 1600 px. |
| 📚 [`References`](references/REFERENCES.md) | Reference list of 21 works (2008–2026), reproduced from the paper, with DOIs where available. |

## 📚 How to Cite

If you refer to this work, you may use the following BibTeX entry:

```bibtex
@misc{abesi2026iotmqtt,
  author       = {Ali Mohammad Abesi},
  title        = {An Integrated IoT-to-Cloud Data Pipeline Based on MQTT Messaging and Edge Computing: Architecture and Qualitative Analysis},
  year         = {2026},
  month        = {autumn},
  institution  = {Department of Computer Engineering, Iran University of Science and Technology},
  address      = {Tehran, Iran},
  url          = {https://github.com/alimhmdabesi/iot-mqtt-edge-data-pipeline}
}
```

## 📝 Notes for Readers

- The qualitative comparisons in the paper (including Table III) represent the author's synthesis; they are not experimental results.
- Numeric values used illustratively in the presentation—for example, the bandwidth example on slide 4—are assumed for demonstration and are not measured data.
- The paper identifies measuring the filtering ratio and the overhead terms in Equation (3) under real deployment conditions as future work.

## 📄 License

No open-source license has been declared for this repository. The paper, presentation, and figures are the author's research materials. Please contact the author before redistributing or reusing these materials beyond fair academic citation.

## 👤 Author

**Ali Mohammad Abesi**  
Department of Computer Engineering  
Iran University of Science and Technology  
Tehran, Iran

**Academic term:** Autumn 2026

---

<div align="center">

**⭐ Thank you for visiting this research repository!**

*Exploring the intersection of IoT communication, edge computing, and cloud data pipelines.*

</div>
