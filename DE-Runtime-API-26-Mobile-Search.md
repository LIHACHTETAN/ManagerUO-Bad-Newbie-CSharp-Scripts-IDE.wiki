[Українська](Runtime-API-26-Mobile-Search) · [Русский](RU-Runtime-API-26-Mobile-Search) · [English](EN-Runtime-API-26-Mobile-Search) · [Deutsch](DE-Runtime-API-26-Mobile-Search) · [Français](FR-Runtime-API-26-Mobile-Search) · [Italiano](IT-Runtime-API-26-Mobile-Search) · [Español](ES-Runtime-API-26-Mobile-Search) · [繁體中文](ZH-TW-Runtime-API-26-Mobile-Search) · [日本語](JA-Runtime-API-26-Mobile-Search) · [한국어](KO-Runtime-API-26-Mobile-Search)

# Laufzeit API – Suche nach Zeichen

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Jedes Team öffnet eine Karte mit C#-Signaturen, Parametern und mehreren unabhängigen Beispielen.

<a id="api-uo-findbynotoriety"></a>
### [UO.FindByNotoriety](DE-UO-Topic-search#uo-findbynotoriety)

[Suchen](DE-UO-Topic-search)

Sucht nach einem geladenen Charakter anhand der Entfernung und Bekanntheitsmaske. Returns serial or 0. Akzeptiert 2 bis 32 Argumente: Distanz und bis zu 31 Bekanntheitswerte. Die Maske kann auch als String oder Array übergeben werden; General search filters are applied.

<a id="api-uo-findmobile"></a>
### [UO.FindMobile](DE-UO-Topic-search-Part-2#uo-findmobile)

Findet mithilfe gemeinsamer Zeichenfolgenfilter den nächstgelegenen geladenen Charakter bzw. die geladene Kreatur. Der Spieler selbst ist ausgeschlossen.

Durchsucht geladene ClassicUO-Mobiltelefone mit zunehmend engeren Zustands-/Bereichs-/Vertikal-/Richtungs-/Art-Filtern. Die Form mit Nullargumenten entspricht allen Filtern, die auf „alle“ gesetzt sind. Gibt das ausgewählte mobile serial oder 0 zurück, wenn kein mobile übereinstimmt.
