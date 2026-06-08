# Project 04: HD Map Construction & Crowdsourced Update
> 🌐 English | [中文 / Chinese](README.zh.md)

> Domain: Localization & Map | Priority: P0 (foundational base for urban/highway NOA) | Upstream/Downstream dependencies: Upstream [Perception 01 BEV / 02 Multi-Sensor Fusion / 03 Occupancy Network] [Localization 05 Multi-Source Fusion Localization] [Data Closed-Loop 11 DataEngine] [Auto-Labeling 12]; Downstream [Planning 07 Interactive Decision / 08 Trajectory Planning] [18 Highway & Urban NOA] [19 AVP] | Owning team: Map & Localization Center | Target mass-production/deployment time: T0 highway HD mass production 2025Q4, T0+9 urban "lite map" mass production 2026Q3, crowdsourced update closed loop fully launched 2026Q4

---

## 1. Project Overview & Value

### 1.1 Project Positioning

This project is responsible for building and continuously maintaining the **map base** that supports the company's progressive autonomous-driving (L2++→L4) deployment, covering three product forms:

- **HD Map (High-Definition Map)**: centimeter-level lane geometry and topology, traffic-facility semantics, used as a strong prior for highway NOA and closed/semi-closed scenarios (AVP).
- **"Lite Map" (Lightweight / Navigation-Prior Map)**: lane-level topology + key semantics + road skeleton, with reduced emphasis on point-by-point geometric accuracy, serving the urban NOA "heavy-perception + lite-map" route and lowering the freshness dependency on full HD.
- **SD Navigation Map (Standard-Definition)**: road-network-level topology, providing global routing and ODD boundary judgment.

The map is not a single static product, but a **"self-built collection-and-mapping + mass-production-vehicle crowdsourced update"** dual-engine closed loop: survey vehicles guarantee the high accuracy and authority of first-time map building, the mass-production fleet guarantees map freshness (Map Freshness), and the data closed-loop platform (Project 11) provides the industrialized pipeline for upload, aggregation, and change detection.

### 1.2 Core Value

| Value dimension | Description | Quantifiable benefit |
|---|---|---|
| Safety prior | Provides a strong prior for beyond-visual-range (BVR) and occluded scenarios for perception/localization, filling the camera/LiDAR line-of-sight blind spots | Takeover rate at complex intersections reduced by target ≥ 40% |
| Planning quality | Provides precise lane geometry/topology/speed limits/turns, improving lane-change decisions and intersection-passing smoothness | Urban NOA average miles per intervention (MPI) improved by ≥ 2.5× |
| Cost reduction | "Lite map + heavy perception" reduces full HD collection cost, crowdsourcing replaces professional re-survey | Per-city mapping marginal cost reduced by ≥ 70% |
| Freshness guarantee | Crowdsourced change detection compresses map update latency from "quarterly" to "day-level" | Map update latency ≤ 7 days (P90) |
| Compliance & control | Through partners with Grade-A surveying/mapping qualification + self-built desensitization engine, ensures data is legally and compliantly published | 100% compliant map publishing, 0 violation events |

### 1.3 Evolution Strategy (Heavy Map → Lite Map → Mapless)

```
Stage A (2025): Highway HD strong dependency  —— full-element HD, localization strong matching
Stage B (2026): Urban lite map               —— topology + key semantics, perception completes geometry
Stage C (2027): Heavy-perception near-mapless —— online mapping as primary, prior as only weak constraint/fallback
```

Design principle: **map capability is degradable, trimmable, and online-completable**. Even when the map is missing or stale, the system should be able to maintain a basic ODD through online mapping by perception (01/02/03), with the map degrading to a "confidence-weighted prior" rather than a hard dependency.

---

## 2. Technical Background & Current Status

### 2.1 Comparison of Mainstream Map Technology Routes

