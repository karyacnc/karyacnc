# 🎨 KaryaCNC Color Code Cheat Sheet

> Print dan tempel di workshop Anda!

---

## Color → Operation Quick Reference

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  ⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛  │
│  ⬛                                              ⬛  │
│  ⬛   BLACK   #000000                           ⬛  │
│  ⬛                                              ⬛  │
│  ⬛   OPERASI: CUT / PROFILE                     ⬛  │
│  ⬛   MODE: CNC Router + Laser Cutter            ⬛  │
│  ⬛                                              ⬛  │
│  ⬛   • Cut outline dengan tool compensation     ⬛  │
│  ⬛   • Inside/outside offset otomatis           ⬛  │
│  ⬛   • Support tabs untuk hold workpiece        ⬛  │
│  ⬛   • DogBone untuk sharp corners              ⬛  │
│  ⬛                                              ⬛  │
│  ⬛   STROKE-WIDTH = Tool Diameter (mm)          ⬛  │
│  ⬛                                              ⬛  │
│  ⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛⬛  │
│                                                                 │
│  🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥  │
│  🟥                                              🟥  │
│  🟥   RED     #FF0000                           🟥  │
│  🟥                                              🟥  │
│  🟥   OPERASI: PLT MODE / TEXT                   🟥  │
│  🟥   MODE: Laser Cutter Only                    🟥  │
│  🟥                                              🟥  │
│  🟥   • Hershey text (vector font)               🟥  │
│  🟥   • No offset (single line)                  🟥  │
│  🟥   • Cocok untuk text engraving               🟥  │
│  🟥   • Speed lebih lambat dari cut              🟥  │
│  🟥                                              🟥  │
│  🟥   DEFAULT: Feed=20mm/min, Power=100%         🟥  │
│  🟥                                              🟥  │
│  🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥  │
│                                                                 │
│  🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦  │
│  🟦                                              🟦  │
│  🟦   BLUE    #0000FF                           🟦  │
│  🟦                                              🟦  │
│  🟦   OPERASI: ENGRAVE / RASTER                 🟦  │
│  🟦   MODE: Laser Cutter Only                    🟦  │
│  🟦                                              🟦  │
│  🟦   • Raster engraving dengan dithering        🟦  │
│  🟦   • Grayscale to power modulation            🟦  │
│  🟦   • Smart skip untuk white space             🟦  │
│  🟦   • Adjustable DPI dan angle                 🟦  │
│  🟦                                              🟦  │
│  🟦   SETTINGS:                                  🟦  │
│  🟦   • Blue Feed: 200 mm/min                    🟦  │
│  🟦   • Blue Power: 100%                         🟦  │
│  🟦   • Blue DPI: 100                            🟦  │
│  🟦   • Blue Angle: 0°                           🟦  │
│  🟦                                              🟦  │
│  🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦  │
│                                                                 │
│  🩵🩵🩵🩵🩵🩵🩵🩵🩵🩵🩵🩵🩵🩵🩵🩵🩵🩵🩵🩵🩵🩵🩵🩵🩵🩵🩵🩵🩵🩵🩵🩵🩵🩵🩵🩵🩵🩵🩵  │
│  🩵                                              🩵  │
│  🩵   AQUA    #00FFFF  (Cyan)                   🩵  │
│  🩵                                              🩵  │
│  🩵   OPERASI: V-CARVE                          🩵  │
│  🩵   MODE: CNC Router Only                      🩵  │
│  🩵                                              🩵  │
│  🩵   • 3D engraving dengan V-bit               🩵  │
│  🩵   • Depth berdasarkan area width             🩵  │
│  🩵   • Corner sharpening otomatis               🩵  │
│  🩵   • Binary search untuk precision            🩵  │
│  🩵                                              🩵  │
│  🩵   REQUIREMENTS:                              🩵  │
│  🩵   • V-bit tool (60° atau 90°)                🩵  │
│  🩵   • Material: Wood, Acrylic, Foam            🩵  │
│  🩵                                              🩵  │
│  🩵🩵🩵🩵🩵🩵🩵🩵🩵🩵🩵🩵🩵🩵🩵🩵🩵🩵🩵🩵🩵🩵🩵🩵🩵🩵🩵🩵🩵🩵🩵🩵🩵🩵🩵🩵🩵🩵🩵  │
│                                                                 │
│  🟣🟣🟣🟣🟣🟣🟣🟣🟣🟣🟣🟣🟣🟣🟣🟣🟣🟣🟣🟣🟣🟣🟣🟣🟣🟣🟣🟣🟣🟣🟣🟣🟣🟣🟣🟣🟣🟣🟣  │
│  🟣                                              🟣  │
│  🟣   PURPLE  #800080                           🟣  │
│  🟣                                              🟣  │
│  🟣   OPERASI: POCKET                            🟣  │
│  🟣   MODE: CNC Router Only                      🟣  │
│  🟣                                              🟣  │
│  🟣   • Area clearing dengan spiral              🟣  │
│  🟣   • Step-over adjustable                     🟣  │
│  🟣   • Island detection otomatis                🟣  │
│  🟣   • Ramp moves untuk smooth entry            🟣  │
│  🟣                                              🟣  │
│  🟣   SETTINGS:                                  🟣  │
│  🟣   • Step Over: 40-60% tool diameter          🟣  │
│  🟣   • Multiple depths untuk deep pocket        🟣  │
│  🟣                                              🟣  │
│  🟣🟣🟣🟣🟣🟣🟣🟣🟣🟣🟣🟣🟣🟣🟣🟣🟣🟣🟣🟣🟣🟣🟣🟣🟣🟣🟣🟣🟣🟣🟣🟣🟣🟣🟣🟣🟣🟣🟣  │
│                                                                 │
│  🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢  │
│  🟢                                              🟢  │
│  🟢   GREEN   #00FF00                           🟢  │
│  🟢                                              🟢  │
│  🟢   OPERASI: MARKING                          🟢  │
│  🟢   MODE: CNC Router Only                      🟢  │
│  🟢                                              🟢  │
│  🟢   • Shallow marking only                     🟢  │
│  🟢   • Alignment marks                          🟢  │
│  🟢   • Registration guides                      🟢  │
│  🟢                                              🟢  │
│  🟢   USAGE:                                     🟢  │
│  🟢   • Alignment sebelum full cut               🟢  │
│  🟢   • Marking position untuk assembly          🟢  │
│  🟢                                              🟢  │
│  🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 📊 CNC vs Laser Mode Reference

