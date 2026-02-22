# 🧪 Test Files Scenario - KaryaCNC

> Kumpulan test case untuk memastikan KaryaCNC berjalan dengan baik.
> User (Ryan) perlu buat screenshot/video untuk masing-masing test.

---

## 📋 Screenshot Checklist

**Format screenshot:** PNG/JPG, 1920x1080 atau viewport penuh  
**Format video:** MP4, 30fps (untuk animated tests)  
**Naming:** `test_[number]_[name].png`

---

## 🎯 BASIC FUNCTIONALITY TESTS

### Test 1: Application Launch
**Purpose:** Verify app starts correctly

**Steps:**
1. Double-click KaryaCNC executable
2. Wait for window to fully load

**Screenshot needed:**
- [ ] Full window screenshot (Show title bar, menu, panels)
- [ ] Close-up panel kiri (settings)
- [ ] Close-up panel kanan (preview area)

**Expected:**
- Window title: "KaryaCNC"
- No error dialogs
- Canvas preview area kosong/placeholder
- Settings panel dengan default values

**Filename:** `test_01_launch.png`

---

### Test 2: Inkscape Extension Menu
**Purpose:** Verify extension installed correctly

**Steps:**
1. Open Inkscape
2. Create simple rectangle
3. Click Extensions menu

**Screenshot needed:**
- [ ] Extensions menu expanded
- [ ] KaryaCNC submenu visible
- [ ] "Send to KaryaCNC" option

**Expected:**
- Menu path: Extensions → KaryaCNC → Send to KaryaCNC

**Filename:** `test_02_extension_menu.png`

---

## 🎨 COLOR CODE TESTS

### Test 3: Black Stroke - Cut Operation (CNC)
**Purpose:** Test basic profile cut

