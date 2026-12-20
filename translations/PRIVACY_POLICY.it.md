# Informativa sulla privacy

Versione 11 — in vigore dal 15 dicembre 2026

> Questo documento è stato scritto dallo sviluppatore prendendo come riferimento informative con licenza aperta. Non è stato esaminato da un avvocato.

> Questo documento è una traduzione del testo originale in inglese, fornita per aiutarti. Se questa traduzione è diversa dal testo inglese, vale il testo inglese.

## 1. In breve

ChoirNote non ha account e non raccoglie alcun profilo personale. I tuoi spartiti restano sul tuo dispositivo. Una foto, o una pagina di un PDF, lascia il tuo dispositivo solo per essere letta o controllata dal server di riconoscimento, che la elimina appena ha fornito la risposta. Per controllare se in una foto ci sono due brani mescolati, la foto viene inviata al server subito dopo che l'hai aggiunta. Le foto non vengono conservate. Il server di riconoscimento è gestito dallo sviluppatore. L'app mostra pubblicità fornita da Google, e per farlo Google raccoglie alcune informazioni dal tuo dispositivo (sezione 7). Se l'app incontra un errore, una breve segnalazione di errore, senza i tuoi spartiti o le tue foto, viene inviata allo sviluppatore tramite Google (sezione 5). Lo sviluppatore non usa strumenti di analisi propri e non vende i tuoi dati.

## 2. Chi è responsabile

ChoirNote è realizzato e gestito da una sola persona, uno sviluppatore privato, non da un'azienda. Lo sviluppatore è responsabile dei dati descritti qui.

Contatto: jay.lee.public@gmail.com

## 3. Che cosa viene salvato sul tuo dispositivo

- I brani ricavati dalle tue foto e le tue correzioni.
- Le foto originali, così puoi confrontarle mentre correggi.
- I brani della Biblioteca che hai copiato tra i tuoi spartiti e le modifiche che hai fatto.
- Un numero che l'app ha creato a caso e con cui il server conta le tue foto (vedi la sezione 5).
- Le tue impostazioni (lingua, colori, suono, raccolte, vibrazione al tocco, blocco della rotazione dello schermo).
- Le tue scelte per ogni brano, come il tempo.
- I file audio e video che scegli di salvare, nella cartella Download del tuo dispositivo.
- Il fatto di aver accettato le condizioni, con la data e la versione.

Questi dati restano nella memoria privata dell'app, tranne i file che salvi nella cartella Download. Lo sviluppatore non può vederne nessuno. L'app non li copia né allo sviluppatore né su un servizio cloud.

I file di backup vengono creati solo quando ne chiedi uno e vanno solo dove li invii tu. Un file di backup contiene i tuoi brani e le tue foto.

## 4. Che cosa viene inviato al server di riconoscimento, e perché

Quando aggiungi uno spartito, ogni foto, o ogni pagina di un PDF trasformata in immagine, viene inviata al server di riconoscimento tramite una connessione cifrata. Lo scopo è trasformarla per te in note e parole, e controllare se una foto contiene un secondo brano (vedi sotto). Le immagini grandi vengono prima ridotte. Un'immagine già piccola viene inviata così com'è, quindi i dettagli che il tuo telefono o la tua fotocamera hanno salvato nel file, come la data, il modello del dispositivo o, se la tua fotocamera lo registra, il luogo, vengono inviati insieme all'immagine; il server non li legge e non li conserva.

Per controllare se in una foto ci sono due brani mescolati, ogni foto viene inviata al server subito dopo che l'hai aggiunta (qualche secondo dopo), prima che tu chieda di leggerla, e anche se poi non lo chiedi. Il server cerca soltanto dove si trovano nella pagina i titoli dei brani, come il numero dell'inno e il titolo, risponde ed elimina subito la foto. Le foto non vengono conservate.

