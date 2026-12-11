# Hi, I'm Fizzah

Software Engineering student building **LLM-powered document automation** and ML systems
that are evaluated honestly: I measure where a model is wrong, not just how often it's right.

- BS Software Engineering @ COMSATS University Islamabad (2024–2028) · CGPA 3.60 · Honahar Scholar (full-degree scholarship)
- Previously: Machine Learning Intern @ FlyRank (remote, Jul–Aug 2026)
- Looking for: a **summer 2027 AI/ML engineering internship**, remote or onsite

---

## Featured project

### [Rechnung2X](https://github.com/Fizzah-Amir14/e-invoice): German PDF invoices → validated XRechnung e-invoices
An LLM extracts invoice fields, a Pydantic schema checks the arithmetic and IBANs, and the
output is EN 16931 / XRechnung 3.0 XML checked by Germany's official **KoSIT validator**.
The evaluation asks what validators can't answer: *is the accepted invoice actually correct?*

| result (gpt-oss-120b) | |
|---|---|
| Field accuracy on held-out layouts | 97.6% |
| Held-out invoices accepted by KoSIT | 90% |
| Silent errors caught by a two-model agreement gate | 62 of 66 |
| Cost | ≈ $1.50 per 1,000 invoices |

`Python` `Groq (gpt-oss)` `Pydantic` `FastAPI` `Docker` `KoSIT` `GitHub Actions` ·
[Live demo](https://huggingface.co/spaces/fizzahamir-14/rechnung2x) · [Write-up](https://github.com/Fizzah-Amir14/e-invoice/blob/main/REPORT.md)

---

## Machine learning

**[FlyRank capstone: search visibility classifier](https://github.com/Fizzah-Amir14/flyrank-ml-internship)**:
logistic regression on a 409,205-page feature set built with DuckDB from a 79M-row Google Search
Console warehouse. 82.1% accuracy vs. a 50.1% baseline. I found a leaking feature that pushed
ROC AUC from 0.70 to 1.0, and documented the label's limits instead of hiding them.
[Live Streamlit app](https://flyrank-ml-internship-5tx26sdqullcgj7petr9yk.streamlit.app)

## Data analysis

- **[AI Impact on Jobs](https://github.com/Fizzah-Amir14/AI-Impact-on-Jobs-)**: 5,000 job records (2010–2025), Python EDA + Power BI dashboard
- **[Olist E-Commerce EDA](https://github.com/Fizzah-Amir14/olist-eda)**: 100K+ orders; shows how late delivery drags down review scores

## Computer science foundations

- **[Smart City Navigation](https://github.com/Fizzah-Amir14/Smart-City-Navigation-System)**: C++, graph from scratch, Dijkstra with traffic-aware rerouting
- **[Vehicle Rental Management](https://github.com/Fizzah-Amir14/Vehicle-Rental-Management-System)**: Java Swing, OOP design with abstract vehicle and payment types
- **Data structures in C++**: [max-heap patient triage](https://github.com/Fizzah-Amir14/Hospital-Patient-Registration-System-Using-Max-Heap-20-11-2025) · [circular-deque train reservations](https://github.com/Fizzah-Amir14/Train-Reservation-System) · [bank transaction manager](https://github.com/Fizzah-Amir14/Bank-Transaction-Manager)

---

## Tech

**AI / ML:** LLM APIs (Groq, Gemini), structured extraction, evaluation design, scikit-learn, leakage detection
**Data:** Python, pandas, NumPy, SQL, DuckDB, Parquet, matplotlib, Power BI
**Engineering:** FastAPI, Pydantic, Docker, GitHub Actions, pytest, Streamlit, Gradio, Java, C++

---

[LinkedIn](https://www.linkedin.com/in/fizzah-82832333b/) · [Portfolio](https://fizzah-amir14.github.io/Portfolio/) · [Hugging Face](https://huggingface.co/fizzahamir-14) · fizzahamirr@gmail.com · Rawalpindi, Pakistan
