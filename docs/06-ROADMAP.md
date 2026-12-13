# 06 — Roadmap

Aggiornata al 13 dicembre 2026. Gli stati indicano ciò che è verificato; le percentuali qualitative non vengono usate come misura di completamento.

## P0 — Stabilità e consolidamento
- [x] Aggregazione di CareerJet, Jooble e Adzuna (funzionamento osservato).
- [x] Normalizzazione e deduplicazione URL (presenti nel flusso noto; deduplicazione semantica da correggere).
- [x] Baseline 5.0.14 confermata osservata in produzione.
- [ ] Confermare live installazione 5.0.15.
- [x] Recuperare e revisionare il file originale `api/jn-private/aggregate.php`.
- [x] Eseguire lint PHP e test deterministici dell'orchestrazione con fixture.
- [ ] Correggere deduplicazione cross-provider per URL differenti e metriche duplicate.
- [ ] Correggere il messaggio quota che attribuisce al limite giornaliero un blocco che può dipendere dal limite totale.
- [ ] Verifica end-to-end dei limiti locali e dei limiti totali.
- [ ] QA live su errori provider, timeout e rate limit.
- [ ] Audit sicurezza credenziali e rotazione chiavi esposte.
- [ ] Collaudo mobile/tablet.

## P1 — Pagina risultati
- [x] Form ricerca sopra il riepilogo.
- [x] Rimozione selettore ordinamento manuale.
- [x] Ordinamento automatico data decrescente.
- [x] Provider status compatto.
- [x] Toolbar Distanza/Data/Fonte nel pacchetto 5.0.14.
- [x] Job Alert in riga toolbar nel pacchetto 5.0.13/5.0.14.
- [ ] Collaudare live conteggio provider e multi-select 5.0.15.
- [ ] Filtro distanza reale con coordinate e Haversine.
- [ ] Gestione località non risolvibili e disambiguazione.
- [ ] Caricamento progressivo 20 annunci.
- [ ] Paginazione server-side efficiente, se necessaria.
- [ ] Completare test accessibilità e responsive.

## P2 — Footer, navigazione e directory
- [ ] Riprodurre il problema dei link footer nel browser dell'utente.
- [x] Test automatizzato: quattro link footer navigano correttamente nel browser di test (non chiude la segnalazione utente).
- [ ] Se il problema persiste, ispezionare DOM/CSS, overlay, stacking context, scroll e touch.
- [ ] Uniformare directory Ricerche frequenti, Parole chiave, Località, Aziende.
- [ ] Verificare destinazioni, canonical URL, breadcrumb e SEO.
- [ ] QA responsive del footer a quattro colonne.

## P3 — Ecosistema fonti lavoro
- [x] Recuperare e sottoporre ad audit l'orchestratore aggregato.
- [ ] Verificare nella scheda Indeed APIs and Services il servizio `job-retrieval-service` o l'API di lettura autorizzata. Lo screenshot Credentials/Review Status Approved non prova da solo il permesso di ricerca annunci.
- [ ] Implementare adapter Indeed con OAuth server-side, token cache e GraphQL, inizialmente disabilitato e solo dopo conferma del permesso.
- [ ] Aggiungere fixture e test di normalizzazione/errore/paginazione per Indeed.
- [ ] Costruire il registro verificato delle aziende/board ATS.
- [ ] Implementare Greenhouse Job Board API per board token aziendali verificati.
- [ ] Implementare Lever Postings API per site aziendali verificati.
- [ ] Implementare SmartRecruiters Posting API per company identifier verificati, solo annunci pubblici.
- [ ] Valutare feed pubblici autorizzati Arbeitnow e Remote OK; misurare copertura italiana.
- [ ] Implementare provider registry/capabilities senza cambiare il contratto dei provider esistenti.
- [ ] Test di resilienza: una fonte/board guasta non deve impedire risultati delle altre.
- [ ] Deduplicazione cross-provider con regole conservative e test specifici.
- [ ] Monster: verificare eventuale accordo dati in uscita per job board terzi.
- [ ] LinkedIn: nessuno scraping o adapter ordinario; rivalutare solo con autorizzazione scritta specifica.
- [x] Esclusa InfoJobs Italia come fonte attiva: servizio chiuso il 31/12/2025.
- [ ] Glassdoor: non usare endpoint legacy o scraping; rivalutare solo con feed/licenza autorizzata.

## P4 — Notifiche e funzioni avanzate
- [ ] Verifica end-to-end Job Alert email e worker.
- [ ] Web Push: progettazione, consenso, sottoscrizioni e revoca.
- [ ] Eventuale area personale e sincronizzazione annunci salvati, previa decisione prodotto.

## Ordine di esecuzione consigliato
1. Correggere e collaudare deduplicazione e metriche dell'aggregatore.
2. Correggere il messaggio quota e verificare il flusso end-to-end.
3. Verificare il servizio Indeed effettivamente provisionato.
4. Sviluppare e collaudare Indeed in modalità test, se il servizio di ricerca è autorizzato.
5. Costruire il catalogo iniziale di board ATS italiani verificati.
6. Integrare Greenhouse, Lever e SmartRecruiters in sequenza.
7. Misurare qualità, copertura, duplicati e latenza.
8. Completare filtro geografico e caricamento progressivo.
9. QA complessivo e rilascio stabile.
