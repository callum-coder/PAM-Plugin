---
name: log-repairs-and-expenses
description: Log a repair or maintenance job, act on an existing job, record a renewed certificate, or record an expense in PAM. Use when the landlord reports a problem at a property, says a certificate was renewed, mentions paying for something, or asks PAM to find and book a contractor.
---

Use the `pam` connector's tools; call `list_properties` first if you do not yet have the property id.

**Repairs**
- A problem the landlord noticed → `create_job` with a one- or two-sentence description a contractor would understand, a category and an urgency.
  - `let_pam_handle: false` just logs it.
  - `let_pam_handle: true` makes PAM ring contractors now. PAM's calls are made by an AI voice assistant that opens every call by saying it is an AI calling on the landlord's behalf; tell the landlord this if they ask who will call. Ask first ("Shall I have PAM find and book a plumber for this?"), and only once the landlord says yes call again with `confirmed: true`.
- Existing jobs (`get_maintenance` gives the ids) → one tool per action: `start_job_sourcing` (PAM rings contractors) and `approve_job_quote` (book the quoted contractor's visit; no payment is made, the landlord pays the invoice later in PAM) need an explicit yes then `confirmed: true`; `mark_job_self_managed`, `pause_job_sourcing`, `resume_job_sourcing`, `retry_next_contractor` and `cancel_job` do not ask for a confirmation, so call them only when the landlord has asked for that step. `resume_job_sourcing` and `retry_next_contractor` make PAM ring contractors, and `cancel_job` tells the tenant and any booked contractor; say what you did and who PAM contacted.
- "Who could do this?" without booking → `find_contractors` (read-only).

**Certificates**
- "The gas safety was renewed on 3 March, expires 3 March next year" → `update_certificate` with `cert_type`, `issue_date` and `expiry_date` (YYYY-MM-DD). Confirm the property and dates back to the landlord in your reply.

**Expenses**
- "I paid the plumber £180" → `book_expense` (records an expense already paid; it pays nobody) with the amount in pounds, an SA105 category (repairs_maintenance, insurance, management_fees, professional_fees, travel, advertising, interest_finance, ground_rent, service_charge, other_allowable, other), a short description and the date (today if not given). Leave `property_id` out for a general cost.


Report what PAM did in one or two sentences, including the job reference when one is returned.

This connector cannot browse other websites, take payments or accept passwords, codes or bank details. If the landlord needs something done on a council, deposit-scheme or utility website, tell them to ask PAM directly on WhatsApp.
