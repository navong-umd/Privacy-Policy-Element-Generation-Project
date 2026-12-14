# Privacy Elements Generation

Explaining what an Android app does with personal data using evidence from its APK.

This project statically analyzes Android applications and converts privacy-relevant findings into captions, nutrition labels, and draft policy disclosures. Its central research question is whether classifying what an app does with personal data and why, before generating text, produces better-grounded captions than prompting an LLM with code alone. A graph neural network predicts Privacy Action Taxonomy (PAcT) labels; an LLM receives those predictions and the underlying evidence. The labels can be evaluated or corrected independently of the caption.

The project targets Google Play Data Safety, Apple App Store privacy labels, and selected GDPR and CCPA/CPRA disclosure concepts. These mappings support review; they do not establish compliance.

## Motivation and contributions

- **Traceable findings.** Pair a Permission Requiring Code Segment (PRCS) with a correlated Privacy Property Graph (PPG) to connect a code-level operation to sources, sinks, components, SDKs, and data-flow evidence.
- **Classification before generation.** PriGen [2] translates permission-requiring code into captions; PCapGen [3] prompts an LLM with extracted code context. This project tests whether adding explicit graph-predicted practice and purpose labels improves captioning on unseen apps.
- **One evidence base, multiple outputs.** Generate per-flow captions and aggregate supported claims into reviewable nutrition labels and draft notices without assuming different disclosure schemas are interchangeable.

## Privacy elements

| Element | Role |
|---|---|
| Permission Requiring Code Segment (PRCS) | Decompiled code context anchored to a permission-requiring call or operation. |
| Privacy Property Graph (PPG) | Privacy-enriched program graph; the correlated slice traces evidence beyond the code segment. |
| Privacy Action Taxonomy (PAcT) | Multi-label classification of practice and purpose. |
| Privacy Data Practice Categories (PDPC) | Higher-level categories for organizing disclosures. |
| Annotated Dataset of Privacy Actions (ADPAc) | Evidence-linked data-type, practice, and purpose annotations with provenance. The existing tooling uses the earlier name `ADPPG`. |
| Privacy Caption (PCap) | Plain-English description of a privacy-relevant operation or flow. |
| Privacy Nutrition Label (PNLb) | Structured per-app summary presented in the Privacy Nutrition Facts viewer. |
| Privacy Policy | Draft notice or policy assembled from supported findings and developer-supplied information. |

## Pipeline

