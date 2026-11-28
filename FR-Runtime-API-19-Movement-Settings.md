[Українська](Runtime-API-19-Movement-Settings) · [Русский](RU-Runtime-API-19-Movement-Settings) · [English](EN-Runtime-API-19-Movement-Settings) · [Deutsch](DE-Runtime-API-19-Movement-Settings) · [Français](FR-Runtime-API-19-Movement-Settings) · [Italiano](IT-Runtime-API-19-Movement-Settings) · [Español](ES-Runtime-API-19-Movement-Settings) · [繁體中文](ZH-TW-Runtime-API-19-Movement-Settings) · [日本語](JA-Runtime-API-19-Movement-Settings) · [한국어](KO-Runtime-API-19-Movement-Settings)

# Runtime API — Paramètres de mouvement

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Chaque équipe ouvre une carte avec des signatures C#, des paramètres et plusieurs exemples indépendants.



<!-- PATHFINDING-INITIAL-SETTINGS -->
### Réglages initiaux de recherche de chemin

Dans un nouveau contexte de script, `UO.moveHeuristicMult()` vaut `120` et `UO.moveTurnCost()` vaut `14`. Une valeur explicitement définie par le script est conservée pour ses commandes de déplacement suivantes. Le multiplicateur `100` utilise l’estimation habituelle incluant les diagonales ; une valeur supérieure accélère généralement la recherche sans garantir le chemin le plus court. Une valeur inférieure peut fortement augmenter le temps de calcul. Le coût de virage `0` supprime la pénalité supplémentaire des changements de direction. Ces réglages concernent la recherche du chemin, pas la vitesse du personnage ni la limite `UO.LimitMove`.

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
### [UO.moveCheckStamina](FR-UO-Topic-movement-Part-2#uo-movecheckstamina)

[Mouvement](FR-UO-Topic-movement)

Endurance minimale pour les commandes de mouvement.


<a id="api-uo-moveopendoor"></a>
### [UO.moveOpenDoor](FR-UO-Topic-movement-Part-2#uo-moveopendoor)

[Mouvement](FR-UO-Topic-movement)

Tentatives d'ouvrir les portes dans le sens de la marche.


<a id="api-uo-movethroughcorner"></a>
### [UO.moveThroughCorner](FR-UO-Topic-movement-Part-2#uo-movethroughcorner)

[Mouvement](FR-UO-Topic-movement)

Résolution de la diagonale entre les cellules avec une cellule latérale bloquée.


<a id="api-uo-movethroughnpc"></a>
### [UO.moveThroughNPC](FR-UO-Topic-movement-Part-2#uo-movethroughnpc)

[Mouvement](FR-UO-Topic-movement)

Autoriser les tentatives de passage à travers les personnages.


<a id="api-uo-setwalkmounttimer"></a>
### [UO.SetWalkMountTimer](FR-UO-Topic-movement-Part-2#uo-setwalkmounttimer)

[Mouvement](FR-UO-Topic-movement)

Définit l'intervalle de pas pour la marche à cheval. Utilisez-le pour ralentir intentionnellement ou revenir à la vitesse standard. Vous ne pouvez pas accélérer le mouvement au-delà du tempo standard avec cette commande.


<a id="api-uo-setwalkunmounttimer"></a>
### [UO.SetWalkUnmountTimer](FR-UO-Topic-movement-Part-2#uo-setwalkunmounttimer)

[Mouvement](FR-UO-Topic-movement)

Définit l'intervalle de pas de marche. Utilisez-le pour ralentir intentionnellement ou revenir à la vitesse standard. Vous ne pouvez pas accélérer le mouvement au-delà du tempo standard avec cette commande.
<!-- EXECUTION-OWNERSHIP -->

## État d’exécution et paramètres de jeu

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

La case C# IDE graphique commande l’éditeur et non l’exécution du moteur. L’autorisation explicite du module d’une session dans Manager est un contrôle distinct.

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings)
