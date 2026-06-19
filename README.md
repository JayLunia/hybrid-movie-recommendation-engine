# Hybrid Movie Recommendation Engine

## Project Overview

I built this project as part of my 100 Days, 100 Advanced AI Portfolio plan. The project focuses on recommendation systems and is designed as a medium-to-advanced portfolio project that I can explain clearly in interviews.

## Motivation

My motivation for this project was to take a genuinely useful AI idea, study how similar open-source projects approach it, and rebuild the concept in my own structure. I wanted the final result to show practical engineering, not only a notebook or copied example.

## Project Purpose

This project demonstrates a complete workflow for hybrid movie recommendation engine. It includes a runnable starter pipeline, reusable source code, configuration, tests, report outputs, and documentation that explains the project journey.

## What I Built

- A structured Python project with a runnable pipeline.
- A configuration-driven workflow under `configs/`.
- A generated report under `reports/`.
- A smoke test under `tests/`.
- GitHub inspiration tracking in `inspiration_repos.json`.
- A README that documents motivation, purpose, challenge, setup, and future improvements.

## What Makes This Project Different

I used GitHub projects only as inspiration, then created my own implementation and repository structure. The goal is to practice building original portfolio projects that connect data, modeling, reporting, and software engineering.

## Most Challenging Part

The most challenging part is keeping the project realistic without making it too large for a daily build. I focused on a version that is useful, explainable, and ready to extend with stronger models, real datasets, dashboards, APIs, or agent workflows.

## Skills Demonstrated

- Python
- Pandas
- recommendation systems
- cosine similarity
- ranking

## Inspiration Repositories

These repositories were used for research and inspiration only. No code was copied.

- [MansoobeZahra/Hybrid-Movie-Recommendation-System](https://github.com/MansoobeZahra/Hybrid-Movie-Recommendation-System) - license: NOASSERTION, stars: 6. A powerful hybrid movie recommendation engine combining Content-Based Filtering and Collaborative Filtering techniques using Python, Pandas, Scikit-learn, and Surprise libraries.
- [krishnapanjiyar/Intelligent-Movie-Recommendation-System](https://github.com/krishnapanjiyar/Intelligent-Movie-Recommendation-System) - license: NOASSERTION, stars: 2. A hybrid recommendation engine built with Python, Pandas, Scikit-learn, and Flask, combining SVD matrix factorization and cosine similarity for personalized movie recommendations. Features include real-time REST API, LLM-powered natural language queries, evaluation with RMSE / Precision@k, optional Streamlit UI, and Docker + CI/CD support.
- [Mateorovere/Movie_Recomendation](https://github.com/Mateorovere/Movie_Recomendation) - license: MIT, stars: 2. AI Movie Recommender: Discover your next favorite film! Machine learning system using hybrid filtering algorithms to suggest personalized movies. Built with Python, scikit-learn & Streamlit. Features: content-based recommendations, genre explorer, analytics dashboard, and 1000+ movie database.
- [Harshal-2004/Movie_Recommendation_System](https://github.com/Harshal-2004/Movie_Recommendation_System) - license: NOASSERTION, stars: 1. 🎬 Movie Recommendation System using Flask, TMDB API & ML.  🎥 Personalized movie recommender built with Flask & Python.  🍿 Hybrid recommendation engine with Flask, Scikit-learn & TMDB API.  🎞️ Smart movie recommendation system powered by ML & TMDB API.
- [nothaziq/Movie-Recommendation-System](https://github.com/nothaziq/Movie-Recommendation-System) - license: NOASSERTION, stars: 1. A Python-based Movie Recommendation System using hybrid filtering. It combines content-based similarity (genres, keywords, descriptions) with collaborative filtering (user–item ratings) to suggest movies related to a user’s chosen title. Built with Pandas, NumPy, and Scikit-learn.

## Setup Instructions

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python -m src.pipeline --config configs/default.yaml
```

Run tests:

```bash
python -m pytest -q
```

## Repository Structure

```text
configs/        configuration files
data/sample/    sample or placeholder data
notebooks/      experiments and EDA
reports/        generated reports and metrics
src/            reusable implementation
tests/          smoke tests
```

## Future Improvements

- Connect a real public dataset.
- Add stronger model comparison and validation.
- Add explainability, feature importance, or citation outputs.
- Add a dashboard, API, or agent workflow depending on the project.
- Add deployment notes and model monitoring.
