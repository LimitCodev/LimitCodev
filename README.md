<!--
  README.md is generated. Edit data/profile.json or templates/README.md.tmpl
  and run `python scripts/build.py`; this file is overwritten on every build.
-->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" width="860" alt="Alex Josue Ynocencio Callirgos, systems engineering student at Universidad Nacional del Callao. An i3 desktop on Arch Linux runs fastfetch: a dot portrait that turns into the Arch logo, 1593 contributions and 1392 commits in the past year, 23 public repositories and 4,823,780 bytes of source led by Dart, Rust, HTML.">
</picture>

Systems engineering student at **Universidad Nacional del Callao** (UNAC), Callao, Peru · 2024 - 2028.

Software developer at InfinitIA, an AI startup. I build data pipelines and real-time monitoring systems, and I harden the infrastructure they run on.

**Currently:** CTO of BlueTalk, an offline AAC app for autistic children (finalist, Jump Chile 2026).

<img src="https://visitor-badge.laobi.icu/badge?page_id=LimitCodev.LimitCodev&amp;left_color=%23555555&amp;right_color=%230969DA&amp;left_text=views" alt="Profile views"> <img src="https://img.shields.io/badge/Arch_Linux-1793D1?style=flat-square&amp;logo=archlinux&amp;logoColor=white" alt="Arch Linux"> <img src="https://img.shields.io/badge/Jump_Chile_2026-Top_10_finalist-0550AE?style=flat-square" alt="Jump Chile 2026: finalist, top 10 of 100+ teams"> <a href="https://drive.google.com/file/d/1hcyT9XxvSF03BhdMRCb-vInzagWpYaax/view?usp=sharing"><img src="https://img.shields.io/badge/Congress_of_Peru-Reto_Callao_Tech_2026-0550AE?style=flat-square" alt="Congress of the Republic of Peru: Reto Callao Tech 2026 certificate"></a>

---

## Featured work

### [BlueTalk](https://github.com/LimitCodev/BlueTalk)
**Finalist (top 10 of 100+ teams), Jump Chile 2026** · CTO, team of 5

Augmentative and alternative communication (AAC) app for autistic children: picture symbols, communication support and parental controls. Works fully offline, with no accounts.

- Android app in Flutter/Dart that works 100% offline
- 435 automated tests and a clean flutter analyze
- Rust API and CDN delivery on AWS

`Flutter` `Dart` `Rust` `AWS`

**Outcome:** Only team from Peru among the 10 finalists, Centro de Innovación UC Anacleto Angelini (Nov 2026). Public beta: https://bluetalk-beta.vercel.app

### [Detective del Perú](https://github.com/unac-team-challenges/nasa-challenge-backend)
**Global Nominee, NASA Space Apps Challenge 2026** · NASA data pipeline, team of 4

Climate trends for each region of Peru, built on NASA satellite data and served by a read-only API.

