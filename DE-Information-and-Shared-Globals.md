[Українська](Information-and-Shared-Globals) · [Русский](RU-Information-and-Shared-Globals) · [English](EN-Information-and-Shared-Globals) · [Deutsch](DE-Information-and-Shared-Globals) · [Français](FR-Information-and-Shared-Globals) · [Italiano](IT-Information-and-Shared-Globals) · [Español](ES-Information-and-Shared-Globals) · [繁體中文](ZH-TW-Information-and-Shared-Globals) · [日本語](JA-Information-and-Shared-Globals) · [한국어](KO-Information-and-Shared-Globals)

# Info / Hide / Mount / Global

Info-Abfragen geben Daten an das Skript zurück und öffnen bei vorhandenem Spielfenster zusätzlich eine Tabelle mit getrennten Feldern und Werten, Trennlinien, Auswahl, Ctrl+C und Scrollen. Ohne Renderer werden keine Fenster erstellt. Nur dem Client bekannte Daten sind verfügbar.

Info untersucht Gegenstände oder Charaktere; InfoTile Land und Statics; InfoGump ein Serverfenster; InfoGumps alle aktiven Serverfenster. Info und InfoTile ohne Argumente bieten im Spielfenster ein Ziel an. Ohne Fenster sind serial oder Koordinaten erforderlich; der Rückgabetext ohne Argumente ist die Zielaufforderung.

Hide blendet ein geladenes Objekt lokal aus und verwendet nicht den Skill Hiding. Der eigene Charakter wird nicht ausgeblendet. Ohne Parameter erscheint ein Ziel; serial wirkt direkt, type und Koordinaten wählen ein passendes Objekt.

Mount und Dismount senden die Objektbenutzung ohne manuellen Doppelklick oder Angriff im Kampfmodus. int ist die aktuelle serial des Gegenstands auf Layer Mount, kein Erfolgsflag. Die Serverantwort erfolgt später: Mount kann noch 0 und Dismount die serial vor dem Absteigen liefern. Prüfen Sie danach ObjAtLayer("Mount").

SetGlobal und GetGlobal teilen Werte zwischen allen Skripten, Profilen und Full-/Client-Prozessen. Werte sind Zeichenfolgen; fehlende Schlüssel ergeben "N/A". Groß-/Kleinschreibung zählt; region-Formen verwenden region/name. Manager/Game Manager/CSharp/globals.json bleibt nach Neustarts erhalten und wird mit Prozesssperre frisch gelesen. Shared-Formen verwenden denselben Speicher.

Das Präfix wird in C# Scripts IDE festgelegt; # ist hier ein Beispiel. Parameter werden durch Leerzeichen getrennt, Text durch Anführungszeichen zusammengefasst. id bedeutet serial, type bedeutet graphic. xy x y [z] wählt das erste geladene Objekt am Ort; type allein den ersten passenden Treffer. Bei InfoTile(x,y,map) ist das dritte Argument die Karte, nicht Z.

InfoGump() sowie InfoGump last / Info Gump Last Gump lesen das letzte aktive Serverfenster. Eine ID wählt ein bestimmtes Fenster. Der Inspektor ersetzt das letzte Server-gump nicht. InfoGumps liefert die Liste und öffnet bei angehängtem Renderer ihre Tabelle.

- [UO.Info](DE-API-UO-Info)
- [UO.InfoTile](DE-API-UO-InfoTile)
- [UO.InfoGump](DE-API-UO-InfoGump)
- [UO.InfoGumps](DE-API-UO-InfoGumps)
- [UO.InfoColor](DE-API-UO-InfoColor)
- [UO.InfoFindList](DE-API-UO-InfoFindList)
- [UO.Hide](DE-API-UO-Hide)
- [UO.Mount](DE-API-UO-Mount)
- [UO.Dismount](DE-API-UO-Dismount)
- [UO.SetGlobal](DE-API-UO-SetGlobal)
- [UO.GetGlobal](DE-API-UO-GetGlobal)
- [UO.SetGlobalShared](DE-API-UO-SetGlobalShared)
- [UO.GetGlobalShared](DE-API-UO-GetGlobalShared)
