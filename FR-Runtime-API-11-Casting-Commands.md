[Українська](Runtime-API-11-Casting-Commands) · [Русский](RU-Runtime-API-11-Casting-Commands) · [English](EN-Runtime-API-11-Casting-Commands) · [Deutsch](DE-Runtime-API-11-Casting-Commands) · [Français](FR-Runtime-API-11-Casting-Commands) · [Italiano](IT-Runtime-API-11-Casting-Commands) · [Español](ES-Runtime-API-11-Casting-Commands) · [繁體中文](ZH-TW-Runtime-API-11-Casting-Commands) · [日本語](JA-Runtime-API-11-Casting-Commands) · [한국어](KO-Runtime-API-11-Casting-Commands)

# Runtime API — Commandes de diffusion

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Chaque équipe ouvre une carte avec des signatures C#, des paramètres et plusieurs exemples indépendants.

<a id="api-uo-cast"></a>
### [UO.Cast](FR-UO-Topic-magic#uo-cast)

[Magie](FR-UO-Topic-magic)

Demande l'utilisation d'un sort par nom. Exactement un paramètre : spellName, par exemple UO.Cast("Heal"). La cible est sélectionnée séparément : avec la souris en utilisant le réticule apparu ou via WaitTargetObject avant Cast. Accepter une demande ne confirme pas un effet réussi.


<a id="api-uo-castability"></a>
### [UO.CastAbility](FR-UO-Topic-magic#uo-castability)

[Magie](FR-UO-Topic-magic)

Bascule la capacité actuellement sélectionnée de l'arme actuelle via UseAbility : appeler à nouveau une capacité déjà sélectionnée la désélectionne.


<a id="api-uo-casttoobject"></a>
### [UO.CastToObject](FR-UO-Topic-magic#uo-casttoobject)

[Magie](FR-UO-Topic-magic)

Place une cible d'objet en attente et envoie un sort par nom ou numérique ID.


<a id="api-uo-isactivespellability"></a>
### [UO.IsActiveSpellAbility](FR-UO-Topic-magic#uo-isactivespellability)

[Magie](FR-UO-Topic-magic)

Vérifie si le serveur a signalé l'état actif de la capacité/du sort sélectionné. Utile avant de réactiver une capacité canalisée. Il n'allume rien, ne lance ni ne sélectionne de cible.


<a id="api-uo-ticksspell"></a>
### [UO.TicksSpell](FR-UO-Topic-magic#uo-ticksspell)

[Magie](FR-UO-Topic-magic)

Lit la marque enregistrée TicksSpell.