- Python pipeline for NASA POWER, GPM IMERG and MODIS NDVI across Peru's 25 regions
- Trend tests (Mann-Kendall, Sen's slope) with Benjamini-Hochberg correction
- Rain and vegetation grids served by a Rust (Axum) API

`Python` `Rust` `NASA POWER` `GPM IMERG`

**Outcome:** Nominated for global judging by the local event at Universidad Continental (Nov 2026). Galactic Problem Solver certificate. Live demo: https://detective-peru.vercel.app

<a href="https://drive.google.com/file/d/1v3pJnYQ9tnZe4jGnVTnXzSLfXxreu0ho/view"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/verified-dark.svg"><img src="assets/verified-light.svg" height="28" alt="Verified: open the Detective del Perú certificate"></picture></a>

### [Consumer credit demand](https://github.com/unac-team-challenges/dl2026-reto2-backend)
**Finalist, Data League 2026 (FIEECS, Universidad Nacional de Ingeniería)** · Team of 4

Model that estimates the share of each customer profile that will receive a consumer loan, and a web app that ranks who to call first.

- LightGBM model in Python, validated month by month
- FastAPI service that runs locally
- React and TypeScript call planner that works offline

`Python` `LightGBM` `FastAPI` `React`

**Outcome:** Got through the semifinal and competed in the Grand Final among 6 teams (Dec 2026).

### [ProofStep](https://github.com/unac-team-challenges/proofstep)
**Submitted to Codegeist 2026 (Atlassian)** · Open source, MIT

Atlassian Forge app that compares two versions of a Jira Automation rule and shows the exact case where they differ, or proves they do the same thing against its model.

- Three answers: same result, not the same, can't tell
- Eight fixed checks before a rule is turned on
- Never changes a rule in Jira

`TypeScript` `Atlassian Forge`

**Outcome:** Under evaluation. Page: https://unac-team-challenges.github.io/proofstep/

### [lsinstalled](https://github.com/LimitCodev/lanza)
**Linux inventory and audit CLI** · Author, open source, MIT

Reports what is installed on a Linux machine, what changed and which files were altered. Built for AI agents and scripts.

- One call gives path, package and version for every name
- Only reads files: never runs the programs it describes
- JSON output and exit codes for scripts

`Rust` `Linux`

**Outcome:** First release, 0.1.0, in progress.

### [VigiaCallao](https://github.com/LimitCodev/VigiaCallao)
**Finalist, Reto Callao Tech 2026 · Congress of the Republic of Peru** · Machine learning, team of 3

Control centre that watches the Port of Callao with real-time video analytics and pushes alerts to an operator console.

- YOLOv26 object detection with per-zone monitoring
- Flask + Socket.IO event stream to the operator console
- Flutter control centre over a REST + WebSocket backend

`Python` `Dart` `YOLOv26` `Flask`

**Outcome:** Certificate of recognition from the Science, Innovation and Technology Committee (CCIT), Congress of the Republic of Peru (Jul 2026)

<a href="https://drive.google.com/file/d/1hcyT9XxvSF03BhdMRCb-vInzagWpYaax/view?usp=sharing"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/verified-dark.svg"><img src="assets/verified-light.svg" height="28" alt="Verified: open the VigiaCallao certificate"></picture></a>

### [Chica del Clima](https://github.com/LimitCodev/2025_NASA_Space_Apps_Challenge)
**NASA Space Apps Challenge 2025** · Backend, team of 4

Air-quality dashboard that turns three official data sources into a risk score for people who are exposed to pollution.

- 3 APIs ingested and normalised (NASA TEMPO, OpenAQ, Open-Meteo)
- Tropospheric NO2, PM2.5 and AQI with 24 h forecasts
- Vulnerability scoring for at-risk groups by zone

`FastAPI` `JavaScript` `HTML` `CSS`

**Outcome:** Galactic Problem Solver certificate, NASA Space Apps Challenge (Oct 2025)

<a href="https://drive.google.com/file/d/1L6f8nJNxbonqMQjJrEAU1bTJpitkozWK/view?usp=sharing"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/verified-dark.svg"><img src="assets/verified-light.svg" height="28" alt="Verified: open the Chica del Clima certificate"></picture></a>

**Other credentials:** Participant, Torneo Peruano de Programacion — UPC (Jul 2025) · PMBOK 8th edition, foundational training — CIP (2026)

---

## Languages and tools

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/chart-dark.svg">
  <img src="assets/chart-light.svg" width="860" alt="Bar chart of source bytes by language across 23 public repositories: Dart 1,268,693, Rust 988,858, HTML 510,681, TypeScript 462,399, CSS 361,364, Python 315,231, JavaScript 304,357, Other 612,197. Total 4,823,780 bytes.">
</picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/stack-dark.svg"><img src="assets/stack-light.svg" width="860" alt="Toolbox. Languages: Python, TypeScript, JavaScript, SQL, Rust, Dart, C++, PHP; Web and mobile: FastAPI, Flask, Axum, React, Flutter, Tailwind CSS; Data and analytics: PostgreSQL, MySQL, BigQuery, Power BI; AI and vision: YOLOv26, LightGBM, NumPy, LLMs; Embedded and IoT: ESP32, MicroPython, Arduino; Cloud and DevOps: AWS, Terraform, GitHub Actions, Podman, Docker, Vercel, Linux."></picture>

---

## Connect

[LinkedIn](https://www.linkedin.com/in/alex-ynocencio) · [Portfolio](https://limitcodev.github.io/) · [YouTube](https://www.youtube.com/channel/UCVMM8TPjyRt4kkX1gCaPWoQ) · [HackerRank](https://www.hackerrank.com/profile/callirgos_josue1)

---

<sub>Generated by <code>scripts/build.py</code> from <code>data/profile.json</code> · banner 99.6 KB + chart 29.6 KB + stack 66.8 KB + verified 3.3 KB = 199.3 KB · 8 image requests · outlined text, no web fonts, no JavaScript · surfaces are GitHub Primer tokens so the panels have no edge to fade into · data from 2026-12-30, refreshed daily by GitHub Actions</sub>
