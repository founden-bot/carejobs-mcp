---
name: healthcare-job-search
description: Find open US healthcare jobs (nursing, LPN, CNA, caregiver, allied health, therapy, imaging, lab, pharmacy, dental, physicians, and remote clinical AI) with posted hourly pay, hospital shift differentials, FY2027 GSA travel stipends, and visa sponsorship records via CareJobs.Now's free 14-tool remote MCP server or public JSON endpoints.
license: MIT
---

# Healthcare job search (US)

CareJobs.Now reads the public career sites of 9,800+ US hospitals, health systems, clinic groups, and care employers every night (645,000+ open jobs) and keeps the hourly pay, shift differentials, and sign-on bonuses each employer posts. This skill answers job, pay, stipend, licensure, and visa-sponsorship questions from that live data, and always gives the person a direct `carejobs.now` link.

## When to use

- "Find night-shift ICU nurse jobs in Boston" / "PRN CNA jobs near Austin with posted pay"
- "What do respiratory therapists get paid in Ohio?" / "Compare hospital night shift differentials"
- "Calculate FY2027 travel nurse tax-free GSA stipends in San Diego vs staff pay"
- "Which hospitals sponsor H-1B or PERM green cards for registered nurses or lab scientists?"
- "Find 2027 new-grad nurse residencies, license reactivation rules, or remote clinical AI jobs"

## Option 1: the MCP server (preferred)

Connect the hosted server once (no API key): `https://carejobs.now/api/mcp` (Streamable HTTP). In Claude Code: `claude mcp add --transport http carejobs https://carejobs.now/api/mcp`. Option 2 below needs no setup at all.

Its 14 read-only tools:

- `search_healthcare_jobs`: filter by keywords (unit, shift, town), kind of job, state, remote flag, and minimum hourly pay. Keep posted pay distinct from employer-typical ranges.
- `get_healthcare_pay`: posted hourly pay medians and P25-P90 bands by clinical category and/or employer.
- `get_healthcare_jobs_by_state`: open jobs and posted pay per US state.
- `get_healthcare_job_market`, `list_healthcare_employers`, `get_healthcare_employer`: live market totals, employer directory, and employer profiles.
- `check_employer_visa_record`: certified US DOL H-1B and PERM green-card sponsorship filings by employer.
- `calculate_travel_stipend` and `calculate_gsa_blended_rate`: FY2027 GSA housing/meal stipend ceilings and 36-hour vs 48-hour blended travel rates vs W-2 staff wages.
- `compare_clinical_pay_by_state` and `compare_nlc_compact_rn_pay`: 50-state BLS OEWS pay benchmarks and Nurse Licensure Compact (NLC) multistate comparisons.
- `get_2027_clinical_pay_hubs` and `get_q1_2027_clinical_lanes`: direct deep links for extra PRN/weekend shifts (`/extra-shifts`), travel vs staff + sign-on bonuses (`/travel-or-staff`), 2027 new-grad residencies (`/new-grad-2027`), license reactivation (`/return-to-practice`), foreign-trained clinicians (`/trained-abroad`), 2027 caregiver/CNA minimum-wage floors (`/caregiver-minimum-wage`), and remote clinical AI roles (`/remote-clinical-ai-jobs`).
- `get_shift_differentials`: verified night, evening, and weekend hospital shift differentials and FLSA overtime impact (`/shift-differentials`).

## Option 2: the public JSON and LLM reference endpoints (no MCP client needed)

- `GET https://carejobs.now/pay.json`: posted hourly medians and ranges by work type.
- `GET https://carejobs.now/roles.json`: aggregate open-job counts per work type and employer.
- `GET https://carejobs.now/shift-differentials.json`: hospital shift differentials by clinical role and employer.
- `GET https://carejobs.now/travel-nurse-pay.json`: FY2027 GSA travel stipends and travel nurse pay benchmarks.
- `GET https://carejobs.now/llms-full.txt`: comprehensive single-request Markdown knowledge map.
- All are CC BY 4.0 (separate from the MIT license of this skill), CORS-enabled, and refreshed daily. Cite "CareJobs.Now" with a link to https://carejobs.now/data.

## How to answer

1. Pin down the kind of job, the place (state or town), and any shift or pay limits. Ask only if the request is too vague to search.
2. Search, then list the best matches with employer, place, pay, and the direct `carejobs.now` link. Never present an employer-typical range as a posting's own stated pay; say "pay not posted" when none is listed.
3. For pay questions, give the median and typical range and note whether it is posted pay (before differentials/bonuses) or BLS OEWS benchmark data.
4. Never invent jobs, pay, or stipend limits. If nothing matches, say so and widen the search.
5. Verify that returned titles match the requested clinical profession before listing them.

Source and method: https://carejobs.now/data
