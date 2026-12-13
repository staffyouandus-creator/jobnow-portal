# 03 — Architettura e confini tecnici

## Architettura funzionale nota

- Frontend PHP/CSS/JavaScript ospitato su AlterVista.
- Endpoint aggregato per coordinare provider di offerte.
- Normalizzazione dei record provider in uno schema comune.
- Deduplicazione e ordinamento dei risultati.
- Componenti frontend per form ricerca, geolocalizzazione, filtri, annunci salvati e Job Alert.
- Runtime privato con configurazione provider e stato quote/contatori.
- Servizi separati per email/worker/Cron e Web Push, da mantenere isolati dagli interventi puramente UI.

## Confini obbligatori

Per problemi di presentazione non modificare API dei provider, credenziali o token, quote esterne, pacing e intervalli minimi, database, Cron, worker email o autenticazione.

Ogni modifica backend deve avere una motivazione funzionale precisa, audit del flusso, test isolati e rollback.

## Contratto dati normalizzato proposto

Ogni provider adapter dovrebbe restituire un record normalizzato con campi equivalenti a:
- provider/source ID;
- external job ID;
- titolo;
- azienda;
- località testuale;
- indirizzo/area quando disponibile;
- coordinate lat/lon solo se fornite da fonte affidabile o geocoder autorizzato;
- descrizione/estratto;
- URL originale;
- data pubblicazione;
- tipo contratto;
- modalità lavoro;
- categoria;
- metadati di attribuzione e termini d'uso.

Non introdurre coordinate derivate da testo senza un livello di confidenza e una provenienza tracciabile.

## Provider adapter

Ogni provider deve essere isolato in un adapter:
1. configurazione e credenziali fuori dal repository pubblico;
2. validazione input;
3. chiamata API con timeout e pacing;
4. normalizzazione schema;
5. gestione errori/rate limit;
6. attribuzione e link originale;
7. contatori e logging senza segreti;
8. test fixture senza chiamate live.

Un provider non deve poter bloccare gli altri in caso di errore.

## Quote e pacing
- Distinguere quota locale applicativa da quota imposta dal provider.
- Un limite locale disattivato non significa aggirare limiti esterni.
- Mantenere il pacing per provider e i contatori di consumo.
- Mantenere i limiti totali configurati finché non esiste una decisione esplicita e un'analisi di rischio.
- Registrare chiaramente la causa del blocco: quota locale, quota totale, rate limit remoto, timeout, credenziali o errore provider.

## Geolocalizzazione
- La geolocalizzazione browser attuale ricava la località da coordinate GPS mediante reverse geocoding BigDataCloud.
- Nel flusso osservato, il payload di ricerca usa la località testuale e non conserva latitudine/longitudine.
- Per il filtro a raggio occorre propagare coordinate di origine, risolvere coordinate delle località annuncio e calcolare la distanza.
- Preferire dataset geografico locale dei comuni italiani o geocoder conforme ai termini d'uso; documentare fonte, licenza, aggiornamento e copertura.
- Evitare dipendenza da geocoding ripetuto a ogni filtro; cache con scadenza e identificativo della fonte geografica.

## Paginazione
- Separare totale caricati, totale filtrati e totale visualizzati.
- Applicare deduplicazione e ordinamento prima della paginazione.
- Evitare di interrogare nuovamente tutti i provider a ogni click "Carica altri".
- Se server-side: cursor stabile, snapshot dei risultati e invalidazione controllata.
