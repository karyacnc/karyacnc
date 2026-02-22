# 🎬 Video Tutorial Script - KaryaCNC Series

## Series Overview
**Total Videos:** 5  
**Target Audience:** Hobby CNC users, makers, small workshops  
**Platform:** YouTube  
**Language:** Indonesian (dengan subtitle English)

---

## Video 1: Introduction & Installation (10 menit)

### Title: "KaryaCNC - Software CNC Gratis untuk Maker Indonesia"

### Script:

**[0:00-0:30] Opening Hook**
```
[Scene: Montage CNC cutting, laser engraving]

Voiceover:
"Punya mesin CNC tapi bingung software-nya? 
Mach4 mahal, GRBL susah, Fusion360 kompleks?
Tenang, ada solusi buat maker Indonesia!"

[Show KaryaCNC logo]
```

**[0:30-2:00] What is KaryaCNC?**
```
[Scene: Desktop screen dengan aplikasi berjalan]

Voiceover:
"KaryaCNC adalah software CAM gratis yang mengubah desain
Inkscape langsung jadi G-code untuk mesin CNC dan laser.

Fitur utamanya:
• Color-coded operations - warna stroke menentukan operasi
• Real-time preview - lihat hasil sebelum dikirim
• Multi-mode - CNC router dan laser cutter
• Free dan open source!"

[Demo: Show main interface]
```

**[2:00-5:00] Installation**

#### A. Install KaryaCNC App
```
[Screen recording]

Voiceover:
"Pertama, download KaryaCNC dari GitHub releases.
Untuk Windows, cukup jalankan installer.
Untuk Mac, drag ke Applications.
Untuk Linux, jalankan AppImage."

[Show download → install → launch]
```

#### B. Install Inkscape Extension
```
[Screen recording - Inkscape]

Voiceover:
"Kedua, install Inkscape extension.

1. Buka folder extensions Inkscape:
   Windows: %APPDATA%\inkscape\extensions
   Mac: ~/Library/Application Support/Inkscape/extensions
   
2. Copy 3 file ini:
   - karyacnc1.py
   - karyacnc1.inx
   - folder websocket

3. Restart Inkscape"

[Show file manager drag-drop]
```

**[5:00-8:00] First Test**
```
[Screen recording - Full workflow]

Voiceover:
"Coba kirim simple shape:

1. Buka Inkscape
2. Buat rectangle
3. Set stroke color = BLACK
4. Extensions → KaryaCNC → Send
5. Cek di KaryaCNC - desain muncul!"

[Show step-by-step]
```

**[8:00-10:00] Closing**
```
[Scene: Back to host]

Voiceover:
"Gampang kan? Di video selanjutnya, kita akan bahas
cara menggunakan color codes dan membuat project pertama.

Jangan lupa subscribe dan aktifkan notifikasi!
Link download ada di deskripsi."

[Show subscribe button, end screen dengan video 2 thumbnail]
```

### B-Roll Needed:
- [ ] CNC machine cutting (stock footage)
- [ ] Laser engraving (stock footage)
- [ ] KaryaCNC interface screenshots
- [ ] Inkscape interface
- [ ] Download page
- [ ] File manager showing extensions folder

---

## Video 2: Color Codes Deep Dive (15 menit)

### Title: "Rahasia Color Codes KaryaCNC - Warna = Operasi!"

### Script:

**[0:00-1:00] Recap & Hook**
```
Voiceover:
"Di video kemarin kita sudah install KaryaCNC.
Sekarang kita bahas konsep paling penting:
COLOR CODES!

Di KaryaCNC, warna stroke di Inkscape
menentukan operasi CAM-nya."
```

**[1:00-8:00] Color Code Explanation**

#### Black - Profile Cut
```
[Scene: Inkscape dengan rectangle black stroke]

Voiceover:
"Pertama, BLACK untuk CUT.

• Bisa untuk CNC dan Laser
• Stroke width = tool diameter
• Otomatis tool compensation

Contoh: stroke width 3mm = tool 3mm"

[Demo: Create shape, set black stroke, send, show preview]
```

#### Red - PLT Mode (Laser Only)
```
[Scene: Text dengan red stroke]

Voiceover:
"RED untuk PLT MODE - khusus laser.

• Untuk text dengan Hershey font
• Single line, no offset
• Speed lebih lambat

Cocok untuk text engraving yang halus."

[Demo: Create text, convert to path, red stroke, compare dengan black]
```

#### Blue - Engrave (Laser Only)
```
[Scene: Image import dan blue stroke shape]

Voiceover:
"BLUE untuk ENGRAVE - raster mode.

• Convert gambar jadi dots
• Dithering untuk grayscale
• Adjustable DPI dan angle

Demo dengan foto grayscale."

[Demo: Import image, vectorize, blue stroke, show settings]
```

