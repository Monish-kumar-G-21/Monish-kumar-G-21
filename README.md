<p align="center">
  <img src="assets/engineering-banner.svg" width="100%" alt="Monish Kumar G — Software Engineering | Full-stack development, Cloud, Applied AI | Integrated M.Tech, VIT Vellore, 2028">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/monish-kumar-g-6a3a1028b/"><strong>LinkedIn</strong></a>
  &nbsp; · &nbsp;
  <a href="https://monish-kumar-g-21.github.io/RuleReplay/"><strong>Try RuleReplay</strong></a>
  &nbsp; · &nbsp;
  <a href="https://github.com/Monish-kumar-G-21?tab=repositories"><strong>Repositories</strong></a>
</p>

I’m Monish, an **Integrated M.Tech student in Software Engineering at VIT Vellore** (2028). I’m looking for a **software engineering internship** focused on backend or full-stack development.

I work with teammates on distributed systems, developer tools and applied AI. I’m especially interested in how software handles changing requirements, conflicting evidence and failures.

## Featured projects

### [RuleReplay](https://github.com/Monish-kumar-G-21/RuleReplay) · Placement notice tracker

A recruiter lowers the CGPA cutoff from 8.0 to 7.5. Which students now qualify? RuleReplay applies the amendment, keeps earlier degree and backlog rules, and flags unclear wording for review. A local language model can summarise the evidence while a rule engine runs the checks.

In a test with 10,100 synthetic profiles, **250 more matched** after the cutoff changed. Select **Compare profiles** in the demo to reproduce the result.

`Python` `JavaScript` `SQLite` `BM25` `Ollama`

[Live demo](https://monish-kumar-g-21.github.io/RuleReplay/) · [Architecture and tests](https://github.com/Monish-kumar-G-21/RuleReplay/blob/main/DESIGN.md) · [Real notice case study](https://github.com/Monish-kumar-G-21/RuleReplay/blob/main/examples/real-case.md)

<details>
<summary>See the cutoff and deadline changes</summary>

<a href="https://monish-kumar-g-21.github.io/RuleReplay/">
  <img src="https://raw.githubusercontent.com/Monish-kumar-G-21/RuleReplay/main/docs/assets/desk.png" width="100%" alt="RuleReplay compares two notices and links each revised cutoff and deadline to its source line.">
</a>

</details>

### [ChronosFlow](https://github.com/Monish-kumar-G-21/ChronosFlow) · Distributed workflow engine

What happens when a worker crashes halfway through a task? ChronosFlow reassigns the task after its lease expires and prevents the old worker from committing a stale result. The dashboard shows each step of recovery.

In one three-worker benchmark, **all 1,000 jobs completed** with no missing or duplicate results. I partnered with [Mukesh](https://github.com/Mukesh-edits), the project maintainer.

`Python` `FastAPI` `PostgreSQL` `Redis` `Docker`

[System architecture](https://github.com/Monish-kumar-G-21/ChronosFlow#system-architecture) · [Test and benchmark report](https://github.com/Monish-kumar-G-21/ChronosFlow/blob/main/evidence/VERIFICATION.md) · [Original repository](https://github.com/Mukesh-edits/ChronosFlow)

<details>
<summary>See the worker and workflow dashboard</summary>

<a href="https://github.com/Monish-kumar-G-21/ChronosFlow">
  <img src="https://raw.githubusercontent.com/Monish-kumar-G-21/ChronosFlow/main/docs/screenshots/overview.jpg" width="100%" alt="ChronosFlow dashboard showing task execution, worker health and workflow progress.">
</a>

</details>

### [CampusResolve AI](https://github.com/Monish-kumar-G-21/CampusResolve-AI) · Campus maintenance

Five reports about one broken projector should create one repair job. Three separate breakdowns in the same room should prompt an inspection. CampusResolve links duplicate reports, tracks recurring faults and lets students confirm a repair or reopen the case.

The shared edition uses PostgreSQL row locks to prevent conflicting updates. The browser demo lets you try both roles with fictional cases.

`Java 21` `Spring Boot` `React` `PostgreSQL` `FastAPI` `Redis`

[Try the repair workflow](https://monish-kumar-g-21.github.io/CampusResolve-AI/) · [System design](https://github.com/Monish-kumar-G-21/CampusResolve-AI#how-it-works) · [Test runs](https://github.com/Monish-kumar-G-21/CampusResolve-AI/actions/workflows/verify.yml)

### [LabReady AI](https://github.com/Monish-kumar-G-21/LabReady-AI) · Developer environment checks

A lab requires JDK 21, but the terminal finds Java 17 and another process is using port 8080. LabReady shows which checks failed and what to try next. Run the Python checker locally to inspect your machine or simulate fixes with the browser sample.

[Try the setup check](https://monish-kumar-g-21.github.io/LabReady-AI/) · [Engineering notes](https://github.com/Monish-kumar-G-21/LabReady-AI/blob/main/DESIGN.md) · [Automated tests](https://github.com/Monish-kumar-G-21/LabReady-AI/actions/workflows/verify.yml)

## Applied AI and document tools

| Project | What it does |
| :--- | :--- |
| [**FoodWise AI**](https://github.com/Monish-kumar-G-21/FoodWise-AI) | Forecasts meal demand with a random forest and flags potential shortages or surplus portions for hostel kitchens. Built as a hackathon prototype. |
| [**SubmitCheck AI**](https://github.com/Monish-kumar-G-21/SubmitCheck-AI) | Checks submission files for missing notebooks, broken links and conflicting results across reports and slides. [Review a sample](https://monish-kumar-g-21.github.io/SubmitCheck-AI/) |
| [**NoticeLens AI**](https://github.com/Monish-kumar-G-21/NoticeLens-AI) | Compares dates, times and venues across announcements. Users confirm the source they trust before saving a reminder. [Compare two notices](https://monish-kumar-g-21.github.io/NoticeLens-AI/) |

## Software metrics and data science

| Project | What we built or tested |
| :--- | :--- |
| [**MetricLens**](https://github.com/Monish-kumar-G-21/MetricLens) | Connected software quality goals to measurable indicators and compared code complexity before and after refactoring. |
| [**TanNorm**](https://github.com/Monish-kumar-G-21/TanNorm) | Tested spelling normalisation on Tamil–English comments. Raw text performed best on the full synthetic dataset, while normalisation helped with smaller samples. |
| [**EEG classification**](https://github.com/Monish-kumar-G-21/BEED_Epileptic_Seizure_Detection) | Compared six neural network architectures across four classes using 8,000 EEG samples. |
| [**IPL data analysis**](https://github.com/Monish-kumar-G-21/IPL-Data-Analysis-R) | Analysed 17 seasons of cricket data in R and compared three match outcome models. |

## Engineering toolkit

- **Languages** · Java, Python, SQL, TypeScript, JavaScript, R
- **Applications and data** · Spring Boot, FastAPI, React, PostgreSQL, SQLite, Redis
- **Machine learning** · scikit-learn, TensorFlow, pandas
- **Cloud and delivery** · Microsoft Azure, Docker, GitHub Actions, Git

**Microsoft Certified: Azure Administrator Associate** (AZ-104)
