<div align="center">

```
  ____  _            __   __           _
 / ___||_ _|  _ __   ___  \ \ / /  __ _  _ __   | |_  _ __   __ _
| |     | | | '_ \ / _ \  \ V /  / _` || '_ \  | __|| '__| / _` |
| |___  | | | | | ||  __/   | |  | (_| || | | | | |_ | |   | (_| |
 \____||___||_| |_| \___|   |_|   \__,_||_| |_|  \__||_|    \__,_|
```

# 🎞️ CineYantra

### AI-Powered Offline Movie Recommendation System

[![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![Flask](https://img.shields.io/badge/Flask-3.0-000000?style=for-the-badge&logo=flask)](https://flask.palletsprojects.com)
[![Scikit-learn](https://img.shields.io/badge/Scikit--learn-1.3-F7931E?style=for-the-badge)](https://scikit-learn.org)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

> **"Yantra"** (यन्त्र) means *machine* or *instrument* in Sanskrit.  
> CineYantra is your personal cinema machine — powered by AI.

</div>

---

## ✨ What Is CineYantra?

CineYantra is a **fully offline**, AI-driven movie recommendation web application built with Python & Flask. It analyses 5 000+ movies from the TMDB dataset and surfaces the most similar films to whatever you search for — no internet connection or API key required.

---

## 🚀 Features

| Feature | Detail |
|---|---|
| 🤖 **AI Recommendations** | Content-Based Filtering with TF-IDF + Cosine Similarity |
| 🎨 **Cinematic Dark UI** | Deep dark theme, glassmorphism, animated gradients |
| 🔍 **Live Autocomplete** | Instant title suggestions as you type |
| 🎭 **Genre Browsing** | Filter the full catalogue by genre |
| 📱 **Fully Responsive** | Mobile-first CSS Grid & Flexbox layout |
| ❤️ **Watchlist** | Persist favourite movies in localStorage |
| ⚡ **Zero External APIs** | 100 % offline after first load |
| 🖥️ **REST API** | JSON endpoints for recommendations & search |

---

## 🧠 How the AI Works

```
User Input (movie title)
       │
       ▼
┌──────────────────────────────────────────────┐
│  Feature Engineering (per movie)             │
│  ─────────────────────────────────────────── │
│  Overview   ×2   (weighted)                  │
│  Genres     ×3   (weighted)                  │
│  Keywords   ×2   (weighted)                  │
│  Cast top-5 ×1                               │
│  Director   ×2   (weighted)                  │
│  Studio     ×1                               │
└──────────────────────────┬───────────────────┘
                           │
                           ▼
              TF-IDF Vectorisation
              (15 000 features, bigrams)
                           │
                           ▼
             Cosine Similarity Matrix
             (5000 × 5000 — precomputed)
                           │
                           ▼
              Top-N Similar Movies
              (sorted, vote-count filtered)
                           │
                           ▼
                 Rendered to UI  🎬
```

### Scoring Formula (Top Rated)
```
score = (v / (v + m)) × R  +  (m / (v + m)) × C

v = movie vote count   m = minimum votes threshold
R = movie average      C = global average rating
```

---

## 📁 Project Structure

```
CineYantra/
│
├── app.py                    ← Flask app & route handlers
├── recommender.py            ← AI engine (TF-IDF + Cosine Similarity)
├── requirements.txt          ← Python dependencies
├── setup.py                  ← One-click setup script
├── README.md
│
├── data/
│   ├── tmdb_5000_movies.csv  ← ⬅ Place your Kaggle file here
│   └── tmdb_5000_credits.csv ← ⬅ Place your Kaggle file here
│
├── templates/
│   ├── base.html             ← Shared navbar + footer layout
│   ├── index.html            ← Homepage (hero, trending, top-rated, AI widget)
│   ├── movie.html            ← Movie detail page
│   ├── search.html           ← Search & genre browse page
│   └── 404.html              ← Custom error page
│
└── static/
    ├── css/
    │   └── style.css         ← Full cinematic dark stylesheet (~900 lines)
    └── js/
        └── main.js           ← Interactive JS (autocomplete, AI calls, tilt, etc.)
```

---

## ⚙️ Installation & Setup

### Prerequisites
- Python **3.8+**
- pip
- TMDB 5000 Movie Dataset (Kaggle)

---

### 1 · Clone / Download

```bash
git clone https://github.com/yourusername/CineYantra.git
cd CineYantra
```

### 2 · Download the Dataset

1. Visit → <https://www.kaggle.com/datasets/tmdb/tmdb-movie-metadata>
2. Download **both** CSV files:
   - `tmdb_5000_movies.csv`
   - `tmdb_5000_credits.csv`
3. Place them in the `data/` folder.

### 3 · Run Setup Script

```bash
python setup.py
```

This will:
- Create required directories  
- Install Python dependencies  
- Verify the dataset

### 4 · Launch CineYantra

```bash
python app.py
```

### 5 · Open in Browser

```
http://localhost:5000
```

---

## 🔌 REST API

| Endpoint | Method | Body / Params | Response |
|---|---|---|---|
| `/api/recommend` | `POST` | `{"title":"Inception","n":10}` | `{recommendations:[…]}` |
| `/api/search` | `GET` | `?q=batman` | `{results:[…]}` |
| `/api/autocomplete` | `GET` | `?q=inc` | `{results:[{id,title,year}]}` |

#### Example — Python

```python
import requests

resp = requests.post('http://localhost:5000/api/recommend',
                     json={'title': 'The Dark Knight', 'n': 8})
for m in resp.json()['recommendations']:
    print(f"{m['title']} ({m['year']})  ⭐ {m['rating']}")
```

#### Example — JavaScript / Fetch

```js
const res  = await fetch('/api/recommend', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ title: 'Interstellar', n: 6 })
});
const data = await res.json();
console.log(data.recommendations);
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python 3.8 · Flask 3.0 |
| AI / ML | Scikit-learn · Pandas · NumPy |
| Algorithm | TF-IDF Vectorisation + Cosine Similarity |
| Frontend | HTML5 · CSS3 (custom) · Vanilla JS |
| Fonts | Inter · Syne (Google Fonts) |
| Icons | Font Awesome 6 |
| Dataset | TMDB 5000 Movie Dataset (Kaggle) |
| Storage | localStorage (watchlist) |

---

## 📸 Pages Overview

| Page | Route | Description |
|---|---|---|
| Homepage | `/` | Hero search · Featured · Trending row · Top Rated · AI widget |
| Movie Detail | `/movie/<id>` | Full metadata · Cast · Stats · AI recommendations |
| Search | `/search?q=…` | Full-text search results with genre filters |
| Genre | `/genre/<name>` | Genre-filtered movie grid |
| 404 | any bad URL | Custom cinematic error page |

---

## 🤝 Contributing

```bash
# Fork & clone
git checkout -b feature/your-feature
git commit -m "feat: add your feature"
git push origin feature/your-feature
# Open a Pull Request ✅
```

---

## 📄 License

This project is licensed under the **MIT License** — see [LICENSE](LICENSE) for details.

---

<div align="center">

**Built with ❤️ By Himansini Panda**

*If CineYantra helped you find a great film, give the repo a ⭐!*

</div>