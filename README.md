# grinder-flasher

Web-Bluetooth-Flasher für die Smart-Grind-by-Weight-Mühle, gehostet über GitHub Pages,
damit Updates direkt vom Android-Handy (Chrome) eingespielt werden können.

## Inhalt
| Pfad | Inhalt |
|---|---|
| `index.html`, `flasher.js` | Web-Flasher aus [jaapp/smart-grind-by-weight](https://github.com/jaapp/smart-grind-by-weight) (`tools/web-flasher`), ergänzt um lokale OTA-Dateien |
| `firmware/v1.4.0-bbw.1.1/` | Update 1.1: Original 1.4.0 + OTA-Rollback-Schutz, Anzeige „FW state“ in System Info |
| `firmware/v1.4.0/` | Unveränderte Original-Release 1.4.0 (Rückweg) |
| `source/update1.1-1.4.0-bbw.1.1.patch` | Quelltext-Änderungen von Update 1 gegenüber Upstream-Commit `afdacc8` |
| `SHA256SUMS.txt` | Prüfsummen der Firmware-Dateien |

## Lizenz
GPL-3.0 (siehe `LICENSE`), wie das Upstream-Projekt. Der vollständige Quelltext der Firmware ergibt sich aus
Upstream-Commit `afdacc8` von jaapp/smart-grind-by-weight plus `source/update1.1-1.4.0-bbw.1.1.patch`.
