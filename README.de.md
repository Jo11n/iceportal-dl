# ICEportal-dl Media Downloader

> [Englische Version](README.md)

Ein Userscript, das beim Download von Medien (Hörbücher, Podcasts, Magazine) aus dem ICEportal der DB hilft. Damit die Wartezeit auf den Anschlusszug schneller vergeht.

- Listet Audiobooks, Podcasts und Magazine (mit Ausgabedatum) auf
- Filtermöglichkeiten (Kategorie, Genre, Zeit; bei Magazinen auch Zeitung/Magazin/Englisch)
- Setzt nützliche Dateinamen
- Fügt Meta-Daten hinzu (Hörbücher)
- Baut optional aus vielen kleinen Audiodateien eine große (Hörbücher)
- Merkt sich Download-Fortschritt mit Checkmarks und Teilzähler (Magazine je Ausgabe)
- Markiert Titel, die seit dem letzten Besuch neu sind, mit [NEU] und kann nach ihnen filtern


![Screenshot](screenshot.png)


## Installation

1. Einen Userscript-Manager installieren, z. B. [Tampermonkey](https://www.tampermonkey.net/).
2. Das Script installieren: [iceportal-dl.user.js](https://raw.githubusercontent.com/Jo11n/iceportal-dl/main/iceportal-dl.user.js) 
3. Im Zug-WLAN [iceportal.de](https://iceportal.de) öffnen; unten rechts erscheint ein Button.

## Scope

Videos (DRM) sind out of scope.

## Inspirationsquellen / Alternativen

- [https://github.com/julijane/iceportal-leecher](https://github.com/julijane/iceportal-leecher) (Go)
- [https://github.com/ddrews-de/iceportal-downloader](https://github.com/ddrews-de/iceportal-downloader) (Python)
- [https://github.com/alexanderadam/train_portal_downloader](https://github.com/alexanderadam/train_portal_downloader) (Ruby)

## Änderungen

[changelog](CHANGELOG.md)