# Rewrite workbook: Abstract and Chapter 1

**How this works.** You write, I record, check and insert. I do not suggest wording.

1. For each paragraph below, read the facts it uses (section A, B, C) and the old text.
2. Write the paragraph in your own words, as you would explain it to your supervisor. Start from the facts and your own experience, not from the old sentences.
3. Type it under **YOUR TEXT**. Leave it empty if you want to skip it for now.
4. Tell me "check Abstract" (or any section). I check every fact against the code and records, list problems, and when it is right I put it into the Word file.

Marks: `FLAGGED` = Turnitin highlighted the sentence (at least half of its words); `not flagged` = it did not. Turnitin shows only a probability, and it does not say why. Keep only what is true; delete anything you cannot stand behind in the viva.


## A. Facts you can build on (checked against the code, data and git history)

| # | Fact | Where to check |
|---|---|---|
| F1 | Stack: FastAPI backend (SQLAlchemy, Alembic), PostgreSQL app database, React 19 + MUI + Vite frontend; one Docker container serves both. | `CLAUDE.md`, `Dockerfile` |
| F2 | Three roles (administrator, pharmacist, reviewer); JWT login, Argon2 password hashing; self-registration approved by an administrator. | `services/auth_service.py`, `registration_service.py` |
| F3 | OCR order in the code: Azure AI Document Intelligence (prebuilt-read) first, then Google Vision, then Tesseract. Azure was added on 18 Nov 2026 (commit 13894c4). | `services/ocr/contract.py:53`, `engines.py` |
| F4 | TrOCR re-reads individual low-confidence lines (crop retry, flag `ENABLE_TROCR_RETRY`, on by default). PaddleOCR line detection is a separate flag. | `engines.py`, `pipeline.py` |
| F5 | Server-side verification gate: five required fields (drug, route, strength, dose, frequency). A session can be confirmed only when all five are matched to the catalogue. Placeholder values are rejected (HTTP 422). | `services/field_verification.py` |
| F6 | Recommendations run only on pharmacist-confirmed medicines; otherwise the API returns an error. | `api/v1/therapeutic_alternatives.py` |
| F7 | Mandatory filters before scoring: same active moiety, compatible route, compatible dosage form, comparable strength. | `therapeutic/mandatory_filters.py` |
| F8 | Score: nine components, weights sum to 100: indication 35, ATC/therapeutic class 15, mechanism 10, target/pathway 5, route 10, dosage form 5, patient population 10, contraindication assessment 5, interaction-assessment coverage 5. Additive, so the breakdown is exact. It measures coverage/similarity, not clinical confidence. | `therapeutic/scoring.py` |
| F9 | Orange Book: 48,502 rows loaded. Sub-letter rule (AB1, AB2, AB3 are not interchangeable). Evidence only, never auto-substitutes. | `therapeutic/orange_book.py` |
| F10 | Label evidence: 136,167 FDA label sections in the catalogue. Production retrieval is keyword search over them. Semantic (FAISS) retrieval and the Groq summary exist but are off by default. | `therapeutic/rag_evidence.py`, `core/config.py` |
| F11 | Explanation: exact additive attribution is the default. Real SHAP/LIME exist behind flags that are off by default. | `therapeutic/xai.py`, `research_eval/xai_real.py` |
| F12 | Catalogue (from FDA NDC, DrugBank, FDA SPL): 929,832 product records, 41,020 medicines, 373,959 aliases, 88,891 strengths. | `data/medicine_catalog.sqlite3` (table counts) |
| F13 | Pharmacist corrections and confirmations are stored append-only by the application. I found no database trigger or permission that enforces it. | `api/v1/clinical.py`, `alembic/` (searched) |
| F14 | Targets fixed in advance: WER < 15%, CER < 10%, Precision@3 >= 0.70, Recall@3 >= 0.60, BERTScore F1 >= 0.80. | `research_eval/metric_status.py` |
| F15 | Known evaluation design problems: the RQ1 harness uses simulated engine outputs; RQ2 Precision@3/Recall@3 are identical across conditions by construction. | `research_eval/service.py`, `ocr_engines.py`; report 4.4 and 4.5 |
| F16 | Repo history: 74 commits, 5 Aug to Nov 2026 (27 in Aug, 9 in Oct, 38 in Nov). The first commit (5 Aug) already contained the FastAPI + React app, a re-platform of the earlier Streamlit prototype (`_reference-old-project/`). Spec: `docs/PharmaAssist_Complete_Specification.md`. Plan: `docs/DEVIATION_REMEDIATION_PLAN.md`. | `git log` |
| F17 | Data handling: synthetic prescriptions only, no patient data, registration IDs encrypted. | `CLAUDE.md` |

