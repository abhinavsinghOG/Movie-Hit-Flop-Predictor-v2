# 🍿 CineScope – Will it be a hit?

CineScope is a web app that predicts whether a movie will be a **HIT** or a **FLOP** at the box office. You enter a film's details, and the app shows a verdict, the estimated **chance of a hit**, and a confidence label.

> **Definition used in this project:** a movie is a **HIT** if it earns **at least 1.5× its budget**, otherwise it is a **FLOP**.

🌐 **Live site:** https://movie-hit-flop-predictor-v2.onrender.com/

---

## ✨ Features

- Simple form for production, audience, release and cast details
- Big **HIT / FLOP** verdict panel that turns green for a hit and coral for a flop
- Probability bar with a 50% marker, plus a confidence label: *High confidence*, *Moderate confidence* or *Close call*
- Summary of the entered details shown next to the result
- Warning when the chosen release year falls outside the years the model was trained on
- Responsive layout for desktop and mobile, with a popcorn-box stripe theme
- Accessible by design: labelled inputs, keyboard focus outlines, live-updating result area and reduced-motion support

---

## 🧠 About the model

The prediction comes from a **tuned Gradient Boosting classifier** trained on about 2,400 cleaned movies released between **1980 and 2001**.

| Metric (held-out test set) | Score |
|----------------------------|------:|
| Accuracy | ~77.5% |
| ROC-AUC | ~0.87 |

**Inputs:** budget, runtime, release year, expected IMDb score, expected IMDb votes, release month, genre, MPAA rating, country, production company, director and lead star.

The full training process (cleaning, feature engineering, model comparison, tuning) is in the project notebook, `Field_Project_Deployed.ipynb`.

---

## 🏗️ How the website works

The page is a single self-contained file, `index.html` (HTML, CSS and JavaScript with no frameworks or build step). It talks to a Python backend that holds the trained model.

```
Browser (index.html)  ──GET /api/options──▶  Backend (app.py)  ──▶  best_movie_model.pkl
                      ──POST /api/predict─▶
```

1. On load, the page asks the backend for the dropdown options (genres, directors, etc.) and slider limits.
2. When you press **Predict box-office outcome**, the page sends your inputs to the backend.
3. The backend rebuilds the engineered features, runs the model and returns the result, which the page displays.

### API

**`GET /api/options`** returns the contents of `model_options.json`: the lists for `release_month`, `genre_grp`, `rating_grp`, `country_grp`, `company_grp`, `director_grp`, `star_grp`, plus `year_min`, `year_max`, `score_min`, `score_max`, `runtime_min` and `runtime_max`.

**`POST /api/predict`** expects JSON like this:

```json
{
  "budget": 50000000,
  "runtime": 110,
  "year": 1995,
  "score": 6.5,
  "votes": 100000,
  "release_month": "June",
  "genre": "Action",
  "rating": "PG-13",
  "country": "United States",
  "company": "Warner Bros.",
  "director": "Other",
  "star": "Other"
}
```

and returns:

```json
{
  "prediction": "hit",
  "probability": 0.73,
  "confidence": "Moderate confidence"
}
```

`prediction` is `"hit"` or `"flop"`, and `probability` is the chance of a hit between 0 and 1. On failure the backend should return an error status with `{ "error": "message" }`, which the page shows to the user.

Confidence is based on how far the probability is from 50%: **High** at 30 points or more, **Moderate** at 15 points or more, otherwise **Close call**.

---

## ⚙️ Settings in `index.html`

Near the top of the script there are two settings:

```js
const API_URL = "";
const PREVIEW = true;
```

| Setting | Meaning |
|---------|---------|
| `API_URL` | Leave empty when the backend serves the page itself. If the page is hosted separately, set it to your backend address, e.g. `"https://cinescope-api.onrender.com"` |
| `PREVIEW` | `true` shows a **sample result** from a simple built-in formula (it only looks at score and budget) and does **not** use the trained model. Set it to `false` to use the real backend |

> ⚠️ **Set `PREVIEW = false` before deploying**, otherwise visitors will see sample results instead of real model predictions.

If the page and backend are on different domains, the backend must also allow cross-origin (CORS) requests from the page's domain.

---

## 📁 Project files

| File | Purpose |
|------|---------|
| `index.html` | The website: form, result panel, styling and logic |
| `app.py` | Python backend that loads the model and answers `/api/options` and `/api/predict` |
| `best_movie_model.pkl` | Saved scikit-learn pipeline (scaler, encoder and model together) |
| `model_options.json` | Valid dropdown values and slider limits from the training data |
| `requirements.txt` | Python dependencies with pinned versions |
| `Field_Project_Deployed.ipynb` | Notebook with the full data-to-model workflow |
| `movies_updated.csv` | Training dataset |

> `scikit-learn` must match the version used for training (see `requirements.txt`), or the pickle may fail to load.

---

## 🚀 Run locally

```bash
git clone https://github.com/abhinavsinghOG/Movie-Hit-Flop-Predictor-v2.git
cd Movie-Hit-Flop-Predictor-v2

pip install -r requirements.txt
python app.py
```

Then open the address printed in the terminal. Remember to set `PREVIEW = false` in `index.html`.

Opening `index.html` directly from your computer with `PREVIEW = true` works too, but only shows sample results.

---

## ☁️ Deployment

The project is hosted on [Render](https://render.com). Render's free tier may sleep when idle, so the first request after a quiet period can be slow.

---

## ⚠️ Limitations

- **Old training data:** the model learned from films released **1980–2001**. The year slider goes to 2030, but predictions outside the trained range are less reliable (the page shows a hint when this happens).
- **Small dataset:** rare directors, stars and companies fall into the `Other` group.
- **Uses expected IMDb score and votes:** these are only known after release, so the tool works best for "what-if" exploration rather than pre-production forecasting.
- **Simple hit definition:** the 1.5× budget rule ignores marketing costs, regional releases and streaming revenue.
- Predictions are **estimates, not guarantees**.

---

## 🛠️ Tech stack

HTML · CSS · JavaScript · Python · Pandas · NumPy · Scikit-learn · Render

---

## 👤 Author

**Abhinav Singh** – [@abhinavsinghOG](https://github.com/abhinavsinghOG)

Built as a first-year BTech field project (entertainment domain).
