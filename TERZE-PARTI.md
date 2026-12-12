# Componenti di terze parti nell'app IPTV per Windows

L'app IPTV per Windows è distribuita con licenza **GNU GPL v3** (file `LICENSE`).
Il codice sorgente di ogni versione è allegato alla sua release come `IPTV-sorgenti.zip`
su https://github.com/andrea-ap/iptv-download/releases.

L'installer contiene anche questi programmi e librerie, ciascuno con la propria licenza,
che resta valida così com'è (la licenza dell'app non la cambia):

| Componente | Uso nell'app | Licenza | Codice sorgente |
|---|---|---|---|
| VLC / libVLC 3.0.21 (VideoLAN) | riproduzione video | libVLC: LGPL 2.1 o successiva; plugin: LGPL/GPL | https://download.videolan.org/pub/videolan/vlc/3.0.21/ |
| vlcj 4.12.1 e vlcj-natives (Caprica Software) | collegamento tra l'app e libVLC | GPL v3 | https://github.com/caprica/vlcj |
| JNA (Java Native Access) | usato da vlcj per chiamare libVLC | Apache 2.0 o LGPL 2.1 (a scelta) | https://github.com/java-native-access/jna |
| MPC-BE (versione indicata in `versione.json` della release) | lettore esterno incluso | GPL v3 | https://github.com/Aleksoid1978/MPC-BE |
| Java Runtime (Eclipse Temurin 17, OpenJDK) | ambiente di esecuzione | GPL v2 con Classpath Exception | https://github.com/adoptium/jdk17u |
| Kotlin, kotlinx.coroutines (JetBrains) | linguaggio e librerie | Apache 2.0 | https://github.com/JetBrains/kotlin |
| Compose Multiplatform, Skiko (JetBrains) e librerie AndroidX incluse | interfaccia grafica | Apache 2.0 | https://github.com/JetBrains/compose-multiplatform |

I testi completi delle licenze GPL e LGPL sono su https://www.gnu.org/licenses/,
la licenza Apache 2.0 su https://www.apache.org/licenses/LICENSE-2.0.