#### Aqua - V-Carve (CNC Only)
```
[Scene: Complex shape dengan aqua stroke]

Voiceover:
"AQUA untuk V-CARVE - 3D engraving.

• Menggunakan V-bit tool
• Kedalaman menyesuaikan lebar area
• Corner sharpening otomatis

Cocok untuk sign making."

[Demo: Create sign design, aqua stroke, show 3D preview]
```

#### Purple - Pocket (CNC Only)
```
[Scene: Filled shape dengan purple stroke]

Voiceover:
"PURPLE untuk POCKET - area clearing.

• Spiral pattern dari luar ke dalam
• Step over adjustable
• Multiple depths untuk pocket dalam

Cocok untuk recessed areas."

[Demo: Create pocket design, purple stroke, show toolpath]
```

#### Green - Marking (CNC Only)
```
[Scene: Small marks dengan green stroke]

Voiceover:
"GREEN untuk MARKING saja.

• Shallow marking
• Alignment marks
• Registration guides

Tidak untuk cutting."
```

**[8:00-12:00] Practical Example**
```
[Scene: Create project dengan multiple colors]

Voiceover:
"Contoh project: Name tag

• Border: BLACK - cut outline
• Text: RED - PLT engrave
• Logo: BLUE - raster engrave

Satu desain, multiple operations!"

[Demo: Complete workflow dari desain sampai G-code]
```

**[12:00-15:00] Tips & Common Mistakes**
```
Voiceover:
"Tips penting:

1. Selalu Object to Path sebelum kirim
2. Cek stroke width untuk CNC
3. Preview dulu sebelum process
4. Test di scrap material

Kesalahan umum:
• Lupa set stroke color → default operation
• Fill-only objects → tidak terbaca
• Scale tidak 1.0 → size salah

Di video selanjutnya, kita akan setting parameter
cutting dan mengirim ke mesin!"
```

### B-Roll Needed:
- [ ] Color swatches animation
- [ ] Each color operation demo
- [ ] Side-by-side comparison
- [ ] Toolpath preview animations
- [ ] Real machine cutting each operation type

---

## Video 3: Parameter Settings & Optimization (15 menit)

### Title: "Setting Feed, Speed, dan Power - Optimasi Cutting!"

### Script:

**[0:00-2:00] Introduction**
```
Voiceover:
"Sudah paham color codes?
Sekarang kita bahas parameter cutting:
feed rate, power, tabs, dan lainnya.

Parameter yang tepat = hasil bagus + tool awet!"
```

**[2:00-6:00] CNC Parameters**

#### Feed Rate
```
Voiceover:
"Feed Rate = kecepatan cutting.

• Terlalu cepat → tool rusak, hasil jelek
• Terlalu lambat → waktu lama, burning

Start dengan:
• Acrylic: 1000-1500 mm/min
• Plywood: 800-1200 mm/min
• Aluminum: 200-500 mm/min

Naikkan 10% per test sampai optimal."

[Demo: Show feed settings, before/after comparison]
```

#### Z Down (Depth per Pass)
```
Voiceover:
"Z Down = kedalaman per pass.

Rule of thumb:
• 1/2 diameter tool untuk material keras
• 1x diameter tool untuk material lunak

Contoh: tool 3mm di plywood
→ Z down 1-1.5mm per pass"
```

#### Tabs
```
Voiceover:
"Tabs menjaga workpiece tidak lepas saat cutting.

Setting:
• Every: jarak antar tab (mm)
• Max: maksimum jumlah tab
• Height: tinggi tab (mm)

Enable untuk:
• Pieces kecil
• Material tipis
• Full cuts"

[Demo: Show tab positions, cutting dengan tabs]
```

**[6:00-10:00] Laser Parameters**

#### Speed vs Power
```
Voiceover:
"Laser: balancing speed dan power.

Vector cut:
• Speed: 100-300 mm/min
• Power: 80-100%

Raster engrave:
• Speed: 300-800 mm/min
• Power: 30-70%
• DPI: 100-300

Test matrix: buat grid dengan kombinasi
speed dan power untuk material spesifik."

[Demo: Show test grid, optimal settings]
```

#### DPI dan Angle
```
Voiceover:
"DPI = dots per inch untuk raster.

• 100 DPI → cepat, kurang detail
• 300 DPI → lambat, lebih detail
• 50-100 DPI untuk draft
• 200-300 DPI untuk final

Angle: 0° untuk horizontal, 45° untuk crosshatch"
```

