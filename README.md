<img src="assets/header-5.svg" width="100%" alt="Sir Victor. I build the systems behind the money: payments, Salesforce, finance systems, automation and AI.">

> Most of my code is private because it handles real people's money or belongs to clients. The cards below describe what each project does, and **[the case studies](https://github.com/Victor-Wambua/case-studies)** go deeper: the problem, the design, how each is tested, and screenshots on made-up data. The **open-source builds** below are public, so you can run them and read their tests.

## Open-source builds

Twenty-one public repositories, each with tests, screenshots and a written case study or design notes. They run on made-up data and simulated payments, and each README says what has not been verified. Six of them first:

<p>
<a href="https://github.com/Victor-Wambua/mpesa-gateway"><img src="assets/open-mpesa-gateway.svg" width="49%" alt="M-Pesa Gateway: an M-Pesa STK Push gateway that treats every callback as untrusted, with a live inspector. 142 tests."></a>
<a href="https://github.com/Victor-Wambua/daraja-php"><img src="assets/open-daraja-php.svg" width="49%" alt="daraja-php: an M-Pesa Daraja client with a mock server. 279 tests."></a>
</p>
<p>
<a href="https://github.com/Victor-Wambua/chama-ledger"><img src="assets/open-chama-ledger.svg" width="49%" alt="Chama Ledger: books for chamas, with a double-entry ledger. 173 tests."></a>
<a href="https://github.com/Victor-Wambua/mpesa-ledger"><img src="assets/open-mpesa-ledger.svg" width="49%" alt="mpesa-ledger: a private, local-first M-Pesa SMS ledger. 235 tests."></a>
</p>
<p>
<a href="https://github.com/Victor-Wambua/clinic-queue"><img src="assets/open-clinic-queue.svg" width="49%" alt="ClinicQueue: queue and appointments for small clinics. 254 tests."></a>
<a href="https://github.com/Victor-Wambua/authkit"><img src="assets/open-authkit.svg" width="49%" alt="Authkit: a self-hostable auth service with rotating refresh tokens. 264 tests."></a>
</p>

<details>
<summary><b>The other fifteen</b></summary>

