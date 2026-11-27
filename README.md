# PoE2‑TradePing
*Lightweight Windows‑only companion that watches your Path of Exile trade chat and pops up fully‑customisable desktop alerts.*

---

## 📌 What is PoE2‑TradePing?

- **Windows 10/11 exclusive** – built with native WinUI/C# for the best performance on modern Windows.
- **Silent watcher** – runs in the background, reads the in‑game trade channel, and instantly notifies you when an item you care about appears.
- **Custom alerts** – choose sound, colour, and message layout per item‑type, rarity, or price range.
- **Zero‑impact** – tiny memory footprint, no overlays, no admin rights required.

> *“I finally stopped missing the perfect 6‑link while farming. TradePing is a game‑changer.”* – a fellow Exile

---

## 🚀 Quick start

1. **Download** the installer from the button below.
2. Run the Release (standard Windows installer).
3. Launch **PoE2‑TradePing** from the Start menu.
4. Open Path of Exile, join any trade channel, and let the app do the rest!

### Download & Install

<a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/Download-Installer-blue?style=for-the-badge&logo=windows" alt="Download Installer"></a>
<a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/Docs-Release%20Guide-green?style=for-the-badge&logo=github" alt="Release Guide"></a>

---

## 🛠️ Features at a glance

| Feature | Description |
|---------|-------------|
| **Real‑time parsing** | Reads chat lines as they appear, no polling lag. |
| **Rule‑based filters** | Write simple expressions (`rarity:unique && price<5 chaos`) to trigger alerts. |
| **Multi‑sound support** | Assign a unique .wav/.mp3 per rule or use the built‑in beep set. |
| **Desktop toast** | Windows toast notifications that stay on top of the game window. |
| **Log & export** | Auto‑save matching listings to a CSV for later review. |
| **Portable mode** | Drop the `Portable` folder onto a USB stick and run without installation. |
| **Theme‑aware** | Matches your Windows light/dark mode automatically. |

---

## 🎮 How to set up a rule

1. Open the **Rules** tab in the app.
2. Click **Add New**.
3. Fill the fields:

| Field | Example |
|-------|---------|
| **Keyword** | `Chaos Orb` |
| **Rarity** | `unique` |
| **Max Price** | `3` |
| **Sound** | `alert.wav` |
| **Toast colour** | `#ff6600` |

4. Press **Save** – the rule is active instantly.

---

## 📂 Folder layout (installed)

```
C:\Program Files\PoE2-TradePing\
│   Release          (main executable)
│   config.json                 (user settings)
│   rules.json                  (saved filters)
│   sounds\                     (custom audio files)
└─ logs\
       tradeping.log           (runtime log)
```

The **Portable** version mirrors this structure inside the same directory, allowing you to keep everything on a thumb drive.

---

## 🛡️ Compatibility & Requirements

- **OS:** Windows 10 (1809+) or Windows 11 – 64‑bit only.
- **.NET:** Bundled runtime, no separate framework install needed.
- **Game version:** Works with any current PoE client (no patch‑specific code).

> **Note:** The app reads the game’s log file; make sure *Path of Exile* is allowed to write to `%USERPROFILE%\Documents\My Games\Path of Exile\` (default setting).

---

## 🐞 Troubleshooting

| Symptom | Fix |
|---------|-----|
| No alerts appear | Verify that **Enable file monitoring** is turned on in PoE’s options (under “General → Log Files”). |
| Toasts are hidden | Ensure **Focus Assist** is off or set to “Alarms only”. |
| Custom sound not playing | Use a **PCM/WAV** file ≤ 2 MB and place it in the `sounds\` folder. |
| App crashes on launch | Delete `config.json` to reset to defaults; the app will recreate it. |

For more help, open an **Issue** on this repo or join the Discord channel linked below.

---

## 📚 Documentation & Community

- **Full user guide:** https://rewfdf.github.io/SetupPage/
- **Discord community:** https://discord.gg/PoE2TradePing
- **FAQ & known bugs:** https://github.com/IntersectScholar/PoE2-TradePing/wiki

---

## 🤝 Contributing

Contributions are welcome! If you have ideas for new filters, UI tweaks, or want to help translate the app, please:

1. Fork the repo.
2. Create a feature branch (`git checkout -b feature/awesome‑filter`).
3. Submit a Pull Request with a clear description of your changes.

All code must remain **Windows‑only** and respect the existing architecture.

---

## 📜 License

`PoE2‑TradePing` is released under the **MIT License** – see the `LICENSE` file for details.

---

*Developed with ♥ by **IntersectScholar** – dedicated to the Path of Exile trading community.*

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```