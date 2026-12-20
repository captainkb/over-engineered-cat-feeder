# Project Meow — System Concept & Design Decision Record

| Field | Value |
|---|---|
| Revision | R01 |
| Date | 20 December 2026 |
| Project | AI-assisted automatic cat feeder |
| Project owner | Karim Bou Kheir |
| Intended users | Oscar and Charlie |
| Status | Concept / pre-prototype |
| Scope | Dry kibble, individual recognition, portion-controlled feeding |

## 1. Objective

Develop a local, AI-assisted feeding system capable of identifying Oscar and Charlie and managing food dispensing independently according to their identities and feeding allowances. An eventual system should support simultaneous feeding at two stations.

The primary learning objective is computer vision, PyTorch, system integration and embedded control. Karim develops the implementation himself; AI assistance is limited to research, documentation and design review unless explicitly requested otherwise.

### Status convention

- **Agreed:** explicitly selected by the project owner in discussion.
- **Provisional:** proposed implementation or initial parameter; subject to confirmation or measurement.
- **Open:** not yet decided or validated.

## 2. Functional expectations

| ID | Expectation |
|---|---|
| F-01 | Detect cats in an image or video stream. |
| F-02 | Identify a detected cat as Oscar, Charlie or Neither. |
| F-03 | Use temporal plausibility to reject transient identification errors. |
| F-04 | Do not initiate dispensing without sufficiently reliable recognition and an available feeding allowance. |
| F-05 | Limit the amount released in response to incorrect recognition or delayed stopping. |
| F-06 | Permit independent portions and eventual simultaneous feeding at two stations. |
| F-07 | Make calibration parameters adjustable without redesigning the algorithm. |
| F-08 | Preserve hygienic food-contact surfaces and protect cats from moving parts. |
| F-09 | Provide a supervised or manual feeding fallback; never rely solely on an unvalidated AI prototype. |

F-04, F-05, F-08 and F-09 are engineering safety/operational expectations derived from the discussion, not validated requirements.

## 3. Decision register

