# 📝 Pertanyaan Dokumentasi KaryaCNC CAM

> File ini dibuat untuk melengkapi dokumentasi karyaCNC.  
> Silakan isi jawaban yang kamu ketahui, sisanya bisa dikerjakan bareng.

---

## 1. 📋 OVERVIEW PRODUK

### 1.1 Identitas Produk

| Pertanyaan            | Jawaban                              |
| --------------------- | ------------------------------------ |
| Nama produk lengkap   | KaryaCNC                             |
| Versi saat ini        | v1.5.0                               |
| Tanggal rilis pertama | 2019                                 |
| Tagline/one-liner     | Inkscape -> gcode -> wifi cnc        |
| Target user utama     | Hobby CNC / Professional / Education |
| Bahasa yang didukung  | Indonesia / English                  |

### 1.2 Value Proposition

- **Apa masalah utama yang diselesaikan karyaCNC?**
  - [x] Contoh: "GRBL terlalu basic, Mach4 terlalu mahal dan kompleks"
- **Apa keunggulan utama dibanding kompetitor?**
  - [x] Contoh: "Semua-in-satu: CAM + Controller + Preview"
  - [x] Contoh: "Bahasa Indonesia"
  - [x] Contoh: "Free dan open source"

---

## 2. 🎯 FITUR & FUNCTIONALITY

### 2.1 Mode Mesin yang Didukung

| Mode          | Status   | Keterangan                                                                                                                     |
| ------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------ |
| Laser         | ✅/⚠️/❌ | cut/engrave/marking                                                                                                            |
| CNC Router    | ✅/⚠️/❌ | 3-axis only                                                                                                                    |
| Plasma Cutter | ✅/⚠️/❌ | bisa tapi dianggap seperti laser                                                                                               |
| 3D Printer    | ✅/⚠️/❌ | pernah ada fitur bikin wall (extrude 2D outline ke Z)                                                                          |
| Foam Cutter   | ✅/⚠️/❌ | blom dicoba, sepertinya sama seperti router, tool selalu on. namun hanya outer line (tidak bisa pindah ke inner hole misalnya) |

**Yang perlu dijelaskan:**

- Apa bedanya masing-masing mode secara teknis? (G-code yang dihasilkan berbeda?): iya beda di penanganan Z dan tool
- Apakah bisa switch mode saat runtime? kalo maksudnya firmware CNC nya ya harus setting sesuai mesin, kalau maksudnya karyacncCAM kan ada pilihan output laser/CNC

### 2.2 CAM Operations (Vector)

| Operation      | Status | Warna Stroke | Keterangan                                                                                                                                                                                 |
| -------------- | ------ | ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Cut (Outline)  | ✅/    | Black        | benar                                                                                                                                                                                      |
| V-Carve        | ✅/    | Aqua/Cyan    | benar                                                                                                                                                                                      |
| Pocket         | ✅/    | Purple       | benar                                                                                                                                                                                      |
| Engrave        | ✅/    | Blue         | ada biru muda (rgb(0,0,255)) dan tua rgb(0,0,128) untuk 1/2 resolusi DPI                                                                                                                   |
| Drill          | ✅/    | Black        | disetting di option keliling shape yang akan diconvert ke drill                                                                                                                            |
| Mark           | ✅/    | Green        | benar, bisa untuk penataan (anggap hijau sebagai bentuk bahan), pengaruh ke koordinat awal                                                                                                 |
| Start position | ✅/    | Teal         | buat objek kecil (akan diambil titik tengahnya, dianggap head tool mulai dari situ), misal kita cutting lingkaran, tapi headnya dari titik yg ditentukan custumer (sudah dititik di bahan) |
| Batasi engrave | ✅/    | Yellow       | batasi area yang akan diengrave (jika tidak ada, maka akan diengrave seluruh area)                                                                                                         |
| cutting tab    | ✅/    | Maroon       | buat tab di cutting path, harus diatur di option, defaultnya tidak ada tab. tab akan dibuat di semua path yang berpotongan                                                                 |
**Yang perlu dijelaskan:**

