# Legal-to-Engineering Rules Reference (`jupri`)

Verified reference distilled directly from the reviewed legal sources in [`sources/parsed/`](../sources/parsed/) (indexed in [`sources/manifest.yaml`](../sources/manifest.yaml)).

> **Disclaimer:** This document translates Indonesian privacy regulations into engineering reference requirements for `jupri`. It is **not** legal advice. Always verify formal citations against the official regulations.

---

## 1. Source Hierarchy & Precedence

| Priority | ID | Regulation | Status | Key Dates |
| --- | --- | --- | --- | --- |
| 1 | `uu-27-2022` | Law No. 27 of 2022 on Personal Data Protection (UU PDP) | `active` | Enacted `2022-10-17`; 2-year transition ended `2024-10-17` (Art. 74) |
| 2 | `pp-33-2026` | Government Regulation No. 33 of 2026 (Implementing Regulation of UU PDP) | `pending_full_enforcement` | Enacted `2026-07-16`; 6-month transition ends **`2027-01-16`** (Art. 225) |
| 3 | `pp-71-2019` | Government Regulation No. 71 of 2019 on Electronic Systems & Transactions (PP PSTE/PSE) | `active_complementary` | Enacted `2019-10-10` (applies where not conflicting with UU PDP / PP 33/2026) |
| 4 | `permenkominfo-20-2016` | Permenkominfo No. 20 of 2016 on PDP in Electronic Systems | `legacy_reference` | Enacted `2016-12-01` (superseded where conflicting — UU 27/2022 Art. 75; PP 33/2026 Art. 224) |

---

## 2. Scope & Key Definitions

- **Personal Data** (`uu-27-2022#pasal-1`): data about an identified or identifiable natural person, alone or combined with other information, directly or indirectly, electronically or non-electronically.
- **Controller (*Pengendali Data Pribadi*)** (`uu-27-2022#pasal-1`): determines purposes and exercises control over processing.
- **Processor (*Prosesor Data Pribadi*)** (`uu-27-2022#pasal-1`): processes personal data on behalf of a Controller.
- **Child (*Anak*)** (`pp-33-2026#pasal-1(21)`): anyone under 18 years old and unmarried.
- **Working Day (*Hari*)** (`pp-33-2026#pasal-1(19)`): business day (*hari kerja*).
- **Extraterritorial Scope** (`uu-27-2022#pasal-2`; `pp-33-2026#pasal-2`): applies inside Indonesia **and** outside Indonesia where processing has legal effect in Indonesia or affects Indonesian citizens abroad. Excludes purely personal/household activities (`pp-33-2026#pasal-3`).
- **Joint Controllers** (`uu-27-2022#pasal-18`; `pp-33-2026#pasal-11..12`): require a written agreement (6 mandatory elements) and carry **joint and several liability** (*tanggung renteng*).

---

## 3. Personal Data Classification (`uu-27-2022#pasal-4` + *Penjelasan*)

| Category | Enum in `pdp.yaml` | Covered Data |
| --- | --- | --- |
| **Specific (Sensitive)** | `specific` | Health data/info (physical, mental, services); <br> biometric data (facial images, fingerprints, retina, DNA);<br> genetic data;<br> criminal records;<br> children's data;<br> personal financial data (bank balances, deposits, credit cards);<br> other data designated by law. |
| **General** | `general` | Full name;<br> gender;<br> nationality;<br> religion;<br> marital status;<br> and/or personal data combined to identify a person. |

*Engineering note:* *Penjelasan* `uu-27-2022#pasal-4` highlights that **specific** data carries higher risk of discrimination and harm, and explicitly cites **mobile phone number** and **IP address** as examples of combined identifiers under **general** personal data (`uu-27-2022#pasal-4(3)(f)`). Under `pp-33-2026#pasal-7(2)–(3)`, combination includes direct reference, mapping, triangulation, and publicly available data.

---

## 4. Lawful Basis & Consent (`uu-27-2022#pasal-20..26`; `pp-33-2026#pasal-30..57, 62..65`)

