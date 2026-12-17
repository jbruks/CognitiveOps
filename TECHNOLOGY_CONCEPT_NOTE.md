# CognitiveOps – Technology Concept Note

*LLM-based cognitive architecture for embodied AI and human–robot interaction*

|**Item**|**Baseline**|
|-|-|
|Technology owner|Kailua Systems|
|Document version|v0.1, 17 December 2026|
|Current maturity|TRL 3 – experimental proof of concept|
|Existing research platform|Physical unmanned ground vehicle (UGV)|
|Purpose|Civilian research concept and maturity assessment|

## 1\. Executive summary

CognitiveOps is a research initiative exploring how a large language model (LLM) can be integrated with an embodied robotic system. The project owner describes a long-term “cognitive pilot” vision: an artificial agent that can interact naturally with people, the host platform and its surroundings. The current proof of concept on a physical UGV provides an initial basis for investigating that vision.

The research significance is the relationship between language-based cognition and physical context. Unlike a conventional conversational application, a robot is associated with a changing physical environment, and false or ambiguous statements can have consequences beyond the screen. The scientific question is whether such interaction can be characterised and evaluated reliably, with transparent limitations and meaningful human oversight.

The appropriate baseline is TRL 3. The physical experiment demonstrates preliminary feasibility, not reliable operational autonomy. Neither autonomous flight nor coordinated operation with other platforms has been established by the evidence available for this note.

### Proposed scope of this note

This concept note is a civilian research and technology-assessment document, centred on supervised human–robot interaction, transparency, evaluation and safety. It is not a deployment specification, a military capability proposal or a claim that CognitiveOps is ready for safety-critical applications.