```mermaid
flowchart TD
    APK(["Android APK<br/>Local file, AndroZoo"]):::input

    subgraph S1["Static analysis"]
        DIS["APK disassembly<br/><i>Androguard</i>"]:::done --> APG["App Property Graph (APG)<br/><i>AST + MCG + ICFG + DDG; jSON/CSV export</i>"]:::done
        KB["Android privacy knowledge base<br/><i>SuSi, curated Permission Requiring APIs, personal-data mappings, SDK catalog</i>"]:::done --> PPG
        APG --> PPG["Privacy Property Graph (PPG)<br/><i>Sources, sinks, taint, permissions, SDKs, LINDDUN</i>"]:::done
        PPG -.-> NEO["Neo4j graph inspection<br/><i>Optional; Cypher queries</i>"]:::done
        PPG --> EV["Per-flow evidence extraction<br/><i>Permission-requiring code context, correlated PPG slice, provenance</i>"]:::done
        UPLOAD["Web-based APK ingestion"]:::planned -.-> DIS
    end
    APK --> DIS
    APK -.-> UPLOAD

    subgraph S2["Dataset and learning"]
        WEAK["Weak heuristic labels"]:::done --> DS["Existing ADPPG dataset tooling<br/><i>App-grouped splits and annotation support</i>"]:::done
        DS --> RGCN["ConVGNN baseline: RGCN<br/><i>Practice and Purpose heads</i>"]:::done --> PRED["Per-flow PAcT predictions"]:::done
        DS -.-> ADPAC["Annotated Dataset of Privacy Actions<br/><i>ADPAc: data type, practice, purpose, provenance</i>"]:::planned
        ICL["LLM-assisted annotation<br/><i>In-context learning on PRCS + PPG</i>"]:::planned -.-> ADPAC
        ADPAC -.-> VAR["ConVGNN GRU and ConVGNN Attention"]:::planned
        HUMAN["Human PAcT reference labels<br/><i>400 held-out flows; two annotators</i>"]:::planned
    end
    EV --> DS
    EV -.-> ICL
    EV -.-> HUMAN

    subgraph S3["Generation and disclosure"]
        CAP["Privacy Element Generation <br/><i>NMT Model (Privacy Caption)/ Classification Model (Privacy Nutrition Labels): Models receives predicted labels and code/graph evidence</i>"]:::done --> GRD["Grounding check<br/><i>Flag unsupported claims</i>"]:::done
        GRD --> POL["Draft privacy notice and policy<br/><i>Existing GDPR and CCPA mappings</i>"]:::done
        GRD --> NUT["Privacy Nutrition Label (PNLb)<br/><i>Privacy Nutrition Facts viewer</i>"]:::done
        GRD -.-> MAP["Expanded disclosure mapping<br/><i>PDPC, Google Play, Apple, GDPR, CCPA/CPRA</i>"]:::planned
        MAP -.-> CHECK["Cross-disclosure consistency checks"]:::planned
        CHECK -.-> REVIEW["Developer review<br/><i>Approve, correct, or reject</i>"]:::planned
        DIFF["APK version comparison"]:::planned -.-> REVIEW
    end
    EV --> CAP
    PRED --> CAP
    EV -.-> MAP
    EV -.-> DIFF

    subgraph S4["Evaluation"]
        MATRIX["Experiment matrix<br/><i>2×2 ablation, baselines, four caption conditions</i>"]:::done
        MATRIX -.-> SCORE["Held-out classification evaluation"]:::planned
        MATRIX -.-> RATE["Blind expert caption rating"]:::planned
        STUDY["Developer user study<br/><i>Subject to IRB approval</i>"]:::planned
    end
    RGCN --> MATRIX
    CAP --> MATRIX
    HUMAN -.-> SCORE
    REVIEW -.-> STUDY

    classDef input fill:#1f2937,stroke:#60a5fa,color:#fff;
    classDef done fill:#064e3b,stroke:#34d399,color:#ecfdf5;
    classDef planned fill:#1f2937,stroke:#fbbf24,color:#fde68a,stroke-dasharray:5 3;
```

Green boxes denote implemented components. Dashed amber boxes denote planned work or evaluation awaiting human reference data. The experiment matrix is implemented; human-reference results are pending.

### 1. Ingest and analyze the APK

The command-line pipeline accepts an APK or a prebuilt App Property Graph (APG). The expanded ingestion design inventories decompiled code, `AndroidManifest.xml`, permissions, components, resources, third-party libraries, configuration, endpoint candidates, and network-security settings. The current research website is read-only; APK upload is planned.

### 2. Build the App Property Graph

The APG combines an abstract syntax tree (AST), method call graph (MCG), interprocedural control-flow graph (ICFG), and data-dependence graph (DDG). CSV exports support reproducible runs; the optional Neo4j integration supports graph inspection and Cypher queries.

### 3. Extract the PRCS and correlated PPG

The PPG overlays the APG with sensitive sources and sinks, permissions, SDK attribution, taint paths, and provenance. SuSi [6] and curated Android API mappings identify source and sink candidates. Cypher queries, graph traversal, and static taint tracking help select relevant evidence. LINDDUN categories support privacy threat review; they do not establish a flow's purpose. If no permission-requiring anchor is identified, record that explicitly rather than inventing a PRCS.

### 4. Classify and map privacy practices

The current RGCN predicts PAcT practice and purpose. The expanded Graph2Seq design maps evidence-linked classifications to PDPC, Google Play Data Safety, Apple privacy labels, and selected GDPR and CCPA/CPRA concepts. These are separate schemas: a network sink does not by itself establish third-party sharing, sale, or advertising.

