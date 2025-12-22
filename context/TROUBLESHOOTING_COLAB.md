# 🔧 Troubleshooting Guide - Colab Upload & Speed Issues

## ❌ Problem: "Choose Files button tidak muncul"

### Penyebab
- Widget Colab belum di-render di browser session
- Cell 4 belum di-execute di browser session yang sama

### Solusi (coba satu per satu)

#### ✅ SOLUSI 1: Re-run Cell 4 (PALING CEPAT)
```
1. Klik Cell 4 (STEP 1: PREPARE DATA)
2. Tekan Ctrl+Enter (atau Cmd+Enter untuk Mac)
3. Tunggu 2-3 detik
4. "Choose Files" button akan muncul
5. Klik → Pilih sla_residual_jember.csv → Upload
```
**Waktu:** 1-2 menit total

---

#### ✅ SOLUSI 2: Langsung dari Google Drive (Jika file di Drive)
```python
# Copy-paste ke Cell 4, replace dengan share link mu
from google.colab import drive
drive.mount('/content/drive', force_remount=True)

import shutil
src = '/content/drive/MyDrive/skripsi/model/data/sla_residual_jember.csv'
dst = '/content/sla_residual_jember.csv'
shutil.copy(src, dst)
print("✓ File copied from Drive!")
```
**Waktu:** 5-10 detik

---

#### ✅ SOLUSI 3: Upload via Terminal (Alternative)
Buka terminal di Colab:
```bash
# Klik "+" → Select "Code"
# Jalankan:
from google.colab import files
files.upload()
```

---

## ❌ Problem: "Training lama sekali / Loading lama"

### Penyebab Kemungkinan
1. ❌ Running di CPU bukan GPU
2. ❌ Batch size terlalu besar
3. ❌ Data loading inefficient

### Solusi

#### ✅ CEK 1: Pastikan GPU Aktif
```python
# Di Cell manapun, jalankan:
import tensorflow as tf
print(f"GPU Devices: {len(tf.config.list_physical_devices('GPU'))}")
```

**Expected output:** `GPU Devices: 1` (bukan 0!)

**Jika hasil 0 (GPU tidak aktif):**
1. Klik menu: **Runtime** → **Change runtime type**
2. Pilih: **GPU (T4 atau L4 lebih baik)**
3. Klik **SAVE**
4. Re-run semua cells dari awal

---

#### ✅ CEK 2: Verifikasi Training Performance
Di Cell 10, setelah training mulai:
- **✓ GOOD:** Loss berubah setiap epoch (training aktif)
- **✗ BAD:** Loss tidak berubah / sama terus (stuck)

Jika stuck, stop dan cek GPU lagi.

---

#### ✅ CEK 3: Memory Usage
Jika training error dengan `OOM` (Out of Memory):
```python
# Kurangi batch size di Cell 10:
batch_size=16  # Dari 32 jadi 16
```

---

## ❌ Problem: "FileNotFoundError setelah upload"

### Penyebab
- File tidak upload dengan benar
- Cell 5 belum di-run setelah upload

### Solusi
1. **Verifikasi upload berhasil:**
   ```python
   import os
   print(os.listdir('/content/'))
   ```
   Harus ada `sla_residual_jember.csv` di list

2. **Jika tidak ada:**
   - Kembali ke Cell 4
   - Re-run (Ctrl+Enter)
   - Tunggu "Choose Files" button
   - Upload lagi

3. **Setelah ada file:**
   - Run Cell 5 (STEP 2: LOAD DATA)
   - Seharusnya load dengan sukses

---

## ⚡ Speed Optimization Tips

### Untuk Training Lebih Cepat

**SEBELUM run Cell 10, tambah ini:**
```python
# Enable mixed precision (GPU float16 + float32)
from tensorflow.keras import mixed_precision
policy = mixed_precision.Policy('mixed_float16')
mixed_precision.set_global_policy(policy)

# Reduce batch size jika memory limited
batch_size = 16  # default 32
```

**Expected timing:**
- ✓ Cell 10 (Training): ~10-15 menit (GPU) vs 1-2 jam (CPU)
- ✓ Cell 13 (Forecast): ~30-40 menit

---

## 📋 Complete Colab Workflow (Fresh Start)

Jika semua error, coba dari 0:

```
1. Open: https://colab.research.google.com/
2. Runtime → Change runtime type → GPU → SAVE

3. Upload notebook resid_model.ipynb
4. Run Cell 1 (Setup)
5. Run Cell 2 (Imports)
6. Run Cell 3 (Markdown - skip, auto-executed)
7. Run Cell 4 (Upload) → Click "Choose Files" → Select CSV
8. Run Cell 5 (Load Data) → Should show "✓ SUCCESS!"
9. Run Cell 6-8 (Preprocessing) → Quick runs
10. Run Cell 9 (Build Model) → 5 sec
11. Run Cell 10 (Training) → **MAIN WAIT HERE** ~15 min
12. Run Cell 11 (Plot History) → 1 sec
13. Run Cell 12 (Test Eval) → 2-3 min
14. Run Cell 13 (Forecast 2050) → **SECOND WAIT HERE** ~35 min
15. Run Cell 14 (Plot Forecast) → 1 sec
    → Output: 4 PNG + 1 CSV
```

**Total time: ~1 hour with GPU (vs 3-4 hours local CPU)**

---

## 🆘 Masih Error?

Kirim screenshot dari:
1. Cell output yang error
2. Full error message
3. GPU status (dari `tf.config.list_physical_devices('GPU')`)

Saya akan debug lebih lanjut!
