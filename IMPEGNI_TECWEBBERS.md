# TecWebbers — prossimi impegni

Questo file descrive il lavoro di ciascuno dalla prima issue fino alla consegna. Le quattro issue iniziali sono già sulla board; i task successivi sono una proposta da rivedere insieme e pubblicare man mano. Le caselle indicano attività da verificare, senza attestare avanzamenti non controllati.

## Suddivisione in issue

Il piano comprende **16 issue di sviluppo: 4 per persona**, incluse le quattro iniziali già aperte. A queste si aggiungono **6 issue finali condivise**, quindi **22 issue previste da questo piano**. La #1 sul core già completata da Alberto si conta a parte: considerando anche quella, il percorso complessivo comprende 23 issue e Alberto ha già svolto un contributo aggiuntivo.

Le sigle qui sotto servono soltanto per organizzare il file; i numeri delle future issue saranno assegnati da GitHub alla creazione. Ogni sezione dettagliata corrisponde a una issue, con la propria descrizione e i criteri di completamento. Le singole caselle rimangono sottoattività.

| Persona | Prima issue, già aperta | Tre issue successive da aprire |
| --- | --- | --- |
| Alberto | #2 — Preparare il layout comune | A2 — Home pubblica; A3 — Pagina «Il progetto»; A4 — Completare account e struttura comune |
| Simone | #3 — Mostrare le escursioni nel catalogo | S2 — Ricerca e filtro per difficoltà; S3 — Scheda dell’escursione; S4 — Integrare scheda e area personale |
| Luca | #4 — Preparare la pagina dei preferiti | L2 — Salvare e rimuovere i preferiti; L3 — Leggere e scrivere recensioni; L4 — Gestire le proprie recensioni e completare «I miei sentieri» |
| Symon | #5 — Inserire un’escursione dall’area amministratore | Y2 — Elenco amministrativo e modifica; Y3 — Cancellare le escursioni; Y4 — Moderare le recensioni |

Prima di sviluppare le altre pagine, concordare insieme utenti destinatari, elenco delle pagine, menu, permessi e impostazione grafica di base. Annotare queste decisioni per la relazione e aggiornarle quando cambiano: la progettazione precede la stesura finale del documento. Questo accordo accompagna le prime issue e non richiede un’altra issue separata.

## Primi task sulla board

