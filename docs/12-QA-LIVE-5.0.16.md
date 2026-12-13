# 12 — Collaudo live 5.0.16

**Data:** 13 dicembre 2026  
**Portale:** https://jobnow.altervista.org/  
**URL testata:** https://jobnow.altervista.org/IT/Milano/#jobresults  
**Installazione:** l'utente conferma di aver installato la patch backend 5.0.16 su AlterVista.  
**Metodo:** sessione browser pubblica non autenticata; nessun accesso ad aree private e nessuna modifica a dati o configurazioni.

## 1. Risultato sintetico

**QA live non superato.** La pagina si apre e l'interfaccia di ricerca è visibile, ma la ricerca pubblica non restituisce annunci. Il messaggio visualizzato è:

> Non è stato possibile completare la ricerca. Il limite di richieste configurato per tutte le fonti pubbliche è stato raggiunto. Verifica i contatori e i limiti impostati.

Il messaggio permane dopo i tentativi di ricerca e di ripetizione della ricerca per Milano.

## 2. Verifiche eseguite

| Controllo | Esito |
|---|---|
| Apertura pagina risultati | PASS |
| Form ricerca e campo località | PASS |
| Pulsante Cerca e Riprova | UI attiva; la ricerca continua a fallire |
| Toolbar e filtri | Presenti |
| CareerJet | Stato non disponibile |
| Jooble | Stato non disponibile |
| Adzuna | Stato non disponibile |
| Annunci restituiti | 0 |
| Conteggio risultati | Non disponibile |
| Sidebar filtri | Presente; in attesa degli annunci |
| Annunci salvati | Modulo presente |
| Job Alert email | Modulo presente; non attivato |
| Footer | Visibile |

Ricerca eseguita con keyword vuota e località Milano, senza modificare i filtri. Non sono stati inviati moduli Job Alert né email.

## 3. Cosa dimostra e cosa non dimostra il test

Il browser mostra che tutte e tre le fonti pubbliche sono bloccate e che il flusso aggregato espone un errore riconducibile alla quota. Il solo test pubblico non permette di distinguere in modo conclusivo:
- limite giornaliero locale;
- limite totale locale;
- contatori persistenti già saturi;
- configurazione runtime diversa da quella attesa;
- eventuale differenza tra i file installati e quelli verificati in QA locale.

Non è corretto dichiarare che la causa sia sicuramente il limite totale o quello giornaliero senza ispezionare la configurazione e i contatori effettivamente installati.

## 4. File e configurazione da confrontare

Prima di preparare un altro hotfix occorre confrontare con la versione live:
- api/jn-private/runtime.php;
- api/jn-private/aggregate.php (deve corrispondere al file della patch 5.0.16);
- api/jn-private/config.php, condiviso soltanto con valori segreti oscurati ma mantenendo mode, daily_limit, total_limit e min_interval;
- api/jn-private/quota-state.php, mantenendo i soli campi day/today/total/last e senza dati riservati.

Il file runtime.php precedentemente caricato nel Project è un'istantanea standalone più vecchia, non va usato come prova della versione live né come base per una patch. Il repository documenta espressamente che la baseline da usare è il runtime incluso nella patch 5.0.14.

## 5. Azione correttiva

1. Recuperare copie esatte dei file attualmente installati su AlterVista.
2. Confrontare il runtime live con quello incluso nella baseline 5.0.14 e verificare la semantica di daily_limit=0.
3. Leggere i contatori per ciascun provider e confrontarli con daily_limit e total_limit.
4. Verificare che il limite locale giornaliero sia disattivato come richiesto, mantenendo pacing e limiti totali configurati, nonché tutti i limiti imposti dai provider esterni.
5. Preparare una patch incrementale soltanto se il confronto individua un difetto riproducibile; includere rollback, manifest, checksum SHA-256 e fixture.
6. Ripetere il collaudo live dopo l'installazione.

Nessun limite, contatore o file runtime è stato modificato durante questo collaudo.

## 6. Requisito per la prossima release: versione nel footer

Dalla prossima release aggiungere una dicitura discreta nella riga inferiore del footer:
- formato: Job Now vX.Y.Z;
- carattere piccolo (circa 11–12 px);
- colore secondario tenue e coerente con il footer;
- accanto al copyright, senza creare una nuova riga o colonna;
- valore derivato da un'unica fonte/version constant della release, non duplicato manualmente in più file.

Il numero mostrato deve corrispondere alla versione effettivamente rilasciata/installata. Il requisito è pianificato per la prossima release, non fa parte della 5.0.16.

## 7. Stato finale

- Installazione 5.0.16: confermata dall'utente.
- QA locale 5.0.16: documentato come superato prima della consegna.
- QA live 5.0.16: fallito per errore quota visibile.
- Causa radice: non ancora determinata.
- Nuova patch: non preparata.
- Deploy aggiuntivo: non eseguito.


## 8. Aggiornamento successivo — conferma utente 13/12/2026

Dopo il collaudo browser che aveva rilevato il blocco quota, l'utente ha confermato che la patch backend 5.0.16 e la patch frontend 5.0.17 sono installate su AlterVista e «sembra funzioni tutto correttamente». Il precedente messaggio quota non è stato riferito nelle verifiche successive dell'utente.

Questo aggiornamento registra una conferma funzionale dell'utente e supera lo stato operativo di blocco attuale, ma non identifica la causa radice del precedente errore e non equivale a un nuovo retest browser indipendente. Se il problema ricompare, riprendere la diagnosi indicata nella sezione 4 e 5. Nessun contatore o limite è stato azzerato o modificato da questa sessione.
