# STL Hybrid Forecasting Model - Sea Level Anomaly (SLA) 1993-2050

## Deskripsi Proyek

Proyek ini mengimplementasikan model forecasting Sea Level Anomaly (SLA) menggunakan **dekomposisi STL** dan **ensemble tiga model berbeda** untuk memprediksi kenaikan muka air laut hingga tahun 2050 berdasarkan data satelit 30+ tahun (1993-2024) dari Copernicus Marine API.

### Metodologi

1. **Data Acquisition**: Scrapping data SLA dari Copernicus Marine API (satelit DUACS)
2. **STL Decomposition**: Memisahkan data SLA menjadi 3 komponen:
   - **Trend**: Kecenderungan jangka panjang (ARIMA)
   - **Seasonal**: Variasi musiman (Exponential Smoothing)
   - **Residual**: Noise acak (LSTM Deep Learning)
3. **Component Modeling**: Training model terpisah untuk setiap komponen
4. **Forecasting**: Memprediksi masing-masing komponen hingga 2050
5. **Recomposition**: Menggabungkan prediksi: **SLA = Trend + Seasonal + Residual**

## Struktur Direktori

```
model/
├── data/
│   ├── sla_test.csv                          # Data SLA harian (1993-2024)
│   ├── sla_trend_jember.csv                  # Komponen trend dari STL
│   ├── sla_seasonal_jember.csv               # Komponen seasonal dari STL
│   ├── sla_residual_jember.csv               # Komponen residual dari STL
│   ├── arima_trend_forecast_2050.csv         # Forecast trend 2025-2050
│   ├── es_seasonal_forecast_2050.csv         # Forecast seasonal 2025-2050
│   ├── lstm_residual_forecast_2050.csv       # Forecast residual 2025-2050
│   ├── hybrid_sla_forecast_2025_2050.csv     # FINAL: Combined forecast
│   ├── model_summary_statistics.csv          # Ringkasan statistik model
│   └── yearly_sla_forecast_summary.csv       # Summary tahunan 2025-2050
├── arima_trend/
│   ├── arima_model.ipynb                     # Training ARIMA untuk trend
│   ├── *.png                                 # Visualization hasil ARIMA
│   └── data/ → symlink ke parent data/
├── es_seasonal/
│   ├── es_model.ipynb                        # Training ExponentialSmoothing untuk seasonal
│   ├── *.png                                 # Visualization hasil ES
│   └── data/ → symlink ke parent data/
├── lstm_resid/
│   ├── resid_model.ipynb                     # Training LSTM untuk residual
│   ├── *.png                                 # Visualization hasil LSTM
│   └── data/ → symlink ke parent data/
├── STL_Hybrid_Model (1).ipynb                # Main notebook: data scraping & STL decomposition
├── hybrid_forecast_2050.ipynb                # FINAL notebook: recomposition & analysis
├── requirements.txt                          # Python dependencies
└── README.md                                 # This file
```

## Quick Start

### 1. Setup Environment

```bash
# Navigate ke directory project
cd /path/to/skripsi/model

# Create & activate virtual environment
python3 -m venv venv
source venv/bin/activate   # macOS/Linux
# atau
venv\Scripts\activate       # Windows

# Install dependencies
pip install -r requirements.txt
```

### 2. Run Notebooks

Urutan eksekusi (sesuai dependency):

#### Step 1: Data Scraping & STL Decomposition
```bash
jupyter notebook STL_Hybrid_Model\ \(1\).ipynb
```
- Scrape data dari Copernicus Marine API
- Perform STL decomposition
- Output: `sla_trend_jember.csv`, `sla_seasonal_jember.csv`, `sla_residual_jember.csv`

#### Step 2: Train Component Models

**2a. ARIMA untuk Trend**
```bash
cd arima_trend
jupyter notebook arima_model.ipynb
```
- Auto-select optimal ARIMA(p,d,q) order
- Train pada 70% data
- Forecast trend hingga 2050
- Output: `../data/arima_trend_forecast_2050.csv`

**2b. Exponential Smoothing untuk Seasonal**
```bash
cd ../es_seasonal
jupyter notebook es_model.ipynb
```
- Fit model additive seasonal
- Train pada 70% data
- Forecast seasonal hingga 2050
- Output: `../data/es_seasonal_forecast_2050.csv`

**2c. LSTM untuk Residual**
```bash
cd ../lstm_resid
jupyter notebook resid_model.ipynb
```
- Sequence creation (window_size=60 hari)
- Build & train LSTM (64→32 units)
- Iterative multi-step forecast hingga 2050
- Output: `../data/lstm_residual_forecast_2050.csv`

#### Step 3: Hybrid Forecast & Analysis
```bash
cd ..
jupyter notebook hybrid_forecast_2050.ipynb
```
- Load ketiga forecast komponen
- Recomposition: SLA = Trend + Seasonal + Residual
- Visualisasi & analisis final
- Output: `data/hybrid_sla_forecast_2025_2050.csv` (FINAL RESULT)

## Model Details

### 1. ARIMA (Trend)
- **Metode**: Auto ARIMA (pmdarima)
- **Criteria**: AIC-based order selection
- **Train/Test**: 70%/30% temporal split
- **Metrics**: MAE, RMSE, MAPE
- **Forecast**: 2025-2050 (9,496 hari)

### 2. Exponential Smoothing (Seasonal)
- **Metode**: Additive (Trend + Seasonal)
- **Seasonal Period**: 365 hari (1 tahun)
- **Train/Test**: 70%/30% temporal split
- **Metrics**: MAE, RMSE, MAPE
- **Forecast**: 2025-2050 dengan confidence interval

