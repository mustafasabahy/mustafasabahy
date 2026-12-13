<h1 align="center">Hi, I'm Mustafa Youssef</h1>
<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Inter&weight=400&size=18&duration=4000&pause=1800&color=57606A&center=true&vCenter=true&width=600&lines=QA+Automation+Engineer+%C2%B7+5%2B+years;Found+a+bug+in+SAP%27s+tools.+SAP+confirmed+it.;Tested+products+used+by+millions;Built+Vetto%3A+it+for+testing+MCPS+and+AIagents;Automation+that+saves+hundreds+of+hours+a+year" alt="QA Automation Engineer, 5+ years. Found a bug in SAP's tools that SAP confirmed.">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/youssefdev"><img src="https://img.shields.io/badge/LinkedIn-youssefdev-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:Youssef.dev26@gmail.com"><img src="https://img.shields.io/badge/Email-Youssef.dev26%40gmail.com-EA4335?style=flat&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://github.com/mustafasabahy/mustafasabahy/blob/main/Mustafa-Youssef-CV-QA-EN.pdf"><img src="https://img.shields.io/badge/CV-Download%20PDF-24292F?style=flat&logo=adobeacrobatreader&logoColor=white" alt="CV"></a>
  <img src="https://img.shields.io/badge/Deutsch-B2-FFCE00?style=flat" alt="German B2">
</p>

---

I have spent 5+ years making sure software works before users find out it doesn't. I have tested mobile, web and backend systems for products serving millions of users in the U.S., the Gulf and the Middle East, including **Esaal**, a leading digital health platform.

Today I focus on two things: **test automation** with Playwright and TypeScript, and **testing AI agents and MCP servers**, a new field where good testing practice is still being written.

## Open source contributions

Bugs I found and reported in other people's projects, most of them with a fix PR. Each report has a minimal reproduction, the root cause and a test.

