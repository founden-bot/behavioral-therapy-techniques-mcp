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
