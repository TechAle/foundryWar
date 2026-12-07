# Armata — solo le unità indicate

Nessuna unità inventata. Nessuna ricarica: ogni abilità ha una **condizione**
e un **effetto** scritto. Il toggle si accende quando la condizione è vera.

Formato: `tipo +valore` · **Nome** — *Condizione:* ... *Effetto:* ...

---

## Nucleo — 10 truppe

### Skeleton Warrior — CR 2
- `buffSelf +2` + `fragile` · **Reckless Attack** — *Condizione:* dichiarata prima dell'attacco. *Effetto:* +2 CR, ma perde il doppio delle truppe (fragile).
- `undeadFortitude` · **Undead Fortitude** — *Condizione:* toggle attivo se c'è uno scheletro alleato entro 10 ft. *Effetto:* quando l'unità scende a 0, tira 1d6; con 4+ resta a 1 truppa.
- `swarm` — *Condizione:* 5 / 3 / 2 / 1 truppe. *Effetto:* CR dimezzato a ogni soglia.

### Skeleton Archer — CR 1/2
- `buffSelf +1` · **Long Shot** — *Condizione:* il bersaglio è oltre 60 ft. *Effetto:* +1 CR.
- `buffSelf +3` · **Close Shot** — *Condizione:* il bersaglio è tra 10 e 60 ft. *Effetto:* +3 CR (sostituisce Long Shot).
- `debuffEnemies -1` · **Pinning Arrow** — *Condizione:* l'arciere ha colpito un'unità in questo turno. *Effetto:* quella unità -1 CR fino a fine turno.
- `undeadFortitude` · **Undead Fortitude** — *Condizione:* toggle attivo se c'è uno scheletro alleato entro 10 ft. *Effetto:* quando l'unità scende a 0, tira 1d6; con 4+ resta a 1 truppa.
- `swarm`.

### Skeleton Assassin — CR 1
- `buffSelf +4` · **Ambush** — *Condizione:* non è stato visto da nessun nemico e non si è mosso. *Effetto:* +4 CR.
- `evasive` · **Evasive** — *Condizione:* era nascosto. *Effetto:* dimezza le perdite.
- `[regola]` · **Shadow Step** — *Condizione:* viene scoperto e c'è un'area in ombra entro 15 ft. *Effetto:* si teletrasporta lì e torna nascosto.
- `undeadFortitude` · **Undead Fortitude** — *Condizione:* toggle attivo se c'è uno scheletro alleato entro 10 ft. *Effetto:* quando l'unità scende a 0, tira 1d6; con 4+ resta a 1 truppa.

### Skeleton Tank — CR 1
- `taunt` · **Provocazione** — *Condizione:* è in prima linea con almeno un alleato dietro di lui. *Effetto:* i nemici sono costretti a colpirlo (vulnerabilità ×2).
- `resistant` · **Resistenza** — *Condizione:* sempre. *Effetto:* dimezza le perdite (compensa la provocazione).
- `buffSelf +1` · **Solidificazione** — *Condizione:* non si muove in questo turno. *Effetto:* +1 CR, ma non può muoversi.
- `undeadFortitude` · **Undead Fortitude** — *Condizione:* toggle attivo se c'è uno scheletro alleato entro 10 ft. *Effetto:* quando l'unità scende a 0, tira 1d6; con 4+ resta a 1 truppa.
- `swarm`.

---

## Forti ma comuni — 5 truppe

### Warhorse Skeleton — CR 2
- `buffSelf +3` · **Gallop** — *Condizione:* si è mosso di almeno 40 ft in linea retta verso un nemico in questo turno. *Effetto:* +3 CR fino a fine turno.
- `buffSelf +1` · **Trample** — *Condizione:* ha attraversato la casella di un nemico. *Effetto:* +1 CR e quel nemico -1 CR per 1 turno.
- `[regola]` · **Ride-by** — *Condizione:* dopo l'attacco ha spazio libero. *Effetto:* si muove di 20 ft senza attacchi di opportunità.
- `swarm`.

### Dwarf Skeleton — CR 2
- `resistant` · **Stubborn** — *Condizione:* sempre. *Effetto:* dimezza le perdite.
- `buffSelf +1` · **Axe** — *Condizione:* è in mischia con almeno un nemico. *Effetto:* +1 CR.
- `[regola]` · **Barricade** — *Condizione:* non si è mosso. *Effetto:* 2 caselle adiacenti diventano terreno difficile.
- `swarm`.

