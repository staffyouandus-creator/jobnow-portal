# 07 — Provider e integrazione Indeed

## Provider attuali
- CareerJet
- Jooble
- Adzuna

L'ultimo screenshot fornito mostrava 20 annunci per fonte, 60 complessivi. È una fotografia di una ricerca, non una garanzia di disponibilità o quota costante.

## Indeed — stato

L'utente comunica che le API Indeed sono state approvate. Questa informazione è registrata come dichiarazione del proprietario del progetto; il repository non contiene ancora documentazione ufficiale, credenziali o conferma tecnica indipendente dell'ambito di approvazione.

### Materiale necessario prima dello sviluppo
- Nome esatto del prodotto/API approvato e versione.
- Documentazione ufficiale e endpoint autorizzati.
- Metodo di autenticazione e scope.
- Ambiente sandbox/test e credenziali di test.
- Quote, rate limit, timeout e limiti di paginazione.
- Campi risposta e identificativo univoco annuncio.
- Regole di caching e retention.
- Requisiti di attribuzione, logo e link all'annuncio originale.
- Condizioni di visualizzazione, redistribuzione e deep link.
- Eventuali restrizioni geografiche o di categoria.

Non inserire mai chiavi, client secret, token o account ID riservati in issue, README, commit o repository pubblico.

### Implementazione prevista
1. Creare adapter Indeed indipendente.
2. Inserire credenziali solo in configurazione privata server-side.
3. Normalizzare i risultati allo schema comune.
4. Applicare timeout, pacing e gestione rate-limit conformi alla documentazione.
5. Conservare attribuzione e URL originale.
6. Aggiungere fixture di test con risposte anonimizzate.
7. Testare deduplicazione e ordinamento cross-provider.
8. Attivare il provider con feature flag/configurazione solo dopo QA.
9. Monitorare errori e consumo senza registrare segreti.

## Altre fonti da valutare

Valutare provider e aggregatori solo dopo aver verificato:
- API ufficiale o feed autorizzato;
- termini d'uso e diritto di visualizzare/aggregare annunci;
- copertura Italia e qualità dei dati;
- frequenza di aggiornamento;
- stabilità e disponibilità;
- limiti, costi e condizioni commerciali;
- identificativi e deduplicazione;
- URL di origine e attribuzione.

Possibili candidati per una fase di ricerca/valutazione (non integrazioni approvate né promesse di disponibilità API):
- The Muse API (verificare copertura e condizioni per il mercato italiano);
- provider nazionali o verticali italiani con API/feed autorizzati;
- feed diretti di aziende/ATS, solo con autorizzazione;
- servizi pubblici di collocamento o open data, se licenza e qualità consentono l'uso.

Non effettuare scraping di siti che lo vietano o aggirare login, CAPTCHA, rate limit o controlli tecnici.

## Principio di prodotto
L'obiettivo non è aggiungere fonti indiscriminatamente, ma aumentare copertura e qualità senza duplicati, violazioni contrattuali, dati obsoleti o rallentamenti. Ogni fonte deve poter essere attivata/disattivata in modo indipendente.
