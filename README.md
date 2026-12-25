# Hi, I'm Chris Roberts

**RPA & AI Automation Developer in Philadelphia.**

I'm an automation developer at a large university, where I built the automation program from the ground up. I've put 10+ UiPath bots into production so a whole finance department can use them. Together they save 2,000+ hours (about $100K) a year. The ACH PDF splitter alone saves about $50K a year. I design every automation the way an accountant would: the robot or AI does the work, and code checks the numbers before anything reaches the books.

🎯 **Open to:** RPA, AI automation, and AI engineering roles, remote or hybrid.

See my [portfolio site](https://chris-dev-portfolio-one.vercel.app) for full case studies.

## What I build

- **Production finance bots in UiPath:** journal-entry and GL posting bots that decide which transactions are ready, prepare and submit the entries, confirm they posted, prevent duplicates, and write status and errors back for staff to review.
- **Reconciliation workbook automation:** monthly bots that download source data, refresh Excel Power Query templates, keep staff notes when the data refreshes, manage support folders and hyperlinks, check the finished workbook, and publish a live copy plus dated snapshots.
- **Document automation:** bots that read bank statements and payment PDFs (OCR and PDF extraction), then split, rename, file, and post them.
- **Microsoft 365 Copilot agent (in production):** handles unidentified cash using RAG over SharePoint knowledge sources. It finds who was contacted and checks the coding, then hands off to a UiPath bot that posts the journal entry.
- **AI document workflows:** an LLM pulls structured data out of invoices, deterministic rules check it, and anything that fails is sent to a person.
- **Tested, maintainable builds:** modular workflows, regression-test runners, global exception handlers, config-driven settings, and run logging.

## Tech stack

**Automation:** UiPath Studio · REFramework · UiPath Orchestrator · Production robots · UiPath Test activities · OCR / PDF extraction · Excel & Power Query · n8n · Microsoft 365 Copilot · Power Platform<br>
**AI:** Google Gemini · LangGraph · LLM structured extraction with JSON schemas · human-in-the-loop review · RAG (Copilot knowledge sources over SharePoint) · multi-agent handoff<br>
**Code:** Python · JavaScript · Google Apps Script · React · Tailwind CSS · Flask · SQL (PostgreSQL / SQLite) · Git<br>
**Finance systems:** Banner Finance · BlackLine · OnBase · SAP Ariba · SAP ERP · QuickBooks · Google Workspace APIs

## Featured projects

### ⭐ Unidentified Cash Agent (in production)

**A Microsoft 365 Copilot agent with RAG over SharePoint knowledge sources, driven by UiPath bots at a large university.** It researches unidentified cash items before a journal entry is posted, and a person approves everything the AI fills in.

- **Two agents, one job each:** the Outreach Advisor reads the emails already sent about an item and suggests who to contact next. The Coding Reader returns the fund, org and account only when they are written in the support documents.
- **UiPath runs the workflow:** the bots ask the agents, check the fixed answer format, fill only empty worksheet cells, and save Outlook drafts. They never send an email.
- **Human approval gate:** AI-filled rows wait until a person marks them approved and adds initials. Only then does the daily bot post the journal entry.
- **Result:** within six months, unidentified cash at a large university dropped from about $1.5 million to about $1 million, a $500K drop.
- **Answers come from the files:** names and contacts are copied from saved emails or the contacts workbook, never made up, and coding is returned with the file and quoted words.

**Built with:** UiPath · Microsoft 365 Copilot agent · RAG (Copilot knowledge sources over SharePoint) · SharePoint · Outlook · Excel · Human-in-the-loop approval

<p align="center">
  <img src="assets/unidentified-cash-flow.png" alt="Flow diagram: a transaction, its SharePoint folders, the Microsoft 365 Copilot agent with RAG over SharePoint knowledge sources, the outreach and coding check, the human approval gate, and UiPath posting the journal entry." width="100%">
</p>
<p align="center">
  <img src="assets/unidentified-cash-workbook.png" alt="Mock worksheet labeled sample data, with one row per open transaction, suggested contacts, coding, and approval columns. AI-filled rows wait for a person to approve them." width="100%">
</p>
<p align="center"><sub>Rebuilt mockup with made-up data. The real worksheet stays private.</sub></p>

📄 **[Read the full case study](https://chris-dev-portfolio-one.vercel.app/projects/unidentified-cash-agent)**

#### More projects

| Project | What it does | Built with |
|---|---|---|
| [**uipath-reframework-invoice-posting**](https://github.com/Chris1112220/uipath-reframework-invoice-posting) | UiPath REFramework bot (Dispatcher + Performer) that validates vendor invoices with a 3-way match, posts balanced AP journal entries, and handles business vs. system exceptions with queue retries. Config.xlsx-driven, 9 Studio test cases (including one data-driven test with 13 cases), all data fictional. | UiPath Studio, REFramework, Orchestrator queues, Excel |
| [**uipath-ach-pdf-splitter**](https://github.com/Chris1112220/uipath-ach-pdf-splitter) | UiPath bot in production that splits combined bank ACH remittance PDFs into one file per payment (multi-page transactions kept together), names each by payer and amount, files it by fiscal period, and skips already-processed reports by SHA-256 hash. Sanitized rebuild of a production bot that saves **about $50K a year**; sample data is fictional. | UiPath Studio (C#), Orchestrator, PDF activities, Excel config |
| [**email-triage-agent**](https://github.com/Chris1112220/email-triage-agent) | LangGraph + Gemini agent that reads Gmail, classifies each email into 10 business-inbox categories, picks a label, and drafts a reply when one is needed. A keyword-rule fallback kicks in if the models fail, and it never sends anything without a human. A 15-email eval set scored 14/15, with 19 pytest tests in CI. | LangGraph, Google Gemini, Gmail API, FastAPI, pytest, GitHub Actions |
| [**invoice-extraction-n8n**](https://github.com/Chris1112220/invoice-extraction-n8n) | Accounts-payable intake for small firms. Drop a PDF invoice in Google Drive and, after duplicate files and invoices are skipped, an LLM extracts the fields, code reconciles the totals, a Google Sheet logs it, the file is renamed, and anything off is flagged *Needs Review* and emailed to a person. Fails over to backup models if one errors; passes 5/5 test invoices, including edge cases. | n8n, Google Gemini, Drive / Sheets / Gmail APIs, JavaScript, Python |
| [**ChrisDev-Portfolio**](https://github.com/Chris1112220/ChrisDev-Portfolio) | My portfolio site, with every project kept in one data file and filterable by type ([live site](https://chris-dev-portfolio-one.vercel.app)). | React, React Router, Tailwind CSS, Vercel |
| [**muay-thai-sessions**](https://github.com/Chris1112220/muay-thai-sessions) | A free website that builds a Muay Thai session from YouTube videos to fit the time you have ([live site](https://luckymuaythai.vercel.app)). 66 Vitest tests run in GitHub Actions. | TypeScript, Next.js, React, Upstash Redis, Vercel, YouTube Data API, Vitest |

## Impact (production UiPath bots)

- **2,000+ hours (about $100K)/year saved:** 10+ UiPath bots combined in production
- **About $50K/year saved:** ACH PDF splitter ([sanitized code](https://github.com/Chris1112220/uipath-ach-pdf-splitter))
- **Trains a large university's citizen developers**, who build their own automations
- **A monthly period roll forward cut from 45 minutes to under 5**

*My work bots run on private systems, so their code isn't public. The ACH splitter is published as a sanitized rebuild with fictional data.*

## Certifications

- **Microsoft Applied Skills:** Power Automate (October 2026)

## Education

- **A large university:** Graduate Certificate, Computer Science (2023 to 2024)
- **Temple University:** BBA, Finance (2007 to 2012)

## Currently learning

- **UiPath Agentic:** agentic automation and AI agents in UiPath
- **ADP:** payroll and HR data automation
- **UiPath Associate certification:** pursuing

## Connect

🌐 [Portfolio](https://chris-dev-portfolio-one.vercel.app) · 💼 [LinkedIn](https://www.linkedin.com/in/christopher-roberts-philadelphia/) · 📧 [Christopher.roberts11220@gmail.com](mailto:Christopher.roberts11220@gmail.com)
