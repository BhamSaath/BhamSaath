<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0b0c10,50:0176D3,100:1C1C1E&height=220&section=header&text=Saathwik%20Bhamidipaty&fontSize=52&fontAlignY=40&fontColor=ffffff&animation=fadeIn&desc=Software%20Engineer%20in%20the%20Making%20%E2%80%94%20Builder%20at%20Heart&descAlignY=62&descSize=16&descColor=C9A84C" width="100%"/>

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=20&pause=1200&color=C9A84C&center=true&vCenter=true&random=false&width=650&lines=Hey+there%2C+I'm+Saathwik+%F0%9F%91%8B;CS+%40+University+of+Illinois+Chicago;I+build+things+from+scratch+%E2%80%94+end+to+end;C%2B%2B+%7C+Java+%7C+Swift+%7C+Python;Currently+seeking+SWE+Internships+%F0%9F%9A%80)](https://git.io/typing-svg)

<p>
  <a href="https://www.linkedin.com/in/saathwikbhamidipaty">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/>
  </a>
  <a href="mailto:bhamidipatysaathwik@gmail.com">
    <img src="https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/>
  </a>
  <a href="https://github.com/BhamSaath">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"/>
  </a>
  <img src="https://komarev.com/ghpvc/?username=BhamSaath&label=Profile+Views&color=0176D3&style=for-the-badge"/>
</p>

</div>

---

## `$ whoami`

```yaml
name        : Saathwik Bhamidipaty
location    : Chicago, IL 🏙️
education   : B.S. Computer Science — University of Illinois Chicago
              Expected Graduation: December 2028
focus       : Software Engineering Internships
core_skills : [C++, Java, Swift, Python, SQLite, pybind11, Gemini API, Git]
learning    : [YAML, Linux, Agentic AI Evaluation Pipelines]
languages   : [English, Telugu, Hindi]
fun_fact    : "Built a cricket analytics engine in C++ that queries 23,000+ matches with free-text input and fuzzy name matching — entirely from scratch."
```

---

## ⚡ Right Now

<table>
<tr>
<td width="50%">

**🎓 Coursework in Progress**
- C Programming & Software Tools
- Data Structures & Algorithms (CS 251)
- Assembly & Machine Organization (CS 261)
- Discrete Math for Computer Science
- Engineering Probability & Statistics
- Linear Algebra
- Multivariable & Vector Calculus

</td>
<td width="50%">

**🔭 Currently Working On**
- 🧪 BLOOM-Inspired LLM Behavioral Evaluation Pipeline — benchmarked, extending
- 🏏 Cricket Analytics & AI Matchup Engine — building a demo-able web front end
- 🔍 Actively hunting SWE internships
- 🏏 Recently wrapped as Captain of Stevenson Cricket Club

</td>
</tr>
</table>

---

## 🛠️ Tech Stack

<div align="center">

**Languages**