**[10:00-13:00] Advanced Settings**

#### DogBone / Corner Compensation
```
Voiceover:
"DogBone untuk sharp corners saat fitting parts.

Aktifkan ketika:
• Membuat finger joints
• Interlocking parts
• Precision fit required

Settings:
• Min length: minimum segment untuk dogbone
• Angle: maximum angle untuk apply"
```

#### Ramping
```
Voiceover:
"Ramping = gradual Z plunge.

Keuntungan:
• Less tool wear
• Smoother entry
• No plunge marks

Aktifkan untuk:
• Hard materials
• Deep cuts
• Delicate tools"
```

**[13:00-15:00] Material-Specific Guide**
```
Voiceover:
"Quick reference material:

[Show table dengan settings untuk tiap material]

Acrylic 3mm CNC:
• Speed: 1200, Z: 0.5mm, Tabs: ON

Plywood 6mm CNC:
• Speed: 800, Z: 1mm, Repeat: 6

Acrylic Laser:
• Speed: 200, Power: 80%

Download cheat sheet lengkap di deskripsi!"

[End screen dengan link download]
```

---

## Video 4: Complete Project Walkthrough (20 menit)

### Title: "Project Lengkap: Desain sampai Cutting!"

### Script:

**[0:00-2:00] Project Introduction**
```
Voiceover:
"Di video ini, kita buat project lengkap:
Custom name tag dengan multiple operations.

Materials:
• Acrylic 3mm clear
• CNC Router + Laser

Design:
• Outer shape: Cut (black)
• Name text: PLT (red)
• Logo: Engrave (blue)"

[Show final product]
```

**[2:00-8:00] Design Phase**

#### Step 1: Setup Document
```
[Screen recording - Inkscape]

Voiceover:
"Setup document:

1. File → Document Properties
2. Units: mm
3. Size: 100 x 50 mm (name tag size)
4. Show grid: 1mm"
```

#### Step 2: Create Shapes
```
Voiceover:
"Buat outer shape:

1. Rectangle tool → rounded corners
2. Size: 80 x 40 mm
3. Stroke: BLACK, width: 3mm

Buat text:
1. Text tool → 'JOHN DOE'
2. Font: sans-serif, size: 15mm
3. Convert to Path
4. Stroke: RED, width: 0.5mm

Import logo:
1. File → Import → logo.svg
2. Resize sesuai
3. Stroke: BLUE"
```

#### Step 3: Arrange & Export
```
Voiceover:
"Arrange elements:
• Center semua
• Check no overlaps
• All paths validated

Export:
• Save As → Plain SVG
• Kirim ke KaryaCNC"
```

**[8:00-14:00] CAM Phase**

#### Step 4: KaryaCNC Setup
```
[Screen recording - KaryaCNC]

Voiceover:
"Setup di KaryaCNC:

Mode: Laser (dulu untuk text)
• Blue settings: Feed 200, Power 80%
• Red settings: Feed 20, Power 100%
• Process → Preview

Mode: CNC (untuk cut)
• Z Down: -0.5mm
• Repeat: 6 passes
• Tabs: every 80mm, height 0.5mm
• Process → Preview"

[Show preview dengan toolpath]
```

**[14:00-18:00] Machine Phase**

#### Step 5: Material Setup
```
[Camera footage - Workshop]

Voiceover:
"Setup material:

1. Clamp acrylic sheet
2. Set Z-zero (touch off)
3. Set XY home
4. Air assist ON (untuk acrylic)"
```

#### Step 6: Send G-code
```
Voiceover:
"Kirim G-code:

1. Masukkan IP mesin
2. Click 'Send G-code'
3. Monitor progress
4. Jangan tinggalkan mesin!"

[Show machine running, sped up]
```

**[18:00-20:00] Result & Cleanup**
```
[Show finished product]

Voiceover:
"Hasil akhir!

Break tabs → Clean edges → Done!

Common issues dan solusinya:
• Burn marks → naikkan feed atau turunkan power
• Tab patah → tambah tab count atau height
• Edge kasar → naikkan feed rate

Project selanjutnya: Nested parts!"
```

---

## Video 5: Tips, Tricks, dan Troubleshooting (12 menit)

### Title: "Tips Pro & Solusi Masalah KaryaCNC"

### Script:

**[0:00-2:00] Quick Tips Compilation**
```
Fast-paced montage:
• "Selalu Object to Path!"
• "Test di scrap dulu!"
• "Save G-code sebelum kirim!"
• "Check toolpath preview!"
```

**[2:00-8:00] Common Problems & Solutions**