**Background (what your reference list supports)**

| # | Source | What it supports |
|---|---|---|
| B1 | World Health Organization (2017) | Medication Without Harm: aim to cut severe, avoidable medication-related harm by 50% in 5 years |
| B2 | Lambert et al. (1999) | Look-alike (orthographic) and sound-alike (phonetic) similarity as a risk factor in drug-name confusion |
| B3 | Aronson (2009) | Definitions and classification of medication errors. Check that the paper itself names illegible handwriting before you cite it for that |
| B4 | Rudin (2019) | Black-box models are a problem for high-stakes decisions |
| B5 | Tonekaboni (2019); Ancker (2017); Parasuraman & Manzey (2010) | What clinicians want from explanations; alert fatigue; over-reliance on automation |
| B6 | **No source in your list** | Handwritten prescriptions normal in Pakistani clinics; few pharmacists; several hundred prescriptions a day; OCR improving over ten years; substitution done with no formal tool. Give a source or state it as your own observation |

## B. Statements in the current text that do not match the code or records (fix or justify)

- **M1 Feature flags (1.5).** The text says OCR, verification, recommendation, regulatory equivalence, evidence retrieval and explainability each have their own flag. In `config.py` there is no flag for verification or recommendation, and OCR has only sub-flags (TrOCR retry, Paddle detect). Flags exist for Orange Book, label retrieval, the structural-similarity bonus, SHAP/LIME, Groq and BERTScore.
- **M2 Azure (Abstract, 1.5).** "Very good results" and "free": the report contains no measured OCR comparison (RQ1 is not reported) and Azure was added on 18 Nov. Say only what you observed. Check which Azure tier and limits you used.
- **M3 Hosting (1.5).** The text says Hugging Face Spaces. The repo's `CLAUDE.md` says the HF Space is paused (HF requires PRO for Docker Spaces) and Fly.io is the free path. State where it is actually live.
- **M4 Abstract: "all work as designed".** Check against 4.3 and 4.8/4.9, where the report itself records problems (for example the ibuprofen candidate list and strength moving into the gate).
- **M5 Provenance and ethics.** The repo's `CLAUDE.md` names a different student (Muhammad Zohaib, CSCK700, ethics 18274). "I picked", "I built" and the ethics statement must be true for you. You said you would explain the history; please do before Abstract/Ch.1 are finalised.

## C. Questions only you can answer (write only what really happened)

- **Q1** Why this project? What did you see yourself, where and when?
- **Q2** The colleague: their role, what they said, when.
- **Q3** The pharmacist(s): how many, which setting, when, what they said, whether they saw the nine score components. Informal chat vs study participant matters for Section 3.7.
- **Q4** The Pakistan setting: what you observed. Do you have any source for the workload and pharmacist numbers?
- **Q5** The OCR choice: which images you tried, what you saw, which Azure tier.
- **Q6** Scope rounds: how many, with whom, when.
- **Q7** Where the app is live now, and since when.


## D. Paragraphs

### A1  (ABSTRACT)

<!-- paraId:4D7CAFFC -->

Flagged sentences: 6 of 6. Uses: B1, B2, B3, B6, Q1, Q2, Q3, M5


1. [FLAGGED] I picked this project because of a problem I have seen myself.
2. [FLAGGED] Many prescriptions are still handwritten, and my colleague told me the same thing.
3. [FLAGGED] A second problem comes up at the pharmacy.
4. [FLAGGED] When the medicine is not available, the pharmacist suggests a replacement by their own judgement.
5. [FLAGGED] A pharmacist I spoke to agreed that both are real problems, and that nothing formal exists to help with them.
6. [FLAGGED] This is a known cause of medication error, especially when handwriting is unclear or two drug names look and sound alike.

