[Українська](Runtime-API-01-Combat-and-Abilities) · [Русский](RU-Runtime-API-01-Combat-and-Abilities) · [English](EN-Runtime-API-01-Combat-and-Abilities) · [Deutsch](DE-Runtime-API-01-Combat-and-Abilities) · [Français](FR-Runtime-API-01-Combat-and-Abilities) · [Italiano](IT-Runtime-API-01-Combat-and-Abilities) · [Español](ES-Runtime-API-01-Combat-and-Abilities) · [繁體中文](ZH-TW-Runtime-API-01-Combat-and-Abilities) · [日本語](JA-Runtime-API-01-Combat-and-Abilities) · [한국어](KO-Runtime-API-01-Combat-and-Abilities)

# Laufzeit API – Kampf und Fähigkeiten

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Jedes Team öffnet eine Karte mit C#-Signaturen, Parametern und mehreren unabhängigen Beispielen.

<a id="api-uo-attack"></a>
### [UO.Attack](DE-UO-Topic-combat#uo-attack)

[Kampf](DE-UO-Topic-combat)

Leitet eine Angriffsanforderung an einen bestimmten serial. Geeignet, wenn das Ziel bereits vom Benutzer ausgewählt oder von einem anderen Team gefunden wurde; Eine eigenständige Suche nach Kleidung/Entfernung gibt es hier nicht.


<a id="api-uo-attacknearest"></a>
### [UO.AttackNearest](DE-UO-Topic-combat#uo-attacknearest)

[Kampf](DE-UO-Topic-combat)

Wählt ein geeignetes Kampfziel aus und übergibt es an den Angriffsführer. Filter begrenzen die zulässigen Zeichen. benutzerdefiniert classMask legt die Ausrüstungs- und Klassenpriorität fest, am nächsten – Auswahl innerhalb einer Klasse.


<a id="api-uo-iswarmode"></a>
### [UO.IsWarMode](DE-UO-Topic-combat#uo-iswarmode)

[Kampf](DE-UO-Topic-combat)

Überprüft die Kampfhaltung mobile.


<a id="api-uo-lastattack"></a>
### [UO.LastAttack](DE-UO-Topic-combat#uo-lastattack)

[Kampf](DE-UO-Topic-combat)

Liest serial des letzten Angriffsziels.


<a id="api-uo-setwarmode"></a>
### [UO.SetWarMode](DE-UO-Topic-combat#uo-setwarmode)

[Kampf](DE-UO-Topic-combat)

Fordert den Kampf- oder Friedensmodus des Charakters an.


<a id="api-uo-warmode"></a>
### [UO.WarMode](DE-UO-Topic-combat#uo-warmode)

[Kampf](DE-UO-Topic-combat)

Liest oder fragt den Kampfmodus des Charakters ab.


<a id="api-uo-wartargetid"></a>
### [UO.WarTargetID](DE-UO-Topic-combat#uo-wartargetid)

[Kampf](DE-UO-Topic-combat)

Liest serial des letzten Angriffsziels.
