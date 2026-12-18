# Informativa sulla privacy — SkannOne

**Ultimo aggiornamento:** 18 dicembre 2026  
**Titolare:** Kadam  
**Contatto:** [ing.kadam@gmail.com](mailto:ing.kadam@gmail.com)  
**Package Android:** `com.skann1.app`

Testo pubblicato per Google Play. Pagina HTML: [https://ilsommokadam.github.io/SkannOne-Privacy/](https://ilsommokadam.github.io/SkannOne-Privacy/)

---

**Short summary (English).** SkannOne scans local networks you choose. Scan results stay on the device. There are no ads and no analytics SDK. On startup the app may send, over HTTPS, a random installation ID, package name, app version, device model, OS version and language. An email is sent only if it was inserted at build time. Deletion requests: ing.kadam@gmail.com. The Italian text is the full notice.

## 1. Cos’è SkannOne

SkannOne è un’applicazione Android per la scansione e la diagnosi di reti locali (LAN), destinata a tecnici e manutenzione industriale. Funziona sul telefono o tablet e sulla rete a cui il dispositivo è collegato. Va usata solo su reti per le quali si ha l’autorizzazione.

## 2. Dati trattati

### 2.1 Dati di rete, solo sul dispositivo

Durante l’uso l’app può rilevare e salvare sul dispositivo:

- indirizzi IP e nomi host della rete locale
- indirizzi MAC e, se riconosciuto, il produttore della scheda di rete (ricerca su una tabella inclusa nell’app, senza invio del MAC a un servizio esterno)
- porte TCP e risposte dei servizi interrogati
- esito di prove su protocolli industriali (per esempio Modbus, S7, OPC UA, EtherNet/IP, MQTT)
- impostazioni di scansione scelte da chi usa l’app

Questi risultati non vengono caricati sul registry dello sviluppatore e non servono a creare un profilo pubblicitario.

### 2.2 Registry di installazione

All’avvio, se il registry è configurato nella build, l’app contatta in HTTPS un database dello sviluppatore ospitato da Supabase. Servono a riconoscere l’installazione e a sapere se l’app è ancora in uso. I campi inviati sono:

- un identificativo casuale creato dall’app (UUID), diverso dall’ID pubblicitario di Google e salvato finché non si cancellano i dati o non si disinstalla
- nome del pacchetto, versione dell’app e codice versione
- modello del dispositivo, versione di Android e lingua
- all’apertura e alla chiusura, l’avvio o la fine di una sessione (UUID, nome app, versione)
- un indirizzo email solo se è stato inserito dallo sviluppatore al momento della compilazione. L’app non ha una schermata di login e non chiede l’email a chi la usa

La connessione HTTPS può rendere visibile al fornitore dell’hosting l’indirizzo IP di rete del dispositivo, come log tecnico della richiesta. L’app non invia i risultati della scansione.

### 2.3 Google Play

Se l’app è installata da Google Play, Google può trattare dati di installazione, aggiornamento e diagnostica secondo la propria informativa. Lo sviluppatore di SkannOne non riceve in automatico quei dati: nell’app non ci sono SDK di analytics, pubblicità o crash reporting di terze parti.

### 2.4 Aggiornamenti

Sulla versione distribuita da Google Play gli aggiornamenti arrivano dallo store. Le build di sviluppo o installate al di fuori di Play possono controllare una cartella pubblica per un file di versione e, se l’utente lo avvia, scaricare l’APK. In quel passaggio non sono inviati i risultati di scansione né l’UUID di installazione.

### 2.5 Export

Se si esporta un report o una configurazione, il file resta sotto il controllo di chi lo ha creato (memoria del dispositivo o app di condivisione scelta dall’utente).

### 2.6 Dati che l’app non raccoglie

SkannOne non usa il GPS, non legge la rubrica, le foto o i messaggi, non mostra annunci e non raccoglie l’identificativo pubblicitario.

## 3. Perché i dati sono trattati

- eseguire la scansione e il discovery richiesti
- mostrare lo storico e le impostazioni nell’app
- permettere l’export e la configurazione della rete locale
- mostrare, se l’utente lo consente, la notifica di avanzamento di una scansione in corso
- contare le installazioni e le sessioni, per gestire il software in modo affidabile

Per le persone nello Spazio economico europeo la base è l’esecuzione del servizio richiesto e il legittimo interesse a far funzionare e mantenere l’app. Non c’è un uso per pubblicità o profilazione commerciale.

## 4. Con chi sono condivisi

I dati non sono venduti e non sono ceduti a inserzionisti. Possono trattarli:

- **Supabase, Inc.**, che ospita il registry di installazione
- **Google** (Google Play), per distribuzione, firma e diagnostica dello store
- per le sole build fuori da Play, il servizio che ospita la cartella pubblica degli aggiornamenti, limitatamente al controllo e al download dell’APK

Supabase e Google possono trattare dati anche fuori dallo Spazio economico europeo, secondo le loro condizioni e le garanzie previste dal Regolamento (UE) 2016/679.

## 5. Per quanto tempo

Risultati e impostazioni restano sul dispositivo finché non si cancellano i dati dell’app o non la si disinstalla. Il registry conserva UUID, dati tecnici del dispositivo e sessioni finché il titolare non li cancella, anche su richiesta all’indirizzo indicato sotto.

## 6. Sicurezza

Il registry è raggiunto solo in HTTPS. I risultati di scansione restano nella memoria dell’app. La sicurezza della rete analizzata resta responsabilità di chi usa SkannOne e della propria organizzazione.

## 7. Diritti

Si può chiedere accesso, rettifica, cancellazione, limitazione, opposizione e portabilità dei dati personali trattati dal titolare, scrivendo a [ing.kadam@gmail.com](mailto:ing.kadam@gmail.com). Si può anche proporre reclamo al Garante per la protezione dei dati personali ([www.garanteprivacy.it](https://www.garanteprivacy.it)).

I soli dati salvati sul telefono si eliminano cancellando i dati dell’app o disinstallandola.

## 8. Minori

SkannOne non è destinata a minori di 16 anni.

## 9. Modifiche

Questa informativa può essere aggiornata. La data in cima è quella della versione corrente. La pagina pubblicata all’indirizzo indicato sopra è il testo di riferimento.

## 10. Contatti

**Titolare del trattamento:** Kadam, sviluppatore di SkannOne  
**Email:** [ing.kadam@gmail.com](mailto:ing.kadam@gmail.com)