- Bagaimana cara user menentukan operation di Inkscape? (warna stroke?), ya warna stroke
- Apakah semua operation sudah fully tested? saya sudah pakai lebih dari 5 tahun
- Operation mana yang paling sering dipakai user? Laser : cutting (hitam), merah marking, biru grafir. Merah bisa dipakai untuk menandai akrilik/supaya kertas pelapis bisa dikelupas, nanti akan dicat.

### 2.3 CAM Operations (Raster/Image)

| Operation             | Status | Keterangan                                                                                                                                 |
| --------------------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Raster Engrave        | ✅/    | support image di inkscape dengan stroke kuning untuk membatasi area yang akan diengrave (jika tidak ada, maka akan diengrave seluruh area) |
| Image Trace (Potrace) | ✅/    | Sebaiknya di Inkscape saja, meski ada fitur paste gambar ke karyacnc, namun itu fitur lama                                                 |
| Halftone              | ✅/    | ya dither itu ada pilihan di menu bitmap engrave di karyacnc                                                                               |
| Image processing      | ✅/    | ada fitur di menu bitmap engrave di karyacnc untuk processing image (gamma, sharpness, brightness,invert, etc)                             |

### 2.4 Toolpath Features

| Feature                            | Status   | Keterangan |
| ---------------------------------- | -------- | ---------- |
| Tool radius compensation (offset)  | ✅  | Ya, input endmill dan centang PLT (short cut anggap diameter 0, misal untuk laser) entah saya kasi nama PLT dari mana asalnya      |
| Tabs untuk CNC                     | ✅ | ada, bisa manual dengan garis stroke warna maroon, maka semua path cutting yg berpotongan akan dibuatkan tab        |
| Overcut/Dogbone                    | ✅ | Ya, sangat mempermudah untuk cutting case atau part di mesin cnc router, tanpa pusing membuat di inkscape        |
| Lead-in/Lead-out                   | ✅ | experimental        |
| Ramping (gradual Z plunge)         | ✅ | Ya, sangat membantu untuk cutting case atau part di mesin cnc router, tanpa pusing membuat di inkscape        |
| Path sorting (travel optimization) | ✅ | opsional untuk user        |
| Multiple passes (step down)        | ✅ | ya, ada input repeat di sebelah kanan kecepatan cutting        |

**Yang perlu dijelaskan:**

- Bagaimana cara user setting tabs? (jumlah, posisi, height). Tabs akan mengikuti setting di Option (tiap berapa mm, jumlah maximal, dan offset) atau kalau ada garis maroon yang bersinggungan dengan path cutting, maka akan dibuatkan tab di semua potongan tersebut.
- Apakah offset sudah handle inside/outside contour dengan benar? ya, offset akan diatur sesuai dengan contour, apakah inside atau outside. bisa dibalik user dengan cara ada kotak hijau (bahan, namun diberi fill selain None), atau shape yang akan diinvert diberi fill yellow

---

## 3. 🔧 WORKFLOW & INTEGRASI

### 3.1 Inkscape Extension

- **Versi Inkscape yang kompatibel**: 1.2+
- **Cara install extension**: ada menu di karyacncCam -> Install Extension
- **Apakah extension support multi-page SVG?**: di Inkscape shapes apapun yang diselect itulah yang akan dikirim
- **Apakah support text object (harus convert to path dulu)?**: ya, harus convert ke path dulu
- **Apakah support clipped paths?**: tidak
- **Apakah support patterns?**: tidak

### 3.2 Data Flow

```
Inkscape → [WebSocket] → Go Backend → [Wails Event] → Frontend JS → G-code
```

**Yang perlu dijelaskan:**

- Apakah ada validasi data di tiap step? tidak ada, user validasi dari preview yang muncul di karyacnc. misal garis hijau,merah,biru di inkscape akan muncul hijau, selain itu akan dianggap hitam, jadi user harus liat preview sebelum upload job  
- Apa yang terjadi kalau WebSocket putus di tengah transfer? error di inkscape, upload ulang
- Apakah ada auto-reconnect? inkscape extensionnya hanya 1x konek upload close

### 3.3 Output G-code

