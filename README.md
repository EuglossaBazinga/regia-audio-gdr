# Regia audio GDR per Discord

Specifiche di progetto · nome provvisorio · prima piattaforma: Windows

## Obiettivo

Sostituire il trucco delle finestre di Opera con un’app desktop per il master. Il master controlla musica, effetti e immagini da una finestra privata; su Discord condivide soltanto la scena destinata ai giocatori. Nessun bot Discord, account in-app o server richiesto per la prima versione.

## 1. Due finestre

- **Regia (privata):** ricerca, inventario, coda, hotbar e controlli audio. Mostra traccia corrente, tempo, play/pausa, salta, volumi Musica/SFX e uno **Stop tutto**.
- **Scena (da condividere):** immagine scelta dal master, in una finestra autonoma e ingrandibile. Nessun nome di file, coda, pannello o finestra di dialogo in vista. Condividere solo questa finestra in Discord Go Live, non lo schermo intero.
- **Prova preliminare:** generare nella finestra Scena due suoni di prova distinti (musica ed effetto), pilotati dalla Regia. Da un secondo client Discord verificare che si vedano solo le immagini previste, si sentano entrambi i suoni e l’audio continui mentre la Regia ha il focus. Non dare per scontato che l’audio emesso dalla finestra Regia venga catturato condividendo Scena. Se il primo test non riesce, risolvere la cattura prima di costruire il catalogo.

## 2. Importazione e scheda

1. **Aggiungi contenuto** → scegli **Musica** oppure **Effetto sonoro**.
2. Scegli la sorgente: **file locale** (MP3, WAV, OGG da testare) oppure **link YouTube**.
3. Imposta nome, cartella, tag multipli e copertina facoltativa (PNG/JPG/WebP). In assenza di immagine mostra una tessera con icona Play.
4. Per file locali: **Inizio** e **Fine** in secondi o mm:ss, con anteprima. I valori iniziali sono 0 e fine file. Valida 0 ≤ inizio < fine ≤ durata. Salva i punti di riproduzione senza modificare il file. I tagli interni multipli sono una funzione successiva.
5. Il flusso YouTube salva il link e può memorizzare l’intervallo desiderato. Apri il video su YouTube; un eventuale player ufficiale visibile potrà provare i punti di inizio e fine. Quel player non garantisce il taglio al fotogramma, la continuità del mix, la disponibilità offline o l’assenza di annunci. Un link indisponibile o non incorporabile deve restare riconoscibile e apribile su YouTube quando possibile.

### Confine tra link e audio realmente mixabile

L’API ufficiale di YouTube non è un’API di download audio: le policy vietano scaricare o conservare copie senza previa approvazione scritta di YouTube, separare l’audio dal video e usare un player nascosto. **Link in libreria ≠ traccia nel mixer.** Tenere i link YouTube come riferimenti è compatibile con una Scena puramente estetica. Una futura modalità video con player visibile è distinta: non è una sorgente audio per Scena, coda o hotbar di esecuzione. Per una traccia con cue, fade e mix, importare un file ottenuto separatamente che si è autorizzati a usare e condividere. Non includere un downloader. Spotify resta fuori: non considerarlo una futura sorgente di mix, dato che le sue policy vietano la sovrapposizione e la fusione dei contenuti.

## 3. Inventario a sinistra

- Griglia di tessere con copertina o icona Play, nome sotto e indicatore Musica/Effetto.
- Barra di ricerca per nome e tag, filtri per tipo e cartella. Cartelle come in Esplora file, con sottocartelle; una traccia appartiene a una cartella ma può avere più tag.
- Tasto destro sulla tessera per modificare la scheda, aggiungere alla coda (solo musica locale) o aggiungere alla hotbar (musica/SFX locali). Le stesse azioni sono disponibili tramite trascinamento. Un link YouTube è distinguibile dai file riproducibili.
- Una risorsa mancante si segnala e si può ricollegare senza perdere i metadati.

## 4. Coda in alto a destra

