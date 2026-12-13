# 15 — Caricamento progressivo risultati e release frontend 5.0.19

**Data:** 13 dicembre 2026  
**Baseline dichiarata:** backend 5.0.16 + frontend 5.0.18  
**Release:** frontend 5.0.19  
**Stato:** patch preparata; installazione live pendente.

## 1. Obiettivo UX

Mostrare 20 annunci per volta, con un pulsante manuale «Carica altri 20 annunci». Non usare scroll infinito né richieste automatiche quando il pulsante entra nel viewport.

Il conteggio deve distinguere:
- annunci effettivamente visualizzati;
- annunci unici caricati finora dall'aggregatore.

L'ordinamento rimane globale per data decrescente.

## 2. Strategia implementata

Prima fase client-side sul buffer già restituito dall'aggregatore:
1. La prima risposta dell'endpoint aggregato viene mantenuta in memoria.
2. Il frontend renderizza al massimo 20 card.
3. Il pulsante mostra fino a 20 card ulteriori dal buffer, senza chiamare di nuovo i provider.
4. Soltanto quando il buffer filtrato è esaurito, il clic successivo richiede la pagina successiva usando il contratto `page` già esistente.
5. Le nuove offerte vengono deduplicate rispetto a tutti i risultati già caricati.
6. Il set completo caricato viene filtrato e ordinato globalmente per data decrescente; soltanto dopo viene applicato lo slice visibile.

Il comportamento è valido anche quando filtri Fonte/Data/Contratto/Orario/Azienda/Località/Distanza sono attivi. Il conteggio usa il numero reale di card renderizzate e il totale degli annunci unici caricati.

Gli annunci salvati restano locali: il pulsante può mostrare altri 20 salvati dal browser, ma non richiede nuove pagine provider mentre è attiva la vista «Solo annunci salvati».

## 3. Paginazione e quote

La prima fase riutilizza il buffer esistente. Quindi un clic non consuma chiamate provider finché ci sono annunci già ricevuti ma non ancora visualizzati.

Quando il buffer è esaurito, si usa la paginazione aggregata esistente. Non viene modificato il backend, il payload della ricerca, il numero di richieste per provider, il contratto `page`, le quote, il pacing o i limiti esterni.

La vera paginazione server-side/cursor può essere valutata successivamente solo se il volume o la latenza lo richiedono; non è necessaria per questa prima release.

## 4. File modificati

La patch sostituisce esclusivamente tre file frontend:
1. `index.php` — versione unica `JN_VERSION=5.0.19`, usata anche per cache-busting.
2. `inc/jn-search-results-v5.php` — testo e relazione accessibile del pulsante «Carica altri 20 annunci».
3. `assets/js/jn-aggregate-search.js` — finestra visibile di 20, buffer client-side, caricamento manuale, retry pagina, conteggi e rimozione IntersectionObserver.

Restano invariati:
- `assets/js/jn-distance-core.js` e dataset geografico 5.0.18;
- CSS e layout delle card;
- backend 5.0.16, API e adapter provider;
- quote, pacing, token, configurazioni, database, Cron, worker email e Web Push;
- annunci salvati e contratto Job Alert.

## 5. QA locale

Fixture deterministica:
- pagina iniziale: 45 annunci unici;
- primo clic: 40 card visibili, nessuna nuova richiesta provider;
- secondo clic: 45 card visibili, buffer esaurito;
- pagina successiva: 5 duplicati e 30 nuovi annunci;
- deduplicazione: 75 annunci unici complessivi;
- clic che richiede la pagina successiva: massimo 20 nuovi annunci mostrati (65 visibili);
- clic successivo: mostra i 10 rimanenti dal buffer;
- ordinamento globale: un annuncio più recente arrivato nella pagina successiva viene posizionato correttamente;
- pulsante nascosto quando non restano risultati nel buffer o pagine successive;
- assenza di IntersectionObserver.

Esiti:
- PHP lint su `index.php` e `inc/jn-search-results-v5.php`: PASS.
- Node.js syntax check: PASS.
- Test dinamico con DOM fixture: PASS.
- Test di deduplicazione, ordinamento globale e richieste manuali: PASS.
- QA live su AlterVista: NON ESEGUITO.

## 6. Installazione e rollback

Baseline richiesta: frontend 5.0.18 installato e funzionante secondo conferma utente; backend 5.0.16 invariato.

Prima dell'installazione:
1. Eseguire backup completo della ROOT WEB.
2. Verificare nel footer «Job Now v5.0.18».
3. Sostituire esclusivamente i tre file elencati nel pacchetto patch.
4. Non modificare file sotto `api/`, `api/jn-private/`, database, token, Cron o worker.
5. Svuotare la cache e verificare «Job Now v5.0.19».

Rollback: ripristinare i tre file inclusi in `JobNow-5.0.19-ROLLBACK-5.0.18.zip`. Non occorre eliminare file nuovi perché la patch non ne introduce.

**Stato finale:** QA locale PASS; patch pronta; installazione e QA live pendenti.