**YOUR TEXT:**

> 

---

### A2  (ABSTRACT)

<!-- paraId:43783302 -->

Flagged sentences: 9 of 9. Uses: F3, F5, F6, F8, F9, F10, F11, Q3, M2


1. [FLAGGED] So I built MediScan.
2. [FLAGGED] It is a human-in-the-loop, explainable AI prototype.
3. [FLAGGED] It reads a prescription image, and then it stops.
4. [FLAGGED] The pharmacist must check and confirm every extracted field before the system goes any further.
5. [FLAGGED] I made this a hard rule because it is medicine, and a mistake can cost a life.
6. [FLAGGED] After confirmation, MediScan suggests alternative medicines.
7. [FLAGGED] Each one comes with a nine-component relevance score, FDA Orange Book equivalence evidence, matching drug-label text, and an exact, analytically computed breakdown of how the score was made.
8. [FLAGGED] I discussed the scoring components with a pharmacist.
9. [FLAGGED] For OCR I used Azure AI Document Intelligence as the main engine, because the results were very good and it is free.

**YOUR TEXT:**

> 

---

### A3  (ABSTRACT)

<!-- paraId:7549B31B -->

Flagged sentences: 8 of 9. Uses: F1, F5, F8, F9, F12, F16, Q6, Q7, M3, M4


1. [FLAGGED] I followed Design Science Research.
2. [FLAGGED] The hardest part was finalizing the specifications.
3. [FLAGGED] I studied a lot and did several rounds of scope validation before I fixed the scope and started development.
4. [FLAGGED] The build went well after that.
5. [FLAGGED] The application is live on a managed cloud platform and runs the full pharmacist workflow from start to finish.
6. [FLAGGED] It searches a catalogue of over nine hundred thousand product records from FDA and DrugBank sources.
7. [FLAGGED] I checked the running system directly.
8. [not flagged] The server-side verification gate, the nine-component scoring model and the passive regulatory-equivalence layer all work as designed.
9. [FLAGGED] One full worked example on the live catalogue is included in this report.

**YOUR TEXT:**

> 

---

### A4  (ABSTRACT)

<!-- paraId:27691BC8 -->

Flagged sentences: 11 of 11. Uses: F13, F14, F15, M5 (numbers: report 4.1, 3.5)


1. [FLAGGED] The evaluation is the incomplete part.
2. [FLAGGED] I set three research questions with pass/fail thresholds in advance.
3. [FLAGGED] They cover extraction accuracy, recommendation quality and evidence grounding.
4. [FLAGGED] I could not report any of them.
5. [FLAGGED] I have only one confirmed case, and the target was twenty-five to thirty.
6. [FLAGGED] My aim in this project was to prove the idea, and the time was short.
7. [FLAGGED] A fourth question, about pharmacist trust, needed a small panel study.
8. [FLAGGED] Because of the timeline, I did not get ethics approval, so the study could not start.
9. [FLAGGED] I did not want to write made-up numbers, so these results are marked as data collection still pending.
10. [FLAGGED] I also recorded nine implementation limitations.
11. [FLAGGED] For example, the chemical-similarity bonus in the ranking does not yet fully follow my own safety principle, and the audit trail is append-only by application convention, not enforced by the database.

**YOUR TEXT:**

> 

---

### A5  (ABSTRACT)

<!-- paraId:065B7CA2 -->

Flagged sentences: 4 of 4. Uses: F15, report 5.3


1. [FLAGGED] So MediScan can be built, and its parts work together properly.
2. [FLAGGED] But I cannot yet say it works well on real prescriptions at clinical scale, because the evidence is not there.
3. [FLAGGED] The next steps are to complete the evaluation dataset, fix two metrics that were badly designed, and get ethics approval for the pharmacist panel.
4. [FLAGGED] If I started again, I would use spec-driven development.

**YOUR TEXT:**

> 

---

### 1.1-1  (1.1 Background)

<!-- paraId:014B1F08 -->

Flagged sentences: 7 of 7. Uses: B6


