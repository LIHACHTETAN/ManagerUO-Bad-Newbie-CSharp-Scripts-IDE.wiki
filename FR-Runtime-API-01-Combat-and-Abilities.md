[Українська](Runtime-API-01-Combat-and-Abilities) · [Русский](RU-Runtime-API-01-Combat-and-Abilities) · [English](EN-Runtime-API-01-Combat-and-Abilities) · [Deutsch](DE-Runtime-API-01-Combat-and-Abilities) · [Français](FR-Runtime-API-01-Combat-and-Abilities) · [Italiano](IT-Runtime-API-01-Combat-and-Abilities) · [Español](ES-Runtime-API-01-Combat-and-Abilities) · [繁體中文](ZH-TW-Runtime-API-01-Combat-and-Abilities) · [日本語](JA-Runtime-API-01-Combat-and-Abilities) · [한국어](KO-Runtime-API-01-Combat-and-Abilities)

# Runtime API - Combat et capacités

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Chaque équipe ouvre une carte avec des signatures C#, des paramètres et plusieurs exemples indépendants.

<a id="api-uo-attack"></a>
### [UO.Attack](FR-API-UO-Attack)

[Combat](FR-UO-Topic-combat)

Attaque un téléphone mobile avec l'ObjID spécifié.

<a id="api-uo-attacknearest"></a>
### [UO.AttackNearest](FR-API-UO-AttackNearest)

[Combat](FR-UO-Topic-combat)

Sélectionne un personnage par notoriété et filtres supplémentaires distance, body, maxZ, le plus proche, couleur, classMask, aliveOnly, visibleOnly, puis envoie une demande d'attaque. classMask sélectionne les règles personnalisées pour les équipements équipés et leur priorité ; les règles sont créées via UO.SetClassMask. Valeur de retour non nulle - sélectionné serial ; 0 - aucune cible appropriée. Prend en charge les arguments 1–9.

<a id="api-uo-iswarmode"></a>
### [UO.IsWarMode](FR-API-UO-IsWarMode)

[Combat](FR-UO-Topic-combat)

true, si le personnage ou la créature sélectionné est en mode combat ; sinon false.

<a id="api-uo-lastattack"></a>
### [UO.LastAttack](FR-API-UO-LastAttack)

[Combat](FR-UO-Topic-combat)

Renvoie le numéro de série (ID) du dernier mobile attaqué par le personnage.

<a id="api-uo-setwarmode"></a>
### [UO.SetWarMode](FR-API-UO-SetWarMode)

[Combat](FR-UO-Topic-combat)

Active ou désactive le mode guerre du personnage (position de combat).

<a id="api-uo-warmode"></a>
### [UO.WarMode](FR-API-UO-WarMode)

[Combat](FR-UO-Topic-combat)

Active 1, désactive 0 ou active le mode de combat inversé.

<a id="api-uo-wartargetid"></a>
### [UO.WarTargetID](FR-API-UO-WarTargetID)

[Combat](FR-UO-Topic-combat)

Renvoie serial (ID) de la cible de combat actuelle (le mobile qui est actuellement attaqué).
