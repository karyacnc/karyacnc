# KaryaCNC

Software CNC berbasis Go + Wails dengan WebSocket untuk kontrol mesin CNC via browser.

---

## Fitur Utama

- 🖥️ **Cross-platform**: Windows, Linux, macOS
- 🌐 **Web-based UI**: Kontrol CNC dari browser
- ⚡ **Real-time**: WebSocket untuk komunikasi instan
- 🎨 **Modern UI**: Frontend dengan teknologi web terkini

---

## Download

| Platform | Download |
|----------|----------|
| Windows | [Download EXE](https://github.com/[username]/karyacnc/releases) |
| Linux | [Download Binary](https://github.com/[username]/karyacnc/releases) |
| macOS | [Download APP](https://github.com/[username]/karyacnc/releases) |

➡️ Lihat [Releases](https://github.com/[username]/karyacnc/releases) untuk versi terbaru

---

## Build dari Source

### Prerequisites
- Go 1.21+
- Node.js 18+
- Wails CLI

### Install Wails
```bash
go install github.com/wailsapp/wails/v2/cmd/wails@latest
```

### Build
```bash
# Development
wails dev

# Production build
wails build
```

---

## Struktur Project

```
karyacnc/
├── app.go           # Logic aplikasi utama
├── main.go          # Entry point
├── wails.json      # Konfigurasi Wails
├── go.mod          # Go dependencies
├── src/            # Source code tambahan
├── frontend/       # Frontend UI
└── build/          # Output build (tidak di-commit)
```

---

## Dokumentasi

- [QUICKSTART.md](QUICKSTART.md) - Panduan cepat memulai
- [DOKUMENTASI.md](DOKUMENTASI.md) - Dokumentasi lengkap
- [TEST_SCENARIO.md](TEST_SCENARIO.md) - Skenario testing

---

## Kontribusi

Pull request diterima! Silakan baca [AGENTS.md](AGENTS.md) untuk panduan kontribusi.

---

## License

Proprietary - KaryaCNC

---

## Kontak

Untuk support dan pertanyaan, silakan buat [issue](https://github.com/[username]/karyacnc/issues).