1. [FLAGGED] Giving a medicine to a patient is one of the most common things that happens in healthcare.
2. [FLAGGED] The prescription is how the doctor's instruction reaches the pharmacist.
3. [FLAGGED] This handover does not always go well.
4. [FLAGGED] Handwritten prescriptions are still common in many countries, and unclear ones get misread.
5. [FLAGGED] Drug names make it worse.
6. [FLAGGED] Many names look alike and sound alike.
7. [FLAGGED] One unclear letter can change one medicine into a different one.

**YOUR TEXT:**

> 

---

### 1.1-2  (1.1 Background)

<!-- paraId:39F21BAC -->

Flagged sentences: 9 of 9. Uses: B1, B2, B3


1. [FLAGGED] The effects are well documented.
2. [FLAGGED] Medication errors cause a lot of harm that could be avoided.
3. [FLAGGED] In 2017 the World Health Organization started a global patient safety challenge called Medication Without Harm.
4. [FLAGGED] Its aim was to cut severe, avoidable medication-related harm by half in five years (World Health Organization, 2017).
5. [FLAGGED] A good share of this harm begins when the prescription is written or transcribed.
6. [FLAGGED] The literature names unclear handwriting and look-alike drug names as repeated causes (Aronson, 2009; Lambert et al., 1999).
7. [FLAGGED] This is not one country's problem.
8. [FLAGGED] Wherever handwritten prescriptions are used every day, the same thing happens.
9. [FLAGGED] The doctor writes in a hurry, and the pharmacist cannot ask what he meant.

**YOUR TEXT:**

> 

---

### 1.1-3  (1.1 Background)

<!-- paraId:181C5DF2 -->

Flagged sentences: 7 of 7. Uses: B6, Q1, Q2, Q4


1. [FLAGGED] This project is based in Pakistan, and here the problem is easy to see.
2. [FLAGGED] Handwritten prescriptions are still normal in many outpatient clinics.
3. [FLAGGED] There are few pharmacists for the number of prescriptions.
4. [FLAGGED] From what I have seen, one community pharmacist may read several hundred prescriptions in a day.
5. [FLAGGED] With this load, a misread name is not rare.
6. [FLAGGED] It is a regular risk, and the tools available today do nothing about it.
7. [FLAGGED] I have also seen handwritten prescriptions myself, and a colleague told me the same.

**YOUR TEXT:**

> 

---

### 1.1-4  (1.1 Background)

<!-- paraId:134CBE4B -->

Flagged sentences: 8 of 8. Uses: B6, Q3


1. [FLAGGED] There is a second problem.
2. [FLAGGED] Sometimes the prescribed medicine is not available at the pharmacy.
3. [FLAGGED] It may be out of stock, discontinued, not stocked, or too costly for the patient.
4. [FLAGGED] The pharmacist then has to decide if another product can replace it.
5. [FLAGGED] I have faced this myself at the pharmacy.
6. [FLAGGED] The pharmacist suggests a replacement from their own judgement.
7. [FLAGGED] This decision matters clinically, but most pharmacists make it with no formal tool.
8. [FLAGGED] They use their training, their memory and whatever reference is nearby.

**YOUR TEXT:**

> 

---

### 1.1-5  (1.1 Background)

<!-- paraId:022D11A0 -->

Flagged sentences: 9 of 9. Uses: B4, B6


1. [FLAGGED] Technology has helped in general, but not here.
2. [FLAGGED] OCR has improved a lot in the last ten years, and there are many drug-information websites.
3. [FLAGGED] What is missing is one tool that joins both tasks.
4. [FLAGGED] Existing platforms do not read prescription images.
5. [FLAGGED] They also do not reason about regulated therapeutic equivalence.
6. [FLAGGED] Most AI systems that give recommendations are "black boxes".
7. [FLAGGED] They give an answer and do not show how they reached it.
8. [FLAGGED] In clinical work this is a known barrier to adoption (Rudin, 2019).
9. [FLAGGED] A professional who is responsible for the outcome will not easily act on a recommendation when the reason is hidden.

**YOUR TEXT:**

> 

---

### 1.1-6  (1.1 Background)

<!-- paraId:1609DA74 -->