| Persona | Task |
| --- | --- |
| Alberto | [#2 — Preparare il layout comune del sito](https://github.com/TecWebbers/TecWebbers/issues/2) |
| Simone | [#3 — Mostrare le escursioni nel catalogo](https://github.com/TecWebbers/TecWebbers/issues/3) |
| Luca | [#4 — Preparare la pagina dei preferiti](https://github.com/TecWebbers/TecWebbers/issues/4) |
| Symon | [#5 — Inserire un’escursione dall’area amministratore](https://github.com/TecWebbers/TecWebbers/issues/5) |

Simone aggiunge la tabella `hikes`, già descritta nelle issue #3 e #5. Luca vi collega i preferiti e Symon prepara le query di inserimento. Coordinare le modifiche a `database.php`, agli schemi e al setup, mantenendo SQLite e MariaDB coerenti. La struttura dei dati permette di iniziare a lavorare in parallelo; il catalogo completo non è un prerequisito per scrivere i moduli di Luca e Symon.

## Alberto

### Prima issue — #2, preparare il layout comune

Partire da login e registrazione già presenti e dare agli altri una base riutilizzabile. Comprende intestazione, menu, footer e CSS iniziale per testi, link, pulsanti, campi e messaggi di errore.

- [ ] Usare gli stessi componenti condivisi nelle pagine, senza duplicarne il markup.
- [ ] Applicare il CSS di base a login e registrazione, verificando che continuino a funzionare.
- [ ] Rendere visibile il focus e mantenere campi ed etichette utilizzabili da tastiera.
- [ ] Verificare che il layout sia leggibile anche su uno schermo piccolo.

**Risultato:** gli altri possono costruire le proprie pagine usando una struttura e degli stili comuni. I contenuti della home e della pagina «Il progetto» appartengono ai task successivi.

### Issue successiva A2 — home pubblica

**Assegnatario: Alberto.** Usare il layout della #2; gli eventuali contenuti letti dal database richiedono lo schema della #3.

- [ ] Consentire di aprire la home senza login e presentare brevemente lo scopo del portale.
- [ ] Inserire collegamenti chiari al catalogo e alla ricerca; se si mostrano escursioni in evidenza, leggerle dal database insieme a Simone.
- [ ] Mostrare i collegamenti appropriati a ospite, utente e amministratore.

**Finito quando:** un visitatore arriva dalla home al catalogo senza autenticarsi e trova facilmente come accedere o registrarsi.

### Issue successiva A3 — pagina «Il progetto»

**Assegnatario: Alberto.** Può procedere dopo il layout della #2, senza attendere le funzioni delle altre aree.

- [ ] Spiegare a chi si rivolge il sito e cosa permette di fare, con testi semplici e coerenti con le funzioni realizzate.
- [ ] Collegare la pagina al menu comune e verificarne titoli e leggibilità.

**Finito quando:** la pagina ha contenuti definitivi, è raggiungibile e usa lo stesso layout del sito.

### Issue successiva A4 — completare account e struttura comune

**Assegnatario: Alberto.** I controlli sugli account possono iniziare subito; la verifica completa del menu e degli stili si chiude dopo l’integrazione delle pagine.

- [ ] Provare registrazione valida, campi errati, username/email già usati, login errato, logout e accesso alle pagine riservate.
- [ ] Verificare sessione, cambio di identificativo al login, token CSRF e gestione degli errori, correggendo ciò che manca.
- [ ] Integrare il menu con tutte le pagine realizzate e indicare la pagina corrente.
- [ ] Completare gli elementi comuni per accessibilità e navigazione, come lingua, titoli di pagina e collegamento per saltare al contenuto.
- [ ] Preparare lo stile di stampa comune e rifinire il CSS condiviso dopo l’integrazione delle altre pagine.

**Finito quando:** i flussi di account funzionano nei casi previsti e tutte le pagine usano componenti comuni coerenti. Ogni compagno resta responsabile del contenuto e del CSS specifico delle proprie pagine.

Il core, l’autenticazione e la struttura già realizzati contano nella sua quota di lavoro.

## Simone

### Prima issue — #3, mostrare le escursioni nel catalogo

Aggiungere `hikes` negli schemi SQLite e MariaDB, aggiornare il setup con alcuni itinerari dimostrativi e mostrare l’elenco pubblico delle escursioni.

- [ ] Rispettare campi, vincoli e unità di misura descritti nella issue.
- [ ] Preparare le query di lettura in `database.php`.
- [ ] Mostrare nome, località, difficoltà, distanza, durata e dislivello, proteggendo i testi con `e()`.
- [ ] Gestire il catalogo vuoto e verificare la leggibilità su schermi piccoli.
- [ ] Concordare con Symon un’immagine dimostrativa effettivamente disponibile e il relativo testo alternativo.

**Risultato:** il catalogo legge dati reali dal database ed è consultabile senza login. Ricerca, filtri e scheda dettagliata vengono dopo.

### Issue successiva S2 — ricerca e filtro per difficoltà

**Assegnatario: Simone.** Parte dal catalogo e dalle query della #3.

- [ ] Aggiungere ricerca per nome/località e filtro con le difficoltà previste, utilizzabili anche insieme.
- [ ] Usare parametri GET per poter riaprire o condividere la ricerca; conservare i valori nel modulo e permettere di azzerarli.
- [ ] Controllare i parametri sul server e usare query preparate per i valori esterni.
- [ ] Gestire nessun risultato e rendere chiari etichette e messaggi.

**Finito quando:** ricerca singola, filtro singolo e combinazione restituiscono i risultati attesi; una ricerca vuota torna all’elenco completo e gli input non validi sono gestiti.

### Issue successiva S3 — scheda dell’escursione

**Assegnatario: Simone.** Richiede i dati della #3; può essere sviluppata anche prima della ricerca S2. Concordare con Luca come collegare i suoi moduli alla scheda.

- [ ] Collegare ogni voce del catalogo alla relativa scheda usando l’identificativo dell’escursione.
- [ ] Mostrare nome, località, foto con testo alternativo, descrizione, difficoltà, distanza, durata e dislivello con le unità comprensibili.
- [ ] Gestire identificativi mancanti, non validi o inesistenti con una pagina di errore utile.
- [ ] Preparare lo spazio per i preferiti e per le recensioni, concordando con Luca come integrarli.

**Finito quando:** ogni escursione ha una scheda pubblica coerente con i dati del catalogo e l’utente può tornare facilmente all’elenco.

### Issue successiva S4 — integrare scheda e area personale

**Assegnatario: Simone, con Luca per i suoi moduli.** Chiude l’integrazione di S3 con preferiti L2 e recensioni L3–L4. Le funzioni personali restano nelle issue di Luca; qui si controlla che siano raggiungibili e funzionino correttamente dentro la scheda.

- [ ] Integrare con Luca i comandi dei preferiti e la visualizzazione delle recensioni nella scheda.
- [ ] Per gli ospiti mostrare un invito ad accedere quando serve un account per un’azione.
- [ ] Verificare i collegamenti da preferiti e recensioni personali verso la scheda.

**Finito quando:** catalogo, scheda e area personale funzionano come un unico percorso. Simone segue la pagina di dettaglio; Luca segue dati, permessi e operazioni dei preferiti e delle recensioni.

## Luca

### Prima issue — #4, preparare la pagina dei preferiti

Creare `favorites`, collegata a `users` e `hikes`, con chiave composta per impedire duplicati e cancellazione dei collegamenti quando viene eliminato un utente o un’escursione. Aggiungere dati dimostrativi e mostrare i preferiti dell’utente collegato.

- [ ] Aggiornare entrambi gli schemi e attivare i vincoli delle chiavi esterne nella connessione SQLite.
- [ ] Inserire i preferiti dimostrativi nel setup dopo utenti ed escursioni.
- [ ] Richiedere il login e selezionare soltanto i preferiti dell’utente della sessione.
- [ ] Mostrare le informazioni essenziali e un messaggio quando la lista è vuota.
- [ ] Provare con due account che ciascuno veda soltanto i propri dati.

**Risultato:** l’area personale mostra i preferiti presenti nel database. I pulsanti per aggiungerli e rimuoverli vengono nel task successivo.

### Issue successiva L2 — salvare e rimuovere i preferiti

**Assegnatario: Luca.** Parte dalla #4; per inserire i comandi nella scheda si coordina con Simone su S3–S4.

- [ ] Aggiungere i comandi nella scheda insieme a Simone e la rimozione nell’area personale.
- [ ] Ricavare l’utente dalla sessione e controllare che l’escursione esista.
- [ ] Usare POST e CSRF, gestire un salvataggio già presente e mostrare conferme comprensibili.

**Finito quando:** un utente salva e rimuove un’escursione, ritrova il risultato anche dopo un nuovo accesso e non può agire sui preferiti altrui.

### Issue successiva L3 — leggere e scrivere recensioni

**Assegnatario: Luca.** Lo schema `hikes` della #3 basta per iniziare tabella e query; per completare il flusso pubblico serve la scheda S3.

- [ ] Aggiungere `reviews` e le relative query: autore, escursione, voto da 1 a 5, testo e data di aggiornamento; una recensione per utente ed escursione.
- [ ] Aggiornare SQLite, MariaDB e i dati dimostrativi; collegare le recensioni a utenti ed escursioni con chiavi esterne.
- [ ] Mostrare nella scheda le recensioni con autore, voto espresso anche come testo e data, gestendo la lista vuota.
- [ ] Consentire agli utenti collegati di inserire una recensione, controllando voto, testo e duplicati sul server.
- [ ] Conservare il testo inserito quando ci sono errori e collegare i messaggi ai campi.

**Finito quando:** gli ospiti leggono le recensioni e un utente collegato ne inserisce una valida, senza poter falsificare l’autore.

### Issue successiva L4 — gestire le proprie recensioni e completare «I miei sentieri»

**Assegnatario: Luca.** Completa le recensioni di L3 e l’area personale della #4, coordinando con Simone l’integrazione S4.

- [ ] Mostrare nell’area personale anche le recensioni scritte, con link alla scheda, modifica e cancellazione.
- [ ] Permettere la modifica del voto e del testo e chiedere conferma prima della cancellazione.
- [ ] Controllare sul server la proprietà della recensione in ogni operazione, anche con richieste inviate direttamente.
- [ ] Integrare i comandi nella scheda con Simone e verificare messaggi, liste vuote e aggiornamento dei dati.

**Finito quando:** un utente gestisce tutte le proprie recensioni e nessuna di un altro utente; gli aggiornamenti sono visibili sia nella scheda sia nell’area personale.

Il primo task è più piccolo degli altri; la gestione delle recensioni costituisce la parte principale del lavoro successivo.

## Symon

### Prima issue — #5, inserire un’escursione dall’area amministratore

Preparare il modulo di inserimento usando `hikes`, aggiunta da Simone. Il modulo raccoglie titolo, località, difficoltà, distanza, durata, dislivello e descrizione. All’inizio l’immagine è una sola, concordata con Simone; identificativo e data di aggiornamento sono generati automaticamente.

- [ ] Limitare sia l’apertura sia l’invio del modulo agli amministratori.
- [ ] Controllare dati obbligatori, tipi, lunghezze e valori consentiti anche sul server.
- [ ] Mostrare errori associati ai campi e conservare i dati già inseriti con escaping.
- [ ] Salvare tramite POST, CSRF e query preparata in `database.php`.
- [ ] Mostrare una conferma e verificare il nuovo itinerario nel catalogo quando disponibile.

**Risultato:** un amministratore inserisce un’escursione completa. Modifica, cancellazione, elenco amministrativo e scelta tra più immagini vengono dopo.

### Issue successiva Y2 — elenco amministrativo e modifica delle escursioni

**Assegnatario: Symon.** Riutilizza il modulo e i controlli della #5.

- [ ] Mostrare tutte le escursioni nell’area amministratore, con collegamenti a inserimento e modifica.
- [ ] Aprire il modulo di modifica con i valori esistenti e aggiornare l’escursione scelta.
- [ ] Riutilizzare i controlli del modulo di inserimento e aggiornare la data al salvataggio.
- [ ] Aggiungere una selezione tra le immagini presenti nel sito, con un elenco consentito sul server e testi alternativi coerenti.

**Finito quando:** l’amministratore trova e modifica un itinerario e le modifiche compaiono nel catalogo e nella scheda. Un utente normale non può eseguire le stesse operazioni.

### Issue successiva Y3 — cancellare le escursioni

**Assegnatario: Symon.** Aggiunge il comando all’elenco Y2. La prova della rimozione dei dati collegati si completa quando sono presenti preferiti #4 e recensioni L3.

- [ ] Mostrare una conferma che identifichi l’escursione e spieghi cosa verrà rimosso.
- [ ] Effettuare la cancellazione soltanto dopo POST, controllo amministratore e CSRF.
- [ ] Verificare insieme a Luca la rimozione dei preferiti e delle recensioni collegati, senza lasciare record orfani.
- [ ] Gestire anche un’escursione già eliminata o un identificativo non valido.

**Finito quando:** l’itinerario scompare dalle pagine pubbliche e personali, i dati collegati sono coerenti e annullare la conferma lascia tutto invariato.

### Issue successiva Y4 — moderare le recensioni

**Assegnatario: Symon.** Usa la tabella e i dati delle recensioni L3 di Luca, senza aggiungere un secondo schema per le recensioni.

- [ ] Mostrare nell’area amministratore le recensioni con autore ed escursione collegata, usando la tabella preparata da Luca.
- [ ] Permettere la rimozione di una recensione con conferma, controllo del ruolo e CSRF.
- [ ] Verificare che la recensione rimossa scompaia dalla scheda e dall’area personale dell’autore.

**Finito quando:** un amministratore rimuove una recensione e un utente normale non può usare il comando amministrativo, nemmeno accedendo direttamente all’indirizzo.

## Lavoro di ciascuno

Ognuno segue HTML, PHP, query, CSS specifico e controlli degli input della propria area. Le operazioni che modificano dati devono controllare permessi e token CSRF; i valori esterni nelle query usano parametri e l’output viene protetto con escaping adatto al contesto.

Ogni parte va provata con dati validi e non validi, da tastiera e su schermo piccolo. Ognuno raccoglie problemi risolti e scelte utili per la propria parte della relazione. Prima di unire le modifiche, un compagno prova il flusso interessato.

## Chiusura del progetto

Questi task completano il lavoro individuale. I problemi trovati tornano a chi segue la parte interessata; la verifica finale non sostituisce i controlli durante lo sviluppo.

Ogni riga è una sola issue condivisa. I referenti proposti seguono la chiusura e raccolgono gli esiti; tutti svolgono i controlli e le correzioni della propria area. Le sei issue non vanno duplicate per ciascun componente.

| Sigla | Issue finale | Referenti proposti | Quando affrontarla |
| --- | --- | --- | --- |
| C1 | Integrare e provare tutti i percorsi | Simone, con tutti | Durante le integrazioni; chiusura dopo le funzioni delle quattro aree |
| C2 | Validazione e accessibilità | Alberto, con tutti | Controlli durante lo sviluppo; verifica finale dopo C1 |
| C3 | Completare contenuti e immagini | Luca, con tutti | Durante lo sviluppo; chiusura prima di relazione e pacchetto definitivi |
| C4 | Scrivere e controllare la relazione | Alberto e Luca; contributi di tutti | Note e progettazione da subito; versione finale dopo gli esiti dei test e l’installazione |
| C5 | Installare e provare sul server | Simone e Symon; collaudo di tutti | Verificare accessi e ambiente in anticipo; collaudo completo dopo l’integrazione |
| C6 | Preparare il pacchetto e consegnare | Symon, con verifica di tutti | Dopo la chiusura di C1–C5 |

### Issue finale C1 — integrare e provare tutti i percorsi

- [ ] Unire i lavori e verificare menu, collegamenti, immagini e messaggi tra le pagine.
- [ ] Provare come ospite home, catalogo, ricerca, scheda e recensioni; come utente registrazione, accesso, preferiti e recensioni personali; come amministratore tutte le operazioni di gestione.
- [ ] Provare input errati, identificativi inesistenti, accessi senza permessi, CSRF mancante e tentativi di modificare dati altrui.
- [ ] Verificare che gli aggiornamenti e le cancellazioni siano coerenti nelle pagine delle diverse aree.

**Finito quando:** i percorsi funzionano dall’inizio alla fine, compresi gli errori previsti, e i problemi trovati sono stati corretti e riprovati da un compagno.

### Issue finale C2 — validazione e accessibilità

- [ ] Validare l’HTML generato nelle diverse condizioni, compresi errori dei moduli e pagine riservate; controllare la sintassi XML richiesta dal materiale del corso.
- [ ] Validare CSS comune e specifico e correggere gli errori.
- [ ] Provare tastiera, ordine e visibilità del focus, titoli, etichette, messaggi di errore e testi alternativi.
- [ ] Verificare contrasto, schermi piccoli, zoom e stampa, correggendo tagli e sovrapposizioni.
- [ ] Eseguire una prova reale con lettore di schermo sui percorsi principali e registrare gli esiti senza confonderli con i controlli automatici.
- [ ] Controllare titoli di pagina e descrizioni pertinenti, navigazione e link non funzionanti.

**Finito quando:** i controlli concordati hanno un esito documentato, gli errori trovati sono corretti e gli eventuali limiti residui sono espliciti.

### Issue finale C3 — completare contenuti e immagini

- [ ] Sostituire testi provvisori e dati incompleti con contenuti coerenti, comprensibili e sufficienti a provare il sito.
- [ ] Uniformare nomi delle pagine, difficoltà, unità di misura e messaggi.
- [ ] Verificare che le immagini siano disponibili, utilizzabili e accompagnate dai crediti quando necessari; evitare istruzioni escursionistiche presentate come verificate se non lo sono.

**Finito quando:** il sito non contiene segnaposto involontari, immagini mancanti o informazioni contraddittorie.

### Issue finale C4 — scrivere e controllare la relazione

- [ ] Ciascuno descrive la propria parte: funzioni, scelte, controlli e prove effettivamente svolte.
- [ ] Raccogliere analisi degli utenti, organizzazione dei contenuti, progettazione, struttura del database, realizzazione e risultati dei test nel formato richiesto dal corso.
- [ ] Inserire dati del gruppo, contributi, URL e credenziali richieste, una volta definiti.
- [ ] Confrontare la relazione con il sito definitivo: nomi, funzioni, schermate, schema e risultati devono corrispondere.
- [ ] Esportare il documento finale e controllarne impaginazione, indice e leggibilità.

**Finito quando:** ogni componente ha verificato il proprio contributo e il documento descrive il lavoro realmente consegnato, senza dati da completare.

### Issue finale C5 — installare e provare sul server

- [ ] Verificare accessi, versioni e configurazione dell’ambiente di consegna e preparare le istruzioni di installazione.
- [ ] Provare la creazione del database MariaDB da zero e preparare un dump con dati dimostrativi e account richiesti.
- [ ] Caricare il sito, configurare la connessione senza pubblicare credenziali personali e controllare percorsi, permessi, sessioni e immagini.
- [ ] Ripetere nell’ambiente finale i percorsi principali di ciascuna area, comprese scritture, modifiche e cancellazioni.

**Finito quando:** il sito funziona all’URL da consegnare e il database si può ricreare seguendo le istruzioni.

### Issue finale C6 — preparare il pacchetto e consegnare

- [ ] Confrontare il lavoro con il regolamento e l’avviso di consegna applicabili, verificando anche destinazioni, formato e scadenza.
- [ ] Preparare sorgenti, risorse, dump, istruzioni e relazione richiesti; escludere file temporanei, database di prove locali, log e credenziali personali.
- [ ] Estrarre il pacchetto in una cartella pulita e verificare che contenga tutto il necessario per l’installazione.
- [ ] Controllare URL, account dimostrativi e corrispondenza tra pacchetto, sito online e relazione.
- [ ] Concordare chi effettua l’invio finale e verificare che il caricamento sia riuscito.

**Finito quando:** il materiale richiesto è stato inviato e il gruppo ha verificato l’esito della consegna. Preparare lo ZIP, da solo, non chiude questo task.

## Come distribuire il lavoro rimasto

Rivedere la distribuzione dopo i primi quattro task e prima della chiusura. Considerare il lavoro già svolto, le difficoltà incontrate e ciò che resta: il numero di task da solo non misura il carico.

Alberto ha già contribuito con il core; Luca ha una prima issue più piccola ma seguirà l’intera gestione delle recensioni. Per la chiusura Alberto e Luca coordinano la relazione, Simone e Symon l’installazione. Ognuno scrive il proprio contributo, prova la propria area e partecipa alle verifiche incrociate.

La distribuzione è una base ragionevolmente equilibrata, contando il lavoro iniziale di Alberto. Le recensioni di Luca e i moduli amministrativi di Symon richiedono diversi controlli; Alberto segue anche i componenti che usano tutte le pagine, mentre Simone collega catalogo, scheda e area personale. Se una di queste aree accumula problemi, redistribuire gli interventi finali invece di pareggiare soltanto il numero di issue.

Il piano copre le funzionalità concordate e il percorso fino alla consegna. Per chiuderlo servono gli esiti reali delle verifiche e il confronto con il regolamento applicabile, già previsti nelle issue finali; la lista da sola non certifica la consegnabilità del sito.
