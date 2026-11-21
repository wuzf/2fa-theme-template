# Designvorlage für 2FA

<!-- README_LANGUAGE_NAV_START -->

[English](../../README.md) · [简体中文](../zh-CN/README.md) · [繁體中文](../zh-TW/README.md) · [日本語](../ja/README.md) · [한국어](../ko/README.md) ·
**[Deutsch](README.md)** · [Français](../fr/README.md) · [Español](../es/README.md) · [Português (Brasil)](../pt-BR/README.md) · [Italiano](../it/README.md) ·
[Русский](../ru/README.md) · [Türkçe](../tr/README.md) · [Bahasa Indonesia](../id/README.md) · [Tiếng Việt](../vi/README.md) · [ไทย](../th/README.md)

<!-- README_LANGUAGE_NAV_END -->

Mit dieser Vorlage gestaltest du das gesamte Frontend von [2FA](https://github.com/wuzf/2fa) ab 2.0.0 als Design v2 (`themeApiVersion: 2`, `kind: "app"`, SDK API 1). Sie lässt sich direkt installieren und bietet gruppierte oder flache Kontolisten, Suche, Sortierung, Dienstfilter, Kopieren des aktuellen und nächsten Codes, Countdown, HOTP-Zähler mit Fehlerbehandlung, Kontomenüs, die Seite **Verwalten**, Statusmeldungen, Versionsangabe und Projektlinks. Sie unterstützt 15 Sprachen, helle und dunkle Darstellung und Tastaturbedienung. Das schlichte Layout lässt sich leicht anpassen.

## 1. Voraussetzungen

- [Node.js](https://nodejs.org/) ab Version 20
- [git](https://git-scm.com/)

## 2. Eigenes Repository anlegen

Wähle auf GitHub **Use this template → Create a new repository** oder klone die Vorlage.

```sh
git clone https://github.com/wuzf/2fa-theme-template my-2fa-theme
cd my-2fa-theme
```

Ersetze in `LICENSE` den Namen des Rechteinhabers in `Copyright (c) 2026 2FA Theme Contributors` durch deinen Namen.

## 3. Abhängigkeiten installieren

```sh
npm ci
```

## 4. Entwicklungsumgebung starten

```sh
npm run dev
```

Öffne <http://127.0.0.1:4201>. Ist der Port belegt, starte mit `PORT=4300 npm run dev`. Die Vorschau verwendet Beispieldaten und eine simulierte Uhr. Sie protokolliert Aufrufe, ohne etwas zu kopieren oder zu speichern. Texte der Hauptanwendung sind nur auf Englisch verfügbar. Prüfe das fertige Layout in einer echten Instanz (Schritt 10).

Oben kannst du Dunkelmodus, Chinesisch und Kompaktansicht wählen sowie Ladezustand, leere Liste, Lesefehler, Abmeldung, unbestätigte Anmeldung, ausstehende Offline-Änderungen, ausgeblendete Konten und ungeprüfte HOTP-Zähler simulieren. Alternativ hängst du etwa `?state=offline&scheme=dark&lang=zh-CN` an die URL an.

## 5. Projektaufbau und erste Änderungen

| Pfad                    | Aufgabe                                                                                                     |
| ----------------------- | ----------------------------------------------------------------------------------------------------------- |
| `theme.config.js`       | **Hier beginnen.** Manifest mit ID, Name, Version, Autor, Beschreibung, Stildateien und Einstellungen.      |
| `src/theme.js`          | Seitenaufbau, Kontokarten, Meldungen und Ereignisse. Achte auf `Customise:`.                                |
| `src/menu.js`           | Gruppen, Funktionen und Reihenfolge auf der Seite **Verwalten**.                                            |
| `src/i18n.js`           | Eigene Texte in 15 Sprachen sowie Textschlüssel der Hauptanwendung mit englischen Ersatztexten.             |
| `src/hostAppearance.js` | Farben, Ecken und Schriften für Dialoge, Menüs und Hinweise der Hauptanwendung. Mit `tokens.css` abstimmen. |
| `src/styles/tokens.css` | Variablen für Farben, Schriften und Abstände, getrennt für hell und dunkel.                                 |
| `src/styles/theme.css`  | Layout und Komponenten.                                                                                     |
| `dev/`                  | Entwicklungsumgebung, die außerhalb des Pakets bleibt.                                                      |
| `scripts/`              | Skripte für Build, Entwicklungsserver, Validierung und Tests.                                               |
| `tests/`                | Tests.                                                                                                      |

1. Ändere `id`, `name`, `author`, `description` in `theme.config.js`. Beginne bei `version` mit `0.1.0`. Die `id` kennzeichnet die Designreihe und bleibt nach Veröffentlichung unverändert.
2. Ersetze in `src/theme.js` die Route `#/theme/my-2fa-theme/` durch `#/theme/<id>/` und ändere `name` in `package.json`.
3. Stimme die Farben in beiden Dateien ab (`src/styles/tokens.css` + `src/hostAppearance.js`). Ein Test vergleicht sie.
4. Ersetze das Klassenpräfix `tpl-` bei Bedarf in JS, CSS und Tests zusammen.

## 6. Regeln für ein funktionsfähiges Design

- **Berechne keine Codes.** Zeige nur `otp.current` / `otp.next` aus dem Snapshot. Rufe beim selben Klick `sdk.otp.readCopyTarget()` → `sdk.otp.copy()` ohne `await` dazwischen auf. Gib das Ticket unverändert zurück. Speichere, kopiere oder erzeuge es nie selbst.
- Öffne zum Hinzufügen, Bearbeiten, Löschen, Importieren, Exportieren, für Einstellungen und zur An- und Abmeldung die Dialoge über `sdk.host.open()`. Keine direkten Aufrufe von `/api/`.
- **HOTP nie automatisch wiederholen.** Zeige bei unklarem Ergebnis oder ausstehender Prüfung den Status an. Der Nutzer wählt **Zählerstand prüfen** (`sdk.otp.reconcile()`).
- Bündle alle Abhängigkeiten lokal. Keine CDNs oder externen Schriften, Bilder, CSS- oder JS-Dateien. Erlaubt sind JS, CSS, JSON, PNG, JPEG, WebP, GIF, WOFF2 sowie TXT unter `licenses/`. HTML, SVG und Source Maps sind ausgeschlossen.
- Alle Paketdateien sind öffentlich. Entferne Schlüssel, Tokens und personenbezogene Daten.
- Beschränke Stile auf `.tpl-theme`, damit Dialoge unberührt bleiben. Nutze `:hover` nur in `@media (hover: hover)` und ergänze für denselben Selektor `:active` in `@media (hover: none)`. Behalte `[hidden] { display: none !important }` und ein sichtbares `:focus-visible` bei.
- Liefere eigene Texte in allen 15 Sprachen und hole Funktionsnamen über `sdk.i18n.t(key)`.
- Jede Einstellung hat in v2 nur eine feste Beschriftung. Kombiniere Chinesisch und Englisch wie in `"信息密度 / Density"`.
- Nutze nur `#/theme/<id>/...`. Registriere keinen Service Worker, leere keine Caches und verwende zum Neuladen `sdk.lifecycle.requestReload()` anstelle von `location.reload()`.
- Zeige nach Abmeldung und bei unbestätigter Anmeldung den passenden Anmeldezugang. Verwende keine Beispieldaten für reale Zustände.

## 7. Tests

```sh
npm test
```

`npm test` führt die Dateien in `tests/` nacheinander in eigenen Prozessen mit je 512 MB und 180 Sekunden aus. Vermeide `node --test tests/`. Bei einem fehlgeschlagenen DOM-Vergleich gibt Node den gesamten Objektgraphen von happy-dom aus, was den Speicher schnell erschöpft. So filterst du mit denselben Grenzen nach Dateinamen.

```sh
npm test -- menu-order
```

Für eine einzelne Datei setzt du die Speichergrenze ausdrücklich.

```sh
node --max-old-space-size=512 --test tests/menu-order.test.js
```

Vergleiche DOM-Elemente mit `assert.ok(a === b)`. Vermeide `assert.equal(a, b)`. Ohne `HOST_ROOT` werden Tests mit Hauptprojekt übersprungen (Schritt 9). Prüfe die Formatierung mit `npm run format:check` und korrigiere sie mit `npm run format`.

## 8. Paket erstellen

```sh
npm run build
```

Paket, Prüfsumme und Manifest entstehen als `dist/2fa-theme.zip`, `dist/2fa-theme.zip.sha256`, `dist/2fa-theme.json`. Dateiliste, Größen und SHA-256 basieren auf den tatsächlichen Bytes. Gleiche Quellen liefern identische ZIP-Dateien. `src/` wird vollständig verpackt. Lege Schriften und Bilder in `assets/` und ihre Lizenzen in `licenses/` ab. `LICENSE` wird als `licenses/LICENSE.txt` aufgenommen.

## 9. Mit dem Hauptprojekt prüfen

Klone 2FA neben die Vorlage und installiere die Abhängigkeiten.

```sh
git clone https://github.com/wuzf/2fa ../2fa
npm ci --prefix ../2fa
```

Prüfe das Paket mit der Importfunktion der Hauptanwendung und teste mit deren echtem Skript.

```sh
HOST_ROOT=../2fa npm run test:host
HOST_ROOT=../2fa npm test
```

Windows PowerShell

```powershell
$env:HOST_ROOT = '../2fa'
npm run test:host
npm test
```

Bei Erfolg gibt `test:host` die Design-ID und die `packageId` (Hash des Paketinhalts) aus.

## 10. In die eigene Instanz importieren

Öffne in deiner 2FA-Instanz **Darstellung und Designs → Thema importieren** und wähle `dist/2fa-theme.zip`. Prüfe nach der Installation die Vorschau mit Beispieldaten (fünf Minuten gültig), klicke auf **Darstellung anwenden** und teste Folgendes.

- Breiten 320 / 390 / 768 / 1440, helle und dunkle Darstellung, lange Namen und mehrere Sprachen.
- Gruppierte und flache Liste, alle Sortierungen, Suche und Dienstfilter.
- Aktuellen und nächsten Code kopieren, HOTP kopieren und Zähler prüfen.
- Kontomenüs und alle Einträge unter **Verwalten**, Tastaturbedienung und Rückkehr des Fokus nach dem Schließen eines Dialogs.
- Änderungen speichern, Hinweis auf ausstehende Offline-Änderungen, abmelden und erneut anmelden.
- Bei Problemen deaktiviert `https://your-domain/?safeMode=1` das Design vorübergehend.

## 11. Veröffentlichen

- **Eigener Katalog.** Lege in einem öffentlichen GitHub-Repository auf `main` die Datei `catalog.json` im Stammverzeichnis und das Paket unter `themes/<id>/2fa-theme.zip` ab. Der Befehl `npm run catalog` aus dem offiziellen Katalog erstellt den Index. Zur Installation fügt man `owner/repository` unter **Darstellung und Designs → Themenkataloge** hinzu.
- **Offizieller Community-Katalog.** Lege `2fa-theme.zip`, `theme.json`, `LICENSE` in `themes/<id>/` ab und erstelle gemäß `CONTRIBUTING.md` einen PR für [wuzf/2fa-theme-mytheme](https://github.com/wuzf/2fa-theme-mytheme).

## 12. Design aktualisieren

Behalte die `id`, erhöhe `version` in `theme.config.js` (SemVer, `0.1.0` → `0.2.0`) und baue das Paket neu. Importiere es erneut oder ersetze es im Katalog. Dieselbe ID ersetzt die installierte Version. Behalte `key` und Typ der Einstellungen bei, damit Nutzerwerte erhalten bleiben. Neue `capabilities` stoppen automatische Updates für dieses Design.

## 13. Weiterführende Dokumentation

- [THEME_APP_SDK.md](https://github.com/wuzf/2fa/blob/main/docs/THEME_APP_SDK.md) beschreibt Einbindung, Paketformat, SDK-Snapshot und Methoden, Funktionen der Hauptanwendung und die Checkliste zur Veröffentlichung.
- [THEMES.md](https://github.com/wuzf/2fa/blob/main/docs/THEMES.md) erklärt Installation, Kataloge, automatische Updates und abgesicherten Modus.

## Lizenz

Die Vorlage steht unter der [MIT](../../LICENSE)-Lizenz. Trage deinen Namen in `LICENSE` ein und lege die Lizenzen für Schriften, Bilder und andere Inhalte Dritter in `licenses/` ab.
