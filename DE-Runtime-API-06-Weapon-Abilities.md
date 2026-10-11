[Українська](Runtime-API-06-Weapon-Abilities) · [Русский](RU-Runtime-API-06-Weapon-Abilities) · [English](EN-Runtime-API-06-Weapon-Abilities) · [Deutsch](DE-Runtime-API-06-Weapon-Abilities) · [Français](FR-Runtime-API-06-Weapon-Abilities) · [Italiano](IT-Runtime-API-06-Weapon-Abilities) · [Español](ES-Runtime-API-06-Weapon-Abilities) · [繁體中文](ZH-TW-Runtime-API-06-Weapon-Abilities) · [日本語](JA-Runtime-API-06-Weapon-Abilities) · [한국어](KO-Runtime-API-06-Weapon-Abilities)

# Laufzeit API – Waffenfähigkeiten

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Jedes Team öffnet eine Karte mit C#-Signaturen, Parametern und mehreren unabhängigen Beispielen.

<a id="api-uo-getabilityid"></a>
### [UO.GetAbilityID](DE-API-UO-GetAbilityID)

[Kampf](DE-UO-Topic-combat)

Löst den Namen der Fähigkeit einer Waffe über den Client-Fähigkeitskatalog auf ihren numerischen Wert ID auf. Für die umgekehrte Konvertierung verwenden Sie GetAbilityName.

<a id="api-uo-getabilityname"></a>
### [UO.GetAbilityName](DE-API-UO-GetAbilityName)

[Kampf](DE-UO-Topic-combat)

Gibt den Namen der Waffenfähigkeit bei ID zurück, beginnend mit 1. Unbekannt ID gibt die leere Zeichenfolge zurück.

<a id="api-uo-getactiveability"></a>
### [UO.GetActiveAbility](DE-API-UO-GetActiveAbility)

[Kampf](DE-UO-Topic-combat)

Gibt den Namen der aktuell aktiven Kampffähigkeit des Charakters als Zeichenfolge zurück.

<a id="api-uo-getweaponabilities"></a>
### [UO.GetWeaponAbilities](DE-API-UO-GetWeaponAbilities)

[Kampf](DE-UO-Topic-combat)

Gibt eine Reihe positiver ID-Waffenfähigkeiten des aktuellen Charakters zurück. Die aktive Fähigkeitsflagge wird von ID entfernt. Wenn keine Charaktere/Fähigkeiten vorhanden sind, ist das Array leer.

<a id="api-uo-useability"></a>
### [UO.UseAbility](DE-API-UO-UseAbility)

[Kampf](DE-UO-Topic-combat)

Aktiviert eine Waffenfähigkeit über ihren Namen oder die Zahl ID. CastAbility ist ein Alias ​​von UseAbility. Gibt 0 zurück, wenn ID ungültig ist/kein Zeichen; Das Akzeptieren einer Anfrage ist keine Garantie für einen erfolgreichen Zugriff auf den Server.

<a id="api-uo-useprimaryability"></a>
### [UO.UsePrimaryAbility](DE-API-UO-UsePrimaryAbility)

[Kampf](DE-UO-Topic-combat)

Aktiviert die Primärwaffenfähigkeit der aktuell ausgerüsteten Waffe.

<a id="api-uo-usesecondaryability"></a>
### [UO.UseSecondaryAbility](DE-API-UO-UseSecondaryAbility)

[Kampf](DE-UO-Topic-combat)

Aktiviert die sekundäre Waffenfähigkeit der aktuell ausgerüsteten Waffe.