Per un PDF viene inviato anche il testo stampato sulle pagine, come il titolo, le parole e i nomi del compositore e dell'autore del testo, perché aiuta il server a leggere correttamente le parole.

A parte questo e il codice di accesso dell'app stessa, non viene inviato nulla: nessun nome, account o contatto. Il server:

- conserva la foto solo mentre la legge o la controlla, poi la elimina,
- restituisce all'app le note e le parole riconosciute,
- non conserva alcuna copia della foto né del risultato,
- non usa le tue foto per addestrare sistemi di intelligenza artificiale.

Le foto vengono lette solo da un programma; nessuno le guarda.

Una foto di uno spartito normalmente non contiene informazioni personali. Ti preghiamo di non inviare foto in cui compaiono persone, né pagine con appunti privati scritti a mano che non vorresti far uscire dal tuo dispositivo.

La Biblioteca è inclusa nell'app. Aprire, riprodurre, copiare o modificare i brani della Biblioteca non invia nulla al server.

Quando viene aperta, l'app legge anche un breve avviso pubblico su GitHub, un servizio di hosting di file. L'avviso elenca i brani della Biblioteca che sono stati ritirati e la versione più vecchia dell'app che si può ancora usare. Per leggerlo non viene inviato nulla su di te o sui tuoi brani; come per qualsiasi download, GitHub vede l'indirizzo IP della richiesta.

## 5. Dettagli tecnici delle richieste

Come per qualsiasi servizio internet, il server e la rete che si trova davanti a esso vedono i dettagli tecnici di ogni richiesta, come l'ora e l'indirizzo IP. Il server non li annota. Ricorda solo, per circa un'ora e nella sua memoria di lavoro, quante foto sono arrivate da un indirizzo, perché nessuno possa sovraccaricarlo. Le note che scrive per trovare i guasti non contengono alcun indirizzo né alcuna parte della tua foto. Con ogni foto l'app invia anche un numero che ha creato a caso sul tuo dispositivo. Il numero non dice nulla su di te o sul tuo dispositivo. Il server lo usa solo per contare separatamente le foto di ogni dispositivo, in modo che le persone che condividono la stessa connessione a internet non consumino la parte delle altre, e dimentica anche questo numero dopo circa un'ora.

La connessione raggiunge il server passando per Cloudflare, un'azienda di rete che protegge il server da attacchi e sovraccarichi. La connessione cifrata dal tuo dispositivo termina presso Cloudflare, che inoltra ogni richiesta, foto compresa, al server. I sistemi di Cloudflare trattano quindi la foto mentre è in viaggio e vedono i dettagli tecnici della richiesta. Cloudflare lo fa secondo la propria informativa sulla privacy: https://www.cloudflare.com/privacypolicy/

Queste informazioni servono solo a mantenere in funzione il servizio e a impedire gli abusi. Non vengono usate per identificarti, non vengono combinate con altri dati e non vengono vendute. Le aziende internet che trasportano la connessione possono conservare i propri registri secondo le proprie regole.

### Segnalazioni di errore

Se qualcosa non va nell'app, questa invia una breve segnalazione di errore allo sviluppatore tramite Firebase Crashlytics, un servizio di Google, perché il problema possa essere trovato e corretto. Una segnalazione indica che cosa è andato storto e in quale punto del codice dell'app stessa, la versione dell'app e la schermata che era aperta. Indica anche alcune cose sul dispositivo: il modello, la versione del sistema, la lingua, la memoria e lo spazio di archiviazione liberi, e da che parte era girato. Crashlytics assegna a ogni installazione dell'app un numero casuale, perché le segnalazioni dello stesso telefono possano essere contate insieme; questo numero non è il tuo nome né il tuo ID pubblicità.

Una segnalazione non contiene mai i tuoi spartiti, le tue foto, i titoli dei brani, le parole, i nomi dei file o le risposte del server. Il testo citato in un messaggio di errore viene tolto prima dell'invio.