```
┌──────────────────────────────────────────────────────────────┐
│                    CNC ROUTER MODE                           │
├──────────────┬───────────────────────────────────────────────┤
│ Color        │ Operation                                     │
├──────────────┼───────────────────────────────────────────────┤
│ ⬛ Black     │ ✅ Profile Cut (dengan offset)                │
│ 🩵 Aqua      │ ✅ V-Carve (3D engraving)                     │
│ 🟣 Purple    │ ✅ Pocket (Area clearing)                     │
│ 🟢 Green     │ ✅ Marking (shallow)                          │
│ 🟥 Red       │ ❌ Tidak berfungsi                            │
│ 🟦 Blue      │ ❌ Tidak berfungsi                            │
└──────────────┴───────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────┐
│                   LASER CUTTER MODE                          │
├──────────────┬───────────────────────────────────────────────┤
│ Color        │ Operation                                     │
├──────────────┼───────────────────────────────────────────────┤
│ ⬛ Black     │ ✅ Vector Cut (dengan power control)          │
│ 🟥 Red       │ ✅ PLT Text Mode (Hershey font)               │
│ 🟦 Blue      │ ✅ Raster Engrave (dithering)                 │
│ 🟣 Purple    │ ❌ Tidak berfungsi                            │
│ 🩵 Aqua      │ ❌ Tidak berfungsi                            │
│ 🟢 Green     │ ❌ Tidak berfungsi                            │
└──────────────┴───────────────────────────────────────────────┘
```

---

## 🛠️ Stroke Width Guide (CNC Mode)

```
Stroke Width = Tool Diameter

Contoh:
┌─────────────────────────────────────┐
│ Stroke: 3mm  →  Tool: 3mm end mill │
│ Stroke: 6mm  →  Tool: 6mm end mill │
│ Stroke: 1mm  →  Tool: 1mm end mill │
└─────────────────────────────────────┘

Tips: Tool diameter juga menentukan:
  • Offset distance (inside/outside)
  • Tab size (jika enable)
  • Corner radius minimum
```

---

## ⚡ Quick Tips

### ✅ DO's

- [ ] Selalu "Object to Path" sebelum kirim
- [ ] Gunakan stroke width = tool diameter
- [ ] Enable tabs untuk pieces kecil
- [ ] Test cut di scrap material dulu
- [ ] Set Z-safe height lebih tinggi dari clamps

### ❌ DON'Ts

- [ ] Jangan pakai fill-only objects (harus ada stroke)
- [ ] Jangan lupa cek scale (default: 1.0)
- [ ] Jangan setting feed terlalu tinggi untuk pertama kali
- [ ] Jangan lupa set home position sebelum start

---

## 🔧 Common Parameter Defaults

### Acrylic (3mm) - CNC:

```
Speed: 1200 mm/min
Z Down: -0.5 mm per pass
Tool: 3mm end mill
Tabs: Enable (every 100mm)
```

### Plywood (6mm) - CNC:

```
Speed: 800 mm/min
Z Down: -1 mm per pass
Tool: 3mm end mill
Repeat: 6 passes
Tabs: Enable (every 150mm)
```

### Acrylic - Laser:

```
Speed: 200 mm/min
Power: 80%
DPI: 100
```

### Wood - Laser Engrave:

```
Speed: 400 mm/min
Power: 60%
DPI: 200
```

---

## 📞 Support

**KaryaCNC** by Ryan Widi Saputra
📧 ryannining@gmail.com
📱 083838461040

**Print this page and keep near your CNC!**

---

_Version 1.0 | 2025_
