# 14 — Filtro geografico e release frontend 5.0.18

**Data:** 13 dicembre 2026  
**Baseline di produzione dichiarata:** backend 5.0.16 + frontend 5.0.17  
**Release:** frontend 5.0.18  
**Stato:** installazione su AlterVista confermata dall'utente; riferisce che il filtro sembra funzionare. QA live indipendente non eseguito.

## 1. Obiettivo

Attivare il filtro Distanza senza riattivare un semplice confronto testuale e senza modificare il backend di aggregazione. Il filtro deve includere le località entro un raggio in km dalla località cercata o dalla posizione GPS esplicitamente autorizzata dall'utente.

## 2. Implementazione

- Raggi: 4, 8, 16, 26, 40 e 80 km.
- Calcolo Haversine in browser, in linea d'aria.
- Origine predefinita: coordinate di riferimento del comune digitato, solo se risolto senza ambiguità.
- Origine alternativa: Geolocation API dopo clic esplicito su «Usa la mia posizione».
- Le coordinate GPS restano in memoria nel browser e non vengono inviate al server Job Now né ai provider.
- Località annuncio: risoluzione di comune/provincia/regione nel dataset.
- Località non riconosciute, generiche o ambigue: escluse dal filtro a raggio e conteggiate con messaggio visibile.
- Il filtro si combina con fonte, data, contratto, orario, azienda e località.
- Il Job Alert email non supporta ancora il raggio: la UI blocca l'invio quando un raggio è attivo, evitando di creare un alert con criteri diversi da quelli mostrati.

## 3. Dataset, fonte e licenza

Dataset compatto: `data/it-comuni-geo.json` nel repository pubblico Job Now.

- 7.893 record inclusi (7.896 record sorgente; 3 esclusi per coordinate mancanti o fuori dall'area attesa).
- Versione dataset: 2026-12-10.
- Licenza dichiarata dalla fonte: CC BY 4.0.
- Attribuzione: ISTAT; coordinate Garda Informatica; compilazione RP92/comuni-italiani.
- Trasformazione: CSV convertito in JSON compatto, campi ridotti a codice ISTAT, comune, provincia, regione, latitudine e longitudine.
- URL CDN fissato al commit immutabile: `https://cdn.jsdelivr.net/gh/staffyouandus-creator/jobnow-portal@29b70c017f63f9f101606befb88bb6e1996bb7ec/data/it-comuni-geo.json`.

Il dataset viene caricato on-demand quando l'utente apre il menu Distanza. Se il CDN non è disponibile, i raggi restano disabilitati e la ricerca ordinaria continua a funzionare.

Fonti e attribuzione dettagliate: [data/README.md](../data/README.md) e [LICENSE-DATA upstream](https://github.com/RP92/comuni-italiani/blob/main/LICENSE-DATA).

## 4. Precisione e limiti dichiarati

Le coordinate sono punti comunali di riferimento indicativi, non coordinate esatte delle singole sedi di lavoro. La distanza è in linea d'aria, non stradale. Se l'utente digita una città, anche l'origine è il punto comunale di riferimento; se usa il GPS, l'origine è la posizione precisa del dispositivo, mentre le destinazioni degli annunci restano riferite al comune. Il filtro va quindi considerato una stima geografica a livello comunale.

Non vengono inventate coordinate per località ambigue o generiche (es. «Milano e provincia»). Questi annunci sono esclusi e conteggiati.

## 5. File della patch

La patch incrementale sostituisce quattro file e aggiunge un nuovo file:

1. `index.php` — versione 5.0.18 e cache-busting.
2. `inc/jn-search-results-v5.php` — controlli Distanza, origine GPS, attribuzione e URL dataset.
3. `assets/css/jn-home-v5.css` — stati, pulsante GPS e layout responsive.
4. `assets/js/jn-aggregate-search.js` — integrazione del filtro con i risultati e gli altri filtri.
5. `assets/js/jn-distance-core.js` — normalizzazione località, disambiguazione e Haversine.

Nessun file backend è incluso. Non sono modificati API, provider, quote, pacing, token, database, Cron o worker email.

## 6. QA locale

| Test | Esito |
|---|---|
| PHP lint su `index.php` e `inc/jn-search-results-v5.php` | PASS |
| Node syntax check su `jn-distance-core.js` | PASS |
| Node syntax check su `jn-aggregate-search.js` | PASS |
| Test Haversine, coordinate invalide e raggio | PASS |
| Risoluzione comune, provincia/regione e nomi ambigui | PASS |
| Test fixture Milano / Sesto San Giovanni / Monza / Bergamo / Roma | PASS |
| PHP fixture: 6 raggi, pulsante GPS, stato e ordine script | PASS |
| Parsing CSS e bilanciamento parentesi | PASS |
| Dataset CDN: JSON raggiungibile, 7.893 record e metadati validi | PASS |
| Test browser live su AlterVista dopo installazione 5.0.18 | NON ESEGUITO |

Distanze fixture indicative da Milano: Sesto San Giovanni 8,27 km; Monza 14,60 km; Bergamo 44,97 km. I test verificano le soglie: Sesto fuori da 8 km e dentro 16 km; Monza dentro 26 km; Bergamo fuori 40 km e dentro 80 km.

## 7. Installazione e rollback

Baseline richiesta: frontend 5.0.17, già confermata installata dall'utente.

Prima dell'installazione:
1. Scaricare backup completo della ROOT WEB.
2. Verificare che il footer mostri `Job Now v5.0.17`.
3. Caricare i cinque file della patch nei percorsi esatti, sostituendo i quattro file esistenti e aggiungendo `assets/js/jn-distance-core.js`.
4. Non sovrascrivere `config.php`, API, file privati, database o configurazioni.
5. Svuotare cache e verificare il footer `Job Now v5.0.18`.

Il pacchetto rollback 5.0.17 ripristina i quattro file precedenti e include l'istruzione di eliminare il nuovo `assets/js/jn-distance-core.js`.

## 8. QA live da eseguire dopo l'installazione

- Aprire /IT/Milano/#jobresults e aprire il menu Distanza.
- Verificare che il dataset si carichi e che l'origine mostri Milano (MI).
- Verificare i raggi 4/8/16/26/40/80 km.
- Provare il GPS solo dopo clic esplicito.
- Verificare che località ambigue/non riconosciute siano conteggiate.
- Verificare che gli altri filtri e la paginazione progressiva non siano regressi.
- Verificare che il Job Alert email mostri il messaggio di incompatibilità quando il raggio è attivo.
- Ripetere su desktop e smartphone.

**Stato aggiornato:** l'utente conferma di aver installato la 5.0.18 e riferisce che sembra funzionare correttamente. Il QA locale è PASS; il retest indipendente desktop/mobile e sui casi geografici non è stato eseguito in questa sessione.


## 9. Conferma utente successiva

Dopo il rilascio, l'utente ha riferito: «sembra che funzioni correttamente». La versione 5.0.18 viene quindi considerata installata secondo conferma utente; non si attribuisce a questa frase il valore di un collaudo indipendente automatizzato. La prossima patch parte dalla baseline frontend 5.0.18.
