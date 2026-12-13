# 23 — Politica release unificata e piano Job Now 5.0.23

**Data decisione:** 13 dicembre 2026  
**Richiesta utente:** non separare release backend e frontend; un'unica release per tutto il sito.

## Regola obbligatoria

Job Now avrà una sola numerazione pubblica. Ogni versione sarà un singolo rilascio full-site, non una coppia di versioni frontend/backend.

Ogni consegna includerà:
- un solo ZIP installabile;
- tutti i file modificati necessari per l'intero sito, inclusi frontend, API e backend;
- un solo manifest completo;
- checksum SHA-256 di tutti i file;
- un solo report QA integrato;
- istruzioni uniche;
- un rollback coordinato per tutti i file interessati.

Non saranno più prodotti pacchetti separati da installare in momenti diversi. I riferimenti alle revisioni interne dei componenti sono ammessi solo nella documentazione tecnica e non costituiscono versioni pubbliche.

## Release 5.0.23 — baseline di produzione

**Job Now 5.0.23 — Full Site Release**

La release unificata 5.0.23 è stata installata dall'utente, che conferma che sembra funzionare correttamente. Lo screenshot della ricerca remota mostra 100 annunci Jobicy e 20 per ciascuna delle altre tre fonti.

## Contenuti da integrare

### Backend / API
- Fix semantica quote: daily_limit=0 disattiva solo il tetto giornaliero locale.
- Limite totale locale autorizzato di 1.000 chiamate per CareerJet, Jooble e Adzuna.
- Pacing di 3 secondi, senza reset dei contatori persistenti.
- Fix query Jobicy: la modalità remota non è passata come keyword letterale al parametro tag.
- Namespace cache Jobicy v2 per non riutilizzare la risposta vuota legacy.
- Regole geografiche: Jobicy escluso dalla ricerca di una città fisica; incluso per ricerca remota, generica e nazionale Italia; località remote originali conservate.

I work package storici 5.0.18, 5.0.18.1 e 5.0.18.2 sono riferimenti tecnici interni. I loro fix vanno integrati nella build unica e non devono essere installati separatamente.

### Frontend
- Conservare la baseline funzionale 5.0.22 confermata dall'utente.
- Integrare l'icona azienda accanto al nome nelle card, già accodata.
- Includere le correzioni UI approvate e pendenti, dopo verifica contro il codice effettivamente installato.
- Aggiornare footer e ogni riferimento visibile a una sola versione pubblica: Job Now 5.0.23.

## Stato produzione e incertezza da risolvere

L'utente ha dichiarato installati Backend 5.0.17 e Frontend 5.0.22. I file backend caricati dall'utente sono stati confrontati con il pacchetto 5.0.17 e corrispondono dopo la sola rimozione delle righe vuote aggiuntive. Il kit frontend 5.0.22 è stato verificato con i checksum e con i metadati/footer live.

## Gate QA e deploy

La release 5.0.23 potrà essere dichiarata pronta solo dopo:
1. baseline live verificata e backup completo;
2. QA unitario di tutti i componenti;
3. QA integrato frontend/backend;
4. verifica provider CareerJet, Jooble, Adzuna e Jobicy;
5. verifica ricerche città, remote, keyword e Italia-wide;
6. test cache, contatori, quote, pacing, deduplicazione e caricamento progressivo;
7. regressione UI, footer, directory, metadati e icona azienda;
8. manifest e SHA-256 verificati;
9. rollback coordinato provato;
10. collaudo su AlterVista dopo installazione del solo kit full-site.

Nessuna installazione parziale dei work package 5.0.18.x.

## Gate prioritario Jobicy — prova completata

La diagnosi è confermata: l'API Jobicy restituisce 100 annunci senza `tag` e 0 con `tag=lavoro remoto`. Il runtime 5.0.17 fornito dall'utente invia il filtro letterale; il runtime candidato 5.0.18.2 lo omette. Il QA 5.0.18.2 è stato rieseguito: 55/55 PASS e PHP lint PASS.

La correzione è stata integrata nella sola release full-site 5.0.23; il pacchetto backend 5.0.18.2 non deve essere installato separatamente.

## Materiale frontend necessario

Il release kit frontend 5.0.22 è stato ricevuto, verificato e usato per costruire la release 5.0.23. L'icona azienda è stata integrata nel percorso assets/img/ico/ e richiamata nei metadati delle card.

## Stato build 5.0.23 — 13 dicembre 2026

Il pacchetto unificato è stato prodotto con 6 file di patch e 5 file di rollback. Il rollback ripristina esattamente il frontend 5.0.22 e i file backend 5.0.17 forniti dall'utente. QA locale: 55/55 test backend, test frontend PASS, PHP lint 3/3, Node syntax PASS, integrità ZIP e checksum PASS. Nessun deploy remoto è stato eseguito. Installazione e QA live su AlterVista restano l'unico gate aperto. Vedi docs/25-RELEASE-5.0.23.md.

## Release successiva 5.0.24

Il candidato unificato 5.0.24 aggiunge il pilot ATS Lever per il solo board Sysdig, con filtro Italy-only, cache privata TTL 1h, link originale e rollback a 5.0.23. QA locale: 55 test regressione backend, 22 test Lever, 7 test frontend, PHP lint 3/3 e Node syntax PASS. La 5.0.24 è preparata ma non installata. Dettaglio: docs/26-RELEASE-5.0.24-LEVER-PILOT.md.
