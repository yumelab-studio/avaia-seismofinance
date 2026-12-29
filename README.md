<h1 align="center">SeismoFinance</h1>

<p align="center">
  <strong>Can earthquake data help predict a Japanese insurer’s next-day return?</strong><br>
  Practical Application of AI · AVAIA · 2011–2023
</p>

<p align="center">
  <a href="notebooks/07_final_demo.ipynb"><img alt="Open the demo notebook" src="https://img.shields.io/badge/Open_demo-Notebook_07-0077B6?style=for-the-badge"></a>
  <a href="poster/final_poster_AVAIA.png"><img alt="View project poster" src="https://img.shields.io/badge/View-Poster-00877B?style=for-the-badge"></a>
  <a href="#results"><img alt="Compare seven models" src="https://img.shields.io/badge/Compare-7_models-0B1F33?style=for-the-badge"></a>
</p>

[Data](#data-sources) · [Features](#feature-engineering) · [Architecture](#model-architecture) · [Charts](#visual-analysis) · [Run locally](#installation) · [Team](#team-contributions)

## What the model predicts

We use ten trading days of market and earthquake features to classify the next day's return for Tokio Marine Holdings (`8766.T`) relative to the Nikkei 225. A stock can rise and still underperform its benchmark. That distinction determines the label.

> **Data provenance**  
> The saved outputs in [notebook 05](notebooks/05_model_comparison.ipynb) and [notebook 06](notebooks/06_lstm_model.ipynb) match the simulated stock and index series in [step 04](notebooks/04_feature_engineering.py). The first five closing prices match seed 7 and the next four daily index returns match seed 99 to the displayed precision. Treat the scores and demo as a pipeline demonstration. Predictive value for actual market returns remains unverified.

[![Macro F1 across seven models in the saved run](results/figures/model_comparison.png)](#results)

The LSTM scored **0.3622 macro F1**, a gap of **0.0214** over Gradient Boosting. To isolate the contribution of earthquake data, the next experiment should compare the same model with and without those features on identical dates using verified inputs.

## Data Sources

The intended historical inputs are listed below. Step 04 substitutes simulated data independently for each missing cleaned file.

| Dataset | Source | Purpose |
|---|---|---|
| Earthquake data | USGS Earthquake Catalog | Provides magnitude, depth, location, event type, and timestamp |
| Stock data | Yahoo Finance | Provides Tokio Marine Holdings (`8766.T`) price and volume data |
| Market index data | Yahoo Finance | Provides Nikkei 225 (`^N225`) market return for abnormal return calculation |

The data is stored in three stages:

```text
data/raw/        Original downloaded datasets
data/clean/      Cleaned intermediate datasets
data/processed/  Final model-ready dataset
```

The final processed dataset is stored at:

```text
data/processed/model_dataset.csv
```

Detailed documentation:

- [`docs/data_sources.md`](docs/data_sources.md)
- [`docs/data_quality_report.md`](docs/data_quality_report.md)

---

## Methodology

The project follows a full end-to-end machine learning workflow:

```text
Data collection
-> Data cleaning
-> Time alignment
-> Feature engineering
-> Target creation
-> Baseline modeling
-> LSTM modeling
-> Buy/Hold/Sell signal conversion
```

The workflow was designed to avoid data leakage by sorting observations chronologically and using a time-based train/test split.

Full methodology:

- [`docs/methodology.md`](docs/methodology.md)

---

## Data Cleaning

The historical workflow prepares the inputs separately before merging them by date.

### Earthquake Data

Earthquake records were cleaned by:

- selecting relevant columns
- converting timestamps from UTC to Japan Standard Time
- extracting Japanese trading dates
- filtering relevant seismic events
- removing missing critical values
- removing duplicate rows
- sorting events chronologically

Timezone conversion was important because earthquake events can occur outside market hours, while stock prices are recorded by trading day.

### Stock and Market Data

Financial data was cleaned by:

- flattening Yahoo Finance multi-level headers
- keeping relevant columns such as date, close price, and volume
- calculating daily stock return
- calculating market return
- removing rows with missing return values
- sorting records chronologically

---

## Feature Engineering

The feature table combines earthquake-related indicators with financial market features.

<table>
<tr>
<td width="50%" valign="top">

### Earthquake-Based Features

- earthquake count
- maximum daily magnitude
- average daily magnitude
- average earthquake depth
- minimum earthquake depth
- earthquake energy estimates
- rolling earthquake activity features
- distance-based features for major Japanese cities
- days since last earthquake

</td>
<td width="50%" valign="top">

### Financial Features

- stock return
- market return
- abnormal return
- lagged returns
- rolling returns
- volatility features
- volume change

</td>
</tr>
</table>

Together, these features represent both seismic event intensity and recent financial market behavior.

---

## Target Creation

[Step 04](notebooks/04_feature_engineering.py) calls [build_labels](src/labels.py) with a fixed threshold of 0.005. The target is the next trading day's stock return minus the index return.

| Class | Label | Difference in percentage points |
| --- | --- | --- |
| 0 | SELL | Below −0.5 |
| 1 | HOLD | From −0.5 through +0.5 inclusive |
| 2 | BUY | Above +0.5 |

These names describe model classes for coursework. They carry no investment recommendation.

## Model Architecture

The project compares traditional machine learning models with a deep learning time-series model.

### Baseline Models

The following baseline models were trained:

| Model Type | Purpose |
|---|---|
| Majority Class Baseline | Establishes a minimum benchmark |
| Logistic Regression | Linear classification baseline |
| Support Vector Machine with RBF kernel | Nonlinear classification baseline |
| K-Nearest Neighbors | Distance-based classification baseline |
| Random Forest | Tree-based ensemble baseline |
| Gradient Boosting | Boosted ensemble baseline |

### Final LSTM Model

The final model is a Long Short-Term Memory neural network designed to capture temporal patterns across trading-day sequences.

The best sequence length selected during experimentation was:

```text
10 trading days
```

The final LSTM architecture:

```text
Input sequence
-> LSTM layer with 64 units
-> Dropout
-> LSTM layer with 32 units
-> Dropout
-> Dense layer with 32 units and ReLU activation
-> Batch Normalization
-> Dropout
-> Dense output layer with 3 units and Softmax activation
```

The model was trained using:

- time-based train/test split
- `StandardScaler` fitted only on training data
- class weights
- early stopping
- learning rate reduction
- macro F1-score as the main evaluation metric

Model architecture documentation:

- [`docs/model_architecture.md`](docs/model_architecture.md)

---

## Results

The LSTM achieved the best macro F1-score among all tested models.

| Rank | Model | Accuracy | Macro Precision | Macro Recall | Macro F1 |
|---:|---|---:|---:|---:|---:|
| 1 | LSTM | 0.3653 | 0.3641 | 0.3653 | 0.3622 |
| 2 | Gradient Boosting | 0.3560 | 0.3572 | 0.3516 | 0.3408 |
| 3 | Random Forest | 0.3383 | 0.3316 | 0.3347 | 0.3314 |
| 4 | KNN | 0.3279 | 0.3244 | 0.3258 | 0.3200 |
| 5 | SVM (RBF) | 0.3117 | 0.3094 | 0.3099 | 0.3095 |
| 6 | Logistic Regression | 0.3028 | 0.2959 | 0.3007 | 0.2942 |
| 7 | Majority Baseline | 0.3353 | 0.1118 | 0.3333 | 0.1674 |

Macro F1 gives each of the three classes equal weight. The majority baseline achieves 33.53% accuracy while ignoring two classes, which explains its low macro F1. The rankings describe the [saved run](docs/results_summary.md) with the input limitation above.

## Visual Analysis

### LSTM Confusion Matrix

<p align="center">
  <img src="results/figures/confusion_matrix.png" alt="LSTM Confusion Matrix" width="650"/>
</p>

<p align="center">
  <i>The confusion matrix shows that BUY was the easiest class to identify, while SELL and HOLD were harder to separate.</i>
</p>

---

### Training and Validation Loss

<p align="center">
  <img src="results/figures/train_val_loss.png" alt="Training and Validation Loss" width="750"/>
</p>

<p align="center">
  <i>The loss curve was used to monitor LSTM training behavior and validation performance.</i>
</p>

---

### Target Label Distribution

<p align="center">
  <img src="results/figures/label_distribution.png" alt="Label Distribution" width="800"/>
</p>

<p align="center">
  <i>The target classes were reasonably balanced across SELL, HOLD, and BUY.</i>
</p>

---

### Earthquake Magnitude vs Stock Return

<p align="center">
  <img src="results/figures/magnitude_vs_return.png" alt="Magnitude vs Stock Return" width="850"/>
</p>

<p align="center">
  <i>Earthquake magnitude alone showed only a weak direct relationship with stock returns, in the displayed sample.</i>
</p>

---

### Stock Price Timeline

<p align="center">
  <img src="results/figures/stock_price_timeline.png" alt="Stock Price Timeline" width="850"/>
</p>

<p align="center">
  <i>The stock price timeline provides context for long-term movement in Tokio Marine Holdings during the study period.</i>
</p>

---

### Stock Return Distribution

<p align="center">
  <img src="results/figures/stock_return_distribution.png" alt="Stock Return Distribution" width="850"/>
</p>

<p align="center">
  <i>The return distribution shows that daily returns and abnormal returns are centered close to zero, which makes next-day direction prediction challenging.</i>
</p>

---

### Earthquake Activity Timeline

<p align="center">
  <img src="results/figures/earthquake_timeline.png" alt="Earthquake Activity Timeline" width="850"/>
</p>

<p align="center">
  <i>The earthquake activity timeline summarizes seismic frequency and magnitude patterns over the project period.</i>
</p>

---

### Feature Correlation Heatmap

<p align="center">
  <img src="results/figures/correlation_heatmap.png" alt="Feature Correlation Heatmap" width="850"/>
</p>

<p align="center">
  <i>The correlation heatmap highlights relationships among engineered earthquake and financial features.</i>
</p>

---

## Final Demo

The final demo notebook loads the trained LSTM model and scaler, prepares the most recent input sequence, and converts model probabilities into a readable signal.

Example output:

```text
Predicted signal after 2023-12-27: BUY
SELL probability: 30.68%
HOLD probability: 27.86%
BUY probability: 41.45%
Final prototype signal: BUY
```

Demo notebook:

```text
notebooks/07_final_demo.ipynb
```

Signal conversion logic:

```text
src/signals.py
```

---

## Installation

Clone the repository:

```bash
git clone https://github.com/yumelab-studio/avaia-seismofinance.git
cd avaia-seismofinance
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## Reproducible Workflow

1. Run [collection](notebooks/01_data_collection_v2.ipynb) and [preprocessing](notebooks/02_preprocessing_v2.ipynb).
2. Check that `data/clean/` contains `earthquakes_clean.csv`, `stock_clean.csv` and `market_clean.csv`. Verify dates and values against the source downloads before regenerating results.
3. Run `python notebooks/04_feature_engineering.py` from the repository root. If you see “Using synthetic data”, restore the missing input and rerun this step before interpreting any scores as historical.
4. Run [model comparison](notebooks/05_model_comparison.ipynb), [LSTM training](notebooks/06_lstm_model.ipynb) and [the demo](notebooks/07_final_demo.ipynb) in order. Use the model and scaler from the same run.

## Main Dependencies

| Library | Purpose |
|---|---|
| pandas | Data cleaning and manipulation |
| NumPy | Numerical operations |
| matplotlib | Plotting and visualization |
| seaborn | Statistical visualization |
| scikit-learn | Baseline models and evaluation |
| TensorFlow / Keras | LSTM model |
| yfinance | Financial data collection |
| joblib | Saving and loading scaler objects |
| plotly | Interactive visualization support |
| Jupyter | Notebook-based workflow |

---

## Source Code Modules

Reusable project logic is stored in `src/`.

| File | Purpose |
|---|---|
| `config.py` | Stores project paths, model paths, signal threshold, and class names |
| `data_loader.py` | Provides helper functions for loading CSV files and model datasets |
| `features.py` | Contains feature engineering functions for earthquake and financial data |
| `labels.py` | Creates next-day target labels and decodes Buy/Hold/Sell classes |
| `signals.py` | Converts model outputs and probabilities into readable signals |

---

## Final Poster

[![SeismoFinance project poster](poster/final_poster_AVAIA.png)](poster/final_poster_AVAIA.png)

## Team Contributions

### Tajra

- organized the GitHub repository structure
- coordinated the final project workflow
- integrated documentation across the repository
- reviewed project files for consistency
- prepared the final README structure
- prepared the final poster content and layout
- worked on final project presentation materials
- helped connect model outputs to the Buy/Hold/Sell decision-support interpretation

### Adi

- implemented baseline machine learning models
- compared Logistic Regression, SVM, KNN, Random Forest, Gradient Boosting, and Majority Baseline
- developed the final LSTM model
- tested sequence lengths for the LSTM model
- saved the trained LSTM model
- generated final model metrics
- generated model comparison results
- created training and validation loss outputs

### Vanesa

- cleaned earthquake data
- cleaned stock market data
- cleaned market index data
- handled missing values and duplicate records
- worked on timezone conversion from UTC to Japan Standard Time
- helped prepare cleaned datasets in `data/clean/`
- documented data quality issues and cleaning decisions

### Erol

- engineered earthquake-based features
- engineered financial return and volatility features
- created abnormal return features
- helped create Buy/Hold/Sell target labels
- generated exploratory visualizations
- supported analysis of earthquake and market relationships
- contributed to the final processed dataset in `data/processed/model_dataset.csv`

Full contribution details:

- [`docs/team_contributions.md`](docs/team_contributions.md)

---

## Limitations and Future Work

### Limitations

The project has several limitations:

- only one insurance stock was used
- the dataset is relatively small for deep learning
- stock market reactions are influenced by many non-earthquake factors
- news sentiment and macroeconomic indicators were not included
- next-day stock movement is naturally noisy and difficult to predict

### Future Work

Future improvements could include:

- adding more Japanese insurance stocks
- using additional earthquake impact indicators
- adding tsunami warnings and disaster severity data
- testing same-day, next-day, three-day, and weekly return horizons
- including market indicators such as TOPIX, interest rates, and exchange rates
- adding news and sentiment data
- testing more advanced deep learning architectures
- building a real-time dashboard connected to earthquake and financial APIs

Detailed future work:

- [`docs/future_work.md`](docs/future_work.md)

---

## Conclusion

The pipeline turns a sequence of observations into three class probabilities. In the saved demo, BUY led with 41.45%, so even the highest-scoring class received less than half the probability mass. Verifying the inputs and testing on later dates are the first steps toward answering the research question.

## License

This project is licensed under the MIT License.
