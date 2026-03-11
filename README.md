# Daily Workout Planner

Streamlit app that generates a single-day workout (goal, environment, level, duration, optional calorie target). Uses OpenAI for a structured Warm-up / Main / Cool-down plan, optional per-exercise DALL·E-2 images (cached), motivation speech (TTS), and export to self-contained HTML or PDF (Playwright/Chromium).

---

## Features

- Configure goal, environment (Gym/Home), level, duration, optional calorie target; enter your name and TTS voice.
- Structured plan with sets, reps, rest, intensity; per-exercise images on demand, cached under `assets/images/`.
- Motivation speech: text + MP3, appended to `assets/text/motivation_log.txt`.
- Export: HTML (embedded thumbnails) or PDF via Chromium.
- API key from Streamlit Secrets (`.streamlit/secrets.toml`).

---

## Setup

**Requirements:** Python 3.9+. OpenAI API key (text, `dall-e-2`, `tts-1`). For PDF: `python -m playwright install chromium`.

```bash
git clone https://github.com/srashmii/daily-workout-planner.git
cd daily-workout-planner
python3 -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python -m playwright install chromium
```

Create `.streamlit/secrets.toml`:

```toml
OPENAI_API_KEY = "sk-...your-key..."
```

---

## Run

```bash
streamlit run app.py
```

Set parameters in the sidebar, click **Generate Workout Plan**. Use Plan / Images / Export / Audio tabs to view, generate images, download HTML or PDF, and generate motivation MP3.

---

## License

MIT. See `LICENSE`.
