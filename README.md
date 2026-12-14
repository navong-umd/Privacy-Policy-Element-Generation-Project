# Privacy Elements Generation

Explaining what an Android app does with personal data using evidence from its APK.

This project statically analyzes Android applications and converts privacy-relevant findings into captions, nutrition labels, and draft policy disclosures. Its central research question is whether classifying what an app does with personal data and why, before generating text, produces better-grounded captions than prompting an LLM with code alone. The implemented R-GCN and template/LLM caption providers serve as baselines. The proposed architecture fuses PRCS text and PPG structure for four-task event classification, then uses a dual-attention ConvGNN–GRU decoder to verbalize supported event facts. Event annotations can be evaluated or corrected independently of captions.

The project targets Google Play Data Safety, Apple App Store privacy labels, and selected GDPR and CCPA/CPRA disclosure concepts. These mappings support review; they do not establish compliance.

## Motivation and contributions

A permission-requiring code segment (PRCS) can show that an Android app accesses personal data, but the snippet may not show where that data goes or why it is used. PriGen [2] translates permission-requiring code into privacy captions, and PCapGen [3] prompts an LLM with extracted code context. This project asks whether adding privacy-specific graph evidence and classifying events before generating text produces captions with fewer unsupported claims on unseen apps.

LeClair et al. [8] provide the architectural starting point for caption generation. Their model encodes source tokens with a GRU and the abstract syntax tree (AST) with a convolutional graph network, then uses separate attention over the two representations to generate method summaries. Evaluated on a dataset of 2.1 million Java method–comment pairs, their best-performing variant reported a 4.6% relative improvement in aggregate BLEU over the closest graph-based baseline. That result supports testing separate code and graph encoders; it does not establish that the approach yields accurate Android privacy disclosures.

- **Stage A: Evidence-linked event classification.** Pair each PRCS with its correlated Privacy Property Graph (PPG) slice, including call and data-flow edges where available. Fuse the PRCS and graph representations to predict PAcT Practice, PAcT Purpose, PDPC, and Privacy Data Type. Store the supported facts and their evidence IDs in an event record that can be reviewed independently of the caption.
- **Stage B: Event-conditioned privacy captioning.** Adapt LeClair et al.’s dual-attention ConvGNN–GRU design by replacing the AST-only graph input with the PPG slice and conditioning the decoder on one selected event. Validate caption claims against the event record. Omit unsupported purposes, recipients, or conditions rather than inferring them from a permission or an attention weight.
- **Evaluate factual grounding, not just wording.** Compare PRCS-only, AST-based, and typed-PPG variants and test event conditioning separately. Measure supported-fact coverage, unsupported claims, and claim-to-evidence traceability. Aggregate supported findings into reviewable nutrition labels and draft notices without assuming different disclosure schemas are interchangeable.

## Privacy elements

| Element | Role |
|---|---|
| Permission Requiring Code Segment (PRCS) | Decompiled code context anchored to a permission-requiring call or operation. |
| Privacy Property Graph (PPG) | Privacy-enriched program graph; the correlated slice traces evidence beyond the code segment. |
| Privacy Action Taxonomy (PAcT) | Practice and purpose classification; one practice per atomic event and potentially multiple supported purposes in the proposed model. |
| Privacy Data Practice Categories (PDPC) | Higher-level categories for organizing disclosures. |
| Annotated Dataset of Privacy Actions (ADPAc) | Evidence-linked practice, purpose, PDPC, and data-type annotations with provenance. The existing tooling uses the earlier name `ADPPG`. |
| Privacy Caption (PCap) | Plain-English description of a privacy-relevant operation or flow. |
| Privacy Nutrition Label (PNLb) | Structured per-app summary presented in the Privacy Nutrition Facts viewer. |
| Privacy Policy | Draft notice or policy assembled from supported findings and developer-supplied information. |

## Pipeline

The main pipeline feeds a shared PRCS–PPG JSON record into two proposed learning stages. The classifier produces an evidence-linked event record. The captioner receives both the original JSON and one selected event record. Existing R-GCN and template/LLM providers remain separate baselines.

