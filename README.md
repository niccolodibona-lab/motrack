# MOTRACK Web App – prototipo iPhone

MOTRACK è una Web App/PWA personale, in italiano, con tema scuro e accento arancione.

## Funzioni presenti
- Garage: auto, moto, scooter e furgoni.
- Scheda veicolo: marca, modello, anno, targa, VIN, chilometri, motorizzazione e foto.
- Storico interventi: categoria, descrizione, data, chilometri, costo EUR, officina e note.
- Riepilogo spese per veicolo e totale garage.
- Backup JSON esportabile e importabile.
- Pulsante “Salva backup su iCloud Drive”: su iPhone apre il pannello Condividi, da cui scegliere “Salva su File” e quindi iCloud Drive.
- Manifest e service worker per installazione PWA e shell offline.

## Importante: come funziona iCloud in questa versione
Questa versione NON si collega direttamente a CloudKit e NON sincronizza automaticamente i dati. I dati attivi restano nel browser sul dispositivo. Il backup su iCloud Drive è manuale:
1. Apri MOTRACK su iPhone.
2. Vai in Account e tocca “Salva backup su iCloud Drive”.
3. Nel pannello Condividi scegli “Salva su File”.
4. Seleziona iCloud Drive e una cartella, poi salva.
5. Per recuperare i dati, vai in Account > “Importa backup JSON” e seleziona il backup dall'app File/iCloud Drive.

I backup sono copie complete: quando importi, i dati attualmente presenti nel browser vengono sostituiti. Conserva più copie e non cancellare l'unico backup.

## Installazione su iPhone
1. Pubblicare il contenuto della cartella su un hosting statico HTTPS.
2. Aprire l'indirizzo HTTPS in Safari su iPhone.
3. Toccare Condividi > Aggiungi alla schermata Home.

## Limiti e passo futuro
- Per sincronizzazione automatica privata tramite iCloud/CloudKit serve una vera app iOS nativa e un account Apple Developer per distribuirla; lo sviluppo e la compilazione iOS richiedono strumenti Apple su Mac o un servizio di build adeguato.
- I documenti PDF/fatture e le scadenze non sono ancora implementati.
- Questa versione non offre autenticazione: la riservatezza dipende anche dal blocco del dispositivo e dall'account iCloud/Apple.
