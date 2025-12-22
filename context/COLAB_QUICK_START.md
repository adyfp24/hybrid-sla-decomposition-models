# 🚀 COLAB QUICK START GUIDE

## Situasi Saat Ini
❌ Google Drive mount **GAGAL** di Colab  
✅ Solusi: **Manual file upload**

---

## ✅ Step-by-Step Instructions

### **STEP 1: Open Colab**
1. Buka browser → https://colab.research.google.com/
2. Upload notebook atau buka dari GitHub

### **STEP 2: Set GPU Runtime** ⚡
1. Menu: `Runtime` → `Change runtime type`
2. Pilih: **GPU (T4 atau L4)**
3. Klik `Save`

### **STEP 3: Run Cells 1-2**
Jalankan cells untuk setup:
- [ ] Cell 1: Setup & Path Configuration
- [ ] Cell 2: Import Libraries

**Expected output:**
```
✓ Using local path: /content
Current directory: /content
Files in current directory: ['.config', 'sample_data']
```

---

### **STEP 4: Upload CSV File** 📂
**Run Cell 4** (Manual Upload)

**What happens:**
1. Tombol "Choose Files" akan muncul
2. Click → Select: `sla_residual_jember.csv`
3. Dari folder: `/Users/adyfirdaus/Documents/skripsi/model/data/`
4. Upload akan otomatis dimulai

**Expected output:**
```
✓ File uploaded: sla_residual_jember.csv
  Size: X.XX MB
  Saved to: /content/sla_residual_jember.csv

✓ Upload berhasil! Sekarang lanjut ke STEP 2
```

---

### **STEP 5: Load Data** 📊
**Run Cell 5** (Load Data)

**Expected output:**
```
✓ SUCCESS! Data loaded from: /content/sla_residual_jember.csv
  Shape: (11322, 2)
  Columns: ['time', 'residual']
  Date range: 1993-01-01 to 2024-12-31
```

---

### **STEP 6: View Data** 👀
**Run Cell 6** (Show Data Preview)

Shows first few rows of dataframe.

---

### **STEP 7-8: Preprocessing** ⚙️
**Run Cells 7-8** (Preprocessing & Sequence Creation)

- Normalize data ke [0, 1]
- Create sequences dengan window_size=60
- Train-test split (70%-30%)

**Expected output:**
```
Residual data shape: (11322,)
Date range: 1993-01-01 to 2024-12-31
X shape: (11261, 60), y shape: (11261,)
Train set: X_train (7882, 60, 1), y_train (7882,)
Test set: X_test (3379, 60, 1), y_test (3379,)
```

---

### **STEP 9-10: Build & Train Model** 🤖
**Run Cells 9-10** (Build & Train LSTM)

⏱️ **⚠️ THIS WILL TAKE 15-20 MINUTES ⏱️**

- Cell 9: Build model (5 sec)
- Cell 10: Train model (15-20 min)

**Expected output during training:**
```
Epoch 1/100
250/250 [==============================] - 3s 11ms/step - loss: 0.0045 - mae: 0.0542 - val_loss: 0.0032 - val_mae: 0.0465
...
Epoch 35/100
...
✓ Model training selesai (epoch: 35)
Final training loss: 0.0012
Final validation loss: 0.0019
```

---

### **STEP 11: Plot Training History** 📈
**Run Cell 11**

Shows loss & MAE curves over epochs.

---

### **STEP 12: Test Evaluation** ✔️
**Run Cell 12** (Test Forecast)

Generates one-step-ahead forecast on test set.

**Expected output:**
```
============================================================
EVALUASI MODEL LSTM PADA TEST SET
============================================================
MAE:  0.001234
RMSE: 0.001567
MAPE: 15.34%
============================================================
```

---

### **STEP 13: Forecast hingga 2050** 🔮
**Run Cell 13** (Multi-step Forecast)

⏱️ **⚠️ THIS WILL TAKE 30-45 MINUTES ⚠️**

- Generates forecast untuk setiap hari dari 2025-2050
- Save hasil ke CSV

**Expected output:**
```
Forecasting dari 2024-12-31 hingga 2050-12-31
Total hari forecast: 9496
Generating forecast (iterative prediction)...
  Progress: 5000/9496
  Progress: 9496/9496
✓ Forecast LSTM disimpan ke: /content/outputs/lstm_residual_forecast_2050.csv

Forecast Summary:
Mean residual 2025-2050: 0.001234
Min: -0.005678
Max: 0.005678
Std: 0.001234
```

---

### **STEP 14: Plot Final Forecast** 📊
**Run Cell 14** (Visualize Forecast)

Shows historical + forecast plot hingga 2050.

---

## 🎯 Total Runtime Estimate

| Activity | Time |
|----------|------|
| Setup & Import | 1-2 min |
| Upload CSV | 1-2 min |
| Load & Preprocess | < 1 min |
| **Model Training** | **15-20 min** ⏳ |
| Test Evaluation | 2-3 min |
| **Forecast Generation** | **30-45 min** ⏳ |
| Plotting & Save | 1-2 min |
| **TOTAL** | **~50-70 min** ⏳ |

---

## 💾 Output Files

Semua output disimpan di `/content/outputs/`:

1. `01_residual_original.png` - Original residual series
2. `02_lstm_training_history.png` - Loss & MAE curves
3. `03_lstm_test_forecast.png` - Test set forecast
4. `04_lstm_residual_forecast_2050.png` - 2050 forecast
5. `lstm_residual_forecast_2050.csv` - Forecast data

**Download dari Colab:**
- Files panel (left sidebar) → click file → download

---

## 🆘 Troubleshooting

### **Q: Upload button tidak muncul di Cell 4?**
**A:** Berarti Google Drive sudah mounted. Skip cell 4, langsung ke cell 5.

### **Q: "File not found" di Cell 5?**
**A:**
1. Check cell 4 → upload harus berhasil (lihat file size)
2. Run cell 5 lagi
3. Jika masih gagal, cek `/content/` folder di Files panel (left)

### **Q: Training terlalu lambat?**
**A:**
1. Check Runtime → "GPU" harus aktif
2. Lihat di top-right corner, pastikan ada "GPU"
3. Kalo belum, restart runtime dan set GPU lagi

### **Q: "Out of Memory" error?**
**A:** Reduce batch_size di cell 10:
```python
batch_size=16  # Dari 32 jadi 16
```

### **Q: Forecast generation sangat lambat?**
**A:** Normal! 9,500+ predictions = 30-45 min. Be patient! ☕

---

## ✨ Success Indicators

✅ Setiap cell berhasil = Green checkmark & output yang masuk akal  
✅ Training loss turun setiap epoch  
✅ Test MAE < 0.01 (bagus!)  
✅ Forecast CSV ada 9,496 rows  
✅ PNG files tersimpan di `/content/outputs/`

---

## 📝 Notes

- Semua paths sudah automatically detected
- Error handling built-in
- Fallback options ada
- Just follow steps di atas → should work! ✅

Selamat! Semoga berhasil! 🎉