```mermaid
flowchart TD
    APK(["Android APK or prebuilt APG"]) --> APG["APK disassembly and App Property Graph"]
    APG --> PPG["Privacy Property Graph: sources, sinks, permissions, SDKs, taint"]
    PPG --> JSON["Shared JSON: PRCS text + PPG nodes + edge matrix"]

    subgraph A["Stage A — Machine classification (proposed)"]
        CODE["PRCS code encoder"] --> FUSE["Fuse PRCS and event-level graph representations"]
        GRAPH["Typed PPG → R-GCN → event pooling"] --> FUSE
        CAND["Candidate events from anchors and evidence paths"] --> GRAPH
        FUSE --> HEADS["Four heads: PAcT Practice · PAcT Purpose · PDPC · Privacy Data Type"]
        HEADS --> EVENT["Evidence-linked event record"]
        CAND --> EVENT
    end
    JSON --> CODE
    JSON --> GRAPH
    JSON --> CAND

    subgraph B["Stage B — PRCS–PPG to Privacy Caption (proposed)"]
        SRC["PRCS embedding → Source GRU"] --> ATT["Separate PRCS and event-masked PPG attention"]
        GNN["PPG embedding → Two graph-convolution layers"] --> ATT
        DEC["Event-conditioned decoder GRU"] --> ATT
        ATT --> CAP["Generate one caption per selected event"]
        CAP --> CHECK["Existing grounding check<br/>Proposed event-record validation"]
        CHECK --> OUT["Privacy caption + evidence IDs + review status"]
    end
    JSON --> SRC
    JSON --> GNN
    EVENT --> DEC
    EVENT --> ATT
    EVENT --> CHECK
    OUT --> DISC["Aggregate supported findings into labels and draft notices"]

    JSON -.-> BASE["Existing baselines: PAcT R-GCN and template/LLM caption providers"]
    JSON -.-> DS["Dataset: existing ADPPG tooling → proposed ADPAc annotations"]
    DS -. "Training and evaluation; not inference input" .-> HEADS
    DS -. "Reviewed events and reference captions for training/evaluation" .-> DEC

    classDef input fill:#1f2937,stroke:#60a5fa,color:#fff;
    classDef done fill:#064e3b,stroke:#34d399,color:#ecfdf5;
    classDef planned fill:#1f2937,stroke:#fbbf24,color:#fde68a,stroke-dasharray:5 3;
    class APK input;
    class APG,PPG,BASE,DISC done;
    class JSON,CODE,GRAPH,CAND,FUSE,HEADS,EVENT,SRC,GNN,DEC,ATT,CAP,CHECK,OUT,DS planned;
    style A fill:#f3f4f6,stroke:#d1d5db,color:#111827;
    style B fill:#f3f4f6,stroke:#d1d5db,color:#111827;
```

Diagram legend: the rounded navy box is the input; green boxes are existing components; navy boxes with dashed amber borders are proposed components or proposed extensions to existing tooling. Light-gray panels group the two model stages.

Stages A and B describe the proposed architecture, not functionality already available through the existing CLI. The implemented static-analysis components and baselines remain documented below. See **Proposed model architectures** for the JSON schema, training targets, and decoder details.

### 1. Ingest and analyze the APK

The command-line pipeline accepts an APK or a prebuilt App Property Graph (APG). The expanded ingestion design inventories decompiled code, `AndroidManifest.xml`, permissions, components, resources, third-party libraries, configuration, endpoint candidates, and network-security settings. The current research website is read-only; APK upload is planned.

### 2. Build the App Property Graph

The APG combines an abstract syntax tree (AST), method call graph (MCG), interprocedural control-flow graph (ICFG), and data-dependence graph (DDG). CSV exports support reproducible runs; the optional Neo4j integration supports graph inspection and Cypher queries.

### 3. Extract the PRCS and correlated PPG

The PPG overlays the APG with sensitive sources and sinks, permissions, SDK attribution, taint paths, and provenance. SuSi [6] and curated Android API mappings identify source and sink candidates. Cypher queries, graph traversal, and static taint tracking help select relevant evidence. LINDDUN categories support privacy threat review; they do not establish a flow's purpose. If no permission-requiring anchor is identified, record that explicitly rather than inventing a PRCS.

### 4. Classify and map privacy practices

The current R-GCN predicts PAcT practice and purpose. The proposed classifier produces four evidence-linked annotation fields per event. Downstream disclosure mapping is separate from classification: a network sink does not by itself establish third-party sharing, sale, or advertising. See the architecture below.

### 5. Annotate ADPAc