Flagged sentences: 7 of 7. Uses: F5, F8, F9, F10, F11, Q3


1. [FLAGGED] This project sits in that gap.
2. [FLAGGED] I built MediScan, a working prototype decision-support system.
3. [FLAGGED] It reads a prescription image and extracts the medicine and dosage.
4. [FLAGGED] The pharmacist has to verify and confirm what was extracted.
5. [FLAGGED] Then it suggests therapeutically relevant alternatives.
6. [FLAGGED] Each one has a transparent score, regulatory equivalence evidence, an explanation based on sources, and an explainable-AI attribution.
7. [FLAGGED] I spoke with a pharmacist while planning this work, and they agreed that both problems are real.

**YOUR TEXT:**

> 

---

### 1.2-1  (1.2 Problem Statement)

<!-- paraId:284E2503 -->

Flagged sentences: 1 of 1. Uses: B6


1. [FLAGGED] Pharmacists face two connected difficulties, and current tools do not support either one well.

**YOUR TEXT:**

> 

---

### 1.2-2  (1.2 Problem Statement)

<!-- paraId:58EEA880 -->

Flagged sentences: 4 of 4. Uses: B6


1. [FLAGGED] The first is interpretation.
2. [FLAGGED] A prescription must be read correctly before anything else can happen.
3. [FLAGGED] An error here spreads.
4. [FLAGGED] If a name is misread, the wrong medicine is considered, and every later step carries that mistake.

**YOUR TEXT:**

> 

---

### 1.2-3  (1.2 Problem Statement)

<!-- paraId:56C30A1E -->

Flagged sentences: 4 of 4. Uses: F7, F9


1. [FLAGGED] The second is substitution.
2. [FLAGGED] When the prescribed medicine cannot be supplied, the pharmacist must find a suitable alternative.
3. [FLAGGED] This means checking active ingredient, strength, dosage form, route of administration, and whether the substitution is allowed by regulators.
4. [FLAGGED] Pharmacists do this informally, with no systematic support.

**YOUR TEXT:**

> 

---

### 1.2-4  (1.2 Problem Statement)

<!-- paraId:13681604 -->

Flagged sentences: 4 of 4. Uses: B4, B5


1. [FLAGGED] A third difficulty affects both.
2. [FLAGGED] Any automated tool added to this workflow must earn the pharmacist's trust.
3. [FLAGGED] A tool that gives an answer without a reason is unlikely to be used.
4. [FLAGGED] Arguably it should not be used, because the pharmacist keeps the legal and ethical responsibility for the outcome.

**YOUR TEXT:**

> 

---

### 1.2-5  (1.2 Problem Statement)

<!-- paraId:1B214743 -->

Flagged sentences: 3 of 3. Uses: F5, F6


1. [FLAGGED] So the problem is this.
2. [FLAGGED] Pharmacists do not have a decision-support tool that reads prescription images, proposes therapeutically relevant alternatives backed by authoritative regulatory and label evidence, and explains its reasoning clearly enough to be trusted.
3. [FLAGGED] The pharmacist, not the system, must stay the decision-maker.

**YOUR TEXT:**

> 

---

### 1.3-1  (1.3 Objectives)

<!-- paraId:2961D31A -->

Flagged sentences: 1 of 1. Uses: F5, F6


1. [FLAGGED] My main objective was to design, build and evaluate a working prototype that helps pharmacists make safer and faster decisions in the substitution workflow.

**YOUR TEXT:**

> 

---

### 1.3-2  (1.3 Objectives)

<!-- paraId:28EC4851 -->

Flagged sentences: 1 of 1. Uses: -


1. [FLAGGED] The supporting objectives were:

**YOUR TEXT:**

> 

---

### 1.3-3  (1.3 Objectives)

<!-- paraId:0B9F03ED -->

Flagged sentences: 1 of 1. Uses: F3, F4


1. [FLAGGED] a. To build a multi-engine OCR pipeline that extracts medicine name, strength, dosage form and route from prescription images.

**YOUR TEXT:**

> 

---

### 1.3-4  (1.3 Objectives)

<!-- paraId:6E664CEC -->