- **Controller yang tested**: ???

  - [ ] GRBL
  - [ ] GRBL-Mega
  - [ ] Marlin
  - [ ] Smoothieware
  - [ ] LinuxCNC
  - [ ] Mach3/4
  - [ ] Lainnya: ESP8266 firmware buatan saya sendiri

- **G-code dialect yang dihasilkan**: ???
  - [ ] Standard G-code
  - [ ] GRBL-specific
  - [ ] Laser mode (M3/M4/M5)
  - [ ] CNC mode
Sepertinya koordinat Y nya terbalik dari mesin pada umumnya, karena di esp8266 cnc saya, yg tampak di inkscape ya sesuai di mesin, misal kotak dan segitga dibawahnya ya di laser seperti itu
---

## 4. 🐛 KNOWN ISSUES & LIMITATIONS
Limitasinya menyesuaikan kontroller, tidak ada Arc G2/G3, akan diubah menjadi linear interpolation.
### 4.1 Bugs yang Sudah Diketahui

| Bug | Severity     | Status         | Keterangan |
| --- | ------------ | -------------- | ---------- |
| ??? | High/Med/Low | Open/Fixed/WIP | ???        |
| ??? | High/Med/Low | Open/Fixed/WIP | ???        |

### 4.2 Limitations

- **Maksimum ukuran file SVG**: tidak ada, karena inkscape kirim ke karyacnccam tidak dalam format SVG, melainkan dalam bentuk path.
- **Maksimum jumlah paths**: tidak terbatas
- **Maksimum complexity V-carve**: semakin rumit semakin lama (bisa hang/lambat?)
- **Browser yang support**: memakai framework sendiri wails, standalone exe

### 4.3 Edge Cases yang Belum Handle

- [x] Self-intersecting paths
- [x] Open paths untuk pocketing
- [x] Very small features (< 0.1mm)
- [x] Deep V-carve (angle validation)

---

## 5. 🧪 TESTING STATUS

### 5.1 Test Coverage

| Komponen              | Status Test | Keterangan                              |
| --------------------- | ----------- | --------------------------------------- |
| Inkscape Extension    | ✅    | Ada unit test? tidak ada, test langsung saja                          |
| Offset Calculation    | ✅    | Sudah verify hasil? sudah saya pakai untuk membuat part2 mesin cnc                     |
| V-carve Algorithm     | ✅    | Sudah compare dengan F-Engrave/Carveco? algoritma tidak sama |
| G-code Output         | ✅    | Sudah test di mesin nyata? tested di worksop saya              |
| Machine Communication | ✅    | Test dengan hardware? upload job lewat wifi                   |

### 5.2 Test Files

- Apakah ada collection test files (SVG) untuk regression testing? blom ada
- Lokasi test files: blom ada

---

## 6. 📚 DOKUMENTASI YANG PERLU DIBUAT

### 6.1 User Documentation (Priority)

- [ ] **Quick Start Guide** - Install → First cut dalam 10 menit
- [ ] **Inkscape Workflow** - Step-by-step dari desain ke G-code
- [ ] **Parameter Reference** - Penjelasan setiap setting (feeds, speeds, offset, tabs, etc)
- [ ] **Color Code Reference** - Warna stroke → Operation mapping
- [ ] **Troubleshooting Guide** - Common problems & solutions
- [ ] **G-code Output Reference** - Format & controller compatibility

### 6.2 Developer Documentation

- [ ] **Architecture Overview** - Diagram sistem
- [ ] **Module Documentation** - Penjelasan tiap file JS/Go
- [ ] **API Documentation** - WebSocket protocol spec
- [ ] **Build Instructions** - How to build from source
- [ ] **Contribution Guide** - How to contribute

### 6.3 Video Tutorials (Ideas)

- [ ] Install karyaCNC di Windows/Mac/Linux
- [ ] Install Inkscape extension
- [ ] First project: Simple cut
- [ ] V-carve tutorial
- [ ] Pocketing tutorial
- [ ] Troubleshooting common issues

---

## 7. 🔧 TECHNICAL DETAILS

### 7.1 Dependencies

