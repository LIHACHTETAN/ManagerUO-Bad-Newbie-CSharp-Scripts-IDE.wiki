[Українська](Runtime-API-01-Combat-and-Abilities) · [Русский](RU-Runtime-API-01-Combat-and-Abilities) · [English](EN-Runtime-API-01-Combat-and-Abilities) · [Deutsch](DE-Runtime-API-01-Combat-and-Abilities) · [Français](FR-Runtime-API-01-Combat-and-Abilities) · [Italiano](IT-Runtime-API-01-Combat-and-Abilities) · [Español](ES-Runtime-API-01-Combat-and-Abilities) · [繁體中文](ZH-TW-Runtime-API-01-Combat-and-Abilities) · [日本語](JA-Runtime-API-01-Combat-and-Abilities) · [한국어](KO-Runtime-API-01-Combat-and-Abilities)

# Runtime API - Combattimento e abilità

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Ogni squadra apre una carta con firme C#, parametri e diversi esempi indipendenti.

<a id="api-uo-attack"></a>
### [UO.Attack](IT-UO-Topic-combat#uo-attack)

[Combattimento](IT-UO-Topic-combat)

Dirige una richiesta di attacco a uno specifico serial. Adatto quando il bersaglio è già stato selezionato dall'utente o trovato da un'altra squadra; Qui non esiste una ricerca indipendente per abbigliamento/distanza.


<a id="api-uo-attacknearest"></a>
### [UO.AttackNearest](IT-UO-Topic-combat#uo-attacknearest)

[Combattimento](IT-UO-Topic-combat)

Seleziona un bersaglio di combattimento adatto e lo passa al gestore dell'attacco. I filtri limitano i caratteri accettabili; personalizzato classMask imposta la priorità dell'attrezzatura e della classe, la scelta più vicina all'interno di una classe.


<a id="api-uo-iswarmode"></a>
### [UO.IsWarMode](IT-UO-Topic-combat#uo-iswarmode)

[Combattimento](IT-UO-Topic-combat)

Controlla la posizione di combattimento mobile.


<a id="api-uo-lastattack"></a>
### [UO.LastAttack](IT-UO-Topic-combat#uo-lastattack)

[Combattimento](IT-UO-Topic-combat)

Legge serial dell'ultimo bersaglio dell'attacco.


<a id="api-uo-setwarmode"></a>
### [UO.SetWarMode](IT-UO-Topic-combat#uo-setwarmode)

[Combattimento](IT-UO-Topic-combat)

Richiede la modalità di combattimento o pacifica del personaggio.


<a id="api-uo-warmode"></a>
### [UO.WarMode](IT-UO-Topic-combat#uo-warmode)

[Combattimento](IT-UO-Topic-combat)

Legge o interroga la modalità di combattimento del personaggio.


<a id="api-uo-wartargetid"></a>
### [UO.WarTargetID](IT-UO-Topic-combat#uo-wartargetid)

[Combattimento](IT-UO-Topic-combat)

Legge serial dell'ultimo bersaglio dell'attacco.