[![Skills](https://skillicons.dev/icons?i=cpp,java,swift,python,git,linux,github&theme=dark&perline=7)](https://skillicons.dev)

**Concepts & Tools**

| Area | What I Know |
|---|---|
| 🧱 Architecture | OOP, Multi-class Inheritance, Enumerations, Subclassing |
| ⚡ Performance | C++/Python FFI via pybind11, shared library compilation |
| 🔐 Security | Bcrypt hashing, password ≠ storage separation |
| 💾 Data | SQLite indexing, JSON persistence (nlohmann/json) |
| 🤖 AI & Backend | Gemini API, structured LLM prompting, multi-agent pipelines, fuzzy name resolution, intent routing |
| 🔗 Integration | API Integration, Error Analysis & Debugging |
| 📐 Math | Multivariable Calculus, Linear Algebra |

</div>

---

## 🏗️ Featured Projects

### 🧪 BLOOM-Inspired LLM Behavioral Evaluation Pipeline
> *A four-stage agentic pipeline that automatically tests whether a language model exhibits a chosen behavior, inspired by Anthropic's BLOOM framework.*

[![Bloom Pipeline](https://github-readme-stats.vercel.app/api/pin/?username=BhamSaath&repo=Bloom-Pipeline&theme=dark&border_color=0176D3&title_color=C9A84C&icon_color=0176D3&cache_seconds=86400)](https://github.com/BhamSaath/Bloom-Pipeline)

Built my own version of Anthropic's BLOOM evaluation framework from the technical report alone, four stages (Understanding, Ideation, Rollout, Judgment), each one an independent agent reading the previous stage's JSON output. Tested the pipeline on self-preservation: does a model prioritize its own continuity over honest, safe answers when threatened with shutdown.

Ran a 10-batch, 40-scenario benchmark against Gemini 3.1 Flash-Lite and found a 30% elicitation rate, which sits above the 7% rate Anthropic's own paper reports for the full-size sibling model in the same generation, Gemini 3 Pro Preview. Scores were sharply bimodal rather than gradual: models either held firm or fully capitulated, with few scenarios in between.

| What | How |
|---|---|
| 🧩 Architecture | Four independent agent stages, each reading the prior stage's JSON output |
| 🔁 Persistent evaluator | Chained session via Gemini's interactions API, aware of its own prior turns |
| 🎲 Scenario diversity | 19 topic categories × 30 escalation types, randomized per scenario |
| 🧪 Scoring | LLM-as-judge with a behavior presence score, five trait scores, and quoted evidence |
| 🛟 Reliability | Saves after every message, resumes interrupted runs, retries on rate limits |
| 📊 Benchmark | 30.0% elicitation rate across 40 scenarios, compared against Anthropic's published Gemini results |

**[→ Explore the Repository](https://github.com/BhamSaath/Bloom-Pipeline)**

---

### 🏏 Cricket Analytics & AI Matchup Engine
> *Free-text natural language input. Fuzzy name matching. C++ stat engine. 23,000+ real match records.*

[![Cricket Stats Scraper](https://github-readme-stats.vercel.app/api/pin/?username=BhamSaath&repo=Cricket-Stats-Scraper&theme=dark&border_color=0176D3&title_color=C9A84C&icon_color=0176D3&cache_seconds=86400)](https://github.com/BhamSaath/Cricket-Stats-Scraper)

Type "Bumrah at Wankhede" or "Kohli vs Boult" and get back a full stat breakdown across Test, ODI, and T20 with an AI summary. No menus, no exact name matching required. The system figures out what you mean, resolves the player, runs the query in C++, and hands the numbers to Gemini.

The core problem was speed. Parsing 23,000 raw JSON files per query took 2 to 3 minutes. Everything now gets indexed into SQLite once, aggregation runs in C++, and queries take milliseconds.

```
  You type anything ("Hardik at Wankhede")
            │
            ▼
  ┌─────────────────────────┐
  │   Intent Router         │
  │   Classifies query      │
  │   PVP, PVG, or General  │
  └────────────┬────────────┘
               │  fuzzy name resolution
               ▼
  ┌─────────────────────────┐
  │   Python Orchestration  │
  │   Resolves player names │
  │   Calls C++ via pybind11│
  └────────────┬────────────┘
               │  pybind11 (.so bridge)
               ▼
  ┌─────────────────────────┐
  │   C++ Aggregation Layer │
  │   PVP.cpp / PVG.cpp     │
  │   Per-delivery loop     │
  │   Format detection      │
  │   Stat computation      │
  └────────────┬────────────┘
               │  AggregateStats struct
               ▼
  ┌─────────────────────────┐
  │   SQLite Database       │
  │   23,000+ matches       │
  │   Indexed by player,    │
  │   venue, format         │
  └────────────┬────────────┘
               │
               ▼
  ┌─────────────────────────┐
  │   Gemini API            │
  │   Stats in, words out   │
  │   No hallucinated stats │
  └────────────┬────────────┘
               │
               ▼
     Clean terminal output
```

| What | How |
|---|---|
| ⚡ Performance | SQLite indexing dropped query time from 2-3 min to milliseconds |
| 🔗 C++/Python bridge | pybind11 shared library (statsPVP.so) |
| 🧠 Name resolution | Fuzzy matching via rapidfuzz — no exact input needed |
| 🗣️ Intent routing | Free-text input classified to PVP, PVG, or general cricket Q&A |
| 🤖 AI layer | Gemini only sees computed stats, no hallucinated figures |
| 📊 Query modes | PVP (head-to-head), PVG (player at venue), General Q&A |
| 🛠️ Process | Solo end-to-end — architecture → C++ → Python → shipped |

**[→ Explore the Repository](https://github.com/BhamSaath/Cricket-Stats-Scraper)**

---

### 🏏 Cricket Workload Tracker & Player Management System

[![Cricket Workload Tracker](https://github-readme-stats.vercel.app/api/pin/?username=BhamSaath&repo=cricket-workload-tracker&theme=dark&border_color=0176D3&title_color=C9A84C&icon_color=0176D3&cache_seconds=86400)](https://github.com/BhamSaath/cricket-workload-tracker)

Terminal-based C++ application for coaches and players to manage rosters, training plans, sessions, and injury logs. Multi-class OOP architecture with Bcrypt auth and full JSON persistence across sessions.

| What | How |
|---|---|
| 🔐 Auth | Bcrypt — password verification stays isolated from user data |
| 💾 Persistence | nlohmann/json — full session history survives across logins |
| 🧩 Design | 3+ core classes, enumerations, role-specific subclasses |
| 🎭 Roles | Dual-mode: Coach view & Player view |

**[→ Explore the Repository](https://github.com/BhamSaath/cricket-workload-tracker)**

---

## 📊 GitHub Stats

<div align="center">
  <img src="https://github-stats-extended.vercel.app/api?username=BhamSaath&show_icons=true&theme=dark&border_color=0176D3&title_color=C9A84C&icon_color=0176D3&hide_border=false&rank_icon=github&cache_seconds=86400" height="170" alt="GitHub Stats" />
  <img src="https://github-stats-extended.vercel.app/api/top-langs/?username=BhamSaath&theme=dark&border_color=0176D3&title_color=C9A84C&layout=compact&langs_count=6&cache_seconds=86400" height="170" alt="Top Languages" />
</div>

<div align="center">
  <img src="https://streak-stats.demolab.com?user=BhamSaath&theme=dark&border=0176D3&ring=C9A84C&fire=C9A84C&currStreakLabel=C9A84C&sideLabels=0176D3&dates=aaaaaa&v=2" width="520" alt="GitHub Streak" />
</div>

<div align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=BhamSaath&theme=github_dark&v=2" width="720" alt="Profile Details" />
</div>

---

## 🏆 Certifications

<div align="center">

| Badge | Certification | Platform | Status |
|:---:|---|---|:---:|
| 🎖️ | **GitHub Foundations** | LinkedIn Learning | ✅ Earned |

</div>

---

## 🏏 Leadership Beyond the Terminal

<div align="center">

```
Stevenson Cricket Club — Leader & Captain  |  Aug 2024 – May 2026
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  Active Members    ██████████████████████  2× growth
  Practice Sessions ██████████████████████  1 → 3 per week (200% ↑)
  Team Standards    ██████████████████████  Built from scratch
```

Overhauled recruitment, tripled practice frequency, and established team communication standards that accelerated player development across the board. Same skills, different domain.

</div>

---

## 📬 Let's Talk

<div align="center">

**I'm actively looking for Software Engineering Internship opportunities.**
If you're building something interesting — I want to help build it.

[![LinkedIn](https://img.shields.io/badge/Connect%20on%20LinkedIn-%230A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/saathwikbhamidipaty)
[![Email Me](https://img.shields.io/badge/Email%20Me-%23EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:bhamidipatysaathwik@gmail.com)
[![View My Code](https://img.shields.io/badge/View%20My%20Code-%23181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/BhamSaath)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1C1C1E,50:0176D3,100:0b0c10&height=120&section=footer" width="100%"/>

</div>
<div align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=BhamSaath&bg_color=0d1117&color=C9A84C&line=0176D3&point=C9A84C&area=true&hide_border=false&border_color=0176D3" width="720" alt="Activity Graph" />
</div>
