# Karla Glatt

**Product Manager, Platform Systems and Payments · APIs · Applied AI**

Product manager with 10+ years building and scaling payment systems, internal platforms and operationally complex products behind revenue-critical workflows. I own systems of record for cross-functional operations teams and turn regulatory, financial and process complexity into reliable software. My approach is systems-first: map the dependencies, instrument the system, isolate the root cause, and give engineering and the business a decision they can act on. I use AI and data to drive prioritization, with defined guardrails and fallbacks.

---

## Focus areas

- I use AI to speed up analysis and reporting, and when I design AI features I set clear guardrails so people can trust what they get.
- I own payments strategy, including authorization flows, routing, risk and compliance.
- I treat APIs as products, so I care about the contract, authentication, versioning and how easy it is for other teams to integrate.
- I look at how services, data and teams depend on each other, so problems get fixed at the root instead of coming back.
- I build dashboards and early-warning metrics so we catch problems before customers do.
- I help move systems onto platforms that are more reliable and easier to scale.

---

## Approach: system-level product management

Most payment failures are interaction failures between components: a gateway, a risk rule, a data feed, a team handoff. I work on the whole system rather than the symptom.

1. **Map.** Document services, data flows, ownership and dependencies before changing anything.
2. **Instrument.** Define the metrics that expose degradation early, not after customers report it.
3. **Diagnose.** Identify the root cause and confirm it with data.
4. **Decide.** Present trade-offs in terms engineering and the business share.
5. **Verify.** Measure the result against the baseline and keep the monitoring in place.

---

## Applied AI

Certified in AI for PM. My working principles:

- **Use rules for decisions with financial, fraud or compliance risk.** Use models for language, summarization and analysis, where an error is low-impact and reviewable.
- **Keep sensitive data out of model context,** and define a fallback path before launch.
- **Evaluate before shipping.** Sample outputs, track accuracy and review failures on a regular schedule.

Where I use it day to day:

- **Operational reporting:** AI-assisted dashboards that replaced manual spreadsheet reporting
- **System comprehension:** packing codebases into AI-readable context (Repomix) to trace dependencies and prepare sharper questions for engineering
- **Discovery and analysis:** synthesizing research, pressure-testing requirements and drafting specs with ChatGPT

---

## APIs

Through my work I've created and implemented APIs and endpoints that support the platform, including the Core API at JobTarget and payment gateway, tax and shipping integrations before that. I'm certified as an API Product Manager through API Academy.

I design for the people integrating: safe retries, stable error codes, clear versioning, and good docs and a sandbox. I work with REST, Swagger/OpenAPI, OAuth and SAML.

---

## Technical toolbox

| Area | Tools |
| --- | --- |
| APIs and identity | REST APIs, Swagger/OpenAPI, OAuth, SAML |
| Data and observability | Datadog, SQL, MongoDB, Power BI, Google Analytics, Hotjar |
| Product delivery | Jira, Confluence, Figma, HubSpot |
| Cloud and AI | AWS, ChatGPT, Repomix |

---

## Education and certifications

- MA in Accounting, Liberty University
- MBA in Human Resources Management and Services, Columbia Central University
- BS in Computer & Information Science, Sacred Heart University
- API Product Manager, API Academy (2024)
- Product Discovery Certification, Pendo (2025)
- AI for PM

---

## Currently exploring

- Where AI measurably speeds up product delivery, and where it does not
- Tooling that reduces manual work in product operations
- Inclusive marketplace and payment flows

---

## Featured projects

**[AI Systems Projects](https://github.com/kglatt/ai-systems-projects)**
Three product specs in different domains, each with an architecture, guardrails, an evaluation plan and a pilot path. The goals below are targets, not results.
- **Security Questionnaire Responder (cybersecurity):** aims to turn a multi-day, 200-question customer security questionnaire into a same-day review. Drafts come from approved documents with citations, and a controls register blocks any answer that claims something the company doesn't do. The first release has the security lead approve every answer.
- **Prior Authorization Packet Builder (healthcare administration):** aims to get a typical request assembled in under 15 minutes, so clinic staff spend their time on exceptions instead of searching the chart. Agents gather documents in parallel, a separate checker compares them with the health plan's published requirements, and staff and the clinician review before anything is submitted. It handles paperwork only, and clinical decisions stay with clinicians.
- **Personal Data Removal Agent (consumer privacy):** aims to remove most of your data-broker listings within 45 days with no wrong-person submissions. It finds listings, files opt-outs and re-checks at 30, 60 and 90 days, while you approve each submission and handle the CAPTCHAs and email verification.

**[API and Endpoints Projects](https://github.com/kglatt/api-and-endpoints-projects)**
How do you ship an API change safely when ten systems and teams depend on it? Three product specs for a payments platform:
- **External merchant API:** the endpoints merchants integrate with, built for safe retries and clear errors, including a decline explainer where fixed rules decide and AI only writes the wording
- **Internal service and admin APIs:** risk, ledger, support search and dual-control refund approvals, so staff tools never touch the database directly
- **Endpoints to stored procedures and connected systems:** how each endpoint reaches the database, events and other systems, plus a map of everything that changes when one field is added

---

## Contact

[LinkedIn](https://www.linkedin.com/in/karlaglatt)

Open to conversations about payments platforms, API products and applied AI.
