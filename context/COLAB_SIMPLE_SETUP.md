# 🚀 SIMPLE COLAB SETUP - NO HASSLE

## ⚡ Fastest Way (Jika sudah bosen dengan upload widget)

### OPSI A: Download link from Google Drive
1. **Di local, upload file ke Google Drive** (drag-drop aja)
2. **Right-click → Share → Change to "Anyone with the link"**
3. **Copy link** (seperti: `https://drive.google.com/file/d/1A2B3C4D5E6F7G8H/view`)
4. **Extract FILE_ID** dari link (bagian `1A2B3C4D5E6F7G8H`)
5. **Di Cell 4, replace:**
   ```python
   file_id = "1A2B3C4D5E6F7G8H"  # GANTI dengan ID mu
   ```
6. **Run Cell 4 → Auto download!**

**Expected output:** `✓ File downloaded successfully!`

---

### OPSI B: Paste CSV langsung (Paling Simple!)
Ini cara paling simple kalau upload masih bermasalah:

1. **Buka file lokal** (di VS Code):
   - Path: `/Users/adyfirdaus/Documents/skripsi/model/data/sla_residual_jember.csv`

2. **Select ALL + Copy:**
   ```
   Ctrl+A (atau Cmd+A di Mac) → Ctrl+C (atau Cmd+C)
   ```

3. **Di Colab, pergi ke Cell 5 (OPSI 2)**

4. **Ganti baris ini:**
   ```python
   csv_data = """CSV_DATA_HERE"""
   ```
   
   **Dengan:**
   ```python
   csv_data = """PASTE_CONTENT_HERE"""
   ```
   
   Terus Ctrl+V (Paste)

5. **Run Cell 5 → Done!**

**Expected output:** `✓ CSV data written to file`

---

### OPSI C: Traditional Upload (jika OPSI A & B gagal)
1. **Cell 4** → Klik "Choose Files" button
2. **Select** sla_residual_jember.csv
3. **Wait** 1-2 menit
4. **Run Cell 6** (STEP 2: LOAD DATA)

**Jika button tidak muncul:** Re-run Cell 4 (Ctrl+Enter) few times

---

## 📋 Complete Flow

```
1. BUKA: https://colab.research.google.com/
2. Upload notebook: resid_model.ipynb
3. Runtime → Change type → GPU → SAVE
4. Run Cell 1-3 (auto load, instant)
5. Run Cell 4 (PILIH OPSI A, B, atau C)
   - OPSI A: ~2 menit (jika file di Drive)
   - OPSI B: ~30 detik (copy-paste)
   - OPSI C: ~1-2 menit (widget)
6. Run Cell 5 (OPSI 2) - jika pakai OPSI B
7. Run Cell 6 (STEP 2: LOAD DATA) → Should see ✓ SUCCESS!
8. Run Cell 7-14 sesuai urutan
```

---

## ⏱️ Total Time Estimate

| Phase | Time |
|-------|------|
| Setup (Cell 1-3) | 1 min |
| Data load (Cell 4-6) | 1-3 min |
| Preprocessing (Cell 7-8) | 10 sec |
| Model build (Cell 9) | 5 sec |
| **Training (Cell 10)** | **~15 min** ⏳ |
| Test eval (Cell 11-12) | 3 min |
| **Forecast generation (Cell 13)** | **~35 min** ⏳ |
| Visualization (Cell 14) | 1 sec |
| **TOTAL** | **~1 hour** |

---

## 🎯 Pro Tips

- **Jangan interrupt training** (Cell 10) - tunggu sampai selesai
- **Forecast (Cell 13) adalah bagian terlama** - be patient!
- **Output files** tersimpan di `/content/outputs/` otomatis
- **GPU warning apa** = Colab optimisasi sendiri, tidak perlu khawatir

---

## 🆘 Troubleshooting

| Problem | Solution |
|---------|----------|
| "No file chosen" di Cell 4 | → Coba OPSI A atau B |
| "FileNotFoundError" di Cell 6 | → Pastikan Cell 4-5 sudah selesai |
| "Out of Memory" error | → Reduce batch_size di Cell 9 (32 → 16) |
| Training very slow | → Check GPU: `!nvidia-smi` |
| Forecast generation stuck | → Normal, tunggu 30-40 menit |

---

## 💡 If ALL Else Fails...

Gunakan **OPSI TERAKHIR**: Generate synthetic data lokal, upload hasil CSV ke Colab

```bash
# Di local terminal:
cd /Users/adyfirdaus/Documents/skripsi/model
python generate_sample_data.py
# → Creates: sla_residual_jember.csv

# Upload file hasil ini ke Colab (lebih ringan karena sample)
```

---

**MULAI DARI OPSI B (copy-paste) - paling mudah dan fastest!**