**Inkscape Setup:**
1. Create rectangle: 50mm x 30mm
2. Fill: None
3. Stroke: BLACK (#000000)
4. Stroke width: 3mm

**Screenshot needed:**
- [ ] Inkscape dengan shape (tampilkan color swatch)
- [ ] KaryaCNC setelah kirim (preview muncul)
- [ ] Settings panel (CNC mode selected)
- [ ] Close-up preview dengan toolpath
- [ ] G-code panel (show generated code)

**Expected:**
- Shape muncul di preview
- Toolpath menunjukkan offset 1.5mm (1/2 stroke width)
- G-code contains G1 moves

**Filename:** `test_03_black_cnc.png`

---

### Test 4: Black Stroke - Cut Operation (Laser)
**Purpose:** Test laser vector cut

**Inkscape Setup:**
1. Create circle: diameter 20mm
2. Fill: None
3. Stroke: BLACK (#000000)
4. Stroke width: 0.5mm

**KaryaCNC Setup:**
- Mode: Laser
- Feed: 100
- Power: 100%

**Screenshot needed:**
- [ ] Settings panel (Laser mode)
- [ ] Preview dengan toolpath
- [ ] G-code (show M3 S255 commands)

**Expected:**
- Toolpath mengikuti outline
- G-code menggunakan laser commands (M3/M5)

**Filename:** `test_04_black_laser.png`

---

### Test 5: Red Stroke - PLT Mode (Laser)
**Purpose:** Test text engraving

**Inkscape Setup:**
1. Create text: "TEST"
2. Font: Sans-serif, 20mm
3. Path → Object to Path
4. Stroke: RED (#FF0000)
5. Stroke width: 0.5mm

**Screenshot needed:**
- [ ] Inkscape dengan text
- [ ] KaryaCNC preview
- [ ] Close-up toolpath (show single line)

**Expected:**
- Text terbaca di preview
- Toolpath single line (no offset)

**Filename:** `test_05_red_plt.png`

---

### Test 6: Blue Stroke - Engrave (Laser)
**Purpose:** Test raster engraving

**Inkscape Setup:**
1. Import simple grayscale image (logo/icon)
2. Path → Trace Bitmap (jika perlu)
3. Fill: None
4. Stroke: BLUE (#0000FF)
5. Stroke width: 0.5mm

**KaryaCNC Setup:**
- Enable Engrave: ON
- Blue DPI: 100

**Screenshot needed:**
- [ ] Original image di Inkscape
- [ ] Settings panel (Engrave options)
- [ ] Preview dengan raster pattern
- [ ] G-code panel (show raster commands)

**Expected:**
- Preview menunjukkan horizontal lines
- G-code banyak G1 dengan S (power) variations

**Filename:** `test_06_blue_engrave.png`

---

### Test 7: Aqua Stroke - V-Carve (CNC)
**Purpose:** Test 3D V-carving

**Inkscape Setup:**
1. Create text: "VTEST"
2. Font: Bold, 30mm
3. Path → Object to Path
4. Stroke: AQUA (#00FFFF)
5. Fill: MAGENTA (#FF00FF)
6. Stroke width: 0

**KaryaCNC Setup:**
- Mode: CNC
- V-carve settings (jika ada)

**Screenshot needed:**
- [ ] Inkscape dengan text
- [ ] Settings panel
- [ ] Preview 3D (show depth variation)
- [ ] Side view jika ada

**Expected:**
- Toolpath varies in depth
- Center lebih dalam daripada edge

**Filename:** `test_07_aqua_vcarve.png`

---

### Test 8: Purple Stroke - Pocket (CNC)
**Purpose:** Test pocketing

**Inkscape Setup:**
1. Create star shape (complex polygon)
2. Fill: None
3. Stroke: PURPLE (#800080)
4. Stroke width: 0

**KaryaCNC Setup:**
- Mode: CNC
- Tool diameter: 3mm

**Screenshot needed:**
- [ ] Shape di Inkscape
- [ ] Preview dengan spiral pattern
- [ ] Close-up toolpath (show step-over)

**Expected:**
- Spiral pattern dari luar ke dalam
- No toolpath di outside shape

**Filename:** `test_08_purple_pocket.png`

---

## ⚙️ PARAMETER TESTS

### Test 9: Tabs Configuration
**Purpose:** Test tab generation

**Inkscape Setup:**
1. Rectangle: 100mm x 50mm
2. Stroke: BLACK, 3mm

**KaryaCNC Setup:**
- Auto tab: every 30mm, max 4
- Tab offset: 0
- Tab inside: checked

**Screenshot needed:**
- [ ] Settings panel (tab settings)
- [ ] Preview dengan tabs visible
- [ ] Close-up satu tab
- [ ] G-code (show tab G-code)

**Expected:**
- 3-4 tabs di preview
- Tab height sesuai setting

**Filename:** `test_09_tabs.png`

---

### Test 10: Offset/Tool Compensation
**Purpose:** Test inside/outside offset

**Inkscape Setup:**
1. Create two rectangles:
   - Rectangle A: 40mm x 40mm (untuk outside cut)
   - Rectangle B: 20mm x 20mm (untuk inside cut)
2. Stroke: BLACK, 6mm (tool diameter)

**Screenshot needed:**
- [ ] Inkscape dengan dua shapes
- [ ] Preview menunjukkan offset
- [ ] Close-up perbedaan inside/outside

**Expected:**
- Besar shape: offset ke luar
- Kecil shape: offset ke dalam

**Filename:** `test_10_offset.png`

---

### Test 11: Multiple Passes
**Purpose:** Test step-down cutting

**Inkscape Setup:**
1. Circle: diameter 30mm
2. Stroke: BLACK, 3mm

**KaryaCNC Setup:**
- Z Down: -1mm
- Repeat: 5 passes

**Screenshot needed:**
- [ ] Settings panel
- [ ] G-code panel (show Z levels: -1, -2, -3, -4, -5)

**Expected:**
- G-code contains 5 depth levels

**Filename:** `test_11_multipass.png`

---

## 🔧 ADVANCED TESTS

### Test 12: Complex Multi-Color Design
**Purpose:** Test multiple operations in one file

**Inkscape Setup:**
Buat name tag dengan:
1. Outer shape: BLACK stroke (cut)
2. Text name: RED stroke (PLT)
3. Logo: BLUE stroke (engrave)
4. Border detail: AQUA stroke (V-carve)

**Screenshot needed:**
- [ ] Inkscape full design
- [ ] Layer panel (show colors)
- [ ] KaryaCNC preview (all operations)
- [ ] G-code panel (show different sections)

**Expected:**
- Semua operations muncul di preview
- G-code terpisah per operation

**Filename:** `test_12_multicolor.png`

---

### Test 13: DogBone Corner
**Purpose:** Test sharp corner compensation

**Inkscape Setup:**
1. Create finger joint pattern (rectangles dengan notches)
2. Stroke: BLACK, 3mm

**KaryaCNC Setup:**
- DogBone: enabled
- DogBone min: 10mm
- Angle: 110°

**Screenshot needed:**
- [ ] Settings panel (dogbone options)
- [ ] Preview dengan dogbone marks
- [ ] Close-up corner dengan/without dogbone

**Expected:**
- Small circles/extensions di corners

**Filename:** `test_13_dogbone.png`

---

### Test 14: Image Trace + Engrave
**Purpose:** Test bitmap to vector to engrave

**Inkscape Setup:**
1. Import simple BW image (contoh: icon/logo)
2. Path → Trace Bitmap
3. Delete original
4. Set stroke: BLUE

**Screenshot needed:**
- [ ] Original image
- [ ] Traced result
- [ ] KaryaCNC preview dengan raster pattern

**Expected:**
- Vector paths dari bitmap
- Raster engraving pattern

**Filename:** `test_14_bitmap_engrave.png`

---

## 🐛 ERROR HANDLING TESTS

### Test 15: Empty/Invalid Input
**Purpose:** Test app stability

**Test A: Empty Document**
- Kirim dokumen kosong dari Inkscape

**Screenshot:** Error message atau hasil
**Filename:** `test_15a_empty.png`

**Test B: Fill-Only Object**
- Create shape dengan fill tapi no stroke
- Kirim ke KaryaCNC

**Screenshot:** Hasil di preview (seharusnya kosong atau warning)
**Filename:** `test_15b_fillonly.png`

---

### Test 16: Large File Performance
**Purpose:** Test dengan complex design

**Inkscape Setup:**
1. Create grid 10x10 = 100 small circles
2. Stroke: BLACK, 1mm

**Screenshot needed:**
- [ ] Inkscape (show banyak objects)
- [ ] KaryaCNC preview
- [ ] Timing: catat berapa lama process

**Expected:**
- Process dalam waktu < 5 detik
- Preview responsive

**Filename:** `test_16_performance.png`

---

## 📊 COMPARISON TESTS

### Test 17: Before/After Processing
**Purpose:** Show transformation

**Inkscape Setup:**
1. Complex shape dengan multiple colors
2. Screenshot "Before"
3. Kirim ke KaryaCNC, Process
4. Screenshot "After" (dengan toolpath)

**Screenshot needed:**
- [ ] Split screen atau side-by-side
- [ ] Before: SVG only
- [ ] After: dengan toolpath overlay

**Filename:** `test_17_before_after.png`

---

### Test 18: CNC vs Laser Mode
**Purpose:** Show same design, different outputs

**Inkscape Setup:**
1. Simple star shape
2. Stroke: BLACK, 2mm

**Test:**
- Mode CNC: screenshot
- Mode Laser: screenshot

**Screenshot needed:**
- [ ] Side-by-side comparison
- [ ] Different settings panel
- [ ] Different G-code output

**Filename:** `test_18_cnc_vs_laser.png`

---

## 🎥 VIDEO TESTS (Screen Recording)

### Video Test 1: Complete Workflow
**Duration:** 2-3 menit

**Steps to record:**
1. Open Inkscape
2. Create simple design (circle)
3. Set BLACK stroke
4. Send to KaryaCNC
5. Show preview
6. Adjust settings
7. Click Process
8. Show G-code

**Expected output:** `test_video_workflow.mp4`

---

### Video Test 2: Real-time Preview
**Duration:** 30 detik

**Steps:**
1. Kirim complex design
2. Click Process
3. Record preview canvas showing toolpath generation

**Expected output:** `test_video_preview.mp4`

---

## ✅ FINAL VALIDATION

### Test 19: End-to-End (CNC Machine)
**Purpose:** Actual machine test

**Requirements:** CNC machine, material scrap

**Steps:**
1. Create test shape (50mm square)
2. Generate G-code
3. Send to machine atau save file
4. Run di machine (sped up video)
5. Show result

**Deliverable:** 
- [ ] Video: `test_19_machine_run.mp4`
- [ ] Photo hasil: `test_19_result.jpg`

---

### Test 20: End-to-End (Laser)
**Purpose:** Actual laser test

**Steps:**
1. Create text design
2. Generate G-code
3. Run di laser (sped up)
4. Show result

**Deliverable:**
- [ ] Video: `test_20_laser_run.mp4`
- [ ] Photo hasil: `test_20_result.jpg`

---

## 📁 FILE ORGANIZATION

Setelah screenshot/video selesai, organize di folder:

```
karyacnc_tests/
├── screenshots/
│   ├── test_01_launch.png
│   ├── test_02_extension_menu.png
│   ├── test_03_black_cnc.png
│   ├── ...
│   └── test_18_cnc_vs_laser.png
│
├── videos/
│   ├── test_video_workflow.mp4
│   └── test_video_preview.mp4
│
├── results/
│   ├── test_19_machine_run.mp4
│   ├── test_19_result.jpg
│   ├── test_20_laser_run.mp4
│   └── test_20_result.jpg
│
└── README.md (summary hasil test)
```

---

## 📝 TEST SUMMARY TEMPLATE

Buat file `TEST_RESULTS.md` dengan format:

```markdown
# Test Results - KaryaCNC

Date: [tanggal]
Version: [versi KaryaCNC]
Tester: [nama]

## Summary
- Total Tests: 20
- Passed: [jumlah]
- Failed: [jumlah]
- Notes: [catatan]

## Failed Tests
| Test | Issue | Severity |
|------|-------|----------|
| #X | Deskripsi issue | High/Med/Low |

## Screenshots/Videos Location
[Link ke folder]
```

---

## 🎯 PRIORITY ORDER

Jika waktu terbatas, prioritaskan:

**High Priority (Wajib):**
- Test 1, 3, 4, 5, 6 (Basic functionality)
- Test 9 (Tabs - fitur penting)
- Test 12 (Multi-color - showcase feature)
- Video Test 1 (Workflow)

**Medium Priority (Bagus untuk punya):**
- Test 7, 8 (V-carve, Pocket)
- Test 10 (Offset)
- Test 13 (DogBone)
- Test 17 (Before/After)

**Low Priority (Nice to have):**
- Test 2 (Extension menu - bisa dijelaskan text)
- Test 11 (Multi-pass - similar to basic)
- Test 14-20 (Advanced/Performance/Real machine)

---

Ready for testing! 📸