| Route | Representative approach | Geometric accuracy | Freshness | Cost | Perception dependency | Applicable scenario | Our choice |
|---|---|---|---|---|---|---|---|
| Full HD (professional collection) | Traditional map vendor centralized collection | 5–20cm | Low (month/quarter) | Very high | Low | Highway/elevated | Adopted for highway, unsustainable for urban |
| HD + crowdsourced update | Leading map vendor + vehicle-side upload | 10–30cm | Medium (week) | Medium | Medium | Highway + arterials | Highway core approach |
| Lite map + heavy perception | New-force urban NOA | Topology-level, geometry completed by perception | High (day) | Low | High | Whole urban area | Urban core approach |
| Online mapping (mapless) | End-to-end / online HD mapping | Real-time, no persistent geometry | Real-time | Very low storage | Very high | Long-tail/uncovered areas | Fallback + long-term main line |
| Crowdsourced pure-vision mapping | Mobileye REM-class | Lane-level | High | Low | High | Whole area | Borrow aggregation methodology |

### 2.2 Rationale for Selection

1. **Tiered hybrid, rather than betting on a single route**: highways are highly regular with stable geometry, so HD investment yields high returns; urban roads have frequent construction and complex elements, so full HD freshness is unsustainable — adopt "lite map + heavy perception".
2. **Crowdsourcing is the only sustainable solution for freshness**: professional survey vehicles cannot cover the national road network at day-level frequency; a million-strong mass-production fleet is a natural "sensor network".
3. **Compatible with the end-to-end (Project 09) route**: the lane topology produced by lite map/online mapping can serve as structured priors or reference ground truth for end-to-end models; the two are not mutually exclusive.
4. **Compliance-driven architecture**: China has strong regulation over the surveying qualification, data desensitization, and compliant publishing of HD maps; the architecture must keep the full "collection — processing — publishing — distribution" chain within the compliance boundary (see Chapter 11).

### 2.3 Alignment with the Company Tech Stack

- Vision-primary + LiDAR/4D millimeter-wave fusion → survey vehicles use LiDAR to guarantee HD geometric ground truth, mass-production vehicles use vision + 4D millimeter-wave for crowdsourced change detection, reducing cost.
- In-house domain controller + automotive-grade SoC dual-track → the Map Engine must simultaneously adapt to high-compute domain controllers (full HD) and mid-compute SoCs (lite map), providing a tiered runtime.
- Data-driven closed loop → crowdsourced change detection, aggregation, and quality inspection all connect to Project 11 DataEngine.

---

## 3. System Architecture

### 3.1 Overall Block Diagram

```
                         ┌──────────────────────────────────────────────┐
                         │   Compliance boundary (Grade-A surveying-      │
                         │   qualified partner domain)                    │
                         │                                                │
 ┌──────────────┐        │  ┌────────────────┐      ┌──────────────────┐ │
 │ Survey vehicle│ raw data│  │ Mapping        │      │ Desensitization / │ │
 │ (self-built)  ├────────┼─▶│ production      ├─────▶│ geo-offset engine │ │
 │ LiDAR+camera+ │        │  │ pipeline        │      │ (Geo-Encryption / │ │
 │ GNSS/INS+wheel│        │  │ (Mapping        │      │  Desensitization) │ │
 │ odometry      │        │  │  Pipeline)      │      └────────┬─────────┘ │
 └──────────────┘        │  └───────┬────────┘               │           │
                         │          │ HD/lite-map elements    │ compliant │
 ┌──────────────┐        │  ┌───────▼────────┐      ┌────────▼─────────┐ │
 │ Mass-prod fleet│ change │  │ Crowd aggreg-  │      │ Map publish /     │ │
 │ (crowdsourcing)│ upload │  │ ation & change ├─────▶│ version mgmt      │ │
 │ vision+4D mmW  ├────────┼─▶│ detection      │      │ (Tile/diff publish)│ │
 │ +GNSS+wheel    │        │  │ (Crowd         │      └────────┬─────────┘ │
 │ odometry       │        │  │  Aggregation)  │               │           │
 └──────────────┘        │  └────────────────┘               │           │
        │                └────────────────────────────────────┼───────────┘
        │ triggered upload                                    │ encrypted tile + diff package
        ▼                                                      ▼
 ┌──────────────────────┐                            ┌──────────────────────┐
 │ Data Closed-Loop 11   │◀── QA/labeling/mining ───▶│ Vehicle-side Map Engine│
 │ DataEngine            │                            │ (Runtime: tile load/  │
 │ (upload/mining/        │                            │  matching)            │
 │  auto-labeling 12)    │                            └──────────┬───────────┘
 └──────────────────────┘                                       │ lane geometry/topology/semantics/confidence
                              ┌──────────────────────────────────┼──────────────────┐
                              ▼                  ▼                ▼                  ▼
                       ┌────────────┐    ┌────────────┐   ┌────────────┐    ┌────────────┐
                       │ Localiz. 05│    │ Planning   │   │ Perception │    │ NOA 18/AVP │
                       │ map        │    │ 07/08      │   │ 01/02      │    │ 19         │
                       │ matching   │    │ routing/   │   │ prior      │    │            │
                       │            │    │ decision   │   │ fusion     │    │            │
                       └────────────┘    └────────────┘   └────────────┘    └────────────┘
```

