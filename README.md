# IPL / INTELLIGENCE

A premium, responsive IPL analytics platform built with **Python** and **Streamlit**. It combines match-outcome prediction, historical team and venue analytics, model comparison, and transparent, data-limited player intelligence.

![Python](https://img.shields.io/badge/Python-3.11-blue)
![Streamlit](https://img.shields.io/badge/Built%20with-Streamlit-FF4B4B)
![License](https://img.shields.io/badge/License-Apache%202.0-green)

<!-- Add a screenshot or GIF here, e.g. ![App preview](assets/preview.png) -->
<!-- Add your live demo link here once deployed: **[Live demo →](https://your-app.streamlit.app)** -->

## Table of Contents

- [Features](#features)
- [Quick Start](#quick-start)
- [Project Structure](#project-structure)
- [Models](#models)
- [Data](#data)
- [Player Module](#player-module)
- [Common Commands](#common-commands)
- [Deployment (Streamlit Community Cloud)](#deployment-streamlit-community-cloud)
- [Limitations](#limitations)
- [Contributing](#contributing)
- [License](#license)

## Features

| Page | What it does |
| --- | --- |
| **Overview** | High-level summary of the platform and dataset |
| **Match Prediction** | Win-probability estimate for a chosen matchup, venue and toss scenario |
| **IPL Teams** | Historical team performance and head-to-head records |
| **Players** | Player profiles built from processed Cricsheet data, with portraits where licensing allows |
| **Player Performance Predictor** | Intentionally gated until a verified player-level dataset is validated (see [Player Module](#player-module)) |
| **Analytics** | Venue and season-level historical analytics |
| **Model Intelligence** | Side-by-side view of the production and experimental models |

## Quick Start

**Prerequisites:** Python 3.11 and `pip`.

```powershell
# 1. Clone the repository and enter the project folder
git clone <your-repository-url>
cd ipl-prediction

# 2. (Recommended) Create and activate a virtual environment
python -m venv .venv
.venv\Scripts\Activate.ps1        # macOS/Linux: source .venv/bin/activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Verify the setup
python test_predict.py
python test_feature_engineering.py

# 5. Launch the app
streamlit run app.py
```

The repository ships with a trained production model, so `train_model.py` is only needed if you want to retrain on updated data.

## Project Structure

```text
ipl-prediction/
├── app.py                          # Streamlit application entry point
├── predict.py                      # Prediction logic used by the app
├── train_model.py                  # Trains the production model
├── train_experimental.py           # Trains the experimental model
├── evaluate_models.py              # Compares model performance
├── feature_engineering.py          # Leakage-free feature construction
├── player_intelligence.py          # Player module (data-limited by design)
├── data_ingestion.py               # Data loading and validation
├── process_cricsheet.py            # Converts the raw Cricsheet JSON archive to CSVs
├── download_player_images.py       # Finds reusable-license player portraits
├── test_predict.py                 # Prediction tests
├── test_feature_engineering.py     # Feature engineering tests
├── DATA_SOURCES.md                 # Data provenance and sources
├── requirements.txt
├── runtime.txt                     # Python version for deployment
├── LICENSE
├── README.md
├── data/
│   ├── matches.csv                 # Historical match data
│   ├── player_images.csv           # 50-player image registry
│   ├── processed/                  # Generated player/team CSVs
│   └── raw/cricsheet_ipl/          # Raw Cricsheet archive (not deployed)
├── models/
│   ├── ipl_model.joblib            # Production model
│   └── ipl_model_experimental.joblib
└── assets/
    ├── style.css
    └── players/                    # Local player portraits
```

## Models

| | Production | Experimental |
| --- | --- | --- |
| **File** | `models/ipl_model.joblib` | `models/ipl_model_experimental.joblib` |
| **Algorithm** | Logistic Regression | Trained by `train_experimental.py` |
| **Features** | `batting_team`, `bowling_team`, `venue`, `toss_winner`, `toss_decision` | Leakage-free historical team, head-to-head and venue features |
| **Status** | Existing model, unchanged | Created only when you run `train_experimental.py` |

Users can explicitly choose between the two models in the Streamlit interface.

All predictions use **pre-match information only**. Features are derived consistently from Team 1, Team 2, Toss Winner and Toss Decision.

To train or evaluate:

```powershell
python train_model.py            # retrain the production model
python train_experimental.py     # train the experimental model
python evaluate_models.py        # compare models
```

## Data

### Match data

Place your historical match file at `data/matches.csv`. It must include:

| Column | Notes |
| --- | --- |
| `date` or `match_date` | Valid match dates |
| `team1`, `team2` | Participating teams |
| `venue` | Match venue |
| `toss_winner` | Team that won the toss |
| `toss_decision` | `bat` or `field` |
| `winner` or `match_winner` | Match result |

See [DATA_SOURCES.md](DATA_SOURCES.md) for data provenance.

### Cricsheet player processing

Read the raw IPL JSON archive once with:

```powershell
python process_cricsheet.py
```

Generated files are written to `data/processed/`:

- `player_registry.csv`
- `player_batting_stats.csv`
- `player_bowling_stats.csv`
- `player_fielding_stats.csv`
- `player_season_stats.csv`
- `player_match_stats.csv`
- `team_squads.csv`
- `processing_report.csv`

**Processing rules:**

- No-result matches are excluded from generated match and player aggregates.
- Super Overs are excluded from regular career and season batting/bowling statistics.

## Player Module

The player module is intentionally data-limited. `matches.csv` does not contain verified player names, career statistics, season batting and bowling records, playing XI, or squad membership, and the application **does not fabricate these values**.

**No player prediction is generated until a verified player-level dataset is added and validated.**

### Player portraits

The 50-player image registry lives in `data/player_images.csv`, with reusable local portraits stored in `assets/players/`.

```powershell
python download_player_images.py
```

This searches Wikimedia Commons for reusable-license candidates. A missing or excluded portrait is shown as a transparent, initials-based fallback. The registry always records 50 unique player names, source URLs and usage notes.

## Common Commands

| Task | Command |
| --- | --- |
| Install dependencies | `pip install -r requirements.txt` |
| Run the app | `streamlit run app.py` |
| Run prediction tests | `python test_predict.py` |
| Run feature tests | `python test_feature_engineering.py` |
| Retrain production model | `python train_model.py` |
| Train experimental model | `python train_experimental.py` |
| Evaluate models | `python evaluate_models.py` |
| Process Cricsheet archive | `python process_cricsheet.py` |
| Download player portraits | `python download_player_images.py` |

## Deployment (Streamlit Community Cloud)

1. Push the repository to GitHub. Do **not** commit `.venv/`, cache folders, local environment files or `.streamlit/secrets.toml`.
2. In Streamlit Community Cloud, select the repository and set the main file to `app.py`.
3. Use `requirements.txt` as the dependency file. `runtime.txt` requests Python 3.11.
4. Keep these deployment-required files in the repository:
   - `data/matches.csv`
   - `data/player_images.csv`
   - `data/processed/*.csv`
   - `models/ipl_model.joblib`
   - `models/ipl_model_experimental.joblib`
   - `assets/style.css`
   - `assets/players/*.jpg`

The raw `data/raw/cricsheet_ipl/` archive can be excluded because the running app reads only the processed CSV files. It is not needed for prediction or for loading the player UI.

No API keys or secrets are required by the current application.

## Limitations

- Probabilities are statistical estimates and **do not guarantee match outcomes**.
- Predictions rely on pre-match features only, so they cannot account for injuries, form, pitch conditions or the playing XI.
- Player-level prediction is disabled until verified data is available.

## Contributing

Contributions, improvements and feature suggestions are welcome. Please open an issue to discuss larger changes before submitting a pull request, and run both test scripts before you do.

## License

This project's source code is licensed under the **Apache License 2.0**. See the [LICENSE](LICENSE) file for details.

Copyright © 2026 Abhishek Pandey.

The original project branding, logos and proprietary artwork are excluded from the open-source license and remain the intellectual property of their respective owners.



