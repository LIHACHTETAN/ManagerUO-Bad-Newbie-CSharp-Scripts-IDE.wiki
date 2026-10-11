[Українська](Runtime-API-11-Casting-Commands) · [Русский](RU-Runtime-API-11-Casting-Commands) · [English](EN-Runtime-API-11-Casting-Commands) · [Deutsch](DE-Runtime-API-11-Casting-Commands) · [Français](FR-Runtime-API-11-Casting-Commands) · [Italiano](IT-Runtime-API-11-Casting-Commands) · [Español](ES-Runtime-API-11-Casting-Commands) · [繁體中文](ZH-TW-Runtime-API-11-Casting-Commands) · [日本語](JA-Runtime-API-11-Casting-Commands) · [한국어](KO-Runtime-API-11-Casting-Commands)

# Runtime API — Commandes de diffusion

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Chaque équipe ouvre une carte avec des signatures C#, des paramètres et plusieurs exemples indépendants.

<a id="api-uo-cast"></a>
### [UO.Cast](FR-UO-Topic-magic#uo-cast)

[Magie](FR-UO-Topic-magic)

Envoie une demande d’utilisation d’un sort/compétence. La forme chaîne avec un argument renvoie 1 si le client accepte la demande et 0 si le nom est inconnu ou rejeté. Ceci ne constitue pas une confirmation d'un effet réussi sur le serveur. Le formulaire avec cible met d’abord la cible en file d’attente, puis distribue l’action. Formulaires compacts avec target=0/-1 recherche d'un caractère à l'aide de filtres ; explicite serial est utilisé directement. Le dernier flag UO.Wait/waitTarget permet d'attendre que la file d'attente cible soit consommée jusqu'à 1000 ms ; lorsque le délai d'attente se produit, 0 est renvoyé et la file d'attente est effacée. L'indicateur n'est pas une durée en millisecondes.

<a id="api-uo-castability"></a>
### [UO.CastAbility](FR-UO-Topic-magic#uo-castability)

[Magie](FR-UO-Topic-magic)

Active une capacité d'arme par son nom ou son chiffre ID. CastAbility est un alias de UseAbility. Renvoie 0 si ID est invalide/aucun caractère ; Accepter une demande ne garantit pas un accès réussi au serveur.

<a id="api-uo-casttoobject"></a>
### [UO.CastToObject](FR-UO-Topic-magic#uo-casttoobject)

[Magie](FR-UO-Topic-magic)

Queues/sets the object target and submits the spell through the ClassicUO cast bridge. The target UO.Wait is cancelled when the cast request itself is rejected so a failed `CastToObject` does not leave a stale target trap behind.

<a id="api-uo-isactivespellability"></a>
### [UO.IsActiveSpellAbility](FR-UO-Topic-magic#uo-isactivespellability)

[Magie](FR-UO-Topic-magic)

Renvoie true si le sort ou la capacité spécifié est actuellement actif sur le personnage, sinon false .

<a id="api-uo-ticksspell"></a>
### [UO.TicksSpell](FR-UO-Topic-magic#uo-ticksspell)

[Magie](FR-UO-Topic-magic)

Renvoie la valeur stockée de UO.Timer au moment où la demande de diffusion a été acceptée. L'unité est le dixième de seconde ; ne confirme pas le résultat du sort.
