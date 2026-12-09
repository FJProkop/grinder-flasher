# grinder-flasher

Web-Bluetooth-Flasher für die Smart-Grind-by-Weight-Mühle, gehostet über GitHub Pages,
damit Updates direkt vom Android-Handy (Chrome) eingespielt werden können.

## Inhalt
| Pfad | Inhalt |
|---|---|
| `index.html`, `flasher.js` | Web-Flasher aus [jaapp/smart-grind-by-weight](https://github.com/jaapp/smart-grind-by-weight) (`tools/web-flasher`), ergänzt um lokale OTA-Dateien |
| `firmware/v1.4.0-diag/` | Diagnose: Original 1.4.0 + Firmware-Diagnose in System Info (ohne Rollback-Schutz) |
| `firmware/v1.4.0-bbw.1.2/` | Testversion: Rollback-Schutz + Startprotokoll für die Diagnose |
| `firmware/v1.4.0/` | Unveränderte Original-Release 1.4.0 (Rückweg) |
| `source/*.patch` | Quelltext-Änderungen gegenüber Upstream-Commit `afdacc8` |
| `SHA256SUMS.txt` | Prüfsummen der Firmware-Dateien |

## Lizenz
GPL-3.0 (siehe `LICENSE`), wie das Upstream-Projekt. Der vollständige Quelltext der Firmware ergibt sich aus
Upstream-Commit `afdacc8` von jaapp/smart-grind-by-weight plus dem jeweiligen Patch in `source/`.
