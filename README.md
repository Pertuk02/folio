# Folio

**PDF and LaTeX in one place.** Read, annotate, sign, fill in and edit PDFs; write and compile LaTeX projects. Windows and Mac. Everything runs on your computer: no account, no subscription, no file is ever uploaded anywhere.

[**⬇ Download the latest version**](../../releases/latest) · [Italiano ↓](#italiano)

---

## Download and install

1. Open **[Releases › Latest](../../releases/latest)** and download `Folio-Setup-X.Y.Z.exe` (about 140 MB).
2. Run it. The first time, Windows may say *"Windows protected your PC"*: click **More info › Run anyway** (the Setup is not digitally signed, which costs money every year for a free app).
3. No administrator rights needed and nothing else to install: the LaTeX engine is included.

**Requirements:** Windows 10 or 11, 64-bit. About 400 MB of disk space.

During installation you can choose to open PDFs and `.tex` files with Folio and to add a desktop shortcut.

### Mac

1. Download `Folio-X.Y.Z-mac-arm64.dmg` for a Mac with Apple Silicon (M1 or later, from late 2020) or `Folio-X.Y.Z-mac-x86_64.dmg` for an Intel Mac (Apple menu › About This Mac › *Chip* or *Processor*).
2. Open the `.dmg` and drag **Folio** onto **Applications**.
3. The first time, macOS says it can't verify the developer (Folio isn't notarized by Apple): click **Done**, then open **System Settings › Privacy & Security**, scroll down and click **Open Anyway** next to Folio. On macOS 14 or earlier, right-click Folio › **Open** is enough. You only do this once: updates install by themselves.

**Requirements:** macOS 11 Big Sur or later. To open PDFs, `.tex`, `.md` and `.txt` files with Folio by default: right-click a file › **Get Info** › *Open with* › Folio › **Change All…**.

## Updates

Folio checks for a new version by itself once a day. When there is one, it shows you what's new and installs it with one click: Folio closes for a few seconds and reopens on the new version, with your settings, signatures and documents untouched. You can also check at any time from the menu (**Updates…**) or turn the automatic check off.

## What Folio does

**Reading**
- Single or two-page view, continuous scrolling or page by page, reading mode (F11)
- Night, sepia and high-contrast reading colours (photos stay in colour)
- Two documents, or two places in the same document, side by side
- Search, bookmarks, table of contents, back/forward after a link
- Reopens the documents you had open, each at the page you were on

**Annotating and signing**
- Highlight, underline, strike out, notes, text boxes, pen, shapes, arrows, stamps, images
- Your signature (drawn, typed or from a picture) placed in one click
- Comments panel to review all notes in a document

**Forms**
- Fill in any form, even those without fields: Folio detects where to write
- Fills in your details (name, address, tax code…) automatically from your profile
- Clear or flatten a form when it's done

**Editing**
- Edit the existing text and images of a PDF, find and replace
- Header and footer, page numbers, watermark
- Permanent redaction (also of every occurrence of a word)

