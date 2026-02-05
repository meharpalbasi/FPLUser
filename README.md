# FPL Team Analyzer

A Streamlit app for analyzing your Fantasy Premier League team. Enter your FPL Team ID to see transfer history, gameweek performance, and rank progression.

## Features

- **Gameweek performance** — Total points and rank plotted over the season
- **Transfer history** — See all your transfers with player values
- **Player stats** — Current squad with points, form, and ownership data
- **Interactive charts** — Built with Plotly for hover/zoom/pan

## Usage

```bash
pip install -r requirements.txt
streamlit run 00_⚽_fpl.py
```

Enter your FPL Team ID on the main page (find it at `fantasy.premierleague.com/entry/{ID}/history`).

## Data Source

All data fetched live from the [FPL API](https://fantasy.premierleague.com/api/).