The proposed in-context learning workflow prompts an LLM with a JSON record containing decompiled code keyed by class file name, the PRCS anchor, the correlated PPG, and evidence tags. The annotator identifies atomic events, personal information, the permission-requiring API, practice, purpose, applicable PDPC labels, and evidence for each annotation. Track heuristic, LLM, human, and predicted labels separately. Preserve the prompt version and model identifier. Use `Other` for a supported label outside the taxonomy and `insufficient_evidence` when a reviewed claim is unresolved and `not_assessed` when it has not been reviewed. Keep versions of the same app in the same split.

### 6. Train the classifier and captioner

Use the shared PRCS–PPG input contract and the two model architectures described below. Keep human reference annotations and captions out of inference inputs. The existing R-GCN and template/hosted LLM providers remain baselines; the expanded classifier and neural captioner are proposed.

### 7. Generate and validate disclosures

Generate one privacy caption per supported event. Validate each caption against its event record before aggregating supported findings into nutrition labels and draft notices. Flag unresolved or conflicting claims rather than guessing. Legal bases, retention periods, deletion procedures, and server-side behavior may require evidence beyond the APK. The planned consistency checks compare APK findings with policies, store disclosures, and developer documentation.

### 8. Review and maintain disclosures

The planned developer workflow supports approval, correction, and rejection before publication. APK version comparison flags changes to sources, sinks, SDKs, endpoints, or supported practices and retains the evidence behind each decision.

## Proposed model architectures

### Shared JSON input

Both models start from the same external input. The following is an illustrative schema, not a new CLI contract. `node_order` defines matrix rows (source) and columns (target). Use one binary matrix per relation when multiple directed edge types can connect the same pair; convert the matrices to sparse edge indices and relation IDs for training. If the available matrix is binary and AST-only, use an AST-only baseline and do not infer missing data-flow edges.

```json
{
  "sample_id": "app_001_prcs_017",
  "prcs": {
    "text": "location = locationManager.getLastKnownLocation(provider);",
    "anchor_node_ids": ["n1"]
  },
  "ppg": {
    "nodes": [
      {"id": "n1", "kind": "CallExpression", "token": "getLastKnownLocation"},
      {"id": "n2", "kind": "CallExpression", "token": "renderUserPosition"}
    ],
    "node_order": ["n1", "n2"],
    "edge_matrices": {"TAINT_FLOW": [[0, 1], [0, 0]]}
  }
}
```

### Stage A: Multi-task machine classification

```mermaid
flowchart LR
    J["PRCS + PPG JSON"] --> C["PRCS tokens → code encoder"]
    J --> G["PPG nodes + typed edges → R-GCN"]
    J --> E["Propose candidate events from anchors and evidence paths"]
    E --> P["Pool graph-node states for each event"]
    G --> P
    P --> F["Fuse event graph embedding and PRCS embedding"]
    C --> F
    F --> A["PAcT Practice"]
    F --> B["PAcT Purpose"]
    F --> D["PDPC"]
    F --> T["Privacy Data Type"]
    A --> R["Evidence-linked event record"]
    B --> R
    D --> R
    T --> R
    E --> R
```

| Head | Output and supervision |
|---|---|
| PAcT Practice | One of four labels per atomic event; softmax and cross-entropy. Separate distinct operations such as reading and transferring data. |
| PAcT Purpose | Four independent sigmoid outputs; multi-label binary cross-entropy. Emit only supported purposes or an unresolved evidence status. |
| PDPC | Twelve independent sigmoid outputs; multi-label binary cross-entropy. Code-only inputs may not support policy-level categories such as Privacy Contact Information or Policy Change. |
| Privacy Data Type | Eleven independent sigmoid outputs; multi-label binary cross-entropy. Retain supported fine-grained values, such as latitude, in the event record. |

Mask unassessed targets instead of treating them as negatives. Keep `Other` separate from `insufficient_evidence`. Each event record carries its ID, labels, concrete supported facts, label-level evidence IDs, and provenance. Recipient, condition, and specific purpose details come from evidence extraction or review; the four classification heads do not establish those facts by themselves.

### Stage B: PRCS–PPG to Privacy Caption

This proposed graph-to-sequence model adapts LeClair et al.'s dual-attention ConvGNN–GRU model [8]. It uses the same JSON evidence plus the selected event record produced internally by Stage A.

