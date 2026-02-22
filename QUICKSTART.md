# ⚡ Quick Start Guide KaryaCNC

> Dari Desain ke Mesin dalam 5 Menit

---

## 🎯 3 Langkah Cepat

### 1️⃣ Desain di Inkscape (2 menit)

```
1. Buka Inkscape
2. Buat desain pakai Rectangle, Circle, atau Bezier tool
3. UBAH WARNA STROKE sesuai operasi:
   
   ⬛ BLACK  → Cut/Outline
   🟥 RED    → Laser Text (no offset)
   🟦 BLUE   → Engrave
   🩵 AQUA   → V-Carve (CNC)
   🟣 PURPLE → Pocket (CNC)

4. Select semua → Path → Object to Path
5. File → Save As → Plain SVG
```

**💡 Tips:** Stroke width = Tool diameter (untuk CNC)

---

### 2️⃣ Install & Kirim Extension (2 menit)

**Install (sekali saja):**
```bash
# Copy file ke Inkscape extensions:
Windows: %APPDATA%\inkscape\extensions\
Mac: ~/Library/Application Support/Inkscape/extensions/
Linux: ~/.config/inkscape/extensions/

File yang dicopy:
- karyacnc1.py
- karyacnc1.inx
- folder websocket/
```

**Kirim ke KaryaCNC:**
```
1. Jalankan aplikasi KaryaCNC
2. Di Inkscape: Extensions → KaryaCNC → Send to KaryaCNC
3. Klik Apply
4. Desain muncul di preview KaryaCNC!
```

---

### 3️⃣ Process & Kirim ke Mesin (1 menit)

**Atur Parameter:**
```
Mode: CNC atau Laser
Speed: 1000 mm/min (start dari sini)
Power: 100% (untuk laser)
Z Down: -1 mm (untuk CNC)
```

**Generate G-code:**
```
Klik: [Process] → Preview update → [Send G-code]
```

---

## 🎨 Color Code Cheat Sheet

| Warna | Kode | Operasi | Mode |
|-------|------|---------|------|
| ⬛ Black | `#000000` | **CUT** | CNC/Laser |
| 🟥 Red | `#FF0000` | **TEXT** | Laser only |
| 🟦 Blue | `#0000FF` | **ENGRAVE** | Laser only |
| 🩵 Aqua | `#00FFFF` | **V-CARVE** | CNC only |
| 🟣 Purple | `#800080` | **POCKET** | CNC only |
| 🟢 Green | `#00FF00` | **MARK** | CNC only |

---

## ⚙️ Parameter Default yang Aman

### Untuk CNC Router:
```
Speed: 800-1200 mm/min (tergantung material)
Z Down: -0.5 mm (untuk tes pertama)
Repeat: 1-3 passes
Tool: Stroke width = tool diameter
```

### Untuk Laser:
```
Speed: 100-500 mm/min (tergantung power laser)
Power: 50-80% (start rendah, naikkan jika perlu)
DPI: 100-300 (higher = lebih detail, lebih lambat)
```

---

## 🚨 Troubleshooting Cepat

| Masalah | Solusi |
|---------|--------|
| Extension tidak muncul | Restart Inkscape, cek lokasi folder |
| Data tidak sampai | Cek IP (default: 127.0.0.1), pastikan KaryaCNC running |
| Preview kosong | Object to Path dulu, cek stroke color |
| G-code error | Cek feed rate tidak terlalu tinggi |
| Offset salah | Cek stroke-width = tool diameter |

---

## 📞 Butuh Bantuan?

- 📧 Email: ryannining@gmail.com
- 📱 WhatsApp: 083838461040
- 🎥 Video Tutorial: [YouTube link]
- 📚 Dokumentasi Lengkap: `DOKUMENTASI.md`

---

**Selamat mencoba!** 🎉