### 3.2 Module Decomposition

| Module | Responsibility | Main inputs | Main outputs |
|---|---|---|---|
| Survey-vehicle mapping pipeline | Multi-sensor SLAM mapping, automatic element extraction, manual quality inspection | LiDAR point cloud, multi-camera images, GNSS/INS tightly-coupled trajectory | HD element layer (lanes, topology, facilities) |
| Crowdsourced aggregation engine | Multi-vehicle multi-pass observation alignment, probabilistic fusion, change detection | Semantic fragments/features uploaded by mass-production vehicles | Change events, aggregated geometry updates |
| Desensitization/geo-offset engine | National Bureau coordinate offset (GCJ-02), sensitive-element desensitization, accuracy compliance trimming | Mapping/aggregation products | Compliant tiles (distributable) |
| Map publishing & version management | Tile partitioning, version numbering, diff-package generation, gray-scale distribution | Compliant tiles | HD/lite-map tiles, diff update packages |
| Vehicle-side Map Engine | Tile loading/caching, map matching, confidence evaluation, degradation | Distributed tiles, localization pose, perception online mapping | Structured map view (to planning/localization) |
| Quality inspection & ground-truth platform | Automated QA rules + manual spot checks, comparison against ground truth | Products of each stage | Quality reports, admission gating |

### 3.3 Key Data Flows

1. **First-build flow (self-built)**: survey vehicle → SLAM mapping → automatic element extraction → manual QA → desensitization → publish HD tiles.
2. **Update flow (crowdsourced)**: mass-production vehicle detects inconsistency with local map → triggers lightweight upload (semantic fragments, not raw video) → cloud multi-vehicle aggregation → change confirmation → local re-mapping → desensitization → diff package distribution.
3. **Vehicle-side usage flow**: Map Engine prefetches tiles by localization position → jointly performs map matching with localization (05) → outputs lane geometry/topology/confidence to planning (07/08) and perception (01/02) for prior fusion.

---

## 4. Key Technologies & Algorithms

### 4.1 Survey-Vehicle Mapping: LiDAR-Inertial SLAM + Global Graph Optimization

- **Odometry front-end**: LiDAR-Inertial Odometry (LIO, based on LIO-SAM / FAST-LIO2 ideas), IMU pre-integration + point-cloud features (edge/plane features) scan-to-map registration.
- **Loop closure detection**: Scan Context / descriptor retrieval + ICP fine registration, eliminating trajectory drift.
- **Global back-end**: **factor graph optimization (Factor Graph, GTSAM iSAM2)**, with factors including:
  - IMU pre-integration factors, LiDAR odometry factors, GNSS/RTK absolute-position factors, loop closure factors, ground constraint factors.
  - State variables: vehicle pose \(T_i \in SE(3)\), IMU bias \(b_a, b_g\), gravity alignment.
- **Multi-session Bundle Adjustment**: joint optimization of multiple collections of the same road segment suppresses single-pass systematic errors, with geometric repeatability accuracy ≤ 5cm (1σ).

### 4.2 Automatic Extraction of Map Elements

