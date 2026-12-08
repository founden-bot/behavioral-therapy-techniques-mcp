# BehavioralTherapyTechniques.com MCP Server

Remote Streamable HTTP Model Context Protocol (MCP) server for therapists, counselors, school psychologists, and clinical AI assistants.

- **Remote MCP Endpoint:** `https://behavioraltherapytechniques.com/api/mcp` (Streamable HTTP, JSON-RPC 2.0, unauthenticated read-only)
- **Official MCP Registry ID:** `com.behavioraltherapytechniques/worksheets`
- **Discovery:** `https://behavioraltherapytechniques.com/.well-known/mcp.json` | `https://behavioraltherapytechniques.com/.well-known/agent-card.json`
- **AI Reference Indexes:** `https://behavioraltherapytechniques.com/llms.txt` | `https://behavioraltherapytechniques.com/llms-full.txt`

## Tools

1. **`find_therapy_worksheet(modality, issue, format?, limit?)`**
   Match evidence-based free printable CBT, DBT, ACT, ERP, and MI therapy worksheets (direct PDFs and online guides) to a client presenting issue, plus matching screen-fillable branded clinical packs and vetted clinician workflow tools.
2. **`list_clinical_packs(focus?)`**
   Browse screen-fillable branded clinical specialty packs ($29 one-time), the full solo Practice Kit ($39), Clinic & Group Practice Commercial Licenses ($149 for 5 clinicians / $349 unlimited practice & supervision at `/for-practices`), the Complete Fillable Library ($12), and the Annual All-Access Clinician Membership.
3. **`find_ceu_and_exam_prep(license?, need?)`**
   Locate accredited online CEU courses for US clinical license renewals (LCSW, LPC, LMFT, Psychologist, BCBA) and licensure exam-prep resources (ASWB, NCE, NCMHCE, EPPP, MFT, BCBA).

## Free Interactive Clinical Session Tools

- **PHQ-9 & GAD-7 Interactive Scoring Sheet:** `https://behavioraltherapytechniques.com/tools/gad7-phq9-scoring-sheet` (browser-only severity scorer with Item 9 safety flag, EHR note copy, and 1-click printable clinician summary PDF)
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
