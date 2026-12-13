# BehavioralTherapyTechniques.com MCP Server

Remote Streamable HTTP Model Context Protocol (MCP) server for therapists, counselors, school psychologists, and clinical AI assistants.

- **Remote MCP Endpoint:** `https://behavioraltherapytechniques.com/api/mcp` (Streamable HTTP, JSON-RPC 2.0, unauthenticated read-only)
- **Official MCP Registry ID:** `com.behavioraltherapytechniques/worksheets` (`v1.2.0`)
- **Discovery:** `https://behavioraltherapytechniques.com/.well-known/mcp.json` | `https://behavioraltherapytechniques.com/.well-known/agent-card.json`
- **AI Reference Indexes:** `https://behavioraltherapytechniques.com/llms.txt` | `https://behavioraltherapytechniques.com/llms-full.txt`

## Tools (5)

1. **`find_therapy_worksheet(modality, issue, format?, limit?)`**
   Match evidence-based free printable CBT, DBT, ACT, ERP, and MI therapy worksheets (direct PDFs and online guides) to a client presenting issue, plus matching clinical bundles, clinical packet hubs, branded fillable packs, and vetted clinician workflow tools.
2. **`list_clinical_bundles(population?)`**
   Browse all 12 clinical population & modality therapy bundles (`/bundles/*`: Adolescent Anxiety CBT, Adult ADHD Executive Function, Trauma/PTSD Stabilization, Couples DBT/EFT, OCD ERP Hierarchy, Relapse Prevention MI/CBT, School Counselor SEL, Group Therapy Curriculum, Grief & Bereavement, Burnout ACT, Depression Behavioral Activation, Anger Management CBT), each with a free instant editable PDF preview.
3. **`list_clinical_packets(topic?)`**
   Browse all 12 clinical printable therapy packet hubs (`/packets/*`: CBT Anxiety, DBT Distress Tolerance, ACT Values, ERP OCD, Teen CBT, Couples Communication, Trauma Grounding, ADHD Executive Function, Depression Behavioral Activation, Group Supervision & Intake, Telehealth Client Homework, SOAP/DAP/BIRP Note Templates).
4. **`list_clinical_packs(focus?)`**
   Browse commercial one-time branded Practice Packs ($49 Individual Practice Pack, $149 5-Clinician Practice Pack, $349 Unlimited Group Practice & Supervision Library at `/for-practices`), $29 specialty branded packs, $39 Practice Kit, $12 Complete Fillable Library, and Annual All-Access Clinician Membership.
5. **`find_ceu_and_exam_prep(license?, need?)`**
   Locate accredited online CEU courses for US clinical license renewals (LCSW, LPC, LMFT, Psychologist, BCBA) and licensure exam-prep resources (ASWB, NCE, NCMHCE, EPPP, MFT, BCBA).

## Free Interactive Clinical Session Tools

- **50-Minute CBT, DBT & ACT Session Plan & Homework Builder:** `https://behavioraltherapytechniques.com/tools/session-plan-builder` (modality + client concern + audience + 4-stage Treatment Session Stage selector -> timed session blueprint, printable client homework, EHR charting line)
- **Clinical Intake & Progress-Note Template Generator:** `https://behavioraltherapytechniques.com/tools/intake-progress-note-generator` (DAP, SOAP, BIRP, GIRP progress notes, Adult Intake Summaries, Biopsychosocial Assessments)
- **PHQ-9 & GAD-7 Interactive Scoring Sheet:** `https://behavioraltherapytechniques.com/tools/gad7-phq9-scoring-sheet` (browser-only severity scorer with Item 9 safety flag, EHR note copy, and printable clinician summary PDF)
- **DBT Distress Tolerance Skill Picker:** `https://behavioraltherapytechniques.com/tools/dbt-distress-tolerance-picker` (3-tap TIPP, STOP, ACCEPTS, Self-Soothe, and IMPROVE selector with printable client handout)
- **3-Tap Client-Session Worksheet Matcher:** `https://behavioraltherapytechniques.com/matcher`

## Quick Connect (Claude Desktop / Cursor / MCP Clients)

```json
{
  "mcpServers": {
    "behavioral-therapy-techniques": {
      "url": "https://behavioraltherapytechniques.com/api/mcp"
    }
  }
}
```

## Quick Test (curl)

```bash
curl -s -X POST https://behavioraltherapytechniques.com/api/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```


## 2026-2027 Open Clinical Reference Packs & Datasets

# 2026-2027 Clinical CBT, DBT & ACT Reference Packs and Taxonomy Dataset

