# ⚽ How to Deal with Messi Data 🐐🧹

> A DataCamp code-along exploring **football tracking data**, **event data**, and **AI agents** that clean up the mess — using the most-watched player in the sport as the centrepiece.

---

## 📖 Overview

Football data is **messy**. Lionel **Messi**'s data is the most-watched data in the sport. This project deals with both — and lets AI agents handle the boring 80% so we can focus on the football.

**The arc:** `expose the mess → clean it → hand it to an agent → say something a club would pay for.`

---

## 📂 Repository Structure

```
├── notebook.ipynb                    # 🧑‍💻 Student version — 6 TODO blanks to fill in
├── Solution notebook.ipynb           # ✅ Fully worked solution notebook
├── data/
│   └── 2017461_tracking.jsonl        # SkillCorner broadcast tracking data (~89 MB)
└── README.md                         # This file
```

---

## 📦 Two Open Datasets, Two Jobs

| Dataset | Source | Purpose |
|---------|--------|---------|
| **SkillCorner Open Data** | [github.com/SkillCorner/opendata](https://github.com/SkillCorner/opendata) | Broadcast tracking for A-League match: **Melbourne Victory FC vs Auckland FC** (match ID `2017461`). Players are only tracked *when the camera sees them* — gloriously messy by design. Teaches *how* football data breaks. |
| **StatsBomb Open Data** | [github.com/statsbomb/open-data](https://github.com/statsbomb/open-data) | *Messi Data Biography* — event data for ~all of Messi's La Liga matches for Barcelona (2011/12 season — his 50-goal campaign). This is where the recognisable Messi content lives. |

> **Note:** These are **different matches** — we are not syncing one to the other. SkillCorner teaches us *how* football data breaks; StatsBomb gives us Messi to talk about.

---

## 🗒️ Run of Show (~60 min)

| Time | Section |
|------|---------|
| 0–6 min | The hook |
| 6–20 min | **§1–2** Load & expose the mess (SkillCorner broadcast tracking) |
| 20–34 min | **§3** Earn one beautiful Messi artifact (StatsBomb event data) |
| 34–50 min | **§4–5** Hand it to the agents |
| 50–60 min | The reveal + where this goes next |

---

## 🔑 Key Concepts Covered

### 1. Broadcast Tracking Data (SkillCorner)
- **Coverage gaps** — the camera only sees so much; ~50% of positions are **extrapolated** (not directly detected)
- **Identity resolution** — `player_id` may key on either `id` or `trackable_object`, requiring defensive mapping
- **Coordinate system** — pitch is 105 × 68 m, origin at centre; x = left–right, y = bottom–top
- **Presence gaps** — players disappear and reappear as the broadcast angle changes

### 2. Event Data (StatsBomb)
- Shot maps and xG models
- Messi's La Liga 2011/12 season — 50 goals across ~38 matches
- Pass networks and progressive carries

### 3. AI Agents for Data Cleaning
- Gemini / Groq / Anthropic API integrations (free tier supported)
- Agents handle identity resolution and gap-filling
- Fallback to cached output when no API key is set

---

## 🚀 Getting Started

### Prerequisites

```bash
pip install mplsoccer requests google-genai groq anthropic
```

> **DataLab users:** `pandas`, `numpy`, and `matplotlib` are pre-installed. Only the packages above need to be added.

### Running the Notebook

1. **Open** `notebook.ipynb` (student version with 6 `# TODO` blanks).
2. **Pre-run §1** once — the tracking file (`~89 MB`) is downloaded and cached in `data/`.
3. *(Optional)* Add a free **Gemini** or **Groq** API key as a DataLab secret (`Environment → Secrets`) for the agent cells. If no key is set, the agent cells fall back to **cached output** so the notebook always runs.
4. Work through the **6 TODO blanks** — one per key concept.
5. Check your answers against `Solution notebook.ipynb`.

---

## 🧩 The 6 TODOs (Student Version)

| # | Concept | Hint |
|---|---------|------|
| TODO 1 | Parse JSONL tracking frames into tidy rows | Loop `fr.get("player_data", [])` and read `x`, `y`, `is_detected` |
| TODO 2 | Coverage rate per frame | `groupby("frame")["is_detected"].mean()` |
| TODO 3 | Player presence gaps | Filter frames where a player appears, then find consecutive gaps |
| TODO 4 | StatsBomb shot map | Filter events where `type.name == "Shot"` and plot on a pitch |
| TODO 5 | Agent prompt construction | Build a structured prompt string summarising the data issues |
| TODO 6 | Parse agent response | Extract structured JSON from the LLM response text |

---

## ⚙️ Configuration (notebook.ipynb — Setup cell)

```python
MATCH_ID        = 2017461   # SkillCorner: Melbourne V FC vs Auckland FC
SB_COMP_ID      = 11        # StatsBomb La Liga
SB_SEASON_ID    = 23        # 2011/12 — Messi's 50-goal season
MESSI           = "Lionel Andrés Messi Cuccittini"
MATCHES_TO_LOAD = 12        # cap Barca matches for speed; set None for full season
MAX_FRAMES      = None      # cap tracking frames for speed; None = all
DATA_DIR        = "data"
```

---

## 📊 Sample Output

### Broadcast Coverage Over Time
- Match average ≈ **50% of players actually detected** per frame
- The rest are extrapolated by the SkillCorner algorithm

### Messi Shot Map (2011/12 La Liga)
- 50 league goals plotted on a standard pitch using `mplsoccer`
- Colour-coded by xG value

---

## 📚 Data Sources & Licences

| Source | Licence |
|--------|---------|
| [SkillCorner Open Data](https://github.com/SkillCorner/opendata) | CC BY-SA 4.0 — attribution required |
| [StatsBomb Open Data](https://github.com/statsbomb/open-data) | Free for non-commercial / educational use — see StatsBomb licence |

---

## 🛠️ Dependencies

| Package | Purpose |
|---------|---------|
| `pandas` / `numpy` | Data wrangling |
| `matplotlib` | Plotting |
| `mplsoccer` | Football pitch visualisations + StatsBomb data loader |
| `requests` | Downloading data from GitHub APIs |
| `google-genai` | Gemini agent integration |
| `groq` | Groq LLM agent integration |
| `anthropic` | Anthropic Claude agent integration (optional) |

---

## 📄 Licence

The notebooks and code in this repository are for **educational and portfolio purposes**.  
Data licences belong to their respective providers (SkillCorner, StatsBomb).

---

*Built with Python · mplsoccer · StatsBomb · SkillCorner · AI Agents*