| Element | Algorithm | Key points |
|---|---|---|
| Lane lines/boundaries | Point-cloud intensity + BEV segmentation + vectorization (curve fitting, Catmull-Rom/B-spline) | Output parameterized curves, not dense points |
| Lane topology | Topology inference (graph modeling: nodes = lane segments, edges = connection/turn relations) | Intersection merge/split, turn restrictions |
| Traffic facilities | 3D object detection (traffic lights/signs/stop lines/crosswalks) + semantic association | Light-lane association (light-controlled lanes) |
| Road markings | Semantic segmentation + OCR (speed-limit digits/guidance arrows) | Speed limit, guidance, text |

### 4.3 Crowdsourced Change Detection & Aggregation

- **Vehicle-side lightweight change detection**: the mass-production vehicle's Map Engine performs **semantic-aligned comparison** between online perception (BEV lanes, road markings) and the local HD/lite map, with trigger conditions: lane-line position deviation > threshold, topology inconsistency, facility addition/disappearance. Only "change fragment + semantic description + pose" is uploaded (not raw video), with each event < 50KB.
- **Cloud multi-vehicle probabilistic aggregation**:
  - Perform **pose-graph alignment** + **geometric clustering** on multi-vehicle observations of the same geographic cell.
  - Adopt **Bayesian Evidence Accumulation**: each observation is one piece of evidence, change confidence rises with the number of independent vehicles; set a threshold \(N_{conf} \ge 5\) independent vehicles + confidence > 0.9 before confirming a change, suppressing false alarms.
  - **Freshness decay**: old observation weights decay exponentially over time, prioritizing the latest road conditions.
- **Crowdsourced geometry refinement**: for lanes with confirmed changes, perform **joint optimization reconstruction** of lane geometry using multi-vehicle vision/4D millimeter-wave observations, reaching lite-map accuracy (correct topology, geometry ~30cm).

### 4.4 Lane-Level Matching (for Localization 05 and vehicle-side use)

- **Map Matching**: project the pose output by localization (05) onto the map, adopting **HMM Hidden Markov Map Matching** (observation = pose + lane perception, state = candidate lane), resolving multi-lane ambiguity.
- **Lane-level semantic matching**: perform data association between perceived lane lines/stop lines/signs and map elements (nearest neighbor + semantic consistency + geometric constraints), providing lateral/longitudinal semantic observations for localization (tightly coupled with Project 05, see Chapter 4 of 05).

### 4.5 Online Mapping (evolving toward mapless)

- Leveraging the BEV and occupancy networks of perception 01/02/03, the vehicle outputs lane vectors in real time (online vectorized HD map, MapTR/VectorMapNet-class methods), serving as a fallback when the map is missing/stale, and performing confidence fusion with the persistent map.

---

## 5. Functional Requirements & Technical Specifications

### 5.1 Map Geometric/Semantic Accuracy

| Metric | HD (highway) | Lite map (urban) | Test condition |
|---|---|---|---|
| Lane-line absolute accuracy (lateral) | ≤ 10cm (1σ) | ≤ 30cm (1σ) | Compared against RTK ground truth |
| Lane-line relative accuracy | ≤ 5cm | ≤ 15cm | Repeated collection of same segment |
| Topology correctness (connection/turn) | ≥ 99.9% | ≥ 99.5% | Manual verification set |
| Traffic facility (light/sign) recall | ≥ 99.5% | ≥ 98% | Labeled ground-truth set |
| Light-lane association accuracy | ≥ 99% | ≥ 97% | Intersection set |
| Speed-limit/guidance accuracy | ≥ 99.5% | ≥ 99% | Labeled ground-truth set |

### 5.2 Freshness & Update

| Metric | Target value | Description |
|---|---|---|
| Highway map update latency (change occurs → available on vehicle) | ≤ 7 days (P90) | Includes crowdsourced confirmation + desensitization + distribution |
| Urban lite-map update latency | ≤ 3 days (P90), major changes ≤ 24h | High-priority changes such as construction/road closures expedited |
| Change detection recall | ≥ 95% | Proportion of real road changes detected |
| Change detection false-alarm rate (after confirmation) | ≤ 0.5% | Proportion of erroneous updates after aggregation confirmation |
| Crowdsourced coverage mileage (mass-production vehicles) | ≥ 95% daily coverage of urban arterials | Related to fleet scale |