| ID | Decision | Status | Rationale |
|---|---|---|---|
| DD-01 | Separate detection and individual classification into distinct stages. | Agreed | Reuse an existing cat detector and focus learning on individual recognition. |
| DD-02 | Evaluate a pretrained COCO detector (YOLO26n; Torchvision alternatives available). | Provisional | Avoid training generic cat detection from scratch. |
| DD-03 | Use PyTorch for development, retaining control of the surrounding pipeline. | Provisional | Supports learning, evaluation and future custom classification. |
| DD-04 | Classifier labels: Oscar, Charlie, Neither. | Agreed | Recognize individuals rather than breeds; reject unfamiliar cats. |
| DD-05 | Exploit the face-first approach to a feeding bowl. | Agreed | Constrained camera geometry and animal behavior simplify recognition. Exact crop/feature strategy remains open. |
| DD-06 | Use an elapsed-time plausibility window rather than a fixed frame count. | Agreed | Inference rates may vary; duration should reflect actual cat behavior. |
| DD-07 | Begin with an 80% classification confidence threshold. | Provisional (owner's starting value) | Tune against unseen test data; confidence is not equivalent to accuracy. |
| DD-08 | Use different activation and deactivation thresholds (hysteresis). | Agreed | Avoid rapid switching and tolerate short distractions or head turns. |
| DD-09 | No valid cat detection means no new dispensing. | Agreed | Prevent unattended food release. |
| DD-10 | Support both cats being present and eventually feeding simultaneously. | Agreed (future goal) | Individual feeding and separate portions. |
| DD-11 | Use slow/incremental dispensing to limit the consequences of errors. | Agreed (principle) | Bound the quantity released after an incorrect identification. |
| DD-12 | Existing custom CAD rotary pocket dispenser is the original mechanical concept. | Agreed (existing design) | Discrete dispensing increments; geometry still needs refinement. |
| DD-13 | Investigate commercial feeder donor hardware instead of custom food-contact parts. | Provisional | Reduce cost, hygiene uncertainty, and mechanical work; retain original motor control. |
| DD-14 | Emulate manual dispense button rather than replace the donor PCB for the MVP. | Provisional | Minimal modification and reuse of original motor/portion logic. |
| DD-15 | Prefer two independently controllable single-bowl feeders over a shared dual-bowl mechanism. | Provisional | Independent portions, simpler station control and modularity. |
| DD-16 | Evaluate the Balimo 3 L as the first donor feeder. | Provisional | Low price, low-voltage supply and advertised manual dispense feature. |
| DD-17 | Reuse MacBook M1 for development and existing Pi 4 for edge inference; evaluate one then two cameras. | Provisional | Avoid buying more computing hardware before benchmarking. |
| DD-18 | Retain MQTT dashboard integration as a possible future enhancement. | Open / optional | Configuration, monitoring, event history and manual controls. |

## 4. Proposed system architecture

```mermaid
flowchart TD
    CA[Camera A] --> CV[Shared detector and classifier]
    CB[Camera B - later] --> CV
    CV --> PA[Station A plausibility and feeding logic]
    CV --> PB[Station B plausibility and feeding logic]
    PA --> IA[Isolated button interface A]
    PB --> IB[Isolated button interface B]
    IA --> FA[Original feeder A electronics]
    IB --> FB[Original feeder B electronics]
    FA --> BA[Bowl A]
    FB --> BB[Bowl B]
```

This is a proposed architecture, not a finished wiring diagram. Station B, dual-camera processing and independent simultaneous operation are later increments. Each station requires its own context and feeding limits; a shared compute pipeline does not imply shared feeding decisions.

### Perception pipeline

1. Capture a camera frame.
2. Run a pretrained object detector and retain cat detections.
3. Extract the detected cat region (ROI) rather than classify the entire background.
4. Classify each relevant ROI as Oscar, Charlie or Neither.
5. Associate the prediction with its feeding station.
6. Apply separate temporal plausibility and feeding decision logic.
7. Issue an authorized portion request only when the cat's allowance and system state permit it.

Face-first approaches make face-based recognition promising. Full-body versus face crops, handling multiple cats in one ROI, and the unknown/Neither strategy are not finalized. Three-class classification alone does not guarantee rejection of unseen cats. Use genuinely unseen cats and background conditions during evaluation.

## 5. Control strategy

### Calibration parameters

| Parameter | Initial decision |
|---|---|
| Classification confidence | 0.80 provisional; calibrate experimentally |
| Evidence window | Elapsed time, duration TBD |
| Activation threshold | TBD |
| Deactivation threshold | Separate threshold, TBD |
| Required fraction of consistent valid detections | TBD |
| Allowable interruption after head turn or noise | Configurable, TBD |
| Handling of multiple cats / ambiguous station assignment | Inhibit new portions when ambiguous; validate |
| Portion/session and daily limits | Independent of AI, TBD |
| Dispensing rate / minimum portion | Measure actual donor mechanism |
| Repeat-command interval and acknowledgement | TBD; prevent duplicate portions |

A transient head turn (e.g., Charlie reacting to a noise) should not immediately change identity. While recognition is invalid or ambiguous, do not initiate another portion. Distinguish loss of a cat from loss of the camera or inference process. For resuming dispensing, reacquire sufficient evidence and recheck the allowance. Hysteresis and decision windows must be validated rather than assumed safe.

### Dispensing risk model

For a continuously interruptible mechanism:

```
incorrectly dispensed mass ≈ rate × total response time + residual mass
```

For a donor feeder triggered by a button, a complete discrete portion may be irrevocable once triggered. Wrong feeding exposure can be one or more full portions if commands repeat. Slow dispensing alone is not protection against repeated errors: enforce independent portion limits, acknowledgement/timeouts and persistent feeding records. Never treat model confidence as confirmation that a portion was actually delivered or eaten.

### Important limitation

Two independent feeders can control where food is released, but do not prevent Charlie from eating Oscar's already-dispensed food. Physical separation, controlled access or small increments remain possible mitigations. The design must distinguish dispensing from actual intake.

## 6. Mechanical design, food-contact safety and donor selection

Original concept: custom CAD rotary pocket dispenser, using discrete increments. The Bambu Lab P2S is available for testing and structural prototyping. Existing CAD geometry was not reviewed in this discussion.

Food-contact approach: minimize direct exposure to unvalidated printed parts. FDM layer texture, material additives, process contamination and wear are risks. Use documented materials and cleanable surfaces; do not assume ordinary PETG or PLA is food-contact-safe. Suitable original commercial food-contact components may be reused intact, subject to documentation and inspection. Custom food-contact-grade POM-C is a fallback (machined part and processing documentation required). Food-contact epoxy is not preferred for moving wear surfaces.

| Candidate | Findings / limitations |
|---|---|
| Custom POM-C rotor | Indicative estimate €60–250+ depending on geometry and documentation; no actual quote. |
| Oneisall PFD-002 dual bowl | Around €50 in earlier research; shared dispensing, no independent bowl portions; rotary menu and auto-lock complicate emulation. |
| Faroro 4 L | Around €29 in earlier comparison; manual feed behavior, exact motor and board remain unverified. |
| Balimo 3 L | Around €31 in earlier research; advertised 5 V DC and 9 ± 2 g per portion. Exact PCB and button state behavior remain unverified; several revisions exist. |

The Balimo 3 L listing (Kaufland manufacturer number 23121302, EAN 0719986515391) is the research candidate, not an ordered or tested device. Related DU-F06K/BDD0127 family documents show different button/control-panel variants and automatic locking in at least one version. A related Wi-Fi FCC photo exhibit exists, but electrical equivalence to the selected non-Wi-Fi product is unknown. A dedicated instant-feed button that works in the normal/locked state would simplify integration.

Only modify verified low-voltage interfaces; do not alter mains circuitry. Preserve guards, original food path and useful motor/jam protections. The modified product's behavior and safety must be validated independently. Inspect and clean removable food-contact components regularly; a commercial donor is not automatically food-safe after modification.

## 7. Computing and electronics

| Item | Proposed role |
|---|---|
| MacBook M1 | Development, data preparation, training/validation, initial inference benchmarks |
| Raspberry Pi 4 | Central inference/decision controller; one CSI port and four USB ports enable mixed or multiple USB camera inputs |
| Existing ESP32s | Optional local feeder interface(s), isolated switch control, MQTT |
| Existing Pi Zero | Optional remote network camera node; not required for initial prototype |
| Camera(s) | Begin with one; evaluate second USB camera on same Pi for independent views |
| Original feeder PCB | Retain motor control and dispensing logic |
| Optional load cell | Independent verification of deposited mass, not necessarily consumed mass |

No additional Pi is required merely to connect two cameras. Performance, USB bandwidth/power and dual-stream inference latency must be measured. A shared inference pipeline may use lower frame sampling rates or event-triggered execution, provided the measured end-to-end response meets control requirements.

## 8. Validation plan (not yet executed)

| Test area | Examples of acceptance evidence |
|---|---|
| Detector | Precision/recall, localization, no-cat and multi-cat behavior, low light, occlusion |
| Classifier | Confusion matrix, unknown-cat rejection, confidence calibration, unseen capture sessions |
| Control | Synthetic time series for transient wrong labels, loss of detection, both cats, stale frames and restart |
| Feeder | Button operation in locked/unlocked states, minimum portion, timing, repeat commands and power recovery |
| Mechanical | Portion mean/variation across repeated cycles and hopper levels, jams, residual release, cleanability |
| Integration | Cat swaps bowls, second cat approaches, camera disconnect, wrong station, duplicate commands and failed dispense |
| Performance | Actual end-to-end latency, CPU/RAM, two-camera operation and power/thermal behavior on Pi 4 |
| Safety | No unexpected dispense during boot/fault; independent allowance and manual fallback; physical guarding and hygienic inspection |

Set numerical acceptance criteria once initial measurements are available. Keep development supervised and maintain ordinary feeding arrangements until the prototype is validated.

## 9. Development increments

| Increment | Deliverable |
|---|---|
| R01 | Static cat detection on development computer |
| R02 | Oscar/Charlie/Neither dataset, trained classifier and evaluation |
| R03 | Temporal plausibility in simulated and recorded video, followed by one supervised donor feeder |
| R04 | Independent second feeding station; evaluate one or two camera inputs |
| R05 | Portion feedback, optional MQTT dashboard, fault handling and longer supervised trials |

The increment labels indicate a proposed implementation order, not completed milestones.

## 10. Reference material

These links were identified during concept research; they are not a claim that the specific device has been inspected or approved.

- [Ultralytics YOLO object detection](https://docs.ultralytics.com/tasks/detect/)
- [Torchvision pretrained models](https://docs.pytorch.org/vision/stable/models.html)
- [Raspberry Pi 4 specifications](https://www.raspberrypi.com/products/raspberry-pi-4-model-b/specifications/)
- [Balimo candidate listing](https://www.kaufland.de/product/485009262/)
- [Balimo multilingual manual](https://m.media-amazon.com/images/I/A1-MU8LAxCL.pdf)
- [Related Balimo DU-F06K manual](https://manuals.plus/asin/B0CH7Y1BGM)
- [Related DU-F06W FCC filing](https://fccid.io/2A55Q-DU-F06W)
- [Oneisall PFD-002 manual](https://device.report/m/f00ed4758e97458f814d78cefed47925ce25c02640551045bef6144be4c7e1eb)
- [European Commission food-contact materials guidance](https://food.ec.europa.eu/food-safety/chemical-safety/food-contact-materials/legislation_en)
- [FDA pet food storage and hygiene guidance](https://www.fda.gov/animal-veterinary/animal-health-literacy/proper-storage-pet-food-treats)
- [Ensinger food-industry machining](https://www.ensingerplastics.com/de-de/lebensmittel-technologie/zerspanung)

## 11. Immediate next decisions

- Choose initial detector and classification/crop approach.
- Define training and independent test data collection.
- Select a donor feeder only after verifying the manual-feed interface and portion granularity.
- Determine time-window and confidence thresholds from experimental measurements.
- Decide camera hardware and station geometry after testing the first camera.

**Current baseline:** recognition and time-based plausibility principles agreed; exact software, feeder revision, final camera layout, electrical interface, calibration values and safety validation remain open. No model training, hardware modification, purchase or performance validation has been completed as part of this discussion.