### Flaming Skeleton — CR 3
- `debuffEnemies -1` · **Fire Aura** — *Condizione:* un nemico gli è adiacente. *Effetto:* quel nemico -1 CR.
- `strong` · **Death Burst** — *Condizione:* l'unità scende a 0. *Effetto:* l'unità che l'ha uccisa subisce perdite extra (tratta quell'attacco come `strong`).
- `fragile` · **Volatile** — *Condizione:* sempre. *Effetto:* perde il doppio delle truppe.
- `[regola]` · **Cinder Zone** — *Condizione:* l'unità muore. *Effetto:* l'area di 10 ft è terreno difficile per 2 turni; chi vi entra -1 CR.
- `swarm`.

### Giant Shark Skeleton — CR 4
- `buffSelf +3` · **Predator** — *Condizione:* si trova in acqua. *Effetto:* +3 CR.
- `buffSelf -2` · **Out of Water** — *Condizione:* si trova a terra. *Effetto:* -2 CR.
- `buffSelf +2` · **Blood Frenzy** — *Condizione:* il bersaglio ha meno della metà delle truppe. *Effetto:* +2 CR.
- `[regola]` · **Bone Tide** — *Condizione:* è in acqua. *Effetto:* 3 caselle attorno a lui sono terreno difficile.
- `swarm`.

### Thunderbeast Skeleton — CR 4
- `debuffEnemies -1` · **Roar** — *Condizione:* almeno un nemico entro 30 ft. *Effetto:* quei nemici -1 CR fino a fine turno.
- `buffSelf +2` · **Thunder Charge** — *Condizione:* ha caricato in questo turno. *Effetto:* +2 CR.
- `[regola]` · **Shockwave** — *Condizione:* ha caricato e ci sono nemici adiacenti. *Effetto:* quelli adiacenti -1 CR e vengono spinti di 10 ft.
- `[regola]` · **Storm Hide** — *Condizione:* viene attaccato a distanza. *Effetto:* quell'attacco ha -1 CR.
- `swarm`.

### Strahd Skeleton — CR 4
- `buffSelf +2` · **Lord of the Night** — *Condizione:* è notte o l'unità è in oscurità. *Effetto:* +2 CR.
- `debuffEnemies -1` · **Presence** — *Condizione:* ci sono nemici entro 30 ft. *Effetto:* -1 CR.
- `lucky 1d4` · **Regeneration** — *Condizione:* non ha subito danni in questo turno. *Effetto:* tira 1d4 e riduci le perdite subite di quel valore.
- `[regola]` · **Charm** — *Condizione:* un'unità nemica è a portata e non è ancora charmata. *Effetto:* attacca i suoi alleati per 1 turno.
- `[regola]` · **Misty Escape** — *Condizione:* scende a 0 e c'è nebbia o ombra entro 10 ft. *Effetto:* torna con 1 truppa.
- `swarm`.

---

## Mini boss — 1 truppa

### Giant Skeleton — CR 9
- `buffSelf +2` · **Huge** — *Condizione:* il bersaglio è di taglia inferiore. *Effetto:* +2 CR.
- `resistant` · **Massive Bones** — *Condizione:* sempre. *Effetto:* dimezza le perdite.
- `[regola]` · **Bone Sweep** — *Condizione:* almeno 2 nemici adiacenti. *Effetto:* colpisce tutti gli adiacenti (usa `strong` quel turno).
- `[regola]` · **Seismic Step** — *Condizione:* si muove. *Effetto:* le caselle attraversate sono terreno difficile per 1 turno.
- `buffSelf -1` · **Slow** — *Condizione:* deve caricare. *Effetto:* -1 CR.

### Balgura — CR 10
- `buffSelf +2` · **Reckless** — *Condizione:* sotto metà truppe. *Effetto:* +2 CR.
- `buffSelf +1` · **Claws** — *Condizione:* è in mischia. *Effetto:* +1 CR.
- `resistant` · **Demonic Hide** — *Condizione:* sempre. *Effetto:* dimezza le perdite.
- `[regola]` · **Leap** — *Condizione:* c'è un punto libero entro 30 ft. *Effetto:* salta lì; se atterra adiacente a un nemico ha +3 CR quel turno.
- `[regola]` · **Entangle** — *Condizione:* c'è vegetazione o terreno naturale. *Effetto:* area 15 ft, terreno difficile e -1 CR a chi vi entra.

