# Start Backend server

```bash
python -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install pandas matplotlib seaborn scikit-learn joblib

# -> go to notebooks/10_model-persistence-inference.ipynb and run the cell
python backend/app.py

```

The API listens on `http://localhost:8000`.


# Start Frontend

```bash
cd frontend
npm install
npm run dev
```

The API listens on `http://localhost:5173`.