Every processing activity **must** have a lawful basis **before** processing starts (`uu-27-2022#pasal-20`; `pp-33-2026#pasal-30(2)`):
1. `consent` — explicit, valid consent (free, informed, specific, unambiguous — `pp-33-2026#pasal-32(2)`).
2. `contract` — performance of a contract or pre-contractual request (`pp-33-2026#pasal-40..44`: requires 9 mandatory contract clauses; **cannot replace consent** for unrelated purposes; cannot shift liability to Data Subject).
3. `legal_obligation` — compliance with a legal obligation, including court/administrative orders (`pp-33-2026#pasal-45`).
4. `vital_interest` — threat to life, physical safety, or property where obtaining consent is difficult (`pp-33-2026#pasal-46..47`).
5. `public_interest` — public interest, public service, or lawful authority; requires a policy document (`pp-33-2026#pasal-49..51`).
6. `legitimate_interest` — requires a **documented balancing test / LIA** (*analisis keperluan, tujuan, dan keseimbangan*) and explanation upon request (`pp-33-2026#pasal-53..56`).

**Mandatory Privacy Notice (applies to ALL 6 lawful bases — `pp-33-2026#pasal-62(2)`):**
- Legality, purpose, type/relevance of data, retention period, details collected, processing duration, and Data Subject rights; provided **before** processing and **before** changes (`uu-27-2022#pasal-21`; `pp-33-2026#pasal-62`).
- If data is collected **indirectly**, notify within **30 business days** (*30 Hari*) (`pp-33-2026#pasal-64`).
- No exoneration clauses permitted in privacy notices (`pp-33-2026#pasal-65`).

**When using `consent`:**
- **Form & clarity** (`uu-27-2022#pasal-22`): written/recorded (electronic or non-electronic); distinguishable from other matters, understandable, accessible, and in plain language — otherwise **void by law**.
- **No degraded service / deceptive UX** (`pp-33-2026#pasal-35`): refusing non-essential consent must not degrade service quality; deceptive/misleading consent prompts are prohibited.
- **Burden of proof** (`uu-27-2022#pasal-24`; `pp-33-2026#pasal-36`): Controller must be able to **prove** consent was given.
- **Contract clauses** (`uu-27-2022#pasal-23`): bundling personal data processing into a contract without explicit consent is void by law.
- **Children & persons with disabilities** (`uu-27-2022#pasal-25..26`; `pp-33-2026#pasal-38..39`): require parent/guardian consent, verification, accessible formats, and a **transition mechanism when a child reaches adulthood** (`pp-33-2026#pasal-38(8)`).
- **Indonesian language** (legacy operational note — `permenkominfo-20-2016#pasal-6`): consent forms must be provided in Bahasa Indonesia.

---

## 5. Data Subject Rights (DSR) & SLAs

**DSR intake channel** (`pp-33-2026#pasal-20..25`): electronic processing systems must accept electronic DSR requests, log receipt time, and verify requester identity proportionally.

