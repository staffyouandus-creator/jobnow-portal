# 05 — QA e collaudo

## Livelli di test

### QA locale
- PHP lint su tutti i file PHP modificati.
- JavaScript syntax check.
- Parsing CSS e verifica media query.
- Test strutturali su ID, classi, ordine markup e riferimenti.
- Test unitari per selezione provider, deduplicazione, filtri, distanze e paginazione.
- Test fixture provider senza credenziali reali.
- Verifica ZIP, manifest, rollback e SHA-256.

### Test live
- Pagina risultati desktop e mobile.
- Ricerca con tutte le fonti e combinazioni provider.
- Errori/timeout/rate limit per provider.
- Filtri contratto, orario, azienda, località, fonte, data e distanza.
- Job Alert: form, consenso, double opt-in, conferma, disiscrizione, invio.
- Saved jobs: salva, rimuovi, persistenza.
- Link footer e navbar.
- Verifica log e contatori senza esporre credenziali.

## Test footer 13 dicembre 2026
È stata eseguita una sessione browser automatizzata sulla pagina:
https://jobnow.altervista.org/IT/Milano

I quattro link nella colonna "Cerca lavoro" sono stati cliccati e hanno navigato correttamente:
- Ricerche frequenti → https://jobnow.altervista.org/ricerche-frequenti/
- Offerte di lavoro per parola chiave → https://jobnow.altervista.org/parole-chiave/
- Offerte di lavoro per luogo → https://jobnow.altervista.org/localita/
- Offerte di lavoro per azienda → https://jobnow.altervista.org/aziende/

L'automazione non ha rilevato pointer-events:none, attributi disabled, link nascosti o overlay che intercettino il click nella sessione testata.

Esito: problema non riprodotto nel test automatizzato. La segnalazione utente resta aperta. Serve test sulla stessa viewport/browser/sessione dell'utente, perché un test positivo in ambiente separato non dimostra che il problema non esista sul suo dispositivo.

## QA 5.0.15
Il pacchetto è stato accompagnato da report locale che dichiara:
- PHP lint: PASS;
- JavaScript syntax: PASS;
- CSS parse: PASS;
- controlli strutturali conteggio e multi-select: PASS;
- integrità ZIP/checksum: PASS.

Non è stato eseguito un collaudo live 5.0.15 e la sua installazione non è confermata.

## Limiti del QA storico
Alcuni report delle versioni 5.0.13–5.0.15 sono stati prodotti prima di ricevere tutti i sorgenti backend necessari. Non usarli come prova di collaudo end-to-end del motore aggregato.
