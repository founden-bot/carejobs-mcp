# CareJobs.Now MCP Server

A free, hosted, keyless, read-only [Model Context Protocol](https://modelcontextprotocol.io) server for **US healthcare jobs, clinical pay benchmarks, shift differentials, FY2027 GSA travel stipends, and visa sponsorship records**. Connect Cursor, Grok Bot, Claude, ChatGPT, Perplexity, Gemini CLI, or VS Code to live openings read by [CareJobs.Now](https://carejobs.now/?utm_source=github&utm_medium=mcp&utm_campaign=carejobs-mcp) from US hospitals, health systems, clinics, staffing agencies, and care employers.

- **Endpoint:** `https://carejobs.now/api/mcp`
- **Transport:** Streamable HTTP (JSON-RPC 2.0)
- **Authentication:** None (public, read-only, free, no API key)
- **Official MCP Registry:** `now.carejobs/healthcare-jobs`
- **MCP Server Card:** `https://carejobs.now/.well-known/mcp/server-card.json`
- **A2A Agent Card:** `https://carejobs.now/.well-known/agent-card.json`
- **OpenAPI 3.1 Schema:** `https://carejobs.now/openapi.json` (YAML: `https://carejobs.now/openapi.yaml`)
- **AI Reference Maps:** `https://carejobs.now/llms.txt` and `https://carejobs.now/llms-full.txt`
- **Open Data & Docs:** https://carejobs.now/data

## Quick Connect

### Cursor

Install from the Cursor Marketplace or add to `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "carejobs": {
      "type": "http",
      "url": "https://carejobs.now/api/mcp?client=cursor"
    }
  }
}
```

### Grok / Grok Bot

Add `https://carejobs.now/api/mcp` (or `https://github.com/founden-bot/carejobs-mcp`) as a keyless Streamable HTTP MCP server.

### Claude Code / Claude Desktop

```bash
claude mcp add --transport http carejobs https://carejobs.now/api/mcp
```

### Gemini CLI

```bash
gemini mcp add --transport http carejobs https://carejobs.now/api/mcp
```

## Available Tools (21 Read-Only Tools)

| Tool | What it does |
| --- | --- |
| `search_healthcare_jobs` | Search live US healthcare jobs by keywords (ICU, LPN, PRN, night shift, travel, city, clinical AI), category, employer, state, remote flag, and minimum hourly pay. |
| `get_healthcare_pay` | Live posted hourly pay medians and P25-P90 bands by clinical category and by employer. |
| `get_healthcare_job_market` | Live board totals, weekly new listings, and hiring momentum across employers and states. |
| `get_healthcare_jobs_by_state` | Open healthcare jobs, live direct-apply openings, and hiring employers across all 50 US states + DC. |
| `list_healthcare_employers` | Browse and search US hospitals, health systems, clinics, and care employers with live open counts. |
| `get_healthcare_employer` | Detailed employer profile, posted pay, hiring states, live jobs, benefits, and interview guides. |
| `check_employer_visa_record` | Look up US Department of Labor certified H-1B and PERM green-card sponsorship filings for a US healthcare employer. |
| `calculate_travel_stipend` | Compute FY2027 federal GSA tax-free housing and meal stipend limits, weekly net take-home, blended hourly rate, and W-2 staff equivalent by city and month. |
| `calculate_gsa_blended_rate` | Compare 36-hour vs 48-hour travel nursing and allied-health pay packages with 1.5x overtime and GSA stipends against local BLS wages. |
| `compare_clinical_pay_by_state` | Compare BLS May 2025 OEWS wages and live openings across all 50 US states for 15 nursing and allied specialties. |
| `compare_nlc_compact_rn_pay` | Compare Nurse Licensure Compact (NLC) multistate RN/LPN pay against high-paying non-compact endorsement states with official Board of Nursing fees. |
| `get_2027_clinical_pay_hubs` | Retrieve direct URLs and wage summaries for structured Q1/2027 US travel nurse, metro pay, sign-on bonus, clinical AI, and new-grad hiring hubs. |
| `get_q1_2027_clinical_lanes` | Return live Q1 2027 US clinical hiring hub URLs for extra PRN/weekend shifts, travel vs staff, new-grad residencies, license reactivation, foreign-trained clinicians, and caregiver minimum-wage floors. |
| `get_shift_differentials` | Verified night, evening, and weekend hospital shift differentials and FLSA overtime impact. |
| `find_healthcare_shifts` | Find US healthcare openings filtered by exact shift pattern (night, weekend, 3x12, PRN, per diem, rotating, on-call). |
| `find_healthcare_contracts` | Find fixed-term and travel healthcare contract roles by length and start month. |
| `find_home_health_by_area` | Find local US home health, hospice, and in-home caregiver openings by state or city/area. |
| `find_cross_border_jobs` | Find US border-state RN, LPN, CNA, and allied openings near state lines and NLC compact corridors. |
| `find_prn_weekend_shifts` | Find live direct-apply PRN, per-diem, float-pool, and weekend hospital openings by role and state. |
| `find_travel_healthcare_contracts` | Find live direct-apply US travel nursing and allied-health contracts with specialty and state filters. |
| `find_q1_us_healthcare_direct_apply_jobs` | Find hourly-refreshed US direct-apply healthcare openings across nursing, CNA/caregiver, home health, therapy, imaging, lab, and pharmacy. |

## Verification

Test the live endpoint with no API key:

```bash
curl -s -X POST https://carejobs.now/api/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

## License

MIT. Open pay dataset and methodology published under CC BY 4.0 at https://carejobs.now/data.

## Live Direct-Apply Web Hubs & RSS Feeds

- [Direct-Apply US Hospital, Home Health & Allied Jobs](https://carejobs.now/us-healthcare-jobs/direct-apply?utm_source=github&utm_medium=mcp-readme&utm_campaign=q1-2027-direct-apply) ([RSS](https://carejobs.now/us-healthcare-jobs/feed.xml))
- [Direct-Apply US Travel RN & Allied Contracts](https://carejobs.now/travel-healthcare-jobs/direct-apply?utm_source=github&utm_medium=mcp-readme&utm_campaign=q1-2027-direct-apply) ([RSS](https://carejobs.now/travel-healthcare-jobs/feed.xml))
- [Local PRN, Per-Diem & Weekend Hospital Shifts](https://carejobs.now/extra-shifts?utm_source=github&utm_medium=mcp-readme&utm_campaign=q1-2027-direct-apply) ([RSS](https://carejobs.now/extra-shifts/feed.xml))
- [Cross-Border Compact Healthcare Jobs](https://carejobs.now/cross-border-healthcare-jobs?utm_source=github&utm_medium=mcp-readme&utm_campaign=q1-2027-direct-apply) & [Home Health by Service Area](https://carejobs.now/home-health-and-hospice-jobs/by-area?utm_source=github&utm_medium=mcp-readme&utm_campaign=q1-2027-direct-apply)
- [Remote Clinical AI Trainer & Medical Reviewer Jobs](https://carejobs.now/remote-clinical-ai-jobs?utm_source=github&utm_medium=mcp-readme&utm_campaign=q1-2027-direct-apply) ([RSS](https://carejobs.now/remote-clinical-ai-jobs/feed.xml))
- [All 6 US Healthcare Job RSS Feeds (OPML Bundle)](https://carejobs.now/rss/healthcare-jobs.opml?source=github-mcp) & [Free 3x/Week Specialty Job Alerts](https://carejobs.now/job-alerts?utm_source=github&utm_medium=mcp-readme&utm_campaign=q1-2027-direct-apply)
