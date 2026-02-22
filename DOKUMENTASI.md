# 📘 Dokumentasi KaryaCNC CAM

> **Versi**: 1.0  
> **Tanggal**: 2025-02-18  
> **Fokus**: CNC Router & Laser Cutter  
> **Target User**: Hobbyist, Maker, Small Workshop

---

## 📋 Daftar Isi

1. [Overview](#1-overview)
2. [Fitur Utama](#2-fitur-utama)
3. [Arsitektur Sistem](#3-arsitektur-sistem)
4. [Workflow](#4-workflow)
5. [Color Code Reference](#5-color-code-reference-) ⭐ Penting
6. [Parameter Settings](#6-parameter-settings)
7. [CAM Operations](#7-cam-operations)
8. [G-Code Generation](#8-g-code-generation)
9. [Machine Control](#9-machine-control)
10. [Troubleshooting](#10-troubleshooting)

---

## 1. Overview

KaryaCNC adalah aplikasi CAM (Computer Aided Manufacturing) yang mengubah desain vector (SVG) dari Inkscape menjadi G-code untuk mesin CNC Router dan Laser Cutter.

### 🎯 Value Proposition

- **All-in-one**: Dari desain Inkscape → Preview → G-code → Kirim ke mesin
- **Color-coded operations**: Warna stroke menentukan jenis operasi
- **Real-time preview**: Lihat hasil G-code sebelum dikirim ke mesin
- **Multi-mode**: Support CNC Router dan Laser Cutter
- **Free**: Open source, tidak ada biaya license

### 🖥️ Tech Stack

| Komponen | Teknologi |
|----------|-----------|
| Backend | Go + Wails v2 (Desktop framework) |
| Frontend | Vanilla JavaScript + HTML |
| Editor | Ace Editor (syntax highlighting) |
| Graphics | HTML5 Canvas |
| Path Clipping | Clipper.js |
| Motion Planning | Custom CNC Planner (cncplanner.js) |

---

## 2. Fitur Utama

### ✅ CNC Router Mode (`CMD_CNC`)

| Fitur | Status | Keterangan |
|-------|--------|------------|
| Profile Cut | ✅ | Cut outline dengan tool compensation |
| Pocketing | ✅ | Area clearing dengan spiral pattern |
| V-Carving | ✅ | 3D engraving dengan V-bit |
| Drilling | ✅ | Spot drilling untuk hole |
| Tabs | ✅ | Holding tabs untuk prevent workpiece movement |
| DogBone | ✅ | Sharp corner compensation |
| Multiple Passes | ✅ | Step-down cutting |
| Ramping | ✅ | Gradual Z plunge |

### ✅ Laser Cutter Mode (`CMD_LASER`)

| Fitur | Status | Keterangan |
|-------|--------|------------|
| Vector Cut | ✅ | Cut dengan power control |
| Engrave | ✅ | Raster engraving dengan dithering |
| Smart Engrave | ✅ | Skip white space optimization |
| Outline Engrave | ✅ | Border-only engraving |
| Variable Power | ✅ | Power based on grayscale |

### ⚠️ Non-Functional (Sisa kode, tidak aktif)

| Fitur | Status | Note |
|-------|--------|------|
| Plasma Cutter | ❌ | Ada sisa kode, tidak di-maintain |
| 3D Printer | ❌ | Ada sisa kode, tidak di-maintain |
| Foam Cutter | ❌ | Ada sisa kode, tidak di-maintain |

---

## 3. Arsitektur Sistem

### 📁 Struktur File

```
karyacnc/
├── app.go                    # Backend Go (Wails)
├── main.go                   # Entry point
├── wails.json               # Wails config
│
├── frontend/
│   ├── index.html           # Main UI
│   ├── public/              # Static assets
│   │   ├── karyacnc.js      # Core utilities, constants, DOM helpers
│   │   ├── appcore.js       # Main CAM logic, path processing
│   │   ├── cnc.js           # G-code algorithms, V-carve, pocket
│   │   ├── cncplanner.js    # Motion planner
│   │   ├── gcodex.js        # G-code compression
│   │   ├── clipper.js       # Path clipping library
│   │   ├── ace.js           # Code editor
│   │   └── Potrace.js       # Image tracing
│   │
│   └── inkscape_ex/         # Inkscape Extension
│       ├── karyacnc1.py     # Main extension script
│       ├── karyacnc1.inx    # Extension metadata
│       └── websocket/       # Embedded websocket client
│
└── nestjs/                  # SVG Nesting tool (separate)
```

### 🔄 Data Flow

```
┌─────────────┐     WebSocket      ┌─────────────┐
│  Inkscape   │ ═══════════════════▶│  Go Backend │
│  Extension  │  (custom format)    │   (Wails)   │
└─────────────┘                     └──────┬──────┘
                                           │ Wails Event
                                           ▼
                                    ┌─────────────┐
                                    │   Frontend  │
                                    │  JavaScript │
                                    └──────┬──────┘
                                           │
                    ┌──────────────────────┼──────────────────────┐
                    ▼                      ▼                      ▼
              ┌─────────┐          ┌─────────────┐         ┌──────────┐
              │  Parse  │          │   Process   │         │  Preview │
              │  SVG    │─────────▶│   Paths     │────────▶│  Canvas  │
              └─────────┘          └─────────────┘         └──────────┘
                                           │
                                           ▼
                                    ┌─────────────┐
                                    │   G-code    │
                                    │  Generation │
                                    └──────┬──────┘
                                           │
                    ┌──────────────────────┼──────────────────────┐
                    ▼                      ▼                      ▼
              ┌─────────┐          ┌─────────────┐         ┌──────────┐
              │   Save  │          │   Upload    │         │   Send   │
              │  File   │          │    HTTP     │         │  Serial  │
              └─────────┘          └─────────────┘         └──────────┘
```

---

## 4. Workflow

### Step-by-Step: Dari Desain ke G-code

#### Step 1: Desain di Inkscape

1. Buka Inkscape
2. Buat desain menggunakan paths/shapes
3. **Stroke color** menentukan operasi (lihat [Color Code](#5-color-code-reference-))
4. Convert text to path (Path → Object to Path)
5. Simpan sebagai SVG (Save As → Plain SVG)

#### Step 2: Install Inkscape Extension

```bash
# Copy extension files ke Inkscape extensions folder
# Windows: %APPDATA%\inkscape\extensions\
# Linux: ~/.config/inkscape/extensions/
# Mac: ~/Library/Application Support/Inkscape/extensions/

cp frontend/inkscape_ex/karyacnc1.py [inkscape-extensions]/
cp frontend/inkscape_ex/karyacnc1.inx [inkscape-extensions]/
cp -r frontend/inkscape_ex/websocket [inkscape-extensions]/
```

#### Step 3: Kirim ke KaryaCNC

1. Jalankan KaryaCNC aplikasi
2. Di Inkscape: Extensions → KaryaCNC → Send to KaryaCNC
3. Pastikan IP address sesuai (default: 127.0.0.1)
4. Klik Apply

#### Step 4: Process di KaryaCNC

1. Data akan muncul di canvas preview
2. Atur parameter cutting (speed, power, offset, etc)
3. Klik **Process** untuk generate G-code
4. Preview akan update dengan toolpath

#### Step 5: Kirim ke Mesin

**Option A: Via HTTP Upload** (untuk controller dengan WiFi)
1. Masukkan IP mesin di field "WS IP"
2. Klik **Send G-code**

**Option B: Via Serial** (jika diimplementasikan)
1. Pilih COM port
2. Set baud rate (default: 115200)
3. Klik **Connect** kemudian **Start**

---

## 5. Color Code Reference ⭐

**INI PENTING!** Warna stroke di Inkscape menentukan operasi CAM.

### 🎨 Color → Operation Mapping

| Warna Stroke | Hex Code | Operasi | Mode | Keterangan |
|--------------|----------|---------|------|------------|
| **Black** | `#000000` | **Cut** | CNC/Laser | Potong outline dengan offset |
| **Red** | `#FF0000` | **PLT Mode** | Laser | Hershey text, no offset |
| **Blue** | `#0000FF` | **Engrave** | Laser | Raster engraving |
| **Aqua/Cyan** | `#00FFFF` | **V-Carve** | CNC | 3D V-bit carving |
| **Purple** | `#800080` | **Pocket** | CNC | Area clearing |
| **Green** | `#00FF00` | **Marking** | CNC | Tanda saja (shallow) |

### 📐 Style Properties

| Property | Format | Keterangan |
|----------|--------|------------|
| `stroke-width` | number (mm) | Tool diameter |
| `stroke` | hex color | Operation type |
| `fill` | hex color | V-carve: fill color |

### 📝 Contoh di Inkscape

```
# Object 1: Black stroke, width 3mm → Cut dengan 3mm end mill
stroke: #000000
stroke-width: 3

# Object 2: Blue stroke → Engrave raster
stroke: #0000FF

# Object 3: Aqua stroke → V-carve
stroke: #00FFFF
fill: #FF00FF (untuk parameter tambahan)
```

---

## 6. Parameter Settings

### ⚙️ Main Settings (Panel Kiri)

| Parameter | Default | Unit | Keterangan |
|-----------|---------|------|------------|
| **Scale** | 1 | ratio | Scale factor X,Y |
| **Start at** | 0,0 | mm | Offset posisi start |
| **Final Z** | 0 | mm | Z akhir setelah cutting |

### 🔧 Advanced Settings

| Parameter | Default | Unit | Keterangan |
|-----------|---------|------|------------|
| **Curve Quality** | 0.1 | mm | Segment curve resolution |
| **Auto tab** | 200,6 | mm,count | Tab spacing, max tabs |
| **Tab offset** | 0 | mm | Tab position offset |
| **Tab inside** | checked | bool | Tab di dalam/luar path |
| **DogBone min** | 14 | mm | Minimum length untuk dogbone |
| **DogBone** | unchecked | bool | Enable sharp corner compensation |
| **DogBone angle** | 110 | deg | Maximum angle untuk dogbone |

### 🚀 Speed Settings

| Parameter | Default | Unit | Keterangan |
|-----------|---------|------|------------|
| **Feed** | 1000 | mm/min | Cutting speed |
| **Plunge** | 1000 | mm/min | Z-down speed |
| **Travel** | 4000 | mm/min | Rapid move speed |
| **First speed** | 1x | ratio | First pass speed multiplier |

### 🔥 Laser Settings

| Parameter | Default | Unit | Keterangan |
|-----------|---------|------|------------|
| **Red feed** | 20 | mm/min | PLT mode feed |
| **Red power** | 100 | % | PLT mode power |
| **Blue feed** | 200 | mm/min | Engrave feed |
| **Blue power** | 100 | % | Engrave power |
| **Blue DPI** | 100 | dpi | Raster resolution |
| **Blue angle** | 0 | deg | Raster line angle |
| **Laser offset** | 0.1 | mm | Beam width compensation |
| **Overshoot** | 5 | mm | Laser overshoot distance |

### 🛠️ CNC Settings

| Parameter | Default | Unit | Keterangan |
|-----------|---------|------|------------|
| **Z down** | -1 | mm | Cutting depth per pass |
| **Repeat** | 1 | count | Number of passes |
| **Spindle OFF-ON** | 0 | % | Spindle speed when idle |
| **Dwell** | 0 | s | Pause time at start |
| **Ramp down** | unchecked | bool | Gradual Z plunge |
| **Finish line** | 0.1 | mm | Finish pass offset |

---

## 7. CAM Operations

### 7.1 Profile Cut (Black Stroke)

**CNC Mode:**
- Tool radius compensation via Clipper.js offset
- Inside/outside offset otomatis berdasarkan clockwise/ccw
- Tab support untuk hold workpiece
- DogBone untuk sharp corners

**Laser Mode:**
- Vector cut dengan power control
- No offset (laser beam width compensation via `laserofs`)

### 7.2 V-Carve (Aqua Stroke)

**Algoritma:**
1. Segmentasi path dengan step size
2. Spatial grid untuk collision detection
3. Binary search untuk radius maksimum per segment
4. Convert radius to depth: `depth = -radius / tan(v_angle/2)`

**Parameter:**
- V-bit angle (default: 90°)
- Max depth
- Step size (precision)

### 7.3 Pocketing (Purple Stroke)

**Algoritma:**
1. Offset inward dengan step-over
2. Spiral pattern dari luar ke dalam
3. Connect offsets dengan ramp moves

**Parameter:**
- Step over ( typically 40-60% tool diameter)
- Clearing strategy

### 7.4 Engrave (Blue Stroke)

**Raster Mode:**
1. Convert to raster lines dengan DPI setting
2. Apply dithering (Floyd-Steinberg)
3. Generate G-code dengan power modulation

**Options:**
- Smart engrave: Skip white space
- Outline only: Border engraving
- Variable power: Based on grayscale

---

## 8. G-Code Generation

### Supported G-code Commands

```
G0  - Rapid move
G1  - Linear move
G2  - Clockwise arc (jika support)
G3  - Counter-clockwise arc (jika support)
G4  - Dwell
G20 - Inch mode
G21 - Metric mode
G90 - Absolute positioning
G91 - Relative positioning
G92 - Set position

M3  - Spindle ON (CW)
M4  - Spindle ON (CCW) - Laser mode
M5  - Spindle OFF
M8  - Coolant ON
M9  - Coolant OFF
```

### G-Code Structure

```gcode
; Header
G21          ; Metric
G90          ; Absolute
M3 S255      ; Spindle ON (max power untuk laser)

; Initialization
G0 Z5 F4000  ; Safe height
G0 X10 Y10   ; Move to start

; Cutting
G1 Z-1 F300  ; Plunge
G1 X20 Y10 F1000 ; Cut
...

; Footer
G0 Z5        ; Retract
M5           ; Spindle OFF
G0 X0 Y0     ; Return home
```

### Binary Compression (gcodex.js)

Untuk transfer yang lebih cepat, G-code bisa dikompres ke format binary:
- XY: 2 bytes per axis (resolution 0.01mm)
- Z: 1 byte (resolution 0.1mm)
- F: 2 bytes
- S: 1 byte

---

## 9. Machine Control

### WebSocket Communication

**Port:** 8888 (default)

**Protocol:**
```
Client (Inkscape) → Server (KaryaCNC)
Format: Text chunks dengan marker ">REVECTOR2"

X:1.0
P:#000000:#ffffff:0
10.5,20.3
15.2,25.8
>REVECTOR2
```

### HTTP Upload

**Endpoint:** `http://[IP]/upload`

**Method:** POST multipart/form-data

### Serial Communication (jika diimplementasikan)

**Default:** 115200 baud

**Flow Control:**
- Wait for `ok` response sebelum send next line
- Buffer size: 128 bytes

---

## 10. Troubleshooting

### ❌ Inkscape Extension tidak muncul

**Solusi:**
1. Cek lokasi extensions folder
2. Pastikan `karyacnc1.py` dan `karyacnc1.inx` ada di folder yang sama
3. Restart Inkscape

### ❌ Data tidak sampai ke KaryaCNC

**Solusi:**
1. Cek IP address (default: 127.0.0.1 untuk local)
2. Pastikan KaryaCNC sudah running
3. Cek firewall (port 8888)

### ❌ Preview kosong

**Solusi:**
1. Pastikan paths sudah convert ke path (bukan shape/text)
2. Cek stroke color sudah sesuai color code
3. Klik **Process** untuk generate toolpath

### ❌ G-code tidak jalan di mesin

**Solusi:**
1. Cek controller compatibility (GRBL/Marlin/smoothieware)
2. Pastikan G-code dialect sesuai
3. Cek feed rate tidak terlalu tinggi

### ❌ Offset tidak sesuai

**Solusi:**
1. Cek `stroke-width` di Inkscape (mm)
2. Untuk CNC: tool diameter = stroke-width
3. Untuk Laser: gunakan `laserofs` untuk beam width

---

## 📚 Appendix

### A. Keyboard Shortcuts

| Key | Action |
|-----|--------|
| Ctrl+S | Save G-code |
| Ctrl+O | Open file |
| Space | Pause/Resume |

### B. File Formats

**Input:**
- SVG (via Inkscape extension)
- G-code (untuk edit/verify)

**Output:**
- .gcode (plain text)
- .gx (compressed binary)

### C. Resource Links

- GitHub: [repo URL]
- Inkscape: https://inkscape.org
- GRBL: https://github.com/gnea/grbl
- Clipper: http://www.angusj.com/delphi/clipper.php

---

*Dokumen ini dibuat untuk membantu user memahami dan menggunakan KaryaCNC secara efektif.*