```mermaid
flowchart LR
    J["PRCS + PPG JSON"] --> C["PRCS embedding → Source GRU"]
    J --> G["PPG node embedding → two graph-convolution layers"]
    J --> R["Stage A: selected event record"]
    C --> I["Initialize decoder from source state + event embedding"]
    R --> I
    I --> D["Decoder GRU"]
    T["Previous caption tokens → caption embedding"] --> D
    C --> A["PRCS attention"]
    G --> B["Event-masked graph attention"]
    R --> B
    D --> A
    D --> B
    A --> F["Fuse both contexts with decoder state"]
    B --> F
    D --> F
    F --> N["Predict next token"]
    N -. "Until end token" .-> T
    N --> V["Validate completed caption"]
    R --> V
    V --> O["Caption + per-claim evidence IDs + review status"]
```

- Use a standard ConvGNN for the AST-only baseline and an R-GCN for the typed PPG variant. Preserve the post-graph GRU when reproducing the original baseline; the updated model attends directly to graph-node states. Two layers are a starting point, not a substitute for including relevant interprocedural paths.
- Train on `(PRCS + PPG, reviewed event record, human-written caption)` triples. Supply shifted reference caption tokens during training; at inference, start with a beginning-of-caption token and feed predictions back until the end token. No reference caption is required in inference JSON.
- Generate one caption per selected event. Omit unsupported purposes, recipients, and conditions. Copy evidence references from the event record, not from attention weights. If validation fails, use a supported-fields template or route the output for review.
- Example: an access call alone may support “The app can access your device’s location.” Add a map-related purpose only if the graph and event record support the link from the location value to the map use. Report static evidence as potential behavior, not confirmed runtime execution.

## Taxonomies

### PAcT: practice and purpose

The existing baseline treats both dimensions as multi-label. The proposed event-level classifier assigns one Practice per atomic event and allows multiple Purpose labels only when each has evidence.

| Dimension | Label | Working definition |
|---|---|---|
| Practice | Processing | Uses or transforms personal data on the device. |
| Practice | Collecting | Reads or gathers personal data. |
| Practice | Sharing | Transfers personal data across a boundary defined in the annotation codebook. Record the recipient and boundary separately; an internal component transfer does not by itself establish third-party sharing. |
| Practice | Other | Supported practice outside the listed classes. |
| Purpose | Functionality | Supports an app feature. |
| Purpose | Advertisement | Supports advertising or ad targeting. |
| Purpose | Analytics | Supports usage measurement or analytics. |
| Purpose | Other | Supported purpose outside the listed classes. |

### PDPC: disclosure categories

1. First-Party Collection/Use
2. Third-Party Sharing/Collection
3. User Access, Edit and Deletion
4. Data Retention
5. Data Security
6. International & Specific Audiences
7. Do Not Track
8. Policy Change
9. User Choice/Control
10. Introductory/Generic
11. Practice Not Covered
12. Privacy Contact Information

### Personal-data types

| Category | Examples |
|---|---|
| Personally Identifying Information | Name, email, phone number, address, account or device identifier |
| Financial Information | Payment method, card or bank details, CVV, salary, employer, asset value |
| Medical Information | Heart rate, blood pressure, steps, medical records |
| Location Information | Town, city, country, latitude, longitude |
| Demographic Information | Religion, gender, race, sexuality, age, ethnicity |
| Contacts | Contact names, records, counts |
| User Media and Messages | Emails, texts, photos, video, audio, user-generated content |
| History | Search, browsing, or in-app history |
| App Analytics | Launches, taps, clicks, scrolls, saved places, advertising data |
| Diagnostics | Crash logs, launch time, energy use |
| Other Data | Supported type outside the listed classes |

## Repository map

