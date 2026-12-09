---
name: Foundry War
tagline: Guerra ed economia per Foundry VTT
description: Modulo Foundry VTT v13 con pannello di guerra condiviso, classi e abilità personalizzabili, simulazione delle battaglie ed economia del forte, sincronizzati in tempo reale tra i client.
highlight: Progetto personale · sync in tempo reale
stack:
  - JavaScript
  - Node.js
  - GitHub Actions
languages: [JavaScript]
types: [API, game, tool]
priority: 2
status: active
---

## Contesto

In una campagna D&D giocata su Foundry VTT, la guerra e l'economia del forte finivano su fogli di calcolo e chat: il GM aggiornava, i giocatori chiedevano, e lo stato si perdeva tra un riavvio e l'altro. Volevo che il pannello di guerra, le classi, la simulazione delle battaglie e l'economia vivessero dentro Foundry, con lo stesso stato per tutti.

## Il mio ruolo

Progetto personale, scritto interamente da me: architettura, motore di simulazione, pannello, economia, validazione e release. Sono circa 6.900 righe di JavaScript senza nessuna dipendenza npm: circa 5.300 nel modulo che si installa e il resto nel simulatore e negli strumenti di validazione.

## Screenshot

<table>
  <tr>
    <td><img src="https://raw.githubusercontent.com/TechAle/foundryWar/main/docs/screenshots/guerra.png" alt="Simulazione della battaglia" width="430"></td>
    <td><img src="https://raw.githubusercontent.com/TechAle/foundryWar/main/docs/screenshots/economia.png" alt="Economia del forte" width="430"></td>
  </tr>
</table>

## Cosa fa

- **Pannello di guerra condiviso**: alleati e nemici, CR, HP, gruppo e abilità; i token si aggiungono dal Token HUD, con split del token per il GM.
- **Classi e abilità personalizzabili**: Taunt, Resistant, Buff/Debuff, Lucky, Evasive, Swarm, Fragile e Strong, gestite dal menu della scheda.
- **Simulazione battaglie**: motore puro, grafico degli esiti, tiro 0–100, distribuzione e applicazione delle perdite.
- **Economia del forte**: risorse, lavoratori, esercito, fortificazioni, macchine d'assalto, commercio, spedizioni e battaglie, con registro eventi condiviso.
- **Sync in tempo reale**: world setting più socket, log inclusi; i giocatori senza permessi passano la richiesta al GM.
- **Comandi**: `/war` e API per macro (`game.foundryWar.*`).

## Architettura

È un modulo Foundry VTT v13 senza build step: `module.json` dichiara un solo entry point ES module, `scripts/module.js`, che carica pannello, configurazione, classi, economia e motore di battaglia. Lo stato per unità vive nei flag dell'attore (`actor.flags["foundry-war"].war`), quello condiviso nella world setting; un socket propaga le modifiche a tutti i client.

Il motore delle battaglie è puro e vive in `scripts/battle-engine.js`; `sim/run.mjs` lo esegue da Node senza Foundry e genera un report HTML interattivo, con slider per truppe e CR, grafico delle probabilità e delle perdite medie. `tools/validate.mjs` controlla manifest, moduli ES, lingue e file dichiarati, mentre due workflow GitHub Actions eseguono il check a ogni push e pubblicano la release con `module.zip` e `module.json`.

## Scelte tecniche

- **Niente build step**: ES module nativi, così il modulo si installa dal manifest GitHub senza toolchain e senza `node_modules`.
- **World setting come fonte di verità**: un solo stato condiviso, niente merge di copie locali; il socket serve a propagare, non a tenere allineati duplicati.
- **Motore puro separato dalla UI**: la simulazione non importa nulla di Foundry, quindi si esegue da CLI e si può misurare. È la parte che mi ha dato più soddisfazione progettare.
- **Statistica invece di forza bruta**: conversioni CR in truppe effettive, jitter log-normale troncato, un parametro per il caos e uno per l'imprevedibilità dello scontro; sopra le 2.000 truppe la simulazione scala i due lati mantenendo i rapporti, per non generare decine di migliaia di round.
- **Release automatica**: un tag `v*` aggiorna versione e URL nel manifest, valida e pubblica lo zip, così l'installazione negli aggiornamenti di Foundry funziona senza passaggi manuali.

## Stato e limiti

Il modulo è attivo e alla versione 0.17.0, installabile da GitHub Releases su Foundry VTT v13 (verificato su 13.351). Funzionano pannello, classi, economia, simulazione e sincronizzazione, con interfaccia in italiano e inglese.

I limiti sono quelli di Foundry: serve il GM per le modifiche condivise e il modulo è pensato per la campagna, non per un uso generico. La validazione controlla struttura e manifest, ma la logica di gioco non ha test automatici: il motore è coperto dalle simulazioni, il resto è verificato giocando.
