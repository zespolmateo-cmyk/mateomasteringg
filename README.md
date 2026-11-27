# Mateo Mastering Procesor

Konsola masteringowa VST3 (Windows 64-bit) – jedna wtyczka na szynę master.
Gałki i suwaki 3D, analizator widma, mierniki LUFS / True Peak / GR / korelacji.

## Budowanie na GitHubie

1. Nowe repozytorium, np. `MateoMastering`.
2. **Add file → Upload files** – przeciągnij 8 plików (wszystkie luzem, bez folderów):
   `CMakeLists.txt`, `DSP.h`, `PluginProcessor.h`, `PluginProcessor.cpp`,
   `PluginEditor.h`, `PluginEditor.cpp`, `UIComponents.h`, `UIComponents.cpp` → **Commit changes**.
3. **Add file → Create new file**, nazwa `.github/workflows/build.yml`, wklej zawartość pliku `build.yml` → **Commit changes**.
4. **Actions** → zielony ptaszek → **Artifacts** → `Mateo-Mastering-Procesor-VST3-Win64`.
5. `Mateo Mastering Procesor.vst3` skopiuj do `C:\Program Files\Common Files\VST3`.

Lokalnie (Visual Studio): `build.bat`.

## Tor sygnału

INPUT → **LOW END** → [ **MULTIBAND**, **COLOUR**, **MEQ**, **PUNCH** – kolejność zmieniasz strzałkami < > ] → **DETAIL** → **SPACE** → **CLIPPER** → **LIMITER** → MASTER MIX → OUTPUT

Wszystko do limitera działa z 2× nadpróbkowaniem (filtry liniowo-fazowe). Limiter pracuje po nim z 4× detekcją True Peak.

| Moduł | Funkcje |
|-------|---------|
| LOW END | Low cut (OFF/12/24 dB/okt, 15–60 Hz), BASS ±6 dB (85/125/200 Hz), GRIP – kompresja pasma <150 Hz, HARMONICS – nasycenie basu |
| MULTIBAND | 4 pasma (120 / 1k / 5k Hz): wartość + = kompresja, − = ekspansja; IN/OUT trim; mierniki GR |
| COLOUR | Saturacja TUBE / TAPE (15/30 IPS) / IRON, LO/HI DRIVE, BIAS, MIX, OUT |
| MEQ | BASS (półka, LOW Hz), BODY (300 Hz, Q), AIR (półka, HIGH Hz), TILT; wykres krzywej |
| PUNCH | Równoległa kompresja „impact”: ilość 0–200 %, FOCUS (− dół / + obecność), INTENSITY |
| DETAIL | Transient shaper LOW/MID/HIGH (±100 %), SMOOTH LO/HI |
| SPACE | WIDTH 0–200 %, HALO (powietrze w stronie S), MONO BASS poniżej Hz, MONO CHECK |
| CLIPPER | PRE DRIVE, SOFT/HARD, CLEAN/COLOR, sufit 0 dBFS |
| LIMITER | GAIN, RELEASE, CEILING, silniki CLEAN / FAST / DENSE, TP (true peak), L/R LINK |

Mierniki: LUFS Momentary / Short-term / Integrated (EBU R128), True Peak Max (RESET), GR clippera i limitera,
wyjście L/R (RMS + szczyt), korelacja. Okno można skalować (przeciągnij róg). Podwójne kliknięcie = wartość domyślna.
