[Українська](UO-Topic-search-Part-2) · [Русский](RU-UO-Topic-search-Part-2) · [English](EN-UO-Topic-search-Part-2) · [Deutsch](DE-UO-Topic-search-Part-2) · [Français](FR-UO-Topic-search-Part-2) · [Italiano](IT-UO-Topic-search-Part-2) · [Español](ES-UO-Topic-search-Part-2) · [繁體中文](ZH-TW-UO-Topic-search-Part-2) · [日本語](JA-UO-Topic-search-Part-2) · [한국어](KO-UO-Topic-search-Part-2)

# Suchen — 2

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## Referenzteile

[1](DE-UO-Topic-search) · [2](DE-UO-Topic-search-Part-2)

## Vollständige Befehlsreferenz

---

<a name="uo-findman"></a>
## UO.FindMan

[Українська](UO-Topic-search-Part-2#uo-findman) · [Русский](RU-UO-Topic-search-Part-2#uo-findman) · [English](EN-UO-Topic-search-Part-2#uo-findman) · [Deutsch](DE-UO-Topic-search-Part-2#uo-findman) · [Français](FR-UO-Topic-search-Part-2#uo-findman) · [Italiano](IT-UO-Topic-search-Part-2#uo-findman) · [Español](ES-UO-Topic-search-Part-2#uo-findman) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uo-findman) · [日本語](JA-UO-Topic-search-Part-2#uo-findman) · [한국어](KO-UO-Topic-search-Part-2#uo-findman)

<a name="uo-findman-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.FindMan();
dynamic UO.FindMan(object? notoriety);
dynamic UO.FindMan(object? notoriety, object? distance);
dynamic UO.FindMan(object? notoriety, object? distance, object? nearest);
dynamic UO.FindMan(object? notoriety, object? distance, object? nearest, object? maxZ);
dynamic UO.FindMan(object? notoriety, object? distance, object? nearest, object? maxZ, object? body);
dynamic UO.FindMan(object? notoriety, object? distance, object? nearest, object? maxZ, object? body, object? color);
dynamic UO.FindMan(object? notoriety, object? distance, object? nearest, object? maxZ, object? body, object? color, object? includeSelf);
```

Findet einen serial nach Bekanntheit, Entfernung, Größe, Körper und hue. Wird zur Vorauswahl eines Ziels ohne automatischen Angriff verwendet.

<a name="uo-findman-parameter"></a>
### Parameter

- `notoriety` – Beziehungsstatus zum vom Server empfangenen Charakter: 0 – unbekannt, 1 – unschuldig, 2 – Verbündeter, 3 – grau, 4 – kriminell, 5 – Feind, 6 – Mörder, 7 – Unverwundbar. Die Zahl bedeutet einen Status; „5|6“ oder eine Reihe von Zahlen – eine der oben genannten. Es liegt nicht an der Farbe der Kleidung oder der Klasse. Eine negative Zahl (normalerweise -1), 0xFFFF, „beliebig“, eine leere Zeichenfolge oder ein leeres Array deaktiviert diesen Filter separat. Eine ungültige Zeichenfolge ohne gültige Zahlen findet niemanden. Die Reihenfolge der Status legt keine Priorität fest. Der 5-Filter wählt den Feind aus, anstatt automatisch ein beliebiges NPC/Monster auszuwählen. Die tatsächlichen Werte hängen vom Server ab.
- `distance` – Horizontaler Radius in Zellen einschließlich: 5 ermöglicht den Abstand 0..5. Der Abstand beträgt max(abs(dx),abs(dy)), daher ist die angrenzende Diagonale ebenfalls 1. Standardmäßig oder wenn die Zahl negativ ist, wird UO.FindDistance() anstelle einer unbegrenzten Suche verwendet. 0 verlässt dieselbe X/Y-Zelle. Nicht die Länge der Strecke; Hindernisse und Böden werden von diesem Parameter nicht überprüft.
- `nearest` – true/1 standardmäßig – der nächstgelegene, bei gleichem Abstand der kleinere serial; false/0 – der erste auf der Kundenliste, nicht der am weitesten entfernte.
- `maxZ` – Maximale Bauchmuskeln (Z des Ziels – Z des eigenen Charakters), einschließlich, in Welt-Z-Einheiten. Dabei handelt es sich nicht um die Anzahl der Stockwerke oder X/Y-Zellen. maxZ=4 mit Z-Spieler 10 erlaubt Z-Ziel 6..14; 0 erfordert genau die gleiche Höhe. Standardmäßig/für eine negative Zahl wird UO.FindVertical() verwendet. Auf der Treppe kann ein gleiches Z das gewünschte Ziel eliminieren. Selbst ein kleiner Unterschied in Z beweist nicht die Zugänglichkeit des Bodens.
- `body` – Grafik des Körpers des Charakters/NPC, nicht ID eines bestimmten Charakters und nicht type der getragenen Rüstung. Eine Zahl, eine Hex-Zeichenfolge, die Zeichenfolge „0x0190|0x0191“ oder ein Array von Zahlen. 0x0190 (400) – männlicher Mensch; 0x0191 (401) – weiblicher Mensch. Die Maske vereint beide Körper. Die Liste umfasst nicht automatisch andere Rassen, Geister oder Transformationen; Tabelle der Standard-Grafikkörpertypen. Eine negative Zahl (standardmäßig -1), 0xFFFF, „beliebig“, eine leere Zeichenfolge oder ein leeres Array allein – ein beliebiger Körper. Unbekannter Text ohne gültige Nummer führt zu einem leeren Ergebnis.
- `color` – Farbton von mobile selbst: int oder numerische/hexadezimale Zeichenfolge. Negative Zahl (standardmäßig -1) und 0xFFFF – jedes hue; 0 ist genau hue 0 und kein beliebiger Wert. Nicht die Farbe des Berühmtheitsstreifens oder der Farbton der Kleidung. Dieser Parameter überprüft nicht die Farbe des getragenen Artikels.
- `includeSelf` - true/1 ermöglicht self vorbehaltlich anderer Filter; false/0 schließt standardmäßig aus. Ignore gilt auch für self.

<a name="uo-findman-rückgabewert"></a>
### Rückgabewert

int serial oder 0 ohne Ergebnis. ID prüfen != 0; es ist nicht bool und keine Menge. Ändert FindItem/FindCount/GetFoundItems nicht und leitet keinen Angriff ein.

<a name="uo-findman-verhalten"></a>
### Verhalten

- Lokale Suche: nur bereits heruntergeladene Handys. Ignore wird berücksichtigt; self ist ausgeschlossen, mit Ausnahme des expliziten includeSelf=true in den Befehlen, die es unterstützen. Behälter und Gegenstände sind keine Mobilgeräte.
- Die Bedingungen gelten gemeinsam (AND). Gültige Alternativen innerhalb von body/bekanntheit werden durch OR kombiniert. Die Suche ändert FindItem, FindCount und GetFoundItems nicht.
- In body/bekanntheit verwendet eine Maske mit gültigen Zahlen genau diese: „any|5“ begrenzt sie immer noch auf den Wert 5. Leere/ungültige Elemente neben gültigen Zahlen werden ignoriert. Für keine Einschränkung übergeben Sie -1 separat. Übertragen Sie diese Regel nicht auf classMask: Unbekannter Klassenname lehnt die gesamte Liste ab.
- Die Teams öffnen keinen Bereich der Welt, laufen nicht zum Ziel und prüfen nicht die Passierbarkeit der Route. Zwischen der Auswahl und der Verarbeitung durch den Server kann sich der Zustand der Welt ändern.
- Die Übertragung von true und 1 ist für die Flags false und 0 gleichwertig. Andere Zahlen ungleich Null werden ebenfalls in true umgewandelt, aber 8/9 sind keine separaten Modi; Verwenden Sie klar true/false.
- Genaue Reihenfolge: Bekanntheit, Entfernung, Nähe, maxZ, body, Farbe, includeSelf. Anders als AttackNearest und GetMobiles.
- Es gibt keine Parameter classMask, aliveOnly oder visibleOnly. Überprüfen Sie ggf. das gefundene ID separat; Um unter allen lebenden/sichtbaren auszuwählen, verwenden Sie GetMobiles, damit der nächstgelegene Tote die anderen nicht verdeckt.

<a name="uo-findman-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-findman-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.FindMan(2, 12);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-findman-1-finden-und-speichern-sie-den-nächsten-verbündeten--direktes-skript"></a>
#### 1. Finden und speichern Sie den nächsten Verbündeten – direktes Skript

**Parameter und Ablauf:**

- 2 – Verbündeter, 12 – Radius. Der Rest: next=true, maxZ=FindVertical(), alle body/hue, self ausgeschlossen. Das Team rettet nur das Ziel, greift nicht an.

```csharp
var ally = UO.FindMan(2, 12);
if (Truth(ally == 0))
{
    return null;
}
UO.AddObject("ally_nearby", ally);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findman-2-geben-sie-jede-bedingung-vor-der-weiteren-aktion-an--skriptfunktion"></a>
#### 2. Geben Sie jede Bedingung vor der weiteren Aktion an – Skriptfunktion

**Parameter und Ablauf:**

- Die IsDead-Prüfung wurde separat durchgeführt. body spezifiziert Körper; bodyHue=-1 beschränkt sie nicht auf hue. Dieses Team klassifiziert nicht nach Kleidung.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var status = 5;
    var radius = 8;
    dynamic nearest = true;
    var height = 4;
    var bodies = "0x0190|0x0191";
    var bodyHue = -1;
    dynamic includeMe = false;
    var enemy = UO.FindMan(status, radius, nearest, height, bodies, bodyHue, includeMe);
    if (Truth(enemy != 0))
    {
        if (Truth(UO.IsDead(enemy) == 0))
        {
            UO.Attack(enemy);
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findman-3-finden-sie-zuerst-mobile-mit-der-spezifischen-hue--skriptklasse"></a>
#### 3. Finden Sie zuerst mobile mit der spezifischen hue – Skriptklasse

**Parameter und Ablauf:**

- Das erste -1 deaktiviert die Bekanntheit, das zweite -1 deaktiviert body. false in der dritten Position schaltet die Sortierung aus; das letzte false schließt self aus. Der Farbton der Kleidung wird nicht überprüft.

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
        var chosenHue = 0x0455;
        var mobile = UO.FindMan(-1, 10, false, 8, -1, chosenHue, false);
        if (Truth(mobile == 0))
        {
            return null;
        }

        UO.AddObject("body_hue_match", mobile);
        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-findman-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-findman-uofindman--uofindman"></a>
#### `UO.FindMan()` — `UO.FindMan()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-9#helper-97e5d5bf7186fd53).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMobiles`](DE-Runtime-Helpers-D#helper-df514fc24611d9e9): `bridge.GetMobiles()`.
- [`InjectionScript.Runtime.State.RuntimeDictionary.Set`](DE-Runtime-Helpers-7#helper-7a1287893d4f497e): `state.Objects.Set(arguments.Length > 0 ? Text(0) : "findman", mobile)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](DE-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "findman":

                {

                    int mobile = bridge.GetMobiles().FirstOrDefault();

                    if (mobile != 0) state.Objects.Set(arguments.Length > 0 ? Text(0) : "findman", mobile);

                    break;

                }
```

<a name="uo-findman-uofindmannotoriety--uofindmanany"></a>
#### `UO.FindMan(notoriety)` — `UO.FindMan(Any)`

**Parameter:** `notoriety` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindMan]`](DE-Runtime-Helpers-6#helper-63f844a063d41b62).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindMan`](DE-Runtime-Helpers-5#helper-5b5a72940cbed222): `CompactFindMan(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindMan(values))
```

<a name="uo-findman-uofindmannotoriety-distance--uofindmananyany"></a>
#### `UO.FindMan(notoriety, distance)` — `UO.FindMan(Any,Any)`

**Parameter:** `notoriety` (Any), `distance` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindMan]`](DE-Runtime-Helpers-6#helper-63f844a063d41b62).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindMan`](DE-Runtime-Helpers-5#helper-5b5a72940cbed222): `CompactFindMan(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindMan(values))
```

<a name="uo-findman-uofindmannotoriety-distance-nearest--uofindmananyanyany"></a>
#### `UO.FindMan(notoriety, distance, nearest)` — `UO.FindMan(Any,Any,Any)`

**Parameter:** `notoriety` (Any), `distance` (Any), `nearest` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindMan]`](DE-Runtime-Helpers-6#helper-63f844a063d41b62).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindMan`](DE-Runtime-Helpers-5#helper-5b5a72940cbed222): `CompactFindMan(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindMan(values))
```

<a name="uo-findman-uofindmannotoriety-distance-nearest-maxz--uofindmananyanyanyany"></a>
#### `UO.FindMan(notoriety, distance, nearest, maxZ)` — `UO.FindMan(Any,Any,Any,Any)`

**Parameter:** `notoriety` (Any), `distance` (Any), `nearest` (Any), `maxZ` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindMan]`](DE-Runtime-Helpers-6#helper-63f844a063d41b62).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindMan`](DE-Runtime-Helpers-5#helper-5b5a72940cbed222): `CompactFindMan(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindMan(values))
```

<a name="uo-findman-uofindmannotoriety-distance-nearest-maxz-body--uofindmananyanyanyanyany"></a>
#### `UO.FindMan(notoriety, distance, nearest, maxZ, body)` — `UO.FindMan(Any,Any,Any,Any,Any)`

**Parameter:** `notoriety` (Any), `distance` (Any), `nearest` (Any), `maxZ` (Any), `body` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindMan]`](DE-Runtime-Helpers-6#helper-63f844a063d41b62).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindMan`](DE-Runtime-Helpers-5#helper-5b5a72940cbed222): `CompactFindMan(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindMan(values))
```

<a name="uo-findman-uofindmannotoriety-distance-nearest-maxz-body-color--uofindmananyanyanyanyanyany"></a>
#### `UO.FindMan(notoriety, distance, nearest, maxZ, body, color)` — `UO.FindMan(Any,Any,Any,Any,Any,Any)`

**Parameter:** `notoriety` (Any), `distance` (Any), `nearest` (Any), `maxZ` (Any), `body` (Any), `color` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindMan]`](DE-Runtime-Helpers-6#helper-63f844a063d41b62).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindMan`](DE-Runtime-Helpers-5#helper-5b5a72940cbed222): `CompactFindMan(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindMan(values))
```

<a name="uo-findman-uofindmannotoriety-distance-nearest-maxz-body-color-includeself--uofindmananyanyanyanyanyanyany"></a>
#### `UO.FindMan(notoriety, distance, nearest, maxZ, body, color, includeSelf)` — `UO.FindMan(Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `notoriety` (Any), `distance` (Any), `nearest` (Any), `maxZ` (Any), `body` (Any), `color` (Any), `includeSelf` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindMan]`](DE-Runtime-Helpers-6#helper-63f844a063d41b62).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindMan`](DE-Runtime-Helpers-5#helper-5b5a72940cbed222): `CompactFindMan(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindMan(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-findmobile"></a>
## UO.FindMobile

[Українська](UO-Topic-search-Part-2#uo-findmobile) · [Русский](RU-UO-Topic-search-Part-2#uo-findmobile) · [English](EN-UO-Topic-search-Part-2#uo-findmobile) · [Deutsch](DE-UO-Topic-search-Part-2#uo-findmobile) · [Français](FR-UO-Topic-search-Part-2#uo-findmobile) · [Italiano](IT-UO-Topic-search-Part-2#uo-findmobile) · [Español](ES-UO-Topic-search-Part-2#uo-findmobile) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uo-findmobile) · [日本語](JA-UO-Topic-search-Part-2#uo-findmobile) · [한국어](KO-UO-Topic-search-Part-2#uo-findmobile)

<a name="uo-findmobile-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.FindMobile();
int UO.FindMobile(object? stateFilter);
int UO.FindMobile(object? stateFilter, object? rangeFilter);
int UO.FindMobile(object? stateFilter, object? rangeFilter, object? verticalFilter);
int UO.FindMobile(object? stateFilter, object? rangeFilter, object? verticalFilter, object? directionOrKind);
int UO.FindMobile(object? stateFilter, object? rangeFilter, object? verticalFilter, object? directionFilter, object? kindFilter);
```

Findet mithilfe gemeinsamer Zeichenfolgenfilter den nächstgelegenen geladenen Charakter bzw. die geladene Kreatur. Der Spieler selbst ist ausgeschlossen.

<a name="uo-findmobile-parameter"></a>
### Parameter

- `stateFilter` – Normalerweise alle / lebendig / tot; optional. Alle Argumente in der Implementierung sind Filterzeichenfolgen, daher ist es akzeptabel, mehrere Wörter in einem Argument zu kombinieren.
- `rangeFilter` – Typischerweise alle / nah (0..4) / mittel (5..9) / fern (von 10 bis Gesamtradius). Numerischer Radius wird an dieser Position nicht akzeptiert; die Gesamtgrenze ändert sich durch UO.FindDistance(value).
- `verticalFilter` - alles / oben / unten. oben: Kandidat.Z > self.Z, unten: Kandidat.Z < self.Z. Hierbei handelt es sich nicht um eine Boden- oder Z-Zahlentoleranz.
- `directionOrKind` – Die vierte Position des Formulars mit vier Argumenten: alle, Norden/Süden/Osten/Westen oder Mensch/NPC/Mob. Kann eine zusammengesetzte Zeichenfolge sein.
- `directionFilter` – Die vierte Position des Formulars mit fünf Argumenten: alle oder der Vergleich X/Y Nord/Süd/Ost/West. Dies ist die Position relativ zu self, nicht die Blickrichtung.
- `kindFilter` – Fünfte Position: alle / Mensch / NPC / Mob. Der Mensch umfasst männliche und weibliche Körper: 0x0190 – männlicher Mensch, 0x0191 – weiblicher Mensch, sowie die Standardkörper von Elfen/Wasserspeiern und Geistern. Vollständige Liste: Mensch. NPC – IsNpc und Mensch; Mob – IsNpc und NICHT menschlich. Die Wörter Monster und weiblich werden nicht akzeptiert.

<a name="uo-findmobile-rückgabewert"></a>
### Rückgabewert

int: serial von einem mobile oder 0, wenn es keine Übereinstimmungen gibt. Es ist keine Menge, kein Array, nicht type und nicht bool. Scheck gefunden != 0 bedeutet das Vorhandensein des Ergebnisses; Vergleich gefunden == true ist in C# nicht gültig: int ist nicht mit bool vergleichbar.

<a name="uo-findmobile-verhalten"></a>
### Verhalten

- Gilt für UO.FindMobile: 0 bis 5 Argumente. Die fehlenden Endargumente sind alle. Jedes Argument kann ein oder mehrere Wörter enthalten, getrennt durch Leerzeichen, Tabulator, Komma, Semikolon, | oder +. Alle Bedingungen werden durch AND zusammengefasst; Symbol | bedeutet hier nicht OR.
- Die Suche berücksichtigt nur heruntergeladene Mobiltelefone, schließt self aus und begrenzt die Entfernung auf max(1, UO.FindDistance()). Der Abstand wird nach der Regel max(abs(dx), abs(dy)); gemessen. ein diagonales Quadrat zählt als eins. Bei sich bewegenden Objekten kann die Entfernung die Schrittreihe berücksichtigen und die X/Y/Z-Vergleiche lesen die aktuellen Koordinaten aus.
- Unter den Passenden wird derjenige ausgewählt, der am nächsten kommt; bei gleichem Abstand - kleiner serial. Gibt int serial oder 0 anstelle von true/false, Anzahl oder Array zurück.
- UO.FindMobile ändert nicht FindItem/FindCount/GetFoundItems, wendet Ignore und UO.FindVertical nicht an und überprüft nicht die Sicht, Passierbarkeit oder Sichtlinie. Es werden keine entfernten Objekte verschoben, angezielt oder geladen.
- Numerische Radien/Z/Richtungen, Wörter Monster, Nordosten, Nordwesten, Südosten, Südwesten sind keine Filter. Ein unbekanntes Wort verursacht einen Fehler bei der Prüfung eines Kandidaten; Wenn es keine Kandidaten gibt, kann dieser Abschnitt nicht ausgeführt werden. Kombinieren Sie für einen diagonalen Bereich Nordosten usw.; Verwenden Sie zur numerischen Überprüfung die Eigenschaften gefundener Objekte oder UO.GetMobiles().

<a name="uo-findmobile-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-findmobile-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.FindMobile("all", "all", "above");
UO.Print("FindMobile: " + Convert.ToString(result));
```

<a name="uo-findmobile-1-suchen-und-überprüfen-sie-das-ergebnis--direktes-skript"></a>
#### 1. Suchen und überprüfen Sie das Ergebnis – direktes Skript

**Parameter und Ablauf:**

- Alles, alles, oben bestanden: Die Höhe des Objekts ist unbedingt größer als das Z des Zeichens. Gleiches Z ist nicht geeignet.
- 0 wird verarbeitet, bevor Eigenschaften gelesen werden. Print zeigt ID, Namen und Höhen; Es wird keine Spielaktion ausgelöst.

```csharp
var found = UO.FindMobile("all", "all", "above");
if (Truth(found == 0))
{
    UO.Print("No matching mobile");
    return null;
}
UO.Print("ID: " + Convert.ToString(found) + " | Name: " + UO.GetName(found));
UO.Print("Z: " + Convert.ToString(UO.GetZ(found)) + " | Self Z: " + Convert.ToString(UO.GetZ("self")));

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findmobile-2-kombination-von-bedingungen-mit-zeitradius--skriptfunktion"></a>
#### 2. Kombination von Bedingungen mit Zeitradius – Skriptfunktion

**Parameter und Ablauf:**

- 18 – externer Grenzwert; lebendig, nah, alle, alle, Mob legt kooperative Bedingungen fest. nah bleibt der Bereich bis 4, mittel - 5..9, fern - von 10.
- Gibt bei normalem Abschluss oder einem behandelten Fehler schließlich den vorherigen Radius zurück. Das Skript erweitert das Laden der Welt nicht.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var previous = UO.FindDistance();
    try
    {
        UO.FindDistance(18);
        var found = UO.FindMobile("alive", "near", "all", "all", "mob");
        if (Truth(found != 0))
        {
            UO.Print("Match: " + Convert.ToString(found));
            UO.Print("Distance: " + Convert.ToString(UO.GetDistance(found)));
        }
        else
        {
            UO.Print("No match in the loaded area");
        }
    }
    finally
    {
        UO.FindDistance(previous);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findmobile-3-vollständige-funktion-für-zusammengesetzten-filter--skriptklasse"></a>
#### 3. Vollständige Funktion für zusammengesetzten Filter – Skriptklasse

**Parameter und Ablauf:**

- Die Zeichenfolge „Nordosten“ wird an den Helfer übergeben. Dabei handelt es sich um mehrere Bedingungen einer Anfrage und nicht um eine sequentielle Suche nach unterschiedlichen Zielen.
- FindAndDescribe wird vollständig deklariert. Es gibt ID/0 zurück, ohne das Ziel oder den Charakter zu ändern.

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
        var id = FindAndDescribe("north east");
        UO.Print("Returned ID: " + Convert.ToString(id));
        return null;
    }

    dynamic FindAndDescribe(dynamic filters)
    {
        var id = UO.FindMobile(filters);
        if (Truth(id == 0))
        {
            UO.Print("Nothing matched: " + filters);
            return 0;
        }

        UO.Print(UO.GetName(id) + " | " + Convert.ToString(id));
        return id;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-findmobile-4-finden-sie-die-kreatur-und-überprüfen-sie-separat-die-genaue-entfernung--direktes-skript"></a>
#### 4. Finden Sie die Kreatur und überprüfen Sie separat die genaue Entfernung – direktes Skript

**Parameter und Ablauf:**

- alive/all/all/all/mob – fünf unterstützte Positionen. Der Abstand 2 wird überprüft, nachdem das nächstgelegene Ergebnis erhalten wurde.
- Ein solches Skript überprüft nicht den Weg zur Kreatur und setzt sich nicht in Bewegung.

```csharp
var found = UO.FindMobile("alive", "all", "all", "all", "mob");
if (Truth(found == 0))
{
    UO.Print("No loaded creature");
    return null;
}
if (Truth(UO.GetDistance(found) <= 2))
{
    UO.Print("Creature within two tiles: " + Convert.ToString(found));
}
else
{
    UO.Print("Nearest creature is farther away");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-findmobile-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-findmobile-uofindmobile--uofindmobile"></a>
#### `UO.FindMobile()` — `UO.FindMobile()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.FindMobile`](DE-Runtime-Helpers-8#helper-82c664293d06153a).
- [`InjectionScript.Runtime.InjectionApiUO.FindMobile`](DE-Runtime-Helpers-3#helper-37310f1df27789e1): `FindMobile(new InjectionValue("all"), new InjectionValue("all"), new InjectionValue("all"), new InjectionValue("all"))`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int FindMobile() => FindMobile(new InjectionValue("all"), new InjectionValue("all"),

            new InjectionValue("all"), new InjectionValue("all"));
```

<a name="uo-findmobile-uofindmobilestatefilter--uofindmobileany"></a>
#### `UO.FindMobile(stateFilter)` — `UO.FindMobile(Any)`

**Parameter:** `stateFilter` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.FindMobile`](DE-Runtime-Helpers-D#helper-d9141fe30e2b7e6a).
- [`InjectionScript.Runtime.InjectionApiUO.FindMobile`](DE-Runtime-Helpers-3#helper-37310f1df27789e1): `FindMobile(stateFilter, new InjectionValue("all"), new InjectionValue("all"), new InjectionValue("all"))`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int FindMobile(InjectionValue stateFilter) => FindMobile(stateFilter, new InjectionValue("all"),

            new InjectionValue("all"), new InjectionValue("all"));
```

<a name="uo-findmobile-uofindmobilestatefilter-rangefilter--uofindmobileanyany"></a>
#### `UO.FindMobile(stateFilter, rangeFilter)` — `UO.FindMobile(Any,Any)`

**Parameter:** `stateFilter` (Any), `rangeFilter` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.FindMobile`](DE-Runtime-Helpers-C#helper-c40cf04bc1df54c0).
- [`InjectionScript.Runtime.InjectionApiUO.FindMobile`](DE-Runtime-Helpers-3#helper-37310f1df27789e1): `FindMobile(stateFilter, rangeFilter, new InjectionValue("all"), new InjectionValue("all"))`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int FindMobile(InjectionValue stateFilter, InjectionValue rangeFilter) => FindMobile(stateFilter,

            rangeFilter, new InjectionValue("all"), new InjectionValue("all"));
```

<a name="uo-findmobile-uofindmobilestatefilter-rangefilter-verticalfilter--uofindmobileanyanyany"></a>
#### `UO.FindMobile(stateFilter, rangeFilter, verticalFilter)` — `UO.FindMobile(Any,Any,Any)`

**Parameter:** `stateFilter` (Any), `rangeFilter` (Any), `verticalFilter` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.FindMobile`](DE-Runtime-Helpers-A#helper-ab6c551967ac809e).
- [`InjectionScript.Runtime.InjectionApiUO.FindMobile`](DE-Runtime-Helpers-3#helper-37310f1df27789e1): `FindMobile(stateFilter, rangeFilter, verticalFilter, new InjectionValue("all"))`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int FindMobile(InjectionValue stateFilter, InjectionValue rangeFilter, InjectionValue verticalFilter) =>

            FindMobile(stateFilter, rangeFilter, verticalFilter, new InjectionValue("all"));
```

<a name="uo-findmobile-uofindmobilestatefilter-rangefilter-verticalfilter-directionorkind--uofindmobileanyanyanyany"></a>
#### `UO.FindMobile(stateFilter, rangeFilter, verticalFilter, directionOrKind)` — `UO.FindMobile(Any,Any,Any,Any)`

**Parameter:** `stateFilter` (Any), `rangeFilter` (Any), `verticalFilter` (Any), `directionOrKind` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindMobile]`](DE-Runtime-Helpers-C#helper-c5537f2d211ea9d1).
- [`InjectionScript.Runtime.InjectionApiUO.FindMobile`](DE-Runtime-Helpers-3#helper-37310f1df27789e1): `FindMobile(values[0], values[1], values[2], values[3])`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(

                    FindMobile(values[0], values[1], values[2], values[3]))
```

<a name="uo-findmobile-uofindmobilestatefilter-rangefilter-verticalfilter-directionfilter-kindfilter--uofindmobileanyanyanyanyany"></a>
#### `UO.FindMobile(stateFilter, rangeFilter, verticalFilter, directionFilter, kindFilter)` — `UO.FindMobile(Any,Any,Any,Any,Any)`

**Parameter:** `stateFilter` (Any), `rangeFilter` (Any), `verticalFilter` (Any), `directionFilter` (Any), `kindFilter` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindMobile]`](DE-Runtime-Helpers-3#helper-3b33ff494f4be826).
- [`InjectionScript.Runtime.InjectionApiUO.FindMobile`](DE-Runtime-Helpers-5#helper-54ae6763c6d5807d): `FindMobile(values[0], values[1], values[2], values[3], values[4])`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(

                    FindMobile(values[0], values[1], values[2], values[3], values[4]))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-findnotoriety"></a>
## UO.FindNotoriety

[Українська](UO-Topic-search-Part-2#uo-findnotoriety) · [Русский](RU-UO-Topic-search-Part-2#uo-findnotoriety) · [English](EN-UO-Topic-search-Part-2#uo-findnotoriety) · [Deutsch](DE-UO-Topic-search-Part-2#uo-findnotoriety) · [Français](FR-UO-Topic-search-Part-2#uo-findnotoriety) · [Italiano](IT-UO-Topic-search-Part-2#uo-findnotoriety) · [Español](ES-UO-Topic-search-Part-2#uo-findnotoriety) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uo-findnotoriety) · [日本語](JA-UO-Topic-search-Part-2#uo-findnotoriety) · [한국어](KO-UO-Topic-search-Part-2#uo-findnotoriety)

<a name="uo-findnotoriety-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.FindNotoriety(object? @type, object? notoriety);
dynamic UO.FindNotoriety(object? @type, object? notoriety, object? distance);
dynamic UO.FindNotoriety(object? @type, object? notoriety, object? distance, object? nearest);
dynamic UO.FindNotoriety(object? @type, object? notoriety, object? distance, object? nearest, object? maxZ);
dynamic UO.FindNotoriety(object? @type, object? notoriety, object? distance, object? nearest, object? maxZ, object? color);
dynamic UO.FindNotoriety(object? @type, object? notoriety, object? distance, object? nearest, object? maxZ, object? color, object? container);
```

Sucht nacheinander nach einem anderen mobile body/type und erlaubt Bekanntheit. Geeignet, wenn Sie einen bestimmten Charakter mit der richtigen Einstellung benötigen; Mit erweiterten Formen können Sie Radius, Höhe und hue einschränken. Hierbei handelt es sich lediglich um eine Objektauswahl, nicht um einen Angriff.

<a name="uo-findnotoriety-parameter"></a>
### Parameter

- `type` – Ein numerischer Textkörper graphic oder eine Hexadezimalzeichenfolge; nicht serial, nicht type des getragenen Artikels und nicht des Arrays. 0x0190 (400) – männlicher Mensch, 0x0191 (401) – weiblicher Mensch; Dabei handelt es sich um unterschiedliche Präzisionsfilter. Die beiden body erfordern separate Aufrufe oder GetMobiles mit einer Maske. -1 oder 0xFFFF – jeder Körper.
- `notoriety` – Beziehungsstatus zum vom Server empfangenen Charakter: 0 – unbekannt, 1 – unschuldig, 2 – Verbündeter, 3 – grau, 4 – kriminell, 5 – Feind, 6 – Mörder, 7 – Unverwundbar. Die Zahl bedeutet einen Status; „5|6“ oder eine Reihe von Zahlen – eine der oben genannten. Es liegt nicht an der Farbe der Kleidung oder der Klasse. Eine negative Zahl (normalerweise -1), 0xFFFF, „beliebig“, eine leere Zeichenfolge oder ein leeres Array deaktiviert diesen Filter separat. Eine ungültige Zeichenfolge ohne gültige Zahlen findet niemanden. Die Reihenfolge der Status legt keine Priorität fest. Der 5-Filter wählt den Feind aus, anstatt automatisch ein beliebiges NPC/Monster auszuwählen. Die tatsächlichen Werte hängen vom Server ab. Mehrere Werte werden als OR kombiniert: die Zahl 5, die Zeichenfolge „5|6“ oder ein flaches Array aus Zahlen/numerischen Zeichenfolgen. Sie können flache Arrays und einzelne Argumente mischen. Die Reihenfolge der Werte legt keine Priorität fest. Nicht numerische Token sind ausgeschlossen; Eine völlig fehlerhafte Maske findet nichts. Verschachtelte Arrays sind keine Zahlen und werden als ungültige Elemente ignoriert; Mehrdimensionale Masken werden nicht unterstützt. Merkmal der numerischen Form mit zwei Argumenten: Nur ein negativer Code deaktiviert den Filter, der numerische 0xFFFF gilt als wörtlicher Code und findet normalerweise niemanden.
- `distance` – Horizontaler Radius in Zellen einschließlich: 5 ermöglicht den Abstand 0..5. Der Abstand beträgt max(abs(dx),abs(dy)), daher ist die angrenzende Diagonale ebenfalls 1. Standardmäßig oder wenn die Zahl negativ ist, wird UO.FindDistance() anstelle einer unbegrenzten Suche verwendet. 0 verlässt dieselbe X/Y-Zelle. Nicht die Länge der Strecke; Hindernisse und Böden werden von diesem Parameter nicht überprüft.
- `nearest` - false/0 Standard: erster Treffer in der weltweiten Aufzählungsreihenfolge, keine Garantie für den nächsten oder kleineren ID. true/1: am nächsten, wenn gleich, kleiner serial.
- `maxZ` – Maximale Bauchmuskeln (Z des Ziels – Z des eigenen Charakters), einschließlich, in Welt-Z-Einheiten. Dabei handelt es sich nicht um die Anzahl der Stockwerke oder X/Y-Zellen. maxZ=4 mit Z-Spieler 10 erlaubt Z-Ziel 6..14; 0 erfordert genau die gleiche Höhe. Standardmäßig/für eine negative Zahl wird UO.FindVertical() verwendet. Auf der Treppe kann ein gleiches Z das gewünschte Ziel eliminieren. Selbst ein kleiner Unterschied in Z beweist nicht die Zugänglichkeit des Bodens.
- `color` – Farbton von mobile selbst: int oder numerische/hexadezimale Zeichenfolge. Negative Zahl (standardmäßig -1) und 0xFFFF – jedes hue; 0 ist genau hue 0 und kein beliebiger Wert. Nicht die Farbe des Berühmtheitsstreifens oder der Farbton der Kleidung. Dieser Parameter überprüft nicht die Farbe des getragenen Artikels.
- `container` – Standardmäßig nicht vorhanden: Welt. Wenn angegeben, sind ground/"ground"/UO.Ground(), die Zahlen 0/1 und -1/"my" als kompatible Weltbezeichnungen in diesem bestimmten Befehl akzeptabel. Ein expliziter serial-Container oder „backpack“ gibt 0 zurück: Es befinden sich keine Mobiltelefone im Container. Fügt keine Suche nach Dingen hinzu.

<a name="uo-findnotoriety-rückgabewert"></a>
### Rückgabewert

int - serial des ausgewählten mobile oder 0, wenn es kein passendes gibt. Dies ist ID, nicht graphic/type, die Anzahl der gefundenen Objekte oder true/false: verwenden Sie if (found != 0) { ... }, not found == true. Ein gefundenes ID kann an UO.AddObject, UO.Attack oder UO.Follow übergeben werden, allerdings wird jede Spielaktion separat aufgerufen.

<a name="uo-findnotoriety-verhalten"></a>
### Verhalten

- Die Suche liest nur Mobiltelefone, die bereits vom Client heruntergeladen wurden; Vernichtete Datensätze und Ignore sind ausgeschlossen. Der Aufruf selbst öffnet kein Ziel, greift nicht an, geht nicht zum Ziel und fordert keine Remote-Objekte vom Server an.
- Die Entfernung ist geometrisch max(abs(dx),abs(dy)), nicht die Routenlänge. Die Nähe garantiert nicht das Fehlen einer Wand oder die Zugänglichkeit einer anderen Etage. Der Zustand kann sich bei der Rückgabe ändern.
- Leben, Tarnung und Sichtlinie werden nicht automatisch überprüft. Wenn sie wichtig sind, verwenden Sie GetMobiles mit aliveOnly/visibleOnly oder Ihre eigenen Schecks. Wenn ein Server den Status „Feind“ hat, ist kein NPC berechtigt.
- Von 2 bis 7 Argumenten. Um maxZ zu übertragen, müssen Sie die vorherige Entfernung und den nächsten Abstand angeben. Für mehrfache Bekanntheit in diesem Befehl verwenden Sie eine einzelne Maske „5|6“ oder ein flaches Array im zweiten Argument; Das dritte Argument ist die Distanz, nicht der zweite Status.
- Ein wichtiger Unterschied in der Form: zwei Argumente mit NUMERIC Notoriety Call Bridge.FindNotoriety, wobei das alte FindItem/FindCount/GetFoundItems verworfen und alle Übereinstimmungen aufgezeichnet werden. Zwei STRING/ARARY-Argumente sowie alle Formen mit 3..7-Argumenten geben nur ID zurück und behalten die gleichen Find*-Felder bei. Lesen Sie FindCount nicht als Ergebnis einer erweiterten Abfrage.
- Alle Formen schließen self und Ignore aus, verwenden Sie die Grenze Z; Live-/sichtbare Filter und keine Sichtlinie. Keine Übereinstimmungen geben 0 zurück. Unlesbares type/distance/maxZ/color führt zu einem Konvertierungsfehler.

<a name="uo-findnotoriety-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-findnotoriety-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.FindNotoriety(0x0190, 5);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-findnotoriety-1-zählen-sie-männer-und-frauen-mit-dem-ruf-eines-feindes--direktes-drehbuch"></a>
#### 1. Zählen Sie Männer und Frauen mit dem Ruf eines Feindes – direktes Drehbuch

**Parameter und Ablauf:**

- 0x0190 (400) ist ein männlicher menschlicher Körper, 0x0191 (401) ist ein weiblicher menschlicher Körper. 5 – Feind. Jeder Anruf erhält EIN body; Die Zeichenfolge 0x0190|0x0191 wird an dieser Position nicht unterstützt. Es werden die aktuellen FindDistance/FindVertical verwendet.
- Nach dem zweiten Aufruf beziehen sich FindItem/FindCount/GetFoundItems nur auf weibliche Körper; die erste Menge wird in menCount gespeichert. Der zurückgegebene Mann/die zurückgegebene Frau ist der erste serial oder 0, nicht die Nummer. NPC mit solchen Körpern können ebenfalls in das Ergebnis einbezogen werden; Geister und andere Rassen sind in diesen beiden body nicht enthalten.

```csharp
var man = UO.FindNotoriety(0x0190, 5);
var menCount = UO.FindCount();
var woman = UO.FindNotoriety(0x0191, 5);
var womenCount = UO.FindCount();
UO.Print("Male humans: " + Convert.ToString(menCount));
UO.Print("Female humans: " + Convert.ToString(womenCount));
UO.Print("Total humans: " + Convert.ToString(menCount + womenCount));
```

<a name="uo-findnotoriety-2-der-nächstgelegene-von-zwei-höhenbegrenzten-status--skriptfunktion"></a>
#### 2. Der nächstgelegene von zwei höhenbegrenzten Status – Skriptfunktion

**Parameter und Ablauf:**

- -1 im ersten Parameter – beliebiger Körper; -1 im sechsten - beliebiges hue. ground – Frieden. FindCount wurde seit diesem Formular nicht aktualisiert; Verwendung gefunden.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var found = UO.FindNotoriety(-1, "5|6", 12, true, 4, -1, "ground");
    if (Truth(found != 0))
    {
        UO.AddObject("near_enemy", found);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findnotoriety-3-array-von-status-im-zweiten-parameter--szenarioklasse"></a>
#### 3. Array von Status im zweiten Parameter – Szenarioklasse

**Parameter und Ablauf:**

- Das Array enthält zwei Codes. Fehlende Endargumente bedeuten den aktuellen Radius/Z, den nächsten=false und jeden hue. Dies ist nicht der Eintrag UO.FindNotoriety(type,5,6): dort wäre 6 der Radius.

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
        dynamic[] allowed = new dynamic[checked((int)(1) + 1)];
        allowed[0] = 5;
        allowed[1] = 6;
        var found = UO.FindNotoriety(0x0191, allowed);
        if (Truth(found != 0))
        {
            UO.AddObject("allowed_mobile", found);
            UO.Print("Selected ID: " + Convert.ToString(found));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-findnotoriety-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-findnotoriety-uofindnotorietytype-notoriety--uofindnotorietyanyany"></a>
#### `UO.FindNotoriety(type, notoriety)` — `UO.FindNotoriety(Any,Any)`

**Parameter:** `type` (Any), `notoriety` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindNotoriety]`](DE-Runtime-Helpers-3#helper-349450745b0ef0ed).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindNotoriety`](DE-Runtime-Helpers-F#helper-fd1bfe16034773e2): `CompactFindNotoriety(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindNotoriety(values))
```

<a name="uo-findnotoriety-uofindnotorietytype-notoriety-distance--uofindnotorietyanyanyany"></a>
#### `UO.FindNotoriety(type, notoriety, distance)` — `UO.FindNotoriety(Any,Any,Any)`

**Parameter:** `type` (Any), `notoriety` (Any), `distance` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindNotoriety]`](DE-Runtime-Helpers-3#helper-349450745b0ef0ed).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindNotoriety`](DE-Runtime-Helpers-F#helper-fd1bfe16034773e2): `CompactFindNotoriety(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindNotoriety(values))
```

<a name="uo-findnotoriety-uofindnotorietytype-notoriety-distance-nearest--uofindnotorietyanyanyanyany"></a>
#### `UO.FindNotoriety(type, notoriety, distance, nearest)` — `UO.FindNotoriety(Any,Any,Any,Any)`

**Parameter:** `type` (Any), `notoriety` (Any), `distance` (Any), `nearest` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindNotoriety]`](DE-Runtime-Helpers-3#helper-349450745b0ef0ed).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindNotoriety`](DE-Runtime-Helpers-F#helper-fd1bfe16034773e2): `CompactFindNotoriety(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindNotoriety(values))
```

<a name="uo-findnotoriety-uofindnotorietytype-notoriety-distance-nearest-maxz--uofindnotorietyanyanyanyanyany"></a>
#### `UO.FindNotoriety(type, notoriety, distance, nearest, maxZ)` — `UO.FindNotoriety(Any,Any,Any,Any,Any)`

**Parameter:** `type` (Any), `notoriety` (Any), `distance` (Any), `nearest` (Any), `maxZ` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindNotoriety]`](DE-Runtime-Helpers-3#helper-349450745b0ef0ed).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindNotoriety`](DE-Runtime-Helpers-F#helper-fd1bfe16034773e2): `CompactFindNotoriety(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindNotoriety(values))
```

<a name="uo-findnotoriety-uofindnotorietytype-notoriety-distance-nearest-maxz-color--uofindnotorietyanyanyanyanyanyany"></a>
#### `UO.FindNotoriety(type, notoriety, distance, nearest, maxZ, color)` — `UO.FindNotoriety(Any,Any,Any,Any,Any,Any)`

**Parameter:** `type` (Any), `notoriety` (Any), `distance` (Any), `nearest` (Any), `maxZ` (Any), `color` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindNotoriety]`](DE-Runtime-Helpers-3#helper-349450745b0ef0ed).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindNotoriety`](DE-Runtime-Helpers-F#helper-fd1bfe16034773e2): `CompactFindNotoriety(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindNotoriety(values))
```

<a name="uo-findnotoriety-uofindnotorietytype-notoriety-distance-nearest-maxz-color-container--uofindnotorietyanyanyanyanyanyanyany"></a>
#### `UO.FindNotoriety(type, notoriety, distance, nearest, maxZ, color, container)` — `UO.FindNotoriety(Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `type` (Any), `notoriety` (Any), `distance` (Any), `nearest` (Any), `maxZ` (Any), `color` (Any), `container` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindNotoriety]`](DE-Runtime-Helpers-3#helper-349450745b0ef0ed).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindNotoriety`](DE-Runtime-Helpers-F#helper-fd1bfe16034773e2): `CompactFindNotoriety(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindNotoriety(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-findquantity"></a>
## UO.FindQuantity

[Українська](UO-Topic-search-Part-2#uo-findquantity) · [Русский](RU-UO-Topic-search-Part-2#uo-findquantity) · [English](EN-UO-Topic-search-Part-2#uo-findquantity) · [Deutsch](DE-UO-Topic-search-Part-2#uo-findquantity) · [Français](FR-UO-Topic-search-Part-2#uo-findquantity) · [Italiano](IT-UO-Topic-search-Part-2#uo-findquantity) · [Español](ES-UO-Topic-search-Part-2#uo-findquantity) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uo-findquantity) · [日本語](JA-UO-Topic-search-Part-2#uo-findquantity) · [한국어](KO-UO-Topic-search-Part-2#uo-findquantity)

<a name="uo-findquantity-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.FindQuantity();
```

Liest die aktuelle Menge im ersten Suchergebnis.

<a name="uo-findquantity-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-findquantity-rückgabewert"></a>
### Rückgabewert

int – aktuelle Menge des Artikels mit serial FindItem, 1 für ein vorhandenes Zeichen, 0 für ein fehlendes/gelöschtes Objekt. Andere gefundene Stapel sind nicht kumulativ. Im Gegensatz zu FindFullQuantity wird beim Aufruf die Menge aus dem aktuellen Objekt gelesen.

<a name="uo-findquantity-verhalten"></a>
### Verhalten

- Die Daten gehören zur letzten normalen Suche dieses Skripts. FindType mit 1–5-Argumenten, FindTypeEx, Count/CountEx/CountGround ersetzen die Ergebnisse. Zum Ändern dieses Snapshots sind keine erweiterten gefilterten Zeichenbefehle erforderlich.
- Eine neue Suche ohne Übereinstimmungen löscht FindItem, FindCount und FindFullQuantity sowie GetFoundItems. Das alleinige Lesen eines Ergebnisses löst keine neue Suche aus.

<a name="uo-findquantity-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-findquantity-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
UO.FindType(0x0EED, -1, "backpack");
object? result = UO.FindQuantity();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-findquantity-1-gold-suchergebnisse-messen--direktes-skript"></a>
#### 1. Gold-Suchergebnisse messen – direktes Skript

**Parameter und Ablauf:**

- type=0x0EED – Gold; color=-1 – beliebig hue; backpack – nur der direkte Inhalt des Rucksacks in dieser Form FindType.
- int – aktuelle Menge des Artikels mit serial FindItem, 1 für ein vorhandenes Zeichen, 0 für ein fehlendes/gelöschtes Objekt. Andere gefundene Stapel sind nicht kumulativ. Im Gegensatz zu FindFullQuantity wird beim Aufruf die Menge aus dem aktuellen Objekt gelesen.

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var value = UO.FindQuantity();
UO.Print(Convert.ToString(value));
```

<a name="uo-findquantity-2-artikel-und-einheiten-vergleichen--skriptfunktion"></a>
#### 2. Artikel und Einheiten vergleichen – Skriptfunktion

**Parameter und Ablauf:**

- Alle vier Lesevorgänge gehören zu einer Suche, bis dazwischen eine weitere Suche aufgerufen wird.
- Zum Beispiel zwei Stapel von 50: Artikel=2, Erster Stapel=50, Alle Einheiten=100; Zuerst enthält ID das eindeutige ID eines Stapels.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var found = UO.FindType(0x0EED, -1, "backpack");
    UO.Print("Items: " + Convert.ToString(UO.FindCount()));
    UO.Print("First stack: " + Convert.ToString(UO.FindQuantity()));
    UO.Print("All units: " + Convert.ToString(UO.FindFullQuantity()));
    UO.Print("First ID: 0x" + Hex(UO.FindItem()));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-findquantity-3-ergebnis-bis-zur-nächsten-suche-speichern--skriptklasse"></a>
#### 3. Ergebnis bis zur nächsten Suche speichern – Skriptklasse

**Parameter und Ablauf:**

- Das erste type ist Gold, das zweite 0x0F7A ist ein separater Reagenztyp. Das neue Team verändert die Gesamtaufnahme.
- Gespeichert bleibt die Nummer aus der ersten Suche. Der zweite Messwert gilt für das Reagenz, auch wenn keine Übereinstimmung vorliegt.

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
        var found = UO.FindType(0x0EED, -1, "backpack");
        var saved = UO.FindQuantity();
        found = UO.FindType(0x0F7A, -1, "backpack");
        UO.Print("Saved: " + Convert.ToString(saved));
        UO.Print("Current: " + Convert.ToString(UO.FindQuantity()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-findquantity-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-findquantity-uofindquantity--uofindquantity"></a>
#### `UO.FindQuantity()` — `UO.FindQuantity()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-4#helper-496cd933fe013ff9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindQuantity`](DE-Runtime-Helpers-D#helper-d1fd026ba4599c59): `bridge.FindQuantity()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "findquantity": return new InjectionValue(bridge.FindQuantity());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-findtype"></a>
## UO.FindType

[Українська](UO-Topic-search-Part-2#uo-findtype) · [Русский](RU-UO-Topic-search-Part-2#uo-findtype) · [English](EN-UO-Topic-search-Part-2#uo-findtype) · [Deutsch](DE-UO-Topic-search-Part-2#uo-findtype) · [Français](FR-UO-Topic-search-Part-2#uo-findtype) · [Italiano](IT-UO-Topic-search-Part-2#uo-findtype) · [Español](ES-UO-Topic-search-Part-2#uo-findtype) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uo-findtype) · [日本語](JA-UO-Topic-search-Part-2#uo-findtype) · [한국어](KO-UO-Topic-search-Part-2#uo-findtype)

<a name="uo-findtype-c-signaturen"></a>
### C#-Signaturen

```csharp
string UO.FindType(object? @type);
string UO.FindType(object? @type, object? color);
string UO.FindType(object? @type, object? color, object? container);
string UO.FindType(object? @type, object? color, object? container, object? range);
string UO.FindType(object? @type, object? color, object? container, object? distance, object? recursive);
string UO.FindType(object? @type, object? color, object? container, object? distance, object? notoriety, object? nearest);
string UO.FindType(object? @type, object? color, object? container, object? distance, object? notoriety, object? nearest, object? maxZ);
string UO.FindType(object? @type, object? color, object? container, object? distance, object? notoriety, object? nearest, object? maxZ, object? mobileOnly);
string UO.FindType(object? @type, object? color, object? container, object? distance, object? notoriety, object? nearest, object? maxZ, object? mobileOnly, object? itemOnly);
string UO.FindType(object? @type, object? color, object? container, object? distance, object? notoriety, object? nearest, object? maxZ, object? mobileOnly, object? itemOnly, object? includeIgnored);
string UO.FindType(object? @type, object? color, object? container, object? distance, object? notoriety, object? nearest, object? maxZ, object? mobileOnly, object? itemOnly, object? includeIgnored, object? includeSelf);
string UO.FindType(object? @type, object? color, object? container, object? distance, object? notoriety, object? nearest, object? maxZ, object? mobileOnly, object? itemOnly, object? includeIgnored, object? includeSelf, object? aliveOnly);
string UO.FindType(object? @type, object? color, object? container, object? distance, object? notoriety, object? nearest, object? maxZ, object? mobileOnly, object? itemOnly, object? includeIgnored, object? includeSelf, object? aliveOnly, object? visibleOnly);
string UO.FindType(object? @type, object? color, object? container, object? distance, object? notoriety, object? nearest, object? maxZ, object? mobileOnly, object? itemOnly, object? includeIgnored, object? includeSelf, object? aliveOnly, object? visibleOnly, object? nameMask);
```

Sucht nach Elementen und Charakteren, die bereits vom Client heruntergeladen wurden. Sie können nach Typ, Farbe, Behälter, Entfernung und zusätzlichen Filtern suchen. Das Ergebnis ist der Hex-String serial des ausgewählten Objekts; Eine leere Zeichenfolge bedeutet keine Übereinstimmung. Das Team selbst öffnet keine Container, hebt keinen Gegenstand auf und greift das gefundene Ziel nicht an.

<a name="uo-findtype-parameter"></a>
### Parameter

- `type` – Ein graphic-Element oder body-Zeichen: Ganzzahl oder Zahlenzeichenfolge. 0x0EED - Gold; 0x0190 (400) – männlicher Mensch; 0x0191 (401) – weiblicher Mensch. Ein type 0x0190 beinhaltet nicht 0x0191. Um Charaktere beider Geschlechter aufzulisten, verwenden Sie GetMobiles mit body="0x0190|0x0191"; die Maske wird nicht an dieses einzelne Argument FindType übergeben. Ein negativer Wert oder 0xFFFF löscht den Typfilter.
- `color` – Farbton/Farbe: Ganzzahl oder Zahlenfolge. -1 oder 0xFFFF bedeutet jede Farbe; 0 – speziell hue 0. Merkmal des Formulars mit zwei Argumenten: Die Zeilen „ground“, „backpack“, „my“ an zweiter Stelle wählen den Suchbereich anstelle der Farbe aus. „my“ ermöglicht die Umgehung beladener Untercontainer.
- `container` – Suchbereich: „ground“ – die Welt, „backpack“ – die oberste Ebene Ihres Rucksacks, „my“ – ein Rucksack mit beladenen Unterbehältern in Kurzform; Sie können auch serial des Containers oder den gespeicherten Namen des Objekts übergeben. Container öffnen sich nicht automatisch. Die erweiterten Formen 7–14 der Argumente iterieren über den direkten Inhalt des angegebenen Containers und haben kein rekursives Flag.
- `range` – Das vierte Argument der Vier-Argument-Form: Abstand in Zellen. Ein negativer Wert verwendet die allgemeine Einstellung FindDistance; 0 hinterlässt nur Übereinstimmungen in derselben Zelle. Für einen Artikel in einem Container wird die Position des Containers in der Welt berücksichtigt.
- `distance` – Abstand in Zellen an Position 4 in Form von fünf Argumenten. -1 verwendet FindDistance; Die Zahl 0 und höher legt einen expliziten Grenzwert fest. Dies ist der Suchradius, nicht die Länge der Route.
- `recursive` – NUR das fünfte Argument der Form von fünf Argumenten: 1/true – sucht auch in geladenen Untercontainern, 0/false – nur die oberste Ebene. Das ist keine Berühmtheit. Durch den Wechsel zur Form mit sechs Argumenten ändert sich die Bedeutung der Position 5.
- `notoriety` – Position von 5 in den Argumentformen 6–14. Ruf des Charakters: 0 unbekannt, 1 unschuldig, 2 Verbündeter, 3 angreifbar, 4 kriminell, 5 Feind, 6 Mörder, 7 unverwundbar. Sie können eine Zahl, die Zeichenfolge „3|6“ oder ein Array von Werten übergeben. -1, 0xFFFF oder „any“ deaktiviert den Filter. Wenn der Filter aktiv ist, werden Elemente ausgeschlossen: Sie haben keinen Bekanntheitsgrad.
- `nearest` – Position 6: 1/true – wählen Sie das am nächsten geeignete Zeichen aus und in der erweiterten Form 7–14 – den am nächsten liegenden Kandidaten eines beliebigen zulässigen Typs; wenn der Abstand gleich ist, wird serial verwendet. 0/false behält die Suchreihenfolge bei. Im Formular mit sechs Argumenten wird bei der Suche nach Artikeln die normale Artikelsuchreihenfolge verwendet.
- `maxZ` - Position 7: maximale absolute Z-Höhendifferenz mit eigenem Zeichen. 0 – gleiche Höhe; -1 benötigt FindVertical. Bei Gegenständen innerhalb eines Containers wird die Höhe des Containers überprüft. Dies ist keine Etagennummer.
- `mobileOnly` – Position 8: 1/true – nur Charaktere und Mobs belassen; 0/false – auch Elemente zulassen. Wenn es kein Argument gibt, false.
- `itemOnly` – Position 9: 1/true – nur Objekte belassen; 0/false – auch Zeichen zulassen. Falls fehlend, false. Gleichzeitiges mobileOnly=true und itemOnly=true ergibt ein leeres Ergebnis.
- `includeIgnored` – Position 10: 1/true – Objekte von IgnoreList zulassen; 0/false – schließen Sie sie aus. Der Standardwert ist false. Der Befehl IgnoreList selbst ändert sich nicht.
- `includeSelf` – Position 11: 1/true – erlauben Sie Ihren eigenen Charakter unter den Kandidaten mobile; 0/false – ausschließen. Der Standardwert ist false. Betrifft keine Gegenstände.
- `aliveOnly` – Position 12: 1/true – tote Zeichen ausschließen; 0/false – beide Zustände zulassen. Der Standardwert ist false. Dieser Filter prüft nicht den Zustand des Artikels.
- `visibleOnly` – Position 13: 1/true – positive Prüfung erforderlich IsVisible; 0/false – nicht verwenden. Der Standardwert ist false. Der Befehl funktioniert weiterhin nur mit Objekten, die dem Client bekannt sind.
- `nameMask` – Position 14: Textteil des Namens, Groß- und Kleinschreibung wird nicht beachtet. Die Zeichenfolge „orc|troll“ ermöglicht eine der beiden Übereinstimmungen; Trennzeichen können auch Kommas und Semikolons sein. Eine leere Zeichenfolge, „any“ oder „-1“, entfernt den Filter. Dies ist eine Teilzeichenfolgensuche, kein regulärer Ausdruck oder eine Maske mit *. Fehlt das Argument, ist der Filter deaktiviert.

<a name="uo-findtype-rückgabewert"></a>
### Rückgabewert

string: Zum Beispiel „0x40001234“. Wenn nichts gefunden wird - „“. Überprüfen Sie das Ergebnis, indem Sie es mit einer leeren Zeichenfolge vergleichen. Verwechseln Sie es nicht mit der Anzahl der gefundenen Objekte oder der Anzahl der Schritte zu ihnen.

<a name="uo-findtype-verhalten"></a>
### Verhalten

- Es gibt Formen mit den Argumenten 1–14, aber dies ist keine lange Signatur mit willkürlich weggelassenen Parametern. Wählen Sie die genaue Syntaxzeile aus. Argumente werden positionell übergeben.
- Die Formulare 1–5 verwenden die normale Suche und aktualisieren FindItem/FindCount/ die Ergebnisliste. Verwenden Sie für die Formen 6–14 die zurückgegebene Zeichenfolge direkt: Die Zeichenfilterung erfolgt auf separate Weise und verspricht nicht, diese gemeinsamen Werte zu aktualisieren.
- Bei Kurzformen erfolgt die Suche standardmäßig in der Welt, beliebiger Farbe, Abstand FindDistance, ohne Rekursion. Die Zeichenfolge „my“ ist eine spezielle Kurzform für einen Rucksack mit Untercontainern.
- Das Formular mit sechs Argumenten sucht zunächst nach einem passenden Zeichen; In Ermangelung eines Bekanntheitsfilters und eines geeigneten Charakters ist die Suche nach Objekten möglich. Die Formen 7–14 kombinieren aufgelöste Kandidaten und wenden zusätzliche Filter an.
- Besonders wichtig ist die Änderung der Anzahl der Argumente von fünf auf sechs: Rekursiv wird durch Notorietät ersetzt und am nächsten wird das sechste Argument. Der Wert 1 an Position 5 bedeutet dann unschuldige, nicht rekursive Durchquerung.

<a name="uo-findtype-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-findtype-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.FindType(0x0EED, -1, "backpack");
UO.Print("FindType: " + Convert.ToString(result));
```

<a name="uo-findtype-1-finden-sie-gold-in-der-obersten-ebene-des-rucksacks-und-verarbeiten-sie-das-fehlende-ergebnis--direktes-skript"></a>
#### 1. Finden Sie Gold in der obersten Ebene des Rucksacks und verarbeiten Sie das fehlende Ergebnis – direktes Skript

**Parameter und Ablauf:**

- 1: type=0x0EED – auf der Suche nach Gold.
- 2: Farbe=-1 – jedes hue.
- 3: container="backpack" – nur der direkte Inhalt Ihres Rucksacks.
- Gold erhält die Zeichenfolge serial. Der Gold=""-Check trennt den fehlenden Artikel vom gefundenen Artikel. Info(Gold) zeigt Informationen an; Das Gold bewegt sich nicht.

```csharp
var gold = UO.FindType(0x0EED, -1, "backpack");
if (Truth(gold == ""))
{
    UO.Print("Gold was not found in the loaded backpack");
}
else
{
    UO.Print("Gold serial: " + gold);
    UO.Info(gold);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findtype-2-rekursive-suche-nach-einem-artikel-in-beladenen-rucksacktaschen--skriptfunktion"></a>
#### 2. Rekursive Suche nach einem Artikel in beladenen Rucksacktaschen – Skriptfunktion

**Parameter und Ablauf:**

- 1: wantedType enthält graphic 0x0EED.
- 2: -1 entfernt den Farbfilter.
- 3: „backpack“ wählt den Root-Container aus.
- 4: -1 verwendet den aktuellen FindDistance.
- 5: rekursiv=1 ermöglicht das Durchqueren von Untercontainern; Dies ist eine Form mit fünf Argumenten. Der Inhalt einer geschlossenen Tasche, die der Server noch nicht gesendet hat, wird auf diese Weise nicht geladen.
- AddObject speichert das gefundene serial erst nach Überprüfung des Ergebnisses unter dem Namenfound_gold.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var wantedType = 0x0EED;
    var recursive = 1;
    var found = UO.FindType(wantedType, -1, "backpack", -1, recursive);
    if (Truth(found != ""))
    {
        UO.AddObject("found_gold", found);
        UO.Print("Saved object: " + found);
    }
    else
    {
        UO.Print("No matching item in loaded containers");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findtype-3-finden-sie-den-nächstgelegenen-charakter-mit-einem-von-zwei-rufen--szenarioklasse"></a>
#### 3. Finden Sie den nächstgelegenen Charakter mit einem von zwei Rufen – Szenarioklasse

**Parameter und Ablauf:**

- 1: body=-1 erlaubt jedes body.
- 2: color=-1 erlaubt jede Farbe.
- 3: „ground“ bedeutet geladene Weltobjekte.
- 4: radius=10 begrenzt den Abstand auf zehn Zellen.
- 5: Ruf="3|6" – angreifbar oder Mörder. Es ist bekannt, nicht rekursiv.
- 6: nächstgelegene=1 fordert Sie auf, das nächstgelegene auszuwählen. Der Reputationsfilter schließt Elemente aus. Das Beispiel zeigt nur Informationen an und greift das Ziel nicht an.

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
        var body = -1;
        var radius = 10;
        var reputation = "3|6";
        var nearest = 1;
        var found = UO.FindType(body, -1, "ground", radius, reputation, nearest);
        if (Truth(found != ""))
        {
            UO.Print("Matching mobile: " + found);
            UO.Info(found);
        }
        else
        {
            UO.Print("No matching mobile within the radius");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-findtype-4-alle-vierzehn-parameter-ein-live-sichtbarer-mob-mit-passendem-namen--direktes-skript"></a>
#### 4. Alle vierzehn Parameter: ein live sichtbarer Mob mit passendem Namen – direktes Skript

**Parameter und Ablauf:**

- 1 body=-1 und 2 hue=-1 schränken Typ und Farbe nicht ein.
- 3 Scope="ground" – Suche in der Welt; 4 Radius=5 – nicht weiter als fünf Zellen.
- 5 Ruf=-1 erlaubt jede Berühmtheit; 6 near=1 wählt den nächstgelegenen aus.
- 7 maxZ=16 ermöglicht absolute Höhenunterschiede von bis zu 16 Einheiten.
- 8 mobileOnly=1 schließt Elemente aus; 9 itemOnly=0 verbietet keine Mobs.
- 10 includeIgnored=0 behält die Wirkung von IgnoreList.
- 11 includeSelf=0 schließt deinen Charakter aus.
- 12 aliveOnly=1 und 13 visibleOnly=1 lassen sichtbare Kandidaten am Leben.
- 14 name="orc|troll" erfordert die Teilzeichenfolge orc oder troll in einem Namen, der dem Client bereits bekannt ist. Alle Filter müssen gleichzeitig ausgeführt werden.

```csharp
var body = -1;
var hue = -1;
var scope = "ground";
var radius = 5;
var reputation = -1;
var nearest = 1;
var maxZ = 16;
var mobileOnly = 1;
var itemOnly = 0;
var includeIgnored = 0;
var includeSelf = 0;
var aliveOnly = 1;
var visibleOnly = 1;
var names = "orc|troll";
var found = UO.FindType(body, hue, scope, radius, reputation, nearest, maxZ, mobileOnly, itemOnly, includeIgnored, includeSelf, aliveOnly, visibleOnly, names);
if (Truth(found == ""))
{
    UO.Print("No loaded mobile satisfies every filter");
}
else
{
    UO.Print("Selected serial: " + found);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findtype-5-kurzform-der-rucksacksuche--skriptfunktion"></a>
#### 5. Kurzform der Rucksacksuche – Skriptfunktion

**Parameter und Ablauf:**

- 1 wantedType=0x0EED ist Gold.
- 2 „my“ ist eine spezielle Zeichenfolge mit zwei Argumenten: Wählt einen Rucksack aus, enthält Rekursion und eine beliebige Farbe. Hier ist das zweite Argument nicht hue.
- Für die oberste Ebene übergeben Sie statt „my“ „backpack“; für die Welt - „ground“. Die Zahl an zweiter Stelle hingegen ist ein Farbfilter.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var wantedType = 0x0EED;
    var found = UO.FindType(wantedType, "my");
    if (Truth(found != ""))
    {
        UO.Print("Found in backpack or a loaded subcontainer: " + found);
    }
    else
    {
        UO.Print("Nothing found");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-findtype-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-findtype-uofindtypetype--uofindtypeany"></a>
#### `UO.FindType(type)` — `UO.FindType(Any)`

**Parameter:** `type` (Any)

**Ergebnis:** `string` / `String`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](DE-Runtime-Helpers-0#helper-0bcf4904598b7439).
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](DE-Runtime-Helpers-8#helper-8df9db3f1df05390): `FindType(ResolveType(type))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string FindType(InjectionValue type)

            => FindType(ResolveType(type));
```

<a name="uo-findtype-uofindtypetype-color--uofindtypeanyany"></a>
#### `UO.FindType(type, color)` — `UO.FindType(Any,Any)`

**Parameter:** `type` (Any), `color` (Any)

**Ergebnis:** `string` / `String`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](DE-Runtime-Helpers-7#helper-7de8216d2a645787).
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](DE-Runtime-Helpers-4#helper-4c39f6d71e8788ef): `FindType(ResolveType(type), -1, ConvertContainer(color), -1, color.String.Equals("my", StringComparison.OrdinalIgnoreCase))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.InjectionApiUO.ConvertContainer`](DE-Runtime-Helpers-E#helper-e8f71ea40db7e56e): `ConvertContainer(color)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string FindType(InjectionValue type, InjectionValue color)

        {

            if (color.Kind == InjectionValueKind.String

                && (color.String.Equals("ground", StringComparison.OrdinalIgnoreCase)

                    || color.String.Equals("backpack", StringComparison.OrdinalIgnoreCase)

                    || color.String.Equals("my", StringComparison.OrdinalIgnoreCase)))

            {

                return FindType(ResolveType(type), -1, ConvertContainer(color), -1, color.String.Equals("my", StringComparison.OrdinalIgnoreCase));

            }



            return FindType(ResolveType(type), NumberConversions.ToInt(color), -1, -1, false);

        }
```

<a name="uo-findtype-uofindtypetype-color-container--uofindtypeanyanyany"></a>
#### `UO.FindType(type, color, container)` — `UO.FindType(Any,Any,Any)`

**Parameter:** `type` (Any), `color` (Any), `container` (Any)

**Ergebnis:** `string` / `String`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](DE-Runtime-Helpers-8#helper-8060738c230a8785).
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](DE-Runtime-Helpers-2#helper-2ab81841a345092b): `FindType(type, color, container, new InjectionValue(-1))`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string FindType(InjectionValue type, InjectionValue color, InjectionValue container)

            => FindType(type, color, container, new InjectionValue(-1));
```

<a name="uo-findtype-uofindtypetype-color-container-range--uofindtypeanyanyanyany"></a>
#### `UO.FindType(type, color, container, range)` — `UO.FindType(Any,Any,Any,Any)`

**Parameter:** `type` (Any), `color` (Any), `container` (Any), `range` (Any)

**Ergebnis:** `string` / `String`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](DE-Runtime-Helpers-2#helper-2ab81841a345092b).
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](DE-Runtime-Helpers-4#helper-4c39f6d71e8788ef): `FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionApiUO.ConvertContainer`](DE-Runtime-Helpers-E#helper-e8f71ea40db7e56e): `ConvertContainer(container)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range)

        {

            if (container.Kind == InjectionValueKind.String && container.String.Equals("my", StringComparison.OrdinalIgnoreCase))

                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), true);

            else

                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), false);

        }
```

<a name="uo-findtype-uofindtypetype-color-container-distance-recursive--uofindtypeanyanyanyanyany"></a>
#### `UO.FindType(type, color, container, distance, recursive)` — `UO.FindType(Any,Any,Any,Any,Any)`

**Parameter:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `recursive` (Any)

**Ergebnis:** `string` / `String`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindType]`](DE-Runtime-Helpers-B#helper-b1b92b1fab6922d0).
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](DE-Runtime-Helpers-5#helper-5bf18893f49e3e3e): `FindType(values[0], values[1], values[2], values[3], values[4])`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values =>

                new InjectionValue(FindType(values[0], values[1], values[2], values[3], values[4]))
```

<a name="uo-findtype-uofindtypetype-color-container-distance-notoriety-nearest--uofindtypeanyanyanyanyanyany"></a>
#### `UO.FindType(type, color, container, distance, notoriety, nearest)` — `UO.FindType(Any,Any,Any,Any,Any,Any)`

**Parameter:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any)

**Ergebnis:** `string` / `String`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindType]`](DE-Runtime-Helpers-7#helper-79ad20afd9049d96).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindType`](DE-Runtime-Helpers-D#helper-d2dcfa8f8037ede2): `CompactFindType(values[0], values[1], values[2], values[3], values[4], values[5])`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values =>

                CompactFindType(values[0], values[1], values[2], values[3], values[4], values[5])
```

<a name="uo-findtype-uofindtypetype-color-container-distance-notoriety-nearest-maxz--uofindtypeanyanyanyanyanyanyany"></a>
#### `UO.FindType(type, color, container, distance, notoriety, nearest, maxZ)` — `UO.FindType(Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any), `maxZ` (Any)

**Ergebnis:** `string` / `String`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindType]`](DE-Runtime-Helpers-4#helper-4bfb8e5a4900a6cd).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindTypeExtended`](DE-Runtime-Helpers-0#helper-0b7f8cba9a736891): `CompactFindTypeExtended(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => CompactFindTypeExtended(values)
```

<a name="uo-findtype-uofindtypetype-color-container-distance-notoriety-nearest-maxz-mobileonly--uofindtypeanyanyanyanyanyanyanyany"></a>
#### `UO.FindType(type, color, container, distance, notoriety, nearest, maxZ, mobileOnly)` — `UO.FindType(Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any), `maxZ` (Any), `mobileOnly` (Any)

**Ergebnis:** `string` / `String`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindType]`](DE-Runtime-Helpers-4#helper-4bfb8e5a4900a6cd).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindTypeExtended`](DE-Runtime-Helpers-0#helper-0b7f8cba9a736891): `CompactFindTypeExtended(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => CompactFindTypeExtended(values)
```

<a name="uo-findtype-uofindtypetype-color-container-distance-notoriety-nearest-maxz-mobileonly-itemonly--uofindtypeanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindType(type, color, container, distance, notoriety, nearest, maxZ, mobileOnly, itemOnly)` — `UO.FindType(Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any), `maxZ` (Any), `mobileOnly` (Any), `itemOnly` (Any)

**Ergebnis:** `string` / `String`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindType]`](DE-Runtime-Helpers-4#helper-4bfb8e5a4900a6cd).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindTypeExtended`](DE-Runtime-Helpers-0#helper-0b7f8cba9a736891): `CompactFindTypeExtended(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => CompactFindTypeExtended(values)
```

<a name="uo-findtype-uofindtypetype-color-container-distance-notoriety-nearest-maxz-mobileonly-itemonly-includeignored--uofindtypeanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindType(type, color, container, distance, notoriety, nearest, maxZ, mobileOnly, itemOnly, includeIgnored)` — `UO.FindType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any), `maxZ` (Any), `mobileOnly` (Any), `itemOnly` (Any), `includeIgnored` (Any)

**Ergebnis:** `string` / `String`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindType]`](DE-Runtime-Helpers-4#helper-4bfb8e5a4900a6cd).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindTypeExtended`](DE-Runtime-Helpers-0#helper-0b7f8cba9a736891): `CompactFindTypeExtended(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => CompactFindTypeExtended(values)
```

<a name="uo-findtype-uofindtypetype-color-container-distance-notoriety-nearest-maxz-mobileonly-itemonly-includeignored-includeself--uofindtypeanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindType(type, color, container, distance, notoriety, nearest, maxZ, mobileOnly, itemOnly, includeIgnored, includeSelf)` — `UO.FindType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any), `maxZ` (Any), `mobileOnly` (Any), `itemOnly` (Any), `includeIgnored` (Any), `includeSelf` (Any)

**Ergebnis:** `string` / `String`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindType]`](DE-Runtime-Helpers-4#helper-4bfb8e5a4900a6cd).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindTypeExtended`](DE-Runtime-Helpers-0#helper-0b7f8cba9a736891): `CompactFindTypeExtended(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => CompactFindTypeExtended(values)
```

<a name="uo-findtype-uofindtypetype-color-container-distance-notoriety-nearest-maxz-mobileonly-itemonly-includeignored-includeself-aliveonly--uofindtypeanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindType(type, color, container, distance, notoriety, nearest, maxZ, mobileOnly, itemOnly, includeIgnored, includeSelf, aliveOnly)` — `UO.FindType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any), `maxZ` (Any), `mobileOnly` (Any), `itemOnly` (Any), `includeIgnored` (Any), `includeSelf` (Any), `aliveOnly` (Any)

**Ergebnis:** `string` / `String`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindType]`](DE-Runtime-Helpers-4#helper-4bfb8e5a4900a6cd).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindTypeExtended`](DE-Runtime-Helpers-0#helper-0b7f8cba9a736891): `CompactFindTypeExtended(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => CompactFindTypeExtended(values)
```

<a name="uo-findtype-uofindtypetype-color-container-distance-notoriety-nearest-maxz-mobileonly-itemonly-includeignored-includeself-aliveonly-visibleonly--uofindtypeanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindType(type, color, container, distance, notoriety, nearest, maxZ, mobileOnly, itemOnly, includeIgnored, includeSelf, aliveOnly, visibleOnly)` — `UO.FindType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any), `maxZ` (Any), `mobileOnly` (Any), `itemOnly` (Any), `includeIgnored` (Any), `includeSelf` (Any), `aliveOnly` (Any), `visibleOnly` (Any)

**Ergebnis:** `string` / `String`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindType]`](DE-Runtime-Helpers-4#helper-4bfb8e5a4900a6cd).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindTypeExtended`](DE-Runtime-Helpers-0#helper-0b7f8cba9a736891): `CompactFindTypeExtended(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => CompactFindTypeExtended(values)
```

<a name="uo-findtype-uofindtypetype-color-container-distance-notoriety-nearest-maxz-mobileonly-itemonly-includeignored-includeself-aliveonly-visibleonly-namemask--uofindtypeanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindType(type, color, container, distance, notoriety, nearest, maxZ, mobileOnly, itemOnly, includeIgnored, includeSelf, aliveOnly, visibleOnly, nameMask)` — `UO.FindType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any), `maxZ` (Any), `mobileOnly` (Any), `itemOnly` (Any), `includeIgnored` (Any), `includeSelf` (Any), `aliveOnly` (Any), `visibleOnly` (Any), `nameMask` (Any)

**Ergebnis:** `string` / `String`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindType]`](DE-Runtime-Helpers-4#helper-4bfb8e5a4900a6cd).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindTypeExtended`](DE-Runtime-Helpers-0#helper-0b7f8cba9a736891): `CompactFindTypeExtended(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => CompactFindTypeExtended(values)
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-findtypeex"></a>
## UO.FindTypeEx

[Українська](UO-Topic-search-Part-2#uo-findtypeex) · [Русский](RU-UO-Topic-search-Part-2#uo-findtypeex) · [English](EN-UO-Topic-search-Part-2#uo-findtypeex) · [Deutsch](DE-UO-Topic-search-Part-2#uo-findtypeex) · [Français](FR-UO-Topic-search-Part-2#uo-findtypeex) · [Italiano](IT-UO-Topic-search-Part-2#uo-findtypeex) · [Español](ES-UO-Topic-search-Part-2#uo-findtypeex) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uo-findtypeex) · [日本語](JA-UO-Topic-search-Part-2#uo-findtypeex) · [한국어](KO-UO-Topic-search-Part-2#uo-findtypeex)

<a name="uo-findtypeex-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.FindTypeEx(object? objType, object? color, object? container, object? inSub);
```

Sucht nach einer Grafik und Farbe in einem Behälter oder auf dem Boden und gibt eine gefundene Grafik zurück ID.

<a name="uo-findtypeex-parameter"></a>
### Parameter

- `objType` – Grafik/body, nicht serial Element. 0..65534 – spezifische Grafiken; -1 oder 0xFFFF – beliebig. Andere negative int in diesem Client entfernen ebenfalls den Filter.
- `color` – Farbton, nicht die Anzahl der Elemente. 0 – unbemaltes Objekt; -1 oder 0xFFFF – jedes hue. Andere negative int entfernen Sie auch den Farbfilter.
- `container` - Masse: UO.Ground(), 0, -1, 0xFFFFFFFF oder String ground. Rucksack: Zeichenfolge backpack oder serial. Dezimal/Hex serial und Name AddObject werden akzeptiert. my wählt das gesamte Inventar seines Charakters aus, einschließlich der Ausrüstung und der dazugehörigen Taschen. Ein unbekannter Name verursacht einen Skriptfehler. Überprüfen Sie das resultierende serial: Das explizite 0 wählt den Boden aus. Die Namen ground/backpack sind klarer als die numerischen Bezeichnungen, die sich je nach Befehlsfamilie unterscheiden.
- `inSub` – Obligatorisch true/false (1/0). false – direkter Inhalt eines bestimmten Behälters; true – auch verschachtelte Säcke geladen. Für die Erde ändert die Rekursion nichts. my wählt bereits die gesamte Ausrüstung des Charakters aus.

<a name="uo-findtypeex-rückgabewert"></a>
### Rückgabewert

int: serial erste Übereinstimmung in der lokalen Durchlaufreihenfolge; 0, wenn es keine Übereinstimmungen gibt. Nicht graphic, count, array oder bool. Überprüfen Sie das Ergebnis != 0, nicht das Ergebnis == true oder das Ergebnis == 1. Ein Stapel wird als ein Objekt betrachtet; Mobil – ein Objekt und eine Einheit. Die Reihenfolge bedeutet keine Nähe und kann zwischen den Suchvorgängen nicht garantiert werden.

<a name="uo-findtypeex-verhalten"></a>
### Verhalten

- Alle vier Positionsargumente werden benötigt. Es gibt keine optionalen Argumente.
- Earth verwendet die FindDistance und FindVertical dieses Skripts, schließt self aus und schließt das entsprechende Item und Mobile ein. Bei der Suche innerhalb eines bestimmten Containers gelten diese Entfernungs-/Höhenbeschränkungen nicht. In beiden Fällen sind Ignore und zerstörte Objekte ausgeschlossen.
- Vor dem Bypass werden FindItem, FindCount, FindFullQuantity und GetFoundItems gelöscht. Sie beziehen sich dann auf diese Suche; Eine leere Suche hinterlässt Nullen und ein leeres Array. FindFullQuantity fasst die maximale Anzahl (1, Menge) der Artikel und 1 für Mobilgeräte zusammen. FindQuantity liest die aktuelle Menge FindItem. Speichern Sie GetFoundItems, wenn nach einer erneuten Suche die vorherige Liste noch benötigt wird.
- Die Brücke überquert geladene Gegenstände einmal und ist dann mobil, wenn Land ausgewählt ist. Art, Farbe und mindestens ein Behälter müssen übereinstimmen. Ein Objekt wird einmal gezählt, auch wenn es mehrere Bedingungen erfüllt. Es gibt keine wiederholte vollständige Durchquerung der Welt für jede Kombination.
- Es werden nur die vom Client empfangenen Daten gelesen. Container werden nicht geöffnet, Kartenzellen werden nicht geladen, es findet keine Übertragung statt. Ein leeres Ergebnis beweist nicht, dass die Truhe auf dem Server leer ist. Wenn ein aktiver Link benötigt wird, aktivieren Sie Connected: Die Suche selbst liest den lokalen Status.
- Die erste lokale Übereinstimmung wird hier gespeichert; Ein unbekannter Name schaltet die Suche nicht auf den Rucksack um. Ground akzeptiert auch 0; Ihr FindDistance Standard 18, maximal 255. Dies sind die Merkmale dieses Kunden.

<a name="uo-findtypeex-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-findtypeex-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.FindTypeEx(0x0EED, -1, "backpack", false);
UO.Print("FindTypeEx: " + Convert.ToString(result));
```

<a name="uo-findtypeex-1-direkter-rucksackinhalt--direktes-drehbuch"></a>
#### 1. Direkter Rucksackinhalt – direktes Drehbuch

**Parameter und Ablauf:**

- 0x0EED – Gold, -1 – beliebig hue; backpack/false schließt verschachtelte Beutel aus. Die drei Zeilen geben das erste ID in Hex ohne 0x, die Anzahl der Objekte und die Summe der Einsen aus. Zwei Stapel von 20 und 50: Objekte 2, Einheiten 70.

```csharp
var item = UO.FindTypeEx(0x0EED, -1, "backpack", false);
UO.Print(Hex(item));
UO.Print(Convert.ToString(UO.FindCount()));
UO.Print(Convert.ToString(UO.FindFullQuantity()));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-findtypeex-2-vollzeit-bodensuchfunktion--skriptfunktion"></a>
#### 2. Vollzeit-Bodensuchfunktion – Skriptfunktion

**Parameter und Ablauf:**

- Radius=5 und Höhe=10 arbeiten innerhalb von FindGoldNearSelf. Stellt schließlich beide Grenzwerte wieder her, auch bei Rückgabe oder Fehler. Die Funktion gibt serial Gold oder 0 zurück; Hauptprüfungen != 0 vor der Ausgabe.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var item = FindGoldNearSelf(5, 10);
    if (Truth(item != 0))
    {
        UO.Print(Hex(item));
    }
    else
    {
        UO.Print("Empty");
    }

    return null;
}

dynamic FindGoldNearSelf(dynamic radius, dynamic height)
{
    var oldDistance = UO.FindDistance();
    var oldVertical = UO.FindVertical();
    try
    {
        UO.FindDistance(radius);
        UO.FindVertical(height);
        return UO.FindTypeEx(0x0EED, -1, UO.Ground(), false);
    }
    finally
    {
        UO.FindDistance(oldDistance);
        UO.FindVertical(oldVertical);
    }
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findtypeex-3-containername-und-verschachtelte-beutel--skriptklasse"></a>
#### 3. Containername und verschachtelte Beutel – Skriptklasse

**Parameter und Ablauf:**

- GetSerial ermöglicht backpack; Die Prüfung auf Null verhindert eine zufällige Bodenauswahl. AddObject speichert ID als search_bag. true umfasst verschachtelte Beutel. GetFoundItems speichert ein separates Array; IsObjectExists prüft alle ID erneut.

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
        var bag = UO.GetSerial("backpack");
        if (Truth(bag != "0x00000000"))
        {
            UO.AddObject("search_bag", bag);
            UO.FindTypeEx(0x0EED, -1, "search_bag", true);
            var items = UO.GetFoundItems();
            foreach (var item in items)
            {
                if (Truth(UO.IsObjectExists(item)))
                {
                    UO.Print(Hex(item));
                }
            }
        }

        return null;
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-findtypeex-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-findtypeex-uofindtypeexobjtype-color-container-insub--uofindtypeexanyanyanyany"></a>
#### `UO.FindTypeEx(objType, color, container, inSub)` — `UO.FindTypeEx(Any,Any,Any,Any)`

**Parameter:** `objType` (Any), `color` (Any), `container` (Any), `inSub` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-6#helper-69f8cd050831ea82).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](DE-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(ResolveType(arguments[0]), Arg(1), StealthContainer(2), -1, Arg(3) != 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::StealthContainer`](DE-Runtime-Helpers-0#helper-09b9a361f969b594): `StealthContainer(2)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "findtypeex": return new InjectionValue(bridge.FindType(ResolveType(arguments[0]), Arg(1), StealthContainer(2), -1, Arg(3) != 0));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-findtypesarrayex"></a>
## UO.FindTypesArrayEx

[Українська](UO-Topic-search-Part-2#uo-findtypesarrayex) · [Русский](RU-UO-Topic-search-Part-2#uo-findtypesarrayex) · [English](EN-UO-Topic-search-Part-2#uo-findtypesarrayex) · [Deutsch](DE-UO-Topic-search-Part-2#uo-findtypesarrayex) · [Français](FR-UO-Topic-search-Part-2#uo-findtypesarrayex) · [Italiano](IT-UO-Topic-search-Part-2#uo-findtypesarrayex) · [Español](ES-UO-Topic-search-Part-2#uo-findtypesarrayex) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uo-findtypesarrayex) · [日本語](JA-UO-Topic-search-Part-2#uo-findtypesarrayex) · [한국어](KO-UO-Topic-search-Part-2#uo-findtypesarrayex)

<a name="uo-findtypesarrayex-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.FindTypesArrayEx(object? objTypes, object? colors, object? containers, object? inSub);
```

In einem Durchlauf wird nach verschiedenen Grafiken, Farben und Containern gesucht und das gefundene ID zurückgegeben. Die vollständige Liste wird über GetFoundItems gelesen.

<a name="uo-findtypesarrayex-parameter"></a>
### Parameter

- `objTypes` – Grafik/body, nicht serial Element. 0..65534 – spezifische Grafiken; -1 oder 0xFFFF – beliebig. Andere negative int in diesem Client entfernen ebenfalls den Filter.
- `colors` – Farbton, nicht die Anzahl der Elemente. 0 – unbemaltes Objekt; -1 oder 0xFFFF – jedes hue. Andere negative int entfernen Sie auch den Farbfilter.
- `containers` - Masse: UO.Ground(), 0, -1, 0xFFFFFFFF oder String ground. Rucksack: Zeichenfolge backpack oder serial. Dezimal/Hex serial und Name AddObject werden akzeptiert. my wählt das gesamte Inventar seines Charakters aus, einschließlich der Ausrüstung und der dazugehörigen Taschen. Ein unbekannter Name verursacht einen Skriptfehler. Überprüfen Sie das resultierende serial: Das explizite 0 wählt den Boden aus. Die Namen ground/backpack sind klarer als die numerischen Bezeichnungen, die sich je nach Befehlsfamilie unterscheiden.
- `inSub` – Obligatorisch true/false (1/0). false – direkter Inhalt eines bestimmten Behälters; true – auch verschachtelte Säcke geladen. Für die Erde ändert die Rekursion nichts. my wählt bereits die gesamte Ausrüstung des Charakters aus.

<a name="uo-findtypesarrayex-rückgabewert"></a>
### Rückgabewert

int: serial erste Übereinstimmung in der lokalen Durchlaufreihenfolge; 0, wenn es keine Übereinstimmungen gibt. Nicht graphic, count, array oder bool. Überprüfen Sie das Ergebnis != 0, nicht das Ergebnis == true oder das Ergebnis == 1. Ein Stapel wird als ein Objekt betrachtet; Mobil – ein Objekt und eine Einheit. Die Reihenfolge bedeutet keine Nähe und kann zwischen den Suchvorgängen nicht garantiert werden.

<a name="uo-findtypesarrayex-verhalten"></a>
### Verhalten

- Array wird übergeben; Ein einzelner Wert wird auch als Array aus einem Element behandelt. Durch die Deklaration der Variablenwerte[1] werden die Indizes 0 und 1 erstellt: jeweils ausgefüllt. Typen und Farben sind unabhängige Optionen, keine Paare nach Index. Eine „beliebige“ Maske an einer beliebigen Position oder ein leeres Array von Typen/Farben entfernt diesen Filter. Eine leere Reihe von Behältern wählt das Inventar des Charakters aus. Wiederholungen und Überschneidungen von Containern duplizieren ID nicht.
- Alle vier Positionsargumente werden benötigt. Es gibt keine optionalen Argumente.
- Earth verwendet die FindDistance und FindVertical dieses Skripts, schließt self aus und schließt das entsprechende Item und Mobile ein. Bei der Suche innerhalb eines bestimmten Containers gelten diese Entfernungs-/Höhenbeschränkungen nicht. In beiden Fällen sind Ignore und zerstörte Objekte ausgeschlossen.
- Vor dem Bypass werden FindItem, FindCount, FindFullQuantity und GetFoundItems gelöscht. Sie beziehen sich dann auf diese Suche; Eine leere Suche hinterlässt Nullen und ein leeres Array. FindFullQuantity fasst die maximale Anzahl (1, Menge) der Artikel und 1 für Mobilgeräte zusammen. FindQuantity liest die aktuelle Menge FindItem. Speichern Sie GetFoundItems, wenn nach einer erneuten Suche die vorherige Liste noch benötigt wird.
- Die Brücke überquert geladene Gegenstände einmal und ist dann mobil, wenn Land ausgewählt ist. Art, Farbe und mindestens ein Behälter müssen übereinstimmen. Ein Objekt wird einmal gezählt, auch wenn es mehrere Bedingungen erfüllt. Es gibt keine wiederholte vollständige Durchquerung der Welt für jede Kombination.
- Es werden nur die vom Client empfangenen Daten gelesen. Container werden nicht geöffnet, Kartenzellen werden nicht geladen, es findet keine Übertragung statt. Ein leeres Ergebnis beweist nicht, dass die Truhe auf dem Server leer ist. Wenn ein aktiver Link benötigt wird, aktivieren Sie Connected: Die Suche selbst liest den lokalen Status.
- Die erste lokale Übereinstimmung wird hier gespeichert; Ein unbekannter Name schaltet die Suche nicht auf den Rucksack um. Ground akzeptiert auch 0; Ihr FindDistance Standard 18, maximal 255. Dies sind die Merkmale dieses Kunden.

<a name="uo-findtypesarrayex-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-findtypesarrayex-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.FindTypesArrayEx(new[] { 0x0EED }, new[] { -1 }, new[] { "backpack" }, false);
UO.Print("FindTypesArrayEx: " + Convert.ToString(result));
```

<a name="uo-findtypesarrayex-1-zwei-graphen-am-boden--direktes-drehbuch"></a>
#### 1. Zwei Graphen am Boden – direktes Drehbuch

**Parameter und Ablauf:**

- Typen enthalten Gold 0x0EED und schwarze Perle 0x0F7A; eine Farbe=-1 – beliebig hue, eine Ground – Erde. false ändert nichts auf der Erde. Es gelten die aktuellen Suchbeschränkungen. ID, die Anzahl der Objekte und die Summe der Einheiten werden ausgegeben.

```csharp
dynamic[] types = new dynamic[checked((int)(1) + 1)];
types[0] = 0x0EED;
types[1] = 0x0F7A;
dynamic[] colors = new dynamic[checked((int)(0) + 1)];
colors[0] = -1;
dynamic[] containers = new dynamic[checked((int)(0) + 1)];
containers[0] = UO.Ground();
var first = UO.FindTypesArrayEx(types, colors, containers, false);
UO.Print(Hex(first));
UO.Print(Convert.ToString(UO.FindCount()));
UO.Print(Convert.ToString(UO.FindFullQuantity()));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-findtypesarrayex-2-gold-im-rucksack-und-am-boden--skriptfunktion"></a>
#### 2. Gold im Rucksack und am Boden – Skriptfunktion

**Parameter und Ablauf:**

- Typen - nur Gold; Farben - beliebig hue. Container – backpack und Land; true umfasst verschachtelte Beutel. Es werden Objekte/Stapel und Einheiten aus beiden Bereichen ausgegeben, wobei jedes Objekt einmal gezählt wird.

```csharp
return  RunScenario();
 object? RunScenario()
{
    dynamic[] types = new dynamic[checked((int)(0) + 1)];
    types[0] = 0x0EED;
    dynamic[] colors = new dynamic[checked((int)(0) + 1)];
    colors[0] = -1;
    dynamic[] containers = new dynamic[checked((int)(1) + 1)];
    containers[0] = "backpack";
    containers[1] = UO.Ground();
    UO.FindTypesArrayEx(types, colors, containers, true);
    UO.Print(Convert.ToString(UO.FindCount()));
    UO.Print(Convert.ToString(UO.FindFullQuantity()));
    return null;
}
```

<a name="uo-findtypesarrayex-3-vollständige-funktion-mit-ergebnisliste--skriptklasse"></a>
#### 3. Vollständige Funktion mit Ergebnisliste – Skriptklasse

**Parameter und Ablauf:**

- SearchTypesIn(Container,firstType,secondType) gibt ein Array<int> zurück, während der integrierte Befehl ein einzelnes int ID zurückgibt. Die vollständige Funktion oben füllt die Arrays, sucht rekursiv und kopiert sofort GetFoundItems. Main prüft jedes gespeicherte ID und gibt es aus.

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
        var items = SearchTypesIn("backpack", 0x0EED, 0x0F7A);
        foreach (var item in items)
        {
            if (Truth(UO.IsObjectExists(item)))
            {
                UO.Print(Hex(item));
            }
        }

        return null;
    }

    dynamic SearchTypesIn(dynamic container, dynamic firstType, dynamic secondType)
    {
        dynamic[] types = new dynamic[checked((int)(1) + 1)];
        types[0] = firstType;
        types[1] = secondType;
        dynamic[] colors = new dynamic[checked((int)(0) + 1)];
        colors[0] = -1;
        dynamic[] containers = new dynamic[checked((int)(0) + 1)];
        containers[0] = container;
        UO.FindTypesArrayEx(types, colors, containers, true);
        return UO.GetFoundItems();
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-findtypesarrayex-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-findtypesarrayex-uofindtypesarrayexobjtypes-colors-containers-insub--uofindtypesarrayexanyanyanyany"></a>
#### `UO.FindTypesArrayEx(objTypes, colors, containers, inSub)` — `UO.FindTypesArrayEx(Any,Any,Any,Any)`

**Parameter:** `objTypes` (Any), `colors` (Any), `containers` (Any), `inSub` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-5#helper-5cc810478c26d940).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindTypes`](DE-Runtime-Helpers-3#helper-3e7af55ca025133f): `bridge.FindTypes(arguments[0].Kind == InjectionValueKind.Array ? arguments[0].Array.Select(ResolveType).ToArray() : new[] { ResolveType(arguments[0]) }, ArrayArg(1), searchContainers.Select(ConvertClientSearchContainer).ToArray(), Arg(3) != 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::ArrayArg`](DE-Runtime-Helpers-E#helper-e16b7932322fcc42): `ArrayArg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(3)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "findtypesarrayex":

                    InjectionValue[] searchContainers = arguments[2].Kind == InjectionValueKind.Array

                        ? arguments[2].Array : new[] { arguments[2] };

                    return new InjectionValue(bridge.FindTypes(arguments[0].Kind == InjectionValueKind.Array

                        ? arguments[0].Array.Select(ResolveType).ToArray() : new[] { ResolveType(arguments[0]) }, ArrayArg(1),

                        searchContainers.Select(ConvertClientSearchContainer).ToArray(), Arg(3) != 0));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-findvertical"></a>
## UO.FindVertical

[Українська](UO-Topic-search-Part-2#uo-findvertical) · [Русский](RU-UO-Topic-search-Part-2#uo-findvertical) · [English](EN-UO-Topic-search-Part-2#uo-findvertical) · [Deutsch](DE-UO-Topic-search-Part-2#uo-findvertical) · [Français](FR-UO-Topic-search-Part-2#uo-findvertical) · [Italiano](IT-UO-Topic-search-Part-2#uo-findvertical) · [Español](ES-UO-Topic-search-Part-2#uo-findvertical) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uo-findvertical) · [日本語](JA-UO-Topic-search-Part-2#uo-findvertical) · [한국어](KO-UO-Topic-search-Part-2#uo-findvertical)

<a name="uo-findvertical-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.FindVertical();
void UO.FindVertical(object? value);
```

Liest oder ändert den zulässigen Höhenunterschied in der Standardsuche.

<a name="uo-findvertical-parameter"></a>
### Parameter

- `value` – Optional int. Ohne Argument - Lesen; Wert – Einstellung. Der Wert ist auf den Bereich 0..120 begrenzt; das Negative wird zu 0 und nicht zu „No-Limit“. In der neuen Laufzeit: 2; Der wiederhergestellte Zustand kann einen anderen Wert enthalten. Die Bruchzahl wird auf Null gekürzt; Numerische Zeichenfolgen double/0x sind ebenfalls akzeptabel. Verwenden Sie int, um eine implizite Konvertierung zu vermeiden.

<a name="uo-findvertical-rückgabewert"></a>
### Rückgabewert

Ohne Argumente: int - aktuelle Grenze (Differenz in Welteinheiten Z), nicht gefunden ID, Anzahl der Objekte oder bool. 0 bedeutet Nullgrenze, nicht Ausfall. Mit Wert: void – kein Wert; Dies ist nicht true/false oder die alte Einstellung. Lesen Sie nach der Installation FindVertical(), um den gespeicherten Wert herauszufinden.

<a name="uo-findvertical-verhalten"></a>
### Verhalten

- Höhe: abs(object.Z – player.Z), in beide Richtungen, einschließlich Rand. Für 0 ist nur das gleiche Z geeignet. Dabei handelt es sich nicht um die Stockwerksnummer oder die Anzahl der horizontalen Zellen.
- Die Einstellung wird in der Laufzeit des aktuellen Skripts gespeichert; Seine Prozeduren verwenden einen einzelnen Wert. Unabhängige Laufzeiten haben separate Einstellungen. Lesen und Schreiben lösen keine Suche aus, löschen FindItem/FindCount/GetFoundItems, senden kein Paket, verschieben kein Zeichen und laden keine entfernten Objekte.
- FindTypeEx und FindTypesArrayEx verwenden diese Grenzen bei der Suche am Boden, jedoch nicht im Container. Die restlichen Filter sind type, hue, Ignore und das Vorhandensein eines geladenen Objekts. FindAtCoord ignoriert beide Grenzwerte. In erweiterten Befehlen kann expliziter Abstand/maxZ Einstellungen überschreiben; -1 bedeutet in solchen Parametern, die Einstellung zu übernehmen, im Gegensatz dazu, die Einstellung selbst auf -1 zu setzen. FindList filtert auch Z bei der Suche nach Containern; Die angegebene Containerausnahme gilt nicht für ihn.
- Speichern Sie den Wert vor der vorübergehenden Suche und stellen Sie ihn auf „Endgültig“ wieder her. Die Installation wird nicht automatisch abgebrochen. Funktioniert schließlich bei normaler Fertigstellung und einem abgefangenen Skriptfehler; Der Not-Aus-Schalter kann nicht als Reinigungsmechanismus verwendet werden.

<a name="uo-findvertical-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-findvertical-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.FindVertical();
UO.Print("FindVertical: " + Convert.ToString(result));
```

<a name="uo-findvertical-1-lesen-festlegen-und-bereichsbegrenzung--direktes-skript"></a>
#### 1. Lesen, Festlegen und Bereichsbegrenzung – Direktes Skript

**Parameter und Ablauf:**

- previous speichert die aktuelle Einstellung. value:=10 legt den normalen Grenzwert fest; 1000 zeigt die Grenze zu 120. Print liest das Ergebnis als separaten Aufruf ohne Argument. Stellt endlich das vorherige wieder her.

```csharp
var previous = UO.FindVertical();
try
{
    UO.FindVertical(10);
    UO.Print(Convert.ToString(UO.FindVertical()));
    UO.FindVertical(1000);
    UO.Print(Convert.ToString(UO.FindVertical()));
}
finally
{
    UO.FindVertical(previous);
}
```

<a name="uo-findvertical-2-temporäre-bodensuche--skriptfunktion"></a>
#### 2. Temporäre Bodensuche – Skriptfunktion

**Parameter und Ablauf:**

- previous speichert die Einstellung des aufrufenden Codes. 10 ändert nur FindVertical; die zweite Grenze bleibt gleich. 0x0EED – goldene Grafiken, -1 – jedes hue, Container=-1 – Welt, false – ohne Containerrekursion. id - eins serial; != 0 prüft die Verfügbarkeit. FindCount zählt ganze Objekte/Stapel. Stellt schließlich die Einstellung wieder her, nicht die Ergebnisliste.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var previous = UO.FindVertical();
    try
    {
        UO.FindVertical(10);
        var id = UO.FindTypeEx(0x0EED, -1, -1, false);
        if (Truth(id != 0))
        {
            UO.Print(Hex(id) + ":" + Convert.ToString(UO.FindCount()));
        }
        else
        {
            UO.Print("0");
        }
    }
    finally
    {
        UO.FindVertical(previous);
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findvertical-3-vollständige-funktion-countgroundinrange--skriptklasse"></a>
#### 3. Vollständige Funktion CountGroundInRange – Skriptklasse

**Parameter und Ablauf:**

- CountGroundInRange(graphic, Radius, Höhe) speichert beide Grenzen, setzt Radius=5 und Höhe=10, sucht nach graphic=0x0EED und gibt FindCount() zurück. Ein Stapel wird als ein Objekt betrachtet. Die vollständige Funktion ist nach Main angegeben. Stellt endlich beide Limits wieder her, auch wenn das Verlassen per Return erfolgt; Das Suchergebnis bleibt verfügbar.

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
        var count = CountGroundInRange(0x0EED, 5, 10);
        UO.Print(Convert.ToString(count));
        return null;
    }

    dynamic CountGroundInRange(dynamic graphic, dynamic radius, dynamic height)
    {
        var oldDistance = UO.FindDistance();
        var oldVertical = UO.FindVertical();
        try
        {
            UO.FindDistance(radius);
            UO.FindVertical(height);
            UO.FindTypeEx(graphic, -1, -1, false);
            return UO.FindCount();
        }
        finally
        {
            UO.FindDistance(oldDistance);
            UO.FindVertical(oldVertical);
        }
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-findvertical-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-findvertical-uofindvertical--uofindvertical"></a>
#### `UO.FindVertical()` — `UO.FindVertical()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-C#helper-c8671ba0e30df4a1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetFindVertical`](DE-Runtime-Helpers-8#helper-8a6e36f69d4d46ac): `bridge.SetFindVertical(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](DE-Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "findvertical":

                    if (arguments.Length > 0) { bridge.SetFindVertical(Arg(0)); return InjectionValue.Unit; }

                    return new InjectionValue(bridge.GetFindVertical());
```

<a name="uo-findvertical-uofindverticalvalue--uofindverticalany"></a>
#### `UO.FindVertical(value)` — `UO.FindVertical(Any)`

**Parameter:** `value` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-C#helper-c8671ba0e30df4a1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetFindVertical`](DE-Runtime-Helpers-8#helper-8a6e36f69d4d46ac): `bridge.SetFindVertical(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](DE-Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "findvertical":

                    if (arguments.Length > 0) { bridge.SetFindVertical(Arg(0)); return InjectionValue.Unit; }

                    return new InjectionValue(bridge.GetFindVertical());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getfindedlist"></a>
## UO.GetFindedList

[Українська](UO-Topic-search-Part-2#uo-getfindedlist) · [Русский](RU-UO-Topic-search-Part-2#uo-getfindedlist) · [English](EN-UO-Topic-search-Part-2#uo-getfindedlist) · [Deutsch](DE-UO-Topic-search-Part-2#uo-getfindedlist) · [Français](FR-UO-Topic-search-Part-2#uo-getfindedlist) · [Italiano](IT-UO-Topic-search-Part-2#uo-getfindedlist) · [Español](ES-UO-Topic-search-Part-2#uo-getfindedlist) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uo-getfindedlist) · [日本語](JA-UO-Topic-search-Part-2#uo-getfindedlist) · [한국어](KO-UO-Topic-search-Part-2#uo-getfindedlist)

<a name="uo-getfindedlist-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetFindedList(object? userList);
```

Erstellt eine Kopie der Liste ID der letzten normalen Suche.

<a name="uo-getfindedlist-parameter"></a>
### Parameter

- `userList` – Erforderliches Kompatibilitätsargument. In der aktuellen Implementierung wird sie nicht aufgefüllt oder geändert: Die Liste wird als Ergebnis des Befehls zurückgegeben. Sie können 0 bestehen. Für ein Formular ohne Argumente verwenden Sie GetFoundItems.

<a name="uo-getfindedlist-rückgabewert"></a>
### Rückgabewert

Array<int> ist ein separates Array serial/ID in der letzten Suchreihenfolge. Ein leeres Array, wenn es keine Übereinstimmungen gab. Enthält nicht graphic, hue oder Betrag. Durch das Ändern des zurückgegebenen Arrays wird die gespeicherte Suchliste nicht bearbeitet.

<a name="uo-getfindedlist-verhalten"></a>
### Verhalten

- Vom Client bereits heruntergeladene Daten werden gelesen. Der Befehl öffnet nicht den Container, verschiebt keine Elemente und lädt keine Objekte vom gesamten Server herunter.
- Array – Array mit Indizes beginnend bei 0. Speichern Sie es in var, überprüfen Sie ArrayLength, bevor Sie darauf zugreifen. Nach der Aufnahme eines Schnappschusses können Elemente aus der Welt verschwinden: Überprüfen Sie „Exists(serial)“, bevor Sie Maßnahmen ergreifen.
- Die Daten gehören zur letzten normalen Suche dieses Skripts. FindType mit 1–5-Argumenten, FindTypeEx, Count/CountEx/CountGround ersetzen die Ergebnisse. Zum Ändern dieses Snapshots sind keine erweiterten gefilterten Zeichenbefehle erforderlich.
- Eine neue Suche ohne Übereinstimmungen löscht FindItem, FindCount und FindFullQuantity sowie GetFoundItems. Das alleinige Lesen eines Ergebnisses löst keine neue Suche aus.

<a name="uo-getfindedlist-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getfindedlist-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
UO.FindType(0x0EED, -1, "backpack");
object? result = UO.GetFindedList(0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getfindedlist-1-listengröße-abrufen--direktes-skript"></a>
#### 1. Listengröße abrufen – direktes Skript

**Parameter und Ablauf:**

- Der übliche FindType für Gold im Rucksack ist vorgefertigt. UserList=0 ist kein Ausgabeparameter.
- Länge – Anzahl der Datensätze/ID. Dies ist nicht die Anzahl der Stapel. Die leere Liste ergibt 0.

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var items = UO.GetFindedList(0);
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getfindedlist-2-alle-gefundenen-id-durchlaufen--skriptfunktion"></a>
#### 2. Alle gefundenen ID durchlaufen – Skriptfunktion

**Parameter und Ablauf:**

- Der übliche FindType für Gold im Rucksack ist vorgefertigt. UserList=0 ist kein Ausgabeparameter.
- items[i] – numerisch serial. Hex wird nur für die Ausgabe verwendet. Die Schleife greift nicht auf den letzten Index zu.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var found = UO.FindType(0x0EED, -1, "backpack");
    var items = UO.GetFindedList(0);
    var i = 0;
    while (Truth(i < ArrayLength(items)))
    {
        UO.Print("0x" + Hex(items[i]));
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getfindedlist-3-überprüfen-sie-den-ersten-datensatz-vor-dem-lesen--skriptklasse"></a>
#### 3. Überprüfen Sie den ersten Datensatz vor dem Lesen – Skriptklasse

**Parameter und Ablauf:**

- Der übliche FindType für Gold im Rucksack ist vorgefertigt. UserList=0 ist kein Ausgabeparameter.
- Es werden zwei verschiedene Dinge überprüft: der Datensatz im Snapshot und die aktuelle Existenz des Objekts. Ordnung ohne explizite Sortierung bedeutet nicht Nähe.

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
        var found = UO.FindType(0x0EED, -1, "backpack");
        var items = UO.GetFindedList(0);
        if (Truth(ArrayLength(items) > 0))
        {
            var first = items[0];
            if (Truth(UO.Exists(first)))
            {
                UO.Print(UO.GetName(first));
            }
        }
        else
        {
            UO.Print("Empty list");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getfindedlist-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-getfindedlist-uogetfindedlistuserlist--uogetfindedlistany"></a>
#### `UO.GetFindedList(userList)` — `UO.GetFindedList(Any)`

**Parameter:** `userList` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-3#helper-32658dbfd60faba1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFoundItems`](DE-Runtime-Helpers-5#helper-5b5b73bb7c444dbf): `bridge.GetFoundItems()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getfindedlist":

                    return new InjectionValue(bridge.GetFoundItems().Select(serial => new InjectionValue(serial)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getfounditems"></a>
## UO.GetFoundItems

[Українська](UO-Topic-search-Part-2#uo-getfounditems) · [Русский](RU-UO-Topic-search-Part-2#uo-getfounditems) · [English](EN-UO-Topic-search-Part-2#uo-getfounditems) · [Deutsch](DE-UO-Topic-search-Part-2#uo-getfounditems) · [Français](FR-UO-Topic-search-Part-2#uo-getfounditems) · [Italiano](IT-UO-Topic-search-Part-2#uo-getfounditems) · [Español](ES-UO-Topic-search-Part-2#uo-getfounditems) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uo-getfounditems) · [日本語](JA-UO-Topic-search-Part-2#uo-getfounditems) · [한국어](KO-UO-Topic-search-Part-2#uo-getfounditems)

<a name="uo-getfounditems-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetFoundItems();
```

Erstellt eine Kopie der Liste ID der letzten normalen Suche.

<a name="uo-getfounditems-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-getfounditems-rückgabewert"></a>
### Rückgabewert

Array<int> ist ein separates Array serial/ID in der letzten Suchreihenfolge. Ein leeres Array, wenn es keine Übereinstimmungen gab. Enthält nicht graphic, hue oder Betrag. Durch das Ändern des zurückgegebenen Arrays wird die gespeicherte Suchliste nicht bearbeitet.

<a name="uo-getfounditems-verhalten"></a>
### Verhalten

- Vom Client bereits heruntergeladene Daten werden gelesen. Der Befehl öffnet nicht den Container, verschiebt keine Elemente und lädt keine Objekte vom gesamten Server herunter.
- Array – Array mit Indizes beginnend bei 0. Speichern Sie es in var, überprüfen Sie ArrayLength, bevor Sie darauf zugreifen. Nach der Aufnahme eines Schnappschusses können Elemente aus der Welt verschwinden: Überprüfen Sie „Exists(serial)“, bevor Sie Maßnahmen ergreifen.
- Die Daten gehören zur letzten normalen Suche dieses Skripts. FindType mit 1–5-Argumenten, FindTypeEx, Count/CountEx/CountGround ersetzen die Ergebnisse. Zum Ändern dieses Snapshots sind keine erweiterten gefilterten Zeichenbefehle erforderlich.
- Eine neue Suche ohne Übereinstimmungen löscht FindItem, FindCount und FindFullQuantity sowie GetFoundItems. Das alleinige Lesen eines Ergebnisses löst keine neue Suche aus.

<a name="uo-getfounditems-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getfounditems-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
UO.FindType(0x0EED, -1, "backpack");
object? result = UO.GetFoundItems();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getfounditems-1-listengröße-abrufen--direktes-skript"></a>
#### 1. Listengröße abrufen – direktes Skript

**Parameter und Ablauf:**

- Der übliche FindType für Gold im Rucksack ist vorgefertigt. Es gibt keine Parameter.
- Länge – Anzahl der Datensätze/ID. Dies ist nicht die Anzahl der Stapel. Die leere Liste ergibt 0.

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var items = UO.GetFoundItems();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getfounditems-2-alle-gefundenen-id-durchlaufen--skriptfunktion"></a>
#### 2. Alle gefundenen ID durchlaufen – Skriptfunktion

**Parameter und Ablauf:**

- Der übliche FindType für Gold im Rucksack ist vorgefertigt. Es gibt keine Parameter.
- items[i] – numerisch serial. Hex wird nur für die Ausgabe verwendet. Die Schleife greift nicht auf den letzten Index zu.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var found = UO.FindType(0x0EED, -1, "backpack");
    var items = UO.GetFoundItems();
    var i = 0;
    while (Truth(i < ArrayLength(items)))
    {
        UO.Print("0x" + Hex(items[i]));
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getfounditems-3-überprüfen-sie-den-ersten-datensatz-vor-dem-lesen--skriptklasse"></a>
#### 3. Überprüfen Sie den ersten Datensatz vor dem Lesen – Skriptklasse

**Parameter und Ablauf:**

- Der übliche FindType für Gold im Rucksack ist vorgefertigt. Es gibt keine Parameter.
- Es werden zwei verschiedene Dinge überprüft: der Datensatz im Snapshot und die aktuelle Existenz des Objekts. Ordnung ohne explizite Sortierung bedeutet nicht Nähe.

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
        var found = UO.FindType(0x0EED, -1, "backpack");
        var items = UO.GetFoundItems();
        if (Truth(ArrayLength(items) > 0))
        {
            var first = items[0];
            if (Truth(UO.Exists(first)))
            {
                UO.Print(UO.GetName(first));
            }
        }
        else
        {
            UO.Print("Empty list");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getfounditems-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-getfounditems-uogetfounditems--uogetfounditems"></a>
#### `UO.GetFoundItems()` — `UO.GetFoundItems()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-2#helper-298d95c7a9af2f69).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFoundItems`](DE-Runtime-Helpers-5#helper-5b5b73bb7c444dbf): `bridge.GetFoundItems()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getfounditems":

                    return new InjectionValue(bridge.GetFoundItems().Select(serial => new InjectionValue(serial)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getignorelist"></a>
## UO.GetIgnoreList

[Українська](UO-Topic-search-Part-2#uo-getignorelist) · [Русский](RU-UO-Topic-search-Part-2#uo-getignorelist) · [English](EN-UO-Topic-search-Part-2#uo-getignorelist) · [Deutsch](DE-UO-Topic-search-Part-2#uo-getignorelist) · [Français](FR-UO-Topic-search-Part-2#uo-getignorelist) · [Italiano](IT-UO-Topic-search-Part-2#uo-getignorelist) · [Español](ES-UO-Topic-search-Part-2#uo-getignorelist) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uo-getignorelist) · [日本語](JA-UO-Topic-search-Part-2#uo-getignorelist) · [한국어](KO-UO-Topic-search-Part-2#uo-getignorelist)

<a name="uo-getignorelist-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetIgnoreList();
```

Zeigt bestimmte ID an, die dem serial-Filter bis Ignore hinzugefügt wurden. Hilft zu überprüfen, welche Artikel bereits bearbeitet wurden und von der erneuten Suche ausgeschlossen werden. Die benannten Regeln type/hue von AddIgnoreList sind in diesem Array nicht enthalten.

<a name="uo-getignorelist-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-getignorelist-rückgabewert"></a>
### Rückgabewert

Array<int> - serial aus der Ignore-Liste in aufsteigender Reihenfolge der numerischen ID. Leeres Array, wenn die Liste leer ist. ID existiert möglicherweise nicht mehr auf der Welt; Dabei handelt es sich um Suchregeln, nicht um eine Liste sichtbarer Elemente.

<a name="uo-getignorelist-verhalten"></a>
### Verhalten

- Vom Client bereits heruntergeladene Daten werden gelesen. Der Befehl öffnet nicht den Container, verschiebt keine Elemente und lädt keine Objekte vom gesamten Server herunter.
- Array – Array mit Indizes beginnend bei 0. Speichern Sie es in var, überprüfen Sie ArrayLength, bevor Sie darauf zugreifen. Nach der Aufnahme eines Schnappschusses können Elemente aus der Welt verschwinden: Überprüfen Sie „Exists(serial)“, bevor Sie Maßnahmen ergreifen.
- Im Client gehört der Satz zum allgemeinen Zustand der Profilskripte. Das Array ist eine Kopie: IgnoreOff(serial) löscht eine Ausnahme, IgnoreReset löscht alle serial. Sie deaktivieren die ausgewählten Regeln type/hue nicht; sie erfordern SelectIgnoreList, DeleteIgnoreList oder ClearIgnoreList. GetContent/GetEquipment und GetWorldItems ohne Argumente wenden diesen Filter selbst nicht an.

<a name="uo-getignorelist-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getignorelist-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetIgnoreList();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getignorelist-1-listengröße-abrufen--direktes-skript"></a>
#### 1. Listengröße abrufen – direktes Skript

**Parameter und Ablauf:**

- Es gibt keine Parameter; Es wird eine Momentaufnahme offensichtlicher serial-Ausnahmen gelesen. Ein leeres Array bedeutet nicht, dass die benannten Regeln type/hue fehlen.
- Länge – Anzahl der Datensätze/ID. Dies ist nicht die Anzahl der Stapel. Die leere Liste ergibt 0.

```csharp
var items = UO.GetIgnoreList();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getignorelist-2-alle-gefundenen-id-durchlaufen--skriptfunktion"></a>
#### 2. Alle gefundenen ID durchlaufen – Skriptfunktion

**Parameter und Ablauf:**

- Es gibt keine Parameter; Es wird eine Momentaufnahme offensichtlicher serial-Ausnahmen gelesen. Ein leeres Array bedeutet nicht, dass die benannten Regeln type/hue fehlen.
- items[i] – numerisch serial. Hex wird nur für die Ausgabe verwendet. Die Schleife greift nicht auf den letzten Index zu.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var items = UO.GetIgnoreList();
    var i = 0;
    while (Truth(i < ArrayLength(items)))
    {
        UO.Print("0x" + Hex(items[i]));
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getignorelist-3-überprüfen-sie-den-ersten-datensatz-vor-dem-lesen--skriptklasse"></a>
#### 3. Überprüfen Sie den ersten Datensatz vor dem Lesen – Skriptklasse

**Parameter und Ablauf:**

- Es gibt keine Parameter; Es wird eine Momentaufnahme offensichtlicher serial-Ausnahmen gelesen. Ein leeres Array bedeutet nicht, dass die benannten Regeln type/hue fehlen.
- Es werden zwei verschiedene Dinge überprüft: der Datensatz im Snapshot und die aktuelle Existenz des Objekts. Ordnung ohne explizite Sortierung bedeutet nicht Nähe.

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
        var items = UO.GetIgnoreList();
        if (Truth(ArrayLength(items) > 0))
        {
            var first = items[0];
            if (Truth(UO.Exists(first)))
            {
                UO.Print(UO.GetName(first));
            }
        }
        else
        {
            UO.Print("Empty list");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getignorelist-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-getignorelist-uogetignorelist--uogetignorelist"></a>
#### `UO.GetIgnoreList()` — `UO.GetIgnoreList()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-4#helper-4b08700f5a626ef4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetIgnoreList`](DE-Runtime-Helpers-F#helper-f63415c959555d7e): `bridge.GetIgnoreList()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getignorelist":

                    return new InjectionValue(bridge.GetIgnoreList().Select(value => new InjectionValue(value)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getworlditems"></a>
## UO.GetWorldItems

[Українська](UO-Topic-search-Part-2#uo-getworlditems) · [Русский](RU-UO-Topic-search-Part-2#uo-getworlditems) · [English](EN-UO-Topic-search-Part-2#uo-getworlditems) · [Deutsch](DE-UO-Topic-search-Part-2#uo-getworlditems) · [Français](FR-UO-Topic-search-Part-2#uo-getworlditems) · [Italiano](IT-UO-Topic-search-Part-2#uo-getworlditems) · [Español](ES-UO-Topic-search-Part-2#uo-getworlditems) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uo-getworlditems) · [日本語](JA-UO-Topic-search-Part-2#uo-getworlditems) · [한국어](KO-UO-Topic-search-Part-2#uo-getworlditems)

<a name="uo-getworlditems-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetWorldItems();
dynamic UO.GetWorldItems(object? @type);
dynamic UO.GetWorldItems(object? @type, object? color);
dynamic UO.GetWorldItems(object? @type, object? color, object? distance);
dynamic UO.GetWorldItems(object? @type, object? color, object? distance, object? container);
dynamic UO.GetWorldItems(object? @type, object? color, object? distance, object? container, object? nearest);
dynamic UO.GetWorldItems(object? @type, object? color, object? distance, object? container, object? nearest, object? maxZ);
```

Gibt ein Array ID von Weltelementen oder dem ausgewählten Container zurück.

<a name="uo-getworlditems-parameter"></a>
### Parameter

- `type` – Erstes Argument der gefilterten Form: graphic/type, -1 oder 0xFFFF – beliebig. Das ist nicht serial. Ohne alle Argumente wird ein separates Formular ohne Filterung verwendet.
- `color` – Farbton; Standard: 1, jede Farbe. 0xFFFF akzeptiert auch jedes hue.
- `distance` – Radius in Zellen entlang X/Y. Negativer Wert oder Abwesenheit verwenden FindDistance; 0 bedeutet dieselbe Zelle. Bei einem Container wird der Abstand zum Container überprüft, nicht sein internes X/Y.
- `container` – Standardmäßig auf Masse. ground, numerische 0/1 und ihre Zeichenfolgen sind gemahlen. backpack, my und numerisch -1 sind die direkten Inhalte des Rucksacks. Seriennummer/Hex-String/Alias ​​des Containers – sein direkter Inhalt; self wählt Elemente aus, deren übergeordnetes Element ein Charakter ist. Ein unbekannter Name und ein fehlender Rucksack ergeben ein leeres Array, kein Land.
- `nearest` – Standard false. true sortiert nach Entfernung, dann nach numerischem serial. Für einen Container ist der Abstand für alle Ergebnisse gleich.
- `maxZ` – Zulässiger Höhenunterschied relativ zu self. Negativer Wert oder Abwesenheit verwenden FindVertical; 0 erfordert die gleiche Höhe. Bei einem Container wird die Höhe des Containers selbst gemessen.

<a name="uo-getworlditems-rückgabewert"></a>
### Rückgabewert

Array<int> – serial/ID Elemente, nicht type, Koordinaten oder Menge. Ein leeres Array ohne Übereinstimmungen. GetWorldItems() gibt alle geladenen Artikel außerhalb von Containern ohne Ignore/range/height zurück; GetWorldItems(type,...) verwendet die aufgeführten Filter und Ignore. NPC/Spieler sind in keiner Form enthalten.

<a name="uo-getworlditems-verhalten"></a>
### Verhalten

- Vom Client bereits heruntergeladene Daten werden gelesen. Der Befehl öffnet nicht den Container, verschiebt keine Elemente und lädt keine Objekte vom gesamten Server herunter.
- Array – Array mit Indizes beginnend bei 0. Speichern Sie es in var, überprüfen Sie ArrayLength, bevor Sie darauf zugreifen. Nach der Aufnahme eines Schnappschusses können Elemente aus der Welt verschwinden: Überprüfen Sie „Exists(serial)“, bevor Sie Maßnahmen ergreifen.
- Das Foto FindItem/FindCount/GetFoundItems ändert sich nicht. Das Team öffnet den Container nicht und geht nicht durch die beiliegenden Beutel.
- Um Einschränkungen zu deaktivieren, reicht -1 nicht aus: Dies ist die Auswahl der aktuellen Einstellung, nicht des unendlichen Radius. Geben Sie den gewünschten nicht negativen Abstand/maxZ an oder verwenden Sie das Formular ohne Argumente für alle geladenen Landelemente.

<a name="uo-getworlditems-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getworlditems-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetWorldItems();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getworlditems-1-alle-geladenen-landgegenstände-zählen--direktes-skript"></a>
#### 1. Alle geladenen Landgegenstände zählen – direktes Skript

**Parameter und Ablauf:**

- Keine Parameter: Sonderform ohne Filter.
- Das Ergebnis betrifft nicht alle Karten- oder Serverelemente. Ignore gilt hier nicht.

```csharp
var items = UO.GetWorldItems();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getworlditems-2-finden-sie-den-nächstgelegenen-stapel-des-gewünschten-typs-und-der-gewünschten-farbe--skriptfunktion"></a>
#### 2. Finden Sie den nächstgelegenen Stapel des gewünschten Typs und der gewünschten Farbe – Skriptfunktion

**Parameter und Ablauf:**

- type=0x0EED — Gold, Farbe=-1 — beliebig; Abstand=5, Container=ground, Nächster=true, maxZ=3.
- Der erste Eintrag ist das am besten passende, nicht ignorierbare Element. Der Abstand überprüft weder Wände noch die Zugänglichkeit.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var items = UO.GetWorldItems(0x0EED, -1, 5, "ground", true, 3);
    if (Truth(ArrayLength(items) > 0))
    {
        var item = items[0];
        if (Truth(UO.Exists(item)))
        {
            UO.Print("Nearest ID: 0x" + Hex(item));
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getworlditems-3-zählen-sie-den-direkten-inhalt-des-rucksacks--skriptklasse"></a>
#### 3. Zählen Sie den direkten Inhalt des Rucksacks – Skriptklasse

**Parameter und Ablauf:**

- Beliebige type/Farbe; my wählt einen Rucksack aus. Der Abstand 20 und die Differenz Z 255 beziehen sich auf den Behälter. false behält die ursprüngliche Reihenfolge bei.
- Gezählt werden gerade Artikel, nicht gestapelte Einheiten und nicht der Inhalt ineinander verschachtelter Beutel. Ohne Rucksack wird ein leeres Array zurückgegeben.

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
        var items = UO.GetWorldItems(-1, -1, 20, "my", false, 255);
        UO.Print(Convert.ToString(ArrayLength(items)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getworlditems-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-getworlditems-uogetworlditems--uogetworlditems"></a>
#### `UO.GetWorldItems()` — `UO.GetWorldItems()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-3#helper-3ee46aa96884a1b4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWorldItems`](DE-Runtime-Helpers-2#helper-23d42981a758d0ff): `bridge.GetWorldItems()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getworlditems":

                    return new InjectionValue(bridge.GetWorldItems().Select(serial => new InjectionValue(serial)).ToArray());
```

<a name="uo-getworlditems-uogetworlditemstype--uogetworlditemsany"></a>
#### `UO.GetWorldItems(type)` — `UO.GetWorldItems(Any)`

**Parameter:** `type` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetWorldItems]`](DE-Runtime-Helpers-A#helper-a64048af6a052cfa).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetWorldItems`](DE-Runtime-Helpers-7#helper-7b246506ce8aa342): `CompactGetWorldItems(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => CompactGetWorldItems(values)
```

<a name="uo-getworlditems-uogetworlditemstype-color--uogetworlditemsanyany"></a>
#### `UO.GetWorldItems(type, color)` — `UO.GetWorldItems(Any,Any)`

**Parameter:** `type` (Any), `color` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetWorldItems]`](DE-Runtime-Helpers-A#helper-a64048af6a052cfa).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetWorldItems`](DE-Runtime-Helpers-7#helper-7b246506ce8aa342): `CompactGetWorldItems(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => CompactGetWorldItems(values)
```

<a name="uo-getworlditems-uogetworlditemstype-color-distance--uogetworlditemsanyanyany"></a>
#### `UO.GetWorldItems(type, color, distance)` — `UO.GetWorldItems(Any,Any,Any)`

**Parameter:** `type` (Any), `color` (Any), `distance` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetWorldItems]`](DE-Runtime-Helpers-A#helper-a64048af6a052cfa).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetWorldItems`](DE-Runtime-Helpers-7#helper-7b246506ce8aa342): `CompactGetWorldItems(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => CompactGetWorldItems(values)
```

<a name="uo-getworlditems-uogetworlditemstype-color-distance-container--uogetworlditemsanyanyanyany"></a>
#### `UO.GetWorldItems(type, color, distance, container)` — `UO.GetWorldItems(Any,Any,Any,Any)`

**Parameter:** `type` (Any), `color` (Any), `distance` (Any), `container` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetWorldItems]`](DE-Runtime-Helpers-A#helper-a64048af6a052cfa).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetWorldItems`](DE-Runtime-Helpers-7#helper-7b246506ce8aa342): `CompactGetWorldItems(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => CompactGetWorldItems(values)
```

<a name="uo-getworlditems-uogetworlditemstype-color-distance-container-nearest--uogetworlditemsanyanyanyanyany"></a>
#### `UO.GetWorldItems(type, color, distance, container, nearest)` — `UO.GetWorldItems(Any,Any,Any,Any,Any)`

**Parameter:** `type` (Any), `color` (Any), `distance` (Any), `container` (Any), `nearest` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetWorldItems]`](DE-Runtime-Helpers-A#helper-a64048af6a052cfa).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetWorldItems`](DE-Runtime-Helpers-7#helper-7b246506ce8aa342): `CompactGetWorldItems(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => CompactGetWorldItems(values)
```

<a name="uo-getworlditems-uogetworlditemstype-color-distance-container-nearest-maxz--uogetworlditemsanyanyanyanyanyany"></a>
#### `UO.GetWorldItems(type, color, distance, container, nearest, maxZ)` — `UO.GetWorldItems(Any,Any,Any,Any,Any,Any)`

**Parameter:** `type` (Any), `color` (Any), `distance` (Any), `container` (Any), `nearest` (Any), `maxZ` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetWorldItems]`](DE-Runtime-Helpers-A#helper-a64048af6a052cfa).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetWorldItems`](DE-Runtime-Helpers-7#helper-7b246506ce8aa342): `CompactGetWorldItems(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => CompactGetWorldItems(values)
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-ignore"></a>
## UO.Ignore

[Українська](UO-Topic-search-Part-2#uo-ignore) · [Русский](RU-UO-Topic-search-Part-2#uo-ignore) · [English](EN-UO-Topic-search-Part-2#uo-ignore) · [Deutsch](DE-UO-Topic-search-Part-2#uo-ignore) · [Français](FR-UO-Topic-search-Part-2#uo-ignore) · [Italiano](IT-UO-Topic-search-Part-2#uo-ignore) · [Español](ES-UO-Topic-search-Part-2#uo-ignore) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uo-ignore) · [日本語](JA-UO-Topic-search-Part-2#uo-ignore) · [한국어](KO-UO-Topic-search-Part-2#uo-ignore)

<a name="uo-ignore-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.Ignore(object? objID);
void UO.Ignore(object? id, object? stateValue);
```

Fügt serial zur normalen Such-Ignorierungsliste hinzu oder entfernt sie daraus.

<a name="uo-ignore-parameter"></a>
### Parameter

- `id` – Serielles/ID-Objekt: int, numerische/Hex-Zeichenfolge oder etablierter Alias, zum Beispiel „lasttarget“. Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.
- `objID` – Serielles/ID-Objekt: int, numerische/Hex-Zeichenfolge oder etablierter Alias, zum Beispiel „lasttarget“. Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.
- `stateValue` – Optionaler Modus. Die Zahl 0 schaltet aus, eine Zahl ungleich Null schaltet ein. Die Zeilen „off“, „false“ (Groß- und Kleinschreibung wird nicht beachtet) und genau „0“ sind ausgeschaltet; Jede andere Zeile enthält. Ohne Modusargument - hinzufügen.

<a name="uo-ignore-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-ignore-verhalten"></a>
### Verhalten

- Ignore(id) ruft Bridge.Ignore(serial) auf, wodurch serial zu State.IgnoredSerials hinzugefügt wird. Ignore(id,stateValue) wählt Ignore oder Unignore aus. Jede nicht leere Zeichenfolge kann nicht als wahr betrachtet werden: Die aufgelisteten Escape-Wörter werden separat verarbeitet.
- Dies ist ein Suchfilter, der kein Objekt ausblendet oder löscht. Benannte Filter vom Typ AddIgnoreList werden separat gespeichert.
- In einem regulären Client-Host werden diese Statusdaten vom GetPersistentState-Manager übernommen und gelten für Skripte/Chat/Makros derselben Welt/dieselben Profils und gehören nicht zu einem einzigen Skript. Ein anderer Prozess oder ein scheinbar separater InjectionRuntimeState hat einen anderen Zustand. Das Laden/Löschen eines Profils kann es ersetzen; Die gespeicherten serial werden weiterhin mit der geladenen Welt verglichen.

<a name="uo-ignore-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-ignore-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.Ignore");
UO.Ignore("lasttarget");
```

<a name="uo-ignore-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Fügt serial zur normalen Such-Ignorierungsliste hinzu oder entfernt sie daraus.

```csharp
UO.Ignore("lasttarget");
```

<a name="uo-ignore-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Ignore(id) ruft Bridge.Ignore(serial) auf, wodurch serial zu State.IgnoredSerials hinzugefügt wird. Ignore(id,stateValue) wählt Ignore oder Unignore aus. Jede nicht leere Zeichenfolge kann nicht als wahr betrachtet werden: Die aufgelisteten Escape-Wörter werden separat verarbeitet.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Ignore("lasttarget", "off");
    return null;
}
```

<a name="uo-ignore-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Dies ist ein Suchfilter, der kein Objekt ausblendet oder löscht. Benannte Filter vom Typ AddIgnoreList werden separat gespeichert.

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
            UO.Ignore(id, 1);
            UO.Print(UO.GetIgnoreList());
            UO.Ignore(id, 0);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-ignore-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-ignore-uoignoreobjid--uoignoreany"></a>
#### `UO.Ignore(objID)` — `UO.Ignore(Any)`

**Parameter:** `objID` (Any/Integer/String)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-7#helper-7548cbe7e24542d9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Ignore`](DE-Runtime-Helpers-5#helper-5126554ba770d524): `bridge.Ignore(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "ignore": bridge.Ignore(Arg(0)); return InjectionValue.Unit;
```

<a name="uo-ignore-uoignoreobjid--uoignoreinteger"></a>
#### `UO.Ignore(objID)` — `UO.Ignore(Integer)`

**Parameter:** `objID` (Any/Integer/String)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Ignore`](DE-Runtime-Helpers-6#helper-648ab5d0b9c490ae).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Ignore`](DE-Runtime-Helpers-5#helper-5126554ba770d524): `bridge.Ignore(id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void Ignore(int id) => bridge.Ignore(id);
```

<a name="uo-ignore-uoignoreobjid--uoignorestring"></a>
#### `UO.Ignore(objID)` — `UO.Ignore(String)`

**Parameter:** `objID` (Any/Integer/String)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Ignore`](DE-Runtime-Helpers-F#helper-f539198b3c3c5dc6).
- [`InjectionScript.Runtime.InjectionApiUO.Ignore`](DE-Runtime-Helpers-6#helper-648ab5d0b9c490ae): `Ignore(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](DE-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void Ignore(string id) => Ignore(GetObject(id));
```

<a name="uo-ignore-uoignoreid-statevalue--uoignoreanyany"></a>
#### `UO.Ignore(id, stateValue)` — `UO.Ignore(Any,Any)`

**Parameter:** `id` (Any), `stateValue` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Ignore`](DE-Runtime-Helpers-C#helper-c16646f8f796896c).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](DE-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(stateValue)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Ignore`](DE-Runtime-Helpers-5#helper-5126554ba770d524): `bridge.Ignore(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Unignore`](DE-Runtime-Helpers-A#helper-a8c1df64624a4cf0): `bridge.Unignore(serial)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void Ignore(InjectionValue id, InjectionValue stateValue)

        {

            int serial = GetObject(id);

            bool enabled = stateValue.Kind != InjectionValueKind.String

                ? NumberConversions.ToInt(stateValue) != 0

                : !stateValue.String.Equals("off", StringComparison.OrdinalIgnoreCase)

                    && !stateValue.String.Equals("false", StringComparison.OrdinalIgnoreCase)

                    && stateValue.String != "0";



            if (enabled)

                bridge.Ignore(serial);

            else

                bridge.Unignore(serial);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-ignoreoff"></a>
## UO.IgnoreOff

[Українська](UO-Topic-search-Part-2#uo-ignoreoff) · [Русский](RU-UO-Topic-search-Part-2#uo-ignoreoff) · [English](EN-UO-Topic-search-Part-2#uo-ignoreoff) · [Deutsch](DE-UO-Topic-search-Part-2#uo-ignoreoff) · [Français](FR-UO-Topic-search-Part-2#uo-ignoreoff) · [Italiano](IT-UO-Topic-search-Part-2#uo-ignoreoff) · [Español](ES-UO-Topic-search-Part-2#uo-ignoreoff) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uo-ignoreoff) · [日本語](JA-UO-Topic-search-Part-2#uo-ignoreoff) · [한국어](KO-UO-Topic-search-Part-2#uo-ignoreoff)

<a name="uo-ignoreoff-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.IgnoreOff(object? objID);
```

Entfernt einen serial aus der normalen Ignorierliste.

<a name="uo-ignoreoff-parameter"></a>
### Parameter

- `objID` – Serielles/ID-Objekt: int, numerische/Hex-Zeichenfolge oder etablierter Alias, zum Beispiel „lasttarget“. Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.

<a name="uo-ignoreoff-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-ignoreoff-verhalten"></a>
### Verhalten

- Bridge.Unignore entfernt ID aus State.IgnoredSerials. Andere serial- und benannte AddIgnoreList-Filter werden nicht gelöscht; Gegenstände werden nicht aus der Welt entfernt.
- Lokale Änderung des Suchfilters; Pakete werden nicht gesendet.
- In einem regulären Client-Host werden diese Statusdaten vom GetPersistentState-Manager übernommen und gelten für Skripte/Chat/Makros derselben Welt/dieselben Profils und gehören nicht zu einem einzigen Skript. Ein anderer Prozess oder ein scheinbar separater InjectionRuntimeState hat einen anderen Zustand. Das Laden/Löschen eines Profils kann es ersetzen; Die gespeicherten serial werden weiterhin mit der geladenen Welt verglichen.

<a name="uo-ignoreoff-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-ignoreoff-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.IgnoreOff");
UO.IgnoreOff(UO.GetSerial("lasttarget"));
```

<a name="uo-ignoreoff-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Entfernt einen serial aus der normalen Ignorierliste.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.IgnoreOff(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-ignoreoff-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Bridge.Unignore entfernt ID aus State.IgnoredSerials. Andere serial- und benannte AddIgnoreList-Filter werden nicht gelöscht; Gegenstände werden nicht aus der Welt entfernt.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.IgnoreOff(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-ignoreoff-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Lokale Änderung des Suchfilters; Pakete werden nicht gesendet.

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
        ApplyToLoaded(UO.GetSerial("lasttarget"));
        return null;
    }

    void ApplyToLoaded(dynamic id)
    {
        if (Truth(UO.Exists(id)))
        {
            UO.IgnoreOff(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-ignoreoff-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-ignoreoff-uoignoreoffobjid--uoignoreoffany"></a>
#### `UO.IgnoreOff(objID)` — `UO.IgnoreOff(Any)`

**Parameter:** `objID` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-7#helper-773dbe2e8f23effc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Unignore`](DE-Runtime-Helpers-A#helper-a8c1df64624a4cf0): `bridge.Unignore(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "ignoreoff": bridge.Unignore(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-ignorereset"></a>
## UO.IgnoreReset

[Українська](UO-Topic-search-Part-2#uo-ignorereset) · [Русский](RU-UO-Topic-search-Part-2#uo-ignorereset) · [English](EN-UO-Topic-search-Part-2#uo-ignorereset) · [Deutsch](DE-UO-Topic-search-Part-2#uo-ignorereset) · [Français](FR-UO-Topic-search-Part-2#uo-ignorereset) · [Italiano](IT-UO-Topic-search-Part-2#uo-ignorereset) · [Español](ES-UO-Topic-search-Part-2#uo-ignorereset) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uo-ignorereset) · [日本語](JA-UO-Topic-search-Part-2#uo-ignorereset) · [한국어](KO-UO-Topic-search-Part-2#uo-ignorereset)

<a name="uo-ignorereset-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.IgnoreReset();
```

Löscht die normale Liste der ignorierten serial.

<a name="uo-ignorereset-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-ignorereset-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-ignorereset-verhalten"></a>
### Verhalten

- Bridge.IgnoreReset ruft State.IgnoredSerials.Clear auf. Entfernt alle serial aus diesem Filter, einschließlich derjenigen, die durch eine andere Suche in der gesamten Bridge-Sitzung hinzugefügt wurden.
- Löscht nicht den Namen AddIgnoreList, löscht keine Objekte und setzt die Ergebnisse von FindType nicht zurück.
- In einem regulären Client-Host werden diese Statusdaten vom GetPersistentState-Manager übernommen und gelten für Skripte/Chat/Makros derselben Welt/dieselben Profils und gehören nicht zu einem einzigen Skript. Ein anderer Prozess oder ein scheinbar separater InjectionRuntimeState hat einen anderen Zustand. Das Laden/Löschen eines Profils kann es ersetzen; Die gespeicherten serial werden weiterhin mit der geladenen Welt verglichen.

<a name="uo-ignorereset-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-ignorereset-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.IgnoreReset");
UO.IgnoreReset();
```

<a name="uo-ignorereset-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Löscht die normale Liste der ignorierten serial.

```csharp
UO.IgnoreReset();
```

<a name="uo-ignorereset-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Bridge.IgnoreReset ruft State.IgnoredSerials.Clear auf. Entfernt alle serial aus diesem Filter, einschließlich derjenigen, die durch eine andere Suche in der gesamten Bridge-Sitzung hinzugefügt wurden.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.GetIgnoreList());
    UO.IgnoreReset();
    return null;
}
```

<a name="uo-ignorereset-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Löscht nicht den Namen AddIgnoreList, löscht keine Objekte und setzt die Ergebnisse von FindType nicht zurück.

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
        UO.Ignore("lasttarget");
        UO.IgnoreReset();
        UO.Print(UO.GetIgnoreList());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-ignorereset-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-ignorereset-uoignorereset--uoignorereset"></a>
#### `UO.IgnoreReset()` — `UO.IgnoreReset()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.IgnoreReset`](DE-Runtime-Helpers-5#helper-54efd6ebcecd42b1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IgnoreReset`](DE-Runtime-Helpers-B#helper-be6aa4f1671a990d): `bridge.IgnoreReset()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void IgnoreReset() => bridge.IgnoreReset();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-infofindlist"></a>
## UO.InfoFindList

[Українська](UO-Topic-search-Part-2#uo-infofindlist) · [Русский](RU-UO-Topic-search-Part-2#uo-infofindlist) · [English](EN-UO-Topic-search-Part-2#uo-infofindlist) · [Deutsch](DE-UO-Topic-search-Part-2#uo-infofindlist) · [Français](FR-UO-Topic-search-Part-2#uo-infofindlist) · [Italiano](IT-UO-Topic-search-Part-2#uo-infofindlist) · [Español](ES-UO-Topic-search-Part-2#uo-infofindlist) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uo-infofindlist) · [日本語](JA-UO-Topic-search-Part-2#uo-infofindlist) · [한국어](KO-UO-Topic-search-Part-2#uo-infofindlist)

<a name="uo-infofindlist-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.InfoFindList();
```

Gibt gespeicherte Definitionen AddFindList in das lokale Protokoll des Clients aus. Nützlich zum Überprüfen von Name, Reihenfolge, type und hue nach dem Hinzufügen oder Entfernen von Regeln. Zeigt keine in der Welt gefundenen Objekte an.

<a name="uo-infofindlist-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-infofindlist-rückgabewert"></a>
### Rückgabewert

void: Kein Rückgabewert. Weisen Sie den Aufruf keiner Variablen zu und testen Sie ihn nicht auf true/1. Der Status der Definitionen kann abgeleitet werden UO.InfoFindList(); die Suche selbst wird separat über UO.FindList() gestartet.

<a name="uo-infofindlist-verhalten"></a>
### Verhalten

- Akzeptiert keine Argumente; druckt alle Sätze der aktuellen Laufzeit in einer Zeile.
- Der list|type|color-Eintrag hat keine Farbe, wenn AddFindList mit zwei Argumenten aufgerufen wurde. „|“ wird zwischen Einträgen verwendet. Numerische Literale werden als Dezimaltext angezeigt. die Reihenfolge entspricht der Addition.
- FindList wird nicht ausgeführt und FindItem/FindCount wird nicht geändert. Bei einem leeren Speicher wird eine leere Zeichenfolge an den Nachrichtenkanal übergeben. Dies ist keine explizite Meldung „Liste ist leer“.
- Definitionen befinden sich im Status der angegebenen Skriptlaufzeit. Eine unabhängige andere Laufzeit verfügt über einen eigenen Satz. Durch das Schließen des IDE-Fensters werden diese Regeln nicht gelöscht. Dies ist keine Einstellungsdatei oder eine Liste globaler Spielobjekte.
- AddFindList hängt den Eintrag am Ende an; Wiederholungen werden nicht gelöscht. Um Ihr Kit erneut bereitzustellen, rufen Sie zunächst ClearFindList("Name") auf. Durch das Ändern von Definitionen werden bereits empfangene FindItem/FindCount/GetFoundItems nicht gelöscht.
- Der Datensatz speichert Textfelder. Das numerische Literal 0x0EED wird als „3821“ gespeichert, die Zeichenfolge „0x0EED“ wird als „0x0EED“ gespeichert. Die Suche wandelt beide Optionen in eine Zahl um und DeleteFindList vergleicht den gespeicherten Text. Verwenden Sie beim Hinzufügen und Löschen dasselbe Formular.
- Der unbekannte Name in FindList ist kein leerer registrierter Satz: Die Engine versucht, ihn als Liste numerischer Typen zu analysieren. Ein nicht numerischer Name verursacht einen Konvertierungsfehler. Erstellen Sie nach dem Löschen des letzten Eintrags einen neuen Satz, bevor Sie nach diesem Namen suchen.
- In einem regulären Client-Host werden diese Statusdaten vom GetPersistentState-Manager übernommen und gelten für Skripte/Chat/Makros derselben Welt/dieselben Profils und gehören nicht zu einem einzigen Skript. Ein anderer Prozess oder ein scheinbar separater InjectionRuntimeState hat einen anderen Zustand. Das Laden/Löschen eines Profils kann es ersetzen; Die gespeicherten serial werden weiterhin mit der geladenen Welt verglichen.

<a name="uo-infofindlist-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-infofindlist-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.InfoFindList");
UO.InfoFindList();
```

<a name="uo-infofindlist-1-überprüfen-sie-die-erstellten-regeln--direktes-skript"></a>
#### 1. Überprüfen Sie die erstellten Regeln – direktes Skript

**Parameter und Ablauf:**

- Setzen Sie dazu die Zeile loot|3821|-1 | Beute|3962|-1: 3821 = 0x0EED, 3962 = 0x0F7A. Dies ist type, nicht serial des gefundenen Dings.

```csharp
BuildLoot();
UO.InfoFindList();

void BuildLoot()
{
    UO.ClearFindList("loot");
    UO.AddFindList("loot", 0x0EED, -1);
    UO.AddFindList("loot", 0x0F7A, -1);
}
```

<a name="uo-infofindlist-2-vergleichen-sie-definitionen-vor-und-nach-dem-löschen--skriptfunktion"></a>
#### 2. Vergleichen Sie Definitionen vor und nach dem Löschen – Skriptfunktion

**Parameter und Ablauf:**

- Die Vorher/Nachher-Ausgabe ermöglicht es Ihnen, die Entfernung nur einer Farbe zu sehen; Andere benannte Mengen werden ebenfalls angezeigt, sofern vorhanden.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClearFindList("check");
    UO.AddFindList("check", 0x0EED, 0);
    UO.AddFindList("check", 0x0EED, 0x0044);
    UO.Print("Before:");
    UO.InfoFindList();
    UO.DeleteFindList("check", 0x0EED, 0x0044);
    UO.Print("After:");
    UO.InfoFindList();
    return null;
}
```

<a name="uo-infofindlist-3-unterscheiden-sie-zwischen-regeln-und-der-tatsächlichen-anwesenheit-von-dingen--szenarioklasse"></a>
#### 3. Unterscheiden Sie zwischen Regeln und der tatsächlichen Anwesenheit von Dingen – Szenarioklasse

**Parameter und Ablauf:**

- Das Vorhandensein von Vorrat|3821 bestätigt die Regel, nicht jedoch das Vorhandensein von Gold. Nach erfolgreicher Suche werden die Anzahl der serial und die Summe der Einheiten ausgelesen.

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
        UO.ClearFindList("stock");
        UO.AddFindList("stock", 0x0EED);
        UO.InfoFindList();
        var first = UO.FindList("stock", "backpack");
        if (Truth(first == ""))
        {
            UO.Print("Rule exists, but no matching item is loaded");
        }
        else
        {
            UO.Print("Objects: " + Convert.ToString(UO.FindCount()));
            UO.Print("Units: " + Convert.ToString(UO.FindFullQuantity()));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-infofindlist-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-infofindlist-uoinfofindlist--uoinfofindlist"></a>
#### `UO.InfoFindList()` — `UO.InfoFindList()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-C#helper-c09f3f2ebc4b068c).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](DE-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(string.Join(" | ", LegacyList("AddFindList")))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](DE-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList("AddFindList")`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "infofindlist": SystemMessage(string.Join(" | ", LegacyList("AddFindList"))); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-mfgi"></a>
## UO.MFGI

[Українська](UO-Topic-search-Part-2#uo-mfgi) · [Русский](RU-UO-Topic-search-Part-2#uo-mfgi) · [English](EN-UO-Topic-search-Part-2#uo-mfgi) · [Deutsch](DE-UO-Topic-search-Part-2#uo-mfgi) · [Français](FR-UO-Topic-search-Part-2#uo-mfgi) · [Italiano](IT-UO-Topic-search-Part-2#uo-mfgi) · [Español](ES-UO-Topic-search-Part-2#uo-mfgi) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uo-mfgi) · [日本語](JA-UO-Topic-search-Part-2#uo-mfgi) · [한국어](KO-UO-Topic-search-Part-2#uo-mfgi)

<a name="uo-mfgi-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.MFGI();
```

Druckt die aktuelle Liste der Suchergebnisse.

<a name="uo-mfgi-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-mfgi-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-mfgi-verhalten"></a>
### Verhalten

- ExecuteLegacyManualAlias liest GetFoundItems, formatiert jedes serial als 0xXXXXXXXX und verkettet die Zeilen mit einem „|“ Trennzeichen. Es wird keine neue Suche durchgeführt; Eine leere Liste ergibt eine leere Zeichenfolge.
- Ändert oder zeigt nur die angegebenen lokalen Daten an. Für diesen Befehl gibt es keine Serverbestätigung.

<a name="uo-mfgi-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-mfgi-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.MFGI");
UO.MFGI();
```

<a name="uo-mfgi-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Druckt die aktuelle Liste der Suchergebnisse.

```csharp
UO.MFGI();
```

<a name="uo-mfgi-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- ExecuteLegacyManualAlias liest GetFoundItems, formatiert jedes serial als 0xXXXXXXXX und verkettet die Zeilen mit einem „|“ Trennzeichen. Es wird keine neue Suche durchgeführt; Eine leere Liste ergibt eine leere Zeichenfolge.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.FindType("0x0E21");
    UO.MFGI();
    return null;
}
```

<a name="uo-mfgi-3-vollständige-hilfsfunktion--skriptklasse"></a>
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
        UO.MFGI();
        UO.Print(UO.GetArrayLength(UO.GetFoundItems()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-mfgi-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-mfgi-uomfgi--uomfgi"></a>
#### `UO.MFGI()` — `UO.MFGI()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-5#helper-545117d72a8959d0).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](DE-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(string.Join(" | ", bridge.GetFoundItems().Select(id => $"0x{id:X8}")))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFoundItems`](DE-Runtime-Helpers-5#helper-5b5b73bb7c444dbf): `bridge.GetFoundItems()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "mfgi":

                    SystemMessage(string.Join(" | ", bridge.GetFoundItems().Select(id => $"0x{id:X8}")));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-selectignorelist"></a>
## UO.SelectIgnoreList

[Українська](UO-Topic-search-Part-2#uo-selectignorelist) · [Русский](RU-UO-Topic-search-Part-2#uo-selectignorelist) · [English](EN-UO-Topic-search-Part-2#uo-selectignorelist) · [Deutsch](DE-UO-Topic-search-Part-2#uo-selectignorelist) · [Français](FR-UO-Topic-search-Part-2#uo-selectignorelist) · [Italiano](IT-UO-Topic-search-Part-2#uo-selectignorelist) · [Español](ES-UO-Topic-search-Part-2#uo-selectignorelist) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uo-selectignorelist) · [日本語](JA-UO-Topic-search-Part-2#uo-selectignorelist) · [한국어](KO-UO-Topic-search-Part-2#uo-selectignorelist)

<a name="uo-selectignorelist-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.SelectIgnoreList(object? list);
```

Schaltet den aktiven benannten Suchfilter um. Es ist sinnvoll, die Ausnahmen zwischen Mining, Sortierung und Targeting zu ändern, ohne die gespeicherten Regeln zu löschen. Dieser Befehl führt nicht die Suche selbst durch.

<a name="uo-selectignorelist-parameter"></a>
### Parameter

- `list` – Beliebiger, nicht leerer Name, zum Beispiel „loot_skip“. Beim Namen wird die Groß-/Kleinschreibung nicht beachtet. Dies ist nicht der Name des Elements, nicht des serial-Containers und nicht der Name von FindList. Auch die leere Zeichenfolge „“ ist hier akzeptabel: benannte Regeln deaktivieren.

<a name="uo-selectignorelist-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Verwendung in einer separaten Zeile ohne var Ergebnis = und ohne Ankreuzen von =true. Der Befehl ändert den lokalen Filter; gibt die Anzahl der Elemente nicht zurück und sendet nichts an den Server.

<a name="uo-selectignorelist-verhalten"></a>
### Verhalten

- Ein nicht vorhandener Name wählt einen leeren Filter aus. Der späte AddIgnoreList mit diesem Namen wird bei den nächsten Suchvorgängen aktiv. Normal Ignore(serial) funktioniert unabhängig von der Auswahl weiterhin.
- Die benannte Liste enthält die Regeln graphic/type + hue, und die reguläre Ignore enthält die spezifischen serial. Dabei handelt es sich um verschiedene Filter: Sie werden kombiniert, wenn die Suche sie unterstützt. Objekte bleiben sichtbar und für direkte UseObject/MoveItem zugänglich; Dies ist kein Hide oder Handlungsverbot.
- Beim Listennamen wird die Groß-/Kleinschreibung nicht beachtet. Randräume werden entfernt. Eine benannte Liste ist aktiv, zunächst standardmäßig. AddIgnoreList wählt es nicht automatisch aus. SelectIgnoreList("") deaktiviert nur den benannten Filter.
- Die Regeln gelten für neue Suchanfragen, einschließlich der hochgeladenen Elemente, NACHDEM sie hinzugefügt wurden. Das bereits empfangene Array und das vorherige Ergebnis FindCount werden erst bei einer erneuten Suche neu berechnet. Wählen Sie keine Liste mit der Regel -1,-1 aus, es sei denn, Sie möchten alles ausschließen.
- Der Filter berücksichtigt FindType/FindTypeEx/FindTypesArrayEx, FindList, FindAtCoord, FindNotoriety, Count/CountEx und erweiterte Auswahlen GetMobiles, GetWorldItems, UseType, WaitTarget, Attack/AttackNearest/FindMan. includeIgnored=true, sofern vorhanden, umgeht sowohl serial als auch type/hue. Die vollständige Aufzählung GetContent/GetEquipment, GetWorldItems() ohne Argumente und die verbale Aufzählung FindMobile(human,near,...) verwenden diese Regeln nicht.
- GetIgnoreList gibt nur explizit hinzugefügtes serial zurück; Die Zeilen der benannten Liste sind in diesem Array nicht enthalten. IgnoreReset löscht den gesamten serial-Filter, IgnoreOff(serial) entfernt eine serial-Ausnahme; Die genannten Regeln bleiben erhalten. ClearIgnoreList() ohne Argumente löscht beide Ansichten.
- Der Status gehört zum allgemeinen Status der Client-Profilskripte. Die Änderung wirkt sich auf andere Skripte mit diesem Status aus. Die Einstellungen sind im gespeicherten Snapshot enthalten. Nach der Änderung der Regeln kann ein anderes Skript bereits eine Suche mit dem zuvor erstellten Snapshot durchführen – bei der nächsten Suche wird das Update angezeigt.
- In einem regulären Client-Host werden diese Statusdaten vom GetPersistentState-Manager übernommen und gelten für Skripte/Chat/Makros derselben Welt/dieselben Profils und gehören nicht zu einem einzigen Skript. Ein anderer Prozess oder ein scheinbar separater InjectionRuntimeState hat einen anderen Zustand. Das Laden/Löschen eines Profils kann es ersetzen; Die gespeicherten serial werden weiterhin mit der geladenen Welt verglichen.

<a name="uo-selectignorelist-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-selectignorelist-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.SelectIgnoreList");
UO.SelectIgnoreList("SORT");
```

<a name="uo-selectignorelist-1-sortiermodus-wechseln--direktskript"></a>
#### 1. Sortiermodus wechseln – Direktskript

**Parameter und Ablauf:**

- SORT und sort sind eine Liste. Die Suche wählt das erste zulässige Rucksackobjekt aus; Durch das Speichern des Namens wird dieser nicht übertragen.

```csharp
UO.AddIgnoreList("sort", 0x0EED);
UO.SelectIgnoreList("SORT");
var item = UO.FindType(-1, -1, "backpack");
if (Truth(item != ""))
{
    UO.AddObject("sort_candidate", item);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-selectignorelist-2-regeln-deaktivieren-type-speichern-der-sätze-selbst--skriptfunktion"></a>
#### 2. Regeln deaktivieren type, Speichern der Sätze selbst – Skriptfunktion

**Parameter und Ablauf:**

- Eine leere Zeile deaktiviert nur den benannten Filter. Um es später wiederherzustellen, übergeben Sie den eingestellten Namen erneut.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SelectIgnoreList("");
    var gold = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(gold != ""))
    {
        UO.AddObject("gold_candidate", gold);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-selectignorelist-3-bereiten-sie-einen-filter-vor-nachdem-sie-einen-namen-ausgewählt-haben--skriptklasse"></a>
#### 3. Bereiten Sie einen Filter vor, nachdem Sie einen Namen ausgewählt haben – Skriptklasse

**Parameter und Ablauf:**

- Bevor die Regel später hinzugefügt wird, ist sie leer. Einmal hinzugefügt, besteht kein Goldstapel die nächste Suche, auch wenn er gerade erst aufgetaucht ist.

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
        UO.SelectIgnoreList("later");
        UO.AddIgnoreList("later", 0x0EED);
        var item = UO.FindType(0x0EED, -1, "ground");
        if (Truth(item == ""))
        {
            UO.Print("Gold is excluded by the selected rule");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-selectignorelist-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-selectignorelist-uoselectignorelistlist--uoselectignorelistany"></a>
#### `UO.SelectIgnoreList(list)` — `UO.SelectIgnoreList(Any)`

**Parameter:** `list` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-7#helper-7c2cd0ef9771fda9).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](DE-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "selectignorelist": state.SelectedIgnoreList = Text(0).Trim(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setbadlocation"></a>
## UO.SetBadLocation

[Українська](UO-Topic-search-Part-2#uo-setbadlocation) · [Русский](RU-UO-Topic-search-Part-2#uo-setbadlocation) · [English](EN-UO-Topic-search-Part-2#uo-setbadlocation) · [Deutsch](DE-UO-Topic-search-Part-2#uo-setbadlocation) · [Français](FR-UO-Topic-search-Part-2#uo-setbadlocation) · [Italiano](IT-UO-Topic-search-Part-2#uo-setbadlocation) · [Español](ES-UO-Topic-search-Part-2#uo-setbadlocation) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uo-setbadlocation) · [日本語](JA-UO-Topic-search-Part-2#uo-setbadlocation) · [한국어](KO-UO-Topic-search-Part-2#uo-setbadlocation)

<a name="uo-setbadlocation-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.SetBadLocation(object? x, object? y);
```

Fügt X/Y zur Liste der verbotenen Zellen für die folgenden Routen MoveXY, NewMoveXY, MoveXYZ, PMove hinzu und fordert GetPathArray/GetPathArray3D an.

<a name="uo-setbadlocation-parameter"></a>
### Parameter

- `x` – Welt X der ausgeschlossenen Zelle.
- `y` – Welt Y der ausgeschlossenen Zelle.

<a name="uo-setbadlocation-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert. Rufen Sie eine separate Leitung an; es ist nicht true/false oder die Anzahl der Schritte.

<a name="uo-setbadlocation-verhalten"></a>
### Verhalten

- Der Schlüssel besteht aus X/Y, keiner Karte und Z. Die Koordinaten müssen Ganzzahlen innerhalb von 0..65535 sein; Das Verlassen des Bereichs führt zu einem Skriptfehler.
- Verbote gelten für die Laufzeit des aufrufenden Skripts. Die neue Route oder Anfrage erhält einen Snapshot davon. Eine bereits laufende Route speichert ihren Snapshot inklusive interner Neuberechnung. Starten Sie nach dem Ändern der Liste eine neue Route.
- Dies ist keine Kartenänderung: Normale manuelle Bewegungen und andere Laufzeitrouten erhalten dieses Verbot nicht. Sie können den ursprünglichen Platz verlassen, auch wenn dieser als verboten markiert ist.
- In einem regulären Client-Host werden diese Statusdaten vom GetPersistentState-Manager übernommen und gelten für Skripte/Chat/Makros derselben Welt/dieselben Profils und gehören nicht zu einem einzigen Skript. Ein anderer Prozess oder ein scheinbar separater InjectionRuntimeState hat einen anderen Zustand. Das Laden/Löschen eines Profils kann es ersetzen; Die gespeicherten serial werden weiterhin mit der geladenen Welt verglichen.

<a name="uo-setbadlocation-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-setbadlocation-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.SetBadLocation");
UO.SetBadLocation(UO.GetX() + 1, UO.GetY());
```

<a name="uo-setbadlocation-1-benachbarte-zelle-von-der-berechnung-ausschließen--direktes-skript"></a>
#### 1. Benachbarte Zelle von der Berechnung ausschließen – direktes Skript

**Parameter und Ablauf:**

- X/Y – Zelle östlich des Zeichens.
- Wenn eine Durchquerung möglich ist, wird ein anderer vollständiger Pfad zurückgegeben. Der Charakter bewegt sich nicht.

```csharp
UO.SetBadLocation(UO.GetX() + 1, UO.GetY());
var path = UO.GetPathArray(UO.GetX() + 3, UO.GetY(), true, 0);
UO.Print(Convert.ToString(ArrayLength(path)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-setbadlocation-2-zwei-zellen-hinzufügen--skriptfunktion"></a>
#### 2. Zwei Zellen hinzufügen – Skriptfunktion

**Parameter und Ablauf:**

- Jeder Aufruf fügt ein X/Y-Paar hinzu.
- Die Wiederholung eines Paares führt nicht zu einem zweiten separaten Verbot; Z ist kein Parameter.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetBadLocation(1445, 1690);
    UO.SetBadLocation(1445, 1691);
    return null;
}
```

<a name="uo-setbadlocation-3-setzen-sie-ein-bekanntes-hindernis-in-eine-angrenzende-zelle--szenarioklasse"></a>
#### 3. Setzen Sie ein bekanntes Hindernis in eine angrenzende Zelle – Szenarioklasse

**Parameter und Ablauf:**

- Ersetzen Sie die Koordinaten durch eine wirklich unpassierbare Zelle. Der Befehl richtet lokale Routendaten ein und erstellt kein Objekt in der Welt.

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
        int x = UO.GetX() + 1;
        int y = UO.GetY();
        UO.SetBadLocation(x, y);
        UO.Print($"Marked known blocked location: {x},{y}");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setbadlocation-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-setbadlocation-uosetbadlocationx-y--uosetbadlocationanyany"></a>
#### `UO.SetBadLocation(x, y)` — `UO.SetBadLocation(Any,Any)`

**Parameter:** `x` (Any), `y` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-1#helper-1f983c64867d67ed).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "setbadlocation":

                {

                    int x = Arg(0), y = Arg(1);

                    if (x < 0 || x > ushort.MaxValue || y < 0 || y > ushort.MaxValue)

                        throw new NativeSubrutineException("UO.SetBadLocation requires world X/Y in 0..65535.");

                    state.BadLocations.Add(x + "," + y);

                    return InjectionValue.Unit;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setbadobject"></a>
## UO.SetBadObject

[Українська](UO-Topic-search-Part-2#uo-setbadobject) · [Русский](RU-UO-Topic-search-Part-2#uo-setbadobject) · [English](EN-UO-Topic-search-Part-2#uo-setbadobject) · [Deutsch](DE-UO-Topic-search-Part-2#uo-setbadobject) · [Français](FR-UO-Topic-search-Part-2#uo-setbadobject) · [Italiano](IT-UO-Topic-search-Part-2#uo-setbadobject) · [Español](ES-UO-Topic-search-Part-2#uo-setbadobject) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uo-setbadobject) · [日本語](JA-UO-Topic-search-Part-2#uo-setbadobject) · [한국어](KO-UO-Topic-search-Part-2#uo-setbadobject)

<a name="uo-setbadobject-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.SetBadObject(object? objType, object? color, object? radius);
```

Schließt die folgenden Routen aus und fragt die Pfade von Zellen um geladene Weltobjekte ab, die von graphic und hue ausgewählt wurden.

<a name="uo-setbadobject-parameter"></a>
### Parameter

- `objType` – Grafik/type des Artikels, 0..65535. 0xFFFF oder -1 erlaubt jeden Typ. Dies ist keine serial-spezifische Instanz.
- `color` – Farbton des Artikels, 0..65535. 0xFFFF oder -1 erlaubt jede Farbe; 0 bedeutet genau hue 0.
- `radius` – Radius in Zellen, 0..255 einschließlich. 0 schließt eine Elementzelle aus. R schließt das Quadrat max(abs(dx),abs(dy)) <= R um es herum aus, einschließlich der diagonalen Zellen.

<a name="uo-setbadobject-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert. Rufen Sie eine separate Leitung an; es ist nicht true/false oder die Anzahl der Schritte.

<a name="uo-setbadobject-verhalten"></a>
### Verhalten

- Parameter sind erforderlich. Ein ungeeigneter Bereich führt eher zu einem Skriptfehler als zu einer stillen Abschneidung der Zahl.
- Die Regeln werden in der aktuellen Laufzeit akkumuliert. Matching-Regeln werden kombiniert: Der größte Radius wird auf ein Element angewendet. ClearBadObjectList entfernt alle diese Regeln.
- Geladene dynamische Elemente mit Container=0 werden berücksichtigt, einschließlich für den Kunden zugänglicher Türen. Elemente in Containern, NPC und Kartenstatik werden von diesem Filter nicht ausgewählt. Für Zeichen verwenden Sie avoidMobiles, für einzelne Zellen verwenden Sie SetBadLocation.
- Wenn Sie MoveXY/NewMoveXY/MoveXYZ/PMove oder GetPathArray/GetPathArray3D starten, wird eine Momentaufnahme der Regeln und Positionen der Elemente erstellt. Weitere Änderungen an der Welt und der Liste ändern diesen Schnappschuss nicht; Ein neuer Start erhält neue Daten.
- Der Filter sendet nichts an den Server, zwingt den geschlossenen Container nicht zum Laden von Inhalten und verändert die manuelle Bewegung nicht. Für X/Y-Regeln gibt es keine separate Z-Grenze.
- In einem regulären Client-Host werden diese Statusdaten vom GetPersistentState-Manager übernommen und gelten für Skripte/Chat/Makros derselben Welt/dieselben Profils und gehören nicht zu einem einzigen Skript. Ein anderer Prozess oder ein scheinbar separater InjectionRuntimeState hat einen anderen Zustand. Das Laden/Löschen eines Profils kann es ersetzen; Die gespeicherten serial werden weiterhin mit der geladenen Welt verglichen.

<a name="uo-setbadobject-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-setbadobject-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.SetBadObject");
UO.SetBadObject(0x398C, 0xFFFF, 1);
```

<a name="uo-setbadobject-1-objekte-eines-bestimmten-typs-umgehen--direktes-skript"></a>
#### 1. Objekte eines bestimmten Typs umgehen – direktes Skript

**Parameter und Ablauf:**

- ObjType=0x398C – Beispiel graphic: Ersetzen Sie es durch die Art des Hindernisses auf Ihrem Server. Color=0xFFFF wählt eine beliebige Farbe aus; Radius=1 eliminiert ein 3×3-Quadrat um jedes passende Element.
- NewMoveXY geht fünf Zellen nach Osten, mit exaktem X/Y, zu Fuß, ohne Rückruf und mit Timeout=5000 ms. ok=1 bedeutet das Erreichen des Ziels; 0 bestätigt den Bypass nicht.

```csharp
UO.SetBadObject(0x398C, 0xFFFF, 1);
var ok = UO.NewMoveXY(UO.GetX() + 5, UO.GetY(), true, 0, false, 0, 5000);
UO.Print(Convert.ToString(ok));
```

<a name="uo-setbadobject-2-pfad-mit-exakter-farbe-ohne-bewegung-prüfen--script-funktion"></a>
#### 2. Pfad mit exakter Farbe ohne Bewegung prüfen – Script-Funktion

**Parameter und Ablauf:**

- Color=0x0044 wählt nur hue aus und Radius=0 schließt nur die Zelle aus, die vom Element belegt ist. ClearBadObjectList entfernt die vorherigen Typ- und Farbregeln.
- GetPathArray gibt die Einträge [x,y,z] zurück, einschließlich des Ursprungs. Ein leeres Array bedeutet, dass angesichts der aktuellen Einschränkungen kein vollständiger Pfad vorhanden ist. Der Charakter bleibt an Ort und Stelle.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClearBadObjectList();
    UO.SetBadObject(0x398C, 0x0044, 0);
    var path = UO.GetPathArray(UO.GetX() + 4, UO.GetY(), true, 0);
    UO.Print("Path records: " + Convert.ToString(ArrayLength(path)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-setbadobject-3-zellen-aller-objekte-in-der-welt-skriptklasse-vorübergehend-ausschließen"></a>
#### 3. Zellen aller Objekte in der Welt-Skriptklasse vorübergehend ausschließen

**Parameter und Ablauf:**

- ObjType=-1 und Color=-1 sind beide Platzhalter. Radius=0 schließt die Zellen aller geladenen Weltgegenstände aus, nicht jedoch NPC oder den Inhalt der Taschen.
- Die Bereinigung gilt für zukünftige Anfragen. Der bereits empfangene Pfad wird gespeichert; Dies ist ein Array von Koordinaten, keine aktive Route.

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
        UO.SetBadObject(-1, -1, 0);
        var path = UO.GetPathArray(UO.GetX() + 2, UO.GetY(), true, 0);
        UO.ClearBadObjectList();
        UO.Print(Convert.ToString(ArrayLength(path)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setbadobject-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-setbadobject-uosetbadobjectobjtype-color-radius--uosetbadobjectanyanyany"></a>
#### `UO.SetBadObject(objType, color, radius)` — `UO.SetBadObject(Any,Any,Any)`

**Parameter:** `objType` (Any), `color` (Any), `radius` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-C#helper-c95131d0d6e60f0d).
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "setbadobject":

                {

                    int type = ResolveType(arguments[0]), hue = Arg(1), radius = Arg(2);

                    if (type < -1 || type > ushort.MaxValue || hue < -1 || hue > ushort.MaxValue || radius < 0 || radius > byte.MaxValue)

                        throw new NativeSubrutineException("UO.SetBadObject requires type/color 0..65535 (or -1) and radius 0..255.");

                    state.BadObjects.Add(type + "," + hue + "," + radius);

                    return InjectionValue.Unit;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