Flagged sentences: 1 of 1. Uses: F5


1. [FLAGGED] b. To give the pharmacist a verification interface where the pharmacist inspects, corrects and confirms every extracted field before any further processing.

**YOUR TEXT:**

> 

---

### 1.3-5  (1.3 Objectives)

<!-- paraId:65A1F1EB -->

Flagged sentences: 1 of 1. Uses: F7, F8


1. [FLAGGED] c. To build a recommendation engine that retrieves candidate medicines from a trusted drug-knowledge catalogue, applies mandatory eligibility filters and calculates a transparent, weighted relevance score.

**YOUR TEXT:**

> 

---

### 1.3-6  (1.3 Objectives)

<!-- paraId:10CAABB3 -->

Flagged sentences: 1 of 1. Uses: F9


1. [FLAGGED] d. To add an authoritative regulatory therapeutic-equivalence layer, so that substitution suggestions are based on official equivalence determinations, not on heuristics alone.

**YOUR TEXT:**

> 

---

### 1.3-7  (1.3 Objectives)

<!-- paraId:4A29B803 -->

Flagged sentences: 1 of 1. Uses: F10


1. [FLAGGED] e. To base each recommendation on retrieved drug-label evidence, which reduces the risk of unsupported claims.

**YOUR TEXT:**

> 

---

### 1.3-8  (1.3 Objectives)

<!-- paraId:3D851798 -->

Flagged sentences: 1 of 1. Uses: F8, F11


1. [FLAGGED] f. To add explainable-AI techniques, so that the pharmacist can see how each recommendation was scored.

**YOUR TEXT:**

> 

---

### 1.3-9  (1.3 Objectives)

<!-- paraId:35E6E727 -->

Flagged sentences: 5 of 5. Uses: F14, F15


1. [FLAGGED] One more objective applies to all six: research integrity.
2. [FLAGGED] I would not state any performance metric or equivalence claim without real data behind it.
3. [FLAGGED] If a source was incomplete, the system would say the metric is unavailable rather than give an estimate.
4. [FLAGGED] This rule shaped the design of the system and the way results are written in this report.
5. [FLAGGED] It appears in every chapter.

**YOUR TEXT:**

> 

---

### 1.4-1  (1.4 Scope)

<!-- paraId:5BBB2028 -->

Flagged sentences: 2 of 3. Uses: F2, F5, F7, F9, F10, F11, F13, F15, F17


1. [not flagged] In scope.
2. [FLAGGED] The project covers image-based extraction of prescription fields; a human-in-the-loop verification workflow; retrieval and ranking of therapeutically relevant alternatives with a transparent score for each component; a regulatory therapeutic-equivalence evidence layer; explanations based on official label text; explainable-AI attributions; role-based access for pharmacist, reviewer and administrator roles, with authentication and audit trails; and a separate evaluation layer to measure technical performance.
3. [FLAGGED] I used only test prescriptions that contain no personal information, together with publicly available drug datasets for development and testing.

**YOUR TEXT:**

> 

---

### 1.4-2  (1.4 Scope)

<!-- paraId:34CD7779 -->

Flagged sentences: 6 of 6. Uses: F6, F17


1. [FLAGGED] Out of scope.
2. [FLAGGED] The project does not do autonomous prescribing, dispensing or automatic drug substitution.
3. [FLAGGED] It does not process real patient records or any personally identifiable information.
4. [FLAGGED] It does not claim to be a clinical source of truth.
5. [FLAGGED] Drug-drug interaction checking is a possible future extension, not a core deliverable.
6. [FLAGGED] This is a research-grade prototype, not a production clinical system.

**YOUR TEXT:**

> 

---

### 1.4-3  (1.4 Scope)

<!-- paraId:496D27BC -->

Flagged sentences: 3 of 3. Uses: F5, F6


1. [FLAGGED] I drew this line for safety.
2. [FLAGGED] It is medicine, and a mistake can cost a life.
3. [FLAGGED] The pharmacist makes the final decision every time, and the system is not allowed to decide instead.

**YOUR TEXT:**

> 

---

### 1.5-1  (1.5 Methodology in Brief)

<!-- paraId:66F40B05 -->

