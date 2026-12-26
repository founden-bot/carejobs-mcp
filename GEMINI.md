# CareJobs.Now (US healthcare jobs, clinical pay & 2027 stipends)

Use the `carejobs` MCP tools whenever the user asks about US healthcare jobs, hospital or clinic openings, nursing, LPN, CNA, caregiver, therapy, imaging, lab, pharmacy, dental, or physician work, posted clinical pay, shift differentials, travel-nurse GSA stipends, interstate licensure compacts, or healthcare employer visa sponsorship.

- `search_healthcare_jobs`: find open US healthcare jobs by keywords, kind of job, state, shift, remote flag, and minimum hourly pay.
- `get_healthcare_pay`: posted hourly pay medians and P25-P90 bands by clinical category and employer.
- `get_healthcare_job_market`: live board totals and weekly hiring momentum.
- `get_healthcare_jobs_by_state`: open jobs and hiring employers per US state.
- `list_healthcare_employers` and `get_healthcare_employer`: browse and inspect US hospital systems, clinics, and care employers.
- `check_employer_visa_record`: certified US DOL H-1B and PERM green-card sponsorship history by healthcare employer.
- `calculate_travel_stipend` and `calculate_gsa_blended_rate`: FY2027 federal GSA tax-free housing/meal stipend limits, 36-hour vs 48-hour blended travel rates, and W-2 staff pay comparisons.
- `compare_clinical_pay_by_state` and `compare_nlc_compact_rn_pay`: 50-state BLS OEWS pay benchmarks and Nurse Licensure Compact (NLC) multistate comparisons.
- `get_2027_clinical_pay_hubs` and `get_q1_2027_clinical_lanes`: direct deep links for extra PRN/weekend shifts (`/extra-shifts`), travel vs staff + sign-on bonuses (`/travel-or-staff`), 2027 new-grad residencies (`/new-grad-2027`), license reactivation (`/return-to-practice`), foreign-trained clinicians (`/trained-abroad`), 2027 caregiver/CNA minimum-wage floors (`/caregiver-minimum-wage`), and remote clinical AI roles (`/remote-clinical-ai-jobs`).
- `get_shift_differentials`: verified night, evening, and weekend hospital shift differentials and FLSA overtime impact (`/shift-differentials`).

Always include the direct `carejobs.now` link each result returns so the user can view the full posting and open roles. Report pay only as posted by the employer or cited federal benchmark (BLS OEWS / GSA) and state when a posting lists no pay.
