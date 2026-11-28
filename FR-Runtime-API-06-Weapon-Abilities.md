[Українська](Runtime-API-06-Weapon-Abilities) · [Русский](RU-Runtime-API-06-Weapon-Abilities) · [English](EN-Runtime-API-06-Weapon-Abilities) · [Deutsch](DE-Runtime-API-06-Weapon-Abilities) · [Français](FR-Runtime-API-06-Weapon-Abilities) · [Italiano](IT-Runtime-API-06-Weapon-Abilities) · [Español](ES-Runtime-API-06-Weapon-Abilities) · [繁體中文](ZH-TW-Runtime-API-06-Weapon-Abilities) · [日本語](JA-Runtime-API-06-Weapon-Abilities) · [한국어](KO-Runtime-API-06-Weapon-Abilities)

# Runtime API - Capacités des armes

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Chaque équipe ouvre une carte avec des signatures C#, des paramètres et plusieurs exemples indépendants.

<a id="api-uo-getabilityid"></a>
### [UO.GetAbilityID](FR-UO-Topic-combat#uo-getabilityid)

[Combat](FR-UO-Topic-combat)

Résout un nom de capacité d'arme ou une chaîne numérique dans le répertoire client ID.


<a id="api-uo-getabilityname"></a>
### [UO.GetAbilityName](FR-UO-Topic-combat#uo-getabilityname)

[Combat](FR-UO-Topic-combat)

Renvoie le nom de la capacité d'une arme depuis son répertoire ID.


<a id="api-uo-getactiveability"></a>
### [UO.GetActiveAbility](FR-UO-Topic-combat#uo-getactiveability)

[Combat](FR-UO-Topic-combat)

Lit le nom de la capacité de combat activée de votre personnage.


<a id="api-uo-getweaponabilities"></a>
### [UO.GetWeaponAbilities](FR-UO-Topic-combat#uo-getweaponabilities)

[Combat](FR-UO-Topic-combat)

Bridge lit Player.Abilities, applique ((byte)valeur & 0x7F), stocke ID positif dans l'ordre d'origine.


<a id="api-uo-useability"></a>
### [UO.UseAbility](FR-UO-Topic-combat#uo-useability)

[Combat](FR-UO-Topic-combat)

Demande la capacité disponible pour l’arme actuelle.


<a id="api-uo-useprimaryability"></a>
### [UO.UsePrimaryAbility](FR-UO-Topic-combat#uo-useprimaryability)

[Combat](FR-UO-Topic-combat)

Invoque la capacité principale de l'arme.


<a id="api-uo-usesecondaryability"></a>
### [UO.UseSecondaryAbility](FR-UO-Topic-combat#uo-usesecondaryability)

[Combat](FR-UO-Topic-combat)

Invoque une capacité d'arme supplémentaire.
