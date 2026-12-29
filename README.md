# Auto-ML

A small Auto-ML app for a data engineering team assignment. Upload a CSV or XLSX dataset, choose classification, regression, or clustering, train a model, and download the result.

This repository is a copy of the original team project:

**[momenmedhatsalem/DataEngineeringAssignment](https://github.com/momenmedhatsalem/DataEngineeringAssignment)**

## Team

This was built as a team assignment by:

- Youssef Saleh ([@youssefsaleh61](https://github.com/youssefsaleh61))
- Momen Medhat ([@momenmedhatsalem](https://github.com/momenmedhatsalem))
- Ahmed Yasser ([@Ahmed-Yasser1231](https://github.com/Ahmed-Yasser1231))

## Project layout

- `main.py` — FastAPI backend for upload, preview, training, and model download
- `data_preprocessing.py` — cleaning, encoding, and pipeline construction
- `model_training.py` — model selection and evaluation
- `DataEngineering_FE/` — React + Vite frontend

## Run locally

### Backend

```bash
pip install fastapi uvicorn pandas scikit-learn imbalanced-learn joblib openpyxl python-multipart
uvicorn main:app --reload
```

The API runs at `http://127.0.0.1:8000`.

### Frontend

```bash
cd DataEngineering_FE
copy .env.example .env
npm install
npm run dev
```

The frontend expects `VITE_API_URL` to point at the backend.