| Path | Purpose |
|---|---|
| [`adapters/`](adapters/) | Androguard APK-to-APG CSV adapter and F-Droid/AndroZoo fetchers |
| [`stage4_ppg/`](stage4_ppg/) | PPG builder, source/sink catalogs, taint propagation, Neo4j loader, Cypher runner |
| [`step2_prcs/`](step2_prcs/) | Per-flow graph slicing with provenance |
| [`step2_dataset/`](step2_dataset/) | Existing ADPPG weak labels, splits, annotation sheets, and ingest |
| [`step2_convgnn/`](step2_convgnn/) | PyTorch Geometric RGCN and graph-feature ablations |
| [`step3_caption/`](step3_caption/) | Caption providers, evidence conditions, and grounding checks |
| [`step3_policy/`](step3_policy/) | Draft notices and GDPR/CCPA mappings |
| [`step4_app/`](step4_app/) | Nutrition Facts labels and static viewer |
| [`webapi/`](webapi/), [`frontend/`](frontend/) | Read-only FastAPI and React/Vite research site |
| [`step4_eval/`](step4_eval/), [`step4_userstudy/`](step4_userstudy/) | Metrics, blind-rating packets, and ratings ingest |
| [`pplib/`](pplib/), [`pipeline/`](pipeline/) | Shared schemas, experiment manifests, and runners |
| [`configs/`](configs/) | YAML configuration, Cypher queries, and Neo4j styling |
| [`data/knowledge_base/`](data/knowledge_base/), [`data/fixtures/`](data/fixtures/) | Privacy mappings and synthetic fixtures |
| [`research/`](research/), [`legacy/`](legacy/) | Design documents and archived scripts |

## Setup and reproduction

Requires Python 3.14. Node.js 20+ is only needed for the web front end.

```bash
git clone https://github.com/navong-umd/Privacy-Caption-Generation-Project.git
cd Privacy-Caption-Generation-Project
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements-dev.txt
cp .env.example .env
```

### Run the synthetic fixture

```bash
python -m pytest tests/ -q
python -m pipeline.run_pipeline --apg data/fixtures/synthetic_apg_large --out data/run
```

The fixture requires no APK, network access, or key after installation. Outputs include `apg/`, `ppg/`, `prcs/`, `dataset/`, `convgnn/`, `captions/`, `policy/`, `eval/`, and `app/index.html` under `data/run/`. Fixture and heuristic outputs are not human-validated results.

### Analyze real APKs

```bash
pip install -r requirements-apk.txt
python -m adapters.fetch_fdroid --packages "org.connectbot" --out data/corpus
python -m pipeline.run_pipeline --apk "data/corpus/<downloaded>.apk" --out data/run_real
```

