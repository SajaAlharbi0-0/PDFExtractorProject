# ACCURA – Accreditation Data Extractor

A web tool that turns NCAAA accreditation documents (**Course Specifications** and **Field Experience** reports) from Word files into structured **JSON**, stores them in **Firebase Firestore**, and answers analytical questions about them through charts.

Built during my summer training at the General Administration of Information Technology (GAIT), King Abdulaziz University, in 2025.

## Features
- Upload one or many `.docx` files and choose the document type (Course or Field Experience)
- Parse every section of the document, including nested and multi-line tables, into clean JSON
- Save each document to Firestore (`course_specification` and `field_experience` collections)
- 8 analytical queries with charts, for example:
  - assessment distribution per course or department
  - required vs. elective courses
  - learning outcomes (CLO) counts
  - learning resources, training locations, stakeholders and evaluation methods

## Tech stack
**Python** · **Flask** · **Firebase Firestore** (Admin SDK) · HTML · CSS · JavaScript

## Project structure
| File | Purpose |
|---|---|
| `app.py` | Flask app: upload route, query endpoints, page rendering |
| `crs.py`, `Crs_Section_*.py` | Course Specification parser, one module per section |
| `exp.py` | Field Experience parser |
| `Crs_Query1-4.py`, `exp_Q.py` | Analytical queries over Firestore |
| `firebase_config.py` | Firestore client setup |
| `templates/`, `static/` | Front end |
| `*.json` | Sample parsed outputs |

## Run locally
```bash
pip install flask firebase-admin python-docx
# put your Firebase service account key at secrets/firebase_key.json (not included)
python app.py
```
Then open http://localhost:5000.
