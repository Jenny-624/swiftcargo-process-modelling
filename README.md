# SwiftCargo Logistics | Shipment Issue Resolution

**Jiayi Chen · The University of Queensland · BISM7216 A1 · 2026**

Individual academic case study | BPMN 2.0 · Signavio Process Editor · Business Process Modelling

## Project overview

Designed an end-to-end shipment incident resolution process covering issue intake, classification, priority-specific recovery, client communication and close-out.

| Subprocesses | Participant pools | Tasks | Sequence flows |
|:---:|:---:|:---:|:---:|
| **6** | **4** | **61** | **123** |

Counts are extracted from the original BPMN model.

## My contribution

- Independently modelled the complete shipment issue resolution workflow and decomposed it into six subprocesses.
- Represented role-based handoffs using pools, swimlanes and message flows.
- Modelled severity routing, escalation, response waiting and exception paths with gateways, message events and timer events.
- Included customer confirmation and feedback, reporting and case closure in the workflow.

## Original model

![Original end-to-end shipment issue resolution process](assets/01-end-to-end.png)

**[Complete seven-page original diagram PDF](source/swiftcargo-original-diagrams.pdf)** · **[Editable BPMN 2.0 model](source/swiftcargo.bpmn)**

## Six original subprocesses

### 1. Create Entry and Check Details

![Original entry and detail checking subprocess](assets/02-entry-check.png)

### 2. Classify and Resolve Issue

![Original priority classification subprocess](assets/03-classify.png)

### 3. Resolve Critical Issue

![Original critical issue resolution subprocess](assets/04-critical.png)

### 4. Resolve High-Priority Issue

![Original high-priority issue resolution subprocess](assets/05-high-priority.png)

### 5. Resolve Medium/Low Issue

![Original medium/low issue resolution subprocess](assets/06-medium-low.png)

### 6. Request Feedback and Conduct CCM

![Original feedback and CCM subprocess](assets/07-feedback-ccm.png)

## Source files

The BPMN model and PDF are from the original individual submission, with the student identifier removed from public annotation labels. The diagrams above are direct renders of the original PDF, not recreated models. The BPMN can be opened in a compatible BPMN 2.0 modelling tool. The original coursework is an academic design, not a deployed system; no simulation or new analysis has been added.

[Evidence and source index](docs/EVIDENCE.md)
