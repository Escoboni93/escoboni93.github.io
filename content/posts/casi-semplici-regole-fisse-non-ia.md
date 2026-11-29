---
title: "Nei casi semplici abbiamo tolto l'IA"
description: "Perché in Relomatrix le domande con una risposta scritta nella legge passano da regole fisse legate all'articolo, e l'IA resta solo dove serve davvero."
date: "2026-11-29"
slug: "casi-semplici-regole-fisse-non-ia"
lang: "it"
author: "francesco-bonifazi"
tags: ["Come lavoriamo", "Fonti ufficiali", "Intelligenza artificiale"]
translationKey: "simple-cases-fixed-rules"
faq:
  - q: "Cosa sono le regole fisse in Relomatrix?"
    a: "Sono risposte a domande che la legge risolve in modo netto, scritte una volta sola, ognuna legata all'articolo e alla versione della fonte ufficiale da cui viene, e controllate in un secondo passaggio separato prima di essere usate."
  - q: "L'intelligenza artificiale non si usa più?"
    a: "Si usa ancora, ma solo per i casi che le regole fisse non coprono, e nel lavoro con gli studi solo quando il professionista la autorizza. In ogni caso, al cliente non arriva nulla senza la revisione di una persona."
draft: false
---

Quando una domanda ha una risposta scritta nella legge, non serve un'intelligenza artificiale per rispondere: serve la regola giusta, nella versione giusta, applicata ai fatti del cliente. Per questo in Relomatrix stiamo spostando i casi semplici su regole fisse, e lasciamo l'IA solo dove le regole non arrivano.

Lo scrivo perché è una scelta che va contro la moda del momento, e mi sembra giusto spiegare da dove nasce.

## Un esempio

Un pensionato inglese vuole trasferirsi in Italia e usare l'imposta sostitutiva del 7% sui redditi esteri. Una delle condizioni è trasferirsi in un Comune con non più di 30.000 abitanti, in una delle regioni o delle zone previste dall'articolo 24-ter del testo unico delle imposte sui redditi. Il limite è passato da 20.000 a 30.000 abitanti con l'[articolo 26 della legge 11 marzo 2026, n. 34](https://www.gazzettaufficiale.it/atto/serie_generale/caricaArticolo?art.codiceRedazionale=26G00050&art.dataPubblicazioneGazzetta=2026-03-23&art.flagTipoArticolo=0&art.idArticolo=26&art.idGruppo=6&art.idSottoArticolo=1&art.idSottoArticolo1=10&art.progressivo=0&art.versione=1); l'Agenzia delle Entrate ha chiarito altri aspetti del regime nella [risposta n. 218/2026](https://www.agenziaentrate.gov.it/portale/documents/20143/10443592/Risposta+n.+218_2026/3dd9e126-690b-7d4f-72da-ed7d2cf997fd).

Il Comune scelto rispetta il limite o no. Non c'è niente da interpretare, e un modello linguistico che "ragiona" su questa domanda può solo sbagliare, anche se raramente. Una regola fissa invece dà sempre la stessa risposta, e dice da quale articolo viene.

## Cosa abbiamo fatto

Abbiamo scritto oltre 700 regole di questo tipo sui corridoi che seguiamo. Ognuna è legata al suo articolo e alla versione della fonte da cui viene, ed è stata controllata in un secondo passaggio separato prima di entrare nel prodotto. Quando una fonte cambia, le regole che la citano tornano da verificare.

Quando una regola non si può scrivere, perché manca il testo ufficiale o perché la risposta dipende da una valutazione, la regola non c'è. In quel caso la bozza dice cosa manca invece di indovinare.

## Dove resta l'IA

L'IA resta utile dove le regole finiscono: casi con più Paesi, fatti insoliti, documenti da leggere. Nel lavoro con gli studi la useremo solo quando il professionista la autorizza con un pulsante, pratica per pratica. In ogni caso, al cliente non arriva nulla che una persona non abbia rivisto.

Non è la strada più veloce per mostrare una demo. Ma è quella che mi fa dormire la notte, e credo sia quella che un avvocato o un commercialista si aspetta da uno strumento che usa con i suoi clienti.

## FAQ

### Cosa sono le regole fisse in Relomatrix?

Sono risposte a domande che la legge risolve in modo netto, scritte una volta sola, ognuna legata all'articolo e alla versione della fonte ufficiale da cui viene, e controllate in un secondo passaggio separato prima di essere usate.

### L'intelligenza artificiale non si usa più?

Si usa ancora, ma solo per i casi che le regole fisse non coprono, e nel lavoro con gli studi solo quando il professionista la autorizza. In ogni caso, al cliente non arriva nulla senza la revisione di una persona.

## Fonti

* Gazzetta Ufficiale, [Legge 11 marzo 2026, n. 34, articolo 26](https://www.gazzettaufficiale.it/atto/serie_generale/caricaArticolo?art.codiceRedazionale=26G00050&art.dataPubblicazioneGazzetta=2026-03-23&art.flagTipoArticolo=0&art.idArticolo=26&art.idGruppo=6&art.idSottoArticolo=1&art.idSottoArticolo1=10&art.progressivo=0&art.versione=1)
* Agenzia delle Entrate, [Risposta n. 218/2026 sul regime del 7% per i pensionati esteri](https://www.agenziaentrate.gov.it/portale/documents/20143/10443592/Risposta+n.+218_2026/3dd9e126-690b-7d4f-72da-ed7d2cf997fd)
* Agenzia delle Entrate, [Regime opzionale per i pensionati esteri](https://www.agenziaentrate.gov.it/portale/schede/agevolazioni/regime-opzionale-per-i-pensionati-esteri-che-cose-cittadini)