### 5.3 Vehicle-Side Runtime (Map Engine)

| Metric | Target value | Description |
|---|---|---|
| Tile loading latency | ≤ 50ms | Cache hit; prefetch strategy |
| Map matching output frequency | ≥ 50Hz | Same frequency as localization |
| Map matching lateral error contribution | ≤ 5cm | Error introduced by matching |
| Vehicle-side map memory footprint | HD ≤ 1.2GB / lite map ≤ 300MB | Domain controller/SoC tiering |
| Diff package size (city-level daily update) | ≤ 20MB | Save OTA bandwidth |
| Degradation switching latency (map invalid → online mapping) | ≤ 200ms | Smooth without jumps |

### 5.4 System-Level Availability

| Metric | Target value |
|---|---|
| Number of cities with map service coverage (2026Q4) | ≥ 100 cities |
| Overall map availability (covered area) | ≥ 99.9% |
| Hazardous event rate caused by erroneous map | ≤ 1e-7 / km (in conjunction with SOTIF 15) |

---

## 6. Data Requirements & Data Flow

### 6.1 Data Sources

| Source | Data type | Purpose | Volume |
|---|---|---|---|
| Survey vehicle | LiDAR point cloud + multi-camera images + INS trajectory | First-build HD | ~2TB/vehicle/day |
| Mass-production vehicle crowdsourcing | Semantic change fragments + pose + lightweight features | Freshness update | < 5MB/vehicle/day (after desensitization) |
| Third-party SD/POI | Road-network topology, speed limits, POI | Routing/base map | Incremental sync |
| Ground-truth set | High-accuracy labeled maps (manually verified) | QA and evaluation | Sampled |

### 6.2 Data Flow & Closed Loop (interfacing with Projects 11/12)

1. The mass-production vehicle's Map Engine detects a change → uploads it through the vehicle-cloud channel to **DataEngine (11)**, ingesting it into the lake within the compliance boundary.
2. DataEngine performs deduplication, clustering, and orchestration by geographic cell → triggers **auto-labeling (12)** and crowdsourced aggregation.
3. Aggregation products enter the mapping pipeline for local re-mapping → QA gating → desensitization → publishing.
4. Hard cases (large detection disagreement, perception-map conflict) enter the **active learning** reflux, feeding back to perception 01/02 and lane-detection models.

### 6.3 Data Governance

- Uploaded data is **desensitized by default**: no raw identifiable imagery uploaded (faces/license plates blurred, and structured semantics prioritized for upload).
- Full-chain data **lineage is traceable**: every map element can be traced back to its source collection/crowdsourcing event and version.
- Data **lifecycle**: raw compliant data is retained per regulations, stale road-condition observations are archived/cleaned per a decay strategy.

---

## 7. Software & Hardware Dependencies

### 7.1 Survey-Vehicle Sensor Configuration (reference)

| Component | Model/spec (reference) | Key parameters |
|---|---|---|
| Mechanical/semi-solid-state LiDAR | 128-line class (e.g., Hesai/RoboSense flagship) | Range ≥ 200m, accuracy ±2cm, 10Hz |
| High-precision GNSS/INS integrated inertial navigation | Tactical-grade IMU + dual-antenna RTK (e.g., NovAtel/Asensing) | Position RTK 1–2cm, attitude 0.01°, 200Hz–1kHz |
| Multi-camera | 6–8 channels of 8MP global shutter | 30fps, surround coverage |
| Wheel speed/odometry | Vehicle CAN wheel speed | Assists dead reckoning |
| Time synchronization | PTP/GPS PPS hardware sync | < 1ms between sensors |

### 7.2 Mass-Production Vehicle Crowdsourcing Side (cost reduction)

- Vision (Project 01 BEV) + 4D millimeter-wave (Project 02) + mass-production-grade GNSS (sub-meter to decimeter, fused with 05) + wheel speed; **does not depend on high-line-count LiDAR**, crowdsourced geometry is compensated by multi-vehicle aggregation.

