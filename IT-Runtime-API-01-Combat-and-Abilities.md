[Українська](Runtime-API-01-Combat-and-Abilities) · [Русский](RU-Runtime-API-01-Combat-and-Abilities) · [English](EN-Runtime-API-01-Combat-and-Abilities) · [Deutsch](DE-Runtime-API-01-Combat-and-Abilities) · [Français](FR-Runtime-API-01-Combat-and-Abilities) · [Italiano](IT-Runtime-API-01-Combat-and-Abilities) · [Español](ES-Runtime-API-01-Combat-and-Abilities) · [繁體中文](ZH-TW-Runtime-API-01-Combat-and-Abilities) · [日本語](JA-Runtime-API-01-Combat-and-Abilities) · [한국어](KO-Runtime-API-01-Combat-and-Abilities)

# Runtime API - Combattimento e abilità

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Ogni squadra apre una carta con firme C#, parametri e diversi esempi indipendenti.

<a id="api-uo-attack"></a>
### [UO.Attack](IT-UO-Topic-combat#uo-attack)

[Combattimento](IT-UO-Topic-combat)

Attacca un telefono cellulare con l'ObjID specificato.

<a id="api-uo-attacknearest"></a>
### [UO.AttackNearest](IT-UO-Topic-combat#uo-attacknearest)

[Combattimento](IT-UO-Topic-combat)

Seleziona un personaggio in base alla notorietà e ai filtri aggiuntivi: distanza, body, maxZ, più vicino, colore, classMask, aliveOnly, visibleOnly, quindi invia una richiesta di attacco. classMask seleziona le regole personalizzate per le attrezzature equipaggiate e la loro priorità; le regole vengono create tramite UO.SetClassMask. Valore restituito diverso da zero - selezionato serial; 0 - nessun bersaglio adatto. Supporta argomenti 1–9.

<a id="api-uo-iswarmode"></a>
### [UO.IsWarMode](IT-UO-Topic-combat#uo-iswarmode)

[Combattimento](IT-UO-Topic-combat)

true, se il personaggio o la creatura selezionata è in modalità combattimento; altrimenti false.

<a id="api-uo-lastattack"></a>
### [UO.LastAttack](IT-UO-Topic-combat#uo-lastattack)

[Combattimento](IT-UO-Topic-combat)

Restituisce il numero di serie (ID) dell'ultimo cellulare che il personaggio ha attaccato.

<a id="api-uo-setwarmode"></a>
### [UO.SetWarMode](IT-UO-Topic-combat#uo-setwarmode)

[Combattimento](IT-UO-Topic-combat)

Abilita o disabilita la modalità guerra del personaggio (posizione di combattimento).

<a id="api-uo-warmode"></a>
### [UO.WarMode](IT-UO-Topic-combat#uo-warmode)

[Combattimento](IT-UO-Topic-combat)

Attiva 1, disattiva 0 o attiva/disattiva la modalità di combattimento ribaltato.

<a id="api-uo-wartargetid"></a>
### [UO.WarTargetID](IT-UO-Topic-combat#uo-wartargetid)

[Combattimento](IT-UO-Topic-combat)

Restituisce serial (ID) dell'attuale bersaglio di combattimento (il cellulare che viene attualmente attaccato).
