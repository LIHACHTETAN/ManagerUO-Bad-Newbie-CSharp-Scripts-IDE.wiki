[Українська](UO-Topic-gameplay-settings-Part-3) · [English](EN-UO-Topic-gameplay-settings-Part-3) · [Русский](RU-UO-Topic-gameplay-settings-Part-3) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-3) · [Français](FR-UO-Topic-gameplay-settings-Part-3) · [Italiano](IT-UO-Topic-gameplay-settings-Part-3) · [Español](ES-UO-Topic-gameplay-settings-Part-3) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-3) · [日本語](JA-UO-Topic-gameplay-settings-Part-3) · [한국어](KO-UO-Topic-gameplay-settings-Part-3)

# Ausführungszustand und Spieleinstellungen — 3

[Home](DE-Home) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings)

[1](DE-UO-Topic-gameplay-settings) · [2](DE-UO-Topic-gameplay-settings-Part-2) · [3](DE-UO-Topic-gameplay-settings-Part-3)

- [UO.AutoloadFile](#uoautoloadfile) — Auswahl der Startdatei.
- [UO.KeepGumpOpen](#uokeepgumpopen) — Spielfenster geöffnet halten.
- [UO.YokoAutoloadFile](#uoyokoautoloadfile) — Auswahl der Startdatei.
- [UO.YokoCommandPrefix](#uoyokocommandprefix) — Präfix für Chatbefehle.

---

<a name="uo-autoloadfile"></a>
## UO.AutoloadFile

[Українська](UO-Topic-gameplay-settings-Part-3#uoautoloadfile) · [English](EN-UO-Topic-gameplay-settings-Part-3#uoautoloadfile) · [Русский](RU-UO-Topic-gameplay-settings-Part-3#uoautoloadfile) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-3#uoautoloadfile) · [Français](FR-UO-Topic-gameplay-settings-Part-3#uoautoloadfile) · [Italiano](IT-UO-Topic-gameplay-settings-Part-3#uoautoloadfile) · [Español](ES-UO-Topic-gameplay-settings-Part-3#uoautoloadfile) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-3#uoautoloadfile) · [日本語](JA-UO-Topic-gameplay-settings-Part-3#uoautoloadfile) · [한국어](KO-UO-Topic-gameplay-settings-Part-3#uoautoloadfile)

<a name="uo-autoloadfile-signatures"></a>
### C#-Signaturen

```csharp
string UO.AutoloadFile();
void UO.AutoloadFile(string path);
```

<a name="uo-autoloadfile-purpose"></a>
### Zweck

Ohne Argument lesen; mit einem Argument ändern — Auswahl der Startdatei.

<a name="uo-autoloadfile-parameters"></a>
### Parameter

| Parameter | Typ | Bedeutung |
| --- | --- | --- |
| `path` | `string` | Name einer vorhandenen unterstützten Datei im Autoload-Verzeichnis dieser Sitzung. Prüfung und Speicherung übernimmt die vorhandene Manager-Auswahl. Die Auswahl startet oder wiederholt keine Ausführung. |

Keine Parameter. → getter.

<a name="uo-autoloadfile-returns"></a>
### Rückgabewert

`string` — Der aktuelle Wert; Lesen startet keine Aktion. Der Setter gibt nichts zurück.

Standardwert: `"autoload.csx"`.

<a name="uo-autoloadfile-ownership"></a>
### Gültigkeitsbereich

Dies ist eine gemeinsame Host-Einstellung des aktuellen Charakters bzw. der Sitzung und eine ausdrückliche Ausnahme von lokalen Lauf-Einstellungen. Skript und Chat ändern dieselbe geprüfte Host-Konfiguration.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

<a name="uo-autoloadfile-behavior"></a>
### Tatsächliches Verhalten

Vorhandene `.csx`, `.cs`, `.csproj`, `.cse`, `.dll`, `.exe` im Autoload-Namensraum des Managers werden unterstützt. Die Auswahl speichert den Startwert, ohne laufende Skripte neu zu starten. Eine fehlende Datei führt zu einem Fehler.

`YokoInjectionManager.SelectAutoloadFileName → SetSelectedAutoloadFile`.

<a name="uo-autoloadfile-examples"></a>
### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
string selected = UO.AutoloadFile();
UO.Print(string.IsNullOrEmpty(selected) ? "No available startup file is selected." : selected);
```

```csharp
string existing = UO.AutoloadFile();
if (!string.IsNullOrEmpty(existing))
{
    UO.AutoloadFile(existing);
    UO.Print("Selection saved without running: " + UO.AutoloadFile());
}
```

<a name="uo-autoloadfile-chat"></a>
### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,AutoloadFile
,AutoloadFile "Autoload.csx"
```

<a name="uo-autoloadfile-related"></a>
### Verwandte Befehle

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings) · [UO.YokoAutoloadFile](DE-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile)

---

<a name="uo-keepgumpopen"></a>
## UO.KeepGumpOpen

[Українська](UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) · [English](EN-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) · [Русский](RU-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) · [Français](FR-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) · [Italiano](IT-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) · [Español](ES-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) · [日本語](JA-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) · [한국어](KO-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen)

<a name="uo-keepgumpopen-signatures"></a>
### C#-Signaturen

```csharp
void UO.KeepGumpOpen();
void UO.KeepGumpOpen(object selector);
void UO.KeepGumpOpen(object selector, bool enabled);
```

<a name="uo-keepgumpopen-purpose"></a>
### Zweck

Spielfenster geöffnet halten.

<a name="uo-keepgumpopen-parameters"></a>
### Parameter

| Parameter | Typ | Bedeutung |
| --- | --- | --- |
| `selector` | `object` | `"last"` wählt den letzten Server-Gump oder, falls keiner besteht, den letzten logischen Behälter. `"all"` gilt für alle passenden Fenster; eine Zahl ungleich null bezeichnet eine Gump-ID oder Behälter-Serial. Ein unbekanntes Fenster führt zu einem Fehler. |
| `enabled` | `bool` | `true` verhindert nur das lokale automatische Schließen wegen Entfernung; `false` stellt es wieder her. Ohne dieses Argument gilt `true`. |

`KeepGumpOpen()` = `KeepGumpOpen("last", true)`.

<a name="uo-keepgumpopen-returns"></a>
### Rückgabewert

`void`.

<a name="uo-keepgumpopen-ownership"></a>
### Gültigkeitsbereich

Die Richtlinie gehört zur Spielsitzung und zu konkreten Serverfenstern, nicht zum grafischen Profile. Sie bleibt nach Skriptende und beim Trennen der Oberfläche bestehen. Der passende Befehl, das Schließen des Fensters oder ein Zurücksetzen der Welt entfernt sie.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

<a name="uo-keepgumpopen-behavior"></a>
### Tatsächliches Verhalten

Die logische Fensterrichtlinie der Sitzung steuert die echten lokalen Entfernungsprüfungen. `all` gilt auch für spätere passende Fenster; false für ein Fenster kann eine Ausnahme zu all bilden.

`GumpRetentionPolicy → PlayerMobile.CloseRangedGumps / SessionContainers / SessionServerGumps`.

Serverseitiges Schließen, Objektlöschung und ausdrückliches Schließen durch den Benutzer bleiben wirksam. Ein behaltenes Fenster erlaubt keine Serveraktionen oder aktuellen Inhalte außerhalb der Serverregeln.

<a name="uo-keepgumpopen-examples"></a>
### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
UO.KeepGumpOpen("last", true);
UO.Print("The last server window is protected from local distance auto-close.");
```

```csharp
UO.KeepGumpOpen("all", true);
UO.Wait(2000);
UO.KeepGumpOpen("all", false);
UO.Print("Normal local distance auto-close is restored.");
```

<a name="uo-keepgumpopen-chat"></a>
### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,KeepGumpOpen last true
,KeepGumpOpen all false
,KeepGumpOpen 0x40001234 true
```

<a name="uo-keepgumpopen-related"></a>
### Verwandte Befehle

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings)

---

<a name="uo-yokoautoloadfile"></a>
## UO.YokoAutoloadFile

[Українська](UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile) · [English](EN-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile) · [Русский](RU-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile) · [Français](FR-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile) · [Italiano](IT-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile) · [Español](ES-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile) · [日本語](JA-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile) · [한국어](KO-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile)

<a name="uo-yokoautoloadfile-signatures"></a>
### C#-Signaturen

```csharp
string UO.YokoAutoloadFile();
void UO.YokoAutoloadFile(string path);
```

<a name="uo-yokoautoloadfile-purpose"></a>
### Zweck

Ohne Argument lesen; mit einem Argument ändern — Auswahl der Startdatei.

<a name="uo-yokoautoloadfile-parameters"></a>
### Parameter

| Parameter | Typ | Bedeutung |
| --- | --- | --- |
| `path` | `string` | Name einer vorhandenen unterstützten Datei im Autoload-Verzeichnis dieser Sitzung. Prüfung und Speicherung übernimmt die vorhandene Manager-Auswahl. Die Auswahl startet oder wiederholt keine Ausführung. |

Keine Parameter. → getter.

<a name="uo-yokoautoloadfile-returns"></a>
### Rückgabewert

`string` — Der aktuelle Wert; Lesen startet keine Aktion. Der Setter gibt nichts zurück.

Standardwert: `"autoload.csx"`.

<a name="uo-yokoautoloadfile-ownership"></a>
### Gültigkeitsbereich

Dies ist eine gemeinsame Host-Einstellung des aktuellen Charakters bzw. der Sitzung und eine ausdrückliche Ausnahme von lokalen Lauf-Einstellungen. Skript und Chat ändern dieselbe geprüfte Host-Konfiguration.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

<a name="uo-yokoautoloadfile-behavior"></a>
### Tatsächliches Verhalten

Vorhandene `.csx`, `.cs`, `.csproj`, `.cse`, `.dll`, `.exe` im Autoload-Namensraum des Managers werden unterstützt. Die Auswahl speichert den Startwert, ohne laufende Skripte neu zu starten. Eine fehlende Datei führt zu einem Fehler.

`YokoInjectionManager.SelectAutoloadFileName → SetSelectedAutoloadFile`.

<a name="uo-yokoautoloadfile-examples"></a>
### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
string selected = UO.YokoAutoloadFile();
UO.Print(string.IsNullOrEmpty(selected) ? "No available startup file is selected." : selected);
```

```csharp
string existing = UO.YokoAutoloadFile();
if (!string.IsNullOrEmpty(existing))
{
    UO.YokoAutoloadFile(existing);
    UO.Print("Selection saved without running: " + UO.YokoAutoloadFile());
}
```

<a name="uo-yokoautoloadfile-chat"></a>
### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,YokoAutoloadFile
,YokoAutoloadFile "Autoload.csx"
```

<a name="uo-yokoautoloadfile-related"></a>
### Verwandte Befehle

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings) · [UO.AutoloadFile](DE-UO-Topic-gameplay-settings-Part-3#uoautoloadfile)

---

<a name="uo-yokocommandprefix"></a>
## UO.YokoCommandPrefix

[Українська](UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix) · [English](EN-UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix) · [Русский](RU-UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix) · [Français](FR-UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix) · [Italiano](IT-UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix) · [Español](ES-UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix) · [日本語](JA-UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix) · [한국어](KO-UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix)

<a name="uo-yokocommandprefix-signatures"></a>
### C#-Signaturen

```csharp
string UO.YokoCommandPrefix();
void UO.YokoCommandPrefix(string value);
```

<a name="uo-yokocommandprefix-purpose"></a>
### Zweck

Ohne Argument lesen; mit einem Argument ändern — Präfix für Chatbefehle.

<a name="uo-yokocommandprefix-parameters"></a>
### Parameter

| Parameter | Typ | Bedeutung |
| --- | --- | --- |
| `value` | `string` | 1–8 Zeichen, nicht leer und ohne CR/LF/TAB. Das neue Präfix gilt für die nächste Chateingabe. |

Keine Parameter. → getter.

<a name="uo-yokocommandprefix-returns"></a>
### Rückgabewert

`string` — Der aktuelle Wert; Lesen startet keine Aktion. Der Setter gibt nichts zurück.

Standardwert: `","`.

<a name="uo-yokocommandprefix-ownership"></a>
### Gültigkeitsbereich

Dies ist eine gemeinsame Host-Einstellung des aktuellen Charakters bzw. der Sitzung und eine ausdrückliche Ausnahme von lokalen Lauf-Einstellungen. Skript und Chat ändern dieselbe geprüfte Host-Konfiguration.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

<a name="uo-yokocommandprefix-behavior"></a>
### Tatsächliches Verhalten

Das Präfix wählt die vorhandene Chat-Befehlsauswertung. Eine Änderung sendet keine Sprache an den Server und macht normalen Text nicht zu C#-Code.

`Profile.YokoCommandPrefix → YokoInjectionManager.TryGetPrefixedCommand / ParseChatCommand`.

<a name="uo-yokocommandprefix-examples"></a>
### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
string prefix = UO.YokoCommandPrefix();
UO.Print("Current chat prefix: " + prefix);
```

```csharp
string previous = UO.YokoCommandPrefix();
try
{
    UO.YokoCommandPrefix("!");
    UO.Print("Temporary host prefix: " + UO.YokoCommandPrefix());
}
finally
{
    UO.YokoCommandPrefix(previous);
}
```

<a name="uo-yokocommandprefix-chat"></a>
### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,YokoCommandPrefix
,YokoCommandPrefix "!"
```

<a name="uo-yokocommandprefix-related"></a>
### Verwandte Befehle

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings)
