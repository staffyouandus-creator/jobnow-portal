# 24 — Jobicy live API reproduction: generic remote query

**Data:** 13 dicembre 2026, screenshot utente ore 14:52  
**Pagina:** `https://jobnow.altervista.org/IT/+/Lavoro-remoto`  
**Release target:** Job Now 5.0.23 full-site unica.

## Evidenza sul portale

Lo screenshot mostra:
- CareerJet: 20 annunci;
- Jooble: 20 annunci;
- Adzuna: 20 annunci;
- Jobicy: 0 annunci.

Jobicy compare come provider, ma non contribuisce ai risultati.

## Prova API pubblica diretta

Richiesta senza filtro testuale:
`https://jobicy.com/api/jobs?count=100&geo=italy`

Esito: HTTP 200, `jobCount=100`, `appliedFilters={count:100,geo:italy}`, 100 annunci disponibili.

Richiesta con il termine letterale usato dal vecchio runtime:
`https://jobicy.com/api/jobs?count=100&geo=italy&tag=lavoro%20remoto`

Esito: HTTP 200, `jobCount=0`, `appliedFilters` include `tag=lavoro remoto`, messaggio API "No jobs found for the applied filters."

La risposta zero non indica indisponibilità del provider: il filtro testuale è troppo restrittivo.

## Confronto sorgente

I file `runtime(1).php` e `aggregate(1).php` caricati dall'utente sono stati confrontati con i file del pacchetto Backend 5.0.17. Dopo la normalizzazione delle sole righe vuote/spaziatura, entrambi i sorgenti corrispondono esattamente al pacchetto 5.0.17.

Test locale del generatore URL:
- runtime baseline 5.0.17: `https://jobicy.com/api/jobs?count=100&geo=italy&tag=Lavoro%20remoto`;
- runtime candidato 5.0.18.2: `https://jobicy.com/api/jobs?count=100&geo=italy`.

Questo riproduce direttamente il problema e la correzione.

## QA candidato 5.0.18.2

Eseguito il test harness incluso nel kit:
- 55/55 test deterministici PASS;
- PHP lint `runtime.php`: PASS;
- PHP lint `aggregate.php`: PASS;
- PHP lint QA harness: PASS.

I test verificano query remote, preservazione delle keyword reali, inclusione/esclusione geografica, cache namespace v2, bypass delle risposte vuote legacy, quote e pacing.

La prova API live è separata dai test deterministici: il harness non effettua chiamate reali.

## Conclusione

La causa primaria è confermata: il runtime 5.0.17 invia «Lavoro remoto» come `tag`, e Jobicy risponde con zero risultati. La correzione 5.0.18.2 omette il tag per il preset remoto generico e introduce un nuovo namespace cache per evitare il riuso della risposta vuota precedente.

## Stato distribuzione

Nessun deploy della 5.0.18.2 o della 5.0.23 è stato eseguito su AlterVista. La correzione deve confluire nella sola release full-site **Job Now 5.0.23**.

Per completare il pacchetto full-site senza regressioni serve il release kit frontend 5.0.22 effettivamente installato (o un backup ROOT aggiornato), perché il repository contiene documentazione e asset pending ma non il sorgente completo `index.php`, JavaScript e CSS.
