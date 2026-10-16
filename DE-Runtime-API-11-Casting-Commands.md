[Українська](Runtime-API-11-Casting-Commands) · [Русский](RU-Runtime-API-11-Casting-Commands) · [English](EN-Runtime-API-11-Casting-Commands) · [Deutsch](DE-Runtime-API-11-Casting-Commands) · [Français](FR-Runtime-API-11-Casting-Commands) · [Italiano](IT-Runtime-API-11-Casting-Commands) · [Español](ES-Runtime-API-11-Casting-Commands) · [繁體中文](ZH-TW-Runtime-API-11-Casting-Commands) · [日本語](JA-Runtime-API-11-Casting-Commands) · [한국어](KO-Runtime-API-11-Casting-Commands)

# Laufzeit API – Cast-Befehle

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Jedes Team öffnet eine Karte mit C#-Signaturen, Parametern und mehreren unabhängigen Beispielen.

<a id="api-uo-cast"></a>
### [UO.Cast](DE-UO-Topic-magic#uo-cast)

[Magie](DE-UO-Topic-magic)

Fordert die Verwendung eines Zauberspruchs mit Namen an. Genau ein Parameter: spellName, zum Beispiel UO.Cast("Heal"). Das Ziel wird separat ausgewählt: mit der Maus über das erscheinende Fadenkreuz oder über WaitTargetObject vor Cast. Das Akzeptieren einer Anfrage bestätigt keinen erfolgreichen Effekt.


<a id="api-uo-castability"></a>
### [UO.CastAbility](DE-UO-Topic-magic#uo-castability)

[Magie](DE-UO-Topic-magic)

Schaltet die aktuell ausgewählte Fähigkeit der aktuellen Waffe über UseAbility um: Durch erneutes Aufrufen einer bereits ausgewählten Fähigkeit wird diese deaktiviert.


<a id="api-uo-casttoobject"></a>
### [UO.CastToObject](DE-UO-Topic-magic#uo-casttoobject)

[Magie](DE-UO-Topic-magic)

Platziert ein wartendes Objekt als Ziel und sendet einen Zauber mit Namen oder Nummer ID.


<a id="api-uo-isactivespellability"></a>
### [UO.IsActiveSpellAbility](DE-UO-Topic-magic#uo-isactivespellability)

[Magie](DE-UO-Topic-magic)

Überprüft, ob der Server den aktiven Status der ausgewählten Fähigkeit/des ausgewählten Zaubers gemeldet hat. Nützlich vor der Reaktivierung einer kanalisierten Fähigkeit. Es schaltet nichts ein, wirkt nicht und wählt kein Ziel aus.


<a id="api-uo-ticksspell"></a>
### [UO.TicksSpell](DE-UO-Topic-magic#uo-ticksspell)

[Magie](DE-UO-Topic-magic)

Liest die gespeicherte Marke TicksSpell.
