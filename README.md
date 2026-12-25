# Sphinx Toolhead

Sphinx is a family of high-performance toolheads with an emphasis on **part cooling, rigidity and center of mass**. The project was built around the goal of printing a **quality 4-minute PLA Benchy**.

There are three versions. Pick yours below.

| [**Sphinx tLW**](Sphinx%20tLW/README.md) | [**cnSphinx Short**](cnSphinx/README.md) | [**cnSphinx Long**](cnSphinx%20Long/README.md) |
|:---:|:---:|:---:|
| <a href="Sphinx%20tLW/README.md"><img src="Sphinx%20tLW/Images/Nefroh_Sphinx_TLW.png" alt="Sphinx tLW installed on a printer" width="240"></a> | <a href="cnSphinx/README.md"><img src="cnSphinx/Images/cnSphinx_slm_build_side.jpg" alt="cnSphinx Short with SLM center and Tricorn Short" width="240"></a> | <a href="cnSphinx%20Long/README.md"><img src="cnSphinx%20Long/Images/cnSphinx_long_cad_iso.png" alt="cnSphinx Long CAD with Tricorn" width="240"></a> |
| **Fully printed**, for long high-flow hotends | **CNC plates** + SLM or printed center, for short hotends | **CNC plates** + SLM or printed center, for long high-flow hotends |
| [**Go to Sphinx tLW →**](Sphinx%20tLW/README.md) | [**Go to cnSphinx Short →**](cnSphinx/README.md) | [**Go to cnSphinx Long →**](cnSphinx%20Long/README.md) |

---

## 🧭 Which One Should I Build?

- **Sphinx tLW** — you want to print the whole toolhead yourself, with no machined parts. The most established version, with community builds and a full hardware BOM.
- **cnSphinx Short** — you have a Chube Compact or Tricorn Short. The hotend is cooled by conduction into the metal plate, so there is no hotend fan.
- **cnSphinx Long** — you want the stiffness of CNC plates with a long high-flow hotend.

**cnSphinx Short and Long share the same plates and center housing.** To switch between them, change the hotend and print the matching duct. Long also needs a 2510 fan.

> ⚠️ Both cnSphinx versions are a **work in progress**, and their files may change.

---

## 🔍 Differences

| | Sphinx tLW | cnSphinx Short | cnSphinx Long |
|---|---|---|---|
| **Structure** | Fully printed | 2 CNC plates + SLM or printed center | 2 CNC plates + SLM or printed center |
| **Hotend length** | Long | Short | Long |
| **Hotend cooling** | Heatsink fan | Conduction, no fan | 2510 fan |
| **Part cooling** | CPAP, WS9290 or WS7040 | CPAP | CPAP, four outlets around the nozzle |
| **Status** | Current release | Work in progress | Work in progress |

---

## 🧰 Supported Hardware

| | Sphinx tLW | cnSphinx Short | cnSphinx Long |
|---|:---:|:---:|:---:|
| **Hotends** | | | |
| Tricorn | ✅ | — | ✅ |
| Goliath | ✅ | — | ✅ |
| CHC XL | ✅ | — | ✅ |
| RapidoX | ✅ | — | ✅ |
| Rapido UHF | ✅ | — | ✅ (Rapido 2 UHF) |
| Dragon Ace MZE | ✅ | — | — |
| Dragon Ace Volcano | ✅ | — | — |
| Chube Compact | — | ✅ | — |
| Tricorn Short | — | ✅ | — |
| **Extruders** | | | |
| Sherpa Mini | ✅ | ✅ | ✅ |
| Sherpa Heavy | — | ✅ | ✅ |
| **Probes** | | | |
| Beacon | ✅ | ✅ | ✅ |
| Cartographer | ✅ | ✅ | ✅ |
| Sharto | — | ✅ | ✅ |
| **Carriages** | | | |
| Voron | ✅ | ✅ | ✅ |
| Monolith | ✅ | ✅ | ✅ |

All versions mount to an **MGN12H** rail carriage.

---

## 📁 Repo Layout

| Folder | Contents |
|---|---|
| [`Sphinx tLW`](Sphinx%20tLW) | [Voron](Sphinx%20tLW/Voron%20Versions) and [Monolith](Sphinx%20tLW/Monolith%20Versions) builds, assemblies and [hardware BOM](Sphinx%20tLW/Sphinx%20tLW%20Assemblies%20and%20BOM/BOM.md) |
| [`cnSphinx`](cnSphinx) | cnSphinx Short |
| [`cnSphinx Long`](cnSphinx%20Long) | cnSphinx Long |
| [`old`](old) | Earlier Sphinx versions, kept for reference |

---

## 💬 Community

Sphinx is a **work in progress!** If you have any suggestions, feel free to reach out on Discord. If you modify or remix it, please upload here or let me know.

📸 Instagram: [@practically_printed](https://instagram.com/practically_printed)  
💬 Sphinx Development Channel: [sphinx-dev](https://discord.gg/Rgn6Q9szn)

Huge shout out to everyone in the Excit3d and Monolith discord for helping me test and develop this toolhead! Couldn't have done it without their help.

---

## ☕ Support Sphinx

Want to help support my prototyping and development work? Sphinx has been shaped by testers and feedback from the community. If you'd like to chip in, tips on [Ko-fi](https://ko-fi.com/rileyrandall) help me keep iterating and adding hardware compatibility. Never expected, always appreciated.

---

## 📄 License

Sphinx is released under [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International](LICENSE) (CC BY-NC-SA 4.0).

- **Attribution** — credit the Sphinx Toolhead Project
- **NonCommercial** — no commercial use or sale without permission
- **ShareAlike** — remixes must be shared under these same terms

This is not an OSI-approved open source license. Please reach out on Discord if you want to discuss commercial use.

*© Sphinx Toolhead Project – Community-driven and free to remix for non-commercial use.*
