# IPTV per Windows: download

Qui ci sono gli installer dell'app IPTV per Windows, un lettore di playlist IPTV (M3U).

- **Prima installazione:** apri l'ultima [release](../../releases/latest), scarica `IPTV-installer.msi` e aprilo.
  In alternativa `IPTV-portatile.zip` funziona senza installazione.
- **Aggiornamenti:** l'app, all'avvio, controlla qui se c'è una versione nuova e propone di installarla.
  Playlist, preferiti e impostazioni restano.

Ogni release contiene `versione.json` con la versione dell'app, la versione di MPC-BE inclusa
e l'impronta SHA-256 dell'installer, che l'app controlla prima di installarlo.
Le release vengono pubblicate in automatico dalla compilazione dell'app (a ogni modifica e,
il lunedì, quando esce una nuova versione stabile di [MPC-BE](https://github.com/Aleksoid1978/MPC-BE)).

## Come si usa

### Aggiungere una playlist
- **File > Aggiungi playlist da indirizzo…** (o il pulsante **+** in alto a sinistra): incolla l'indirizzo
  della playlist M3U, per esempio `https://raw.githubusercontent.com/Free-TV/IPTV/master/playlist.m3u8`.
- **File > Apri file M3U…** per una playlist salvata sul computer.
- **File > Importa backup dal telefono…** per portare playlist e preferiti dall'app Android.

### Guardare i canali
- A sinistra c'è l'elenco dei canali: **clic** su un canale per aprirlo.
- Sopra l'elenco scegli il gruppo: **Tutti i gruppi**, **★ Preferiti**, **🕘 Recenti** o un gruppo della playlist,
  e cerca un canale per nome.
- La **stella** accanto al canale lo aggiunge ai preferiti.
- Comandi utili: **Pag giù / Pag su** canale successivo/precedente, **F11** o **doppio clic sul video** schermo intero,
  **Esc** esce dallo schermo intero. Nel menu **Riproduzione** ci sono anche Pausa, Ferma e Riapri il canale.
- **Guida TV**: sotto il nome del canale compare il programma in onda; in basso "Ora" e "Dopo".
  Si accende e si spegne da **Riproduzione > Guida TV**.

### Guida TV completa
- Si apre con **Ctrl+G**, da **Riproduzione > Guida TV completa…** o con un clic su "Ora / Dopo" in basso.
- A sinistra i canali che hanno la guida (con **Tutti** o **★ Preferiti** e la ricerca per nome),
  a destra i programmi di **Oggi** o **Domani**. Il programma in onda è evidenziato con "In onda ora".
- **Guarda** fa partire il canale scelto. **Esc** chiude la guida.
- La guida va accesa (Riproduzione > Guida TV) e copre i canali dei paesi dei tuoi preferiti.

### Finestra mini sempre in primo piano
- Si apre con **Ctrl+M**, con il pulsante accanto a "schermo intero" nella barra in basso
  o da **Riproduzione > Finestra mini sempre in primo piano**.
- Resta solo il video, piccolo, in basso a destra, sopra a tutte le altre finestre:
  puoi continuare a guardare mentre usi altri programmi.
- **Pag giù / Pag su** cambiano canale anche in mini.
- Per tornare alla finestra normale: **doppio clic sul video**, **Esc** o di nuovo **Ctrl+M**.

### Scorciatoie da tastiera
| Tasto | Cosa fa |
|---|---|
| Pag giù / Pag su | canale successivo / precedente |
| F11 o doppio clic sul video | schermo intero |
| Ctrl+M | finestra mini sempre in primo piano |
| Ctrl+G | guida TV completa |
| Ctrl+E | apre il canale nel lettore esterno MPC-BE |
| Esc | esce da schermo intero, finestra mini o guida |

## Novità
- **1.0.39:** dopo **Ferma** (o dopo aver aperto un canale in MPC-BE) basta premere **Spazio** o il tasto ▶ per far ripartire il canale; se il canale è uno di quelli "sempre in MPC-BE", si riapre MPC-BE. Il tasto mostra ▶ anche quando il canale è fermo, finito o in errore. Con l'app aperta a lungo (es. finestra mini) gli aggiornamenti si controllano anche ogni 12 ore. I canali con spazi nell'indirizzo non vengono più scartati.
- **1.0.37:** la lettura delle playlist è più precisa: le opzioni `#EXTVLCOPT` (User-Agent, Referer) e `#EXTGRP` (gruppo) scritte prima della riga `#EXTINF` ora valgono per il canale, così alcuni canali che prima non si aprivano o finivano senza gruppo funzionano.
- **1.0.34:** correzioni: l'app non si chiude più con i canali presenti due volte nella playlist (es. Free-TV); all'avvio un canale "sempre in MPC-BE" resta solo selezionato invece di aprire MPC-BE da solo; i canali lenti a partire non vengono più riaperti mentre caricano; la scritta "Il canale non si apre" sparisce se il canale riparte; il file di registro non cresce più senza limite; con l'app aperta per giorni la guida TV si ricarica a ogni nuovo giorno.
- **1.0.31:** finestra mini sempre in primo piano (Ctrl+M).
- **1.0.28:** guida TV completa con i programmi di oggi e domani (Ctrl+G).
- **1.0.25:** la voce di menu "Guida TV (prova)" diventa "Guida TV".
- **1.0.23:** licenza GPL v3, codice sorgente allegato a ogni release.
- **1.0.21:** aggiornamento automatico dall'app e MPC-BE stabile sempre aggiornato.

## Lettore esterno MPC-BE (incluso)

L'app ha due lettori:
- il **lettore interno** (VLC), che usa di solito, dentro la finestra dell'app;
- il **lettore esterno MPC-BE**, già incluso nell'installer: non serve installare nulla.

> **Nota:** alcuni canali, per esempio quelli **Mediaset**, non si aprono nel lettore interno.
> Si aprono invece con il lettore esterno MPC-BE.

### Aprire un canale in MPC-BE
- Apri il canale e premi **Ctrl+E**, oppure **Riproduzione > Apri nel lettore esterno (Ctrl+E)**,
  oppure il pulsante con la freccia ↗ nella barra in basso.
- Se un canale non si apre, in basso compare il pulsante **Apri in MPC-BE**.

### Far aprire un canale sempre in MPC-BE
- **Clic destro** sul canale nell'elenco > **Apri sempre nel lettore esterno**.
  Accanto al canale compare l'icona ↗ e da quel momento con un clic si apre direttamente in MPC-BE.
- In alternativa, quando un canale non si apre, premi **Sempre** accanto ad "Apri in MPC-BE".
- Per tornare al lettore interno: clic destro sul canale > **Apri nell'app**.
- All'avvio dell'app, se l'ultimo canale guardato si apre sempre in MPC-BE, resta solo selezionato:
  MPC-BE parte quando fai clic sul canale.

### Se MPC-BE non è quello usato
Se in passato hai scelto un altro programma con **Riproduzione > Scegli il lettore esterno…**, per tornare
a MPC-BE scegli **Riproduzione > Usa MPC-BE incluso nell'app**.

Se MPC-BE mostra un avviso su "MPC Video Renderer" o il video tarda a comparire: in MPC-BE apri
**Opzioni > Video** e come renderer scegli **EVR-CP**.

## Altre cose utili
- **File > Controlla aggiornamenti**: cerca subito una versione nuova (l'app lo fa comunque a ogni avvio).
  Nello stesso menu c'è la versione installata.
- **File > Esporta backup…**: salva playlist e preferiti in un file.
- **File > Apri la cartella dei dati**: la cartella `%APPDATA%\IPTV` con playlist, impostazioni e registro (`iptv.log`).

## Canali e contenuti

L'app **non contiene canali** e non ospita né trasmette contenuti: è solo un lettore.
Le liste dei canali (playlist M3U) le aggiunge chi usa l'app. Per esempio la lista
[Free-TV](https://github.com/Free-TV/IPTV) raccoglie canali gratuiti, trasmessi in chiaro
e pubblicati da fonti esterne; ogni canale e ogni contenuto appartiene ai rispettivi titolari.

Chi usa l'app è responsabile delle liste che apre e del rispetto delle condizioni dei
servizi che guarda. L'app è fornita così com'è, senza garanzie.

## Licenza

L'app IPTV per Windows è software libero con licenza **GNU GPL v3** (file [`LICENSE`](LICENSE)).
Il codice sorgente di ogni versione è allegato alla sua release come `IPTV-sorgenti.zip`.

L'installer include anche componenti di terze parti (VLC, vlcj, MPC-BE, Java Runtime, …)
che mantengono le proprie licenze: vedi [`TERZE-PARTI.md`](TERZE-PARTI.md).
