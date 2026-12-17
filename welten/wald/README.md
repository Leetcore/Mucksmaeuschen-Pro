# Welt: Wald

Ein Pixel-Wald mit zwei großen Bäumen, Baumstumpf, vielen Blumen (Tulpen, Gänseblümchen …), vielen Pilzen (Fliegenpilze, Steinpilze) und einer dynamischen Tierpopulation,
die aufeinander und auf die Lautstärke reagiert.
A pixel forest with two big trees, a stump, flowers, toadstools and residents that react to the noise level.

Status: **spielbar**

## Verhalten

Bei Stille laufen die Tiere umher und begegnen sich. Bei etwas Lärm zittern sie,
bei „Zu laut!“ zieht sich der Wald zurück. Wird es wieder ruhig, erscheinen die
übrig gebliebenen Tiere wieder.

Ausprobieren: „Ohne Mikrofon“ starten und mit den Tasten **1–4** die Stufe wechseln.

## Dateien

| Datei | Wofür |
|---|---|
| `welt.js` | Name, Farben (Himmel, Gras, Laub, Stamm …), Items und Kreaturen |
| `szene.js` | Zeichnung und Verhalten aller Bewohner |
| `vorschau.svg` | Bild für die Auswahl im Startbildschirm |
| `assets/` | (noch leer) |

## Dynamische Tiere

Die Szene startet mit genau einem zufällig erzeugten Tier. Danach kommt bei ruhigem
Betrieb jede Minute ein weiteres Tier hinzu. Die Kapazität richtet sich nach der
Fensterbreite: drei Tiere pro 200 Pixel, maximal 20 Tiere.
Typ, Größe, Farben und Augen werden für jedes Tier neu gewürfelt. Tiere bewegen sich
zufällig, begrüßen sich bei Nähe und zeigen dabei ein kleines Herz.
Bei „Zu laut!“ kündigt eine Warnanimation den Rückzug an. Danach verschwinden höchstens
10 Tiere aus der Population; die übrigen kommen nach dem Lärm wieder sichtbar zum Vorschein.

## Selbst ändern / Make changes

- **Farben** von Himmel, Gras, Laub und Stämmen stehen in `welt.js`.
- **Tiere und Gegenstände** sind in `szene.js` als Text-Pixelbilder gemalt: jeder Buchstabe
  ist ein Pixel, `.` ist durchsichtig. Welche Farbe ein Buchstabe hat, steht in `FARBEN`.
- **Wo** etwas steht, steht in `aufbauen()` als Anteil von Breite und Höhe (0 … 1).
- Wo die Wiese anfängt, steuert `BODEN` oben in `szene.js`.

Das Aussehen ist an `img/wald.png` angelehnt, aber alles ist im Code selbst gemalt.
