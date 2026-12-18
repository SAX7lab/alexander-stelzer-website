# Alexander Stelzer – persönliche Website

Einseitige Website von Alexander Stelzer, MA: Financial Controller in der Bahnlogistik
(LTE-Group), Schwerpunkt Controlling-Automatisierung mit Excel/VBA und Power-BI-Dashboards.

Live: https://alexanderstelzer.at (GitHub Pages)

## Aufbau

```
index.html                 die ganze Seite auf Deutsch: Markup, CSS, JavaScript (EN-Wörterbuch)
en.html                    englische Fassung unter /en, von build.py aus index.html erzeugt (nicht von Hand ändern)
404.html                   Fehlerseite (DE/EN)
robots.txt, sitemap.xml    für Suchmaschinen, von build.py erzeugt
CNAME                      eigene Domain für GitHub Pages
favicon.svg                AS-Monogramm
fonts/                     Space Grotesk, IBM Plex Mono (selbst gehostet, SIL OFL 1.1)
img/alexander-stelzer.jpg  Porträt (1100 px)
img/og-image.jpg           Vorschaubild für Link-Shares (1200 × 630)
cv.html                    Lebenslauf-Quelle (bearbeitbar, A4-Layout)
alexander-stelzer-cv.pdf   Lebenslauf als PDF, aus cv.html erzeugt
img/cv-portrait.jpg        Porträt-Ausschnitt für den Lebenslauf
```

Jeder Push auf `main` geht über GitHub Pages live. Nach Änderungen an `cv.html` das PDF neu erzeugen
(lokal mit headless Chrome, siehe `build.py`), damit Website und Lebenslauf übereinstimmen.

## Offene Punkte

- [x] Lebenslauf neu als cv.html aufgebaut und korrigiert (Dezember 2026)

© Alexander Stelzer. Alle Rechte vorbehalten.
