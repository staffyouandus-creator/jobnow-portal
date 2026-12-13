# 21 — Backend 5.0.18.1: Jobicy remote-query keyword fix

**Data:** 13 dicembre 2026  
**Componente:** backend-only, runtime.php soltanto  
**Baseline:** backend 5.0.18; frontend 5.0.22 invariato  
**Stato:** hotfix preparato e QA locale superato; installazione e QA live pendenti.

## Evidenza live

Gli screenshot inviati dall'utente mostrano:
- Ricerca Milano: CareerJet 20, Jooble 20, Adzuna 20; Jobicy non compare, coerente con l'esclusione delle offerte remote-only da una ricerca fisica per città.
- Ricerca «Lavoro remoto»: CareerJet 20, Jooble 20, Adzuna 20, Jobicy presente nella toolbar ma con 0 annunci.

## Causa individuata

Il builder della richiesta del backend 5.0.18 passava la stringa sintetica «Lavoro remoto» al parametro Jobicy `tag`. La documentazione ufficiale Jobicy definisce `tag` come filtro full-text applicato ai contenuti dell'annuncio. Il criterio «lavoro remoto» è invece un'intenzione di ricerca che abilita il provider; non è una keyword da cercare letteralmente.

Documentazione API: https://github.com/Jobicy/remote-jobs-api

## Correzione

Aggiunta la funzione `jn_jobicy_keyword_tag()` nel runtime:
- «Lavoro remoto» → nessun parametro `tag`;
- «Lavoro da remoto» → nessun parametro `tag`;
- «Lavoro» sintetico → nessun parametro `tag`;
- «Sviluppatore remoto» → `tag=Sviluppatore`;
- «Lavoro remoto marketing» → `tag=marketing`;
- keyword reale «marketing» → `tag=marketing`.

La condizione che include Jobicy nelle ricerche remote resta nel backend aggregatore; la cache e la normalizzazione non cambiano. Le ricerche per città fisica continuano a escludere Jobicy.

## File modificato

Patch ROOT:
- `api/jn-private/runtime.php` soltanto.

Rollback:
- `api/jn-private/runtime.php` della versione 5.0.18.

Non modificare aggregate.php, config.php, quota-state.php, frontend, database, token o credenziali.

## QA

- PHP lint: PASS.
- 49 test deterministici PASS.
- Sei nuovi casi per la costruzione del parametro `tag`.
- Regressione quote 5.0.18, pacing, contatori persistenti, HTTP 429 e pertinenza geografica: PASS.
- Pacchetto release kit, patch runtime-only, rollback, manifest e checksum verificati.

Nessuna chiamata API reale è stata eseguita; i test usano trasporto simulato. Il conteggio live Jobicy dopo la correzione non è ancora verificato.

## Installazione

1. Backup del runtime.php live.
2. Estrarre la patch e sostituire soltanto `api/jn-private/runtime.php`.
3. Non sovrascrivere aggregate.php, config.php o quota-state.php.
4. Eseguire la ricerca «Lavoro remoto» e verificare Jobicy.
5. Eseguire «Sviluppatore remoto» per verificare la conservazione della keyword effettiva.

Il numero di offerte non è garantito: l'API pubblica Jobicy restituisce le offerte compatibili con i filtri e la finestra temporale del feed. Se dopo il fix il conteggio resta zero, verificare risposta upstream, cache e stato del provider senza introdurre filtri artificiali.

## Follow-up: cache legacy e release cumulativa 5.0.18.2

La verifica live della ricerca «Lavoro remoto» ha continuato a mostrare zero annunci Jobicy, mentre la ricerca «Field account» ne mostrava 19. È stata individuata una possibile persistenza della risposta vuota precedente: la chiave cache non era stata versionata dopo la modifica del parametro `tag`.

La release 5.0.18.2 include cumulativamente il runtime 5.0.18.1 e un nuovo namespace cache v2 in aggregate.php. La 5.0.18.2 è il pacchetto da installare come unità, senza richiedere l'installazione separata della 5.0.18.1.