- Riproduzione dalla prima traccia all’ultima. Riordino, rimozione, salto e indicatore della traccia in corso. Con **Loop coda**, dall’ultima si torna alla prima; senza loop ci si ferma.
- Tra due tracce compare un piccolo blocco **Transizione**. Default proposto: **crossfade di 3 s**. Negli ultimi 3 s di A, B parte e sale di volume nei suoi primi 3 s, mentre A scende, in sovrapposizione. Sono secondi del segmento selezionato, non necessariamente del file intero.
- Modalità: nessuna, fade in uscita, oppure crossfade. In crossfade, dissolvenze in uscita e in entrata sono modificabili separatamente; l’ingresso parte all’inizio della dissolvenza in uscita. Limitare i tempi alla durata dei segmenti. In loop mostrare anche la transizione ultima → prima.

## 5. Hotbar in basso a destra

- Griglia di slot per la sessione. Trascina per inserire, riordinare o rimuovere; rimuovere uno slot non cancella la risorsa dalla libreria.
- **Effetto:** un clic lo lancia subito sopra la musica, senza interrompere la coda. Più effetti possono sovrapporsi.
- **Musica:** comportamento proposto per la prima versione: parte subito e mette la coda in pausa. Un comando **Riprendi coda** torna alla posizione lasciata. Una sola musica attiva normalmente; due solo durante un crossfade.
- **Stop tutto** ferma musica ed effetti immediatamente. Salvare la disposizione della hotbar; in seguito poter salvare più configurazioni con nome e scorciatoie da tastiera.

## 6. Dati e ripartenza

Salvare localmente le schede, le cartelle, i tag, i percorsi dei file, i punti inizio/fine, le immagini, l’ordine della coda, le transizioni, il loop, la hotbar e l’ultima scena. Al riavvio tutto viene ripristinato senza avviare automaticamente l’audio. Le risorse restano fuori da GitHub: nel repository vanno specifica e codice, non librerie musicali, chiavi o dati di sessione.

## 7. Stack consigliato

- **TypeScript + Electron**: una sola lingua per interfaccia e logica; due finestre desktop separate con BrowserWindow. La Regia invia comandi alla Scena via processo principale; la Scena tiene il mixer. Esporre solo comandi limitati tra le finestre, non accesso diretto al filesystem a contenuti web.
- **React + Vite**: interfaccia a griglia, coda e hotbar. Partire con drag-and-drop essenziale; nessun framework UI aggiuntivo obbligatorio.
- **Web Audio API**: due canali musica per i crossfade, un canale SFX con un suono per ogni trigger e controlli di volume. Tenere in memoria gli effetti brevi; riprodurre le tracce lunghe da file senza caricare l’intera libreria in RAM.
- **JSON locale versionato** per la prima versione; scrittura atomica, SQLite solo se emerge un’esigenza reale. **GitHub** conserva il progetto e le revisioni. Nessun backend per l’MVP.

## 8. Ordine di lavoro e criteri di collaudo

- [ ] **Prototipo Discord:** due finestre, immagine fissa e due suoni di prova. Da un secondo client verificare anche che l’audio prosegua mentre si usa la Regia. È il test che decide l’architettura.
- [ ] **MVP:** importazione di file e salvataggio dei link YouTube come riferimenti; anteprima dell’intervallo, griglia, copertina, tag, cartelle, ricerca, coda, loop, hotbar, volumi e persistenza.
- [ ] **Completamento prima release:** blocchi di transizione, crossfade predefinito e modificabile; prova con due tracce e un effetto udibile durante la transizione, prova loop ultima → prima e prova Stop tutto.
- [ ] **Dopo:** tagli interni non distruttivi, preset di sessione e scorciatoie. Valutare il player YouTube ufficiale visibile separatamente, senza promettere parità con i file locali.

## Riferimenti

- [Discord Go Live e condivisione schermo](https://support.discord.com/hc/it/articles/360040816151-Go-Live-e-Condivisione-Schermo)
- [YouTube API: norme per gli sviluppatori](https://developers.google.com/youtube/terms/developer-policies)
- [YouTube IFrame Player API](https://developers.google.com/youtube/iframe_api_reference?hl=it)
- [Spotify Developer Policy](https://developer.spotify.com/policy)
- [Electron: BrowserWindow](https://www.electronjs.org/docs/latest/api/browser-window)
- [Web Audio API](https://www.w3.org/TR/webaudio/)
