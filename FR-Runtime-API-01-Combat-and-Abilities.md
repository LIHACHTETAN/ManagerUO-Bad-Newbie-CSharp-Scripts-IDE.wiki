[Українська](Runtime-API-01-Combat-and-Abilities) · [Русский](RU-Runtime-API-01-Combat-and-Abilities) · [English](EN-Runtime-API-01-Combat-and-Abilities) · [Deutsch](DE-Runtime-API-01-Combat-and-Abilities) · [Français](FR-Runtime-API-01-Combat-and-Abilities) · [Italiano](IT-Runtime-API-01-Combat-and-Abilities) · [Español](ES-Runtime-API-01-Combat-and-Abilities) · [繁體中文](ZH-TW-Runtime-API-01-Combat-and-Abilities) · [日本語](JA-Runtime-API-01-Combat-and-Abilities) · [한국어](KO-Runtime-API-01-Combat-and-Abilities)

# Runtime API - Combat et capacités

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Chaque équipe ouvre une carte avec des signatures C#, des paramètres et plusieurs exemples indépendants.

<a id="api-uo-attack"></a>
### [UO.Attack](FR-UO-Topic-combat#uo-attack)

[Combat](FR-UO-Topic-combat)

Dirige une demande d'attaque vers un serial spécifique. Convient lorsque la cible a déjà été sélectionnée par l'utilisateur ou trouvée par une autre équipe ; Il n’y a pas de recherche indépendante par vêtements/distance ici.


<a id="api-uo-attacknearest"></a>
### [UO.AttackNearest](FR-UO-Topic-combat#uo-attacknearest)

[Combat](FR-UO-Topic-combat)

Sélectionne une cible de combat appropriée et la transmet au gestionnaire d'attaque. Les filtres limitent les caractères acceptables ; personnalisé classMask définit la priorité de l'équipement et de la classe, le choix le plus proche au sein d'une classe.


<a id="api-uo-iswarmode"></a>
### [UO.IsWarMode](FR-UO-Topic-combat#uo-iswarmode)

[Combat](FR-UO-Topic-combat)

Vérifie la position de combat du mobile.


<a id="api-uo-lastattack"></a>
### [UO.LastAttack](FR-UO-Topic-combat#uo-lastattack)

[Combat](FR-UO-Topic-combat)

Lit serial de la dernière cible d'attaque.


<a id="api-uo-setwarmode"></a>
### [UO.SetWarMode](FR-UO-Topic-combat#uo-setwarmode)

[Combat](FR-UO-Topic-combat)

Demande le mode combat ou pacifique du personnage.


<a id="api-uo-warmode"></a>
### [UO.WarMode](FR-UO-Topic-combat#uo-warmode)

[Combat](FR-UO-Topic-combat)

Lit ou interroge le mode de combat du personnage.


<a id="api-uo-wartargetid"></a>
### [UO.WarTargetID](FR-UO-Topic-combat#uo-wartargetid)

[Combat](FR-UO-Topic-combat)

Lit serial de la dernière cible d'attaque.