**Pages and files**
- Organize pages: reorder, rotate, delete, insert, extract
- Merge files, split a PDF (by ranges, every N pages, by chapters, by size, by hand)
- Crop margins (automatically trimming the white space, also on scans)
- Export pages as images; convert PDF ⇄ Word (Word → PDF uses Microsoft Word or LibreOffice, if installed)
- Compress a PDF (three levels, with the size before and after)
- Protect with a password, with optional limits on printing, copying and editing
- Make scans searchable (OCR with the system's engine: Windows OCR or macOS Vision, on your computer)
- Compare two PDFs: added, removed and changed words highlighted side by side

**LaTeX**
- Open a project folder, edit with a code editor (highlighting, autocomplete, snippets), compile with one key
- The PDF updates next to the code; click to jump between the source and the PDF (SyncTeX)
- Compile problems listed with the line they refer to
- Engine included (Tectonic): the first compile of a document downloads the LaTeX packages it uses, once

**Text and Markdown**
- Open and write `.txt` and `.md` files in their own tab: encoding and line endings stay as they were
- Markdown preview beside the text (tables, checklists, images, formulas) and export to PDF with one click

**Everything else**
- English or Italian interface; light and dark themes with customisable colours
- Unsaved changes recovered if Folio or the PC closes unexpectedly; a backup copy of every file you overwrite

## Your data

- Settings, signatures and profile: `%APPDATA%\Folio` (Mac: `~/Library/Application Support/Folio`). Backups of overwritten files: `%LOCALAPPDATA%\Folio\backup` (Mac: `…/Folio/local/backup`).
- Folio connects to the internet only to check for updates (GitHub) and, for LaTeX, to download missing packages.
- Uninstall from **Windows Settings › Apps**: you can choose whether to keep your data.

## Problems?

If something doesn't work, open the menu **Error log…**, copy it and send it to whoever gave you Folio.

---

<a id="italiano"></a>

# Folio (italiano)

**PDF e LaTeX in un solo posto.** Leggi, annota, firma, compila e modifica i PDF; scrivi e compila progetti LaTeX. Windows e Mac. Tutto gira sul tuo computer: niente account, niente abbonamenti, nessun file viene mai caricato da qualche parte.

[**⬇ Scarica l'ultima versione**](../../releases/latest)

## Scaricare e installare

1. Apri **[Releases › Latest](../../releases/latest)** e scarica `Folio-Setup-X.Y.Z.exe` (circa 140 MB).
2. Avvialo. La prima volta Windows può dire *"Windows ha protetto il PC"*: **Ulteriori informazioni › Esegui comunque** (il Setup non è firmato digitalmente: la firma costa ogni anno, per un'app gratuita).
3. Non servono permessi di amministratore e non va installato nient'altro: il motore LaTeX è già incluso.

**Requisiti:** Windows 10 o 11 a 64 bit. Circa 400 MB di spazio su disco.

Durante l'installazione puoi scegliere di aprire PDF e file `.tex` con Folio e di creare il collegamento sul desktop.

### Mac

1. Scarica `Folio-X.Y.Z-mac-arm64.dmg` per un Mac con Apple Silicon (M1 o successivi, da fine 2020) oppure `Folio-X.Y.Z-mac-x86_64.dmg` per un Mac Intel (menu Apple › Informazioni su questo Mac › *Chip* o *Processore*).
2. Apri il `.dmg` e trascina **Folio** su **Applicazioni**.
3. La prima volta macOS dice che non può verificare lo sviluppatore (Folio non è autenticato da Apple): fai **Fine**, poi apri **Impostazioni di Sistema › Privacy e sicurezza**, scorri in basso e fai **Apri comunque** accanto a Folio. Su macOS 14 o precedenti basta tasto destro su Folio › **Apri**. Si fa una volta sola: gli aggiornamenti si installano da soli.

**Requisiti:** macOS 11 Big Sur o successivi. Per aprire sempre PDF, `.tex`, `.md` e `.txt` con Folio: tasto destro su un file › **Ottieni informazioni** › *Apri con* › Folio › **Modifica tutto…**.

## Aggiornamenti

Folio controlla da solo, una volta al giorno, se c'è una versione nuova. Quando c'è ti mostra le novità e la installa con un clic: si chiude per pochi secondi e si riapre aggiornato, con impostazioni, firme e documenti intatti. Puoi controllare quando vuoi dal menu (**Aggiornamenti…**) o spegnere il controllo automatico.

## Cosa fa Folio

**Lettura**
- Pagina singola o due pagine affiancate, scorrimento continuo o una pagina alla volta, modalità lettura (F11)
- Colori di lettura notte, seppia e alto contrasto (le foto restano a colori)
- Due documenti, o due punti dello stesso documento, affiancati
- Ricerca, segnalibri, indice, indietro/avanti dopo un collegamento
- Riapre i documenti che avevi aperto, ognuno alla pagina dove eri

**Annotare e firmare**
- Evidenzia, sottolinea, barra, note, caselle di testo, penna, forme, frecce, timbri, immagini
- La tua firma (disegnata, scritta o da un'immagine) messa con un clic
- Pannello dei commenti per rivedere tutte le note del documento

**Moduli**
- Compila qualsiasi modulo, anche quelli senza campi: Folio trova dove scrivere
- Inserisce i tuoi dati (nome, indirizzo, codice fiscale…) dal tuo profilo
- Svuota o appiattisci un modulo quando hai finito

**Modifica**
- Modifica testo e immagini già presenti nel PDF, trova e sostituisci
- Intestazione e piè di pagina, numeri di pagina, filigrana
- Oscuramento definitivo (anche di tutte le volte che compare una parola)

**Pagine e file**
- Organizza le pagine: riordina, ruota, elimina, inserisci, estrai
- Unisci file, dividi un PDF (per intervalli, ogni N pagine, per capitoli, per dimensione, a mano)
- Ritaglia i margini (anche in automatico, togliendo il bianco, pure sulle scansioni)
- Esporta le pagine come immagini; converti PDF ⇄ Word (da Word a PDF serve Microsoft Word o LibreOffice installato)
- Comprimi un PDF (tre livelli, con il peso prima e dopo)
- Proteggi con password, con eventuali limiti a stampa, copia e modifiche
- Rendi ricercabili le scansioni (OCR del sistema: quello di Windows o Vision di macOS, sul tuo computer)
- Confronta due PDF: parole aggiunte, tolte e cambiate evidenziate fianco a fianco

**LaTeX**
- Apri la cartella di un progetto, scrivi con un editor di codice (colori, completamento, frammenti pronti), compila con un tasto
- Il PDF si aggiorna accanto al codice; con un clic passi dal sorgente al punto del PDF e viceversa (SyncTeX)
- Problemi della compilazione elencati con la riga a cui si riferiscono
- Motore incluso (Tectonic): la prima compilazione di un documento scarica, una volta sola, i pacchetti LaTeX che usa

**Testo e Markdown**
- Apri e scrivi file `.txt` e `.md` in una scheda: codifica e a capo restano quelli del file
- Anteprima del Markdown accanto al testo (tabelle, liste di cose da fare, immagini, formule) ed esportazione in PDF con un clic

**Il resto**
- Interfaccia in italiano o in inglese; temi chiaro e scuro con colori personalizzabili
- Modifiche non salvate recuperate se Folio o il PC si chiudono all'improvviso; una copia di sicurezza di ogni file che sovrascrivi

## I tuoi dati

- Impostazioni, firme e profilo: `%APPDATA%\Folio` (Mac: `~/Library/Application Support/Folio`). Copie di sicurezza dei file sovrascritti: `%LOCALAPPDATA%\Folio\backup` (Mac: `…/Folio/local/backup`).
- Folio si collega a internet solo per controllare gli aggiornamenti (GitHub) e, per LaTeX, per scaricare i pacchetti mancanti.
- Si disinstalla da **Impostazioni di Windows › App**: puoi scegliere se tenere i tuoi dati.

## Problemi?

Se qualcosa non va, apri dal menu **Registro errori…**, copialo e mandalo a chi ti ha dato Folio.