| Problem | Solution |
|---------|----------|
| Extension tidak muncul | Check folder, restart Inkscape |
| Preview kosong | Object to Path, check color |
| Offset salah | Stroke width = tool diameter |
| G-code error | Feed rate tidak terlalu tinggi |
| Laser tidak nyala | Check M3/M4, S value |
| Tab patah | Increase tab height/count |
| Burning | Increase feed, decrease power |
| Rough edges | Increase feed, sharp tool |

**[8:00-10:00] Pro Tips**
```
Voiceover:
"Tips dari pengalaman:

1. Material library
   Buat file SVG dengan rectangle
   berisi parameter optimal untuk
   tiap material. Save sebagai template!

2. Test cuts
   Selalu ada area 10x10mm untuk test
   feed/power sebelum full cut.

3. Kerf compensation
   Untuk precision fit, account untuk
   kerf (tool width) di design.

4. Multi-pass optimization
   First pass: 50% speed untuk accuracy
   Next passes: 100% speed untuk speed

5. Tab placement
   Tempatkan di area yang mudah di-clean
   dan tidak visible.

6. Work holding
   Double-sided tape untuk thin materials
   Vacuum table untuk large sheets
   Clamps untuk thick/heavy materials"
```

**[10:00-12:00] Community & Closing**
```
Voiceover:
"Join komunitas KaryaCNC:
• GitHub untuk report issues
• Facebook group untuk share projects
• Email untuk support langsung

Link semua ada di deskripsi.

Terima kasih sudah menonton series ini!
Happy making! 🎉"

[End screen dengan all links]
```

---

## 📋 Screenshot Checklist untuk Ryan

### Video 1: Introduction
- [ ] KaryaCNC main interface (full window)
- [ ] Download page GitHub
- [ ] Extensions folder (3 platforms)
- [ ] Inkscape Extensions menu
- [ ] First test shape in preview

### Video 2: Color Codes
- [ ] Each color demo in Inkscape:
  - [ ] Black stroke shape
  - [ ] Red stroke text
  - [ ] Blue stroke shape
  - [ ] Aqua stroke shape  
  - [ ] Purple stroke shape
  - [ ] Green stroke marks
- [ ] KaryaCNC preview untuk tiap color
- [ ] Toolpath preview animations

### Video 3: Parameters
- [ ] Settings panel (semua parameter)
- [ ] Feed rate slider adjustment
- [ ] Tabs settings dengan preview
- [ ] Laser power settings
- [ ] Test cut results (good vs bad)
- [ ] Material settings table

### Video 4: Project
- [ ] Inkscape document setup
- [ ] Design process (shape, text, logo)
- [ ] KaryaCNC dengan multiple operations
- [ ] Machine setup (clamping, Z-zero)
- [ ] Machine running (sped up)
- [ ] Finished product (multiple angles)

### Video 5: Tips
- [ ] Common error screenshots
- [ ] Settings before/after
- [ ] Test cut examples
- [ ] Material library template

---

## 🎨 Thumbnail Designs

### Video 1
```
[Background: CNC machine]
[Foreground: KaryaCNC logo]
Text: "FREE CNC SOFTWARE"
Badge: "Indonesia 🇮🇩"
```

### Video 2
```
[Background: Color palette]
[Foreground: Arrow pointing colors]
Text: "WARNA = OPERASI"
Badge: "Must Know!"
```

### Video 3
```
[Background: Settings panel]
[Foreground: Speed gauge]
Text: "OPTIMIZE CUTTING"
Badge: "Pro Tips"
```

### Video 4
```
[Background: Finished name tag]
[Foreground: Before/After split]
Text: "PROJECT LENGKAP"
Badge: "Step-by-Step"
```

### Video 5
```
[Background: Warning icons]
[Foreground: Checklist]
Text: "SOLUSI MASALAH"
Badge: "Troubleshooting"
```

---

## 📝 Description Template (untuk semua video)

```
[KURAISI SPESIFIK VIDEO]

🎓 Series KaryaCNC Tutorial:
Video 1: Introduction & Installation
Video 2: Color Codes Deep Dive  
Video 3: Parameter Settings
Video 4: Complete Project
Video 5: Tips & Troubleshooting

📥 DOWNLOAD:
• KaryaCNC: [GitHub link]
• Cheat Sheet: [PDF link]
• Sample Files: [link]

📞 SUPPORT:
• Email: ryannining@gmail.com
• WhatsApp: 083838461040
• GitHub Issues: [link]

🛠️ MATERIALS USED:
[Spesifik untuk project di video]

⏱️ TIMESTAMPS:
00:00 - Intro
[Isi spesifik video]

#CNC #Laser #CAM #KaryaCNC #MakerIndonesia
```

---

Ready to record! 🎬
