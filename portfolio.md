---
name: Foundry War
tagline: Un modulo Foundry con stato condiviso in tempo reale
description: Modulo per Foundry VTT con pannello condiviso, economia del forte e simulazione delle battaglie sincronizzati su tutti i client. 6.900 righe di JavaScript senza dipendenze, con il motore di simulazione separato dall'interfaccia.
highlight: Stato condiviso · 6.900 righe · zero dipendenze
stack:
  linguaggi: [JavaScript]
  backend: [Node.js]
  devops: [GitHub Actions]
types: [api, game, tool]
priority: 3
status: active
start_date: 2026-11
end_date:
---

Più client che modificano gli stessi dati e un solo stato che deve restare coerente, senza copie locali da riconciliare.

## Contesto

Foundry VTT è una piattaforma collaborativa per giochi di ruolo online: chi arbitra la partita (il master) e i giocatori vedono la stessa mappa, gli stessi personaggi e lo stesso stato, ognuno dal proprio computer. Nella mia campagna, cioè la partita continuativa che portiamo avanti da mesi, la guerra e l'economia del forte vivevano fuori, su fogli di calcolo e chat: il master aggiornava, i giocatori chiedevano, e lo stato si perdeva tra un riavvio e l'altro.

Ho scritto un modulo che porta quello stato dentro la piattaforma, uguale per tutti. Il problema tecnico è lo stesso di molte applicazioni collaborative: più client che modificano gli stessi dati, un solo stato che deve restare coerente, e nessuna copia locale da riconciliare.

## Il mio ruolo

Progetto personale, scritto interamente da me: architettura, motore di simulazione, interfaccia, economia, validazione e release. Sono circa 6.900 righe di JavaScript senza nessuna dipendenza npm. Lo usiamo ogni settimana nella campagna per cui l'ho scritto.

## Screenshot

<table>
  <tr>
    <td><img src="https://raw.githubusercontent.com/TechAle/foundryWar/main/docs/screenshots/guerra.png" alt="Simulazione della battaglia" width="430"></td>
    <td><img src="https://raw.githubusercontent.com/TechAle/foundryWar/main/docs/screenshots/economia.png" alt="Economia del forte" width="430"></td>
  </tr>
</table>

## Cosa fa

- **Pannello condiviso**: alleati e nemici, ognuno con la sua forza (CR, il grado di sfida) e la sua vita (punti ferita), più il gruppo di appartenenza e le abilità; tutto aggiornato in tempo reale per tutti. Le unità si aggiungono da quella sulla mappa, e il master può dividere un gruppo in due.
- **Gruppi e abilità**: ogni unità può appartenere a un gruppo, per esempio comandante o arciere, e avere abilità con un effetto in combattimento, come Taunt (attira gli attacchi su di sé), Resistant (subisce meno danni) o Swarm (combatte in massa). Si configurano da un menu.
- **Simulazione delle battaglie**: il motore calcola l'esito di uno scontro tra due schieramenti, con probabilità di vittoria, perdite medie e distribuzione dei possibili risultati in un grafico.
- **Economia del forte**: risorse come cibo, legna e minerali, lavoratori, esercito, fortificazioni, commercio, spedizioni e battaglie, con un registro degli eventi condiviso.
- **Sincronizzazione**: un solo stato sul master, e le modifiche arrivano agli altri client tramite socket, log compresi; chi non ha i permessi inoltra la richiesta al master invece di scrivere.
- **Comandi**: `/war` in chat e API per le macro, cioè piccoli script che automatizzano le azioni ricorrenti.

## Architettura

È un modulo senza build step: un manifest dichiara un solo entry point ES module che carica pannello, configurazione, classi, economia e motore di battaglia. Lo stato delle singole unità vive nella scheda del personaggio o del mostro, quello condiviso in un'impostazione di mondo, cioè lo stato unico della campagna; un socket propaga le modifiche a tutti i client.

Il motore delle battaglie è puro e non importa nulla della piattaforma: si esegue da Node con un runner che genera un report HTML interattivo, con slider per truppe e CR, grafico delle probabilità e delle perdite medie. Uno script di validazione controlla manifest, moduli ES, lingue e file dichiarati, mentre due workflow di integrazione continua eseguono i controlli a ogni push e pubblicano la release con l'archivio installabile.

## Scelte tecniche

- **Un solo stato condiviso**: niente copie locali da fondere. Il socket propaga le modifiche, non tiene allineati duplicati, e questo elimina alla radice la classe di bug più fastidiosa in un'applicazione collaborativa.
- **Motore puro separato dall'interfaccia**: la simulazione non dipende dalla piattaforma, quindi si esegue da riga di comando e si può misurare. È la scelta che mi ha dato più soddisfazione, perché ha trasformato una funzione dell'interfaccia in qualcosa di verificabile.
- **Niente build step**: moduli ES nativi, così l'installazione non richiede toolchain né `node_modules`, e chi scarica il modulo non deve compilare niente.
- **Statistica invece di forza bruta**: ogni unità pesa nel calcolo in base a quanto è forte, quindi un mostro di grado alto vale più soldati semplici; due parametri regolano il caos e l'imprevedibilità dello scontro. Sopra le 2.000 truppe la simulazione scala i due lati mantenendo i rapporti, per non generare decine di migliaia di round, cioè di turni di combattimento.
- **Release automatica**: un tag aggiorna versione e URL nel manifest, valida e pubblica l'archivio, così gli aggiornamenti funzionano senza passaggi manuali.

## Stato e limiti

Il modulo è attivo e alla versione 0.17.0, installabile da GitHub Releases su Foundry VTT v13 (verificato su 13.351). Funzionano pannello, classi, economia, simulazione e sincronizzazione, con interfaccia in italiano e inglese.

I limiti sono quelli di un progetto personale per la mia campagna: serve il master per le modifiche condivise e non è pensato per un uso generico o commerciale. La validazione controlla struttura e manifest, ma la logica di gioco non ha test automatici: il motore è coperto dalle simulazioni, il resto è verificato giocando.