Flagged sentences: 8 of 8. Uses: F16, Q6, M1


1. [FLAGGED] I followed Design Science Research.
2. [FLAGGED] This means build, demonstrate and evaluate, and then repeat the cycle.
3. [FLAGGED] Chapter 3 explains why I chose it and how each stage was done.
4. [FLAGGED] Fixing the scope was the hardest part.
5. [FLAGGED] I read a lot and went through several rounds of scope validation before I started development.
6. [FLAGGED] I built the system as a modular web application.
7. [FLAGGED] Each capability (OCR, verification, recommendation, regulatory equivalence, evidence retrieval and explainability) is behind its own feature flag.
8. [FLAGGED] So if an optional capability is not available, the platform degrades gracefully and does not fail.

**YOUR TEXT:**

> 

---

### 1.5-2  (1.5 Methodology in Brief)

<!-- paraId:3B57B4D4 -->

Flagged sentences: 12 of 12. Uses: F1, F3, F4, F5, F6, F7, F8, F9, F10, F11, M1, M2, M3


1. [FLAGGED] MediScan is a FastAPI backend with a React single-page frontend.
2. [FLAGGED] It runs as a single Docker container on Hugging Face Spaces, with an external managed Postgres database.
3. [FLAGGED] The pharmacist signs in and uploads a prescription image.
4. [FLAGGED] A sequential OCR stack then extracts candidate text.
5. [FLAGGED] Azure AI Document Intelligence is the main engine, because it gave very good results and costs nothing.
6. [FLAGGED] Google Vision and Tesseract are fallbacks, and TrOCR is a second check for low-confidence results.
7. [FLAGGED] Nothing moves forward until the pharmacist goes through every extracted field (drug name, route, strength, dose and frequency) and confirms or corrects each one against a catalogue of marketed medicines.
8. [FLAGGED] The system does not let a session continue while any required field is unresolved.
9. [FLAGGED] Only a confirmed field can go to the recommendation engine.
10. [FLAGGED] The engine first applies mandatory eligibility filters (matching ingredient, route, dosage form and strength).
11. [FLAGGED] It then scores the remaining candidates on nine weighted clinical-relevance components, which I discussed with a pharmacist.
12. [FLAGGED] Where available, each candidate also gets a regulatory therapeutic-equivalence rating from the FDA Orange Book, supporting label evidence from a Structured Product Labeling corpus, and a feature-by-feature explanation of how its score was built.

**YOUR TEXT:**

> 

---

### 1.5-3  (1.5 Methodology in Brief)

<!-- paraId:367FDA99 -->

Flagged sentences: 6 of 6. Uses: F14, F15


1. [FLAGGED] I also built a separate evaluation layer, for reviewers, next to the pharmacist application.
2. [FLAGGED] It was meant to measure the system on three core research questions: extraction accuracy, recommendation quality and evidence grounding.
3. [FLAGGED] Each has a metric and an acceptance threshold fixed in advance, so nothing is judged after the fact.
4. [FLAGGED] A fourth, exploratory question was planned on how explanation affects pharmacist trust.
5. [FLAGGED] It would be evaluated descriptively, not against a pass/fail threshold.
6. [FLAGGED] Chapter 4 reports how far I could run this evaluation layer in the time I had.

**YOUR TEXT:**

> 

---

### 1.6-1  (1.6 Expected Outcomes)

<!-- paraId:192E8A9A -->

Flagged sentences: 3 of 3. Uses: F5, F6


1. [FLAGGED] The main expected outcome was a working prototype that I could demonstrate.
2. [FLAGGED] It takes a pharmacist from a prescription image to a set of evidenced, explained and therapeutically relevant alternatives.
3. [FLAGGED] A human confirmation gate sits at the centre of its safety model.

**YOUR TEXT:**

> 

---

### 1.6-2  (1.6 Expected Outcomes)

<!-- paraId:2987F02B -->

Flagged sentences: 3 of 3. Uses: F14, F15


1. [FLAGGED] Besides the prototype, I expected baseline results on extraction accuracy, recommendation quality and explanation reliability.
2. [FLAGGED] I also expected qualitative findings on pharmacist trust and usability.
3. [FLAGGED] These were meant to show whether transparent, evidence-grounded AI really helps with the substitution decision.

