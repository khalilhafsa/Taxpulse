<div align="center">

# TaxPulse

### Your former due diligence clients are affected by this week's tax news.<br>TaxPulse tells you which ones, why, and what to write to them.

**For a firm with 200 former clients, checking every new tax rule by hand would take about 47 hours a week, more than one full-time advisor, so most firms simply never do it.<br>TaxPulse does it for about 1.5 hours of review a week, and turns it into about €200,000 of new advisory work a year.** <sub>([estimates, see the calculation](#-the-business-case-in-numbers))</sub>

[**▶ Try the live demo**](https://taxpulse-demo-bh4f.onrender.com) · [Spec & roadmap](docs/SPEC.md) · [How the numbers are calculated](#-the-business-case-in-numbers)

![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-backend-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React_19-TypeScript-61DAFB?logo=react&logoColor=black)
![Claude](https://img.shields.io/badge/Claude-Sonnet_%2B_Haiku-D97757)
![CrewAI](https://img.shields.io/badge/CrewAI-5_agents-0B3D2E)
![Tests](https://img.shields.io/badge/tests-~98_pytest-2E7D32)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

<img src="docs/images/agent-chain.gif" alt="The five TaxPulse agents passing work to each other" width="900">

</div>

---

## ⚡ At a glance

**What it means for a German tax firm with 200 former due diligence clients:**

| | Per year |
|---|:---:|
| 👥 **Work it replaces** | **1.5 full-time advisors** |
| 💰 **Salary cost avoided** | **~€143,000** |
| 🤝 **New client mandates** | **~40** |
| 📈 **New fees** | **~€200,000** |

Estimates for one year of checking every new BMF letter and BFH ruling against all former clients, by hand versus with TaxPulse. Assumptions and calculation [below](#-the-business-case-in-numbers).

---

## 🎯 The problem

German tax law moves every week. In 2025 alone, the Federal Fiscal Court (BFH) designated **231 decisions** for official publication ([BFH annual report 2025](https://www.bundesfinanzhof.de/fileadmin/media/pdf/jahresberichte/BFH_Jahresbericht_2025.pdf), p. 23), and the Federal Ministry of Finance (BMF) keeps issuing letters on top.

Tax advisory firms sit on a hidden asset: **their former due diligence clients.** They went through these companies' data rooms line by line. When a new ruling hits one of them, the firm is the best-placed advisor in the country to call. But nobody has the time to re-read 50 old data rooms every time a ruling comes out. So the call is never made, the client is exposed, and the mandate goes to someone else, or to no one.

## 💡 The solution

TaxPulse keeps a sourced tax profile of every former client, reads every new BMF letter and BFH ruling, and tells the advisor:

> **"This ruling affects these three clients. Here is the evidence from their own files. Here is the email to send them."**

The advisor stays in charge: TaxPulse proposes, the advisor decides. Nothing is ever sent automatically.

---

## 📊 The business case in numbers

> **These are estimates, not measurements.** Every assumption is listed so you can replace it with your firm's own figures. Only the rows marked *measured* come from running TaxPulse.

This section shows where the numbers in [At a glance](#-at-a-glance) come from. The step-by-step calculation covers one year of new BMF letters and BFH rulings for a smaller firm with 50 former clients, which is easier to follow; the 200-client version shown at the top is at the end of this section. First the assumptions, then the time it takes by hand, then the time it takes with TaxPulse, then what the difference is worth.

### Assumptions

| # | Assumption | Value | Basis |
|---|---|---:|---|
| A1 | New tax publications per year | **330** | 231 BFH decisions for publication ([BFH 2025](https://www.bundesfinanzhof.de/fileadmin/media/pdf/jahresberichte/BFH_Jahresbericht_2025.pdf)) + ~100 BMF letters *(estimate)* |
| A2 | Former due diligence clients in the portfolio | **50** | *Estimate:* ~10 mandates a year over 5 years |
| A3 | Reading and triaging one publication | **15 min** | *Estimate* |
| A4 | Clients worth checking per publication, after topic triage | **20 %** (10 clients) | *Estimate* |
| A5 | Checking one client file against one publication | **10 min** | *Estimate* |
| A6 | Real hits per year (client really affected) | **40** | *Estimate* |
| A7 | Writing an impact memo + client email by hand | **65 min** per hit | *Estimate:* 45 + 20 min |
| A8 | Salary cost of an advisor hour, for the firm | **€60/h** | *Estimate:* average Steuerberater salary of €78,000 gross a year ([studyflix](https://studyflix.de/jobs/berufe/steuerberater-werden-4597/steuerberater-gehalt)) + ~20 % employer charges, over ~1,600 working hours |
| A8b | Rate the firm bills its clients | **€180/h** | Midpoint of €150–220/h for a Steuerberater ([taxtify](https://taxtify.de/stundenhonorar-steuerberater/)) |
| A9 | AI cost per client × rule check | **≤ $0.03** | *Measured:* full demo chain $0.72 for 24 checks, including profiling and memos |
| A10 | Hits that turn into a paid follow-up mandate | **25 %** | *Estimate* |
| A11 | Average follow-up mandate | **€5,000** | *Estimate:* e.g. a research allowance claim, a transfer pricing update, an e-invoicing project |

### 🕒 Time: doing it by hand

```
Read every publication       330 × 15 min                 =  82.5 h
Check the relevant clients   330 × 10 clients × 10 min    = 550.0 h
Memo + email per hit          40 × 65 min                 =  43.3 h
                                                          ─────────
                                                          ≈ 676 h / year  ≈ 13 h / week  ≈ 0.4 full-time advisor
Salary cost                               × €60/h         ≈  €40,600 / year
Billable hours given up                   × €180/h        ≈ €121,700 / year
```

### 🤖 Time: with TaxPulse

The agents do the reading, the matching and the first drafts. The advisor only reviews.

```
Review each alert (accept / dismiss)     50 alerts × 5 min    =  4.2 h
Review memo + approve email              40 hits  × 15 min    = 10.0 h
Weekly BMF "Send to TaxPulse" click      52 weeks × 2 min     =  1.7 h
Spot-check new client profiles           10 new   × 20 min    =  3.3 h
                                                              ────────
                                                              ≈ 19 h / year  ≈ 22 min / week
Salary cost                               × €60/h             ≈ €1,150
Billable hours given up                   × €180/h            ≈ €3,500
AI cost (upper bound)        330 rules × 50 clients × $0.03   ≈ $500 / year
```

### 💶 What a firm gains

**First and most important: new business.** Today most firms skip this check, because 676 unpaid hours a year is too expensive. With TaxPulse it costs about 19 hours, so it can finally be done, and each affected client becomes a reason to call. If 1 hit in 4 becomes a follow-up mandate worth €5,000, that is **40 × 25 % × €5,000 ≈ €50,000 of new fees a year**, plus client relationships that would otherwise go cold.

**Second: for a firm that already does the check by hand**, the difference between the two calculations above, for the same firm over one year:

| | Per year |
|---|---:|
| ⏱️ **Advisor time saved** | **~657 h (−97 %)** |
| 💰 **Salary cost saved** (at €60/h) | **~€39,400** |
| 💰 **…or billable hours freed for paid work** (at €180/h, only if there is paid work to fill them) | **up to ~€118,000** |
| 🧾 **AI running cost** | **< $500** |
| 🔁 **Payback** | One converted mandate (€5,000) pays the AI bill for about 10 years |

**For a firm with 200 former clients** (same assumptions, four times the clients and the hits; reading the publications stays the same):

```
By hand          82.5 h reading + 330 × 40 clients × 10 min + 160 hits × 65 min   ≈ 2,456 h / year
With TaxPulse    200 alerts × 5 min + 160 hits × 15 min + 1.7 h + 40 profiles × 20 min ≈ 72 h / year
Saved            ≈ 2,384 h ≈ 1.5 full-time advisors (1,600 h each) ≈ €143,000 of salary at €60/h
New fees         160 hits × 25 % × €5,000 ≈ 40 mandates ≈ €200,000
AI cost          330 × 200 × $0.03 ≈ $2,000 / year (upper bound)
```

### 🏢 What the clients gain (from the fictional demo)

The demo shows what is at stake for the companies themselves. All figures come from the fictional data rooms and from what the agents wrote about them:

- **Brightloop Software:** about **€21m of loss carryforwards**, worth roughly **€6.3m of future tax benefit**, at risk under a new BFH ruling on venture capital rounds.
- **Müller Präzisionstechnik:** a research allowance never claimed, with an indicative potential of **€1.1m–1.6m** for FY2020–2023, and outdated transfer pricing documentation just before an expected audit (the BMF letter mentions surcharges of up to **€1m**).
- **Nordlicht Immobilien:** a planned solar expansion that could cost the company its **extended trade tax reduction** for a whole year.

### 🇩🇪 Scale

Germany has **15,232 tax advisory firms** and **89,549 individual members** of the tax advisor chambers (as of 1 Jan 2026, [BStBK statistics via IWW](https://www.iww.de/kp/kurz-informiert/berufsstatistik-bundessteuerberaterkammer-veroeffentlicht-die-zahlen-fuer-2025-n173637)). *Illustration only:* if just 1,000 of those firms ran a due diligence practice the size of the one above, TaxPulse would free up **~657,000 advisor hours a year**.

> **Adjust the model:** saved hours = A1 × (A3 + A4 × A2 × A5) + A6 × A7 − review time. Salary cost = hours × A8, billable hours given up = hours × A8b. New fees = A6 × A10 × A11. Double your client count (A2) and the manual matching time doubles, while TaxPulse's review time stays almost flat.

---

## ✅ Measured, not promised

These results come from running the real Claude agents on the four fictional demo companies and six sample tax updates, where the right answer for each client × update pair was labelled by hand beforehand.

| Metric | Result |
|---|---|
| Affected clients found on hand-labelled cases | **7 of 7** |
| False alerts | **0 of 15** |
| Stability: same decision over 5 independent runs (18 clear-cut pairs) | **100 %** |
| Full chain on the demo (4 data rooms, 6 rules, 7 memos) | **$0.72**, under 6 min of agent time |
| Matching one new rule against the whole portfolio | **~11 s** on average |
| Every AI call logged | model, tokens, cost, duration |

<div align="center">
<img src="docs/images/quality.png" alt="Quality page: stability test over five runs" width="820">
</div>

---

## 🖼️ A tour of the app

<table>
<tr>
<td width="50%"><img src="docs/images/briefing.png" alt="Briefing"><br><b>Briefing.</b> Who to call first this week, on a relevance radar.</td>
<td width="50%"><img src="docs/images/matrix.png" alt="Relevance matrix"><br><b>Relevance matrix.</b> Every client against every new rule, in one view.</td>
</tr>
<tr>
<td><img src="docs/images/alerts.png" alt="Alerts"><br><b>Alerts.</b> Each alert quotes the facts from the client's own files, side by side with the rule's criteria.</td>
<td><img src="docs/images/outreach.png" alt="Outreach"><br><b>Outreach.</b> One email per client, checked by an automatic partner review. Nothing leaves without approval.</td>
</tr>
</table>

🎬 Want to see it move? [Open the live demo](https://taxpulse-demo-bh4f.onrender.com) and click **Watch the agents work**.

---

## ⚙️ How it works

```
Data room PDFs ─► Profiler ─► client profiles (with page citations) ─┐
                                                                     ├─► Pre-filter ─► Impact Matcher ─► alerts
BMF / BFH feed ─► Regulatory Analyst ─► structured criteria ─────────┘                       │
                                                     Outreach Writer ◄── Impact Explainer ◄──┘
                                                     (email draft, advisor approves)
```

| # | Agent | Model | What it does |
|---|---|---|---|
| 1 | **Profiler** | Claude Sonnet | Reads each data room and builds a tax profile. Every fact cites its document and page. |
| 2 | **Regulatory Analyst** | Claude Haiku | Turns each BMF letter or BFH ruling into structured criteria: who is affected, and when. |
| 3 | **Pre-filter** | no AI, free | Drops client × rule pairs with nothing in common, before any token is spent. |
| 4 | **Impact Matcher** | Claude Sonnet | Scores each remaining pair from 0 to 100 and quotes the evidence. **Then the chain stops for the advisor.** |
| 5 | **Impact Explainer** | Claude Sonnet | Writes an impact memo for each alert the advisor accepted. |
| 6 | **Outreach Writer** | Claude Sonnet | Drafts one email per client, combining all its accepted alerts. The advisor can add remarks and get a rewrite. |

**Built to be trusted**

- 🔎 **Grounded:** every claim about a client points to a page in its own documents.
- 🧑‍⚖️ **Human in the loop:** the advisor accepts each alert and approves each email. TaxPulse never sends anything by itself.
- ✍️ **Automatic partner review** of every email: cautious wording, no mention of internal sources, a mandatory caveat, one paragraph per topic.
- 💸 **Cost control:** free pre-filter, cheaper model for structuring, a monthly AI budget checked before every call, automatic retries of temporary errors.
- 🗓️ **Automation:** a weekly check reads the BFH feeds automatically. The BMF site is protected by a CAPTCHA, which TaxPulse **never bypasses**: the advisor passes it and clicks **Send to TaxPulse**.

**Stack:** Python 3.13 · FastAPI · SQLModel/SQLite · CrewAI · Claude · React 19 · TypeScript · Vite · Tailwind v4 · Docker · Render

---

## 🚀 Run it locally

**Requirements:** Python 3.13 (CrewAI does not support 3.14 yet), Node.js 20+.

### Windows
1. Double-click `setup.bat` (once).
2. Double-click `start.bat`. The app opens at http://localhost:5173.
3. Click **Load demo data**.

### macOS / Linux
```bash
python3.13 -m venv backend/.venv && backend/.venv/bin/pip install -r backend/requirements.txt
cp .env.example .env
(cd frontend && npm install)
(cd backend && .venv/bin/uvicorn app.main:app --reload --port 8000) &
(cd frontend && npm run dev)
```

**Agents:** add your Anthropic API key to `.env` (`ANTHROPIC_API_KEY=...`), restart, open a client and click **Build profile**.

**Evaluate the Matcher** against the labelled demo answers: `cd backend && .venv/Scripts/python -m app.evaluation` (or see the Alerts page).

API documentation: http://localhost:8000/docs · Tests: `test.bat` or `cd backend && .venv/bin/pytest`

## 🌐 Public demo

The hosted demo runs the same app in **replay mode** (`DEMO_MODE=true`): the agents answer from `data/demo/replay.json`, results the real Claude agents produced on the fictional demo data, so the public site needs no API key and costs nothing. Uploads, settings and source fetching are switched off there, and the shared demo starts fresh after 45 quiet minutes or with "Start the demo over". The first visit may take a minute to wake the free server.

- **Record:** run the agents locally on the demo data, accept the demo alerts, draft the emails, then `cd backend && python -m app.replay export ../data/taxpulse.db`.
- **Deploy:** the `Dockerfile` builds one container (API plus built frontend). `render.yaml` deploys it on Render's free plan: New, Blueprint, pick this repository.

## 📁 Project structure

```
backend/          FastAPI app (app/), tests (tests/)
frontend/         React + TypeScript + Vite + Tailwind
data/demo/        Fictional data rooms (PDF), sample tax updates, labelled expected matches
docs/SPEC.md      Product and technical specification
docs/images/      Screenshots used in this README
```

## 🧪 Demo data

Four fictional companies with realistic due diligence data rooms: a precision engineering manufacturer, a Berlin real estate partnership, a VC-backed SaaS startup and a dental care group (a control case that should rarely be flagged). Regenerate the PDFs with `python data/demo/build_data_rooms.py`.

## 🗺️ Roadmap

| Step | | Status |
|---|---|---|
| 1–2 | Scoping, specification, project setup, demo data | ✅ |
| 3–5 | Profiler with verified citations, BMF feed + Analyst, Pre-filter + Matcher + evaluation | ✅ |
| 6–7 | Explainer + Writer with approval workflow, full frontend | ✅ |
| 8 | Quality: stability test, retries, budget, Quality page | ✅ |
| 9 | Automation: weekly check and notifications | ✅ |
| 10 | Launch: public code, live demo, demo video | ✅ |

---

<div align="center">

**All companies, documents and sample updates are fictional. TaxPulse does not provide tax advice.**<br>
Business figures above are estimates built on stated assumptions, not results from real firms.<br>
Concept inspired by commercial tools for tax advisors; this is an independent implementation.

MIT License · Built by [Khalil Hafsa](https://github.com/khalilhafsa)

</div>