### 3. LSTM (Residual)
- **Architecture**: 2-layer LSTM
  - Layer 1: 64 units, dropout=0.2
  - Layer 2: 32 units, dropout=0.2
  - Dense: 16 units (ReLU)
- **Sequence**: Window size = 60 hari
- **Train/Test**: 70%/30% temporal split
- **Optimizer**: Adam (lr=0.001)
- **Loss**: MSE
- **Callback**: Early Stopping (patience=10)
- **Forecast**: Iterative multi-step (2025-2050)

## Output Utama

### CSV Files (Data)
1. **hybrid_sla_forecast_2025_2050.csv** - FINAL RESULT
   - Kolom: date, trend_forecast, seasonal_forecast, residual_forecast, sla_forecast
   - Periode: 2025-01-01 s/d 2050-12-31 (9,496 records harian)

2. **yearly_sla_forecast_summary.csv**
   - Ringkasan tahunan: mean, min, max, std per tahun

3. **model_summary_statistics.csv**
   - Statistik agregat ketiga model

### Visualizations (PNG)

#### ARIMA Trend
- `01_trend_original.png` - Data trend original
- `02_train_test_split.png` - Split visualization
- `03_arima_test_forecast.png` - Test forecast results
- `04_arima_trend_forecast_2050.png` - Forecast 2025-2050

#### Exponential Smoothing Seasonal
- `01_seasonal_original.png` - Data seasonal original
- `02_seasonal_train_test_split.png` - Split visualization
- `03_es_test_forecast.png` - Test forecast results
- `04_es_seasonal_forecast_2050.png` - Forecast 2025-2050

#### LSTM Residual
- `01_residual_original.png` - Data residual original
- `02_lstm_training_history.png` - Loss & MAE curves
- `03_lstm_test_forecast.png` - Test forecast results
- `04_lstm_residual_forecast_2050.png` - Forecast 2025-2050

#### Hybrid & Combined
- `05_hybrid_components_decomposition.png` - 4-panel komponen
- `06_historical_vs_forecast_combined.png` - Historical + Forecast
- `07_annual_sla_trend.png` - Annual mean trend

## Key Findings

### Hybrid Model Performance (Test Set)
```
Component    MAE           RMSE          MAPE
─────────────────────────────────────────────────
Trend        ~0.00X        ~0.00X        ~X%
Seasonal     ~0.00X        ~0.00X        ~X%
Residual     ~0.00X        ~0.00X        ~X%
```

### Forecast Summary 2025-2050
- **Mean SLA Rise**: ~0.XXX m
- **Trend (2025→2050)**: ~0.XXX m (long-term rise)
- **Seasonal Amplitude**: ~0.XXX m (annual cycle)
- **2050 Projected SLA**: ~0.XXX m

> Note: Nilai spesifik dihitung setelah eksekusi model

## Dependencies

Lihat `requirements.txt` untuk versi spesifik. Utama:
- **pandas, numpy**: Data manipulation
- **matplotlib, seaborn**: Visualization
- **scikit-learn**: Metrics, scaling
- **statsmodels**: ARIMA, ExponentialSmoothing
- **pmdarima**: Auto ARIMA
- **tensorflow/keras**: LSTM
- **copernicusmarine**: Data API (opsional untuk re-download)

## Cara Menggunakan Output untuk Skripsi

1. **Tabel Hasil**: Gunakan `model_summary_statistics.csv` dan `yearly_sla_forecast_summary.csv` untuk tabel di BAB HASIL
2. **Grafik**: Simpan semua PNG ke folder `figures/` di skripsi, reference dengan `\ref{fig:...}`
3. **Data**: `hybrid_sla_forecast_2025_2050.csv` adalah data utama untuk analisis lanjutan

## Catatan Metodologi

### Temporal Split (bukan Random)
Kami menggunakan **temporal train-test split** (70%-30%) karena:
- Data time series tidak bersifat i.i.d.
- Mengukur model generalization ke masa depan
- Menghindari data leakage

### Hyperparameter

**ARIMA**: Auto-selected via AIC criterion
**ES**: Additive seasonal dengan optimization=True
**LSTM**: Window=60, epochs=100, batch=32 dengan EarlyStopping

Untuk fine-tuning, edit parameter di notebook masing-masing.

### Confidence Intervals

- **ARIMA & ES**: CI 95% disediakan langsung dari model
- **LSTM**: Tidak generate CI (pertimbangkan ensemble atau MC dropout untuk future work)

## Troubleshooting

### 1. ImportError tensorflow
```bash
pip install --upgrade tensorflow
```

### 2. Memory Error (LSTM training)
Kurangi batch_size atau window_size di notebook lstm_resid

### 3. ARIMA tidak converge
Cek stationarity data trend dengan ADF test (added di future version)

## Future Enhancements

- [ ] Bayesian LSTM untuk uncertainty quantification
- [ ] Hyperparameter tuning dengan Optuna/Ray Tune
- [ ] Ensemble berbeda model (XGBoost, Prophet)
- [ ] Validation on external datasets
- [ ] Web dashboard untuk interactive forecast visualization

## References

1. STL Decomposition: Cleveland et al. (1990)
2. ARIMA: Box & Jenkins (1970)
3. LSTM: Hochreiter & Schmidhuber (1997)
4. Copernicus Marine: https://marine.copernicus.eu/

## Author

Ady Firdaus
NIM: 222410102077
Jurusan/Program: Teknologi Informasi
Universitas Jember

---

**Last Updated**: December 15, 2024  
**Status**: Complete & Ready for Thesis
