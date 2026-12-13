# 02 — Decisioni UX/UI

## Pagina risultati

### Struttura generale
- Layout desktop a tre colonne: filtri rapidi a sinistra, risultati al centro, strumenti utente a destra.
- Il form di ricerca deve precedere feedback geolocalizzazione e riepilogo.
- Nessun selettore manuale "Ordina per": ordinamento automatico per data decrescente.
- Provider status compatto e discreto.
- La colonna destra mantiene "Annunci salvati" e il box Job Alert via email.

### Riepilogo e provider
- Il titolo della ricerca resta nella parte alta della colonna centrale.
- Conteggio risultati accanto ai badge di stato provider, nella stessa riga quando c'è spazio.
- Conteggio in parentesi, stesso ordine di grandezza tipografico dei badge, colore secondario e peso normale.
- Se lo spazio non basta, il conteggio può andare a capo naturalmente; non deve essere forzato su una riga separata.

### Toolbar
- Controlli principali: Distanza, Data di pubblicazione, Fonte.
- Job Alert allineato a destra sulla riga dei controlli, con comportamento responsive.
- Filtro Fonte a selezione multipla tramite checkbox.
- Tutte le fonti selezionate per default.
- Ogni fonte può essere selezionata/deselezionata indipendentemente.
- Comando "Seleziona tutte" e, se utile, "Deseleziona tutte".
- La combinazione delle fonti deve filtrare localmente i risultati già acquisiti, senza invocare nuove ricerche a ogni click.

### Distanza
- Deve essere un filtro geografico reale, non un confronto di stringhe.
- Raggi previsti: 4, 8, 16, 26, 40 e 80 km, oltre a "Qualsiasi distanza" e "Solo località" se semanticamente mantenuti.
- Coordinate origine e coordinate località annuncio devono essere affidabili.
- Distanza calcolata in linea d'aria con formula Haversine, salvo diversa scelta documentata.
- Le località ambigue o non geocodificabili non devono ricevere coordinate inventate.
- Chiarire UX per annunci senza coordinate: escluderli dal filtro a raggio e indicare quanti non sono geolocalizzabili, oppure una regola esplicita concordata.

### Caricamento risultati
- Obiettivo: mostrare 20 annunci per volta.
- Pulsante "Carica altri 20 annunci", non scroll infinito.
- Ordinamento globale per data decrescente.
- Conteggio "visualizzati" separato da "caricati finora".
- Deduplicazione prima della paginazione, per evitare duplicati tra pagine.
- Prima fase può essere client-side se l'aggregatore continua a restituire un set completo limitato; la vera paginazione server-side richiede cursor/paginazione e gestione stabile delle fonti.

### Spaziature e navbar
- Ridurre spazi verticali superflui.
- Non comprimere padding interno dei campi di input e pulsanti.
- Rimuovere il bordo blu anomalo sotto "Ricerca offerte di lavoro" nelle pagine risultati, senza rompere lo stato attivo della navbar sulle altre pagine.
- Evitare messaggi duplicati: se jn5-search-state spiega l'errore, non mostrare anche una dicitura equivalente nel conteggio.

## Footer
- Quattro colonne: brand, Cerca lavoro, Privacy, Job Now.
- Link directory: Ricerche frequenti, Offerte di lavoro per parola chiave, Offerte di lavoro per luogo, Offerte di lavoro per azienda.
- L'utente riferisce che i link della colonna "Cerca lavoro" non sono cliccabili.
- Test browser automatizzato 13/12/2026: tutti e quattro i link sono stati cliccati con successo e hanno navigato alle directory:
  - /ricerche-frequenti/
  - /parole-chiave/
  - /localita/
  - /aziende/
- Il difetto resta da riprodurre nel browser dell'utente. Non considerare il problema risolto soltanto perché il test automatizzato è riuscito.
- Prossimo debug: verificare sovrapposizioni/stacking context, pointer-events, overlay, dimensioni dei link, scroll container, estensioni browser, comportamento touch e URL effettivi nella sessione dell'utente.
- Iubenda: link Cookie Policy e Privacy Policy devono aprire documenti validi in modo affidabile; verificare il comportamento live dopo la modifica da embed a link standard.

## Accessibilità e responsive
- Checkbox con label cliccabile e stato leggibile da tastiera.
- Menu fonte con focus management, Escape, click esterno e aria-expanded.
- Barra provider e conteggio con wrap naturale.
- Mobile: controlli impilati senza sovrapposizioni.

  
## Decisioni approvate per la release UI 5.0.17

### Card annunci
- Rimuovere i link correlati «Offerte simili per…» e «Altre offerte a…» e la classe `jn5-job-card-links`.
- Mantenere il controllo di espansione descrizione «Altro… / Mostra meno» con wrapper dedicato.
- La CTA primaria `jn5-job-open` deve mostrare «Vai all'offerta di lavoro ↗» e continuare ad aprire l'URL originale.
- Conservare badge e link delle fonti.

### Sidebar destra
- `jn5-saved-rail-heading` deve usare lo stesso stile di `jn5-alert-rail-heading`: colore, tipografia, spaziatura, allineamento e proporzioni icona.
- Non modificare contenuto, contatore o pulsante annunci salvati.

### Breadcrumb località
- Spostare `jn5-location-hierarchy` dalla sidebar sinistra all'inizio della colonna centrale risultati.
- Renderla come breadcrumb semantica, con link navigabili e località corrente indicata con `aria-current=page`.
- Non duplicarla nella sidebar e non mostrarla se la ricerca non specifica una località.

### Versione release
- Mostrare nel footer la dicitura discreta `Job Now vX.Y.Z`, accanto al copyright, senza nuova riga o colonna.
- La versione e i parametri cache-busting CSS/JS devono derivare da un'unica costante.
- La 5.0.17 implementa il requisito; installazione live ancora da verificare.


## Filtro Distanza — decisione e comportamento 5.0.18

- Mantenere le opzioni 4, 8, 16, 26, 40 e 80 km; attivarle soltanto dopo aver caricato il dataset geografico e risolto l'origine.
- Origine predefinita: comune indicato nella ricerca, se riconosciuto senza ambiguità. In alternativa l'utente può cliccare «Usa la mia posizione» per usare le coordinate GPS del dispositivo.
- Il permesso GPS non viene richiesto automaticamente: solo su clic esplicito.
- Le coordinate GPS restano in memoria nel browser e non vengono inviate al server Job Now o ai provider.
- Distanza Haversine in linea d'aria tra coordinate comunali indicative; non rappresenta distanza stradale né distanza esatta dall'indirizzo di lavoro.
- Le località degli annunci non riconosciute, generiche o ambigue vengono escluse dal raggio e conteggiate; non assegnare coordinate arbitrarie.
- Il menu mostra fonte dati e attribuzione CC BY 4.0 in modo discreto.
- Il Job Alert email non supporta ancora il raggio geografico: se è attivo un raggio, la UI impedisce l'invio dell'alert e spiega il motivo.