### Frost Giant Skeleton — CR 11
- `debuffEnemies -1` · **Chilling Aura** — *Condizione:* nemici entro 20 ft. *Effetto:* -1 CR.
- `resistant` · **Ice Bones** — *Condizione:* sempre. *Effetto:* dimezza le perdite.
- `buffSelf +2` · **Hunt the Slowed** — *Condizione:* il bersaglio è rallentato (Grease, ghiaccio, terreno difficile). *Effetto:* +2 CR.
- `[regola]` · **Black Ice** — *Condizione:* l'unità è ferma. *Effetto:* area 20 ft attorno a sé, terreno difficile; chi vi termina il turno -1 CR.
- `[regola]` · **Frozen Death** — *Condizione:* muore. *Effetto:* il ghiaccio resta 1 turno in più.

---

## Boss / generali — 1 truppa

### Minotaur Skeleton — CR 12
- `buffSelf +4` · **Charge** — *Condizione:* si è mosso di 20+ ft in linea retta verso un nemico. *Effetto:* +4 CR.
- `[regola]` · **Gore** — *Condizione:* la carica colpisce. *Effetto:* bersaglio spinto di 10 ft e -2 CR per 1 turno.
- `debuffEnemies -1` · **Labyrinth** — *Condizione:* nemici entro 30 ft. *Effetto:* -1 CR e non possono ritirarsi.
- `buffSelf +2` · **Frenzy** — *Condizione:* sotto metà truppe. *Effetto:* +2 CR.
- `[regola]` · **Relentless** — *Condizione:* scende a 0 e c'è un alleato scheletro entro 30 ft. *Effetto:* torna con 1 truppa.

### Dinosaur Skeleton — CR 13
- `debuffEnemies -2` · **Ash Breath** — *Condizione:* nemici entro 30 ft davanti a lui. *Effetto:* -2 CR per 1 turno.
- `buffSelf +3` · **Charge** — *Condizione:* carica di 20+ ft. *Effetto:* +3 CR.
- `resistant` · **Ancient Bones** — *Condizione:* sempre. *Effetto:* dimezza le perdite.
- `[regola]` · **Terror** — *Condizione:* nemici entro 60 ft. *Effetto:* -1 CR.
- `[regola]` · **Ash Desert** — *Condizione:* usa Ash Breath. *Effetto:* area 30 ft per 2 turni, terreno difficile e -1 CR a chi vi termina il turno.
- `[regola]` · **Swallow** — *Condizione:* la carica colpisce un'unità con meno truppe. *Effetto:* la rimuove per 1 turno; torna con metà truppe.

### Incomplete Dragon Skeleton — CR 13
- `debuffEnemies -2` · **Incomplete Breath** — *Condizione:* nemici entro 30 ft. *Effetto:* -2 CR per 1 turno.
- `debuffEnemies -1` · **Frightful Presence** — *Condizione:* nemici entro 60 ft che non l'hanno ancora visto. *Effetto:* -1 CR.
- `evasive` · **Flight** — *Condizione:* si muove in volo. *Effetto:* dimezza le perdite.
- `resistant` · **Dragon Bones** — *Condizione:* sempre. *Effetto:* dimezza le perdite.
- `[regola]` · **Wing Attack** — *Condizione:* nemici adiacenti dopo un volo. *Effetto:* spinti di 15 ft e -1 CR.
- `[regola]` · **Broken Roar** — *Condizione:* sotto metà truppe. *Effetto:* +3 CR.

### Storm Giant Skeleton — CR 14
- `debuffEnemies -2` · **Storm Aura** — *Condizione:* nemici entro 60 ft. *Effetto:* -2 CR.
- `buffAllies +1` · **General** — *Condizione:* sempre. *Effetto:* tutte le unità alleate +1 CR.
- `resistant` · **Storm Skin** — *Condizione:* sempre. *Effetto:* dimezza le perdite.
- `buffSelf +2` · **Lightning** — *Condizione:* il bersaglio è in formazione (2+ unità adiacenti). *Effetto:* +2 CR.
- `[regola]` · **Eye of the Storm** — *Condizione:* l'unità non si muove. *Effetto:* area 20 ft, alleati +1 CR, attacchi a distanza nemici -1 CR.
- `[regola]` · **Thunderbolt** — *Condizione:* 2+ nemici in linea entro 60 ft. *Effetto:* linea 60 ft, quelli sulla linea -2 CR per 1 turno.
