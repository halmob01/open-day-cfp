# Inventario dei componenti riutilizzabili — Prova il mestiere e Costruisci il sito

Analisi 2026-12-01 sul ramo main all'origine della PR. Documento di orientamento al riuso, non piano di implementazione approvato. Nessuna modifica runtime.

## Legenda

P = portabile dopo verifica; E = estrarre/adattare; D = riferimento progettuale o dati; X = non riutilizzare l'implementazione. A = prioritario, B = utile, C = solo se necessario.

| ID | Sorgente | API/elementi | Funzione | Applicazione | Valutazione e vincoli |
|---|---|---|---|---|---|
| OD01 | [index.html](../index.html) | EL, NET, EST, GAMES, loadLevel | Tre percorsi di missioni con dati interni | Mini-laboratori di orientamento | E/A: estrarre schema e separare regole per mestiere |
| OD02 | [index.html](../index.html) | UF, sim, combos, works | Connessioni elettriche semplificate e verifica di combinazioni | Giochi di cablaggio introduttivo | E/B: confrontare laboratorio-ele come motore canonico; non usare per sicurezza reale |
| OD03 | [index.html](../index.html) | evalNet, nextMissing | Valuta connessioni di rete e passi mancanti | Laboratori introduttivi di rete | E/A: simulazione semplificata; verificare regole e test specifici |
| OD04 | [index.html](../index.html) | drawTerm, wpath, addWire, svgPt, showPrev | Interazione SVG per collegare morsetti e anteprima | Editor visivo di reti, grafi, circuiti | E/A: separare geometria, hit-test, azioni, accessibilità tastiera |
| OD05 | [index.html](../index.html) | renderEst, pickCard, faceSVG, handSVG | Scelte di procedura con rappresentazione grafica | Mini-casi di orientamento professionale | E/B: contenuti e regole estetica da verificare con specialista |
| OD06 | [index.html](../index.html) | ac, tone, setMute, celebrate | Feedback sonoro e visivo controllabile | Feedback di esito per giochi brevi | E/B: rispettare gesto utente, mute e movimento ridotto |
| OD07 | [impara.html](../impara.html) | CAPITOLI, PEZZI, controlli | Passi di ricostruzione sito, starter, soluzione e predicati verificabili | Laboratori HTML/CSS/JS con esercizi autentici | E/A: separare schema, codice affidabile dei controlli e contenuti |
| OD08 | [impara.html](../impara.html) | controllaHtml, controllaCss, distanza, simile, traduciErroreJs | Diagnosi di errori e suggerimenti in italiano | Feedback per editor di programmazione | P/A dopo test: euristiche non parser completi; isolare messaggi dalla lingua |
| OD09 | [impara.html](../impara.html) | Anteprima, guardia, srcdoc, iframe sonda | Anteprima del codice e verifica nel DOM | Laboratori web con risultato visuale | E/A: codice eseguito in iframe; sandbox allow-scripts + allow-same-origin non confine sicuro per codice ostile, guardia non isolamento; rifare architettura con origine separata e CSP prima di usare codice non fidato |
| OD10 | [impara.html](../impara.html) | caricaPasso, salvaCodice, provaCodice, valuta | Progressione, salvataggio, verifica e sblocco passi | Lezione pratica a piccoli obiettivi | E/A: isolare sessione e valutatori; non perdere bozza al cambio scheda |
| OD11 | [test/impara.test.mjs](../test/impara.test.mjs) | Test Playwright per starter e soluzioni | Verifica che ogni starter non basti e soluzione passi senza errori | QA di esercizi di programmazione | P/A: adattare fixture e runtime; test non misura esperienza umana |
| OD12 | [index.html](../index.html) | SCUOLA, toContacts | Configurazione contatti e invito finale | Landing di orientamento | D/B: configurare a parte, non trasferire recapiti o raccolte dati |

## Adozione

Il laboratorio web è complementare ad Autocorso (Python/JS senza DOM): può fornire contratti di esercizi HTML/CSS e diagnosi, non sostituirne la sicurezza. Separare anteprima non fidata dall'app e dai dati; l'isolamento va revisionato prima della pubblicazione.

## Limiti

Ispezione statica selettiva di sorgenti e documentazione; non eseguiti test, browser, verifiche di licenza, sicurezza o servizi remoti. Prima di importare fissare commit, licenze, dipendenze, schema, API e test. Non trasferire dati operativi o servizi. Aggiornare l'inventario dopo estrazioni e verifiche.
