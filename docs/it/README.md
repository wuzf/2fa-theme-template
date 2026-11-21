# Modello di tema per 2FA

<!-- README_LANGUAGE_NAV_START -->

[English](../../README.md) · [简体中文](../zh-CN/README.md) · [繁體中文](../zh-TW/README.md) · [日本語](../ja/README.md) · [한국어](../ko/README.md) ·
[Deutsch](../de/README.md) · [Français](../fr/README.md) · [Español](../es/README.md) · [Português (Brasil)](../pt-BR/README.md) · **[Italiano](README.md)** ·
[Русский](../ru/README.md) · [Türkçe](../tr/README.md) · [Bahasa Indonesia](../id/README.md) · [Tiếng Việt](../vi/README.md) · [ไทย](../th/README.md)

<!-- README_LANGUAGE_NAV_END -->

Questo modello permette di creare temi v2 (`themeApiVersion: 2`, `kind: "app"`, SDK API 1) per l’intera interfaccia di [2FA](https://github.com/wuzf/2fa) dalla versione 2.0.0. Puoi installarlo subito. Include account raggruppati o in elenco, ricerca, ordinamento, filtro per servizio, copia del codice attuale e del successivo, conto alla rovescia, contatori HOTP con gestione degli errori, menu per account, pagina **Gestisci**, messaggi di stato, versione e link al progetto. Supporta 15 lingue, modalità chiara e scura e navigazione da tastiera. L’aspetto essenziale facilita la personalizzazione.

## 1. Prerequisiti

- [Node.js](https://nodejs.org/) 20 o successivo
- [git](https://git-scm.com/)

## 2. Crea il tuo repository

Su GitHub scegli **Use this template → Create a new repository** oppure clona il modello.

```sh
git clone https://github.com/wuzf/2fa-theme-template my-2fa-theme
cd my-2fa-theme
```

In `LICENSE` sostituisci il nome del titolare in `Copyright (c) 2026 2FA Theme Contributors` con il tuo.

## 3. Installa le dipendenze

```sh
npm ci
```

## 4. Apri l’ambiente di sviluppo

```sh
npm run dev
```

Apri <http://127.0.0.1:4201>. Se la porta è occupata, usa `PORT=4300 npm run dev`. L’ambiente usa account di esempio e un orologio simulato. Registra le chiamate senza copiare o salvare dati. I testi dell’applicazione host sono solo in inglese. Dopo aver sistemato il layout, provalo su un’istanza reale al passo 10.

I link in alto attivano la modalità scura, il cinese e la vista compatta. Simulano anche caricamento, elenco vuoto, errore di lettura, disconnessione, accesso da confermare, modifiche offline in sospeso, account nascosti e HOTP da verificare. Puoi aggiungere `?state=offline&scheme=dark&lang=zh-CN` all’URL.

## 5. Struttura e prime modifiche

| Percorso                | Funzione                                                                                              |
| ----------------------- | ----------------------------------------------------------------------------------------------------- |
| `theme.config.js`       | **Inizia qui.** Manifesto con ID, nome, versione, autore, descrizione, fogli di stile e impostazioni. |
| `src/theme.js`          | Struttura delle pagine, schede degli account, messaggi ed eventi. Cerca `Customise:`.                 |
| `src/menu.js`           | Gruppi, funzioni dell’host e ordine delle voci nella pagina **Gestisci**.                             |
| `src/i18n.js`           | Testi del tema in 15 lingue, chiavi dell’host e testi di riserva in inglese.                          |
| `src/hostAppearance.js` | Colori, angoli e caratteri di finestre, menu e avvisi dell’host, da allineare a `tokens.css`.         |
| `src/styles/tokens.css` | Variabili per colori, caratteri e spaziatura in modalità chiara e scura.                              |
| `src/styles/theme.css`  | Layout e componenti.                                                                                  |
| `dev/`                  | Ambiente di sviluppo escluso dal pacchetto.                                                           |
| `scripts/`              | Script di build, server di sviluppo, convalida e test.                                                |
| `tests/`                | Test.                                                                                                 |

1. Modifica `id`, `name`, `author`, `description` in `theme.config.js` e imposta `version` inizialmente a `0.1.0`. Dopo la pubblicazione mantieni lo stesso `id` per identificare la serie.
2. Sostituisci `#/theme/my-2fa-theme/` con `#/theme/<id>/` in `src/theme.js` e aggiorna `name` in `package.json`.
3. Allinea i colori nei due file (`src/styles/tokens.css` + `src/hostAppearance.js`). Un test li confronta.
4. Se cambi il prefisso `tpl-`, aggiornalo insieme in JS, CSS e test.

## 6. Regole per la convalida e il funzionamento

- **Non calcolare i codici.** Mostra solo `otp.current` / `otp.next` dello snapshot. Nello stesso clic chiama `sdk.otp.readCopyTarget()` → `sdk.otp.copy()` senza `await` tra le chiamate. Restituisci il ticket invariato, senza memorizzarlo, copiarlo o crearne uno.
- Per aggiunta, modifica, eliminazione, importazione, esportazione, impostazioni, accesso e disconnessione apri le finestre dell’host con `sdk.host.open()`. Non chiamare direttamente `/api/`.
- **Nessun nuovo tentativo HOTP automatico.** Se l’esito è incerto o da verificare, mostra lo stato e lascia che l’utente prema **Verifica il contatore** (`sdk.otp.reconcile()`).
- Includi tutte le dipendenze. Non caricare CDN, caratteri, immagini, CSS o JS remoti. Sono ammessi solo JS, CSS, JSON, PNG, JPEG, WebP, GIF, WOFF2 e TXT in `licenses/`. Escludi HTML, SVG e mappe del codice sorgente.
- Tutti i file pubblicati sono accessibili. Escludi chiavi, token e dati personali.
- Limita gli stili a `.tpl-theme` per preservare le finestre dell’host. Usa `:hover` solo in `@media (hover: hover)` e aggiungi `:active` allo stesso selettore in `@media (hover: none)`. Mantieni `[hidden] { display: none !important }` e un `:focus-visible` ben visibile.
- Fornisci i testi del tema in tutte le 15 lingue. Usa `sdk.i18n.t(key)` per i nomi delle funzioni dell’host.
- In v2 ogni impostazione ha un’unica etichetta fissa. Abbina cinese e inglese come in `"信息密度 / Density"`.
- Usa solo `#/theme/<id>/...`. Non registrare Service Worker e non svuotare le cache. Per ricaricare usa `sdk.lifecycle.requestReload()` al posto di `location.reload()`.
- Se la sessione è chiusa o l’accesso è da confermare, mostra l’opzione di accesso corretta. Non simulare lo stato reale con dati di esempio.

## 7. Test

```sh
npm test
```

`npm test` esegue i file di `tests/` in sequenza, ciascuno in un processo con un limite di 512 MB e 180 secondi. Evita `node --test tests/`. Se fallisce un confronto DOM, Node stampa l’intero grafo degli oggetti di happy-dom e può esaurire la memoria. Per filtrare per nome mantenendo gli stessi limiti, usa il comando seguente.

```sh
npm test -- menu-order
```

Per un singolo file mantieni il limite di memoria.

```sh
node --max-old-space-size=512 --test tests/menu-order.test.js
```

Confronta gli elementi DOM con `assert.ok(a === b)` ed evita `assert.equal(a, b)`. Senza `HOST_ROOT` i test che richiedono l’host vengono saltati (passo 9). Controlla la formattazione con `npm run format:check` e correggila con `npm run format`.

## 8. Generazione del pacchetto

```sh
npm run build
```

Pacchetto, checksum e manifesto vengono salvati rispettivamente in `dist/2fa-theme.zip`, `dist/2fa-theme.zip.sha256`, `dist/2fa-theme.json`. La build elenca i file e calcola dimensioni e hash SHA-256 dai byte effettivi. A parità di sorgenti lo ZIP è identico. Include tutto `src/`. Metti caratteri e immagini in `assets/` e le licenze in `licenses/`. Il file `LICENSE` viene incluso come `licenses/LICENSE.txt`.

## 9. Convalida con il progetto principale

Clona 2FA accanto al modello e installa le dipendenze.

```sh
git clone https://github.com/wuzf/2fa ../2fa
npm ci --prefix ../2fa
```

Controlla il pacchetto con l’importatore dell’host ed esegui i test con lo script reale.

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

Se riesce, `test:host` mostra l’ID del tema e `packageId` (hash del contenuto).

## 10. Prova sulla tua istanza

Nella tua istanza apri **Aspetto e temi → Importa tema** e scegli `dist/2fa-theme.zip`. Dopo l’installazione controlla l’anteprima con dati di esempio (valida cinque minuti), premi **Applica aspetto** e verifica i punti seguenti.

- Larghezze 320 / 390 / 768 / 1440, modalità chiara e scura, nomi lunghi e più lingue.
- Elenco raggruppato e semplice, tutti gli ordinamenti, ricerca e filtro per servizio.
- Copia del codice attuale e del successivo, copia HOTP e verifica del contatore.
- Menu degli account, tutte le voci di **Gestisci**, tastiera e ripristino del focus alla chiusura delle finestre.
- Salvataggio, avviso di modifiche offline in sospeso, disconnessione e nuovo accesso.
- In caso di problemi `https://your-domain/?safeMode=1` disattiva temporaneamente il tema.

## 11. Pubblicazione

- **Catalogo personale.** In un repository GitHub pubblico metti `catalog.json` nella radice del branch `main` e il pacchetto in `themes/<id>/2fa-theme.zip`. Puoi generare l’indice con `npm run catalog` del catalogo ufficiale. Per installare il tema aggiungi `owner/repository` in **Aspetto e temi → Cataloghi di temi**.
- **Catalogo ufficiale della comunità.** Segui `CONTRIBUTING.md` di [wuzf/2fa-theme-mytheme](https://github.com/wuzf/2fa-theme-mytheme) e invia una PR con `2fa-theme.zip`, `theme.json`, `LICENSE` in `themes/<id>/`.

## 12. Aggiornamento del tema

Mantieni `id`, incrementa `version` in `theme.config.js` (SemVer, `0.1.0` → `0.2.0`), rigenera il pacchetto e importalo di nuovo o aggiornalo nel catalogo. Lo stesso ID sostituisce la versione installata. Mantieni `key` e tipo di ogni impostazione per conservare le preferenze. Aggiungere `capabilities` interrompe gli aggiornamenti automatici del tema.

## 13. Documentazione

- [THEME_APP_SDK.md](https://github.com/wuzf/2fa/blob/main/docs/THEME_APP_SDK.md) descrive montaggio, formato, snapshot e metodi SDK, punti di accesso all’host e verifiche prima della pubblicazione.
- [THEMES.md](https://github.com/wuzf/2fa/blob/main/docs/THEMES.md) tratta installazione, cataloghi, aggiornamenti automatici e modalità provvisoria.

## Licenza

Il modello è distribuito con licenza [MIT](../../LICENSE). Inserisci il tuo nome in `LICENSE` e metti le licenze di caratteri, immagini e altre risorse di terzi in `licenses/`.
