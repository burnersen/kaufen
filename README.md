# Kaufen

**Deutsch** · [English](README.en.md)

[![PHP 7.4+](https://img.shields.io/badge/PHP-7.4%2B-777BB4?logo=php&logoColor=white)](#voraussetzungen)
[![Lizenz: AGPLv3](https://img.shields.io/badge/Lizenz-AGPLv3-blue)](#lizenz)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Unterst%C3%BCtze%20mich-FF5E5B?logo=kofi&logoColor=white)](https://ko-fi.com/burnersen)

**[⬇️ Neuestes Release herunterladen](../../releases/latest)** · **[🌐 Webseite](https://tech.burnersen.de/tools/kaufen/)** · **[☕ Spendier mir einen Kaffee](https://ko-fi.com/burnersen)**

<sub>🇬🇧 In English: [tech.burnersen.de/en/tools/kaufen-en](https://tech.burnersen.de/en/tools/kaufen-en/)</sub>

Gemeinsame Einkaufslisten zum Selbsthosten. Auf dem Server laufen PHP und SQLite, im Browser schlichtes JavaScript und CSS. Keine Frameworks, keine Abhängigkeiten, kein Build-Schritt, kein MySQL. Läuft auf einfachem Webspace und wird mit einer einzigen Datei installiert.

Produkte tippt man aus einem fertigen Katalog an, sortiert nach Warengruppen. Im Laden tippt man sie wieder an, dann bleiben sie abgehakt und durchgestrichen stehen, und zwar bei allen, die die Liste teilen. Was ihr regelmäßig kauft, schlägt Kaufen rechtzeitig wieder vor oder setzt es auf Wunsch von allein auf die Liste.

`kaufen-install.php` hochladen, im Browser öffnen, erstes Konto anlegen. Das ist die ganze Installation.

Wer gar nichts auf einem Server haben will, tippt auf der Anmeldeseite auf **„Ohne Konto nutzen, nur auf diesem Gerät“**. Dann bleiben alle Listen auf dem eigenen Handy oder Rechner, siehe [Lokaler Modus](ANLEITUNG.md#nur-auf-diesem-gerät-lokaler-modus).

<p align="center">
  <img src="docs/de/liste.png" alt="Die Einkaufsliste als Kacheln mit Farbverlauf, Symbol und Zähler je Warengruppe, Mengen, Hinweisen und darunter „Bald wieder fällig“" width="320">
</p>

> 💜 Gefällt dir Kaufen? Ein ⭐ auf GitHub ist die einfachste Art, mir das zu sagen.

## Voraussetzungen

- PHP 7.4 oder neuer (empfohlen 8.x) mit der Erweiterung `pdo_sqlite`
- Ein Webserver mit PHP. **Apache** (und LiteSpeed) sperren die internen Ordner von selbst über `.htaccess`, sofern der Webspace `.htaccess`-Dateien beachtet, was bei fast jedem Hoster der Fall ist. **nginx** und andere Server brauchen zwei Zeilen in der Konfiguration, siehe [Daten schützen](ANLEITUNG.md#daten-schützen).
- **HTTPS.** Ohne HTTPS geht das Passwort im Klartext durchs Netz, und die App lässt sich nicht aufs Handy installieren.
- Für Mitteilungen aufs Handy zusätzlich: die Erweiterung `openssl`, dazu `curl` oder `allow_url_fopen`, und der Webspace muss ausgehende Verbindungen erlauben. Fehlt etwas davon, läuft Kaufen ganz normal, nur ohne Mitteilungen. Dasselbe gilt für die Updates per Knopfdruck.

## Installation

1. Aus dem [neuesten Release](../../releases/latest) die Datei `kaufen-install.php` herunterladen und in ein Verzeichnis auf dem Webserver kopieren.
2. PHP muss in dieses Verzeichnis schreiben dürfen (es legt dort `index.php`, den Ordner `app/` und später `data/` an).
3. `kaufen-install.php` **sofort** im Browser aufrufen und auf „Jetzt installieren“ klicken. Die Datei packt das Programm aus, löscht sich selbst und leitet weiter. Dort das erste Konto anlegen. Dieses Konto ist der Administrator. Meldet der Installer, dass er sich nicht löschen konnte, die Datei bitte von Hand löschen.
4. **Prüfen, dass die internen Ordner von außen gesperrt sind** (wichtig, siehe [Daten schützen](ANLEITUNG.md#daten-schützen)): `https://deine-adresse/data/config.php` und `https://deine-adresse/app/routes/api.php` aufrufen. Beide müssen „403 Forbidden“ zeigen (oder „404 Not Found“). Eine leere weiße Seite heißt: die Sperre greift nicht.
5. Im Menü unter *Konten* die weiteren Konten anlegen und dabei gleich in die gemeinsame Liste einladen.

> ⚠️ Wer ein frisch hochgeladenes, noch nicht eingerichtetes Kaufen als Erster aufruft, wird Administrator. Schritt 3 also direkt nach dem Hochladen erledigen.

**Lieber von Hand?** Im Release liegt auch `kaufen-<Version>.zip`. Entpacken und den Inhalt des Ordners `kaufen/` hochladen, also `index.php` **und** den Ordner `app/`. Danach weiter mit dem ersten Aufruf im Browser und Schritt 4.

### Aufs Handy

Die Adresse im Browser öffnen, anmelden (oder „Ohne Konto nutzen“), dann im Browser-Menü „Zum Startbildschirm hinzufügen“ (iPhone: Teilen → „Zum Home-Bildschirm“). Danach startet Kaufen wie eine App. Am Rechner bieten Chrome und Edge in der Adresszeile „Installieren“ an.

## Aktualisieren

**Ab Version 1.10.0 am einfachsten:** im Menü *Sicherung und Update* auf „Jetzt nach Updates suchen“ und dann „Jetzt aktualisieren“ tippen. Dafür muss PHP die Programmdateien überschreiben dürfen und Verbindungen nach außen aufbauen können (curl oder `allow_url_fopen`). Wer das nicht will, schaltet es in `data/config.php` mit `'update_url' => ''` ab.

Von Hand: den neuen `kaufen-install.php` hochladen und aufrufen. Ersetzt werden nur die Programmdateien, der Ordner `data/` bleibt unangetastet.

Vor einem Update schadet eine Sicherung nie, siehe [Sichern und Zurückholen](ANLEITUNG.md#sichern-und-zurückholen).

## 📖 Mehr

**[Ausführliche Anleitung](ANLEITUNG.md):** alle Bilder, So funktioniert's mit allen Gesten, alle Funktionen (gemeinsam einkaufen, lokaler Modus, Demo-Modus), [Daten schützen](ANLEITUNG.md#daten-schützen) mit nginx, Sichern und Zurückholen, Aufbau und Gut zu wissen.

## ☕ Unterstützen und Haftung

Wenn dir Kaufen Zeit spart, kannst du mir [auf Ko-fi einen Kaffee spendieren](https://ko-fi.com/burnersen). ☕

Kaufen ist kostenlose Hobby-Software ohne jede Gewähr, Nutzung auf eigene Gefahr. Mach regelmäßig und vor jedem Update eine Sicherung; für einen eigenen Server bist du selbst verantwortlich. Siehe Abschnitte 15 und 16 der [Lizenz](LICENSE).

## Lizenz

GNU Affero General Public License v3.0, siehe [LICENSE](LICENSE).
