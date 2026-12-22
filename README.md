# deploying-ml-app-using-streamlit

A Streamlit page that predicts a Boston house price from 13 inputs, using a
linear-regression model and a standard scaler saved as pickle files.

## Requirements

- Python 3.10

## Setup

```bash
pip install -r requirements.txt
streamlit run app.py
```

Streamlit prints a local address (by default http://localhost:8501). Fill in
the 13 fields and press **Predict**.

## What is here

- `app.py` - the Streamlit page
- `regmodel.pkl`, `scaling.pkl` - the trained `LinearRegression` and
  `StandardScaler`, saved with scikit-learn 1.1.3
- `Linear Regression ML Implementation.ipynb` - the notebook that trained them
- `boston.csv` - the training data; `app.py` does not read it. See `NOTICE`: it is
  not covered by the license
- `Dockerfile` - an image that runs the app

The pickles were saved with scikit-learn 1.1.3. Loading them with a current
release works: scikit-learn prints an `InconsistentVersionWarning`, and a
prediction still runs. Retrain with the notebook if you want them rebuilt on a
current version.

## Tests and CI

There is no test suite yet, so there is no CI workflow. An empty workflow file
used to sit in `.github/workflows`; it was removed rather than left as a
promise. CI will be added together with the tests.

## License

MIT for the code. See `LICENSE`, and `NOTICE` for the third-party material the
license does not cover.
