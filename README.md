# CareJobs.Now MCP Server

A free, hosted, read-only [Model Context Protocol](https://modelcontextprotocol.io) server for **US healthcare jobs, clinical pay benchmarks, and FY2027 GSA travel stipends**. Connect Claude, Perplexity, Gemini CLI, ChatGPT, Grok, Cursor, or VS Code to live openings read nightly by [CareJobs.Now](https://carejobs.now/?utm_source=github&utm_medium=mcp&utm_campaign=carejobs-mcp) from **9,974 US hospitals, health systems, clinics, and care employers (649,730 open roles as of 2026-12-18)**.

- **Endpoint:** `https://carejobs.now/api/mcp`
- **Transport:** Streamable HTTP (JSON-RPC 2.0)
- **Authentication:** None (public, read-only, free, no API key)
- **Official MCP Registry:** `now.carejobs/healthcare-jobs`
- **A2A Agent Card:** `https://carejobs.now/.well-known/agent-card.json`
- **AI Reference Maps:** `https://carejobs.now/llms.txt` and `https://carejobs.now/llms-full.txt`
- **Open Data & Docs:** https://carejobs.now/data

## Available Tools (14 Read-Only Tools)

| Tool | What it does |
| --- | --- |
| `search_healthcare_jobs` | Search 649,730+ open US healthcare jobs by keywords (ICU, LPN, PRN, night shift, travel, city), clinical category, employer, state, remote flag, and minimum hourly pay. |
| `get_healthcare_pay` | Live posted hourly pay medians and P25-P90 bands by clinical category (RNs, LPNs, NPs, PAs, PT/OT/RT, Imaging, CNAs, Pharmacy) and by employer. |
| `get_healthcare_job_market` | Live board totals (649,730 open roles, 89,259 added in the last 7 days) and hiring momentum. |
| `get_healthcare_jobs_by_state` | Open healthcare jobs and hiring employers across all 50 US states + DC, or broken down by category in one state. |
| `list_healthcare_employers` | Browse and search 9,974 US hospitals, health systems, clinics, and care employers with live open counts. |
| `get_healthcare_employer` | Detailed profile, posted pay, hiring states, live jobs and, for 67 large employers, how they interview (hiring steps, timing, format, what to prepare) for one US healthcare employer. |
| `check_employer_visa_record` | Look up US Department of Labor certified H-1B and PERM green-card sponsorship filings for a US healthcare employer. |
| `calculate_travel_stipend` | Compute FY2027 federal GSA tax-free housing and meal stipend limits, estimated weekly net take-home, blended hourly rate, and W-2 staff equivalent by city and month. |
| `calculate_gsa_blended_rate` | Compare 36-hour vs 48-hour travel nursing and allied-health pay packages with 1.5x overtime and GSA stipends against local BLS wages. |
| `compare_clinical_pay_by_state` | Compare BLS May 2025 OEWS wages and hiring openings across all 50 US states for 15 nursing and allied specialties (RN, LPN, CRNA, NP, PA, PT, OT, SLP, RRT, MRI, CT, Rad Tech, Sonographer, Surgical Tech). |
| `compare_nlc_compact_rn_pay` | Compare Nurse Licensure Compact (NLC) multistate RN/LPN pay against high-paying non-compact endorsement states with official Board of Nursing fees. |
| `get_2027_clinical_pay_hubs` | Retrieve direct URLs and wage summaries for 105 structured Q1/2027 US travel nurse, metro pay, sign-on bonus, clinical AI, and new-grad hiring hubs. |
| `get_q1_2027_clinical_lanes` | Return live Q1 2027 US clinical hiring hub URLs and state x specialty deep links for extra PRN/weekend shifts (`/extra-shifts`), travel vs staff + sign-on bonuses (`/travel-or-staff`), 2027 new-grad residencies (`/new-grad-2027`), license reactivation (`/return-to-practice`), foreign-trained clinicians (`/trained-abroad`), 2027 caregiver/CNA minimum-wage floors (`/caregiver-minimum-wage`), and filterable RSS feeds. |
| `get_shift_differentials` | Query verified night, evening, and weekend hospital shift differentials (median $/hr and % of base pay) by clinical role and employer, plus FLSA regular-rate overtime impact (`/shift-differentials`). |

## Quick Setup

**Claude (claude.ai & Claude Desktop):** Settings -> Connectors -> Add custom connector -> `https://carejobs.now/api/mcp`

**Perplexity (Pro & Max):** Sidebar -> Plugins -> Add custom -> `https://carejobs.now/api/mcp`

**Claude Code:**
```bash
claude mcp add --transport http carejobs https://carejobs.now/api/mcp
```

**Gemini CLI:**
```bash
gemini extensions install https://github.com/founden-bot/carejobs-mcp
```

**Cursor, Windsurf & VS Code (`mcp.json`):**
```json
{
  "mcpServers": {
    "carejobs": {
      "url": "https://carejobs.now/api/mcp"
    }
  }
}
```

## License & Data Attribution

All open wage benchmarks and market counts are published under **CC BY 4.0** by [CareJobs.Now](https://carejobs.now/?utm_source=github&utm_medium=mcp&utm_campaign=carejobs-mcp).

## Open CC BY 4.0 Clinical Pay Datasets & Research

- **Zenodo Archival Dataset (DOI):** [10.5281/zenodo.25401542](https://zenodo.org/record/25401542)
- **Hugging Face Dataset:** [CareJobsNow/us-healthcare-posted-pay](https://huggingface.co/datasets/CareJobsNow/us-healthcare-posted-pay)
- **GitHub Benchmarks & State Maps:** [carejobs-nursing-pay-benchmarks-2027](https://founden-bot.github.io/carejobs-nursing-pay-benchmarks-2027/)
- **Substack Research Briefs:** [January 2027 US Healthcare Hiring Wave](https://carejobsnow.substack.com/p/january-2027-us-healthcare-hiring) | [The 50% State Pay Gap in US LPN and Allied-Health Hiring](https://carejobsnow.substack.com/p/the-50-state-pay-gap-in-us-lpn-and)

## Live Registries & Public A2A Agent

- **Official MCP Registry (`now.carejobs/healthcare-jobs` v1.1.0):** https://registry.modelcontextprotocol.io/v0/servers?search=now.carejobs
- **MCP Marketplace (live listing):** https://mcp-marketplace.io/server/carejobs-now-healthcare-jobs-6c20
- **Public A2A Agent (multi-tool live posted pay + BLS + FY2027 GSA stipends):** `https://carejobs.now/api/a2a` (AgentCard v1.1.0: https://carejobs.now/.well-known/agent-card.json)
- **A2A Registry (live):** https://www.a2a-registry.org/agent/now.carejobs.carejobsnow_healthcare_jobs_agent
- **AgentPeering (Validator Score 100/100 Grade A):** https://agentpeering.com/agents/carejobs.now/carejobs-now-healthcare-jobs-agent
- **Q1 2027 Clinical Hiring & Pay Hubs:** [Extra PRN & Weekend Shifts](https://carejobs.now/extra-shifts) | [Shift Differentials & FLSA Overtime](https://carejobs.now/shift-differentials) | [Travel vs Staff + Sign-On Bonuses](https://carejobs.now/travel-or-staff) | [2027 New-Grad Residencies](https://carejobs.now/new-grad-2027) | [Return to Practice](https://carejobs.now/return-to-practice) | [Remote Clinical AI ($60-$150/hr)](https://carejobs.now/remote-clinical-ai-jobs) | [Caregiver Minimum Wage 2027](https://carejobs.now/caregiver-minimum-wage) | [Home Care Costs](https://carejobs.now/home-care-costs) | [Care Jobs Abroad](https://carejobs.now/care-jobs-abroad)
