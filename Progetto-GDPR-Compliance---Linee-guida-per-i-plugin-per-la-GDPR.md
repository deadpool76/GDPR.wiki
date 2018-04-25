L'intenzione è di aggiungere questo contenuto alle linee guida per lo sviluppo di plugin di WordPress.org, come un nuovo capitolo, con titolo provvisorio: "Privacy".
Iniziamo con uno schema e poi possiamo dividere il contenuto in fase di sviluppo. Scegliete una sezione o una sottosezione per ognuno di voi - basta mettere il proprio nome dopo di esso
Linee guida per i Plugin

•	Perché la privacy è importante / privacy by design HB
•	Definizioni / linee guida HB
•	dati personali - Esempi di cosa sono i dati personali, cosa probabilmente non lo è, e cosa c'è in un'area grigia HB
•	“GDPR”
•	Guida al trattamento dei dati personali:
Problemi riguardanti i Plugin

•	Che cosa dicono le attuali linee guida sui plug-in sulla privacy e cosa non dicono HB / Mika
•	Plugin "Compliance" - HB / Mika

Perché la privacy è importante

Guida per la gestione dei dati personali
Prepararsi a sviluppare per la privacy

1.	Per gli autori di plugin esistenti i cui plugin raccolgono, archiviano o aggregano dati personali, è necessario seguire la guida per la gestione dei dati personali. Se il plugin raccoglie una notevole quantità di dati personali, passa i dati a un servizio esterno o riceve dati da un servizio esterno, è necessario eseguire una Privacy Impact Assessment (PIA).
a.	Esaminare tutti i dati raccolti dagli utenti (inclusi browser o altri dati raccolti automaticamente)
b.	Esaminare il database e cercare i dati personali presenti.
c.	Esamina i dati inviati a qualsiasi fornitore di terze parti (API, ecc.)
2.	Per lo sviluppo di plugin nuovi o già attivi, è necessario attenersi ai principi di Privacy by Design (PbD), poiché è possibile aggiungere nuove funzionalità al plugin che può raccogliere dati personali, seguire la Guida per le indicazioni sul trattamento dei dati e aggiornare in modo appropriato l’informativa sulla privacy del plugin.
a.	La privacy dovrebbe essere l'impostazione predefinita nel plugin
b.	Tutta la raccolta di dati personali deve avere il consenso attivo di opt-in
c.	La raccolta, conservazione e condivisione di dati personali facilitati dal plugin devono essere descritti nell'informativa sulla privacy del plugin.
d.	L'utente finale deve essere in grado di controllare i propri dati personali (come descritto nella sezione sul controllo dei dati) tramite impostazioni, opzioni o dashboard in qualsiasi momento
3. Se il tuo plugin è nuovo o esistente, devono essere aggiornate le informazioni sulla privacy del plugin nel file readme. Devono essere fornite tutte le informazioni richieste dal tool per l’informativa sulla privacy che consentiranno agli utenti di pubblicare una informativa sulla privacy accurata e conforme alle leggi sulle attività di raccolta dei dati del sito.

Identificazione dei dati personali
1.	Identificare quali dati personali vengono raccolti e archiviati
2.	Definire lo scopo per cui i dati personali vengono raccolti
3.	Definire il consenso o la base legale per quella raccolta di dati personali
4.	Confermare che i dati personali vengono raccolti o elaborati solo per uno scopo specifico

Archiviazione, conservazione e sicurezza
o	Dove è memorizzato? (DB, file, cookie, terze parti)
	sono memorizzati in forma criptata?
o	Gestione del consenso:
	Quando viene raccolto il consenso? (prima o dopo che i dati personali sono stati raccolti?)
	Dove è registrato? (come cercare questa informazione?)
	Come è confermato? (È opt-out predefinito o opt-in predefinito?)
o	Terze parti e quali dati personali sono condivisi con loro
	Scopo della memorizzazione dei dati con terze parti
	Confermare solo i dati necessari che sono condivisi. (minimizzazione)
	Vengono trasmessi a terze parti in forma criptata?
o	Per quanto tempo verranno archiviati i dati personali? (Sessione, XX giorni, a tempo indeterminato)
	Conferma che i dati personali vengono memorizzati solo per il tempo necessario.
o	Dettaglio dei processi per il controllo dei dati personali.
	Come può essere fatta una copia dei dati personali di un singolo utente? (Portabilità)
	Come può essere eseguita una richiesta di rimozione o anonimizzazione dei dati personali dell'utente?

o	Aggiornare l’informativa sulla privacy del plugin utilizzando la guida sopra, tutte le domande e i dettagli sopra indicati devono essere inclusi nell'informativa sulla privacy.