| | Project | What I found | Links |
|---|---|---|---|
| <img src="https://github.com/SAP.png?size=40" width="20" height="20" alt="SAP"> | **SAP** UI5 MCP server | Valid manifests rejected for 14 of 42 supported versions, including UI5 1.120 LTS. Confirmed by SAP. | [issue](https://github.com/UI5/mcp-server/issues/489) |
| <img src="https://github.com/SAP.png?size=40" width="20" height="20" alt="SAP"> | **SAP** MDK MCP server | Tool errors returned as normal results, and a missing folder path turns into `<cwd>/undefined`. | [issue](https://github.com/SAP/mdk-mcp-server/issues/192) |
| <img src="https://github.com/microsoft.png?size=40" width="20" height="20" alt="microsoft"> | **Microsoft** Azure MCP server | The deploy architecture diagram splits a Function App into two nodes. | [issue](https://github.com/microsoft/mcp/issues/4461) · [PR](https://github.com/microsoft/mcp/pull/4462) |
| <img src="https://github.com/akretion.png?size=40" width="20" height="20" alt="akretion"> | **Akretion** factur-x (e-invoicing) | CII invoices without delivery data fail schema validation. UBL parsing drops the seller tax number (BT-32). | [issue](https://github.com/akretion/factur-x/issues/110) · [PR](https://github.com/akretion/factur-x/pull/111) · [issue](https://github.com/akretion/factur-x/issues/108) · [PR](https://github.com/akretion/factur-x/pull/109) |
| <img src="https://github.com/pretix.png?size=40" width="20" height="20" alt="pretix"> | **pretix** drafthorse (ZUGFeRD / XRechnung) | Parsing fails on any XML comment. The seller tax representative is written in the wrong position, so the invoice fails validation. | [issue](https://github.com/pretix/python-drafthorse/issues/123) · [PR](https://github.com/pretix/python-drafthorse/pull/125) · [issue](https://github.com/pretix/python-drafthorse/issues/124) · [PR](https://github.com/pretix/python-drafthorse/pull/126) |
| <img src="https://github.com/nrwl.png?size=40" width="20" height="20" alt="nrwl"> | **Nx** Console MCP | `nx_docs` returns "HTTP Error 500" when no docs match, including any non-English query. | [issue](https://github.com/nrwl/nx-console/issues/3432) |
| <img src="https://github.com/talon-one.png?size=40" width="20" height="20" alt="talon-one"> | **Talon.One** Go SDK and talang | No default HTTP timeout in the SDK. Panics in the rule evaluator are not recovered. | [PR](https://github.com/talon-one/talon-one-go-sdk/pull/20) · [PR](https://github.com/talon-one/talang/pull/8) |

For the e-invoicing libraries I tested against the official German validator (KoSIT) and the official XRechnung test suite.

## Currently working on

- 🔨 **[Vetto](https://github.com/mustafasabahy/vetto)**: pairwise and decision-table test generation, and the first PyPI release.
- 🎓 Testing AI agents: honesty, prompt injection and tool-call safety.

## Highlights

- 🐞 **Found a bug in SAP's UI5 MCP server.** Valid app manifests were rejected for 18 UI5 releases, including 1.120 LTS. SAP confirmed it and opened an upstream issue to fix it. ([UI5/mcp-server#489](https://github.com/UI5/mcp-server/issues/489), [UI5/manifest#65](https://github.com/UI5/manifest/issues/65))
- 🛠️ **Built [Vetto](https://github.com/mustafasabahy/vetto)**, an open source QA tool that turns each MCP tool's schema into real tests: boundary values, equivalence classes, state transitions, fault injection and metamorphic testing. I used it to scan more than 40 public MCP servers.
- 🚦 **Put automated tests in front of every release** at Select Technology (U.S.): a new Playwright and TypeScript UI suite, running in the CI/CD pipeline.
- ⏱️ **Saved about 100 hours a year** at Esaal by improving the smoke and regression automation suites.
- 🏆 **Won a $30,000 prize** from the Falak Startups accelerator as co-founder of WINT, a shipping app I built while at university.

## Featured projects

| Project | What it does | Stack |
|---|---|---|
| [**vetto**](https://github.com/mustafasabahy/vetto)<br>[![CI](https://github.com/mustafasabahy/vetto/actions/workflows/ci.yml/badge.svg)](https://github.com/mustafasabahy/vetto/actions/workflows/ci.yml) | QA exam for MCP servers and AI agents. Generates tests from tool schemas, finds crashes, wrong errors, broken contracts and validators that disagree with their own ecosystem. | Python · MCP · pytest · GitHub Actions |
| [**playwright-qa-automation**](https://github.com/mustafasabahy/playwright-qa-automation) | End-to-end tests for a server-rendered PHP platform. Network-first test design, production-safe runs, CI quality gates. | Playwright · TypeScript |
| [**hr-operations-ai-agent-quality-evaluations**](https://github.com/mustafasabahy/hr-operations-ai-agent-quality-evaluations) | HR operations AI agent with automated quality evaluations scored by an LLM judge. | Python · FastAPI · LangGraph · DeepEval |
| [**agentqa-copilot**](https://github.com/mustafasabahy/agentqa-copilot) | Local QA workspace for AI agents: contract-based tests, approval before execution, evidence checks, coverage and regression reports. | Python |

## Experience

| Role | Company | Where | When |
|---|---|---|---|
| QA Automation Engineer | Select Technology, LLC | Remote, U.S. | 2024 - 2026 |
| QA Automation Engineer | Dominate | Kuwait | 2024 |
| QA Automation Engineer | Esaal (digital health) | Cairo, Egypt | 2021 - 2024 |
| Mobile Developer & Co-Founder | WINT Platform | Egypt | 2018 - 2019 |

## How I test

- **Start from the contract.** Requirements, schemas and API specs tell you where the edges are. I test the edges first.
- **Shift left.** The cheapest bug is the one found in the requirement review, before any code exists.
- **Automate what repeats.** Smoke and regression run on every build, so people can spend their time on exploratory testing.
- **A bug report is a product.** Clear steps, expected vs. actual, evidence, and a suggested fix. That is how the SAP report got confirmed within days.

## Tools I use

**Test automation**<br>
<img src="https://img.shields.io/badge/Playwright-2EAD33?style=flat&logo=playwright&logoColor=white" alt="Playwright">
<img src="https://img.shields.io/badge/Cypress-17202C?style=flat&logo=cypress&logoColor=white" alt="Cypress">
<img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat&logo=pytest&logoColor=white" alt="pytest">
<img src="https://img.shields.io/badge/Postman-FF6C37?style=flat&logo=postman&logoColor=white" alt="Postman">
<img src="https://img.shields.io/badge/REST%20%26%20GraphQL-E10098?style=flat&logo=graphql&logoColor=white" alt="REST and GraphQL">

**Languages**<br>
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white" alt="TypeScript">
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black" alt="JavaScript">
<img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white" alt="Python">
<img src="https://img.shields.io/badge/SQL-4479A1?style=flat&logo=postgresql&logoColor=white" alt="SQL">

**AI agents**<br>
<img src="https://img.shields.io/badge/MCP-000000?style=flat&logo=anthropic&logoColor=white" alt="MCP">
<img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat&logo=langchain&logoColor=white" alt="LangChain">
<img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat&logo=langgraph&logoColor=white" alt="LangGraph">
<img src="https://img.shields.io/badge/LangSmith-1C3C3C?style=flat&logo=langchain&logoColor=white" alt="LangSmith">
<img src="https://img.shields.io/badge/LLM--as--judge-6E40C9?style=flat" alt="LLM as judge">

**CI/CD and teamwork**<br>
<img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat&logo=githubactions&logoColor=white" alt="GitHub Actions">
<img src="https://img.shields.io/badge/GitLab-FC6D26?style=flat&logo=gitlab&logoColor=white" alt="GitLab">
<img src="https://img.shields.io/badge/Jira-0052CC?style=flat&logo=jira&logoColor=white" alt="Jira">
<img src="https://img.shields.io/badge/Confluence-172B4D?style=flat&logo=confluence&logoColor=white" alt="Confluence">
<img src="https://img.shields.io/badge/Agile%20%2F%20Scrum-6E40C9?style=flat" alt="Agile Scrum">

## Background

- B.Sc. Computer Science, Modern Academy for Engineering & Technology, Cairo. Recognized in Germany by the ZAB.
- Software Engineering Program, Manara: problem solving with former Meta and Amazon engineers.
- 3rd place, Hult Prize hackathon, British University in Egypt (2019).
- Languages: Arabic (native), English (fluent), German (B2).
