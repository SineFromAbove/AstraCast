![AstraCast — Dal web al grande schermo](screenshots/banner.png)

# AstraCast per Android

Apri un video nel browser integrato o scegli un file dal telefono e trasmettilo a una TV compatibile sulla stessa rete Wi-Fi.

**[Scarica AstraCast 0.1.0 per Android](https://github.com/SineFromAbove/AstraCast/releases/download/v0.1.0/AstraCast-0.1.0.apk)** · [Tutte le versioni](https://github.com/SineFromAbove/AstraCast/releases) · [Segnala un problema](https://github.com/SineFromAbove/AstraCast/issues)

Gratuita • Android 8.0 o successivo • Interfaccia in italiano • Versione preliminare

## Installazione

1. Apri il link di download sul telefono e scegli il file APK.
2. Apri il file. Se Android lo richiede, consenti al browser o al gestore file di installare questa app. Puoi revocare il permesso subito dopo.
3. Tocca **Installa** e apri AstraCast.

Se usi una versione di sviluppo con firma diversa, Android bloccherà l’aggiornamento. Esporta prima i dati che vuoi conservare. Disinstallare l’app cancella i dati locali.

## Primo video sulla TV

1. Collega telefono e TV alla stessa rete Wi-Fi.
2. Tocca l’icona Cast in alto a destra. Scegli un dispositivo Google Cast oppure **Cerca TV DLNA / UPnP** e seleziona la tua TV.
3. Apri una pagina e avvia il video. Tocca il triangolo accanto alla barra degli indirizzi e seleziona il video suggerito. Per cambiare flusso apri **Altre sorgenti video**.
4. Per un video già sul dispositivo, scegli **File del telefono** dalla Home. Per caricare una playlist M3U, apri **IPTV**.

Durante la trasmissione tramite il telefono, lascia AstraCast aperta. Su alcune TV devi accettare la richiesta di connessione. Usa una rete fidata, perché le comunicazioni DLNA possono avvenire in chiaro.

<p align="center">
  <img src="screenshots/day.jpg" width="38%" alt="Home di giorno">
  <img src="screenshots/night.jpg" width="38%" alt="Home di notte">
</p>

## Compatibilità

La compatibilità dipende dal sito, dal formato e dal ricevitore. Alcuni flussi HLS cifrati o con audio separato non sono supportati. Le dirette possono non consentire il salto temporale. Google Cast non è ancora stato verificato su un ricevitore fisico. L’app non include canali, abbonamenti o cataloghi video.

## Verifica e assistenza

Ogni release include l’impronta SHA-256 dell’APK. Su Windows confrontala con il risultato di `Get-FileHash .\AstraCast-0.1.0.apk -Algorithm SHA256`.

Impronta SHA-256 del certificato di firma

`d9b269533de7c7d0c60288474a6639f19caf9b975c1b6d8489f92c2e40821fc9`

[Informativa sulla privacy](PRIVACY.txt). Nelle segnalazioni pubbliche indica versione Android, modello del ricevitore, protocollo e messaggio d’errore. Oscura indirizzi privati, credenziali e link temporanei.

Questo repository distribuisce i pacchetti compilati e la documentazione. Il codice sorgente resta privato. [Attribuzioni delle icone](NOTICE.txt) · [Licenza delle icone Material](LICENSE-Material.txt).
