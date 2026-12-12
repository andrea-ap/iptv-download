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
