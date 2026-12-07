# Sony α9 III – Alles. Gleichzeitig.

Website über die Sony α9 III und ihren Global Shutter: warum die Kamera alle Pixel gleichzeitig ausliest und was das beim Fotografieren bringt.
Einzelprojekt «Website über Dein Lieblingsobjekt» im Modul Interaktive Medien 1, FH Graubünden, MMP, Klasse mmp26b, HS 2026.

## Links

- **Website:** https://www.im1.tozaxelo.myhostpoint.ch/index.html
- **UX-Entwurf (Figma):** https://www.figma.com/design/n5qvWf0n4oUTRRd0fYlFGC

## Aufbau

| Seite | Inhalt |
|---|---|
| `index.html` | Hero mit eigenem Foto, Shutter-Demo (Rolling und Global zum Auslösen), Vergleichsvideo Ventilator, Funktionen für Tempo, Datenblatt |
| `ueber-mich.html` | Porträt, warum die α9 III, Galerie mit drei eigenen Fotos, Impressum |
| `kontakt.html` | Kontaktformular mit Prüfung der Eingaben |
| `danke.html` | Bestätigung nach dem Absenden |

## Umsetzung

- **HTML:** semantische Struktur, Formular mit `label`, Pflichtfeldern und passenden Feldtypen
- **CSS:** Variablen für Farben und Abstände, Grid und Flexbox, responsive von 320 bis 1920 px, `:user-invalid` für Fehlerhinweise im Formular, weniger Bewegung bei `prefers-reduced-motion`
- **JavaScript:** `theme.js` schaltet Hell/Dunkel um und speichert die Wahl im `localStorage` · `menu.js` öffnet das Menü auf dem Handy · `demo.js` steuert die Shutter-Demo
- **Geprüft:** W3C-Validator für HTML und CSS ohne Fehler · Lighthouse (Mobil): Barrierefreiheit, Best Practices und SEO je 100

## Reflexion

Die α9 III fasziniert mich, da dies die erste Vollformatkamera mit einem Global Shutter ist. Es ist ein Werkzeug, welches ich täglich bei meiner Arbeit brauche und mir viele Aufgaben vereinfacht. Diese Webseite ist für technikinteressierte Personen, die noch nicht genau wissen, was ein Global Shutter genau ist.

Der Hell/Dunkel-Wechsel hat erstaunlich gut funktioniert, durch die Verwendung von Variablen. Die Shutter-Demo ist sicher der schwierigste Part der Webseite, hat aber nach dem erneuten Einlesen in JS ziemlich gut funktioniert.

Schwierigkeiten gab es beim Alpha-Zeichen, welches bei Grossschreibung zum generischen A wurde, was mit einer eigenen CSS-Klasse nun gelöst wurde. Zudem im Figma das Prototyping, da ich die Erfahrung machte, dass nicht jede Funktion und jeder Button auf Figma im Prototyp erstellt wird, sondern nur ein Nutzerflow, durch welchen sich Tester durchklicken sollen. Dies war etwas Neues für mich, was einiges mehr an Aufwand erforderte.

Als Fazit nehme ich mit, dass sich eine gute Planung auszahlt. Die Variablen von Anfang an sauber anzulegen, hat mir später viel Arbeit erspart. Zudem brauchen Details wie das Alpha-Zeichen mehr Zeit als gedacht. Beim nächsten Projekt würde ich zuerst den Entwurf in Figma fertigstellen und erst danach die Webseite bauen.

## Werkzeuge und Quellen

- **Werkzeuge:** PHPStorm (Code und Upload), Git und GitHub, Figma (UX-Entwurf), DaVinci Resolve (Vergleichsvideo), Hostpoint (Hosting), W3C-Validatoren, PageSpeed Insights (Lighthouse)
- **Schriften:** Archivo und IBM Plex Mono über Google Fonts (SIL Open Font License)
- **Fotos und Video:** eigene Aufnahmen
- **Technische Daten:** [sony.ch, Technische Daten](https://www.sony.ch/de/interchangeable-lens-cameras/products/ilce-9m3/spec) (geprüft am 07.12.2026) · Sony-Medienmitteilung vom 07.11.2023 (via [Shutter Muse](https://shuttermuse.com/sony-announces-a9-iii-camera-global-shutter)) · [PopPhoto](https://www.popphoto.com/news/sony-a9-iii-camera-specs-details/) · [Wikipedia](https://en.wikipedia.org/wiki/Sony_%CE%B19_III)
- **Unterricht:** Kurs-Repository Interaktive Medien 1 (FHGR)

### KI-Nutzung

Ich habe Claude (Anthropic) als Hilfe eingesetzt, in der Claude-App (Claude Code), zuletzt mit dem Modell Claude Opus 5.5, für:

- eine Anleitung mit Erklärungen und Code-Beispielen, welche jedoch generelle Beispiele waren und von mir in mein Projekt integriert werden mussten
- Entwürfe für die Texte, die ich überarbeitet habe
- das Browser-Icon (`favicon.ico`, `img/favicon.svg`, `img/apple-touch-icon.png`)
- Prüfungen: Fehlersuche, W3C-Validatoren, Kontraste, Lighthouse, Vergleich mit dem Figma-Entwurf, technische Daten mit sony.ch abgeglichen

Selbst gemacht habe ich:

- Designkonzept
- Bau des Prototyps in Figma
- Umsetzung des Codes anhand der Anleitung
- Validierung
- Fotos: Aufnahme und Export
- Videoaufnahmen mit der Sony FX3 und der α9 III
- Reflexion
