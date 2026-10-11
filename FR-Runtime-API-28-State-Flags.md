[Українська](Runtime-API-28-State-Flags) · [Русский](RU-Runtime-API-28-State-Flags) · [English](EN-Runtime-API-28-State-Flags) · [Deutsch](DE-Runtime-API-28-State-Flags) · [Français](FR-Runtime-API-28-State-Flags) · [Italiano](IT-Runtime-API-28-State-Flags) · [Español](ES-Runtime-API-28-State-Flags) · [繁體中文](ZH-TW-Runtime-API-28-State-Flags) · [日本語](JA-Runtime-API-28-State-Flags) · [한국어](KO-Runtime-API-28-State-Flags)

# Runtime API — Indicateurs d'état

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Chaque équipe ouvre une carte avec des signatures C#, des paramètres et plusieurs exemples indépendants.

<a id="api-uo-alive"></a>
### [UO.Alive](FR-UO-Topic-character#uo-alive)

[Personnage](FR-UO-Topic-character)

Lit la valeur enregistrée de l'état actuel du personnage/client ou du runtime. Le type est précisé dans la signature ; pour écrire, utilisez la méthode Set appropriée si elle est enregistrée.

<a id="api-uo-dead"></a>
### [UO.Dead](FR-UO-Topic-character#uo-dead)

[Personnage](FR-UO-Topic-character)

Renvoie true si le personnage est mort, false sinon.

<a id="api-uo-getalive"></a>
### [UO.GetAlive](FR-UO-Topic-character#uo-getalive)

[Personnage](FR-UO-Topic-character)

Lit la valeur enregistrée de l'état actuel du personnage/client ou du runtime. Le type est précisé dans la signature ; pour écrire, utilisez la méthode Set appropriée si elle est enregistrée.

<a id="api-uo-getdead"></a>
### [UO.GetDead](FR-UO-Topic-character#uo-getdead)

[Personnage](FR-UO-Topic-character)

Lit la valeur enregistrée de l'état actuel du personnage/client ou du runtime. Le type est précisé dans la signature ; pour écrire, utilisez la méthode Set appropriée si elle est enregistrée.

<a id="api-uo-gethidden"></a>
### [UO.GetHidden](FR-UO-Topic-character-Part-2#uo-gethidden)

[Personnage](FR-UO-Topic-character)

Lit la valeur enregistrée de l'état actuel du personnage/client ou du runtime. Le type est précisé dans la signature ; pour écrire, utilisez la méthode Set appropriée si elle est enregistrée.

<a id="api-uo-getpoisoned"></a>
### [UO.GetPoisoned](FR-UO-Topic-character-Part-2#uo-getpoisoned)

[Personnage](FR-UO-Topic-character)

Lit la valeur enregistrée de l'état actuel du personnage/client ou du runtime. Le type est précisé dans la signature ; pour écrire, utilisez la méthode Set appropriée si elle est enregistrée.

<a id="api-uo-hidden"></a>
### [UO.Hidden](FR-UO-Topic-character-Part-2#uo-hidden)

[Personnage](FR-UO-Topic-character)

le mobile est masqué, utilisez IsHidden .

<a id="api-uo-isalive"></a>
### [UO.IsAlive](FR-UO-Topic-character-Part-3#uo-isalive)

[Personnage](FR-UO-Topic-character)

Lit la valeur enregistrée de l'état actuel du personnage/client ou du runtime. Le type est précisé dans la signature ; pour écrire, utilisez la méthode Set appropriée si elle est enregistrée.

<a id="api-uo-isdead"></a>
### [UO.IsDead](FR-UO-Topic-character-Part-3#uo-isdead)

[Personnage](FR-UO-Topic-character)

le mobile est mort, false sinon.

<a id="api-uo-ishidden"></a>
### [UO.IsHidden](FR-UO-Topic-character-Part-3#uo-ishidden)

[Personnage](FR-UO-Topic-character)

le mobile est masqué (invisible), false sinon.

<a id="api-uo-ispoisoned"></a>
### [UO.IsPoisoned](FR-UO-Topic-character-Part-3#uo-ispoisoned)

[Personnage](FR-UO-Topic-character)

le mobile est empoisonné, false sinon.

<a id="api-uo-poison"></a>
### [UO.Poison](FR-UO-Topic-character-Part-3#uo-poison)

[Personnage](FR-UO-Topic-character)

Applique la compétence Empoisonnement à la bouteille de poison et à l'objet.

<a id="api-uo-poisoned"></a>
### [UO.Poisoned](FR-UO-Topic-character-Part-3#uo-poisoned)

[Personnage](FR-UO-Topic-character)

Renvoie true si son propre personnage est actuellement empoisonné, sinon false .

<a id="api-uo-ticksdead"></a>
### [UO.TicksDead](FR-UO-Topic-character-Part-4#uo-ticksdead)

[Personnage](FR-UO-Topic-character)

Lors de la première lecture à l'état de mort, stocke UO.Timer et renvoie cette étiquette. Il s’agit de dixièmes de seconde, et non de la durée à partir du moment de la mort ; l'absence de décès enregistré donne 0.
