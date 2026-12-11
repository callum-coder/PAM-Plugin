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

- **Read** (no confirmation needed): your properties, rent position and recent payments, tenants, compliance certificates, maintenance jobs, open tenant onboardings, PRS register readiness, a 24-hour link to a document on file, and a local contractor search.
- **Record in PAM**: log a maintenance job, record a renewed certificate (this replaces the expiry PAM tracks for that certificate), record an expense you have already paid, and add or correct the details of a tenant onboarding (this overwrites the earlier details).
- **Send messages or place calls to other people, only after you say yes in the conversation**:
  - have PAM find and ring contractors about a job, or try the next contractor. **PAM's calls are made by an AI voice assistant, and every call opens by saying it is an AI calling on the landlord's behalf.**
  - approve a contractor's quote, which books the visit and tells the tenant and the contractor;
  - approve tenancy terms, which creates the pending tenancy and texts or emails the applicants their invitation; approve or decline applicants; ask for a guarantor; re-send what an onboarding is waiting for; record first rent, deposit protection and handover, which send the tenant their welcome pack and prescribed information.
- **Close or cancel**: cancel a maintenance job, pause PAM's outreach on a job, decline applicants, or withdraw a tenant onboarding. Nothing is permanently deleted; the records stay in your PAM account.

What the tools cannot do: they **do not move money, take payments or accept bank or card details** (approving a quote books a visit; you pay the contractor's invoice yourself in PAM), they **do not ask for passwords or one-time codes**, they **do not browse other websites**, and they **do not change who has access** to your account. A read-only connection, chosen when you connect, switches off everything except the Read group.

## Data

The connector sends your questions and the details you give (property references, amounts, dates, applicant names and mobiles) to your own PAM account at app.propertyaimanager.com, and returns what PAM holds about your properties. Nothing is stored by the plugin itself. You can disconnect at any time from PAM → Settings → Integrations → Claude & ChatGPT. Privacy policy: https://www.propertyaimanager.com/privacy
