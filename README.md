# BehavioralTherapyTechniques.com MCP Server

Public, read-only remote Model Context Protocol (MCP) server over Streamable HTTP for therapists, counselors, school psychologists, and AI assistants.

- **Remote Endpoint (Streamable HTTP):** `https://behavioraltherapytechniques.com/api/mcp`
- **Authentication:** None required (public read-only clinical resource lookup)
- **Interactive Web Matcher:** https://behavioraltherapytechniques.com/matcher
- **Discovery:** `https://behavioraltherapytechniques.com/.well-known/mcp.json`

## Available Tools

1. **`find_therapy_worksheet(modality, issue, format?, limit?)`**
   Matches evidence-based free printable therapy worksheets (CBT, DBT, ACT, ERP, MI) for anxiety, panic, distress tolerance, trauma grounding, OCD, depression, teen social skills, insomnia, and relapse prevention. Returns live worksheet guide URLs, direct free PDF links, matching branded fillable packs, and vetted clinician tools.
2. **`list_clinical_packs(focus?)`**
   Lists screen-fillable clinical worksheet packs (CBT Anxiety & Panic, DBT Teen & Distress Tolerance, ACT Values & Metaphors, Trauma & PTSD Grounding, full Practice Kit, and Annual All-Access Clinician Membership).
3. **`find_ceu_and_exam_prep(license?, need?)`**
   Returns accredited online CEU options for US license renewals (LCSW, LPC, LMFT, Psychologist, BCBA) and licensure exam-prep resources (ASWB, NCE, NCMHCE, EPPP, MFT, BCBA).

## Quick Connect (MCP Client Configuration)

```json
{
  "mcpServers": {
    "behavioral-therapy-techniques": {
      "url": "https://behavioraltherapytechniques.com/api/mcp"
    }
  }
}
```

## Website & Clinical Library

- Free 100 workbooks & 171+ worksheets: https://behavioraltherapytechniques.com/worksheets
- 3-Tap Client-Session Worksheet Matcher: https://behavioraltherapytechniques.com/matcher
- December 31 CEU Deadlines Hub: https://behavioraltherapytechniques.com/ceu-deadlines
- Clinical Licensure Exam-Prep Hub: https://behavioraltherapytechniques.com/exam-prep