### 5. Annotate ADPAc

The proposed in-context learning workflow prompts an LLM with a JSON record containing decompiled code keyed by class file name, the PRCS anchor, the correlated PPG, and evidence tags. The annotator identifies the personal information, permission-requiring API, practice, purpose, and evidence for each label. Track heuristic, LLM, human, and predicted labels separately. Preserve the prompt version and model identifier. Use `Other` for a supported label outside the taxonomy and `unknown` as an evidence status when no label is justified. Keep versions of the same app in the same split.

### 6. Train and compare models

| Model | Role |
|---|---|
| `ConVGNN` | Implemented relational graph convolutional network (RGCN) with multi-label Practice and Purpose heads. |
| `ConVGNN GRU` | Proposed gated recurrent unit (GRU) variant for ordered evidence such as data-flow paths. |
| `ConVGNN Attention` | Proposed attention variant for graph or path context, classification, and label-conditioned caption decoding. |

Inputs are PRCS text or tokens and the correlated PPG represented by nodes and typed edges. Reference captions and labels can supervise or evaluate the decoder, but must not be used as classifier inputs on held-out apps. If earlier-stage drafts are used as inputs in a separate experiment, generate them from inference-time evidence and report that condition separately.

### 7. Generate and validate disclosures

Give the caption generator the predicted practice and purpose, available data-type tags, APIs, and taint path. Flag unsupported claims about data, recipients, or purposes. Aggregate supported findings into labels and draft notices. The planned consistency checks compare APK findings with the privacy policy, store disclosures, and developer documentation. Record unresolved topics rather than guessing; legal bases, retention periods, deletion procedures, and server-side behavior may require evidence beyond the APK.

### 8. Review and maintain disclosures

The planned developer workflow supports approval, correction, and rejection before publication. APK version comparison flags changes to sources, sinks, SDKs, endpoints, or supported practices and retains the evidence behind each decision.

## Taxonomies

### PAcT: practice and purpose

Both dimensions are multi-label. Assign multiple labels only when each has evidence.

| Dimension | Label | Working definition |
|---|---|---|
| Practice | Processing | Uses or transforms personal data on the device. |
| Practice | Collecting | Reads or gathers personal data. |
| Practice | Sharing | Transfers personal data to a server, third party, or another component. Record the recipient and boundary separately. |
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
- **Disclosure validation.** Test evidence links, platform mappings, and reviewer-confirmed APK-version alerts once the expanded workflow is available.
- **Provenance.** Record the locked test set, label source, prompt or configuration version, seed, and code revision in experiment manifests. A developer study is planned subject to IRB approval.

## Limitations

Static analysis identifies possible behavior, not whether a path ran in a particular session. Runtime configuration, reflection, native code, dynamic loading, SDK behavior, and server-side processing can leave gaps. A permission does not prove collection, and an endpoint or SDK name does not establish purpose. Missing evidence is not proof that an app does not collect, share, or retain data.

## Status and roadmap

| Component | Status |
|---|---|
| APK adapter, APG, privacy overlay, flow slicing, optional Neo4j | Implemented |
| ADPPG weak-label tooling and app-grouped splits | Implemented |
| RGCN, predicted-label captioning, and grounding checks | Implemented |
| Draft GDPR/CCPA notice, Nutrition Facts viewer, read-only research site | Implemented |
| Experiment matrix | Implemented; human-reference results pending |
| Expanded ADPAc schema, ICL annotation, and label provenance | Proposed extension |
| GRU and attention variants, expanded data-type and PDPC outputs | Planned |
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

## Team

- [Sambathchatovong Na](https://github.com/navong-umd) — Project lead; original static-analysis and document-analysis modules.
- Ali Ferris — Research assistant; PPG, PRCS dataset, RGCN classifier, generation, evaluation tooling, and research web app.

## License

Code is released under the [MIT License](LICENSE). See [NOTICE.md](NOTICE.md) for third-party data and attributions.