Le segnalazioni vengono inviate solo dopo che hai accettato queste condizioni. Puoi disattivarle in qualsiasi momento nelle impostazioni dell'app, alla voce Segnalazioni di errore; le segnalazioni non ancora inviate vengono allora eliminate. Google conserva le segnalazioni per 90 giorni e le tratta secondo la propria informativa sulla privacy: https://policies.google.com/privacy  Come Firebase tratta i dati: https://firebase.google.com/support/privacy

## 6. E-mail che invii

Se scrivi allo sviluppatore, per esempio per una domanda o una segnalazione sul diritto d'autore, lo sviluppatore riceve il tuo indirizzo e-mail e tutto ciò che scrivi. Queste informazioni vengono usate solo per risponderti e per gestire la tua richiesta. Le segnalazioni sul diritto d'autore vengono conservate finché possono servire a dimostrare che cosa è stato segnalato e che cosa è stato fatto. Gli altri messaggi vengono eliminati quando non servono più. Puoi chiedere che i tuoi messaggi vengano eliminati.

Il contenuto di una segnalazione sul diritto d'autore può essere trasmesso alla fonte del materiale, come spiega l'Informativa sul diritto d'autore. I tuoi dati di contatto vengono trasmessi solo se sei d'accordo.

## 7. Pubblicità

L'app mostra annunci forniti da Google AdMob, un servizio di Google. Un annuncio a schermo intero può comparire quando apri l'app e ogni tanto quando torni all'elenco dei tuoi spartiti, non mentre l'app legge uno spartito e non nella schermata in cui leggi e riproduci uno spartito. Quando vuoi più pagine gratis, puoi scegliere di guardare un annuncio fino alla fine: in cambio l'app legge gratis altre pagine per te e alcuni annunci non compaiono per alcune ore. L'app conta, solo sul tuo dispositivo, quante pagine ha letto per te oggi, quante ne leggerà gratis e quando è stato mostrato l'ultimo annuncio; questi conteggi non vengono inviati da nessuna parte. I tuoi spartiti, le tue foto e i titoli dei tuoi brani non vengono mai forniti a Google.

Per mostrare e contare gli annunci, e per prevenire le frodi, il software di Google all'interno dell'app può raccogliere:

- l'ID pubblicità del tuo dispositivo,
- il tuo indirizzo IP, dal quale si può ricavare una posizione approssimativa (paese o città),
- informazioni sul tuo dispositivo, come modello, versione del sistema, lingua e dimensioni dello schermo,
- quali annunci sono stati mostrati e se li hai toccati,
- informazioni tecniche sul funzionamento del software pubblicitario, compresi gli arresti anomali.

Google riceve queste informazioni direttamente; lo sviluppatore non le vede e riceve solo dei totali, come il numero di annunci mostrati e quanto hanno reso. Google le usa secondo la propria informativa sulla privacy: https://policies.google.com/privacy  Come Google usa le informazioni delle app che mostrano i suoi annunci: https://policies.google.com/technologies/partner-sites

Le tue scelte:

- Dove la legge lo richiede, l'app ti chiede la tua scelta prima di mostrare annunci, e puoi cambiarla in seguito nelle impostazioni dell'app.
- Nelle impostazioni del tuo dispositivo (Google, poi Annunci) puoi reimpostare o eliminare il tuo ID pubblicità. Senza di esso, gli annunci non si basano sui tuoi interessi.
- A seconda della tua scelta e della tua regione, gli annunci possono basarsi sui tuoi interessi o solo su elementi generali, come l'app che stai usando e la tua posizione approssimativa.

Alcune leggi chiamano "vendita" o "condivisione" il passaggio di dati a un servizio pubblicitario. Lo sviluppatore non riceve denaro per i tuoi dati in quanto tali, ma solo per gli annunci mostrati. Se la legge che ti riguarda ti dà il diritto di rifiutare questa condivisione, usa le scelte indicate sopra o scrivi allo sviluppatore.