Replace `<downloaded>` with the fetched filename stem. For AndroZoo, follow its [access conditions](https://androzoo.uni.lu/access) and set `ANDRO_ZOO_KEY` in `.env`. Keep API keys and APKs out of version control.

```bash
python -m adapters.fetch_androzoo --download-index data/androzoo/latest.csv.gz
python -m adapters.fetch_androzoo --index data/androzoo/latest.csv.gz --packages "com.example.app" --out data/corpus_az
python -m pipeline.run_corpus --apks data/corpus_az --out data/corpus_run --precision
```

Replace `com.example.app` with the package under study. The corpus runner builds app-grouped dataset splits.

### Generate hosted LLM captions

The default provider uses an offline template. For a hosted provider, set `ANTHROPIC_API_KEY` or `OPENAI_API_KEY` and confirm your data-handling rules permit sending decompiled code to the provider.

```bash
pip install -r requirements-llm.txt
python -m step3_caption.generate --dataset data/run/dataset --out data/run/captions_llm --provider anthropic --limit 20
```

For predicted-label experiments, select the corresponding experiment configuration and verify the label source in the manifest.

### Inspect the graph in Neo4j

Set `NEO4J_PASSWORD` in `.env` and substitute the same value for `YOUR_PASSWORD` below. Run the Python commands in a second terminal.

```bash
docker run --rm -p 127.0.0.1:7474:7474 -p 127.0.0.1:7687:7687 -e 'NEO4J_AUTH=neo4j/YOUR_PASSWORD' neo4j:5.26
```

```bash
pip install -r requirements-neo4j.txt
python -m stage4_ppg.build_ppg --apg data/fixtures/synthetic_apg_large --out data/ppg --neo4j
python -m stage4_ppg.cypher_runner --list
```

See [DISPLAY.md](DISPLAY.md) for styling and queries.

### Build the Privacy Nutrition Facts viewer

```bash
python -m step4_app.build_app --dataset data/run/dataset --captions data/run/captions --out data/run/app
```

See [WEBSITE.md](WEBSITE.md) for the read-only research site.

## Evaluation plan

Results are pending the locked human test set. Weak and LLM labels are not treated as human references.

- **Human annotation.** Target 400 flows from a held-out app. Two annotators label the same 100 flows, then each labels 150 additional flows. Calibrate on 20 flows outside the test set. Report Cohen's kappa before adjudication. A single-app test does not measure cross-app generalization.
- **Classification.** Report per-label precision, recall, and F1, plus micro and macro F1 per head. Run a 2×2 ablation of privacy overlay and code tokens with five seeds, 95% intervals, and a paired bootstrap comparison against the full model. Compare with rule-based and TF-IDF baselines.
- **Captioning.** Compare four conditions on 60 flows: code only; code plus APIs; code plus taint path; and code plus taint path plus predicted labels. Two blinded experts rate accuracy, completeness, and clarity. Report unsupported claims separately from omissions.
- **Proposed model comparison.** Compare rules, PRCS-only TF-IDF, PPG-only R-GCN, and the fused classifier on app-grouped splits. Report per-head F1 and end-to-end event accuracy separately from classification on known event boundaries. For captions, compare event-to-template, PRCS-only GRU, AST ConvGNN–GRU, typed PPG ConvGNN–GRU, and the event-conditioned variant. Compare typed and untyped edges on the same graph with other inputs held fixed; evaluate conditioning with both human-verified and predicted events. Report claim precision, supported-fact coverage, unsupported-claim rate, and evidence traceability.
- **Disclosure validation.** Test evidence links, platform mappings, and reviewer-confirmed APK-version alerts once the expanded workflow is available.
- **Provenance.** Record the locked test set, label source, prompt or configuration version, seed, and code revision in experiment manifests. A developer study is planned subject to IRB approval.

## Limitations

Static analysis identifies possible behavior, not whether a path ran in a particular session. Runtime configuration, reflection, native code, dynamic loading, SDK behavior, and server-side processing can leave gaps. A permission does not prove collection, and an endpoint or SDK name does not establish purpose. Missing evidence is not proof that an app does not collect, share, or retain data.

## Status and roadmap

| Component | Status |
|---|---|
| APK adapter, APG, privacy overlay, flow slicing, optional Neo4j | Implemented |
| ADPPG weak-label tooling and app-grouped splits | Implemented |
| PAcT R-GCN, template/hosted LLM caption providers, and grounding checks | Implemented baselines |
| Draft GDPR/CCPA notice, Nutrition Facts viewer, read-only research site | Implemented |
| Experiment matrix | Implemented; human-reference results pending |
| Expanded ADPAc schema, ICL annotation, and label provenance | Proposed extension |
| Fused four-head PRCS–PPG classifier and event-conditioned ConvGNN–GRU captioner | Proposed; not yet implemented |
| Web APK upload, cross-disclosure checks, developer review, APK diffs | Planned |
| Human test labels, blind expert ratings, developer study | Planned; developer study subject to IRB approval |

## Related work

1. Jain et al. *PAcT: Detecting and Classifying Privacy Behavior of Android Applications.* ACM WiSec, 2022.
2. Jain et al. *PriGen: Towards Automated Translation of Android Applications' Code to Privacy Captions.* RCIS, 2021. arXiv:2305.06509.
3. Jain et al. *Automated Generation of Accurate Privacy Captions From Android Source Code Using Large Language Models* (PCapGen). arXiv:2601.06276.
4. Kunz et al. *Privacy Property Graph: Towards Automated Privacy Threat Modeling via Static Graph-based Analysis.* PoPETs, 2023.
5. Alon et al. *code2seq: Generating Sequences from Structured Representations of Code.* ICLR, 2019.
6. Rasthofer et al. *A Machine-learning Approach for Classifying and Categorizing Android Sources and Sinks.* NDSS, 2014.
7. Schlichtkrull et al. *Modeling Relational Data with Graph Convolutional Networks.* ESWC, 2018.

8. Alexander LeClair, Sakib Haque, Lingfei Wu, and Collin McMillan. 2020. *Improved Code Summarization via a Graph Neural Network*. ICPC 2020, pp. 184–195. https://doi.org/10.1145/3387904.3389268

## Team

- [Sambathchatovong Na](https://github.com/navong-umd) — Project lead; original static-analysis and document-analysis modules.
- SD Team — Research assistant; PPG, PRCS dataset, RGCN classifier, generation, evaluation tooling, and research web app.

## License

Code is released under the [MIT License](LICENSE). See [NOTICE.md](NOTICE.md) for third-party data and attributions.