### 7.3 Cloud Compute

| Purpose | Spec (reference) |
|---|---|
| SLAM/global optimization mapping | GPU cluster (A/H series), single-city first-build ~thousands of GPU·h |
| Crowdsourced aggregation/change detection | CPU+GPU hybrid, streaming processing |
| Storage | Object storage at PB scale + tile database (spatial index, e.g., S2/H3 grid) |

### 7.4 Interfaces with Other Projects

| Interface target | Content | Protocol/format |
|---|---|---|
| Localization 05 | Map tiles, lane geometry, matching candidates, confidence | Internal Map API (SE(3) + vector elements) |
| Planning 07/08 | Lane centerlines, topology, speed limits, turns, stop lines | Lanelet2-style semantic model |
| Perception 01/02 | Map prior (lanes/intersections/light positions) for constraining online mapping | Prior tensor / ROI |
| Data Closed-Loop 11 | Crowdsourced upload, change events, hard cases | DataEngine SDK |
| Domain controller/SoC 10 | Map Engine runtime deployment, memory/compute budget | Tiered runtime configuration |
| OTA 16 | Secure distribution of map diff packages, version rollback | Encrypted diff channel |

---

## 8. Development Plan & Milestones

| Stage | Period | Main deliverables | Exit criteria |
|---|---|---|---|
| P0 Pre-research & architecture | M0–M2 | Map data model (Lanelet2 extension), Map Engine architecture, compliance plan | Review passed; data model frozen |
| P1 Survey-vehicle mapping pipeline | M2–M6 | LIO-SLAM mapping, automatic element extraction, QA platform | Highway HD repeatability ≤5cm, topology ≥99.9% |
| P2 Desensitization & publishing chain | M4–M7 | Desensitization engine, tile publishing, diff packages, version management | Compliant tiles pass qualified-party verification, diff chain connected |
| P3 Vehicle-side Map Engine | M5–M9 | Runtime tile loading/matching/degradation, domain controller + SoC dual versions | Matching 50Hz, loading ≤50ms, degradation ≤200ms |
| P4 Highway HD mass production | M8–M10 | Highway NOA map for national arterial network | Highway NOA on vehicle, availability ≥99.9% |
| P5 Crowdsourced update closed loop | M9–M13 | Change detection, multi-vehicle aggregation, closed-loop update | Highway update latency ≤7 days, false alarm ≤0.5% |
| P6 Urban lite map | M12–M16 | Urban lite map + heavy perception, online mapping fallback | ≥100 cities, urban NOA deployed |
| P7 Near-mapless evolution | M16+ | Online mapping main line, prior as weak constraint | Operable in uncovered areas, takeover rate meets target |

> M0 aligns with the highway mass-production milestone 2025Q4; urban lite-map mass production 2026Q3; crowdsourcing full rollout 2026Q4.

---

## 9. Team Configuration & Division of Labor

| Role | Headcount | Responsibility |
|---|---|---|
| Project lead/architect | 1 | Overall architecture, cross-project alignment, milestone control |
| SLAM/mapping algorithms | 6 | LIO-SLAM, factor graph optimization, multi-session adjustment |
| Map element extraction algorithms | 5 | Lane line/topology/facility extraction, vectorization |
| Crowdsourced aggregation algorithms | 5 | Change detection, multi-vehicle aggregation, Bayesian evidence |
| Online mapping algorithms | 3 | Online HD mapping, perception collaboration |
| Map Engine vehicle-side engineering | 5 | Runtime, tile loading, matching, degradation, dual-platform adaptation |
| Map production/publishing platform engineering | 4 | Pipeline, tile DB, diff publishing, version management |
| Desensitization/compliance engineering | 2 | Geo-offset, desensitization, compliant publishing chain |
| QA/ground truth/testing | 4 | Automated QA, ground-truth labeling collaboration, evaluation |
| Data engineering (interfacing 11/12) | 3 | Upload chain, lake ingestion, mining |
| Product/compliance liaison (qualified party) | 2 | Surveying-qualification cooperation, compliance process |
| **Total** | **40** | |