## 8. Chi altro è coinvolto

- **Hosting e rete.** Il server di riconoscimento funziona sul computer dello sviluppatore stesso, non presso una società di hosting. Le aziende internet che lo collegano, tra cui Cloudflare, trasportano le richieste e vedono i dettagli tecnici descritti nella sezione 5.
- **E-mail.** L'indirizzo di contatto è un indirizzo Gmail, quindi i messaggi che invii sono gestiti da Google in quanto fornitore del servizio e-mail.
- **Store di app.** Lo store da cui hai installato l'app conserva i propri dati su installazioni e aggiornamenti secondo la propria informativa sulla privacy. Lo sviluppatore può vedere dei totali forniti dallo store, come il numero di installazioni e le segnalazioni di arresti anomali, ma non chi sei.
- **Autorità.** Le informazioni vengono fornite alle autorità solo quando la legge lo richiede. Lo sviluppatore possiede pochissimo che potrebbe essere fornito.

- **Pubblicità.** Google, come descritto nella sezione 7.
- **Segnalazioni di errore.** Google, tramite Firebase Crashlytics, come descritto nella sezione 5.
- **L'avviso.** GitHub, che ospita il breve avviso pubblico descritto nella sezione 4.

A parte questo, lo sviluppatore non vende, non affitta e non condivide dati con nessuno.

## 9. Dove si trova il server

Il server di riconoscimento può trovarsi in un paese diverso dal tuo. Puoi chiedere allo sviluppatore dove si trova attualmente.

ChoirNote è usato in tutto il mondo. Quando aggiungi uno spartito, la tua foto viaggia fino al server per essere controllata e letta, e ogni volta lì viene eliminata subito dopo. Il paese in cui si trova il server può avere norme sulla protezione dei dati diverse dalle tue. Poiché la foto non viene conservata e non viene creato alcun profilo personale, lo sviluppatore ritiene che il rischio sia basso. Se non vuoi che una foto lasci il tuo paese, non aggiungere spartiti tramite foto; la Biblioteca e i brani già presenti sul tuo dispositivo funzionano senza il server.

## 10. Che cosa non viene raccolto

L'app non ti chiede il nome, l'indirizzo e-mail, i contatti o la posizione. Lo sviluppatore non usa strumenti di analisi propri. L'unico software esterno che raccoglie informazioni è il software pubblicitario descritto nella sezione 7 e le segnalazioni di errore descritte nella sezione 5.

## 11. Autorizzazioni e funzioni del dispositivo

- **Fotocamera e foto:** l'app usa la fotocamera o il selettore di immagini del tuo dispositivo. Riceve solo le immagini di uno spartito che scegli tu.
- **Rete:** per raggiungere il server di riconoscimento, leggere l'avviso e caricare gli annunci.
- **ID pubblicità:** usato dal software pubblicitario, come spiega la sezione 7.
- **Vibrazione:** per la breve vibrazione al tocco. Puoi disattivarla nelle impostazioni. Non viene raccolto alcun dato.
- **Continuare a funzionare in background:** perché la lettura delle tue foto non si interrompa quando esci dalla schermata. Non viene raccolto alcun dato.
- **Blocco della rotazione dello schermo:** impedisce allo schermo di girare mentre ti eserciti. Non viene raccolto alcun dato.

## 12. File che condividi

I file dei brani, i file audio, i video e i file di backup escono dall'app solo quando li esporti o li condividi, tramite la funzione di condivisione del tuo dispositivo, verso la destinazione che scegli. Ciò che succede loro lì dipende da quel servizio e dalla persona che li riceve. Un file di brano che condividi contiene solo le note e le parole; le tue foto non vengono inserite. Un file di backup contiene i tuoi brani e le tue foto.

## 13. Per quanto tempo vengono conservati i dati