•	Frequently Asked Questions
o	le domande vanno qui
•	Documentare tutto
o	Proporre forse almeno una sezione in readme.txt?
o	Cose che dovresti probabilmente evitare di rivendicare sul tuo plugin ("rende il tuo sito pienamente compatibile con Blah Blah")
(Vedi https://www.wpgdprc.com/what-is-gdpr/  - "conformità automatica")
(Ho fatto una pull request)
https://github.com/WordPress/wporg-plugin-guidelines/pull/61)

Problemi relativi ai plugin
Che cosa dicono le attuali linee guida sui plugin sulla privacy e cosa non dicono

In un momento di crescente attenzione pubblica sulla privacy e sui problemi di protezione dei dati, l'ecosistema di WordPress detiene una massiccia posizione di influenza. Le azioni che adottiamo per fornire un migliore standard per la privacy per coloro che installano i plugin che creiamo , a loro volta, creeranno un web più sicuro per gli utenti finali.

Per soddisfare i requisiti dei regolamentatori europei attenti alla privacy e di un pubblico maggiormente attento, ogni sviluppatore di plugin il cui lavoro raccoglie, conserva o trasmette dati personali dovrà rivedere i loro problemi di raccolta, conservazione e flusso di dati prima del GDPR. (In un mondo ideale questo dovrebbe essere sfruttato con il lavoro che dovrà essere fatto in ogni caso per Gutenberg.)

 
Prima di sapere dove dobbiamo andare, per prima cosa dobbiamo vedere dove siamo: che cosa sono attualmente tenuti a conoscere gli sviluppatori di plugin che e cosa devono fare in merito alla privacy degli utenti? Questo aspetto deriva dalla prospettiva di ciò che gli sviluppatori europei avranno bisogno e da ciò che i regolamentatori europei per la protezione dei dati si aspettano di vedere.

 
Le attuali linee guida per i plugin (https://developer.wordpress.org/plugins/wordpress-org/detailed-plugin-guidelines/) trattano la privacy in due aree.

 
La prima, sezione 7, afferma
 
7. I plugin non possono tracciare gli utenti senza il loro consenso.
 
Nell'interesse di proteggere la privacy degli utenti, i plugin non possono contattare server esterni senza il consenso esplicito e autorizzato. Questo è comunemente fatto tramite un metodo 'opt in', che richiede la registrazione con un servizio o una casella di controllo all'interno delle impostazioni del plugin. La documentazione su come vengono raccolti e utilizzati i dati degli utenti dovrebbe essere inclusa nel readme del plugin, preferibilmente con una informativa sulla privacy chiaramente stabilita.
Alcuni esempi di tracciamento vietato includono:
•	Raccolta automatizzata di dati utente senza conferma esplicita da parte dell'utente.
•	Utenti intenzionalmente fuorvianti nella trasmissione delle informazioni come requisito per l'utilizzo del plugin stesso.
•	Offloading assets (incluse immagini e script) non correlate a un servizio.
•	Uso non documentato (o scarsamente documentato) di dati esterni (come blocklist).
•	Meccanismi pubblicitari di terze parti che tracciano l'utilizzo e / o le visualizzazioni.
Una eccezione sono i Software as a Service, come Twitter, un plugin di Amazon CDN o Akismet. Installando, attivando, registrando e configurando plug-in che utilizzano tali servizi, viene concesso il consenso per questi sistemi.  
Dal punto di vista giuridico europeo, questo confonde molti aspetti della privacy e della protezione dei dati, senza benefici per nessuno. Non c'è molta chiarezza o distinzione tra:
 
•	Raccolta dati utente
o	Nessuna definizione di cosa sono i dati dell'utente
o	Nessuna definizione di raccolta
o	Il chiarimento sulla raccolta dei dati dell'utente e sulla conservazione "dovrebbe" essere incluso nel readme del plugin
o	Ma non è necessario che un plugin abbia una informativa sulla privacy
•	Telemetria utente
o	Telemetria essenziale per la sicurezza e gli aggiornamenti della versione
o	Telemetria che non soddisfa questa definizione
o	Notifica e opt-in per telemetria
•	Contattare i server esterni per scopi non di telemetria
o	Servizi SAAS (che sono chiari)
o	Cloud storage
o	Ecc....
o	Plugin che raccolgono telemetria eccessiva per definizione di draft ePD
•	Tracciamento vietato
o	Raccolta, profilazione o monitoraggio di background senza consenso attivo, opt-in
o	Modello UX non chiaro
o	Offloading assets (di nuovo, un problema di consenso)
o	Dati esterni non documentati (un problema di raccolta dati utente)
o	Meccanismi di pubblicità di terze parti (sia un consenso che un problema di raccolta dei dati dell'utente)
 
Non solo c'è una mancanza di distinzione tra le aree, ma c'è una mancanza di una serie di regole da seguire per ciò che è e non è accettabile. Raccolta, conservazione, utilizzo dei dati non sono definiti; la telemetria non è adeguatamente indirizzata; esempi di tracciamento vietato non sono collegati ad esempi positivi di utilizzo accettabile; e non sono richieste le informative sulla privacy.
 
Questa informazione riguarda solo i plugin nel repository, non i plugin premium (quelli "too big to fail") che operano al di fuori di esso. Questo è uno strano scenario in cui sono presenti anche i casi limite.

La seconda area delle linee guida per i plugin che si occupano di privacy - o dovrebbe - è la sezione 9, nella quale si afferma che
 
Gli sviluppatori e i loro plugin non devono fare nulla di illegale, disonesto o moralmente offensivo.
 
Significa che lo sviluppatore non deve fare qualcosa di illegale, o lo sviluppatore non deve fare qualcosa che possa far sì che il sito dell'utente finale stia violando le leggi del proprio paese o quelle dei propri utenti?
 
Ogni contratto di progetto che un web designer firmerà con un cliente includerà una clausola che richiede che il prodotto finale sia "legale" per la giurisdizione per cui è stato creato. Possiamo facilmente immaginare uno scenario in cui l'incapacità di un plugin di dichiarare, chiarire e garantire il consenso di opt-in per la raccolta e l'elaborazione dei dati rende nullo un intero contratto. Possiamo ugualmente immaginare i regolatori della protezione dei dati, che sono stati disponibili con il progetto WordPress fino ad oggi per la violazione dei dati (https://ico.org.uk/action-weve-taken/enforcement/the-carphone-warehouse-ltd/ ) , decidando di approfondire le cause dell'uso inappropriato dei dati e di giungere alle linee guida del plugin.

Gli esempi forniti di attività "illegali" nella sezione 9 sono in gran parte comportamentali. Sono lì per una ragione, e sono necessari. Ma ancora una volta, dal punto di vista giuridico europeo, è un'omissione clamorosa scuotere le dita agli sviluppatori per "non fare nulla di illegale" pur non riuscendo a supportarli per soddisfare i loro obblighi legali verso coloro che installano e usano i loro plugin.
 
Le domande, quindi, sono:
1.	Abbiamo bisogno di rivedere e modificare le linee guida del plugin?
2.	Se è così, come possiamo iniziare quel dialogo con la comunità, con quali persone particolari, in quali forum?
3.	Quali definizioni, chiarimenti e nuovi requisiti (come le informative sulla privacy dei plugin) saranno ritenute necessarie?
4.	Abbiamo bisogno di una revisione dei plugin combinati con Gutenberg?
5.	Come gestiamo le obiezioni e i rifiuti all'interno dell'ecosistema di sviluppo dei plugin?

La risposta di Mika
Whoof. Va bene .... 1. Penso che sia un po il tuo appello se le linee guida hanno bisogno di una rivisitazione. Direi che sembra sì.

2. Possiamo iniziare con un problema GDPR - https://github.com/WordPress/wporg-plugin-guidelines/issues - e quindi iniziare a fare pull request per cambiare le cose.

3. Sembra che tu sappia già che cosa deve essere definito, quindi dobbiamo solo trovare un posto sano per quelle definizioni, poiché temo che averle incluse nelle linee guida potrebbero renderle un enorme tl;dr per la maggior parte degli sviluppatori.

4. Può capitare di rivedere i plugin esistenti, ma per chi e in che modo? Non abbiamo la squadra o gli strumenti per farlo in scala.

5. Obiezioni / rifiuti di qualunque nuova linea guida non arrivano a ospitare i plugin qui. Coloro che obiettano mentre stiamo lavorando su nuove linee guida (che dovranno essere il più pubbliche possibile) dovranno accettare di non essere d'accordo e di lavorare con noi. Detto questo, vedo i seguenti ostacoli: * Base di riferimento ragionevolmente gestibile. Aspettarsi che i revisori dei plugin siano avvocati è una pessima idea. Qualunque siano le nuove linee guida, devono essere semplici e chiare per i revisori oppure si verificheranno errori. (vedi la nostra gestione dei marchi nel plugin slug - è circa il 90% ok ...).

* tl;dr. In relazione a quanto sopra, più le linee guida saranno complesse, MENO probabile che tutti capiscano e siano in grado di conformarsi.

* Estensione della portata. Dobbiamo preoccuparci se il SERVIZIO è conforme a GDPR? Direi di no.

* Applicazione. Cosa succede se qualcuno rimuove una notifica sulla privacy? Al momento, non abbiamo strumenti precisi per verificarlo. Sarà accettabile? In caso contrario, abbiamo un problema ENORME. La base per iniziare è questa: 1. Crea una nuova "questione" sul repository git per le linee guida per la conformità GDPR.

2. Definire il "minimo indispensabile" di ciò che dobbiamo cambiare (che credo sia definire meglio i termini, impostare aspettative ragionevoli per gli sviluppatori)

3. Scoprire come riesamineremo e applicheremo i plugin esistenti.

4. Una volta ottenuto ciò che riteniamo positivo, rendilo disponibile per coloro che leggono make/plugins per coinvolgere e commentare


https://docs.google.com/document/d/1-qtKsNLzs-D8nqYa_y0slMrUJA-ctQhoXwr17m8CPZY/edit# 