---

## 10. Testing & Verification Plan

### 10.1 Test Levels

| Level | Content | Tools/methods |
|---|---|---|
| Unit | Element extraction/vectorization/coordinate offset algorithms | Unit tests + synthetic data |
| Module | SLAM mapping accuracy, aggregation correctness | Ground-truth map comparison, injected changes |
| Integration | Mapping→desensitization→publishing→vehicle-side loading full chain | End-to-end pipeline regression |
| Vehicle-side | Map Engine matching/degradation/memory | HIL (domain controller + SoC) |
| System/road test | Co-debug with localization/planning, NOA real vehicle | Shadow mode (14) + real fleet |

### 10.2 Key Verification Items

- **Geometric accuracy regression**: benchmark against RTK ground truth, statistics of lateral/longitudinal error distribution (1σ/P95).
- **Topology correctness**: 100% test run of the manual verification set for intersection merge/split and turn restrictions.
- **Crowdsourced freshness verification**: inject real road changes (construction/rerouting), test end-to-end update latency and false alarms.
- **Degradation safety**: simulate missing/stale/corrupt tiles, verify that online-mapping fallback exhibits no hazardous behavior (linked with 15 SOTIF).
- **Large-scale shadow verification**: leverage Project 14 shadow mode to count map-perception consistency rate and "hypothesized change" hit rate without taking over.

### 10.3 Evaluation Metrics Dashboard

Connected to Project 11 DataEngine, automatically counting accuracy, topology, freshness, and false-alarm metrics per city/per version, serving as a publishing gate (linked with 17 safety release).

---

## 11. Safety & Compliance

### 11.1 Surveying Qualification & Compliant Map Publishing (strong constraint)

- Within China, HD map collection, editing, and publishing are governed by the Surveying and Mapping Law and the Ministry of Natural Resources; **producing navigation electronic maps requires a Grade-A surveying qualification**. The company adopts the **"deep cooperation with a partner holding a Grade-A navigation electronic map production qualification + self-built desensitization/compliance engine"** model:
  - Stages involving surveying qualification (raw collection, editing, publishing) are completed within the **partner's qualification domain** or reviewed and published by them.
  - We are responsible for algorithms, the Map Engine, and the crowdsourcing technology chain; products may only be published after compliance review by the qualified party.
- **Coordinate compliance**: externally published coordinates must undergo the nationally mandated **coordinate encryption (GCJ-02 offset)** processing; public distribution of plaintext WGS-84 high-precision coordinates is strictly prohibited.
- **Sensitive-element desensitization**: classified areas and sensitive facilities are desensitized/trimmed per regulations; accuracy is trimmed to the compliance upper limit.
- **Data egress**: illegal egress of geographic surveying data is strictly prohibited; cloud processing and storage occur in domestic compliant facilities.

### 11.2 Map Security (anti-tampering/anti-forgery)

- Map tiles and diff packages have **digital signatures + integrity checks**; the vehicle rejects unsigned/check-failed maps (linked with 16 cybersecurity).
- Versions are rollback-able; abnormal versions are rapidly recalled.
- Prevent malicious tampering from causing erroneous lanes/speed limits that mislead planning (incorporated into threat modeling).

### 11.3 Failure Degradation Strategy (linked with 15 SOTIF / 17 release)

| Failure scenario | Detection | Degradation action |
|---|---|---|
| Tile missing/uncovered | Loading failure | Switch to online mapping, degrade ODD, prompt takeover |
| Map stale (exceeds freshness threshold) | Version timestamp | Reduce map confidence weight, perception leads |
| Severe map-perception conflict | Consistency monitoring | Prioritize trusting real-time perception, flag suspected change for upload |
| Tile check failure | Signature verification | Reject loading, roll back or use online mapping |

### 11.4 Privacy Compliance

- Crowdsourced uploads are desensitized by default, faces/license plates blurred, structured semantics prioritized over raw imagery; compliant with personal-information and data-security regulations.

---

## 12. Risks & Mitigation