Research starting point: [CognitiveOps project repository](https://github.com/jbruks/CognitiveOps). The baseline uses the project owner’s description and the prior review of its public documentation; the current repository revision and experiment results have not been independently reverified.

## 2\. Technology concept and research context

### The cognitive pilot concept

“Cognitive pilot” is a research metaphor, not a claim of aviation qualification or human-equivalent judgement. It describes an interface in which the robotic platform is treated as an embodied participant in an interaction, rather than solely as a device operated through a traditional graphical interface. The technology is being explored independently of any claim of fully general intelligence.

At a descriptive level, the prior project review identified a layered cognitive architecture, integration of LLMs and multimodal inputs, experimental context and memory representations, and a physical vehicle interface. These are reported prototype characteristics, rather than independently verified performance results. This note deliberately does not prescribe an operational control architecture or implementation.

### Research landscape

|**Research area**|**Relationship to CognitiveOps**|
|-|-|
|Embodied AI|Studies the relationship between computational representations and interaction with a physical setting.|
|Human–robot interaction|Examines how people understand, communicate with and appropriately rely on robotic systems.|
|Cognitive architectures|Provides a conceptual framework for studying representation, context and memory.|
|Responsible generative AI|Examines reliability, uncertainty, confabulation, overreliance and human oversight.|
|AI assurance|Addresses evidence quality, traceability and limitations of claims made about AI-enabled systems.|

The potential contribution is an experimentally grounded study of how these areas intersect in a physical robotics research platform. The presence of an LLM alone does not establish a scientific breakthrough. Comparative claims require a systematic literature review and independent evidence.

For generative AI risk context, the [NIST Generative Artificial Intelligence Profile (AI 600-1, 2024)](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf) discusses risks including fabricated content, automation bias and human–AI interaction. It is a useful research reference, not a certification of CognitiveOps.

## 3\. Existing proof of concept and TRL baseline

The maturity claim applies to CognitiveOps as an integrated experimental concept, not to the underlying commercially available models, sensors or vehicle components. It must not be interpreted as a readiness claim for a particular operational scenario.

The European Commission’s [Horizon Europe 2026–2027 General Annexes, p. 15](https://ec.europa.eu/transparency/documents-register/api/files/C%282026%296687_15/090166e534337d81#page=15) distinguish experimental proof at TRL 3 from laboratory validation at TRL 4.

|**Evidence item**|**Status and qualification**|
|-|-|
|Defined cognitive concept|Described by the project owner and in the previously reviewed public documentation.|
|Physical UGV proof of concept|Confirmed by the project owner; experimental feasibility reported. No independent execution or test audit.|
|LLM and multimodal elements|Implementation reported in earlier project documentation. Scope and performance are unverified.|
|Natural-language interaction|Long-term vision; extent of demonstrated functionality requires confirmation.|
|Unmanned aircraft system (UAS)|Potential research context; no physical UAS implementation or flight validation evidenced.|
|Interaction with other agents|Conceptual ambition. No validated multi-platform performance evidenced.|
|Operational readiness|Not established. No claim of safety, certification, reliability or field readiness.|

### TRL statement for external use

*CognitiveOps is provisionally assessed at TRL 3 (experimental proof of concept), based on an experimental implementation on a physical UGV and the evidence reported by the project owner. The classification is self-assessed and remains subject to review of the experimental records. It does not imply validation of an integrated technology in laboratory conditions or in a relevant operational environment.*

The dossier supporting the maturity claim should identify the exact software revision, prototype configuration, experiment dates, observed outcomes and limitations. The existing demonstration should be retained as evidence, without extrapolating its capabilities to other platforms or environments.

## 4\. Research questions and responsible evaluation

The next research phase should focus on evidence quality and the human factors of non-operational, supervised civilian studies. A TRL 4 aspiration may be considered for this bounded research scope, subject to agreement on what technology is being assessed and independent review of the evidence.

### Research questions

* **Interpretability.** Can participants distinguish an AI-generated description, a human instruction and a verified observation?
* **Human oversight.** Do participants understand the limitations of the research system, when human judgement is required and how to disengage from an experimental interaction?
* **Trust calibration.** Does the presentation of uncertain or incorrect outputs lead to inappropriate confidence or reliance?
* **Reproducibility.** Can independent researchers interpret and reproduce the reported observations using a documented experimental record?
* **Responsible data use.** Can the privacy, provenance and consent implications of recorded interaction data be accounted for?

### Evidence expected from a research partnership

|**Deliverable**|**Purpose**|
|-|-|
|Baseline evidence dossier|Versioned record of the existing PoC, its demonstrated scope and observed limitations.|
|Literature and ethics review|Independent assessment of novelty claims and appropriate research boundaries.|
|Supervised study report|Documented findings from civilian, non-operational interaction studies using stationary or simulated settings.|
|Independent review|Assessment of the quality and sufficiency of evidence; any TRL reassessment remains conditional.|

### Research boundaries

The proposed studies are limited to controlled, supervised civilian settings and exclude weapon integration, targeting, combat functions, unsupervised field operation and safety-critical deployment. Any deployment claim would require a separate application-specific legal, ethical and safety assessment.

## 5\. Ownership, collaboration and next decisions

### Intellectual property

Kailua Systems is identified as the declared technology owner.

This concept note is not a legal opinion.

### Civilian research and collaboration opportunities

Potential civilian research contexts include human–robot interaction in laboratory demonstrations, robot-assisted education and technician-facing inspection interfaces. These are application hypotheses, not validated products.

The [EIC Pathfinder](https://eic.ec.europa.eu/eic-funding-opportunities/eic-pathfinder_en) supports early-stage deep-tech research, commonly within TRL 1–4. A genuinely novel civilian research question could be considered, subject to scientific ambition, consortium requirements and the applicable work programme. [Horizon Europe Cluster 4](https://research-and-innovation.ec.europa.eu/funding/funding-opportunities/funding-programmes-and-open-calls/horizon-europe/cluster-4-digital-industry-and-space_en) covers AI and robotics; fit must be assessed against individual civilian call conditions. No specific call eligibility or award is asserted.

### 