| Komponen      | Library         | Versi | Purpose            |
| ------------- | --------------- | ----- | ------------------ |
| Path Clipping | ClipperLib      | ???   | Offset calculation |
| Image Tracing | Potrace         | ???   | Raster to vector   |
| Editor        | Diy      | ???   | G-code editing     |
| Canvas        | Infinite Canvas | ???   | Preview rendering  |

**Yang perlu dicek:**

- Apakah semua license compatible dengan project-mu?
- Apakah ada library yang sudah deprecated/outdated?

### 7.2 Performance

- **Waktu processing untuk 1000 paths**: ???
- **Waktu V-carve untuk kompleks design**: ???
- **Memory usage untuk large SVG**: ???

### 7.3 Compatibility

- **Minimum OS requirement**: ???
- **Browser requirement (if web version)**: ???
- **Inkscape version**: ???

---

## 8. 🚀 ROADMAP & FUTURE PLANS

### 8.1 Short Term (1-3 bulan)

- [ ] Fix bug ???
- [ ] Fitur ???
- [ ] Dokumentasi ???

### 8.2 Medium Term (3-6 bulan)

- [ ] Fitur ???
- [ ] Improvement ???

### 8.3 Long Term (6+ bulan)

- [ ] Fitur ???
- [ ] Platform ???

---

## 9. 🤝 KONTRIBUSI & KOMUNITAS

- **Lisensi**: ??? (GPL/MIT/Apache/Other?)
- **GitHub Repository**: ???
- **Discord/Forum**: ???
- **Cara kontribusi**: ???
- **Code style guide**: ???

---

## 10. ✅ ACTION ITEMS (Dari Analisis Saya)

### Critical (Sebelum Publish)

- [ ] **Fix potential bug**: `costy-x.js` line ~100+ - ada banyak variabel global, risk naming collision
- [ ] **Refactor**: Pisahkan business logic dari UI logic di `costy-x.js` dan `cnc.js`
- [ ] **Add error handling**: WebSocket connection failure tidak ada retry logic yang jelas
- [ ] **Input validation**: SVG parsing belum ada validation untuk malformed input

### High Priority

- [ ] **Unit tests**: Minimal untuk offset calculation dan V-carve
- [ ] **Documentation**: Color code reference (critical untuk user)
- [ ] **Test files**: Buat collection SVG test files

### Medium Priority

- [ ] **Performance**: V-carve algorithm bisa di-optimize dengan spatial hashing
- [ ] **UX**: Add progress indicator untuk operation yang lambat
- [ ] **Mobile**: Frontend belum responsive untuk mobile

### Nice to Have

- [ ] **Localization**: Complete English translation
- [ ] **Plugin system**: Allow third-party extensions
- [ ] **Cloud sync**: Save projects to cloud

---

## CATATAN ANALISIS

Dari analisis kode, berikut struktur yang saya temukan:

### File Utama:

1. **`app.go`** - Backend Go (Wails), handle WebSocket, file upload, machine communication
2. **`costy-x.js`** - Main CAM logic (4000+ lines!), parsing, offset, toolpath generation
3. **`cnc.js`** - G-code generation, V-carve, pocket, HTTP upload
4. **`karyacnc1.py`** - Inkscape extension
5. **`gcodex.js`** - Binary compression untuk G-code
6. **`karyacnc.js`** - Core utilities dan globals

### Issues yang Terlihat:

1. **Code Organization**: `costy-x.js` terlalu besar (4000+ lines), mixing banyak concerns
2. **Global Variables**: Banyak variabel global yang bisa conflict
3. **Error Handling**: Minimal error handling untuk edge cases
4. **Documentation**: Hampir tidak ada inline documentation

### Strengths:

1. **Feature Complete**: V-carve, pocket, laser, CNC, plasma - semua ada
2. **Integration**: Inkscape → CAM → Machine seamless
3. **Performance**: Clipper.js untuk offset sangat cepat

---

**Silakan isi jawaban di atas, nanti saya bisa bantu:**

1. Buat dokumentasi lengkap berdasarkan jawaban
2. Refactor code yang terlalu kompleks
3. Setup testing framework
4. Buat tutorial/tips berdasarkan fitur yang ada

Apa yang mau dikerjain dulu? 🛠️