| Risk | Level | Impact | Mitigation |
|---|---|---|---|
| Changes in surveying-qualification compliance | High | Chain blocked/unable to publish | Deeply bind with qualified partner, front-load compliance review, reserve multiple partners |
| Crowdsourced freshness below target (insufficient fleet scale) | High | Urban map stale | "Lite map + heavy perception" reduces freshness dependency; professional supplementary collection of key segments |
| Erroneous update caused by change-detection false alarm | High | Erroneous map triggers hazard | Multi-vehicle evidence threshold + manual spot-check gate + gray-scale publishing + fast rollback |
| Out-of-control full HD cost | Medium | Commercially unsustainable | Do not perform full HD for urban, strict tiered trimming |
| Map Engine resource overrun on low-compute SoC | Medium | Some vehicle models unavailable | Lite-map version, tile trimming, on-demand loading |
| Map vs. end-to-end (09) route conflict | Medium | Duplicate investment | Map products as end-to-end priors/ground truth, unified data model |
| Geometric distortion introduced by coordinate offset | Medium | Local matching accuracy drops | Model offset error and compensate within the Map Engine |
| Data egress/privacy violation | High | Legal risk | Domestic closed loop, desensitization by default, audit trail |

---

## 13. Cost & Resource Budget

| Item | Estimate | Description |
|---|---|---|
| Personnel (40 people) | Annualized ~45–55 million CNY | Algorithm + engineering + compliance |
| Survey fleet | 8–12 modified vehicles | Highway first-build + key supplementary collection |
| Cloud compute (mapping + aggregation) | Annualized ~20–30 million CNY | GPU cluster + PB-scale storage |
| Qualified partner | Cooperation/licensing fee | Qualification-domain map publishing service |
| Crowdsourcing bandwidth/storage | Grows with fleet scale | Small increment after desensitization, marginally controllable |
| Ground-truth labeling | Sampled labeling | Reuse Project 12 auto-labeling for cost reduction |

> Key cost-reduction logic: abandon full HD for urban, replace re-survey with crowdsourcing, target per-city mapping marginal cost reduction ≥70%.

---

## 14. Deliverables

1. Map data model specification (Lanelet2 extension, field definitions for lanes/topology/facilities/speed limits/confidence).
2. Survey-vehicle mapping pipeline (SLAM mapping + automatic element extraction + QA).
3. Crowdsourced change detection & multi-vehicle aggregation engine.
4. Desensitization/coordinate-offset/compliant-publishing engine.
5. Map publishing & version management system (tile partitioning, diff packages, gray-scale, rollback).
6. Vehicle-side Map Engine (domain controller full-HD version + SoC lite-map version).
7. QA/ground-truth/evaluation platform and metrics dashboard.
8. Interface documents and SDKs with Localization 05, Planning 07/08, Perception 01/02, Data Closed-Loop 11, OTA 16.
9. Compliance documents (qualification cooperation agreement, desensitization process, data governance specification).
10. Test reports (accuracy/freshness/degradation/road test).

---

## 15. Acceptance Criteria

| Category | Acceptance item | Standard |
|---|---|---|
| Geometric accuracy | Highway HD lateral accuracy | ≤ 10cm (1σ) |
| Geometric accuracy | Urban lite-map lateral accuracy | ≤ 30cm (1σ) |
| Topology | Highway topology correctness | ≥ 99.9% |
| Facilities | Light-lane association accuracy | ≥ 99% |
| Freshness | Highway update latency | ≤ 7 days (P90) |
| Freshness | Urban major-change update | ≤ 24h |
| Crowdsourcing | Change detection recall/false alarm | ≥95% / ≤0.5% |
| Vehicle-side | Matching frequency/loading latency | ≥50Hz / ≤50ms |
| Vehicle-side | Degradation switching latency | ≤200ms |
| Coverage | Number of cities (2026Q4) | ≥ 100 cities |
| Compliance | Compliant map publishing and coordinate offset | 100% compliant, 0 violations |
| Safety | Erroneous-map hazardous event rate | ≤ 1e-7/km (in conjunction with 15/17 release) |

> Mass-production publishing is permitted only after all P0/P1 metrics meet target and the Project 17 safety release review is passed.