**YOUR TEXT:**

> 

---

### 1.6-3  (1.6 Expected Outcomes)

<!-- paraId:5F155A44 -->

Flagged sentences: 4 of 4. Uses: F15


1. [FLAGGED] More broadly, I wanted to show that OCR, trusted-source retrieval, regulatory equivalence reasoning and explainable AI can work together in one human-in-the-loop workflow.
2. [FLAGGED] I also expected to find honest limitations, such as dataset coverage, the region-specific nature of equivalence data, and the line between decision support and clinical decision-making.
3. [FLAGGED] These point to future work.
4. [FLAGGED] Chapter 4 reports which outcomes were reached in the time available and which are still open.

**YOUR TEXT:**

> 

---

### 1.7-1  (1.7 Beneficiaries)

<!-- paraId:71095CF5 -->

Flagged sentences: 6 of 6. Uses: F5


1. [FLAGGED] Pharmacists are the direct beneficiaries.
2. [FLAGGED] The system is built around their workflow.
3. [FLAGGED] It aims to reduce the mental effort of reading prescriptions and finding substitutes, and it leaves their professional judgement as it is.
4. [FLAGGED] A pharmacist in a busy dispensing queue gets a second pair of eyes on an unclear name.
5. [FLAGGED] They also get a structured starting point for a substitution decision they would otherwise make alone.
6. [FLAGGED] The system never takes away their authority to reject what it suggests.

**YOUR TEXT:**

> 

---

### 1.7-2  (1.7 Beneficiaries)

<!-- paraId:0F400B15 -->

Flagged sentences: 4 of 4. Uses: F6


1. [FLAGGED] Patients benefit indirectly.
2. [FLAGGED] They get fewer dispensing errors and better-informed substitution when their medicine is not available.
3. [FLAGGED] They do not even need to know the tool exists.
4. [FLAGGED] The safety case depends on the quality of the pharmacist's decision, which the system supports and does not replace.

**YOUR TEXT:**

> 

---

### 1.7-3  (1.7 Beneficiaries)

<!-- paraId:26F5E3A5 -->

Flagged sentences: 2 of 2. Uses: F13


1. [FLAGGED] Institutions get an auditable record of what was verified and what was decided.
2. [FLAGGED] If there is a dispute about what a prescription said or why a substitution was made, a timestamped record of the pharmacist's own confirmation is more defensible than someone's memory.

**YOUR TEXT:**

> 

---

### 1.7-4  (1.7 Beneficiaries)

<!-- paraId:422B0190 -->

Flagged sentences: 3 of 3. Uses: -


1. [FLAGGED] The research community gets a documented account of how regulatory equivalence data, chemical similarity, retrieval-grounded evidence and explainability techniques can be combined in a safety-critical workflow.
2. [FLAGGED] This includes the places where combining them was hard.
3. [FLAGGED] As later chapters show, much of the value of this project is in the honest account of what did not go as planned, as much as in what worked.

**YOUR TEXT:**

> 

---

### 1.8-1  (1.8 Organization of the Report)

<!-- paraId:07F8CB5B -->

Flagged sentences: 9 of 9. Uses: - (structure only: check the chapter summaries still match)


1. [FLAGGED] The rest of the report follows the project from earlier work to what I found.
2. [FLAGGED] Chapter 2 is the literature review.
3. [FLAGGED] It covers each area the system draws on and points to the gap this project targets.
4. [FLAGGED] Chapter 3 is the methodology.
5. [FLAGGED] It explains why Design Science Research suits a project whose output is something built.
6. [FLAGGED] It also gives the research questions, how I designed the system and the evaluation study, where the data comes from, the metrics and thresholds fixed in advance, and the ethical safeguards for any pharmacist participants.
7. [FLAGGED] Chapter 4 gives the results and discussion.
8. [FLAGGED] It says honestly where the evaluation could not be run on a complete dataset and what that means for the findings.
9. [FLAGGED] Chapter 5 closes with conclusions, limitations and recommendations for next steps.

**YOUR TEXT:**

> 

---
