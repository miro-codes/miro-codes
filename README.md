# Miroslaw Helmke

Softwareentwickler. Offen für jedes Projekt: Ich arbeite mich schnell in neue Technologien und Fachgebiete ein und bringe Projekte zuverlässig bis zum Release. Hauptsächlich mit Rust und TypeScript.

Portfolio: [miro-helmke.github.io](https://miro-helmke.github.io)

### Neu: Sanguine

<a href="https://github.com/miro-helmke/sanguine"><img src="https://raw.githubusercontent.com/miro-helmke/sanguine/main/assets/banner.webp" width="100%" alt="Sanguine. Pictures from words. Written from scratch in Blood."></a>

**[Sanguine](https://github.com/miro-helmke/sanguine)** macht aus einem Satz ein Bild: auf dem eigenen Rechner, ohne Grafikkarte und ohne Cloud. Von Grund auf in [Blood](https://blood-lang.org) geschrieben, ohne PyTorch und ohne Mathe-Bibliothek. Dieselbe Zeile Text ergibt auf jedem Rechner dasselbe Bild, bis aufs letzte Bit.

<a href="https://github.com/miro-helmke/sanguine#how-fast-it-is">
  <picture>
    <source media="(max-width: 900px)" srcset="https://raw.githubusercontent.com/miro-helmke/sanguine/main/assets/speed-small.svg">
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/miro-helmke/sanguine/main/assets/speed-dark.svg">
    <img src="https://raw.githubusercontent.com/miro-helmke/sanguine/main/assets/speed-light.svg" width="100%" alt="Sekunden für ein Bild: 0,6 auf einem AMD EPYC 9V45, 1,1 auf einem Intel Xeon 8573C, 1,2 auf einem Apple M1, 2,3 auf einem AMD EPYC 7763">
  </picture>
</a>

<p align="center"><sub>Gemessene Zeit für ein Bild mit 512x512 Pixeln, nur auf dem Prozessor. Modell: SDXS-512-DreamShaper.</sub></p>

| <img src="https://raw.githubusercontent.com/miro-helmke/sanguine/main/gallery/a-red-fox-in-the-snow-7.png" alt="Ein roter Fuchs im Schnee"> | <img src="https://raw.githubusercontent.com/miro-helmke/sanguine/main/gallery/a-lighthouse-on-a-cliff-in-a-thunderstorm-oil-painting-3.png" alt="Ein Leuchtturm auf einer Klippe im Gewitter, Ölgemälde"> | <img src="https://raw.githubusercontent.com/miro-helmke/sanguine/main/gallery/a-hummingbird-drinking-from-a-red-flower-macro-photo-4.png" alt="Ein Kolibri vor einer roten Blüte"> |
|---|---|---|

### Projekte

| Projekt | Beschreibung | Technologien |
|---|---|---|
| **[Sanguine](https://github.com/miro-helmke/sanguine)** | Bildgenerator von Grund auf: Text rein, Bild raus, nur auf dem Prozessor und auf jedem Rechner Bit für Bit gleich. Für Linux, macOS, Windows und WebAssembly. | Blood · SIMD · Diffusionsmodelle · WebAssembly |
| **[RustScreen](https://github.com/miro-helmke/rustscreen)** | Selbst gehostete Bildschirmfreigabe und Fernsteuerung im Browser, Zugriff über Code und PIN ohne Portweiterleitung. | Rust · axum · tokio · ffmpeg · WebCodecs |
| **[InfinityNotes](https://github.com/miro-helmke/InfinityNotes)** | Lokaler Arbeitsbereich auf einer unendlichen Canvas für Notizen, Aufgaben und Projektplanung, mit optionaler KI-Unterstützung. | Tauri 2 · Rust · React · SQLite |

### Technologien

- **Sprachen:** Rust, TypeScript, Blood
- **Backend:** axum, tokio, WebSockets
- **Frontend und Desktop:** React, Vite, Tailwind CSS, Tauri 2
- **Medien:** ffmpeg, H.264, WebCodecs
- **Datenbanken und Infrastruktur:** SQLite, Linux-Server, Caddy, Cloudflare Tunnel, GitHub Actions
- **Werkzeuge:** Claude Code, Cursor
