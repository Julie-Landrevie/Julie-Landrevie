# Julie Landrevie
### Data & sport science engineer · Football performance

*Data, video and sport science in football, women's football first.*

[![Site](https://img.shields.io/badge/Portfolio-julie--landrevie.github.io-0d8f84?style=flat-square)](https://julie-landrevie.github.io/)
[![Notion](https://img.shields.io/badge/Details-Notion_(in_French)-black?style=flat-square&logo=notion)](https://notion.so/julie-landrevie)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Julie_Landrevie-0A66C2?style=flat-square&logo=linkedin)](https://linkedin.com/in/julie-landrevie)
[![Email](https://img.shields.io/badge/Email-julie.landrevie%40free.fr-EA4335?style=flat-square&logo=gmail)](mailto:julie.landrevie@free.fr)

---

## About me

After more than 4 years in consulting, including an assignment for the **Paris 2024 Olympic Games**, I am moving into data, video and performance analysis in football.

It is not a complete change of direction. The logic is the same: **understand complex systems, find what matters, and make it usable**. Except that today, the playing field is a green rectangle and the 22 players moving on it.

Certified in **Sports Analytics** (University of Michigan) and **Video & Data Analysis in Sport** (Université de Lorraine), I work with both code (Python, R, StatsBomb, SkillCorner, GPS) and video (certified in Dartfish and Once Sport; Nacsport in progress).

> What sets me apart: I do both. Data **and** video. Numbers **and** images. It is rare, and it is deliberate.

---

## ⭐ Flagship project — Load monitoring in elite women's football

> **A sport scientist's daily work, from raw data to the staff dashboard.**

A complete R pipeline that monitors internal and external load over two seasons of two Norwegian top-division women's teams (**SoccerMon** open data: 50 players, daily questionnaires and 10,075 GPS files at 10 Hz, ~99 GB).

- **Quality control first**: a day with no report is recorded as 0 (rest and missing entry look the same) → no alert below 70% of documented days
- **Alerts a staff can use**: from about 1 day in 5 on alert to 13–16 episodes per player per year
- **Ratio and absolute values**: for the same ACWR of 0.8, acute load ranges from 189 to 379 AU/day; in 94% of high-intensity running spikes, the sRPE ACWR stays below the threshold
- **Return to play**: gradual return after an individual absence (59% → 76% → 100% in 3 weeks), 148% of the previous load from week 1 after a team break, acceleration-speed profile measured in training (Morin et al.)
- **Women-specific thresholds** (SkillCorner): 67% of days include sprinting above 23 km/h, against 44% with the men's threshold of 25 km/h
- **Starters and non-starters** (exploratory): compared with herself, a player who does not start covers half the sprint distance over the match cycle (ratio 0.50, 95% CI 0.34 to 0.78), and the following training sessions do not make up for it (distance ×1.02)

**Stack:** R · tidyverse · ggplot2 · arrow · R Markdown · JavaScript · Plotly · GitHub Pages

[![Dashboard](https://img.shields.io/badge/▶_Dashboard-GitHub_Pages-0d8f84?style=flat-square&logo=github)](https://julie-landrevie.github.io/womens-football-load-monitoring/)
[![Code](https://img.shields.io/badge/Code-GitHub-181717?style=flat-square&logo=github)](https://github.com/Julie-Landrevie/womens-football-load-monitoring)

---

## 🤖 AI project — Laws of the Game assistant, with its evaluation

> **Does a language model answer better with the official text? And how do we measure it?**

A question-answering assistant on the **IFAB 2026/27** booklet (276 pages): PDF split law by law with quality control, document retrieval (RAG, BM25 written by hand), answers generated with the Mistral API and a mandatory citation of the law. Above all, an **evaluation grid of 40 questions**: accuracy, right law cited, justified refusals, retrieval recall, and human review of disputed cases.

- **Without the booklet**: 22% wrong answers, although the model cites a law in 97% of cases (for example, the old 6-second rule for the goalkeeper)
- **With the booklet**: no wrong answer; the 2026/27 changes handled 3 times out of 3 (0 out of 3 without it)
- **v1 → v2**: error analysis pointed to retrieval as the weak link; once fixed, 94% correct answers (81% in v1) and 3% refusals (19% in v1)
- **Automatic judge checked**: its 3 "wrong" verdicts were all overturned when checked against the official text

**Stack:** Python · pypdf · BM25 · Mistral API · unittest (17 tests)

[![Code](https://img.shields.io/badge/Code_and_results-GitHub-181717?style=flat-square&logo=github)](https://github.com/Julie-Landrevie/lois-du-jeu-ia)

---

## 📏 Vestiaire — women-specific thresholds and a monitoring tool for staffs

> **Do men's sprint thresholds hide some players?**

The speed thresholds published by **SkillCorner** (sprint > 23 km/h, acceleration > 2.7 m/s² for women; 25 km/h and 3 m/s² for men), applied to the SoccerMon GPS data. The thresholds are SkillCorner's; the calculations on SoccerMon are mine.

- **43% → 15%** of match sessions with no sprint at all, men's then women's thresholds
- **16 → 69 m** of sprinting per match (median)
- **0.96** rank correlation between the two rankings: the gain is individual, the order of the players changes little
- Prototype of a monitoring tool designed for a staff

**Stack:** Python · pandas · unittest

[![Code](https://img.shields.io/badge/Code_and_results-GitHub-181717?style=flat-square&logo=github)](https://github.com/Julie-Landrevie/vestiaire-metrics)

---

## ⚖️ Comparing players on equal opportunities

> **Does a player's ranking change once we account for her playing time, her team's possession and her opponents?**

634 matches from four women's leagues in 2023/24 (WSL, Frauen-Bundesliga, Liga F, Serie A — StatsBomb Open Data).

- **×1.33** pressures per minute for a substitute, compared with herself as a starter in the same match window (200 players)
- **34%** of players clearly change rank in pressures between "per 90" and "per opponent possession"
- **No way of counting pressures is neutral**: per 90 penalises players from dominant teams (−0.33), per possession favours them (+0.30), even when corrected by zone (+0.37)
- An app to compare two players under the chosen normalisation

**Stack:** Python · pandas · bootstrap · Streamlit · Altair · pytest

[![App](https://img.shields.io/badge/▶_App-Streamlit-0d8f84?style=flat-square&logo=streamlit)](https://womens-football-opportunity.streamlit.app)
[![Code](https://img.shields.io/badge/Code-GitHub-181717?style=flat-square&logo=github)](https://github.com/Julie-Landrevie/womens-football-opportunity)

---

## 🧱 Analytics Cup 2.0 (SkillCorner × PySport) — highline

> **Should a team push its defensive line up when the ball carrier is free?**

On SkillCorner's 20 open tracking matches (A-League 2024/25), I measure what a higher line brings (shots created within 15 s) and what it costs (shots conceded), situation by situation, with its uncertainty, and turn it into an open decision tool for a staff.

- **Data checked first**: the camera follows the ball, and all 10 outfield players are detected in only 14% of moments; the position error is simulated for each line (median uncertainty 0.9 m)
- **Solid result**: the gap between a free and a pressed carrier, **−2.34 points** (95% CI −3.34 to −1.42), in both halves of the data and across the 9 variants of my choices. A higher line pays when the carrier is pressed (+1.43) and tends to cost when he is free (−0.90, a tendency)
- **What is not established, written in the README**: association and not causation, 20 matches, a result that rests on extrapolated positions, exploratory Body Pose
- Protocol published before the results, decision log, CI on 3 systems, API for your own tracking data

**Stack:** Python · pandas · bootstrap by match · SkillCorner open data (tracking, Game Intelligence, Body Pose) · pytest · GitHub Actions

[![Code](https://img.shields.io/badge/Code_and_README-GitHub-181717?style=flat-square&logo=github)](https://github.com/Julie-Landrevie/highline)

---

## 🔬 Ten short studies on women's football

Ten questions, one repository, confidence intervals every time (StatsBomb Open Data; American Soccer Analysis for NWSL corners; Wikipedia for attendances).

| Study | Question | Key result |
|-------|----------|------------|
| **Set pieces** | Does women's football rely more on set pieces? | No: 39.8% of non-penalty xG on both sides (gap 0.0 points, 95% CI −1.3 to +1.3). The definition chosen matters more than gender (17% → 50%) |
| **Penalties** | Where do women shoot, and how often do they score? | 45% aim low, to the goalkeeper's right; 60.9% scored in shoot-outs against 76.2% in matches. To predict the direction, the baseline to beat is 55%, not 33% |
| **Reliability of statistics** | How many minutes before a per-90 statistic is reliable? | 22 statistics out of 24 are reliable over a WSL season; blocks need 2,026 minutes. As reliable as in men's football for the same minutes |
| **Top-quarter test** | Are intense styles more common among women? (SCOUTED × SkillCorner method) | 39% of WSL players beat the Premier League's top 25% in pressures, 4% in aerial duels; the men's control stays between 20 and 28% |
| **Liga F by phase** | Does passing more per minute of possession mean winning more? | From one match to the next, no (−0.14). Between teams, a lead to confirm: +0.56 on 16 teams (95% CI −0.05 to +0.85) |
| **Five leagues** | Does style belong to the league or to the team? | To the team: the league explains 0 to 15% of the differences (62 teams). Passing more than usual does not bring more points (−0.10, 95% CI −0.14 to −0.05) |
| **Big stadium** | In the WSL, what changes when a match is played in the men's stadium? | Almost five times the crowd (×4.7, 95% CI ×3.9 to ×5.7). No visible change on the pitch once opponents are accounted for, but the uncertainty remains wide. And no visible rise afterwards at the usual ground (×0.90, 95% CI ×0.77 to ×1.04) |
| **Corners** | What can we trust after one season? | How a team takes its corners that season (share played short: reliability 0.74), not what they bring (0.54 at best). Goals from corners do not repeat the following season (link of 0.06, NWSL 2017–2026). And playing short brings less: −1.1 xG per 100 corners (95% CI −1.7 to −0.5) |
| **Defensive actions** | Count them or give them a value? And is it right? | Counting becomes reliable sooner, in all eight seasons tested (about 840 minutes, against 4,580 for net value). But more actions is not better defending: defenders selected for their national team make fewer (−0.45 standard deviations, 95% CI −0.69 to −0.20). Better to compare them with what her zones ask for, keeping the level of the club in mind |
| **Changing club** | Which statistics follow a player who leaves? | Her completed passes mostly take the level of her new team (0.82 on a 0-to-1 scale, 95% CI 0.67 to 0.98), and so do her carries (0.72). For dribbles, tackles and duels, the team's level matters little. My prediction (passing follows the player better than defending) is not confirmed |

**Stack:** Python · pandas · bootstrap · Wilson intervals · Spearman-Brown · pytest

[![Code](https://img.shields.io/badge/Code_and_results-GitHub-181717?style=flat-square&logo=github)](https://github.com/Julie-Landrevie/womens-football-studies)

---

## 🗂️ All projects

| Project | Description | Stack | Link |
|---------|-------------|-------|------|
| ⚖️ **Load monitoring — women's football** | Internal and external load, GPS, alerts, return to play, women-specific thresholds — SoccerMon | R · arrow · Plotly | [Dashboard ↗](https://julie-landrevie.github.io/womens-football-load-monitoring/) |
| 📏 **Vestiaire** | Women-specific sprint thresholds (SkillCorner) on SoccerMon GPS data: 43% → 15% of match sessions with no sprint | Python · pandas | [Code ↗](https://github.com/Julie-Landrevie/vestiaire-metrics) |
| 🎲 **End-of-season simulator** | Title, Europe, survival: 20,000 season endings for four women's leagues (France, England, Spain, Germany), updated twice a week | Python · Poisson · Streamlit · GitHub Actions | [Live ↗](https://womens-league-simulator.streamlit.app) |
| ⚖️ **Equal opportunities** | Ranking players per minute, per possession, per match window — 4 women's leagues | Python · Streamlit · Altair | [Live ↗](https://womens-football-opportunity.streamlit.app) |
| 🔬 **Ten short studies** | Set pieces, penalties, reliability of statistics, top-quarter test, Liga F by phase, style of five leagues, big stadium, corners, defensive actions, changing club | Python · bootstrap · pytest | [Code ↗](https://github.com/Julie-Landrevie/womens-football-studies) |
| 🧱 **highline (Analytics Cup 2.0)** | Pushing the defensive line up depending on the ball carrier: gain and cost in shots, with uncertainty — SkillCorner tracking | Python · bootstrap · Body Pose | [Code ↗](https://github.com/Julie-Landrevie/highline) |
| 🤖 **AI assistant — Laws of the Game** | RAG on the IFAB 2026/27 booklet and an evaluation grid: 22% → 0% wrong answers with the official text | Python · BM25 · Mistral API | [Code ↗](https://github.com/Julie-Landrevie/lois-du-jeu-ia) |
| 🔍 **ScoutPro** | Interactive scouting — 621 women (4 leagues, 2023/24) and 6,560 men, separate reference groups, percentiles by position, data + video player card | Python · StatsBomb · Streamlit | [Live ↗](https://scoutpro-football.streamlit.app) |
| 🏃 **Physical Intensity & Tracking** | Distance covered, top speed, intensity zones — SkillCorner + Metrica Sports | Python · pandas · Plotly | [Live ↗](https://physical-tracking.streamlit.app) |
| 📊 **Tactical Dashboard** | Pass networks, xG, pressing, heatmaps — StatsBomb Open Data | Python · mplsoccer · Plotly | [Live ↗](https://tactical-dashboard-football.streamlit.app) |
| 🕸️ **Pass Network & Team Structure** | Pass networks, key players by centrality | Python · NetworkX · mplsoccer | [Live ↗](https://pass-network.streamlit.app) |
| 🎯 **xG & Shooting Profile** | Shot quality, shot maps, finisher profiles | Python · StatsBomb · mplsoccer | [Live ↗](https://xg-shooting-analysis.streamlit.app) |
| 🏆 **World Cup 2026 Predictor** | Poisson model + Monte Carlo (2,000 simulations) | Python · SciPy · Streamlit | [Live ↗](https://worldcup-2026-predictor.streamlit.app) |
| ⚽ **MPG Optimizer** | Fantasy football — linear programming under constraints (PuLP), MPG API × FBref | Python · PuLP · Streamlit | [Live ↗](https://mpg-optimizer.streamlit.app) |

---

## 📹 Video analysis

Data projects only tell part of the story.

**Once Sport**: 96 actions coded on the highlights of Manchester City – PSG, with my own coding panel (40 action types, 9 zones).

**Table tennis**: final of the 2025 French Championships coded point by point in Dartfish (151 points) — 62% of the winner's points won with the forehand, 91% in the 7th set.

**Dartfish**: coding of the Spanish Super Cup final (Real Madrid 2-5 FC Barcelona), goalkeeper positioning on cross-goal shots, and a training plan in 4 blocks (technical, physical, tactical, mental).

[![Video](https://img.shields.io/badge/▶_Watch_the_analysis-YouTube-FF0000?style=flat-square&logo=youtube)](https://youtu.be/QwjbEjAHlig)
[![Portfolio](https://img.shields.io/badge/Details-Portfolio-0d8f84?style=flat-square)](https://julie-landrevie.github.io/)

---

## 🛠️ Technical stack

```
Video analysis   │ Dartfish · Once Sport · Nacsport
Programming      │ Python · pandas · mplsoccer · Plotly · Streamlit
                 │ R · tidyverse · ggplot2 · R Markdown
Generative AI    │ RAG (BM25 retrieval) · Mistral API · evaluation (automatic judge + human review)
Statistics       │ bootstrap · Wilson intervals · Spearman-Brown · Poisson · Monte Carlo
Data sources     │ StatsBomb · SkillCorner (tracking, Game Intelligence, Body Pose) · Metrica Sports · SoccerMon (GPS) · FBref
Environment      │ Jupyter · Git · VS Code · GitHub Pages
```

---

## 🎓 Certifications

- 🎓 **Sports Analytics** — University of Michigan (Coursera)
- 🎓 **Video & Data Analysis in Sport** — Université de Lorraine
- ✅ **Dartfish Certified Analyst**
- ✅ **Once Sport Certified**
- 🔨 **Nacsport Certified** *(in progress)*

---

## 📬 Contact

I am open to any opportunity as a **data analyst**, in **data / AI applied to sport**, **video analysis**, **sport science** or **data scouting** — club, agency, data provider or federation.

**[julie.landrevie@free.fr](mailto:julie.landrevie@free.fr)** · **[Portfolio](https://julie-landrevie.github.io/)** · **[Notion](https://notion.so/julie-landrevie)** · **[LinkedIn](https://linkedin.com/in/julie-landrevie)**

---

<div align="center">
<sub>⚽ "Data without context is just noise. Context without data is just opinion."</sub>
</div>
