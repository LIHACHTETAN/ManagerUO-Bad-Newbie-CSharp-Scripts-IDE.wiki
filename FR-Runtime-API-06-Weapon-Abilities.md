[Українська](Runtime-API-06-Weapon-Abilities) · [Русский](RU-Runtime-API-06-Weapon-Abilities) · [English](EN-Runtime-API-06-Weapon-Abilities) · [Deutsch](DE-Runtime-API-06-Weapon-Abilities) · [Français](FR-Runtime-API-06-Weapon-Abilities) · [Italiano](IT-Runtime-API-06-Weapon-Abilities) · [Español](ES-Runtime-API-06-Weapon-Abilities) · [繁體中文](ZH-TW-Runtime-API-06-Weapon-Abilities) · [日本語](JA-Runtime-API-06-Weapon-Abilities) · [한국어](KO-Runtime-API-06-Weapon-Abilities)

# Runtime API - Capacités des armes

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Chaque équipe ouvre une carte avec des signatures C#, des paramètres et plusieurs exemples indépendants.

<a id="api-uo-getabilityid"></a>
### [UO.GetAbilityID](FR-UO-Topic-combat#uo-getabilityid)

[Combat](FR-UO-Topic-combat)

Résout le nom de la capacité d'une arme en son numérique ID via le catalogue de capacités du client. Pour la conversion inverse, utilisez GetAbilityName.

<a id="api-uo-getabilityname"></a>
### [UO.GetAbilityName](FR-UO-Topic-combat#uo-getabilityname)

[Combat](FR-UO-Topic-combat)

Renvoie le nom de la capacité de l'arme à ID, en commençant par 1. Inconnu ID renvoie la chaîne vide.

<a id="api-uo-getactiveability"></a>
### [UO.GetActiveAbility](FR-UO-Topic-combat#uo-getactiveability)

[Combat](FR-UO-Topic-combat)

Renvoie le nom de la capacité de combat actuellement active du personnage sous forme de chaîne.

<a id="api-uo-getweaponabilities"></a>
### [UO.GetWeaponAbilities](FR-UO-Topic-combat#uo-getweaponabilities)

[Combat](FR-UO-Topic-combat)

Renvoie un tableau de capacités d'armes positives ID du personnage actuel. Le drapeau de capacité active est supprimé de ID. S'il n'y a pas de personnage/capacités, le tableau est vide.

<a id="api-uo-useability"></a>
### [UO.UseAbility](FR-UO-Topic-combat#uo-useability)

[Combat](FR-UO-Topic-combat)

Active une capacité d'arme par son nom ou son chiffre ID. CastAbility est un alias de UseAbility. Renvoie 0 si ID est invalide/aucun caractère ; Accepter une demande ne garantit pas un accès réussi au serveur.

<a id="api-uo-useprimaryability"></a>
### [UO.UsePrimaryAbility](FR-UO-Topic-combat#uo-useprimaryability)

[Combat](FR-UO-Topic-combat)

Active la capacité d'arme principale de l'arme actuellement équipée.

<a id="api-uo-usesecondaryability"></a>
### [UO.UseSecondaryAbility](FR-UO-Topic-combat#uo-usesecondaryability)

[Combat](FR-UO-Topic-combat)

Active la capacité d'arme secondaire de l'arme actuellement équipée.