Open-access clinical reference library maintained by [BehavioralTherapyTechniques.com](https://behavioraltherapytechniques.com/?utm_source=github&utm_medium=open-reference&utm_campaign=clinical-reference-2026-2027) (CC BY 4.0).

Built for outpatient therapists, psychologists, clinical social workers (LCSW), counselors (LPC/LMHC), school counselors, and group practices. Includes **10 permanent house-styled 2026-2027 clinical reference PDFs** and **machine-readable CSV/JSON datasets** covering **209 evidence-graded behavioral therapy techniques** and **16 measurable SMART treatment plans**.

- **Free Treatment Plan Templates & 16 Condition Examples:** [behavioraltherapytechniques.com/treatment-plans](https://behavioraltherapytechniques.com/treatment-plans?utm_source=github&utm_medium=open-reference&utm_campaign=clinical-reference-2026-2027)
- **Complete Fillable Worksheet & Workbook Library (300+ PDFs):** [behavioraltherapytechniques.com/library](https://behavioraltherapytechniques.com/library?utm_source=github&utm_medium=open-reference&utm_campaign=clinical-reference-2026-2027)
- **Group Practice & School Branded Editions:** [behavioraltherapytechniques.com/for-practices](https://behavioraltherapytechniques.com/for-practices?utm_source=github&utm_medium=open-reference&utm_campaign=clinical-reference-2026-2027)
- **Clinician EHR, AI Notes & Accredited CEU Directory:** [behavioraltherapytechniques.com/for-therapists](https://behavioraltherapytechniques.com/for-therapists?utm_source=github&utm_medium=open-reference&utm_campaign=clinical-reference-2026-2027)
- **Remote MCP Server for AI Clinical Workflows:** `https://behavioraltherapytechniques.com/api/mcp`

## 10 Permanent 2026-2027 Clinical Reference PDFs (CC BY 4.0)

| # | Clinical Reference Pack | Direct PDF | Live Interactive Library |
| ---: | --- | --- | --- |
| 1 | **Cognitive Behavioral Therapy (CBT) Clinical Techniques & Treatment-Plan Reference (2026-2027)** | [Download PDF (62 KB)](https://github.com/founden-bot/behavioral-therapy-techniques-mcp/releases/download/v2026.1/2026-2027-cbt-clinical-techniques-and-treatment-plan-reference.pdf) | [Browse online](https://behavioraltherapytechniques.com/treatment-plans?utm_source=github&utm_medium=open-reference&utm_campaign=clinical-reference-2026-2027) |
| 2 | **Dialectical Behavior Therapy (DBT) Skills, Distress Tolerance & Treatment-Plan Reference (2026-2027)** | [Download PDF (57 KB)](https://github.com/founden-bot/behavioral-therapy-techniques-mcp/releases/download/v2026.1/2026-2027-dbt-skills-distress-tolerance-and-treatment-plan-reference.pdf) | [Browse online](https://behavioraltherapytechniques.com/treatment-plans?utm_source=github&utm_medium=open-reference&utm_campaign=clinical-reference-2026-2027) |
| 3 | **Acceptance & Commitment Therapy (ACT) Hexaflex, Values & Defusion Clinical Reference (2026-2027)** | [Download PDF (57 KB)](https://github.com/founden-bot/behavioral-therapy-techniques-mcp/releases/download/v2026.1/2026-2027-act-hexaflex-values-and-defusion-clinical-reference.pdf) | [Browse online](https://behavioraltherapytechniques.com/treatment-plans?utm_source=github&utm_medium=open-reference&utm_campaign=clinical-reference-2026-2027) |
| 4 | **Exposure Therapy, ERP for OCD, Panic & Fear Hierarchy Clinical Reference (2026-2027)** | [Download PDF (62 KB)](https://github.com/founden-bot/behavioral-therapy-techniques-mcp/releases/download/v2026.1/2026-2027-exposure-therapy-anxiety-ocd-and-fear-hierarchy-reference.pdf) | [Browse online](https://behavioraltherapytechniques.com/treatment-plans?utm_source=github&utm_medium=open-reference&utm_campaign=clinical-reference-2026-2027) |
| 5 | **Behavioral Activation, Depression & Mood Tracking Clinical Reference (2026-2027)** | [Download PDF (60 KB)](https://github.com/founden-bot/behavioral-therapy-techniques-mcp/releases/download/v2026.1/2026-2027-behavioral-activation-depression-and-mood-tracking-reference.pdf) | [Browse online](https://behavioraltherapytechniques.com/treatment-plans?utm_source=github&utm_medium=open-reference&utm_campaign=clinical-reference-2026-2027) |
| 6 | **ADHD Executive Functioning, Operant Strategies & Parent Training Reference (2026-2027)** | [Download PDF (53 KB)](https://github.com/founden-bot/behavioral-therapy-techniques-mcp/releases/download/v2026.1/2026-2027-adhd-executive-functioning-child-and-adult-clinical-reference.pdf) | [Browse online](https://behavioraltherapytechniques.com/treatment-plans?utm_source=github&utm_medium=open-reference&utm_campaign=clinical-reference-2026-2027) |
| 7 | **Trauma-Informed Grounding, PTSD Stabilization & Treatment-Plan Reference (2026-2027)** | [Download PDF (59 KB)](https://github.com/founden-bot/behavioral-therapy-techniques-mcp/releases/download/v2026.1/2026-2027-trauma-informed-ptsd-grounding-and-stabilization-reference.pdf) | [Browse online](https://behavioraltherapytechniques.com/treatment-plans?utm_source=github&utm_medium=open-reference&utm_campaign=clinical-reference-2026-2027) |
| 8 | **Outpatient Clinical Documentation Reference: Treatment Plans, SOAP/DAP/BIRP Notes & Discharge Summaries (2026-2027)** | [Download PDF (38 KB)](https://github.com/founden-bot/behavioral-therapy-techniques-mcp/releases/download/v2026.1/2026-2027-clinical-documentation-soap-dap-birp-and-treatment-plan-kit.pdf) | [Browse online](https://behavioraltherapytechniques.com/treatment-plans?utm_source=github&utm_medium=open-reference&utm_campaign=clinical-reference-2026-2027) |
| 9 | **Structured Group Therapy Curriculum & Facilitation Clinical Reference (2026-2027)** | [Download PDF (39 KB)](https://github.com/founden-bot/behavioral-therapy-techniques-mcp/releases/download/v2026.1/2026-2027-group-therapy-curriculum-and-facilitation-clinical-reference.pdf) | [Browse online](https://behavioraltherapytechniques.com/treatment-plans?utm_source=github&utm_medium=open-reference&utm_campaign=clinical-reference-2026-2027) |
| 10 | **Measurement-Based Care (PHQ-9, GAD-7) & Behavioral Therapy Evidence Taxonomy (2026-2027)** | [Download PDF (57 KB)](https://github.com/founden-bot/behavioral-therapy-techniques-mcp/releases/download/v2026.1/2026-2027-measurement-based-care-phq9-gad7-and-evidence-taxonomy-reference.pdf) | [Browse online](https://behavioraltherapytechniques.com/treatment-plans?utm_source=github&utm_medium=open-reference&utm_campaign=clinical-reference-2026-2027) |

## Machine-Readable Open Datasets (CSV & JSON, CC BY 4.0)

- `data/2026-2027-behavioral-therapy-techniques-taxonomy.csv` & `.json` (209 techniques across 16 approaches and clinical indications, with direct protocol & free printable worksheet URLs)
- `data/2026-2027-clinical-treatment-plan-goals-objectives.csv` & `.json` (16 outpatient treatment plans with problem statements, long-term goals, SMART objectives, outcome measures, and fillable PDF links)

## License & Clinical Notice

Published under Creative Commons Attribution 4.0 International (CC BY 4.0). Attribution: BehavioralTherapyTechniques.com. Educational clinical reference only; not a substitute for professional medical or clinical judgment.


## Permanent Open-Web Mirrors & Citation (DOI)

- **CERN Zenodo (Permanent DataCite DOI, all 10 PDFs + 4 datasets):** https://doi.org/10.5281/zenodo.25140379 (Record: https://zenodo.org/records/25140379)
- **GitHub Release v2026.1:** https://github.com/founden-bot/behavioral-therapy-techniques-mcp/releases/tag/v2026.1
- **Internet Archive Standalone Clinical Reference PDFs:**
  - [Cognitive Behavioral Therapy (CBT) Clinical Techniques & Treatment-Plan Reference (2026-2027)](https://archive.org/details/btt-2026-2027-cbt-clinical-techniques-and-treatment-plan-reference)
  - [Dialectical Behavior Therapy (DBT) Skills, Distress Tolerance & Treatment-Plan Reference (2026-2027)](https://archive.org/details/btt-2026-2027-dbt-skills-distress-tolerance-and-treatment-plan-reference)
  - [Acceptance & Commitment Therapy (ACT) Hexaflex, Values & Defusion Clinical Reference (2026-2027)](https://archive.org/details/btt-2026-2027-act-hexaflex-values-and-defusion-clinical-reference)
  - [Exposure Therapy, ERP for OCD, Panic & Fear Hierarchy Clinical Reference (2026-2027)](https://archive.org/details/btt-2026-2027-exposure-therapy-anxiety-ocd-and-fear-hierarchy-reference)
  - [Behavioral Activation, Depression & Mood Tracking Clinical Reference (2026-2027)](https://archive.org/details/btt-2026-2027-behavioral-activation-depression-and-mood-tracking-reference)
