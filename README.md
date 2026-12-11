# Hi, I'm Chris Roberts

**RPA & AI Automation Developer in Philadelphia.**

I'm an automation accountant at a large university who builds bots. I've put 10+ UiPath bots into production so a whole finance department can use them. Together they process 12,000+ journal entries a year and save 2,000+ hours (about $100K) a year. The ACH PDF splitter alone saves about $50K a year. I design every automation the way an accountant would: the robot or AI does the work, and code checks the numbers before anything reaches the books.

🎯 **Open to:** UiPath / RPA Developer and Agentic Automation roles.

## What I build

- **Production finance bots in UiPath:** journal-entry and GL posting bots that decide which transactions are ready, prepare and submit the entries, confirm they posted, prevent duplicates, and write status and errors back for staff to review.
- **Reconciliation workbook automation:** monthly bots that download source data, refresh Excel Power Query templates, keep staff notes when the data refreshes, manage support folders and hyperlinks, check the finished workbook, and publish a live copy plus dated snapshots.
- **Document automation:** bots that read bank statements and payment PDFs (OCR and PDF extraction), then split, rename, file, and post them.
- **AI document workflows:** an LLM pulls structured data out of invoices, deterministic rules check it, and anything that fails is sent to a person.
- **Tested, maintainable builds:** modular workflows, regression-test runners, global exception handlers, config-driven settings, and run logging.

## Tech stack

**Automation:** UiPath Studio · REFramework · UiPath Orchestrator · Production robots · UiPath Test activities · OCR / PDF extraction · Excel & Power Query · n8n<br>
**AI:** Google Gemini · LangGraph · LLM structured extraction with JSON schemas · human-in-the-loop review<br>
**Code:** Python · JavaScript · Google Apps Script · React · Tailwind CSS · Flask · SQL (PostgreSQL / SQLite) · Git<br>
**Finance systems:** Banner Finance · BlackLine · OnBase · SAP ERP · QuickBooks · Google Workspace APIs

## Featured projects

| Project | What it does | Built with |
|---|---|---|
| [**uipath-reframework-invoice-posting**](https://github.com/Chris1112220/uipath-reframework-invoice-posting) | UiPath REFramework bot (Dispatcher + Performer) that validates vendor invoices with a 3-way match, posts balanced AP journal entries, and handles business vs. system exceptions with queue retries. Config.xlsx-driven, 9 Studio test cases (including one data-driven test with 13 cases), all data fictional. | UiPath Studio, REFramework, Orchestrator queues, Excel |
| [**uipath-ach-pdf-splitter**](https://github.com/Chris1112220/uipath-ach-pdf-splitter) | UiPath bot in production that splits combined bank ACH remittance PDFs into one file per payment (multi-page transactions kept together), names each by payer and amount, files it by fiscal period, and skips already-processed reports by SHA-256 hash. Sanitized rebuild of a production bot that saves **about $50K a year**; sample data is fictional. | UiPath Studio (C#), Orchestrator, PDF activities, Excel config |
| [**email-triage-agent**](https://github.com/Chris1112220/email-triage-agent) | LangGraph + Gemini agent that reads Gmail, classifies each email into 10 business-inbox categories, picks a label, and drafts a reply when one is needed. A keyword-rule fallback kicks in if the models fail, and it never sends anything without a human. A 15-email eval set scored 14/15, with 19 pytest tests in CI. | LangGraph, Google Gemini, Gmail API, FastAPI, pytest, GitHub Actions |
| [**invoice-extraction-n8n**](https://github.com/Chris1112220/invoice-extraction-n8n) | Accounts-payable intake for small firms. Drop a PDF invoice in Google Drive and, after duplicate files and invoices are skipped, an LLM extracts the fields, code reconciles the totals, a Google Sheet logs it, the file is renamed, and anything off is flagged *Needs Review* and emailed to a person. Fails over to backup models if one errors; passes 5/5 test invoices, including edge cases. | n8n, Google Gemini, Drive / Sheets / Gmail APIs, JavaScript, Python |
| [**ChrisDev-Portfolio**](https://github.com/Chris1112220/ChrisDev-Portfolio) | My portfolio site, with every project kept in one data file and filterable by type ([live site](https://chris-dev-portfolio-one.vercel.app)). | React, React Router, Tailwind CSS, Vercel |
| [**muay-thai-sessions**](https://github.com/Chris1112220/muay-thai-sessions) | A free website that builds a Muay Thai session from YouTube videos to fit the time you have ([live site](https://luckymuaythai.vercel.app)). 66 Vitest tests run in GitHub Actions. | TypeScript, Next.js, React, Upstash Redis, Vercel, YouTube Data API, Vitest |

## Impact (production UiPath bots)

- **2,000+ hours (about $100K)/year saved:** 10+ UiPath bots combined, processing 12,000+ journal entries a year
- **About $50K/year saved:** ACH PDF splitter ([sanitized code](https://github.com/Chris1112220/uipath-ach-pdf-splitter))

*My work bots run on private systems, so their code isn't public. The ACH splitter is published as a sanitized rebuild with fictional data.*

## Certifications

- **Microsoft Applied Skills:** Power Automate (October 2026)

## Education

- **A large university:** Graduate Certificate, Computer Science (2023 to 2024)
- **Temple University:** BBA, Finance (2007 to 2012)

## Currently learning

- **UiPath Agentic:** agentic automation and AI agents in UiPath
- **ADP:** payroll and HR data automation
- **Power Automate:** Microsoft flow automation

## Connect

🌐 [Portfolio](https://chris-dev-portfolio-one.vercel.app) · 💼 [LinkedIn](https://www.linkedin.com/in/christopher-roberts-philadelphia/) · 📧 [Christopher.roberts11220@gmail.com](mailto:Christopher.roberts11220@gmail.com)
