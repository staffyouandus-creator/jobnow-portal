# 06 — Roadmap

Aggiornata al 13 dicembre 2026. Gli stati indicano ciò che è verificato; le percentuali qualitative non vengono usate come misura di completamento.

## P0 — Stabilità e consolidamento
- [x] Aggregazione di CareerJet, Jooble e Adzuna (funzionamento osservato).
- [x] Normalizzazione e deduplicazione (presenti nel flusso noto).
- [x] Baseline 5.0.14 confermata osservata in produzione.
- [ ] Confermare live installazione 5.0.15.
- [ ] Recuperare e revisionare `api/jn-private/aggregate.php`.
- [ ] Verifica end-to-end dei limiti locali giornalieri e dei limiti totali.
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
- [ ] Recuperare `aggregate.php` e completare audit dell'orchestrazione prima di modificare il runtime.
- [ ] Verificare che l'app Indeed abbia il permesso `job-retrieval-service` e acquisire schema/campi autorizzati.
- [ ] Implementare adapter Indeed con OAuth server-side, token cache e GraphQL, inizialmente disabilitato.
- [ ] Aggiungere fixture e test di normalizzazione/errore/paginazione per Indeed.
- [ ] Costruire il registro verificato delle aziende/board ATS.
- [ ] Implementare Greenhouse Job Board API per board token aziendali verificati.
- [ ] Implementare Lever Postings API per site aziendali verificati.
- [ ] Implementare SmartRecruiters Posting API per company identifier verificati, solo annunci pubblici.
- [ ] Valutare feed pubblici autorizzati Arbeitnow e Remote OK; misurare copertura italiana.
- [ ] Implementare provider registry/capabilities senza cambiare il contratto dei provider esistenti.
- [ ] Test di resilienza: una fonte/board guasta non deve impedire risultati delle altre.
- [ ] Deduplicazione cross-provider con regole e test specifici.
- [ ] Monster: verificare eventuale accordo dati in uscita per job board terzi.
- [ ] LinkedIn: nessuno scraping o adapter ordinario; rivalutare solo con autorizzazione scritta specifica.
- [x] Esclusa InfoJobs Italia come fonte attiva: servizio chiuso il 31/12/2025.
- [ ] Glassdoor: non usare endpoint legacy o scraping; rivalutare solo con feed/licenza autorizzata.

## P4 — Notifiche e funzioni avanzate
- [ ] Verifica end-to-end Job Alert email e worker.
- [ ] Web Push: progettazione, consenso, sottoscrizioni e revoca.
- [ ] Eventuale area personale e sincronizzazione annunci salvati, previa decisione prodotto.

## Ordine di esecuzione consigliato
1. Ottenere `api/jn-private/aggregate.php` e confermare la baseline 5.0.14.
2. Verificare il servizio Indeed effettivamente abilitato.
3. Sviluppare e collaudare Indeed in modalità test.
4. Costruire il catalogo iniziale di board ATS italiani verificati.
5. Integrare Greenhouse, Lever e SmartRecruiters in sequenza.
6. Misurare qualità, copertura, duplicati e latenza.
7. Completare filtro geografico e caricamento progressivo.
8. QA complessivo e rilascio stabile.