| Build | What it does | Look |
|---|---|---|
| [**tiketi**](https://github.com/Victor-Wambua/tiketi) | Seat booking that cannot double-book a seat, with signed QR tickets and an offline gate scanner. | [Case study](https://github.com/Victor-Wambua/tiketi/blob/main/docs/CASE-STUDY.md) |
| [**duka-storefront**](https://github.com/Victor-Wambua/duka-storefront) | Mobile-first shop with an M-Pesa STK push checkout built as a tested state machine. | [Live demo](https://victor-wambua.github.io/duka-storefront/) · [Case study](https://github.com/Victor-Wambua/duka-storefront/blob/main/docs/CASE-STUDY.md) |
| [**duka-admin**](https://github.com/Victor-Wambua/duka-admin) | Shop back-office: orders, stock ledger, M-Pesa payment matching and an end-of-day close. | [Case study](https://github.com/Victor-Wambua/duka-admin/blob/main/docs/CASE-STUDY.md) |
| [**kikao**](https://github.com/Victor-Wambua/kikao) | Realtime chat for unreliable networks: offline-first, exactly-once delivery. | [Case study](https://github.com/Victor-Wambua/kikao/blob/main/docs/CASE-STUDY.md) |
| [**stockroom**](https://github.com/Victor-Wambua/stockroom) | Offline stock-taking: scan, count and merge several phones without a server. | [Live demo](https://victor-wambua.github.io/stockroom/) · [Case study](https://github.com/Victor-Wambua/stockroom/blob/main/docs/CASE-STUDY.md) |
| [**maktaba**](https://github.com/Victor-Wambua/maktaba) | School library desk, with fines that follow the school calendar. | [Case study](https://github.com/Victor-Wambua/maktaba/blob/main/docs/CASE-STUDY.md) |
| [**shule-timetable**](https://github.com/Victor-Wambua/shule-timetable) | Clash-free school timetables from a constraint solver, changing few lessons when a teacher leaves. | [Sample timetables](https://victor-wambua.github.io/shule-timetable/) · [Case study](https://github.com/Victor-Wambua/shule-timetable/blob/main/docs/CASE-STUDY.md) |
| [**fundi-finder**](https://github.com/Victor-Wambua/fundi-finder) | Marketplace for local artisans, where a review needs a code from a real job. | [Case study](https://github.com/Victor-Wambua/fundi-finder/blob/main/docs/CASE-STUDY.md) |
| [**mama-mboga**](https://github.com/Victor-Wambua/mama-mboga) | Greengrocer ordering, with a parser for pasted WhatsApp orders and a credit ledger. | [Case study](https://github.com/Victor-Wambua/mama-mboga/blob/main/docs/CASE-STUDY.md) |
| [**jibu**](https://github.com/Victor-Wambua/jibu) | English and Swahili FAQ engine that answers only from approved content. | [Case study](https://github.com/Victor-Wambua/jibu/blob/main/docs/CASE-STUDY.md) |
| [**msingi-ui**](https://github.com/Victor-Wambua/msingi-ui) | 15 accessible web components with design tokens and an axe-tested suite. | [Live docs](https://victor-wambua.github.io/msingi-ui/) · [Case study](https://github.com/Victor-Wambua/msingi-ui/blob/main/docs/CASE-STUDY.md) |
| [**algorithm-atlas**](https://github.com/Victor-Wambua/algorithm-atlas) | Step-through visual atlas of 14 algorithms, working offline. | [Live demo](https://victor-wambua.github.io/algorithm-atlas/) · [Case study](https://github.com/Victor-Wambua/algorithm-atlas/blob/main/docs/CASE-STUDY.md) |
| [**dockerfile-doctor**](https://github.com/Victor-Wambua/dockerfile-doctor) | Dockerfile and compose linter with 62 rules, SARIF output and a GitHub Action. | [Playground](https://victor-wambua.github.io/dockerfile-doctor/) · [Case study](https://github.com/Victor-Wambua/dockerfile-doctor/blob/main/docs/CASE-STUDY.md) |
| [**devbox-bootstrap**](https://github.com/Victor-Wambua/devbox-bootstrap) | Idempotent macOS dev-machine setup with plan, apply and doctor commands. | [Docs](https://victor-wambua.github.io/devbox-bootstrap/) · [Case study](https://github.com/Victor-Wambua/devbox-bootstrap/blob/main/docs/CASE-STUDY.md) |
| [**donor-retention-lab**](https://github.com/Victor-Wambua/donor-retention-lab) | Lapse-risk analysis for nonprofit donors, on synthetic data. | [Sample report](https://victor-wambua.github.io/donor-retention-lab/) · [Case study](https://github.com/Victor-Wambua/donor-retention-lab/blob/main/docs/CASE-STUDY.md) |

</details>

## Selected work

<a href="https://github.com/Victor-Wambua/case-studies/blob/main/studies/sir-victor-cafe.md"><img src="assets/sir-victor-cafe-3.svg" width="100%" alt="Sir Victor Cafe: software for a cybercafe. Customer PCs stay locked until a session starts, every payment is recorded, and the owner runs the café from a phone, with signed updates and remote desktop. C# and .NET 10, 203 tests."></a>

**Sir Victor Cafe**, my biggest build so far: **[try the demo](https://victor-wambua.github.io/victor-portfolio/demos/sir-victor-cafe.html)** (made-up data, runs in the browser) · **[case study](https://github.com/Victor-Wambua/case-studies/blob/main/studies/sir-victor-cafe.md)**

<p>
<img src="assets/loan-portal-3.svg" width="49%" alt="Loan Portal: a full loan book on Google Apps Script. Live.">
<img src="assets/approval-portal-3.svg" width="49%" alt="Approval Portal: payment requests and approvals for Google Workspace. Pilot.">
</p>
<p>
<img src="assets/schoolpress-3.svg" width="49%" alt="SchoolPress: a reusable WordPress block theme for schools.">
<img src="assets/ozon-fix-3.svg" width="49%" alt="Ozon Fix: a lead-generation WordPress theme for a refrigeration firm.">
</p>

## Salesforce for a nonprofit (NPSP)

I build and run the Salesforce org for a children's charity in Kenya and its US fundraising arm. I've merged 69 pull requests there. Every change gets a test deploy in CI before merge, then deploys to the sandbox automatically.

<p>
<img src="assets/stripe-salesforce-3.svg" width="49%" alt="Stripe to Salesforce: card payments close the right NPSP donation and send the right thank-you email. Sandbox, phase 0.">
<img src="assets/staff-attendance-3.svg" width="49%" alt="Staff Attendance and Staff Portal: check in and out with location checks, corrections with admin approval.">
</p>
<p>
<img src="assets/donor-comms-3.svg" width="49%" alt="Sponsor and donor emails: bulk email with test mode, scheduled sends, branded unsubscribe pages.">
<img src="assets/npsp-health-3.svg" width="49%" alt="NPSP data and org health: nightly DLRS roll-ups, donation and GAU automation, CI checks.">
</p>

## Automation & AI

I build AI agents and scheduled automations that do the follow-up work. They follow the same rules as my finance systems: they only read by default, test their data before publishing, and send nothing without approval.

<img src="assets/worktrail-3.svg" width="100%" alt="WorkTrail: from meeting promises to verified delivery. Records meetings, finds proof the work was done, drafts cited reports, and asks before acting.">

<p>
<img src="assets/it-desk-3.svg" width="49%" alt="Self-refreshing IT Desk: a Basecamp-fed dashboard that a scheduled agent checks, rebuilds and republishes twice a day.">
<img src="assets/usage-intel-3.svg" width="49%" alt="AI usage intelligence: usage and cost tracking for a ten-person Claude team, with a web dashboard, terminal tool and Claude Code command.">
</p>
<p>
<img src="assets/inbox-3.svg" width="49%" alt="Inbox Command Center: a morning briefing and action queue built from Gmail, with reply drafts for review.">
<img src="assets/mpesa-desk-3.svg" width="49%" alt="M-Pesa Sorting Desk: SMS receipts sorted on a shared desk, then imported into expenses in one go.">
</p>

## How I work

- **Rules written down first.** Every money rule is agreed and numbered before it's coded.
- **Tested, then shipped.** Every change goes through a pull request and CI before it deploys.
- **A record of every change.** Every save is logged, and every change can be traced to who made it and why.
- **Guides for real users.** Each app ships with a plain-language guide that has screenshots, plus a change log.

## Stack

![Salesforce](https://img.shields.io/badge/Salesforce-Apex_·_LWC_·_Flow_·_NPSP-14213D?style=flat-square) ![Payments](https://img.shields.io/badge/Payments-M--Pesa_·_Flutterwave_·_Stripe-14213D?style=flat-square) ![Apps Script](https://img.shields.io/badge/Google_Apps_Script-JavaScript_·_Node-14213D?style=flat-square) ![PHP](https://img.shields.io/badge/PHP-Laravel_·_WordPress-14213D?style=flat-square) ![TypeScript](https://img.shields.io/badge/TypeScript-Node_·_React-14213D?style=flat-square) ![Python](https://img.shields.io/badge/Python-FastAPI_·_SQLite-14213D?style=flat-square) ![CI](https://img.shields.io/badge/CI-GitHub_Actions_·_SFDX-14213D?style=flat-square)

**Next:** Salesforce Administrator and Platform Developer I certifications.  
**Open to:** payment integrations and nonprofit tech projects.

**Reach me:** [victorwambua004@gmail.com](mailto:victorwambua004@gmail.com) · [LinkedIn](https://www.linkedin.com/in/victor-wambua) · [Portfolio](https://victor-wambua.github.io/victor-portfolio/) · [Case studies](https://github.com/Victor-Wambua/case-studies) · [Download CV (PDF)](https://victor-wambua.github.io/victor-portfolio/assets/cv/Victor-Wambua-CV.pdf)