- **Sul tuo dispositivo:** finché non elimini il brano, non cancelli i dati dell'app o non disinstalli l'app. I file nella cartella Download e i file di backup restano finché non li elimini tu.
- **Foto sul server:** solo per il momento in cui vengono lette o controllate.
- **Dettagli tecnici di una richiesta:** circa un'ora, solo nella memoria di lavoro; vedi la sezione 5.
- **E-mail:** vedi la sezione 6.
- **Segnalazioni di errore:** conservate da Google per 90 giorni; vedi la sezione 5.
- **Informazioni pubblicitarie:** conservate da Google secondo le proprie regole; vedi la sezione 7.

## 14. Sicurezza

- Le foto viaggiano tramite una connessione cifrata fino a Cloudflare, che le inoltra al server (sezione 5).
- Il server non conserva foto né risultati, quindi non esiste un archivio di spartiti degli utenti che possa trapelare.
- I dati sul tuo dispositivo si trovano nella memoria privata dell'app, protetti dal tuo dispositivo. Usa un blocco schermo per proteggerli.
- I file di backup e i file esportati non vengono cifrati dall'app. Conservali in un luogo sicuro.

Nessun sistema è perfettamente sicuro. Se lo sviluppatore viene a conoscenza di un problema che riguarda i dati degli utenti, lo risolverà e informerà gli utenti in modo adeguato, per esempio nell'app o nella pagina del codice sorgente.

## 15. Le tue scelte e i tuoi diritti

La maggior parte dei tuoi dati è nelle tue mani:

- **Vedere e modificare:** i tuoi brani, le tue foto e le tue impostazioni sono nell'app, dove puoi vederli e modificarli.
- **Portarli con te:** crea un file di backup o condividi un file di brano.
- **Eliminare:** elimina un brano nell'app, oppure disinstalla l'app per rimuovere tutto ciò che vi è salvato.

Per il poco che lo sviluppatore può possedere (le e-mail che hai inviato e le segnalazioni di errore), puoi chiedere allo sviluppatore quanto segue. Per le informazioni conservate da Google a fini pubblicitari, usa le scelte della sezione 7 o gli strumenti di Google stesso.

- quali informazioni possiede su di te,
- una copia di queste informazioni,
- di correggerle,
- di eliminarle,
- di interromperne o limitarne l'uso.

Scrivi a jay.lee.public@gmail.com. Lo sviluppatore risponde il prima possibile, di solito entro pochi giorni e in ogni caso entro un mese. Il server non conserva alcuna traccia delle richieste, quindi normalmente non c'è nulla sul tuo uso dell'app che lo sviluppatore possa consultare.

Esercitare questi diritti non costa nulla, e non sarai trattato in modo diverso per averli esercitati. A seconda di dove vivi, potresti anche avere il diritto di presentare un reclamo all'autorità locale per la protezione dei dati.

## 16. Bambini

L'app è pensata per gli adulti e non è rivolta ai bambini. La pubblicità è limitata a contenuti adatti a tutti. Lo sviluppatore non chiede dati personali a nessuno. I bambini dovrebbero usare l'app con il consenso di un genitore o di un tutore, come indicano i Termini di utilizzo. Se ritieni che un bambino abbia inviato informazioni personali allo sviluppatore via e-mail, scrivi allo sviluppatore e verranno eliminate.

## 17. Modifiche

Questa informativa può essere aggiornata. Il numero di versione e la data indicati in alto mostrano quale versione si applica. Se verranno aggiunti strumenti di analisi, account, backup online, un server che conserva dati o un altro servizio pubblicitario, questa informativa sarà aggiornata prima del rilascio di quelle versioni, e l'app chiederà di nuovo il tuo consenso quando la modifica è importante.

## 18. Contatti

Domande, richieste e reclami sulla privacy: jay.lee.public@gmail.com

Adattato in parte dalle informative open source di Basecamp (https://github.com/basecamp/policies) / CC BY 4.0
