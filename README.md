# PAM — Property AI Manager

Run your UK rental portfolio from a conversation. PAM is the property operating system for UK landlords from Let Safe Limited; this plugin connects Claude or ChatGPT to your PAM account.

## Install

- **Claude** (web, desktop, mobile, Cowork): find PAM in the plugin directory, or add this repository as a marketplace under Customize → Plugins → Add → Add marketplace and install **pam-property-ai-manager**.
- **Claude Code**: `claude plugin marketplace add callum-coder/PAM-Plugin` then `claude plugin install pam-property-ai-manager@pam`.
- **ChatGPT**: find PAM in the plugin directory. The same skills are submitted there as a plugin with the MCP server at `https://app.propertyaimanager.com/mcp` (packaging notes: `docs/openai-package.md`).

Full setup guide for every client, including read-only connections: https://www.propertyaimanager.com/connect-ai

## Use it

Connect PAM from the plugin's Connectors tab (you sign in to PAM and approve the connection once). Then ask things like:

- "Which of my certificates expire in the next 90 days?"
- "Has the rent come in for Nelson Street this month?"
- "The boiler at 12 High Street is leaking — get PAM to find a plumber."
- "I paid £180 for the gutter repair, record it as an expense."
- "I've got a new tenant for the flat: Sarah Khan, 07700 900123, starting 1 December at £1,250 a month."

Three skills teach the assistant PAM's workflows: reading your portfolio, logging repairs and expenses, and onboarding a tenant.

## What the connector's tools can do

The plugin connects one MCP server, `https://app.propertyaimanager.com/mcp`. Every tool works only on the signed-in landlord's own PAM account. In plain words:

- **Read** (no confirmation needed): your properties, rent position and recent payments, tenants, compliance certificates, maintenance jobs, open tenant onboardings, PRS register readiness, a 24-hour link to a document on file, and a contractor search (your preferred contractors first, then public business listings near the property; it contacts nobody).
- **Record in PAM** (nothing is sent to anyone): log a maintenance job, record a renewed certificate (this replaces the expiry PAM tracks for that certificate), record an expense you have already paid, open a tenant onboarding and add or correct its details (this overwrites the earlier details), mark a job as one you are handling yourself, pause PAM's outreach on a job, and record that keys were handed over.
- **Asks for your yes first, and refuses to run without it.** These steps start contact with other people or cannot be undone:
  - have PAM find and ring contractors about a job. **PAM's calls are made by an AI voice assistant, and every call opens by saying it is an AI calling on the landlord's behalf.**
  - approve a contractor's quote, which books the visit and tells the tenant and the contractor;
  - approve tenancy terms, which creates the pending tenancy and texts or emails the applicants their invitation;
  - approve the applicants after referencing, which can send them the tenancy agreement to sign, or decline them, which closes the onboarding;
  - withdraw a tenant onboarding, which ends the pending tenancy.
- **Acts as soon as you ask for it, with no separate confirmation step, and can also contact other people.** These are follow-up steps on a job or onboarding that is already under way:
  - try the next contractor on a job's shortlist, or resume outreach you paused: PAM's AI voice assistant rings contractors;
  - cancel a job: PAM stops its outreach and tells the tenant and any contractor already booked;
  - reopen the tenancy terms, ask for a guarantor, nudge a stalled onboarding or re-run its checks: depending on the stage, PAM may message the applicants, for example to re-send an invitation or send the agreement for signature;
  - record first rent and deposit received, or record the deposit as protected: PAM sends the tenant their welcome pack and the prescribed information about the deposit.

Nothing is permanently deleted by any tool; cancelled jobs and closed onboardings stay in your PAM account.

What the tools cannot do: they **do not move money, take payments or accept bank or card details** (approving a quote books a visit; you pay the contractor's invoice yourself in PAM), they **do not ask for passwords or one-time codes**, they **do not browse other websites**, and they **do not change who has access** to your account. A read-only connection, chosen when you connect, switches off everything except the Read group.

## Data

The connector sends the details you give (property references, amounts, dates, applicant names, mobiles and emails) to your own PAM account at app.propertyaimanager.com, and returns what PAM holds about your properties. When you ask PAM to contact someone, PAM passes the relevant details on to that person: the job description and property address to contractors it rings, and messages by text, WhatsApp or email to the applicants and tenants named in the onboarding. The contractor search sends the trade and the property's area to a public business directory. The plugin itself stores nothing. You can disconnect at any time from PAM → Settings → Integrations → Claude & ChatGPT. Privacy policy: https://www.propertyaimanager.com/privacy
