# Dataset coordinate comunali italiani

## Fonte e licenza

Il file `it-comuni-geo.json` è una trasformazione compatta del dataset `data/comuni.csv` del progetto pubblico [RP92/comuni-italiani](https://github.com/RP92/comuni-italiani), aggiornato al 10 dicembre 2026.

La licenza dati dichiarata dalla fonte è **Creative Commons Attribution 4.0 International (CC BY 4.0)**. L'attribuzione richiesta dalla fonte è:
- dati anagrafici e territoriali: **ISTAT — Istituto Nazionale di Statistica**;
- coordinate geografiche: **Garda Informatica — Database dei comuni italiani**;
- compilazione/trasformazione di riferimento: **RP92/comuni-italiani**.

Riferimenti:
- [LICENSE-DATA e obblighi di attribuzione](https://github.com/RP92/comuni-italiani/blob/main/LICENSE-DATA)
- [Dataset sorgente](https://github.com/RP92/comuni-italiani/blob/main/data/comuni.csv)
- [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## Trasformazioni applicate

- CSV trasformato in JSON compatto.
- Conservati codice ISTAT, denominazione comune, sigla e denominazione provincia, regione, latitudine e longitudine.
- Record sorgente: 7.896.
- Record inclusi: 7.893.
- Record esclusi: 3, perché con coordinate mancanti o fuori dall'area geografica attesa.
- La trasformazione e le esclusioni sono dichiarate anche nei metadati JSON.

Le coordinate sono **punti comunali di riferimento indicativi**, non coordinate verificate della singola sede di lavoro o dell'indirizzo dell'annuncio. Il filtro non deve quindi essere presentato come distanza porta-a-porta.

## Uso in Job Now

La release frontend 5.0.18 carica il JSON da un URL jsDelivr fissato al commit immutabile `29b70c017f63f9f101606befb88bb6e1996bb7ec`. Il caricamento è differito fino all'apertura del menu Distanza.

La posizione di origine è:
- il punto comunale di riferimento della località cercata, se la località è risolta senza ambiguità; oppure
- la posizione GPS del dispositivo, solo dopo il clic esplicito su «Usa la mia posizione».

Le coordinate GPS restano in memoria nel browser e non vengono inviate al server Job Now o ai provider. Le località degli annunci sono risolte solo quando il comune è identificabile in modo univoco, usando eventuali indizi di provincia/regione. Le località ampie, non riconosciute o ambigue non ricevono coordinate inventate: vengono escluse dal filtro a raggio e conteggiate.

Il calcolo usa Haversine in linea d'aria, non la distanza stradale. Se il CDN non è raggiungibile, i raggi restano disabilitati e la ricerca ordinaria continua a funzionare.
