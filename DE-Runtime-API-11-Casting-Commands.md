[Українська](Runtime-API-11-Casting-Commands) · [Русский](RU-Runtime-API-11-Casting-Commands) · [English](EN-Runtime-API-11-Casting-Commands) · [Deutsch](DE-Runtime-API-11-Casting-Commands) · [Français](FR-Runtime-API-11-Casting-Commands) · [Italiano](IT-Runtime-API-11-Casting-Commands) · [Español](ES-Runtime-API-11-Casting-Commands) · [繁體中文](ZH-TW-Runtime-API-11-Casting-Commands) · [日本語](JA-Runtime-API-11-Casting-Commands) · [한국어](KO-Runtime-API-11-Casting-Commands)

# Laufzeit API – Cast-Befehle

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Jedes Team öffnet eine Karte mit C#-Signaturen, Parametern und mehreren unabhängigen Beispielen.

<a id="api-uo-cast"></a>
### [UO.Cast](DE-UO-Topic-magic#uo-cast)

[Magie](DE-UO-Topic-magic)

Sendet eine Anfrage zur Verwendung eines Zaubers/einer Fertigkeit. Die Zeichenfolgenform mit einem Argument gibt 1 zurück, wenn der Client die Anfrage akzeptiert, und 0, wenn der Name unbekannt ist oder abgelehnt wird. Dies ist keine Bestätigung einer erfolgreichen Wirkung auf dem Server. Das Formular mit dem Ziel stellt das Ziel zunächst in die Warteschlange und löst dann die Aktion aus. Kompakte Formulare mit target=0/-1 Suche nach einem Zeichen mithilfe von Filtern; explizit serial wird direkt verwendet. Das letzte Flag UO.Wait/waitTarget ermöglicht das Warten auf die Belegung der Zielwarteschlange bis zu 1000 ms; Wenn die Zeitüberschreitung auftritt, wird 0 zurückgegeben und die Warteschlange gelöscht. Das Flag ist keine Dauer in Millisekunden.

<a id="api-uo-castability"></a>
### [UO.CastAbility](DE-UO-Topic-magic#uo-castability)

[Magie](DE-UO-Topic-magic)

Aktiviert eine Waffenfähigkeit über ihren Namen oder die Zahl ID. CastAbility ist ein Alias ​​von UseAbility. Gibt 0 zurück, wenn ID ungültig ist/kein Zeichen; Das Akzeptieren einer Anfrage ist keine Garantie für einen erfolgreichen Zugriff auf den Server.

<a id="api-uo-casttoobject"></a>
### [UO.CastToObject](DE-UO-Topic-magic#uo-casttoobject)

[Magie](DE-UO-Topic-magic)

Queues/sets the object target and submits the spell through the ClassicUO cast bridge. The target UO.Wait is cancelled when the cast request itself is rejected so a failed `CastToObject` does not leave a stale target trap behind.

<a id="api-uo-isactivespellability"></a>
### [UO.IsActiveSpellAbility](DE-UO-Topic-magic#uo-isactivespellability)

[Magie](DE-UO-Topic-magic)

Gibt true zurück, wenn der angegebene Zauber oder die angegebene Fähigkeit derzeit für den Charakter aktiv ist, andernfalls false .

<a id="api-uo-ticksspell"></a>
### [UO.TicksSpell](DE-UO-Topic-magic#uo-ticksspell)

[Magie](DE-UO-Topic-magic)

Gibt den gespeicherten Wert von UO.Timer zum Zeitpunkt der Annahme der Cast-Anfrage zurück. Die Einheit ist eine Zehntelsekunde; bestätigt nicht das Ergebnis des Zaubers.