| Right | Statutory Ref | Mandatory SLA / Operational Rule | Exceptions |
| --- | --- | --- | --- |
| Information & identity of requester | `uu-27-2022#pasal-5`; `pp-33-2026#pasal-61` | Before/at collection (30 business days if indirect — `pp-33-2026#pasal-64`) | — |
| Correction / completion / update | `uu-27-2022#pasal-6, 30`; `pp-33-2026#pasal-70..72` | **3×24 hours** from receipt + notify result; if replacement is impossible, append a supplementary note (`pp-33-2026#pasal-71(4)`); **propagate to downstream Processors** (`pp-33-2026#pasal-72`) | `uu-27-2022#pasal-33` (safety/health, other person's data, national defense/security) |
| Access & copy (+ processing trail) | `uu-27-2022#pasal-7, 32`; `pp-33-2026#pasal-76..78` | **3×24 hours** for access; copy is **free** (*Penjelasan* `uu-27-2022#pasal-7`) at first opportunity with confirmation & timeline within **3×24 hours** after verification | Cannot disclose others' data (`pp-33-2026#pasal-76`); `uu-27-2022#pasal-33` for change access |
| End processing / deletion / destruction | `uu-27-2022#pasal-8, 42..45`; `pp-33-2026#pasal-79..88` | **3×24 hours** notification (`pp-33-2026#pasal-87(5)`); **instruct Processors first** (`pp-33-2026#pasal-88`); keep deletion report (*berita acara*) & run periodic deletion audits (`pp-33-2026#pasal-86(2)`) | `uu-27-2022#pasal-15`; `pp-33-2026#pasal-148..154` (statutory law required + balancing test) |
| Withdraw consent | `uu-27-2022#pasal-9, 40`; `pp-33-2026#pasal-90..92` | Stop processing within **3×24 hours** of receipt + notify (does not invalidate prior lawful processing — `pp-33-2026#pasal-91`) | `uu-27-2022#pasal-15` / `pp-33-2026#pasal-148` |
| Object to solely automated decisions / profiling | `uu-27-2022#pasal-10`; `pp-33-2026#pasal-93..95` | Disclose technology & consequences; provide **human-in-the-loop alternative** if upheld (`pp-33-2026#pasal-94(3)`) | `pp-33-2026#pasal-95` (no legal/significant impact + high accuracy & mitigation) |
| Delay / restrict processing | `uu-27-2022#pasal-11, 41`; `pp-33-2026#pasal-97..103` | **3×24 hours** to apply, notify completion, or refuse; **store only & clearly flag restricted records** (`pp-33-2026#pasal-101..102`) | Law prohibits restriction, endangers others, or binding contract (`pp-33-2026#pasal-99(2)`) |
| Sue & claim compensation | `uu-27-2022#pasal-12`; `pp-33-2026#pasal-105..109` | Maintain internal compensation handling policy (`pp-33-2026#pasal-107`) | — |
| Portability / interoperability | `uu-27-2022#pasal-13`; `pp-33-2026#pasal-111..112` | Machine-readable, common format; secure transfer — applies when basis is **`consent` or `contract`** AND processing is **automated** (`pp-33-2026#pasal-111(3)`) | `uu-27-2022#pasal-15` / `pp-33-2026#pasal-148` |

*Exemption guardrails (`pp-33-2026#pasal-150..154`):* Exemptions are **not** blanket — they must be authorized by statute, proportional, documented via a balancing test, and protected against misuse (and non-commercial for statistics/research under `pp-33-2026#pasal-154`).

---

## 6. Record of Processing Activities (RoPA) & Retention Policy

### RoPA (`uu-27-2022#pasal-31`; `pp-33-2026#pasal-74`)
Controller **must** maintain a written (electronic or non-electronic), up-to-date RoPA containing **at least 13 elements**:
1. Name & contact of Controller, Joint Controllers, and/or Processors (`a`)
2. PPDP / DPO contact (`b`)
3. Collection source and sending destination (`c`)
4. Lawful basis (`d`)
5. Processing purpose (`e`)
6. Types of personal data (`f`)
7. Categories of Data Subjects (`g`)
8. Parties other than Controller with access (`h`)
9. Fulfillment of Data Subject rights (`i`)
10. **Data flow mapping** (`j`)
11. Retention period (`k`)
12. Technical & organizational security measures (`l`)
13. Transfer details (`m`)

Processor RoPA (`pp-33-2026#pasal-74(5)`) requires at least: processor name/contact, processing scope, transfer details, and general description of security measures.

### Retention Policy (`uu-27-2022#pasal-16(2)(g), 42..44`; `pp-33-2026#pasal-75`)
Controllers must establish a **Retention Policy document** covering at least: definition & period, archival retention rules, covered Data Subjects, data types/components, de-identification rules (for stats/research), **electronic & non-electronic destruction methods**, processor obligations, responsible owner, documentation/notification, and legal basis for statutory retention.

---

## 7. Data Protection Impact Assessment / DPIA (`uu-27-2022#pasal-34`; `pp-33-2026#pasal-120..122`)

- **Timing:** **Must be conducted *before* processing begins** (`pp-33-2026#pasal-121(1)`), and reviewed whenever risk changes (`pp-33-2026#pasal-121(5)`).
- **Mandatory triggers (high-risk processing):**
  1. Automated decision-making with legal effect or significant impact (`a`)
  2. Processing of **specific** personal data (`b`)
  3. **Large-scale** processing (`c`)
  4. Systematic evaluation, scoring, or monitoring (`d`)
  5. Matching or combining datasets (`e`)
  6. **Use of new technology** in processing personal data (`f`) — *exact statutory phrasing (covers AI/ML, IoT, etc. as examples, though the law says "new technology")*
  7. Processing that restricts the exercise of Data Subject rights (`g`)
- **Minimum contents** (`pp-33-2026#pasal-121(2)`): description & purpose (including Controller interest), necessity & proportionality assessment, risk assessment to Data Subject rights, and mitigation measures.
- **DPO/PPDP input:** Advice from PPDP must be considered and documented (`pp-33-2026#pasal-121(6)`).

---

## 8. Security & Privacy by Design (`uu-27-2022#pasal-35..39`; `pp-33-2026#pasal-123..130`)

- **Technical & operational measures** (`pp-33-2026#pasal-123(2)`):
  - **Pseudonymization, encryption**, and other measures to prevent breaches (`a`)
  - Consistent security and resilience of systems/services (`b`)
  - Timely restoration of access and availability after physical/technical incidents (`c`)
  - Regular testing, evaluation, and assessment of effectiveness (`d`)
- **Privacy by design & default** (`pp-33-2026#pasal-124`): applied from system **planning** through operation; by default process only necessary data (data minimization).
- **Oversight & contracts** (`pp-33-2026#pasal-126..127`): requires processing policy, **written data processing agreement**, and a public reporting channel.
- **Audit trail** (`pp-71-2019#pasal-22`): Electronic System Operators (PSE) must maintain audit trails of all system activities for oversight, law enforcement, and dispute resolution.

---

## 9. Breach Notification (`uu-27-2022#pasal-46`; `pp-33-2026#pasal-114..118`)

- **Deadline:** Written notice within **3×24 hours** (72h) from when the breach is reasonably/certainly known (`pp-33-2026#pasal-114(1)–(2)`).
- **Recipients:** Affected Data Subjects **and** the supervisory authority (*Lembaga*).
- **Minimum contents:**
  - Data exposed (`a`)
  - When and how it was exposed (`b`)
  - Handling and recovery efforts (`c`)
  - PPDP / designated contact details (`pp-33-2026#pasal-114(4)`)
- **Public notification** (`pp-33-2026#pasal-115`): mandatory if the breach disrupts public services and/or seriously impacts public interest.
- **Internal documentation & policy** (`pp-33-2026#pasal-116..117`): must document incident details, impact, remediation, and notification timing, and submit documentation to the authority.
- **Processor obligation** (`pp-33-2026#pasal-118`): notify the Controller **at the first opportunity** (*pada kesempatan pertama*).

---

## 10. Processor Obligations & Sub-processors (`uu-27-2022#pasal-51..52`; `pp-33-2026#pasal-13..15, 139..141`)

- Must process only on **documented instructions** and a written agreement with **11 mandatory clauses** (`pp-33-2026#pasal-14`: scope, method, type & purpose, data types, subject categories, duration, rights/obligations, audit/inspection mechanism, dispute resolution, sub-processor rules, shared contact point).
- **Written prior approval** from Controller required before engaging sub-processors, plus written sub-processor contract with equivalent protection (`uu-27-2022#pasal-51(5)`; `pp-33-2026#pasal-15(2),(4)`).
- Controller obligations that **also apply to Processors**:
  - `uu-27-2022#pasal-52`: accuracy (`29`), RoPA (`31`), security (`35`), confidentiality (`36`), oversight (`37`), unlawful processing prevention (`38`), unauthorized access prevention (`39`).
  - `pp-33-2026#pasal-140`: `69, 74, 123, 125, 126, 129, 130`.
- Processors must document processing, respond to authority requests, demonstrate compliance, and conduct audits (`pp-33-2026#pasal-141`).

---

## 11. DPO / PPDP (`uu-27-2022#pasal-53..54`; `pp-33-2026#pasal-142..147`)

- **Mandatory triggers:** public service processing; core activities requiring regular, systematic, large-scale monitoring; **or** core activities involving large-scale processing of **specific** data / criminal offense data.
- Can be internal or external (`uu-27-2022#pasal-53(3)`; `pp-33-2026#pasal-144(2)`), individual or team.
- Must be involved in all processing activities, report to top management, operate independently without interference, have adequate resources, and avoid conflicts of interest (`pp-33-2026#pasal-146`).

---

## 12. Cross-Border Transfers (`uu-27-2022#pasal-55..56`; `pp-33-2026#pasal-160..174`)

- **Pre-transfer requirements** (`pp-33-2026#pasal-161..164`):
  - Map transfer lifecycle and verify data minimization.
  - Perform legal instrument effectiveness & transfer risk assessment.
  - **Notify Data Subjects *before* transfer** (purpose, protection instrument, rights mechanism, risks & mitigations — `pp-33-2026#pasal-164`).
- **3-Tier Transfer Mechanism** (`uu-27-2022#pasal-56`; `pp-33-2026#pasal-165..173`):
  1. **Equivalent/higher protection** (country list determined by the Authority — `pp-33-2026#pasal-168`).
  2. **Adequate & binding safeguards** — Standard Contractual Clauses (SCC), Binding Corporate Rules (BCR, requires prior authority approval), or other recognized instruments (`pp-33-2026#pasal-169..171`).
  3. **Explicit Data Subject consent** — *only* allowed if **non-recurring**, **limited number of subjects**, does not override rights/freedoms, risk assessed & protected, **and** Authority + Data Subject are informed (`pp-33-2026#pasal-173(2)`).

---

## 13. Complementary & Legacy Rules (`pp-71-2019`, `permenkominfo-20-2016`)

- **PSE Registration** (`pp-71-2019#pasal-6`): every Electronic System Operator must register before public use.
- **Private-sector data location** (`pp-71-2019#pasal-21`): Private PSEs may manage/store systems & data inside or outside Indonesia, provided oversight and law-enforcement access remain effective (sector-specific rules apply for finance).
- **Security incident reporting** (`pp-71-2019#pasal-24(3)`): report serious system failures/attacks to law enforcement and relevant ministry/agency at first opportunity.
- **Superseded legacy rules (`permenkominfo-20-2016`) — do NOT follow over UU PDP / PP 33/2026:**
  - `permenkominfo-20-2016#pasal-28(c)(4)`: old **14-day** breach notice window → **superseded by 3×24h (72h)** (`uu-27-2022#pasal-46`; `pp-33-2026#pasal-114`).
  - `permenkominfo-20-2016#pasal-15(3)(b)`: old default **minimum 5-year** retention → superseded by purpose-based Retention Policy (`uu-27-2022#pasal-42..44`; `pp-33-2026#pasal-75`).
  - `permenkominfo-20-2016#pasal-15(2)`: explicit encrypted storage requirement (still aligns with `pp-33-2026#pasal-123(2)`).

---

## 14. Sanctions & Penalties

- **Administrative sanctions** (`uu-27-2022#pasal-57`; `pp-33-2026#pasal-184..186`):
  - Written warning, temporary suspension of processing, deletion/destruction, and/or fine **up to 2% of annual revenue** (can be combined, with or without prior warning).
- **Criminal penalties** (`uu-27-2022#pasal-67..70`):
  - Unlawful acquisition/use of another's personal data: up to 5 years prison and/or Rp 5B fine.
  - Unlawful disclosure: up to 4 years prison and/or Rp 4B fine.
  - Falsification of personal data: up to 6 years prison and/or Rp 6B fine.
  - **Corporations** (`uu-27-2022#pasal-70`): fines up to **10×** max individual fine, plus potential business freeze, revocation of license, or dissolution.

---
