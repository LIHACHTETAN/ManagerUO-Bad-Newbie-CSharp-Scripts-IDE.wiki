[Українська](Runtime-API-01-Combat-and-Abilities) · [Русский](RU-Runtime-API-01-Combat-and-Abilities) · [English](EN-Runtime-API-01-Combat-and-Abilities) · [Deutsch](DE-Runtime-API-01-Combat-and-Abilities) · [Français](FR-Runtime-API-01-Combat-and-Abilities) · [Italiano](IT-Runtime-API-01-Combat-and-Abilities) · [Español](ES-Runtime-API-01-Combat-and-Abilities) · [繁體中文](ZH-TW-Runtime-API-01-Combat-and-Abilities) · [日本語](JA-Runtime-API-01-Combat-and-Abilities) · [한국어](KO-Runtime-API-01-Combat-and-Abilities)

# Laufzeit API – Kampf und Fähigkeiten

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Jedes Team öffnet eine Karte mit C#-Signaturen, Parametern und mehreren unabhängigen Beispielen.

<a id="api-uo-attack"></a>
### [UO.Attack](DE-UO-Topic-combat#uo-attack)

[Kampf](DE-UO-Topic-combat)

Greift ein Mobiltelefon mit der angegebenen ObjID an.

<a id="api-uo-attacknearest"></a>
### [UO.AttackNearest](DE-UO-Topic-combat#uo-attacknearest)

[Kampf](DE-UO-Topic-combat)

Wählt einen Charakter nach Bekanntheit und zusätzlichen Filtern aus: Entfernung, body, maxZ, Nächster, Farbe, classMask, aliveOnly, visibleOnly, und sendet dann eine Angriffsanforderung. classMask wählt benutzerdefinierte Regeln für ausgerüstete Ausrüstung und deren Priorität aus; Regeln werden über UO.SetClassMask erstellt. Rückgabewert ungleich Null – ausgewählt serial; 0 – kein geeignetes Ziel. Unterstützt 1–9-Argumente.

<a id="api-uo-iswarmode"></a>
### [UO.IsWarMode](DE-UO-Topic-combat#uo-iswarmode)

[Kampf](DE-UO-Topic-combat)

true, wenn sich der ausgewählte Charakter oder die ausgewählte Kreatur im Kampfmodus befindet; andernfalls false.

<a id="api-uo-lastattack"></a>
### [UO.LastAttack](DE-UO-Topic-combat#uo-lastattack)

[Kampf](DE-UO-Topic-combat)

Gibt die Seriennummer (ID) des letzten Mobiltelefons zurück, das der Charakter angegriffen hat.

<a id="api-uo-setwarmode"></a>
### [UO.SetWarMode](DE-UO-Topic-combat#uo-setwarmode)

[Kampf](DE-UO-Topic-combat)

Aktiviert oder deaktiviert den Kriegsmodus (Kampfhaltung) des Charakters.

<a id="api-uo-warmode"></a>
### [UO.WarMode](DE-UO-Topic-combat#uo-warmode)

[Kampf](DE-UO-Topic-combat)

Schaltet 1 ein, schaltet 0 aus oder schaltet den Flip-Kampfmodus um.

<a id="api-uo-wartargetid"></a>
### [UO.WarTargetID](DE-UO-Topic-combat#uo-wartargetid)

[Kampf](DE-UO-Topic-combat)

Gibt serial (ID) des aktuellen Kampfziels zurück (das Mobilgerät, das gerade angegriffen wird).
