# 06 — Roadmap

Aggiornata al 13 dicembre 2026. Le percentuali precedentemente comunicate erano stime qualitative e non metriche automatiche; questa roadmap privilegia stati verificabili.

## P0 — Stabilità e consolidamento
- [x] Aggregazione di CareerJet, Jooble e Adzuna (funzionamento osservato).
- [x] Normalizzazione e deduplicazione (presenti nel flusso noto).
- [x] Baseline 5.0.12 installata.
- [ ] Verifica end-to-end dei limiti locali giornalieri e dei limiti totali.
- [ ] QA live su errori provider, timeout e rate limit.
- [ ] Audit sicurezza credenziali e rotazione chiavi esposte.
- [ ] Collaudo mobile/tablet.
- [ ] Documentare configurazione runtime effettiva senza segreti.

## P1 — Pagina risultati
- [x] Form ricerca sopra il riepilogo.
- [x] Rimozione selettore ordinamento manuale.
- [x] Ordinamento automatico data decrescente.
- [x] Provider status compatto.
- [x] Toolbar Distanza/Data/Fonte nel pacchetto 5.0.14.
- [x] Job Alert in riga toolbar nel pacchetto 5.0.13/5.0.14.
- [ ] Confermare live installazione 5.0.15.
- [ ] Collaudare conteggio accanto ai provider con wrap naturale.
- [ ] Collaudare selezione multipla provider e tutte/nessuna.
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
- [ ] Audit tecnico e policy delle API Indeed approvate.
- [ ] Implementare adapter Indeed dopo acquisizione documentazione/credenziali in storage privato.
- [ ] Verificare campi, paginazione, quote, attribution, link originale e uso consentito.
- [ ] Valutare e, previa autorizzazione, integrare feed ATS Greenhouse, Lever e SmartRecruiters per career page aziendali.
- [ ] Valutare feed pubblici autorizzati Arbeitnow e Remote OK; misurare copertura italiana.
- [ ] Implementare provider registry/capabilities per abilitare/disabilitare fonti senza cambiare il core.
- [ ] Test di resilienza: una fonte guasta non deve impedire risultati delle altre.
- [ ] Deduplicazione cross-provider con regole e test specifici.
- [ ] Contattare Monster per verificare disponibilità di un accordo dati in uscita per job board terzi.
- [ ] LinkedIn: non implementare scraping né adapter ordinario; riaprire solo con autorizzazione scritta che consenta espressamente ricerca e aggregazione nel portale.
- [ ] Glassdoor: non usare vecchi endpoint o scraping; rivalutare solo con feed/licenza autorizzata.
- [x] Esclusa InfoJobs Italia come fonte attiva: servizio chiuso il 31/12/2025. L'API InfoJobs Spagna non è una fonte per il catalogo italiano.

## P4 — Notifiche e funzioni avanzate
- [ ] Verifica end-to-end Job Alert email e worker.
- [ ] Web Push: progettazione, consenso, sottoscrizioni e revoca.
- [ ] Eventuale area personale e sincronizzazione annunci salvati, previa decisione prodotto.

## Ordine di esecuzione consigliato
1. Confermare versione live e installazione 5.0.15.
2. Chiudere problema footer con riproduzione sulla sessione utente.
3. Ricevere aggregate.php e completare audit quote e coordinate.
4. Implementare filtro geografico reale.
5. Integrare Indeed con adapter separato, dopo verifica degli scope autorizzati.
6. Valutare Greenhouse, Lever, SmartRecruiters, Arbeitnow e Remote OK.
7. Contattare Monster per eventuale partnership dati.
8. Implementare caricamento progressivo e paginazione.
9. QA complessivo e rilascio stabile.
