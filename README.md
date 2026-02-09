# FPL User Analyzer

A Streamlit app to analyze your Fantasy Premier League team performance.

**Live:** [fpluser.streamlit.app](https://fpluser.streamlit.app)

## Features

- 📊 **Performance History** — View your total points and rank progression over gameweeks
- 🔄 **Transfer Analysis** — See all your transfers with player details
- 👥 **Current Squad** — Browse your team with player stats
- 📈 **Interactive Charts** — Plotly visualizations for trends

## How to Use

1. Visit [fpluser.streamlit.app](https://fpluser.streamlit.app)
2. Enter your FPL Team ID (find it in your FPL URL: `fantasy.premierleague.com/entry/{TEAM_ID}/...`)
3. Explore your stats!

## Run Locally

```bash
# Clone the repo
git clone https://github.com/meharpalbasi/FPLUser.git
cd FPLUser

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run the app
streamlit run 00_⚽_fpl.py
```

## Project Structure

```
FPLUser/
├── 00_⚽_fpl.py      # Main app entry point
├── data_loader.py    # FPL API data fetching
├── func/
│   └── utils.py      # Helper functions
├── pages/            # Additional Streamlit pages
└── requirements.txt  # Dependencies
```

## Tech Stack

- **Framework:** Streamlit
- **Data:** pandas
- **Visualization:** Plotly
- **API:** Official FPL API

## License

MIT
