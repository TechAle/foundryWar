---
name: Foundry War
tagline: Guerra ed economia per Foundry VTT
description: Modulo Foundry VTT v13 con pannello di guerra condiviso, classi e abilità personalizzabili, simulazione delle battaglie ed economia del forte, sincronizzati in tempo reale tra i client.
highlight: Foundry VTT v13 · sync in tempo reale
stack:
  - JavaScript
  - Foundry VTT
  - HTML
  - CSS
  - Node.js
  - GitHub Actions
types: [frontend, game, tool]
priority: 2
status: active
---

## Contesto

In una campagna D&D giocata su Foundry VTT, la guerra e l'economia del forte finivano su fogli di calcolo e chat: il GM aggiornava, i giocatori chiedevano, e lo stato si perdeva tra un riavvio e l'altro. Volevo che il pannello di guerra, le classi, la simulazione delle battaglie e l'economia vivessero dentro Foundry, con lo stesso stato per tutti.

## Cosa fa

- **Pannello di guerra condiviso**: alleati e nemici, CR, HP, gruppo e abilità; i token si aggiungono dal Token HUD, con split del token per il GM.
- **Classi e abilità personalizzabili**: Taunt, Resistant, Buff/Debuff, Lucky, Evasive, Swarm, Fragile e Strong, gestite dal menu della scheda.
- **Simulazione battaglie**: motore puro, grafico degli esiti, tiro 0–100, distribuzione e applicazione delle perdite.
- **Economia del forte**: risorse, lavoratori, esercito, fortificazioni, macchine d'assalto, commercio, spedizioni e battaglie, con registro eventi condiviso.
- **Sync in tempo reale**: world setting + socket, log inclusi; i giocatori senza permessi passano la richiesta al GM.
- **Comandi**: `/war` e API per macro (`game.foundryWar.*`).

## Architettura

È un modulo Foundry VTT v13 senza build step: `module.json` dichiara un solo entry point ES module, `scripts/module.js`, che carica pannello, configurazione, classi, economia e motore di battaglia. Lo stato per unità vive nei flag dell'attore (`actor.flags["foundry-war"].war`), quello condiviso nella world setting; un socket propaga le modifiche a tutti i client.

Il motore delle battaglie è puro e vive in `scripts/battle-engine.js`; `sim/run.mjs` lo esegue da Node senza Foundry, con parametri per CR, truppe, caos, compressione e swing. `tools/validate.mjs` controlla il modulo, mentre due workflow GitHub Actions eseguono il check e pubblicano la release con `module.zip` e `module.json`.

## Scelte tecniche

- **Niente build step**: ES module nativi, così il modulo si installa dal manifest GitHub senza toolchain.
- **World setting come fonte di verità**: un solo stato condiviso, niente merge di copie locali.
- **Socket per il realtime**: il GM resta l'unico che scrive quando serve; i giocatori inoltrano la richiesta.
- **Motore puro separato dalla UI**: la simulazione si testa e si esegue da CLI, senza Foundry.
- **Release automatica**: GitHub Actions valida e pubblica `module.json` e `module.zip`.

## Stato e limiti

Funzionano pannello, classi, economia, simulazione e sync; il modulo è installabile da GitHub Releases su Foundry VTT v13 (verificato su 13.351). I limiti sono quelli di Foundry: serve il GM per le modifiche condivise e il modulo è pensato per la campagna, non per un uso generico. I prossimi passi sono più test sul motore e una UI più compatta su schermi piccoli.
