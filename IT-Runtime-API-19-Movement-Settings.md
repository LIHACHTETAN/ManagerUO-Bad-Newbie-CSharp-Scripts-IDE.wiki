[Українська](Runtime-API-19-Movement-Settings) · [Русский](RU-Runtime-API-19-Movement-Settings) · [English](EN-Runtime-API-19-Movement-Settings) · [Deutsch](DE-Runtime-API-19-Movement-Settings) · [Français](FR-Runtime-API-19-Movement-Settings) · [Italiano](IT-Runtime-API-19-Movement-Settings) · [Español](ES-Runtime-API-19-Movement-Settings) · [繁體中文](ZH-TW-Runtime-API-19-Movement-Settings) · [日本語](JA-Runtime-API-19-Movement-Settings) · [한국어](KO-Runtime-API-19-Movement-Settings)

# Runtime API — Impostazioni di movimento

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Ogni squadra apre una carta con firme C#, parametri e diversi esempi indipendenti.



<!-- PATHFINDING-INITIAL-SETTINGS -->
### Impostazioni iniziali del percorso

In un nuovo contesto di script, `UO.moveHeuristicMult()` vale `120` e `UO.moveTurnCost()` vale `14`. Un valore impostato esplicitamente dallo script viene mantenuto per i suoi successivi comandi di movimento. Il moltiplicatore `100` usa la normale stima della distanza con diagonali; un valore maggiore di solito velocizza la ricerca ma non garantisce il percorso più breve. Un valore minore può aumentare molto il tempo di calcolo. Il costo di svolta `0` elimina la penalità aggiuntiva per i cambi di direzione. Queste impostazioni riguardano la ricerca del percorso, non la velocità del personaggio o il limite `UO.LimitMove`.

```csharp
int previousHeuristic = (int)UO.moveHeuristicMult();
int previousTurnCost = (int)UO.moveTurnCost();
try
{
    UO.moveHeuristicMult(120);
    UO.moveTurnCost(14);
    UO.Print($"Heuristic: {UO.moveHeuristicMult()}, turn cost: {UO.moveTurnCost()}");
}
finally
{
    UO.moveHeuristicMult(previousHeuristic);
    UO.moveTurnCost(previousTurnCost);
}
```
<!-- /PATHFINDING-INITIAL-SETTINGS -->

<a id="api-uo-movecheckstamina"></a>
### [UO.moveCheckStamina](IT-UO-Topic-movement-Part-2#uo-movecheckstamina)

[Movimento](IT-UO-Topic-movement)

Resistenza minima per i comandi di movimento.


<a id="api-uo-moveopendoor"></a>
### [UO.moveOpenDoor](IT-UO-Topic-movement-Part-2#uo-moveopendoor)

[Movimento](IT-UO-Topic-movement)

Tentativi di aprire le porte nella direzione di marcia.


<a id="api-uo-movethroughcorner"></a>
### [UO.moveThroughCorner](IT-UO-Topic-movement-Part-2#uo-movethroughcorner)

[Movimento](IT-UO-Topic-movement)

Risoluzione della diagonale tra le celle con una cella laterale bloccata.


<a id="api-uo-movethroughnpc"></a>
### [UO.moveThroughNPC](IT-UO-Topic-movement-Part-2#uo-movethroughnpc)

[Movimento](IT-UO-Topic-movement)

Consentire tentativi di passaggio attraverso i personaggi.


<a id="api-uo-setwalkmounttimer"></a>
### [UO.SetWalkMountTimer](IT-UO-Topic-movement-Part-2#uo-setwalkmounttimer)

[Movimento](IT-UO-Topic-movement)

Imposta l'intervallo dei passi per camminare a cavallo. Utilizzare per rallentare intenzionalmente o tornare alla velocità standard. Con questo comando non puoi accelerare il movimento oltre il tempo standard.


<a id="api-uo-setwalkunmounttimer"></a>
### [UO.SetWalkUnmountTimer](IT-UO-Topic-movement-Part-2#uo-setwalkunmounttimer)

[Movimento](IT-UO-Topic-movement)

Imposta l'intervallo del passo di camminata. Utilizzare per rallentare intenzionalmente o tornare alla velocità standard. Con questo comando non puoi accelerare il movimento oltre il tempo standard.
<!-- EXECUTION-OWNERSHIP -->

## Stato di esecuzione e impostazioni di gioco

L’impostazione appartiene all’esecuzione corrente dello script. Ogni nuovo avvio copia una volta i valori indipendenti del motore/chat, non il Profile grafico. Il setter dello script non cambia la GUI o gli altri script già avviati. Oggetti con nome, tipi, gruppi di equipaggiamento, elenchi Ignore e valori globali mantengono intenzionalmente il proprio ambito condiviso documentato.

Un comando isolato della chat modifica il contesto persistente del motore. I comandi successivi leggono quel valore e le nuove esecuzioni lo copiano; quelle già attive mantengono i propri valori. L’automazione della chat ha un controller autonomo che continua dopo il ritorno del comando. L’automazione della GUI usa impostazioni separate.

La casella grafica C# IDE controlla l’editor, non l’esecuzione del motore. L’autorizzazione esplicita del modulo di sessione in Manager è un controllo separato.

[Stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings)
