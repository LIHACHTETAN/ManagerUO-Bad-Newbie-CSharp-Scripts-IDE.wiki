[Українська](Information-and-Shared-Globals) · [Русский](RU-Information-and-Shared-Globals) · [English](EN-Information-and-Shared-Globals) · [Deutsch](DE-Information-and-Shared-Globals) · [Français](FR-Information-and-Shared-Globals) · [Italiano](IT-Information-and-Shared-Globals) · [Español](ES-Information-and-Shared-Globals) · [繁體中文](ZH-TW-Information-and-Shared-Globals) · [日本語](JA-Information-and-Shared-Globals) · [한국어](KO-Information-and-Shared-Globals)

# Info / Hide / Mount / Global

Der Aufruf bestimmt die Anzeige: Befehle im grafischen Chat öffnen eine Tabelle mit Feldern, Werten, Ctrl+C und Scrollen. Normale C#-Skripte erhalten Berichtstext ohne Fenster oder Zielcursor, auch bei offenem Spielfenster. Verfügbar sind nur dem Client bekannte Daten.

Info und InfoTile ohne Argumente starten im grafischen Chat eine Zielauswahl. Im Skript liest Info() das letzte Objektziel oder den Spieler; InfoTile() den Boden unter dem Spieler. serial, type und Koordinaten wählen gezielt aus. Das dritte Argument von InfoTile(x,y,map) ist die Karte.

Hide blendet geladene Objekte lokal aus, ohne Hiding zu verwenden. Resend/Resync hebt dieses Ausblenden auf und stellt den vorherigen Zeichenstatus wieder her, auch nach mehrfachem Hide. Objektdaten und das serverseitige Hidden bleiben unverändert.

Mount und Dismount senden die Objektbenutzung ohne manuellen Doppelklick oder Angriff im Kampfmodus. int ist die aktuelle serial des Gegenstands auf Layer Mount, kein Erfolgsflag. Die Serverantwort erfolgt später: Mount kann noch 0 und Dismount die serial vor dem Absteigen liefern. Prüfen Sie danach ObjAtLayer("Mount").

`UO.SetGlobal` und `UO.GetGlobal` teilen einen Namensraum zwischen allen Skripten und Profilen derselben portablen Installation, einschließlich Online-Sitzungen von Manager/Full Client/Client und der Offline-IDE. Lokale C#-Variablen, Felder und Konstanten bleiben in ihrem eigenen Gültigkeitsbereich und Lauf; sie werden nicht automatisch zu gemeinsamen Schlüsseln. Gespeicherte Werte sind Zeichenfolgen; fehlende Schlüssel ergeben `"N/A"`. Groß-/Kleinschreibung zählt; `region`-Formen verwenden das Paar `region/name`. Die gemeinsame Datei `Manager/Game Manager/CSharp/globals.json` wird unter einer Prozesssperre frisch gelesen und bleibt nach Neustarts erhalten. Shared-Formen verwenden ausdrücklich denselben Speicher. Die Ansicht `Globals` aktualisiert gemeinsame Werte unabhängig von Skriptstarts, auch in der Offline-IDE.

Dieses vollständige Beispiel `shared-status.csx` schreibt einen gemeinsamen Schlüssel und liest ihn zurück. Die Variable `status` gehört zu diesem C#-Code; der Schlüssel `manual.example.status` steht anderen Skripten und Profilen zur Verfügung.

~~~csharp
string status = "ready";
UO.SetGlobal("manual.example.status", status);
UO.Print(UO.GetGlobal("manual.example.status"));
~~~

Das Präfix wird in C# Scripts IDE festgelegt; # ist hier ein Beispiel. Parameter werden durch Leerzeichen getrennt, Text durch Anführungszeichen zusammengefasst. id bedeutet serial, type bedeutet graphic. xy x y [z] wählt das erste geladene Objekt am Ort; type allein den ersten passenden Treffer. Bei InfoTile(x,y,map) ist das dritte Argument die Karte, nicht Z.

InfoGump() liest das letzte aktive Serverdialog- oder Clientfenster. ID oder Index wählt ein Fenster; last, LastGump und Last Gump bedeuten das letzte. InfoGumps liefert die Liste ohne Inspektorfenster. Nur grafische Befehle öffnen die Tabelle.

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
