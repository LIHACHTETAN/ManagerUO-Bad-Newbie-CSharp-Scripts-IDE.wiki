[Українська](UO-Topic-profiles-configuration) · [Русский](RU-UO-Topic-profiles-configuration) · [English](EN-UO-Topic-profiles-configuration) · [Deutsch](DE-UO-Topic-profiles-configuration) · [Français](FR-UO-Topic-profiles-configuration) · [Italiano](IT-UO-Topic-profiles-configuration) · [Español](ES-UO-Topic-profiles-configuration) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration) · [日本語](JA-UO-Topic-profiles-configuration) · [한국어](KO-UO-Topic-profiles-configuration)

# Profile und Konfiguration

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Profile, Speichereinstellungen, globale Werte und Hotkeys. Der globale Laufzeitwert und die lokale Prozedurvariable haben unterschiedliche Lebensdauern.

## Abschnitte

| Thema | Befehle und Erklärungen |
| --- | --- |
| GetProfile | [UO.GetProfile](DE-UO-Topic-profiles-configuration#uo-getprofile) |
| ProfileName | [UO.ProfileName](DE-UO-Topic-profiles-configuration#uo-profilename) |
| ProfileShardName | [UO.ProfileShardName](DE-UO-Topic-profiles-configuration#uo-profileshardname) |
| ChangeProfile | [UO.ChangeProfile](DE-UO-Topic-profiles-configuration#uo-changeprofile) |
| ExtChangeProfile | [UO.ExtChangeProfile](DE-UO-Topic-profiles-configuration#uo-extchangeprofile) |
| ResetProfile | [UO.ResetProfile](DE-UO-Topic-profiles-configuration#uo-resetprofile) |
| SaveConfig | [UO.SaveConfig](DE-UO-Topic-profiles-configuration#uo-saveconfig) |
| Global Variables | [UO.GetGlobal](DE-UO-Topic-profiles-configuration#uo-getglobal) · [UO.SetGlobal](DE-UO-Topic-profiles-configuration#uo-setglobal) · [UO.GListGet](DE-UO-Topic-profiles-configuration#uo-glistget) · [UO.GListSet](DE-UO-Topic-profiles-configuration#uo-glistset) · [UO.GListSize](DE-UO-Topic-profiles-configuration#uo-glistsize) |
| EasyUO Variables | [UO.GetEasyUO](DE-UO-Topic-profiles-configuration#uo-geteasyuo) · [UO.SetEasyUO](DE-UO-Topic-profiles-configuration#uo-seteasyuo) |
| MUL Path | [UO.SetMulPath](DE-UO-Topic-profiles-configuration#uo-setmulpath) |

<a id="все-команды-темы"></a>
## Alle Theme-Befehle

### Profile

[UO.GetProfile](DE-UO-Topic-profiles-configuration#uo-getprofile) · [UO.ProfileName](DE-UO-Topic-profiles-configuration#uo-profilename) · [UO.ProfileShardName](DE-UO-Topic-profiles-configuration#uo-profileshardname) · [UO.ChangeProfile](DE-UO-Topic-profiles-configuration#uo-changeprofile) · [UO.ExtChangeProfile](DE-UO-Topic-profiles-configuration#uo-extchangeprofile) · [UO.ResetProfile](DE-UO-Topic-profiles-configuration#uo-resetprofile) · [UO.SaveConfig](DE-UO-Topic-profiles-configuration#uo-saveconfig) · [UO.ReqProfile](DE-UO-Topic-profiles-configuration#uo-reqprofile) · [UO.ClientProfilePath](DE-UO-Topic-profiles-configuration#uo-clientprofilepath) · [UO.ClientPath](DE-UO-Topic-profiles-configuration#uo-clientpath) · [UO.SetMulPath](DE-UO-Topic-profiles-configuration#uo-setmulpath)

### Globale Variablen

[UO.GetGlobal](DE-UO-Topic-profiles-configuration#uo-getglobal) · [UO.SetGlobal](DE-UO-Topic-profiles-configuration#uo-setglobal) · [UO.GetEasyUO](DE-UO-Topic-profiles-configuration#uo-geteasyuo) · [UO.SetEasyUO](DE-UO-Topic-profiles-configuration#uo-seteasyuo) · [UO.GListClear](DE-UO-Topic-profiles-configuration#uo-glistclear) · [UO.GListGet](DE-UO-Topic-profiles-configuration#uo-glistget) · [UO.GListPosName](DE-UO-Topic-profiles-configuration#uo-glistposname) · [UO.GListPosValue](DE-UO-Topic-profiles-configuration#uo-glistposvalue) · [UO.GListSet](DE-UO-Topic-profiles-configuration#uo-glistset) · [UO.GListSize](DE-UO-Topic-profiles-configuration#uo-glistsize)

### Hotkeys / Einstellungen

[UO.LoadHotkeys](DE-UO-Topic-profiles-configuration#uo-loadhotkeys) · [UO.SaveHotkeys](DE-UO-Topic-profiles-configuration#uo-savehotkeys) · [UO.Set](DE-UO-Topic-profiles-configuration#uo-set) · [UO.SetDefault](DE-UO-Topic-profiles-configuration#uo-setdefault)

## Beispiele zum Thema

Jede Befehlskarte verfügt über mehrere unabhängige Szenarien: Direktcode, Funktionen und Klassen. Nachfolgend finden Sie ausgewählte kurze Szenarien; Einschränkungen und eine vollständige Analyse sind geplant.

### UO.GetGlobal

[Parameter, Ergebnis und alle Szenarien](DE-UO-Topic-profiles-configuration#uo-getglobal)

```csharp
var text = UO.GetGlobal("manual.delay");
var delayMs = 350;
if (Truth(text != "N/A") && Truth(IsNumeric(text)))
{
    var parsed = Val(text);
    if (Truth(parsed >= 50) && Truth(parsed <= 5000))
    {
        delayMs = checked((int)parsed);
    }
}
await Delay(delayMs);

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
```

### UO.SetGlobal

[Parameter, Ergebnis und alle Szenarien](DE-UO-Topic-profiles-configuration#uo-setglobal)

```csharp
UO.SetGlobal("manual.delay", 350);
UO.SetGlobal("manual.delay", 600);
var text = UO.GetGlobal("manual.delay");
if (Truth(IsNumeric(text)))
{
    await Delay(Val(text));
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
```

## Vollständige Befehlsreferenz

---

<a name="uo-changeprofile"></a>
## UO.ChangeProfile

[Українська](UO-Topic-profiles-configuration#uo-changeprofile) · [Русский](RU-UO-Topic-profiles-configuration#uo-changeprofile) · [English](EN-UO-Topic-profiles-configuration#uo-changeprofile) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-changeprofile) · [Français](FR-UO-Topic-profiles-configuration#uo-changeprofile) · [Italiano](IT-UO-Topic-profiles-configuration#uo-changeprofile) · [Español](ES-UO-Topic-profiles-configuration#uo-changeprofile) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-changeprofile) · [日本語](JA-UO-Topic-profiles-configuration#uo-changeprofile) · [한국어](KO-UO-Topic-profiles-configuration#uo-changeprofile)

<a name="uo-changeprofile-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.ChangeProfile(object? name);
```

Ändert das ausgewählte Profil für die nächste Self-Client-Verbindung, wenn die Sitzung getrennt wird.

<a name="uo-changeprofile-parameter"></a>
### Parameter

- `name` – Gespeicherter Profil-/Charaktername, aufgelöst durch TryResolveProfileCharacter für den ausgewählten Shard. Ein leerer/unbekannter Name ergibt -4.

<a name="uo-changeprofile-rückgabewert"></a>
### Rückgabewert

int: 0 – Auswahl ist vorbereitet; -2 — Managersitzung oder Verbindung/Spielwelt ist aktiv; -3 – mehr als ein Skript wird ausgeführt; -4 – Profilname/Shard ist nicht zulässig.

<a name="uo-changeprofile-verhalten"></a>
### Verhalten

- ChangeProfile übergibt leeres Shard/Zeichen; ExtChangeProfile erlaubt explizite Shards und Zeichen. In der Manager-Sitzung müssen Sie eine andere Sitzung im ClassicUO Manager auswählen – die laufende Sitzung speichert ihr Profil.
- Bei Erfolg wird das aktuelle Profil gespeichert und entladen, LastServerName geändert, die Einstellungen gespeichert und das nächste Zeichen zugewiesen. Die Verbindung selbst startet nicht; Connect wird dafür separat aufgerufen.

<a name="uo-changeprofile-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-changeprofile-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.ChangeProfile("ExampleProfile");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-changeprofile-1-fehlercode-prüfen--direktes-skript"></a>
#### 1. Fehlercode prüfen – direktes Skript

**Parameter und Ablauf:**

- Verwenden Sie den tatsächlich gespeicherten Profilnamen. Ein negativer Code beschreibt einen Fehler.

```csharp
var status = UO.ChangeProfile("ExampleProfile");
UO.Print(Convert.ToString(status));
```

<a name="uo-changeprofile-2-leerer-name--skriptfunktion"></a>
#### 2. Leerer Name – Skriptfunktion

**Parameter und Ablauf:**

- Ein deaktivierter eigenständiger Client ohne andere Verletzung gibt -4 für einen leeren Namen zurück.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var status = UO.ChangeProfile("");
    UO.Print(Convert.ToString(status));
    return null;
}
```

<a name="uo-changeprofile-3-verbindung-nach-erfolgreicher-auswahl---skriptklasse"></a>
#### 3. Verbindung nach erfolgreicher Auswahl - Skriptklasse

**Parameter und Ablauf:**

- Connect wird erst nach dem Code 0 aufgerufen; Die Serverantwort wurde noch nicht bestätigt.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var status = UO.ChangeProfile("ExampleProfile");
        if (Truth(status == 0))
        {
            UO.Connect();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-changeprofile-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-changeprofile-uochangeprofilename--uochangeprofileany"></a>
#### `UO.ChangeProfile(name)` — `UO.ChangeProfile(Any)`

**Parameter:** `name` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-4#helper-48e2e9ffdaced83c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ChangeProfileSelection`](DE-Runtime-Helpers-8#helper-8cd1cf66093f5349): `bridge.ChangeProfileSelection(Text(0), string.Empty, string.Empty)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "changeprofile":

                    return new InjectionValue(bridge.ChangeProfileSelection(Text(0), string.Empty, string.Empty));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clientpath"></a>
## UO.ClientPath

[Українська](UO-Topic-profiles-configuration#uo-clientpath) · [Русский](RU-UO-Topic-profiles-configuration#uo-clientpath) · [English](EN-UO-Topic-profiles-configuration#uo-clientpath) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-clientpath) · [Français](FR-UO-Topic-profiles-configuration#uo-clientpath) · [Italiano](IT-UO-Topic-profiles-configuration#uo-clientpath) · [Español](ES-UO-Topic-profiles-configuration#uo-clientpath) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-clientpath) · [日本語](JA-UO-Topic-profiles-configuration#uo-clientpath) · [한국어](KO-UO-Topic-profiles-configuration#uo-clientpath)

<a name="uo-clientpath-c-signaturen"></a>
### C#-Signaturen

```csharp
string UO.ClientPath();
```

Gibt das Installations-/ausführbare Verzeichnis des Clients zurück.

<a name="uo-clientpath-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-clientpath-rückgabewert"></a>
### Rückgabewert

string – Pfad zum Verzeichnis. Es ist nicht bool, kein Array und nicht ID. Ein leerer Pfad bedeutet, dass der Wert nicht verfügbar ist; Verwenden Sie es nicht als Ihren aktuellen Standardarbeitsordner.

<a name="uo-clientpath-verhalten"></a>
### Verhalten

- Lesen Sie CUOEnviroment.ExecutablePath. Dabei handelt es sich nicht um eine Fahrtroute, eine Liste von Wegpunkten, einen Skriptordner oder einen Pfad zu Spieldaten.
- Der Befehl liest nur den Pfad, öffnet, erstellt oder speichert nichts. Das nachgestellte Trennzeichen sollte nicht angenommen werden; Das Hilfsbeispiel fügt es bei Bedarf hinzu.
- Der Name ist der Spiel-/Clientname API und wird mit UO geschrieben. ClientPath gibt das Client-Verzeichnis zurück, ClientProfilePath gibt das aktive Profilverzeichnis zurück.

<a name="uo-clientpath-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-clientpath-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.ClientPath();
UO.Print("ClientPath: " + Convert.ToString(result));
```

<a name="uo-clientpath-1-lesepfad--direktes-skript"></a>
#### 1. Lesepfad – direktes Skript

**Parameter und Ablauf:**

- Es gibt keine Argumente. Ordner - Zeichenfolge; ein leerer Wert wird separat verarbeitet.

```csharp
var folder = UO.ClientPath();
if (Truth(folder == ""))
{
    UO.Print("Folder is not available");
    return null;
}
UO.Print(folder);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clientpath-2-client-ordner-mit-profilordner-vergleichen--skriptfunktion"></a>
#### 2. Client-Ordner mit Profilordner vergleichen – Skriptfunktion

**Parameter und Ablauf:**

- Diese Ordner haben unterschiedliche Zwecke. Das Skript gibt beide Zeilen aus, ohne die Konfiguration oder das Profil zu ändern.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var client = UO.ClientPath();
    var profile = UO.ClientProfilePath();
    UO.Print("Client: " + client);
    if (Truth(profile == ""))
    {
        UO.Print("No current profile");
    }
    else
    {
        UO.Print("Profile: " + profile);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clientpath-3-vollständige-funktion-zum-erstellen-des-pfads-zu-ihrer-datei--skriptklasse"></a>
#### 3. Vollständige Funktion zum Erstellen des Pfads zu Ihrer Datei – Skriptklasse

**Parameter und Ablauf:**

- ChildPath wird vollständig angezeigt: Ordner ist das resultierende Verzeichnis, Blatt ist der Dateiname. Dies ist eine Zeichenfolgenverkettung für einen bestimmten Namen, kein universeller Pfadnormalisierer.
- Die Datei wird nicht erstellt oder gelesen; Zuerst können Sie die resultierende Zeichenfolge überprüfen.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var folder = UO.ClientPath();
        var filePath = ChildPath(folder, "sample.json");
        if (Truth(filePath != ""))
        {
            UO.Print("Example path: " + filePath);
        }

        return null;
    }

    dynamic ChildPath(dynamic folder, dynamic leaf)
    {
        if (Truth(folder == ""))
        {
            return "";
        }

        var last = Right(folder, 1);
        if (Truth(last == "/") || Truth(last == "\\"))
        {
            return folder + leaf;
        }

        return folder + "/" + leaf;
    }

    string Right(object? value, int count)
    {
        string text = Convert.ToString(value) ?? "";
        return text[Math.Max(0, text.Length - count)..];
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clientpath-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-clientpath-uoclientpath--uoclientpath"></a>
#### `UO.ClientPath()` — `UO.ClientPath()`

**Parameter:** Keine Parameter.

**Ergebnis:** `string` / `String`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-C#helper-cd6115196f08b7e0).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientPath`](DE-Runtime-Helpers-3#helper-3422af6b90270cdd): `bridge.ClientPath`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "clientpath": return new InjectionValue(bridge.ClientPath);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clientprofilepath"></a>
## UO.ClientProfilePath

[Українська](UO-Topic-profiles-configuration#uo-clientprofilepath) · [Русский](RU-UO-Topic-profiles-configuration#uo-clientprofilepath) · [English](EN-UO-Topic-profiles-configuration#uo-clientprofilepath) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-clientprofilepath) · [Français](FR-UO-Topic-profiles-configuration#uo-clientprofilepath) · [Italiano](IT-UO-Topic-profiles-configuration#uo-clientprofilepath) · [Español](ES-UO-Topic-profiles-configuration#uo-clientprofilepath) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-clientprofilepath) · [日本語](JA-UO-Topic-profiles-configuration#uo-clientprofilepath) · [한국어](KO-UO-Topic-profiles-configuration#uo-clientprofilepath)

<a name="uo-clientprofilepath-c-signaturen"></a>
### C#-Signaturen

```csharp
string UO.ClientProfilePath();
```

Gibt das aktuelle Clientprofilverzeichnis zurück.

<a name="uo-clientprofilepath-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-clientprofilepath-rückgabewert"></a>
### Rückgabewert

string – Pfad zum Verzeichnis. Es ist nicht bool, kein Array und nicht ID. Ein leerer Pfad bedeutet, dass der Wert nicht verfügbar ist; Verwenden Sie es nicht als Ihren aktuellen Standardarbeitsordner.

<a name="uo-clientprofilepath-verhalten"></a>
### Verhalten

- Lesen Sie ProfileManager.ProfilePath; Wenn das Profil noch nicht ausgewählt wurde, wird ein leerer String zurückgegeben. Der Anruf selbst erstellt kein Profil und überträgt keine Einstellungen.
- Der Befehl liest nur den Pfad, öffnet, erstellt oder speichert nichts. Das nachgestellte Trennzeichen sollte nicht angenommen werden; Das Hilfsbeispiel fügt es bei Bedarf hinzu.
- Der Name ist der Spiel-/Clientname API und wird mit UO geschrieben. ClientPath gibt das Client-Verzeichnis zurück, ClientProfilePath gibt das aktive Profilverzeichnis zurück.

<a name="uo-clientprofilepath-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-clientprofilepath-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.ClientProfilePath();
UO.Print("ClientProfilePath: " + Convert.ToString(result));
```

<a name="uo-clientprofilepath-1-lesepfad--direktes-skript"></a>
#### 1. Lesepfad – direktes Skript

**Parameter und Ablauf:**

- Es gibt keine Argumente. Ordner - Zeichenfolge; ein leerer Wert wird separat verarbeitet.

```csharp
var folder = UO.ClientProfilePath();
if (Truth(folder == ""))
{
    UO.Print("Folder is not available");
    return null;
}
UO.Print(folder);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clientprofilepath-2-client-ordner-mit-profilordner-vergleichen--skriptfunktion"></a>
#### 2. Client-Ordner mit Profilordner vergleichen – Skriptfunktion

**Parameter und Ablauf:**

- Diese Ordner haben unterschiedliche Zwecke. Das Skript gibt beide Zeilen aus, ohne die Konfiguration oder das Profil zu ändern.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var client = UO.ClientPath();
    var profile = UO.ClientProfilePath();
    UO.Print("Client: " + client);
    if (Truth(profile == ""))
    {
        UO.Print("No current profile");
    }
    else
    {
        UO.Print("Profile: " + profile);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clientprofilepath-3-vollständige-funktion-zum-erstellen-des-pfads-zu-ihrer-datei--skriptklasse"></a>
#### 3. Vollständige Funktion zum Erstellen des Pfads zu Ihrer Datei – Skriptklasse

**Parameter und Ablauf:**

- ChildPath wird vollständig angezeigt: Ordner ist das resultierende Verzeichnis, Blatt ist der Dateiname. Dies ist eine Zeichenfolgenverkettung für einen bestimmten Namen, kein universeller Pfadnormalisierer.
- Die Datei wird nicht erstellt oder gelesen; Zuerst können Sie die resultierende Zeichenfolge überprüfen.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var folder = UO.ClientProfilePath();
        var filePath = ChildPath(folder, "sample.json");
        if (Truth(filePath != ""))
        {
            UO.Print("Example path: " + filePath);
        }

        return null;
    }

    dynamic ChildPath(dynamic folder, dynamic leaf)
    {
        if (Truth(folder == ""))
        {
            return "";
        }

        var last = Right(folder, 1);
        if (Truth(last == "/") || Truth(last == "\\"))
        {
            return folder + leaf;
        }

        return folder + "/" + leaf;
    }

    string Right(object? value, int count)
    {
        string text = Convert.ToString(value) ?? "";
        return text[Math.Max(0, text.Length - count)..];
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clientprofilepath-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-clientprofilepath-uoclientprofilepath--uoclientprofilepath"></a>
#### `UO.ClientProfilePath()` — `UO.ClientProfilePath()`

**Parameter:** Keine Parameter.

**Ergebnis:** `string` / `String`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-A#helper-a7ddadfc918f28b2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CurrentProfilePath`](DE-Runtime-Helpers-0#helper-03791d9cd245078e): `bridge.CurrentProfilePath`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "shardpath":

                case "clientprofilepath": return new InjectionValue(bridge.CurrentProfilePath);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-extchangeprofile"></a>
## UO.ExtChangeProfile

[Українська](UO-Topic-profiles-configuration#uo-extchangeprofile) · [Русский](RU-UO-Topic-profiles-configuration#uo-extchangeprofile) · [English](EN-UO-Topic-profiles-configuration#uo-extchangeprofile) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-extchangeprofile) · [Français](FR-UO-Topic-profiles-configuration#uo-extchangeprofile) · [Italiano](IT-UO-Topic-profiles-configuration#uo-extchangeprofile) · [Español](ES-UO-Topic-profiles-configuration#uo-extchangeprofile) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-extchangeprofile) · [日本語](JA-UO-Topic-profiles-configuration#uo-extchangeprofile) · [한국어](KO-UO-Topic-profiles-configuration#uo-extchangeprofile)

<a name="uo-extchangeprofile-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.ExtChangeProfile(object? profileName);
dynamic UO.ExtChangeProfile(object? profileName, object? shardName);
dynamic UO.ExtChangeProfile(object? profileName, object? shardName, object? charName);
```

Ändert das ausgewählte Profil für die nächste Self-Client-Verbindung, wenn die Sitzung getrennt wird.

<a name="uo-extchangeprofile-parameter"></a>
### Parameter

- `profileName` – Gespeicherter Profil-/Charaktername, aufgelöst durch TryResolveProfileCharacter für den ausgewählten Shard. Ein leerer/unbekannter Name ergibt -4.
- `shardName` – Optionaler Shard-Name. Ein leerer Wert verwendet CurrentProfile.ServerName, World.ServerName oder LastServerName.
- `charName` – Optionaler Charaktername. Ein leerer Wert verwendet den gespeicherten Profilnamen.

<a name="uo-extchangeprofile-rückgabewert"></a>
### Rückgabewert

int: 0 – Auswahl ist vorbereitet; -2 — Managersitzung oder Verbindung/Spielwelt ist aktiv; -3 – mehr als ein Skript wird ausgeführt; -4 – Profilname/Shard ist nicht zulässig.

<a name="uo-extchangeprofile-verhalten"></a>
### Verhalten

- ChangeProfile übergibt leeres Shard/Zeichen; ExtChangeProfile erlaubt explizite Shards und Zeichen. In der Manager-Sitzung müssen Sie eine andere Sitzung im ClassicUO Manager auswählen – die laufende Sitzung speichert ihr Profil.
- Bei Erfolg wird das aktuelle Profil gespeichert und entladen, LastServerName geändert, die Einstellungen gespeichert und das nächste Zeichen zugewiesen. Die Verbindung selbst startet nicht; Connect wird dafür separat aufgerufen.

<a name="uo-extchangeprofile-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-extchangeprofile-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.ExtChangeProfile("ExampleProfile");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-extchangeprofile-1-fehlercode-prüfen--direktes-skript"></a>
#### 1. Fehlercode prüfen – direktes Skript

**Parameter und Ablauf:**

- Verwenden Sie den tatsächlich gespeicherten Profilnamen. Ein negativer Code beschreibt einen Fehler.

```csharp
var status = UO.ExtChangeProfile("ExampleProfile");
UO.Print(Convert.ToString(status));
```

<a name="uo-extchangeprofile-2-leerer-name--skriptfunktion"></a>
#### 2. Leerer Name – Skriptfunktion

**Parameter und Ablauf:**

- Ein deaktivierter eigenständiger Client ohne andere Verletzung gibt -4 für einen leeren Namen zurück.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var status = UO.ExtChangeProfile("");
    UO.Print(Convert.ToString(status));
    return null;
}
```

<a name="uo-extchangeprofile-3-verbindung-nach-erfolgreicher-auswahl---skriptklasse"></a>
#### 3. Verbindung nach erfolgreicher Auswahl - Skriptklasse

**Parameter und Ablauf:**

- Connect wird erst nach dem Code 0 aufgerufen; Die Serverantwort wurde noch nicht bestätigt.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var status = UO.ExtChangeProfile("ExampleProfile");
        if (Truth(status == 0))
        {
            UO.Connect();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-extchangeprofile-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-extchangeprofile-uoextchangeprofileprofilename--uoextchangeprofileany"></a>
#### `UO.ExtChangeProfile(profileName)` — `UO.ExtChangeProfile(Any)`

**Parameter:** `profileName` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-0#helper-01a1be0f4a8d445a).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ChangeProfileSelection`](DE-Runtime-Helpers-8#helper-8cd1cf66093f5349): `bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "extchangeprofile":

                {

                    string requestedProfile = Text(0);

                    string requestedShard = arguments.Length > 1 ? Text(1) : string.Empty;

                    string requestedCharacter = arguments.Length > 2 ? Text(2) : string.Empty;

                    return new InjectionValue(bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter));

                }
```

<a name="uo-extchangeprofile-uoextchangeprofileprofilename-shardname--uoextchangeprofileanyany"></a>
#### `UO.ExtChangeProfile(profileName, shardName)` — `UO.ExtChangeProfile(Any,Any)`

**Parameter:** `profileName` (Any), `shardName` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-0#helper-01a1be0f4a8d445a).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ChangeProfileSelection`](DE-Runtime-Helpers-8#helper-8cd1cf66093f5349): `bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "extchangeprofile":

                {

                    string requestedProfile = Text(0);

                    string requestedShard = arguments.Length > 1 ? Text(1) : string.Empty;

                    string requestedCharacter = arguments.Length > 2 ? Text(2) : string.Empty;

                    return new InjectionValue(bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter));

                }
```

<a name="uo-extchangeprofile-uoextchangeprofileprofilename-shardname-charname--uoextchangeprofileanyanyany"></a>
#### `UO.ExtChangeProfile(profileName, shardName, charName)` — `UO.ExtChangeProfile(Any,Any,Any)`

**Parameter:** `profileName` (Any), `shardName` (Any), `charName` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-0#helper-01a1be0f4a8d445a).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ChangeProfileSelection`](DE-Runtime-Helpers-8#helper-8cd1cf66093f5349): `bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "extchangeprofile":

                {

                    string requestedProfile = Text(0);

                    string requestedShard = arguments.Length > 1 ? Text(1) : string.Empty;

                    string requestedCharacter = arguments.Length > 2 ? Text(2) : string.Empty;

                    return new InjectionValue(bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter));

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-glistclear"></a>
## UO.GListClear

[Українська](UO-Topic-profiles-configuration#uo-glistclear) · [Русский](RU-UO-Topic-profiles-configuration#uo-glistclear) · [English](EN-UO-Topic-profiles-configuration#uo-glistclear) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-glistclear) · [Français](FR-UO-Topic-profiles-configuration#uo-glistclear) · [Italiano](IT-UO-Topic-profiles-configuration#uo-glistclear) · [Español](ES-UO-Topic-profiles-configuration#uo-glistclear) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-glistclear) · [日本語](JA-UO-Topic-profiles-configuration#uo-glistclear) · [한국어](KO-UO-Topic-profiles-configuration#uo-glistclear)

<a name="uo-glistclear-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.GListClear();
```

Löscht die gesamte temporäre Liste vor einer neuen Reihe von Aktionen.

<a name="uo-glistclear-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-glistclear-rückgabewert"></a>
### Rückgabewert

void - kein Ergebnis. Nach dem Löschen gibt GListSize() 0 zurück.

<a name="uo-glistclear-verhalten"></a>
### Verhalten

- Die Liste gehört zur Laufzeitinstanz. Andere Skriptausführungen haben ihre eigenen Listen. GList ist kein gemeinsam genutzter profilübergreifender Speicher. Diese Befehle schreiben keine Datei und geben keinen gespeicherten Profilstatus ein. Die neue Laufzeit erhält eine leere Liste. Es ist auch keine var/Variablendeklaration und nicht UO.SetGlobal.
- Der neue Name wird am Ende hinzugefügt. Durch die Wiederholung eines Namens, bei dem die Groß-/Kleinschreibung nicht beachtet wird, werden Bedeutung und Schreibweise des Namens an der ursprünglichen Stelle ersetzt. Beim Lesen wird nichts gelöscht. Wenn Sie stabile Indizes benötigen, können Sie während einer Suche keine Datensätze löschen oder hinzufügen.
- Die Vorgänge sind lokal: keine Pakete, keine Objektsuche, keine Latenz. Set/Get sucht nacheinander nach dem Namen; Für größere Mengen verwenden Sie Dictionary. Es gibt keinen separaten Befehl zum Löschen eines Schlüssels in dieser Familie; Clear löscht alle Einträge.

<a name="uo-glistclear-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-glistclear-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.GListClear");
UO.GListClear();
```

<a name="uo-glistclear-1-glistclear--1--direktes-skript"></a>
#### 1. GListClear – 1 – direktes Skript

**Parameter und Ablauf:**

- Clear entfernt beide Regeln, Size bestätigt Leere. Die Gegenstände des Charakters bleiben an Ort und Stelle.

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
UO.GListClear();
if (Truth(UO.GListSize() == 0))
{
    UO.Print("Batch rules cleared");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistclear-2-glistclear--2--skriptfunktion"></a>
#### 2. GListClear — 2 — Skriptfunktion

**Parameter und Ablauf:**

- Alte Regeln werden entfernt, bevor Erz hinzugefügt wird; Die Suche zeigt nur die neue Regel mit graphic 0x19B9.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GListClear();
    UO.GListSet("bandage", 0x0E21);
    UO.GListSet("gold", 0x0EED);
    UO.GListClear();
    UO.GListSet("ore", 0x19B9);
    var i = 0;
    while (Truth(i < UO.GListSize()))
    {
        var name = UO.GListPosName(i);
        var graphic = UO.GListPosValue(i);
        UO.Print(name + " | graphic: " + Convert.ToString(graphic));
        i = i + 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistclear-3-glistclear--3--szenarioklasse"></a>
#### 3. GListClear – 3 – Szenarioklasse

**Parameter und Ablauf:**

- Eine zuvor eingelesene Rufnummer bleibt auch nach dem Löschen der Liste verfügbar. Die Liste enthält bereits 0 Einträge.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.GListClear();
        UO.GListSet("bandage", 0x0E21);
        UO.GListSet("gold", 0x0EED);
        var retained = UO.GListGet("bandage");
        UO.GListClear();
        UO.Print("Retained graphic: " + Convert.ToString(retained));
        UO.Print("Remaining entries: " + Convert.ToString(UO.GListSize()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-glistclear-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-glistclear-uoglistclear--uoglistclear"></a>
#### `UO.GListClear()` — `UO.GListClear()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GListClear`](DE-Runtime-Helpers-0#helper-0185522eca3ac0ef).

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void GListClear() => globalList.Clear();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-glistget"></a>
## UO.GListGet

[Українська](UO-Topic-profiles-configuration#uo-glistget) · [Русский](RU-UO-Topic-profiles-configuration#uo-glistget) · [English](EN-UO-Topic-profiles-configuration#uo-glistget) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-glistget) · [Français](FR-UO-Topic-profiles-configuration#uo-glistget) · [Italiano](IT-UO-Topic-profiles-configuration#uo-glistget) · [Español](ES-UO-Topic-profiles-configuration#uo-glistget) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-glistget) · [日本語](JA-UO-Topic-profiles-configuration#uo-glistget) · [한국어](KO-UO-Topic-profiles-configuration#uo-glistget)

<a name="uo-glistget-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GListGet(object? nameValue);
```

Liest einen Wert aus einer temporären Liste nach Regel- oder Zählernamen.

<a name="uo-glistget-parameter"></a>
### Parameter

- `nameValue` — object? wird in einen String umgewandelt. Namen werden ohne Berücksichtigung der Groß- und Kleinschreibung verglichen: „bandage“ und „BANDAGE“ sind ein Schlüssel. Es wird empfohlen, einen nicht leeren Zeichenfolgennamen zu verwenden. ein leerer Name ist ebenfalls akzeptabel.

<a name="uo-glistget-rückgabewert"></a>
### Rückgabewert

object? — gespeicherter Wert mit demselben Typ. Wenn kein Schlüssel vorhanden ist, int 0. Das erhaltene 0 ist vom fehlenden GListGet nicht zu unterscheiden; Überprüfen Sie die Namen.

<a name="uo-glistget-verhalten"></a>
### Verhalten

- Die Liste gehört zur Laufzeitinstanz. Andere Skriptausführungen haben ihre eigenen Listen. GList ist kein gemeinsam genutzter profilübergreifender Speicher. Diese Befehle schreiben keine Datei und geben keinen gespeicherten Profilstatus ein. Die neue Laufzeit erhält eine leere Liste. Es ist auch keine var/Variablendeklaration und nicht UO.SetGlobal.
- Der neue Name wird am Ende hinzugefügt. Durch die Wiederholung eines Namens, bei dem die Groß-/Kleinschreibung nicht beachtet wird, werden Bedeutung und Schreibweise des Namens an der ursprünglichen Stelle ersetzt. Beim Lesen wird nichts gelöscht. Wenn Sie stabile Indizes benötigen, können Sie während einer Suche keine Datensätze löschen oder hinzufügen.
- Die Vorgänge sind lokal: keine Pakete, keine Objektsuche, keine Latenz. Set/Get sucht nacheinander nach dem Namen; Für größere Mengen verwenden Sie Dictionary. Es gibt keinen separaten Befehl zum Löschen eines Schlüssels in dieser Familie; Clear löscht alle Einträge.

<a name="uo-glistget-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-glistget-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
UO.GListSet("simple_value", 42);
object? result = UO.GListGet("simple_value");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-glistget-1-glistget--1--direktes-skript"></a>
#### 1. GListGet – 1 – direktes Skript

**Parameter und Ablauf:**

- BANDAGE findet den Verbandsschlüssel. 0x0E21 – graphic Verband, nicht sein einzigartiger serial.

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
var graphic = UO.GListGet("BANDAGE");
if (Truth(graphic == 0x0E21))
{
    UO.Print("Bandage rule selected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistget-2-glistget--2--skriptfunktion"></a>
#### 2. GListGet — 2 — Skriptfunktion

**Parameter und Ablauf:**

- Die vollständige Funktion HasEntry iteriert durch Namen; also ist 0 in verarbeitet etwas anderes als fehlend. Für eigene Schlüssel werden hier ASCII-Namen verwendet.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GListClear();
    UO.GListSet("processed", 0);
    if (Truth(HasEntry("processed")))
    {
        var count = UO.GListGet("processed");
        UO.Print("Recorded count: " + Convert.ToString(count));
    }

    if (!(Truth(HasEntry("missing"))))
    {
        UO.Print("No entry named missing");
    }

    return null;
}

dynamic HasEntry(dynamic name)
{
    var i = 0;
    while (Truth(i < UO.GListSize()))
    {
        if (Truth(Convert.ToString(UO.GListPosName(i)) == Convert.ToString(name)))
        {
            return true;
        }

        i = i + 1;
    }

    return false;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistget-3-glistget--3--szenarioklasse"></a>
#### 3. GListGet – 3 – Szenarioklasse

**Parameter und Ablauf:**

- Verzögerung – Anzahl der Millisekunden; UO.Wait wird nur für einen Wert im Bereich 50–5000 aufgerufen. Das Beispiel wartet 350 ms.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        UO.GListClear();
        UO.GListSet("delay", 350);
        var delayMs = UO.GListGet("delay");
        if (Truth(delayMs >= 50) && Truth(delayMs <= 5000))
        {
            await Delay(delayMs);
        }
        else
        {
            UO.Print("Delay outside the accepted range");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-glistget-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-glistget-uoglistgetnamevalue--uoglistgetany"></a>
#### `UO.GListGet(nameValue)` — `UO.GListGet(Any)`

**Parameter:** `nameValue` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GListGet`](DE-Runtime-Helpers-0#helper-07e0ea2a2ee1cbee).
- [`InjectionScript.Runtime.InjectionValue.ToString`](DE-Runtime-Helpers-6#helper-62aab63838058ca3): `nameValue.ToString()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GListGet(InjectionValue nameValue)

        {

            string name = nameValue.ToString();

            int index = globalList.FindIndex(pair => pair.Key.Equals(name, StringComparison.OrdinalIgnoreCase));

            return index >= 0 ? globalList[index].Value : InjectionValue.Zero;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-glistposname"></a>
## UO.GListPosName

[Українська](UO-Topic-profiles-configuration#uo-glistposname) · [Русский](RU-UO-Topic-profiles-configuration#uo-glistposname) · [English](EN-UO-Topic-profiles-configuration#uo-glistposname) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-glistposname) · [Français](FR-UO-Topic-profiles-configuration#uo-glistposname) · [Italiano](IT-UO-Topic-profiles-configuration#uo-glistposname) · [Español](ES-UO-Topic-profiles-configuration#uo-glistposname) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-glistposname) · [日本語](JA-UO-Topic-profiles-configuration#uo-glistposname) · [한국어](KO-UO-Topic-profiles-configuration#uo-glistposname)

<a name="uo-glistposname-c-signaturen"></a>
### C#-Signaturen

```csharp
string UO.GListPosName(object? index);
```

Liest den Datensatznamen anhand seiner Position, um die Regeln aufzuzählen.

<a name="uo-glistposname-parameter"></a>
### Parameter

- `index` - int: Index von 0 bis GListSize()-1 einschließlich. Es handelt sich nicht um serial, graphic oder die Anzahl der Einheiten im Stapel.

<a name="uo-glistposname-rückgabewert"></a>
### Rückgabewert

string ist der Name in der zuletzt aufgezeichneten Form des Registers. Ungültiger Index gibt „“ zurück; ein leerer Schlüssel gibt auch „“ zurück.

<a name="uo-glistposname-verhalten"></a>
### Verhalten

- Die Liste gehört zur Laufzeitinstanz. Andere Skriptausführungen haben ihre eigenen Listen. GList ist kein gemeinsam genutzter profilübergreifender Speicher. Diese Befehle schreiben keine Datei und geben keinen gespeicherten Profilstatus ein. Die neue Laufzeit erhält eine leere Liste. Es ist auch keine var/Variablendeklaration und nicht UO.SetGlobal.
- Der neue Name wird am Ende hinzugefügt. Durch die Wiederholung eines Namens, bei dem die Groß-/Kleinschreibung nicht beachtet wird, werden Bedeutung und Schreibweise des Namens an der ursprünglichen Stelle ersetzt. Beim Lesen wird nichts gelöscht. Wenn Sie stabile Indizes benötigen, können Sie während einer Suche keine Datensätze löschen oder hinzufügen.
- Die Vorgänge sind lokal: keine Pakete, keine Objektsuche, keine Latenz. Set/Get sucht nacheinander nach dem Namen; Für größere Mengen verwenden Sie Dictionary. Es gibt keinen separaten Befehl zum Löschen eines Schlüssels in dieser Familie; Clear löscht alle Einträge.

<a name="uo-glistposname-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-glistposname-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
UO.GListClear();
UO.GListSet("simple_value", 42);
var result = UO.GListPosName(0);
UO.Print("GListPosName: " + Convert.ToString(result));
```

<a name="uo-glistposname-1-glistposname--1--direktes-skript"></a>
#### 1. GListPosName – 1 – direktes Skript

**Parameter und Ablauf:**

- Der Index 0 bedeutet die erste Regel. Vor dem Lesen wird überprüft, ob die Liste nicht leer ist.

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
if (Truth(UO.GListSize() > 0))
{
    var first = UO.GListPosName(0);
    UO.Print("First rule: " + first);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistposname-2-glistposname--2--skriptfunktion"></a>
#### 2. GListPosName — 2 — Skriptfunktion

**Parameter und Ablauf:**

- HasEntry gibt „true“ für einen geschriebenen Nullzähler und „false“ für einen fehlenden Namen zurück.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GListClear();
    UO.GListSet("processed", 0);
    if (Truth(HasEntry("processed")))
    {
        var count = UO.GListGet("processed");
        UO.Print("Recorded count: " + Convert.ToString(count));
    }

    if (!(Truth(HasEntry("missing"))))
    {
        UO.Print("No entry named missing");
    }

    return null;
}

dynamic HasEntry(dynamic name)
{
    var i = 0;
    while (Truth(i < UO.GListSize()))
    {
        if (Truth(Convert.ToString(UO.GListPosName(i)) == Convert.ToString(name)))
        {
            return true;
        }

        i = i + 1;
    }

    return false;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistposname-3-glistposname--3--szenarioklasse"></a>
#### 3. GListPosName – 3 – Szenarioklasse

**Parameter und Ablauf:**

- Durch Wiederholen von BANDAGE ändert sich die Schreibweise des Namens an der ersten Position; Gold bleibt Zweiter.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.GListClear();
        UO.GListSet("bandage", 0x0E21);
        UO.GListSet("gold", 0x0EED);
        UO.GListSet("BANDAGE", 0x0E21);
        var i = 0;
        while (Truth(i < UO.GListSize()))
        {
            var name = UO.GListPosName(i);
            var graphic = UO.GListPosValue(i);
            UO.Print(name + " | graphic: " + Convert.ToString(graphic));
            i = i + 1;
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-glistposname-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-glistposname-uoglistposnameindex--uoglistposnameinteger"></a>
#### `UO.GListPosName(index)` — `UO.GListPosName(Integer)`

**Parameter:** `index` (Integer)

**Ergebnis:** `string` / `String`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GListPosName`](DE-Runtime-Helpers-1#helper-149313f30e67ae7e).

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string GListPosName(int index) => index >= 0 && index < globalList.Count ? globalList[index].Key : string.Empty;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-glistposvalue"></a>
## UO.GListPosValue

[Українська](UO-Topic-profiles-configuration#uo-glistposvalue) · [Русский](RU-UO-Topic-profiles-configuration#uo-glistposvalue) · [English](EN-UO-Topic-profiles-configuration#uo-glistposvalue) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-glistposvalue) · [Français](FR-UO-Topic-profiles-configuration#uo-glistposvalue) · [Italiano](IT-UO-Topic-profiles-configuration#uo-glistposvalue) · [Español](ES-UO-Topic-profiles-configuration#uo-glistposvalue) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-glistposvalue) · [日本語](JA-UO-Topic-profiles-configuration#uo-glistposvalue) · [한국어](KO-UO-Topic-profiles-configuration#uo-glistposvalue)

<a name="uo-glistposvalue-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GListPosValue(object? index);
```

Liest den Wert eines Eintrags nach Position, z. B. graphic, aus einer vorab ausgefüllten Liste.

<a name="uo-glistposvalue-parameter"></a>
### Parameter

- `index` - int: Index von 0 bis GListSize()-1 einschließlich. Es handelt sich nicht um serial, graphic oder die Anzahl der Einheiten im Stapel.

<a name="uo-glistposvalue-rückgabewert"></a>
### Rückgabewert

object? — Wert mit erhaltenem Typ; Ungültiger Index gibt int 0 zurück. Überprüfen Sie die Grenzen, da echtes 0 akzeptabel ist.

<a name="uo-glistposvalue-verhalten"></a>
### Verhalten

- Die Liste gehört zur Laufzeitinstanz. Andere Skriptausführungen haben ihre eigenen Listen. GList ist kein gemeinsam genutzter profilübergreifender Speicher. Diese Befehle schreiben keine Datei und geben keinen gespeicherten Profilstatus ein. Die neue Laufzeit erhält eine leere Liste. Es ist auch keine var/Variablendeklaration und nicht UO.SetGlobal.
- Der neue Name wird am Ende hinzugefügt. Durch die Wiederholung eines Namens, bei dem die Groß-/Kleinschreibung nicht beachtet wird, werden Bedeutung und Schreibweise des Namens an der ursprünglichen Stelle ersetzt. Beim Lesen wird nichts gelöscht. Wenn Sie stabile Indizes benötigen, können Sie während einer Suche keine Datensätze löschen oder hinzufügen.
- Die Vorgänge sind lokal: keine Pakete, keine Objektsuche, keine Latenz. Set/Get sucht nacheinander nach dem Namen; Für größere Mengen verwenden Sie Dictionary. Es gibt keinen separaten Befehl zum Löschen eines Schlüssels in dieser Familie; Clear löscht alle Einträge.

<a name="uo-glistposvalue-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-glistposvalue-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
UO.GListClear();
UO.GListSet("simple_value", 42);
object? result = UO.GListPosValue(0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-glistposvalue-1-glistposvalue--1--direktes-skript"></a>
#### 1. GListPosValue – 1 – direktes Skript

**Parameter und Ablauf:**

- Der Index 1 wählt das zweite Regelgold aus. Vor dem Lesen des Werts erfolgt die Prüfung der Grenzen.

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
var index = 1;
if (Truth(index >= 0) && Truth(index < UO.GListSize()))
{
    var graphic = UO.GListPosValue(index);
    UO.Print("Second rule graphic: " + Convert.ToString(graphic));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistposvalue-2-glistposvalue--2--skriptfunktion"></a>
#### 2. GListPosValue — 2 — Skriptfunktion

**Parameter und Ablauf:**

- Brute Force sucht in den Regeln nach dem graphic-Verband, nicht nach dem Gegenstand in der Welt; Es werden keine Spielanfragen gesendet.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GListClear();
    UO.GListSet("bandage", 0x0E21);
    UO.GListSet("gold", 0x0EED);
    var total = UO.GListSize();
    var i = 0;
    while (Truth(i < total))
    {
        var graphic = UO.GListPosValue(i);
        if (Truth(graphic == 0x0E21))
        {
            UO.Print("Bandage rule at index " + Convert.ToString(i));
        }

        i = i + 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistposvalue-3-glistposvalue--3--szenarioklasse"></a>
#### 3. GListPosValue – 3 – Szenarioklasse

**Parameter und Ablauf:**

- Der Index 0 existiert, daher ist der Wert 0 ein gültiger Zähler; Die Überprüfung des Werts auf Nicht-Null wäre hier ein Fehler.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.GListClear();
        UO.GListSet("processed", 0);
        var index = 0;
        if (Truth(index < UO.GListSize()))
        {
            var count = UO.GListPosValue(index);
            UO.Print("Valid zero count: " + Convert.ToString(count));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-glistposvalue-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-glistposvalue-uoglistposvalueindex--uoglistposvalueinteger"></a>
#### `UO.GListPosValue(index)` — `UO.GListPosValue(Integer)`

**Parameter:** `index` (Integer)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GListPosValue`](DE-Runtime-Helpers-A#helper-ae7ded435b32a801).

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GListPosValue(int index) => index >= 0 && index < globalList.Count ? globalList[index].Value : InjectionValue.Zero;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-glistset"></a>
## UO.GListSet

[Українська](UO-Topic-profiles-configuration#uo-glistset) · [Русский](RU-UO-Topic-profiles-configuration#uo-glistset) · [English](EN-UO-Topic-profiles-configuration#uo-glistset) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-glistset) · [Français](FR-UO-Topic-profiles-configuration#uo-glistset) · [Italiano](IT-UO-Topic-profiles-configuration#uo-glistset) · [Español](ES-UO-Topic-profiles-configuration#uo-glistset) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-glistset) · [日本語](JA-UO-Topic-profiles-configuration#uo-glistset) · [한국어](KO-UO-Topic-profiles-configuration#uo-glistset)

<a name="uo-glistset-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.GListSet(object? nameValue, object? value);
```

Schreibt einen benannten Wert in eine temporäre Liste: zum Beispiel graphic Beuteregeln oder Zähler für verarbeitete Gegenstände.

<a name="uo-glistset-parameter"></a>
### Parameter

- `nameValue` — object? wird in einen String umgewandelt. Namen werden ohne Berücksichtigung der Groß- und Kleinschreibung verglichen: „bandage“ und „BANDAGE“ sind ein Schlüssel. Es wird empfohlen, einen nicht leeren Zeichenfolgennamen zu verwenden. ein leerer Name ist ebenfalls akzeptabel.

<a name="uo-glistset-rückgabewert"></a>
### Rückgabewert

void – kein Ergebnis; ein separater Befehl, ohne Zuweisung.

<a name="uo-glistset-verhalten"></a>
### Verhalten

- Die Liste gehört zur Laufzeitinstanz. Andere Skriptausführungen haben ihre eigenen Listen. GList ist kein gemeinsam genutzter profilübergreifender Speicher. Diese Befehle schreiben keine Datei und geben keinen gespeicherten Profilstatus ein. Die neue Laufzeit erhält eine leere Liste. Es ist auch keine var/Variablendeklaration und nicht UO.SetGlobal.
- Der neue Name wird am Ende hinzugefügt. Durch die Wiederholung eines Namens, bei dem die Groß-/Kleinschreibung nicht beachtet wird, werden Bedeutung und Schreibweise des Namens an der ursprünglichen Stelle ersetzt. Beim Lesen wird nichts gelöscht. Wenn Sie stabile Indizes benötigen, können Sie während einer Suche keine Datensätze löschen oder hinzufügen.
- Die Vorgänge sind lokal: keine Pakete, keine Objektsuche, keine Latenz. Set/Get sucht nacheinander nach dem Namen; Für größere Mengen verwenden Sie Dictionary. Es gibt keinen separaten Befehl zum Löschen eines Schlüssels in dieser Familie; Clear löscht alle Einträge.

<a name="uo-glistset-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-glistset-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.GListSet");
UO.GListSet("gold", 0x0EED);
```

<a name="uo-glistset-1-glistset--1--direktes-skript"></a>
#### 1. GListSet – 1 – direktes Skript

**Parameter und Ablauf:**

- Verband und Gold sind die Namen der Regeln, die Zahlen sind graphic. BANDAGE ersetzt den ersten Eintrag, erstellt keinen dritten; Die Ausgabe zeigt die Reihenfolge.

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
UO.GListSet("BANDAGE", 0x0E21);
var i = 0;
while (Truth(i < UO.GListSize()))
{
    var name = UO.GListPosName(i);
    var graphic = UO.GListPosValue(i);
    UO.Print(name + " | graphic: " + Convert.ToString(graphic));
    i = i + 1;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistset-2-glistset--2--skriptfunktion"></a>
#### 2. GListSet — 2 — Skriptfunktion

**Parameter und Ablauf:**

- Die Verarbeitung beginnt mit 0. Drei Schritte erhöhen den gespeicherten Zähler auf 3; Spielgegenstände bewegen sich hier nicht.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GListClear();
    UO.GListSet("processed", 0);
    for (int i = (int)(1); i <= 3; i += (int)(1))
    {
        UO.GListSet("processed", UO.GListGet("processed") + 1);
    }

    UO.Print("Recorded count: " + Convert.ToString(UO.GListGet("processed")));
    return null;
}
```

<a name="uo-glistset-3-glistset--3--szenarioklasse"></a>
#### 3. GListSet – 3 – Szenarioklasse

**Parameter und Ablauf:**

- Modus – Zeichenfolge, Grenzwert – Zahl 2. Der Modus wählt den Zweig aus, die Nummer begrenzt die Verarbeitung auf zwei Schritte.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.GListClear();
        UO.GListSet("mode", "inspect");
        UO.GListSet("limit", 2);
        if (Truth(UO.GListGet("mode") == "inspect"))
        {
            for (int i = (int)(1); i <= UO.GListGet("limit"); i += (int)(1))
            {
                UO.Print("Inspect batch: " + Convert.ToString(i));
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-glistset-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-glistset-uoglistsetnamevalue-value--uoglistsetanyany"></a>
#### `UO.GListSet(nameValue, value)` — `UO.GListSet(Any,Any)`

**Parameter:** `nameValue` (Any), `value` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GListSet`](DE-Runtime-Helpers-C#helper-c6196ee8d35de5e7).
- [`InjectionScript.Runtime.InjectionValue.ToString`](DE-Runtime-Helpers-6#helper-62aab63838058ca3): `nameValue.ToString()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void GListSet(InjectionValue nameValue, InjectionValue value)

        {

            string name = nameValue.ToString();

            int index = globalList.FindIndex(pair => pair.Key.Equals(name, StringComparison.OrdinalIgnoreCase));

            var entry = new KeyValuePair<string, InjectionValue>(name, value);

            if (index >= 0)

                globalList[index] = entry;

            else

                globalList.Add(entry);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-glistsize"></a>
## UO.GListSize

[Українська](UO-Topic-profiles-configuration#uo-glistsize) · [Русский](RU-UO-Topic-profiles-configuration#uo-glistsize) · [English](EN-UO-Topic-profiles-configuration#uo-glistsize) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-glistsize) · [Français](FR-UO-Topic-profiles-configuration#uo-glistsize) · [Italiano](IT-UO-Topic-profiles-configuration#uo-glistsize) · [Español](ES-UO-Topic-profiles-configuration#uo-glistsize) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-glistsize) · [日本語](JA-UO-Topic-profiles-configuration#uo-glistsize) · [한국어](KO-UO-Topic-profiles-configuration#uo-glistsize)

<a name="uo-glistsize-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.GListSize();
```

Zählt benannte Einträge in einer temporären Liste, um zu prüfen, ob sie leer sind oder Brute-Force einzuschränken.

<a name="uo-glistsize-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-glistsize-rückgabewert"></a>
### Rückgabewert

int >= 0 – die Anzahl der eindeutigen Namen, nicht die Anzahl der Elemente oder Einheiten in den Stapeln.

<a name="uo-glistsize-verhalten"></a>
### Verhalten

- Die Liste gehört zur Laufzeitinstanz. Andere Skriptausführungen haben ihre eigenen Listen. GList ist kein gemeinsam genutzter profilübergreifender Speicher. Diese Befehle schreiben keine Datei und geben keinen gespeicherten Profilstatus ein. Die neue Laufzeit erhält eine leere Liste. Es ist auch keine var/Variablendeklaration und nicht UO.SetGlobal.
- Der neue Name wird am Ende hinzugefügt. Durch die Wiederholung eines Namens, bei dem die Groß-/Kleinschreibung nicht beachtet wird, werden Bedeutung und Schreibweise des Namens an der ursprünglichen Stelle ersetzt. Beim Lesen wird nichts gelöscht. Wenn Sie stabile Indizes benötigen, können Sie während einer Suche keine Datensätze löschen oder hinzufügen.
- Die Vorgänge sind lokal: keine Pakete, keine Objektsuche, keine Latenz. Set/Get sucht nacheinander nach dem Namen; Für größere Mengen verwenden Sie Dictionary. Es gibt keinen separaten Befehl zum Löschen eines Schlüssels in dieser Familie; Clear löscht alle Einträge.

<a name="uo-glistsize-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-glistsize-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.GListSize();
UO.Print("GListSize: " + Convert.ToString(result));
```

<a name="uo-glistsize-1-glistsize--1--direktes-skript"></a>
#### 1. GListSize – 1 – direktes Skript

**Parameter und Ablauf:**

- Ein leerer Satz stoppt die Prozedur, bevor die Regeln verarbeitet werden.

```csharp
UO.GListClear();
if (Truth(UO.GListSize() == 0))
{
    UO.Print("No batch rules; stop here");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistsize-2-glistsize--2--skriptfunktion"></a>
#### 2. GListSize — 2 — Skriptfunktion

**Parameter und Ablauf:**

- Die beiden Regeln werden über die Indizes 0 und 1 iteriert; Die Bedingung i < Size erlaubt keinen Zugriff auf den Index 2.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GListClear();
    UO.GListSet("bandage", 0x0E21);
    UO.GListSet("gold", 0x0EED);
    var i = 0;
    while (Truth(i < UO.GListSize()))
    {
        var name = UO.GListPosName(i);
        var graphic = UO.GListPosValue(i);
        UO.Print(name + " | graphic: " + Convert.ToString(graphic));
        i = i + 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistsize-3-glistsize--3--szenarioklasse"></a>
#### 3. GListSize – 3 – Szenarioklasse

**Parameter und Ablauf:**

- Durch die Ersetzung BANDAGE wird die Anzahl der Namen nicht erhöht; vor und nach der Größe ist 2.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.GListClear();
        UO.GListSet("bandage", 0x0E21);
        UO.GListSet("gold", 0x0EED);
        var before = UO.GListSize();
        UO.GListSet("BANDAGE", 0x0E21);
        if (Truth(UO.GListSize() == before))
        {
            UO.Print("Existing rule updated without an extra entry");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-glistsize-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-glistsize-uoglistsize--uoglistsize"></a>
#### `UO.GListSize()` — `UO.GListSize()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GListSize`](DE-Runtime-Helpers-D#helper-d377d3de4a07781d).

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int GListSize() => globalList.Count;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-geteasyuo"></a>
## UO.GetEasyUO

[Українська](UO-Topic-profiles-configuration#uo-geteasyuo) · [Русский](RU-UO-Topic-profiles-configuration#uo-geteasyuo) · [English](EN-UO-Topic-profiles-configuration#uo-geteasyuo) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-geteasyuo) · [Français](FR-UO-Topic-profiles-configuration#uo-geteasyuo) · [Italiano](IT-UO-Topic-profiles-configuration#uo-geteasyuo) · [Español](ES-UO-Topic-profiles-configuration#uo-geteasyuo) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-geteasyuo) · [日本語](JA-UO-Topic-profiles-configuration#uo-geteasyuo) · [한국어](KO-UO-Topic-profiles-configuration#uo-geteasyuo)

<a name="uo-geteasyuo-c-signaturen"></a>
### C#-Signaturen

```csharp
string UO.GetEasyUO(object? number);
```

Liest eine Zeichenfolge aus der Windows-Registrierung des Benutzers EasyUO.

<a name="uo-geteasyuo-parameter"></a>
### Parameter

- `number` ist der int/Wert, der von NumberConversions.ToInt konvertiert werden soll. Bildet den Dezimalnamen-Registrierungswert.

<a name="uo-geteasyuo-rückgabewert"></a>
### Rückgabewert

string – Wert HKCU\Software\EasyUO\<Nummer>; ist er nicht vorhanden, wird der Name *<Nummer> geprüft. Wenn der Schlüssel/Wert fehlt oder außerhalb von Windows liegt, wird eine leere Zeichenfolge zurückgegeben.

<a name="uo-geteasyuo-verhalten"></a>
### Verhalten

- Durch das Lesen wird weder ein Schlüssel erstellt noch auf die Spielwelt zugegriffen. Die Legacy-Registrierungsschnittstelle unterscheidet sich von GetGlobal. Fehler beim Zugriff auf die Systemregistrierung können sich ausbreiten; Es gibt keinen separaten Haken in der Brücke.

<a name="uo-geteasyuo-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-geteasyuo-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.GetEasyUO(1);
UO.Print("GetEasyUO: " + Convert.ToString(result));
```

<a name="uo-geteasyuo-1-eintrag-1-lesen--direktskript"></a>
#### 1. Eintrag 1 lesen – Direktskript

**Parameter und Ablauf:**

- Der Name wird zuerst 1 gelesen, dann *1.

```csharp
var value = UO.GetEasyUO(1);
UO.Print(value);
```

<a name="uo-geteasyuo-2-auf-leeres-ergebnis-prüfen--skriptfunktion"></a>
#### 2. Auf leeres Ergebnis prüfen – Skriptfunktion

**Parameter und Ablauf:**

- Eine leere Zeichenfolge kann kein Wert oder gespeicherter leerer Text sein.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetEasyUO(999);
    if (Truth(Len(value) == 0))
    {
        UO.Print("empty");
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-geteasyuo-3-gespeicherte-nummer---skriptklasse"></a>
#### 3. Gespeicherte Nummer - Skriptklasse

**Parameter und Ablauf:**

- Die Zahl definiert den Registrierungswert, nicht den serial des Objekts.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var number = 2;
        var value = UO.GetEasyUO(number);
        UO.Print(value);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-geteasyuo-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-geteasyuo-uogeteasyuonumber--uogeteasyuoany"></a>
#### `UO.GetEasyUO(number)` — `UO.GetEasyUO(Any)`

**Parameter:** `number` (Any)

**Ergebnis:** `string` / `String`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetEasyUO`](DE-Runtime-Helpers-2#helper-205e7a43f3e4400d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetEasyUO`](DE-Runtime-Helpers-8#helper-8487d2f608321491): `bridge.GetEasyUO(NumberConversions.ToInt(number))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(number)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string GetEasyUO(InjectionValue number) => bridge.GetEasyUO(NumberConversions.ToInt(number));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getglobal"></a>
## UO.GetGlobal

[Українська](UO-Topic-profiles-configuration#uo-getglobal) · [Русский](RU-UO-Topic-profiles-configuration#uo-getglobal) · [English](EN-UO-Topic-profiles-configuration#uo-getglobal) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-getglobal) · [Français](FR-UO-Topic-profiles-configuration#uo-getglobal) · [Italiano](IT-UO-Topic-profiles-configuration#uo-getglobal) · [Español](ES-UO-Topic-profiles-configuration#uo-getglobal) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-getglobal) · [日本語](JA-UO-Topic-profiles-configuration#uo-getglobal) · [한국어](KO-UO-Topic-profiles-configuration#uo-getglobal)

<a name="uo-getglobal-c-signaturen"></a>
### C#-Signaturen

```csharp
string UO.GetGlobal(object? name);
dynamic UO.GetGlobal(object? globalRegion, object? varName);
```

<a name="uo-getglobal-parameter"></a>
### Parameter

- `name` – Name in Kurzform. Groß-/Kleinschreibung ist wichtig: „Loot“ und „loot“ sind unterschiedliche Schlüssel. Dies ist kein Dateipfad.
- `globalRegion` – GlobalRegion – benutzerdefinierte Bereichsbezeichnung, VarName – Name darin; beide werden in Strings umgewandelt. In dieser Form ist die Groß-/Kleinschreibung beider Teile nicht wichtig. Die Bezeichnungen 0 und 1 sind gültig, aktivieren jedoch NICHT die profilübergreifende Freigabe und wählen KEINEN Serverspeicher aus. Verwenden Sie in diesen Namen nicht das Kontrolltrennzeichen U+001F.
- `varName` – GlobalRegion – benutzerdefinierte Bereichsbezeichnung, VarName – Name darin; beide werden in Strings umgewandelt. In dieser Form ist die Groß-/Kleinschreibung beider Teile nicht wichtig. Die Bezeichnungen 0 und 1 sind gültig, aktivieren jedoch NICHT die profilübergreifende Freigabe und wählen KEINEN Serverspeicher aus. Verwenden Sie in diesen Namen nicht das Kontrolltrennzeichen U+001F.

<a name="uo-getglobal-rückgabewert"></a>
### Rückgabewert

Immer string: GetGlobal(Name) gibt die gespeicherte Zeichenfolge zurück oder „N/A“, wenn der Schlüssel fehlt. GetGlobal(GlobalRegion, VarName) gibt tatsächlich eine Zeichenfolge oder „“ zurück, wenn sie nicht vorhanden ist, obwohl sie als object? registriert ist. Dies ist nicht bool oder eine automatisch wiederhergestellte Nummer.

<a name="uo-getglobal-verhalten"></a>
### Verhalten

- Die Kurzform und die Regionsform sind im aktuellen Laufzeitzustand zwei unabhängige Speicher. SetGlobal("x", Wert) schreibt nicht in GetGlobal(0, "x"). Der Snapshot umfasst beide Speicher, aber der Aufruf selbst speichert die Datei nicht: Das Schreiben auf die Festplatte erfolgt durch den Profilspeichermechanismus. Das andere Profil erhält diese Werte nicht automatisch. Globale var/Variablendeklaration und GList sind separate Mechanismen.
- Die beibehaltenen „N/A“ (Kurzform) und „“ (Regionalform) sind vom Fehlen eines GetGlobal nicht zu unterscheiden. Wählen Sie für die Einstellungen andere gültige Werte als die Abwesenheitsmarkierung aus oder erstellen Sie einen separaten Anwesenheitsschlüssel. Überprüfen Sie zuerst die Zeichenfolge und konvertieren Sie dann die Zahl.
- [UO.GetGlobal](DE-UO-Topic-profiles-configuration#uo-getglobal) · [UO.SetGlobal](DE-UO-Topic-profiles-configuration#uo-setglobal) · [UO.GListGet](DE-UO-Topic-profiles-configuration#uo-glistget)

<a name="uo-getglobal-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getglobal-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.GetGlobal("manual.delay");
UO.Print("GetGlobal: " + Convert.ToString(result));
```

<a name="uo-getglobal-1-getglobal--1--direktes-skript"></a>
#### 1. GetGlobal – 1 – direktes Skript

**Parameter und Ablauf:**

- Verzögerung: manuell.delay – Name; 350/600 – Millisekunden. GetGlobal liest die Zeile, IsNumeric prüft sie vor Val. UO.Wait pausiert nur dieses Skript. Das Beispiel ändert nichts an der Netzwerkgeschwindigkeit.

```csharp
var text = UO.GetGlobal("manual.delay");
var delayMs = 350;
if (Truth(text != "N/A") && Truth(IsNumeric(text)))
{
    var parsed = Val(text);
    if (Truth(parsed >= 50) && Truth(parsed <= 5000))
    {
        delayMs = checked((int)parsed);
    }
}
await Delay(delayMs);

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
```

<a name="uo-getglobal-2-getglobal--2--skriptfunktion"></a>
#### 2. GetGlobal — 2 — Skriptfunktion

**Parameter und Ablauf:**

- Modus: Manuell und Sammeln – verschiedene Bereichsbeschriftungen; Modus - Schlüssel. Beim Lesen von MANUAL/MODE wird der manuelle/Modus gefunden. Nur der Versteckmodus löst die Fähigkeit „Verstecken“ aus. SetGlobal selbst macht im Spiel nichts.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetGlobal("manual", "mode", "hide");
    UO.SetGlobal("gather", "mode", "idle");
    var mode = UO.GetGlobal("MANUAL", "MODE");
    if (Truth(mode == "hide"))
    {
        UO.UseSkill("Hiding");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getglobal-3-getglobal--3--szenarioklasse"></a>
#### 3. GetGlobal – 3 – Szenarioklasse

**Parameter und Ablauf:**

- ReadDelay(Name, Fallback) wird vollständig angezeigt: Gibt freie 350 ms für fehlende, nicht numerische oder außerhalb des Bereichs 50–5000 liegende Einstellung zurück. Der Zyklus ist auf drei Warteversuche begrenzt, nicht unendlich.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        for (int attempt = (int)(1); attempt <= 3; attempt += (int)(1))
        {
            await Delay(ReadDelay("manual.delay", 350));
        }

        return null;
    }

    dynamic ReadDelay(dynamic name, dynamic fallback)
    {
        var text = UO.GetGlobal(name);
        if (Truth(text == "N/A"))
        {
            return fallback;
        }

        if (!(Truth(IsNumeric(text))))
        {
            return fallback;
        }

        var value = Val(text);
        if (Truth(value < 50) || Truth(value > 5000))
        {
            return fallback;
        }

        return value;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getglobal-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-getglobal-uogetglobalname--uogetglobalstring"></a>
#### `UO.GetGlobal(name)` — `UO.GetGlobal(String)`

**Parameter:** `name` (String)

**Ergebnis:** `string` / `String`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.State.Globals.GetGlobal`](DE-Runtime-Helpers-6#helper-61d113cb989c02d8).

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string GetGlobal(string name)
        {
            lock (globalsLock)
                return globals.TryGetValue(name, out var value) ? value : "N/A";
        }
```

<a name="uo-getglobal-uogetglobalglobalregion-varname--uogetglobalanyany"></a>
#### `UO.GetGlobal(globalRegion, varName)` — `UO.GetGlobal(Any,Any)`

**Parameter:** `globalRegion` (Any), `varName` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-A#helper-a666d9f923c5829a).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getglobal":

                    return new InjectionValue(state.GlobalVariables.TryGetValue(Text(0) + "\u001F" + Text(1), out string globalValue)

                        ? globalValue : string.Empty);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getprofile"></a>
## UO.GetProfile

[Українська](UO-Topic-profiles-configuration#uo-getprofile) · [Русский](RU-UO-Topic-profiles-configuration#uo-getprofile) · [English](EN-UO-Topic-profiles-configuration#uo-getprofile) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-getprofile) · [Français](FR-UO-Topic-profiles-configuration#uo-getprofile) · [Italiano](IT-UO-Topic-profiles-configuration#uo-getprofile) · [Español](ES-UO-Topic-profiles-configuration#uo-getprofile) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-getprofile) · [日本語](JA-UO-Topic-profiles-configuration#uo-getprofile) · [한국어](KO-UO-Topic-profiles-configuration#uo-getprofile)

<a name="uo-getprofile-c-signaturen"></a>
### C#-Signaturen

```csharp
string UO.GetProfile(object? serial);
```

Liest die öffentliche Zeichenbeschreibung, die der Server für das Profilfenster sendet. Nützlich zum Lesen von Notizen oder zum Suchen nach Text in der Beschreibung des ausgewählten Charakters. Hierbei handelt es sich nicht um Managerprofileinstellungen.

<a name="uo-getprofile-parameter"></a>
### Parameter

- `serial` – Zeichenserie: eine Zahl, eine Zeichenfolge mit ID 0x... oder ein Objektselektor wie „self“ oder „lasttarget“. Dies ist kein Körpertyp, kein Dateiname oder ein Managerprofil.

<a name="uo-getprofile-rückgabewert"></a>
### Rückgabewert

string – Text der Hauptbeschreibung, ohne Titel und Unterschrift. Eine leere Beschreibung ist zulässig; Ein leeres Ergebnis ist auch möglich, wenn innerhalb von 3 Sekunden keine Antwort erfolgt. Dies ist nicht true/false. Bei jedem Anruf wird eine Anfrage gesendet; Wenn die Beschreibung bereits in der Sitzung gespeichert ist, wird sie sofort zurückgegeben, einschließlich eines Entwurfs des geöffneten Fensters. Dies ist keine Garantie für eine neue Serverantwort.

<a name="uo-getprofile-verhalten"></a>
### Verhalten

- Die Beschreibung und ihr Entwurf gehören zur Sitzung. Wenn Sie das Spielfenster schließen, werden sie gespeichert, ohne sie zu veröffentlichen. Wenn Sie sie öffnen, wird das Profilfenster wiederhergestellt. Durch das explizite Schließen Ihres eigenen Profils wird der geänderte Text einmal gesendet. Der Text einer anderen Person wird nicht gesendet. Die neue Serverantwort ersetzt die alten Daten, durch Trennen der Verbindung werden diese gelöscht. GetProfile bearbeitet selbst nichts.

<a name="uo-getprofile-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getprofile-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.GetProfile("self");
UO.Print("GetProfile: " + Convert.ToString(result));
```

<a name="uo-getprofile-1-direkte-bewerbung--direktes-skript"></a>
#### 1. Direkte Bewerbung – direktes Skript

**Parameter und Ablauf:**

- „self“ – Beschreibung Ihres Charakters; keine Kontokonfiguration. Der vom Server empfangene oder bereits in der Sitzung gespeicherte Text wird angezeigt.

```csharp
var note = UO.GetProfile("self");
if (Truth(note != ""))
{
    UO.Print(note);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getprofile-2-spielzustand--szenariofunktion"></a>
#### 2. Spielzustand – Szenariofunktion

**Parameter und Ablauf:**

- Erfordert vorhandenes lasttarget. FindText sucht im Freitext nach dem Wort „Healer“ (Groß-/Kleinschreibung beachten). Bei einer Übereinstimmung speichert AddObject das ausgewählte serial unter dem Namen healerNote. Dies ist eine Benutzernotiz, kein Berufsnachweis NPC.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (!(Truth(UO.Exists("lasttarget"))))
    {
        return null;
    }

    var note = UO.GetProfile("lasttarget");
    if (Truth(FindText(note, "Healer") > 0))
    {
        UO.AddObject("healerNote", "lasttarget");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
int FindText(object? text, object? value) => (Convert.ToString(text) ?? "").IndexOf(Convert.ToString(value) ?? "", StringComparison.Ordinal) + 1;
int FindText(int start, object? text, object? value)
{
    string input = Convert.ToString(text) ?? "";
    return input.IndexOf(Convert.ToString(value) ?? "", Math.Clamp(start - 1, 0, input.Length), StringComparison.Ordinal) + 1;
}
```

<a name="uo-getprofile-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Die gesamte Funktion HasPublicNote ist unten angegeben. Überprüft die Existenz eines Objekts und eines Teilstrings und gibt true/false zurück. „Gilde“ – Demotext; Eine leere Antwort bestätigt nicht das Fehlen eines solchen Datensatzes auf dem Server.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        if (Truth(HasPublicNote("lasttarget", "Guild")))
        {
            UO.AddObject("guildNote", "lasttarget");
        }

        return null;
    }

    dynamic HasPublicNote(dynamic serial, dynamic phrase)
    {
        if (!(Truth(UO.Exists(serial))))
        {
            return false;
        }

        return FindText(UO.GetProfile(serial), phrase) > 0;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    int FindText(object? text, object? value) => (Convert.ToString(text) ?? "").IndexOf(Convert.ToString(value) ?? "", StringComparison.Ordinal) + 1;
    int FindText(int start, object? text, object? value)
    {
        string input = Convert.ToString(text) ?? "";
        return input.IndexOf(Convert.ToString(value) ?? "", Math.Clamp(start - 1, 0, input.Length), StringComparison.Ordinal) + 1;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getprofile-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-getprofile-uogetprofileserial--uogetprofileany"></a>
#### `UO.GetProfile(serial)` — `UO.GetProfile(Any)`

**Parameter:** `serial` (Any)

**Ergebnis:** `string` / `String`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetProfile`](DE-Runtime-Helpers-B#helper-b2188aa159bbcf8f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetProfile`](DE-Runtime-Helpers-5#helper-5990082e102ee666): `bridge.GetProfile(GetObject(serial))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](DE-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(serial)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string GetProfile(InjectionValue serial) => bridge.GetProfile(GetObject(serial));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-loadhotkeys"></a>
## UO.LoadHotkeys

[Українська](UO-Topic-profiles-configuration#uo-loadhotkeys) · [Русский](RU-UO-Topic-profiles-configuration#uo-loadhotkeys) · [English](EN-UO-Topic-profiles-configuration#uo-loadhotkeys) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-loadhotkeys) · [Français](FR-UO-Topic-profiles-configuration#uo-loadhotkeys) · [Italiano](IT-UO-Topic-profiles-configuration#uo-loadhotkeys) · [Español](ES-UO-Topic-profiles-configuration#uo-loadhotkeys) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-loadhotkeys) · [日本語](JA-UO-Topic-profiles-configuration#uo-loadhotkeys) · [한국어](KO-UO-Topic-profiles-configuration#uo-loadhotkeys)

<a name="uo-loadhotkeys-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.LoadHotkeys();
```

Lädt gespeicherte Makros und Hotkeys.

<a name="uo-loadhotkeys-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-loadhotkeys-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-loadhotkeys-verhalten"></a>
### Verhalten

- LoadHotkeys ruft _world.Macros.Load über Invoke auf. Die aktuelle Makrotabelle wird durch lokale Profildaten ersetzt.
- Ändert oder zeigt nur die angegebenen lokalen Daten an. Für diesen Befehl gibt es keine Serverbestätigung.

<a name="uo-loadhotkeys-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-loadhotkeys-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.LoadHotkeys");
UO.LoadHotkeys();
```

<a name="uo-loadhotkeys-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Lädt gespeicherte Makros und Hotkeys.

```csharp
UO.LoadHotkeys();
```

<a name="uo-loadhotkeys-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- LoadHotkeys ruft _world.Macros.Load über Invoke auf. Die aktuelle Makrotabelle wird durch lokale Profildaten ersetzt.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.ProfileName());
    UO.LoadHotkeys();
    return null;
}
```

<a name="uo-loadhotkeys-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Ändert oder zeigt nur die angegebenen lokalen Daten an. Für diesen Befehl gibt es keine Serverbestätigung.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.LoadHotkeys();
        UO.Print("Macros loaded");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-loadhotkeys-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-loadhotkeys-uoloadhotkeys--uoloadhotkeys"></a>
#### `UO.LoadHotkeys()` — `UO.LoadHotkeys()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-2#helper-28cf5f8d3d289284).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LoadHotkeys`](DE-Runtime-Helpers-F#helper-f64758d6b573bfc5): `bridge.LoadHotkeys()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "loadhotkeys": bridge.LoadHotkeys(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-profilename"></a>
## UO.ProfileName

[Українська](UO-Topic-profiles-configuration#uo-profilename) · [Русский](RU-UO-Topic-profiles-configuration#uo-profilename) · [English](EN-UO-Topic-profiles-configuration#uo-profilename) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-profilename) · [Français](FR-UO-Topic-profiles-configuration#uo-profilename) · [Italiano](IT-UO-Topic-profiles-configuration#uo-profilename) · [Español](ES-UO-Topic-profiles-configuration#uo-profilename) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-profilename) · [日本語](JA-UO-Topic-profiles-configuration#uo-profilename) · [한국어](KO-UO-Topic-profiles-configuration#uo-profilename)

<a name="uo-profilename-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.ProfileName();
```

Liest den Namen des aktuellen Profils.

<a name="uo-profilename-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-profilename-rückgabewert"></a>
### Rückgabewert

string – Text des Bridge-Feldes.ProfileName; Ohne verfügbare Daten ist ein leerer String möglich. Dies ist kein Verbindungszeichen und kein numerisches ID.

<a name="uo-profilename-verhalten"></a>
### Verhalten

- ExecuteClientApiCompatibility gibt Bridge.ProfileName zurück, ohne das Profil oder die Serverauswahl zu ändern.
- Liest den aktuellen lokalen Status. Es gibt kein Paket, Ziel oder automatische Aktualisierung; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.

<a name="uo-profilename-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-profilename-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.ProfileName();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-profilename-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Liest den Namen des aktuellen Profils.

```csharp
var value = UO.ProfileName();
UO.Print(value);
```

<a name="uo-profilename-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- ExecuteClientApiCompatibility gibt Bridge.ProfileName zurück, ohne das Profil oder die Serverauswahl zu ändern.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.ProfileName();
    if (Truth(Len(value) > 0))
    {
        UO.TextPrint(value);
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-profilename-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Liest den aktuellen lokalen Status. Es gibt kein Paket, Ziel oder automatische Aktualisierung; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var before = UO.ProfileName();
        UO.Wait(500);
        var after = UO.ProfileName();
        UO.Print(before = after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-profilename-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-profilename-uoprofilename--uoprofilename"></a>
#### `UO.ProfileName()` — `UO.ProfileName()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-F#helper-f388616b2852ce1d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ProfileName`](DE-Runtime-Helpers-A#helper-afe83dff6caaf76f): `bridge.ProfileName`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "profilename": return new InjectionValue(bridge.ProfileName);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-profileshardname"></a>
## UO.ProfileShardName

[Українська](UO-Topic-profiles-configuration#uo-profileshardname) · [Русский](RU-UO-Topic-profiles-configuration#uo-profileshardname) · [English](EN-UO-Topic-profiles-configuration#uo-profileshardname) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-profileshardname) · [Français](FR-UO-Topic-profiles-configuration#uo-profileshardname) · [Italiano](IT-UO-Topic-profiles-configuration#uo-profileshardname) · [Español](ES-UO-Topic-profiles-configuration#uo-profileshardname) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-profileshardname) · [日本語](JA-UO-Topic-profiles-configuration#uo-profileshardname) · [한국어](KO-UO-Topic-profiles-configuration#uo-profileshardname)

<a name="uo-profileshardname-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.ProfileShardName();
```

Liest den Shard-Namen.

<a name="uo-profileshardname-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-profileshardname-rückgabewert"></a>
### Rückgabewert

string – Text des Bridge-Feldes.ShardName; Ohne verfügbare Daten ist ein leerer String möglich. Dies ist kein Verbindungszeichen und kein numerisches ID.

<a name="uo-profileshardname-verhalten"></a>
### Verhalten

- ExecuteClientApiCompatibility gibt Bridge.ShardName zurück, ohne das Profil oder die Serverauswahl zu ändern.
- Liest den aktuellen lokalen Status. Es gibt kein Paket, Ziel oder automatische Aktualisierung; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.

<a name="uo-profileshardname-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-profileshardname-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.ProfileShardName();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-profileshardname-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Liest den Shard-Namen.

```csharp
var value = UO.ProfileShardName();
UO.Print(value);
```

<a name="uo-profileshardname-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- ExecuteClientApiCompatibility gibt Bridge.ShardName zurück, ohne das Profil oder die Serverauswahl zu ändern.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.ProfileShardName();
    if (Truth(Len(value) > 0))
    {
        UO.TextPrint(value);
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-profileshardname-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Liest den aktuellen lokalen Status. Es gibt kein Paket, Ziel oder automatische Aktualisierung; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var before = UO.ProfileShardName();
        UO.Wait(500);
        var after = UO.ProfileShardName();
        UO.Print(before = after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-profileshardname-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-profileshardname-uoprofileshardname--uoprofileshardname"></a>
#### `UO.ProfileShardName()` — `UO.ProfileShardName()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-A#helper-af6cc269e52fb6a8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShardName`](DE-Runtime-Helpers-5#helper-5684d2f5dc1b72c2): `bridge.ShardName`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "shardname":

                case "profileshardname": return new InjectionValue(bridge.ShardName);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-reqprofile"></a>
## UO.ReqProfile

[Українська](UO-Topic-profiles-configuration#uo-reqprofile) · [Русский](RU-UO-Topic-profiles-configuration#uo-reqprofile) · [English](EN-UO-Topic-profiles-configuration#uo-reqprofile) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-reqprofile) · [Français](FR-UO-Topic-profiles-configuration#uo-reqprofile) · [Italiano](IT-UO-Topic-profiles-configuration#uo-reqprofile) · [Español](ES-UO-Topic-profiles-configuration#uo-reqprofile) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-reqprofile) · [日本語](JA-UO-Topic-profiles-configuration#uo-reqprofile) · [한국어](KO-UO-Topic-profiles-configuration#uo-reqprofile)

<a name="uo-reqprofile-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.ReqProfile();
void UO.ReqProfile(object? mobile);
```

Druckt den bekannten Profiltext des Charakters.

<a name="uo-reqprofile-parameter"></a>
### Parameter

- `mobile` – Optional serial/Alias. Ohne Argument - „lasttarget“. Dies ist kein lokales Einstellungsprofil ClassicUO.

<a name="uo-reqprofile-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-reqprofile-verhalten"></a>
### Verhalten

- ExecuteLegacyManualAlias ruft GetProfile auf, dann SystemMessage. Bridge.GetProfile sendet RequestProfile, dann prüft bis zu 3 Sekunden CharacterPanels.Profile.CurrentText mit Pausen 25 ms. Bereits vorhandener Text kann sofort zurückgegeben werden; Bei Timeout wird eine Meldung angezeigt und eine leere Zeile ausgegeben. Dieser Befehl gibt den Text aus, gibt ihn jedoch nicht zurück.
- Für den string-Wert verwenden Sie UO.GetProfile. Das Vorhandensein von Text ist kein Beweis für eine erfolgreiche Umbenennung oder einen Zeichenstatus.

<a name="uo-reqprofile-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-reqprofile-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.ReqProfile");
UO.ReqProfile();
```

<a name="uo-reqprofile-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Druckt den bekannten Profiltext des Charakters.

```csharp
UO.ReqProfile();
```

<a name="uo-reqprofile-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- ExecuteLegacyManualAlias ruft GetProfile auf, dann SystemMessage. Bridge.GetProfile sendet RequestProfile, dann prüft bis zu 3 Sekunden CharacterPanels.Profile.CurrentText mit Pausen 25 ms. Bereits vorhandener Text kann sofort zurückgegeben werden; Bei Timeout wird eine Meldung angezeigt und eine leere Zeile ausgegeben. Dieser Befehl gibt den Text aus, gibt ihn jedoch nicht zurück.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ReqProfile("self");
    return null;
}
```

<a name="uo-reqprofile-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Für den string-Wert verwenden Sie UO.GetProfile. Das Vorhandensein von Text ist kein Beweis für eine erfolgreiche Umbenennung oder einen Zeichenstatus.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.ReqProfile(id);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-reqprofile-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-reqprofile-uoreqprofile--uoreqprofile"></a>
#### `UO.ReqProfile()` — `UO.ReqProfile()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-0#helper-0e597eef8a2f6657).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](DE-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget")))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetProfile`](DE-Runtime-Helpers-B#helper-b2188aa159bbcf8f): `GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget"))`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "reqprofile":

                    SystemMessage(GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget")));

                    break;
```

<a name="uo-reqprofile-uoreqprofilemobile--uoreqprofileany"></a>
#### `UO.ReqProfile(mobile)` — `UO.ReqProfile(Any)`

**Parameter:** `mobile` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-0#helper-0e597eef8a2f6657).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](DE-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget")))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetProfile`](DE-Runtime-Helpers-B#helper-b2188aa159bbcf8f): `GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget"))`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "reqprofile":

                    SystemMessage(GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget")));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-resetprofile"></a>
## UO.ResetProfile

[Українська](UO-Topic-profiles-configuration#uo-resetprofile) · [Русский](RU-UO-Topic-profiles-configuration#uo-resetprofile) · [English](EN-UO-Topic-profiles-configuration#uo-resetprofile) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-resetprofile) · [Français](FR-UO-Topic-profiles-configuration#uo-resetprofile) · [Italiano](IT-UO-Topic-profiles-configuration#uo-resetprofile) · [Español](ES-UO-Topic-profiles-configuration#uo-resetprofile) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-resetprofile) · [日本語](JA-UO-Topic-profiles-configuration#uo-resetprofile) · [한국어](KO-UO-Topic-profiles-configuration#uo-resetprofile)

<a name="uo-resetprofile-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.ResetProfile();
```

Setzt das aktive Profil auf die Standardwerte zurück.

<a name="uo-resetprofile-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-resetprofile-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-resetprofile-verhalten"></a>
### Verhalten

- ResetProfile ruft ProfileManager auf.ResetCurrentProfileToDefault; Wenn kein aktives Profil vorhanden ist, wird ein Fehler angezeigt. Ändert lokale Einstellungen, sodass gespeicherte Benutzerwerte möglicherweise verloren gehen.
- Ändert oder zeigt nur die angegebenen lokalen Daten an. Für diesen Befehl gibt es keine Serverbestätigung.

<a name="uo-resetprofile-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-resetprofile-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.ResetProfile");
UO.ResetProfile();
```

<a name="uo-resetprofile-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Setzt das aktive Profil auf die Standardwerte zurück.

```csharp
UO.ResetProfile();
```

<a name="uo-resetprofile-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- ResetProfile ruft ProfileManager auf.ResetCurrentProfileToDefault; Wenn kein aktives Profil vorhanden ist, wird ein Fehler angezeigt. Ändert lokale Einstellungen, sodass gespeicherte Benutzerwerte möglicherweise verloren gehen.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.ProfileName());
    UO.ResetProfile();
    return null;
}
```

<a name="uo-resetprofile-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Ändert oder zeigt nur die angegebenen lokalen Daten an. Für diesen Befehl gibt es keine Serverbestätigung.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.ResetProfile();
        UO.SaveConfig();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-resetprofile-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-resetprofile-uoresetprofile--uoresetprofile"></a>
#### `UO.ResetProfile()` — `UO.ResetProfile()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-C#helper-c9cec2dc5efa45f3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResetProfile`](DE-Runtime-Helpers-0#helper-0b4cbedf06f0c46b): `bridge.ResetProfile()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "resetprofile": bridge.ResetProfile(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-saveconfig"></a>
## UO.SaveConfig

[Українська](UO-Topic-profiles-configuration#uo-saveconfig) · [Русский](RU-UO-Topic-profiles-configuration#uo-saveconfig) · [English](EN-UO-Topic-profiles-configuration#uo-saveconfig) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-saveconfig) · [Français](FR-UO-Topic-profiles-configuration#uo-saveconfig) · [Italiano](IT-UO-Topic-profiles-configuration#uo-saveconfig) · [Español](ES-UO-Topic-profiles-configuration#uo-saveconfig) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-saveconfig) · [日本語](JA-UO-Topic-profiles-configuration#uo-saveconfig) · [한국어](KO-UO-Topic-profiles-configuration#uo-saveconfig)

<a name="uo-saveconfig-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.SaveConfig();
```

Speichert das aktuelle ClassicUO-Profil.

<a name="uo-saveconfig-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-saveconfig-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-saveconfig-verhalten"></a>
### Verhalten

- SaveConfig ruft ProfileManager.SaveCurrentProfile über Invoke auf. Der Befehl schreibt die lokalen Profileinstellungen; Der Pfad wird von ProfileManager übernommen.
- Ändert oder zeigt nur die angegebenen lokalen Daten an. Für diesen Befehl gibt es keine Serverbestätigung.

<a name="uo-saveconfig-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-saveconfig-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.SaveConfig");
UO.SaveConfig();
```

<a name="uo-saveconfig-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Speichert das aktuelle ClassicUO-Profil.

```csharp
UO.SaveConfig();
```

<a name="uo-saveconfig-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- SaveConfig ruft ProfileManager.SaveCurrentProfile über Invoke auf. Der Befehl schreibt die lokalen Profileinstellungen; Der Pfad wird von ProfileManager übernommen.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.ProfileName());
    UO.SaveConfig();
    return null;
}
```

<a name="uo-saveconfig-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Ändert oder zeigt nur die angegebenen lokalen Daten an. Für diesen Befehl gibt es keine Serverbestätigung.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.SaveConfig();
        UO.Print(UO.ShardPath());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-saveconfig-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-saveconfig-uosaveconfig--uosaveconfig"></a>
#### `UO.SaveConfig()` — `UO.SaveConfig()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.SaveConfig`](DE-Runtime-Helpers-D#helper-d550dc34614cab80).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SaveConfig`](DE-Runtime-Helpers-5#helper-5a556197256f5342): `bridge.SaveConfig()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void SaveConfig() => bridge.SaveConfig();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-savehotkeys"></a>
## UO.SaveHotkeys

[Українська](UO-Topic-profiles-configuration#uo-savehotkeys) · [Русский](RU-UO-Topic-profiles-configuration#uo-savehotkeys) · [English](EN-UO-Topic-profiles-configuration#uo-savehotkeys) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-savehotkeys) · [Français](FR-UO-Topic-profiles-configuration#uo-savehotkeys) · [Italiano](IT-UO-Topic-profiles-configuration#uo-savehotkeys) · [Español](ES-UO-Topic-profiles-configuration#uo-savehotkeys) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-savehotkeys) · [日本語](JA-UO-Topic-profiles-configuration#uo-savehotkeys) · [한국어](KO-UO-Topic-profiles-configuration#uo-savehotkeys)

<a name="uo-savehotkeys-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.SaveHotkeys();
```

Speichert Makros und Hotkeys.

<a name="uo-savehotkeys-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-savehotkeys-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-savehotkeys-verhalten"></a>
### Verhalten

- SaveHotkeys ruft _world.Macros.Save über Invoke auf. Die lokale Makrotabelle des aktuellen Profils wird gespeichert.
- Ändert oder zeigt nur die angegebenen lokalen Daten an. Für diesen Befehl gibt es keine Serverbestätigung.

<a name="uo-savehotkeys-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-savehotkeys-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.SaveHotkeys");
UO.SaveHotkeys();
```

<a name="uo-savehotkeys-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Speichert Makros und Hotkeys.

```csharp
UO.SaveHotkeys();
```

<a name="uo-savehotkeys-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- SaveHotkeys ruft _world.Macros.Save über Invoke auf. Die lokale Makrotabelle des aktuellen Profils wird gespeichert.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.ProfileName());
    UO.SaveHotkeys();
    return null;
}
```

<a name="uo-savehotkeys-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Ändert oder zeigt nur die angegebenen lokalen Daten an. Für diesen Befehl gibt es keine Serverbestätigung.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.SaveHotkeys();
        UO.LoadHotkeys();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-savehotkeys-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-savehotkeys-uosavehotkeys--uosavehotkeys"></a>
#### `UO.SaveHotkeys()` — `UO.SaveHotkeys()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-3#helper-3a60414d2527c7fc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SaveHotkeys`](DE-Runtime-Helpers-A#helper-a3639fbb024ad35f): `bridge.SaveHotkeys()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "savehotkeys": bridge.SaveHotkeys(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-set"></a>
## UO.Set

[Українська](UO-Topic-profiles-configuration#uo-set) · [Русский](RU-UO-Topic-profiles-configuration#uo-set) · [English](EN-UO-Topic-profiles-configuration#uo-set) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-set) · [Français](FR-UO-Topic-profiles-configuration#uo-set) · [Italiano](IT-UO-Topic-profiles-configuration#uo-set) · [Español](ES-UO-Topic-profiles-configuration#uo-set) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-set) · [日本語](JA-UO-Topic-profiles-configuration#uo-set) · [한국어](KO-UO-Topic-profiles-configuration#uo-set)

<a name="uo-set-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.Set(object? name, object? value);
```

Ändert eine von drei Legacy-Einstellungen.

<a name="uo-set-parameter"></a>
### Parameter

- `name` – Zeichenfolge ohne Berücksichtigung der Groß-/Kleinschreibung: „finddistance“, „grabdelay“ oder „equipfordress“. Der unbekannte Name wird stillschweigend ignoriert.
- `value` - int oder double/0x-Text. Für die Zeichenfolgenform TryStr2Int; Falscher Text wird zu 0, kein Fehler.

<a name="uo-set-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-set-verhalten"></a>
### Verhalten

- finddistance ruft Bridge auf.SetFindDistance, Grabdelay ruft Bridge auf.SetGrabDelay, equipfordress weist Status zu.UseEquipForDress. Dies sind drei separate Einstellungen; Es gibt keinen universellen Setter für beliebige Eigenschaften.
- Der Stringwert wird zunächst TryStr2Int mit Fallback=0 konvertiert. Daher könnte ein Tippfehler dazu führen, dass 0 in die erkannte Einstellung geschrieben wird. Set selbst sucht nicht nach Gegenständen und zieht sich nicht um.

<a name="uo-set-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-set-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.Set");
UO.Set("finddistance", 10);
```

<a name="uo-set-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Ändert eine von drei Legacy-Einstellungen.

```csharp
UO.Set("finddistance", 10);
```

<a name="uo-set-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- finddistance ruft Bridge auf.SetFindDistance, Grabdelay ruft Bridge auf.SetGrabDelay, equipfordress weist Status zu.UseEquipForDress. Dies sind drei separate Einstellungen; Es gibt keinen universellen Setter für beliebige Eigenschaften.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Set("grabdelay", "250");
    return null;
}
```

<a name="uo-set-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Der Stringwert wird zunächst TryStr2Int mit Fallback=0 konvertiert. Daher könnte ein Tippfehler dazu führen, dass 0 in die erkannte Einstellung geschrieben wird. Set selbst sucht nicht nach Gegenständen und zieht sich nicht um.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.Set("equipfordress", 1);
        UO.Print(UO.FindDistance());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-set-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-set-uosetname-value--uosetstringinteger"></a>
#### `UO.Set(name, value)` — `UO.Set(String,Integer)`

**Parameter:** `name` (String), `value` (Integer/String)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Set`](DE-Runtime-Helpers-4#helper-4024f7cce074d2cc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetFindDistance`](DE-Runtime-Helpers-9#helper-9e86f2c1751a8fb7): `bridge.SetFindDistance(value)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGrabDelay`](DE-Runtime-Helpers-9#helper-99c1232bc8992938): `bridge.SetGrabDelay(value)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void Set(string name, int value)

        {

            if (name.Equals("finddistance", StringComparison.OrdinalIgnoreCase))

            {

                bridge.SetFindDistance(value);

            }

            else if (name.Equals("grabdelay", StringComparison.OrdinalIgnoreCase))

            {

                bridge.SetGrabDelay(value);

            }

            else if (name.Equals("equipfordress", StringComparison.OrdinalIgnoreCase))

            {

                state.UseEquipForDress = value;

            }

        }
```

<a name="uo-set-uosetname-value--uosetstringstring"></a>
#### `UO.Set(name, value)` — `UO.Set(String,String)`

**Parameter:** `name` (String), `value` (Integer/String)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Set`](DE-Runtime-Helpers-A#helper-ae035b8db8f18f06).
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](DE-Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int(valueStr, out var value)`.
- [`InjectionScript.Runtime.InjectionApiUO.Set`](DE-Runtime-Helpers-4#helper-4024f7cce074d2cc): `Set(name, valueInt)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void Set(string name, string valueStr)

        {

            int valueInt = NumberConversions.TryStr2Int(valueStr, out var value) ? value : 0;

            Set(name, valueInt);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setdefault"></a>
## UO.SetDefault

[Українська](UO-Topic-profiles-configuration#uo-setdefault) · [Русский](RU-UO-Topic-profiles-configuration#uo-setdefault) · [English](EN-UO-Topic-profiles-configuration#uo-setdefault) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-setdefault) · [Français](FR-UO-Topic-profiles-configuration#uo-setdefault) · [Italiano](IT-UO-Topic-profiles-configuration#uo-setdefault) · [Español](ES-UO-Topic-profiles-configuration#uo-setdefault) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-setdefault) · [日本語](JA-UO-Topic-profiles-configuration#uo-setdefault) · [한국어](KO-UO-Topic-profiles-configuration#uo-setdefault)

<a name="uo-setdefault-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.SetDefault(object? name, object? @object);
```

Speichert den benannten Alias ​​serial im Laufzeitzustand.

<a name="uo-setdefault-parameter"></a>
### Parameter

- `name` – Benennen Sie den Alias ​​als Text, die Groß- und Kleinschreibung behandelt das Objektwörterbuch.
- `object` – Seriell/Alias ​​über Arg/GetObject. Der Name und serial folgen in dieser Reihenfolge.

<a name="uo-setdefault-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-setdefault-verhalten"></a>
### Verhalten

- ExecuteLegacyManualAlias ruft state.Objects.Set(Text(0),Arg(1)) auf. Es gibt keine interaktive Auswahl; die Existenz von serial ist nicht verifiziert.
- Dabei wird der Objektname aufgezeichnet, das Profil wird nicht zurückgesetzt und nicht alle Einstellungen werden auf die Standardwerte zurückgesetzt. Bei nachfolgenden Aufrufen wird der Alias ​​erneut aufgelöst.
- In einem regulären Client-Host werden diese Statusdaten vom GetPersistentState-Manager übernommen und gelten für Skripte/Chat/Makros derselben Welt/dieselben Profils und gehören nicht zu einem einzigen Skript. Ein anderer Prozess oder ein scheinbar separater InjectionRuntimeState hat einen anderen Zustand. Das Laden/Löschen eines Profils kann es ersetzen; Die gespeicherten serial werden weiterhin mit der geladenen Welt verglichen.

<a name="uo-setdefault-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-setdefault-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.SetDefault");
UO.SetDefault("manualObject", UO.Self());
```

<a name="uo-setdefault-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Speichert den benannten Alias ​​serial im Laufzeitzustand.

```csharp
UO.SetDefault("manualObject", UO.Self());
```

<a name="uo-setdefault-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- ExecuteLegacyManualAlias ruft state.Objects.Set(Text(0),Arg(1)) auf. Es gibt keine interaktive Auswahl; die Existenz von serial ist nicht verifiziert.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetDefault("manualBag", UO.Backpack());
    UO.Print(UO.GetSerial("manualBag"));
    return null;
}
```

<a name="uo-setdefault-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Dabei wird der Objektname aufgezeichnet, das Profil wird nicht zurückgesetzt und nicht alle Einstellungen werden auf die Standardwerte zurückgesetzt. Bei nachfolgenden Aufrufen wird der Alias ​​erneut aufgelöst.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.SetDefault("manualTarget", id);
            UO.Print(UO.GetName("manualTarget"));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setdefault-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-setdefault-uosetdefaultname-object--uosetdefaultanyany"></a>
#### `UO.SetDefault(name, object)` — `UO.SetDefault(Any,Any)`

**Parameter:** `name` (Any), `object` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-1#helper-1d212f3bf5c64e7c).
- [`InjectionScript.Runtime.State.RuntimeDictionary.Set`](DE-Runtime-Helpers-7#helper-7a1287893d4f497e): `state.Objects.Set(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](DE-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](DE-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "setdefault":

                    if (arguments.Length > 1) state.Objects.Set(Text(0), Arg(1));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-seteasyuo"></a>
## UO.SetEasyUO

[Українська](UO-Topic-profiles-configuration#uo-seteasyuo) · [Русский](RU-UO-Topic-profiles-configuration#uo-seteasyuo) · [English](EN-UO-Topic-profiles-configuration#uo-seteasyuo) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-seteasyuo) · [Français](FR-UO-Topic-profiles-configuration#uo-seteasyuo) · [Italiano](IT-UO-Topic-profiles-configuration#uo-seteasyuo) · [Español](ES-UO-Topic-profiles-configuration#uo-seteasyuo) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-seteasyuo) · [日本語](JA-UO-Topic-profiles-configuration#uo-seteasyuo) · [한국어](KO-UO-Topic-profiles-configuration#uo-seteasyuo)

<a name="uo-seteasyuo-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.SetEasyUO(object? number, object? value);
```

Schreibt einen Zeichenfolgenwert in die Windows-Registrierung EasyUO.

<a name="uo-seteasyuo-parameter"></a>
### Parameter

- `number` — int Wertnummer, formatiert double ohne *-Präfix.
- `value` – Text bis ToString; als übermittelt gespeichert.

<a name="uo-seteasyuo-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-seteasyuo-verhalten"></a>
### Verhalten

- Öffnet/erstellt unter Windows HKCU\Software\EasyUO mit Schreibberechtigung, SetValue(decimalNumber,Wert,RegistryValueKind.string). Auf anderen Betriebssystemen wird eine Meldung angezeigt und nicht aufgezeichnet.
- Dies ist ein externer permanenter Eintrag in der Registrierung des aktuellen Benutzers, keine bereichsbezogene globale Laufzeit und kein Spiel serial. Registry-Zugriffsfehler werden durch diese Funktion nicht ausgeblendet.

<a name="uo-seteasyuo-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-seteasyuo-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.SetEasyUO");
UO.SetEasyUO(9001, "manual-example");
```

<a name="uo-seteasyuo-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Schreibt einen Zeichenfolgenwert in die Windows-Registrierung EasyUO.

```csharp
UO.SetEasyUO(9001, "manual-example");
```

<a name="uo-seteasyuo-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Öffnet/erstellt unter Windows HKCU\Software\EasyUO mit Schreibberechtigung, SetValue(decimalNumber,Wert,RegistryValueKind.String). Auf anderen Betriebssystemen wird eine Meldung angezeigt und nicht aufgezeichnet.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetEasyUO(9001, "");
    return null;
}
```

<a name="uo-seteasyuo-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Dies ist ein externer permanenter Eintrag in der Registrierung des aktuellen Benutzers, keine bereichsbezogene globale Laufzeit und kein Spiel serial. Registry-Zugriffsfehler werden durch diese Funktion nicht ausgeblendet.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.SetEasyUO(9001, "manual-example");
        UO.Print(UO.GetEasyUO(9001));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-seteasyuo-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-seteasyuo-uoseteasyuonumber-value--uoseteasyuoanyany"></a>
#### `UO.SetEasyUO(number, value)` — `UO.SetEasyUO(Any,Any)`

**Parameter:** `number` (Any), `value` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.SetEasyUO`](DE-Runtime-Helpers-A#helper-a3c6ad4e4efe6b33).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetEasyUO`](DE-Runtime-Helpers-5#helper-52a91cc86def7a37): `bridge.SetEasyUO(NumberConversions.ToInt(number), value.ToString())`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(number)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](DE-Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void SetEasyUO(InjectionValue number, InjectionValue value)

            => bridge.SetEasyUO(NumberConversions.ToInt(number), value.ToString());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setglobal"></a>
## UO.SetGlobal

[Українська](UO-Topic-profiles-configuration#uo-setglobal) · [Русский](RU-UO-Topic-profiles-configuration#uo-setglobal) · [English](EN-UO-Topic-profiles-configuration#uo-setglobal) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-setglobal) · [Français](FR-UO-Topic-profiles-configuration#uo-setglobal) · [Italiano](IT-UO-Topic-profiles-configuration#uo-setglobal) · [Español](ES-UO-Topic-profiles-configuration#uo-setglobal) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-setglobal) · [日本語](JA-UO-Topic-profiles-configuration#uo-setglobal) · [한국어](KO-UO-Topic-profiles-configuration#uo-setglobal)

<a name="uo-setglobal-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.SetGlobal(object? name, object? value);
void UO.SetGlobal(object? globalRegion, object? varName, object? varValue);
```

Schreibt eine benannte Skripteinstellung zum späteren Lesen über UO.GetGlobal. Eine wiederholte Eingabe ersetzt den Wert desselben Schlüssels.

<a name="uo-setglobal-parameter"></a>
### Parameter

- `name` – Name in Kurzform. Groß-/Kleinschreibung ist wichtig: „Loot“ und „loot“ sind unterschiedliche Schlüssel. Dies ist kein Dateipfad.
- `globalRegion` – GlobalRegion – benutzerdefinierte Bereichsbezeichnung, VarName – Name darin; beide werden in Strings umgewandelt. In dieser Form ist die Groß-/Kleinschreibung beider Teile nicht wichtig. Die Bezeichnungen 0 und 1 sind gültig, aktivieren jedoch NICHT die profilübergreifende Freigabe und wählen KEINEN Serverspeicher aus. Verwenden Sie in diesen Namen nicht das Kontrolltrennzeichen U+001F.
- `varName` – GlobalRegion – benutzerdefinierte Bereichsbezeichnung, VarName – Name darin; beide werden in Strings umgewandelt. In dieser Form ist die Groß-/Kleinschreibung beider Teile nicht wichtig. Die Bezeichnungen 0 und 1 sind gültig, aktivieren jedoch NICHT die profilübergreifende Freigabe und wählen KEINEN Serverspeicher aus. Verwenden Sie in diesen Namen nicht das Kontrolltrennzeichen U+001F.

<a name="uo-setglobal-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert. Aufruf als separate Leitung, ohne Ergebniszuordnung und Vergleich mit true.

<a name="uo-setglobal-verhalten"></a>
### Verhalten

- Die Kurzform und die Regionsform sind im aktuellen Laufzeitzustand zwei unabhängige Speicher. SetGlobal("x", Wert) schreibt nicht in GetGlobal(0, "x"). Der Snapshot umfasst beide Speicher, aber der Aufruf selbst speichert die Datei nicht: Das Schreiben auf die Festplatte erfolgt durch den Profilspeichermechanismus. Das andere Profil erhält diese Werte nicht automatisch. Globale var/Variablendeklaration und GList sind separate Mechanismen.
- Die beibehaltenen „N/A“ (Kurzform) und „“ (Regionalform) sind vom Fehlen eines GetGlobal nicht zu unterscheiden. Wählen Sie für die Einstellungen andere gültige Werte als die Abwesenheitsmarkierung aus oder erstellen Sie einen separaten Anwesenheitsschlüssel. Überprüfen Sie zuerst die Zeichenfolge und konvertieren Sie dann die Zahl.
- [UO.GetGlobal](DE-UO-Topic-profiles-configuration#uo-getglobal) · [UO.SetGlobal](DE-UO-Topic-profiles-configuration#uo-setglobal) · [UO.GListGet](DE-UO-Topic-profiles-configuration#uo-glistget)
- In einem regulären Client-Host werden diese Statusdaten vom GetPersistentState-Manager übernommen und gelten für Skripte/Chat/Makros derselben Welt/dieselben Profils und gehören nicht zu einem einzigen Skript. Ein anderer Prozess oder ein scheinbar separater InjectionRuntimeState hat einen anderen Zustand. Das Laden/Löschen eines Profils kann es ersetzen; Die gespeicherten serial werden weiterhin mit der geladenen Welt verglichen.

<a name="uo-setglobal-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-setglobal-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.SetGlobal");
UO.SetGlobal("manual.delay", 350);
```

<a name="uo-setglobal-1-setglobal--1--direktes-skript"></a>
#### 1. SetGlobal – 1 – direktes Skript

**Parameter und Ablauf:**

- Verzögerung: manuell.delay – Name; 350/600 – Millisekunden. GetGlobal liest die Zeile, IsNumeric prüft sie vor Val. UO.Wait pausiert nur dieses Skript. Das Beispiel ändert nichts an der Netzwerkgeschwindigkeit.

```csharp
UO.SetGlobal("manual.delay", 350);
UO.SetGlobal("manual.delay", 600);
var text = UO.GetGlobal("manual.delay");
if (Truth(IsNumeric(text)))
{
    await Delay(Val(text));
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
```

<a name="uo-setglobal-2-setglobal--2--skriptfunktion"></a>
#### 2. SetGlobal — 2 — Skriptfunktion

**Parameter und Ablauf:**

- Modus: Manuell und Sammeln – verschiedene Bereichsbeschriftungen; Modus - Schlüssel. Beim Lesen von MANUAL/MODE wird der manuelle/Modus gefunden. Nur der Versteckmodus löst die Fähigkeit „Verstecken“ aus. SetGlobal selbst macht im Spiel nichts.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetGlobal("manual", "mode", "idle");
    UO.SetGlobal("gather", "mode", "hide");
    UO.SetGlobal("MANUAL", "MODE", "hide");
    if (Truth(UO.GetGlobal("manual", "mode") == "hide"))
    {
        UO.UseSkill("Hiding");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setglobal-3-setglobal--3--szenarioklasse"></a>
#### 3. SetGlobal – 3 – Szenarioklasse

**Parameter und Ablauf:**

- ReadDelay(Name, Fallback) wird vollständig angezeigt: Gibt freie 350 ms für fehlende, nicht numerische oder außerhalb des Bereichs 50–5000 liegende Einstellung zurück. Der Zyklus ist auf drei Warteversuche begrenzt, nicht unendlich.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        UO.SetGlobal("manual.delay", "invalid");
        for (int attempt = (int)(1); attempt <= 3; attempt += (int)(1))
        {
            await Delay(ReadDelay("manual.delay", 350));
        }

        return null;
    }

    dynamic ReadDelay(dynamic name, dynamic fallback)
    {
        var text = UO.GetGlobal(name);
        if (Truth(text == "N/A"))
        {
            return fallback;
        }

        if (!(Truth(IsNumeric(text))))
        {
            return fallback;
        }

        var value = Val(text);
        if (Truth(value < 50) || Truth(value > 5000))
        {
            return fallback;
        }

        return value;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setglobal-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-setglobal-uosetglobalname-value--uosetglobalstringdecimal"></a>
#### `UO.SetGlobal(name, value)` — `UO.SetGlobal(String,Decimal)`

**Parameter:** `name` (String), `value` (Decimal/Integer/String)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.State.Globals.SetGlobal`](DE-Runtime-Helpers-9#helper-98cdec48a161e9fc).
- [`InjectionScript.Runtime.State.Globals.SetGlobal`](DE-Runtime-Helpers-E#helper-e96b85587a5d39f9): `SetGlobal(name, value.ToString())`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void SetGlobal(string name, double value) => SetGlobal(name, value.ToString());
```

<a name="uo-setglobal-uosetglobalname-value--uosetglobalstringinteger"></a>
#### `UO.SetGlobal(name, value)` — `UO.SetGlobal(String,Integer)`

**Parameter:** `name` (String), `value` (Decimal/Integer/String)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.State.Globals.SetGlobal`](DE-Runtime-Helpers-8#helper-8e4e8203568b126e).
- [`InjectionScript.Runtime.State.Globals.SetGlobal`](DE-Runtime-Helpers-E#helper-e96b85587a5d39f9): `SetGlobal(name, value.ToString())`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void SetGlobal(string name, int value) => SetGlobal(name, value.ToString());
```

<a name="uo-setglobal-uosetglobalname-value--uosetglobalstringstring"></a>
#### `UO.SetGlobal(name, value)` — `UO.SetGlobal(String,String)`

**Parameter:** `name` (String), `value` (Decimal/Integer/String)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.State.Globals.SetGlobal`](DE-Runtime-Helpers-E#helper-e96b85587a5d39f9).

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void SetGlobal(string name, string value)
        {
            lock (globalsLock)
                globals[name] = value;
        }
```

<a name="uo-setglobal-uosetglobalglobalregion-varname-varvalue--uosetglobalanyanyany"></a>
#### `UO.SetGlobal(globalRegion, varName, varValue)` — `UO.SetGlobal(Any,Any,Any)`

**Parameter:** `globalRegion` (Any), `varName` (Any), `varValue` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-F#helper-fdb48d3c8e2796ee).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "setglobal":

                    state.GlobalVariables[Text(0) + "\u001F" + Text(1)] = Text(2);

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setmulpath"></a>
## UO.SetMulPath

[Українська](UO-Topic-profiles-configuration#uo-setmulpath) · [Русский](RU-UO-Topic-profiles-configuration#uo-setmulpath) · [English](EN-UO-Topic-profiles-configuration#uo-setmulpath) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-setmulpath) · [Français](FR-UO-Topic-profiles-configuration#uo-setmulpath) · [Italiano](IT-UO-Topic-profiles-configuration#uo-setmulpath) · [Español](ES-UO-Topic-profiles-configuration#uo-setmulpath) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-setmulpath) · [日本語](JA-UO-Topic-profiles-configuration#uo-setmulpath) · [한국어](KO-UO-Topic-profiles-configuration#uo-setmulpath)

<a name="uo-setmulpath-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.SetMulPath(object? pathValue);
```

Speichert die Pfadzeichenfolge mulPath zur Laufzeit.

<a name="uo-setmulpath-parameter"></a>
### Parameter

- `pathValue` – Text bis ToString; als übermittelt gespeichert.

<a name="uo-setmulpath-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-setmulpath-verhalten"></a>
### Verhalten

- Weist mulPath = ToString oder die leere Zeichenfolge zu. Die Datei wird nicht geöffnet, Kartendaten werden nicht neu geladen und die Pfadverfügbarkeit wird von dieser Funktion nicht überprüft.
- Dies ist der Kompatibilitätsspeicher der aktuellen Laufzeit. Es gibt keine Verbraucher im Projekt privat mulPath/showZ; Durch die Änderung werden keine Assets neu geladen oder die Höhenanzeige geändert.

<a name="uo-setmulpath-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-setmulpath-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.SetMulPath");
UO.SetMulPath("C:\\Ultima Online");
```

<a name="uo-setmulpath-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Speichert die Pfadzeichenfolge mulPath zur Laufzeit.

```csharp
UO.SetMulPath("C:\\Ultima Online");
```

<a name="uo-setmulpath-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Weist mulPath = ToString oder die leere Zeichenfolge zu. Die Datei wird nicht geöffnet, Kartendaten werden nicht neu geladen und die Pfadverfügbarkeit wird von dieser Funktion nicht überprüft.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetMulPath("");
    return null;
}
```

<a name="uo-setmulpath-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Dies ist der Kompatibilitätsspeicher der aktuellen Laufzeit. Es gibt keine Verbraucher im Projekt privat mulPath/showZ; Durch die Änderung werden keine Assets neu geladen oder die Höhenanzeige geändert.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        ApplyValue("C:\\Ultima Online");
        return null;
    }

    void ApplyValue(dynamic value)
    {
        UO.SetMulPath(value);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setmulpath-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-setmulpath-uosetmulpathpathvalue--uosetmulpathany"></a>
#### `UO.SetMulPath(pathValue)` — `UO.SetMulPath(Any)`

**Parameter:** `pathValue` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.SetMulPath`](DE-Runtime-Helpers-4#helper-4dc7a96757270342).
- [`InjectionScript.Runtime.InjectionValue.ToString`](DE-Runtime-Helpers-6#helper-62aab63838058ca3): `pathValue.ToString()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void SetMulPath(InjectionValue pathValue) => mulPath = pathValue.ToString() ?? string.Empty;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
