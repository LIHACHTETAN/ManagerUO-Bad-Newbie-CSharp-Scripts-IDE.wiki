[Українська](API-UO-FindList) · [Русский](RU-API-UO-FindList) · [English](EN-API-UO-FindList) · [Deutsch](DE-API-UO-FindList) · [Français](FR-API-UO-FindList) · [Italiano](IT-API-UO-FindList) · [Español](ES-API-UO-FindList) · [繁體中文](ZH-TW-API-UO-FindList) · [日本語](JA-API-UO-FindList) · [한국어](KO-API-UO-FindList)

# UO.FindList

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
string UO.FindList(object? arg0);
string UO.FindList(object? arg0, object? arg1);
string UO.FindList(object? arg0, object? arg1, object? arg2);
string UO.FindList(object? arg0, object? arg1, object? arg2, object? arg3);
string UO.FindList(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
string UO.FindList(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
string UO.FindList(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

Sucht nach heruntergeladenen Artikeln oder Mobiltelefonen in mehreren type/hue. Gibt das erste serial als Zeichenfolge zurück und speichert das gesamte geordnete Ergebnis für FindItem, FindCount und GetFoundItems.

## Parameter

- `list` – Name der nicht leeren Menge AddFindList; oder ein flaches Array aus numerischen type; oder eine durch |, Komma, Semikolon oder Leerzeichen getrennte Zeichenfolge, z. B. „0x0EED|0x0F7A“. Array-/String-Typen verwenden ein beliebiges hue. [type,hue] Paare innerhalb eines Arrays werden nicht unterstützt; Erstellen Sie für hue eine benannte Menge. Die Reihenfolge der Einträge bestimmt die Priorität. Grafik/type des Artikels entweder body mobile statt seines serial. Typischerweise int 0..65535, einschließlich 0x0EED; -1 oder 0xFFFF bedeutet jedes type bei der Suche. Geben Sie einen Wert pro Eintrag an. Mehrere Typen werden durch separate Aufrufe hinzugefügt.
- `container` – Standard -1: Gegenstände, deren Stammcontainer ein Charakter ist (einschließlich verschachtelter Taschen und Ausrüstung). „my“ = -1. ground, „ground“, UO.Ground(), numerisch 0 oder 1 wählen Sie die Welt aus: Gegenstände am Boden und Mobilgeräte, außer self. „backpack“ oder serial des Containers >1 sucht nur nach direktem Inhalt, ohne Rekursion. Der Objektalias wird in serial aufgelöst; Ein falscher Alias ​​kann 0 ergeben, also überprüfen Sie es im Voraus mit GetSerial.
- `distance` – Nicht negativer Zellradius von max(abs(dx),abs(dy)); diagonal - eine Zelle. Gültig für Suche ground; Der direkte Inhalt des Behälters ist nicht durch die Entfernung begrenzt. Standardmäßig und mit einem negativen Argument wird UO.FindDistance() verwendet. 0 – das gleiche X/Y.
- `notoriety` – Standard – 1, beliebiger Code. Eine einzelne Zahl, die Zeichenfolge „5|6“ oder eine flache Zahlenreihe gibt die zulässigen Mobiltelefoncodes an; Mit diesem Filter werden Artikel ausgeschlossen. Codes: 0 unbekannt, 1 unschuldig, 2 Verbündeter, 3 grau, 4 kriminell, 5 Feind, 6 Mörder, 7 unverwundbar; Die Bedeutung der Beziehung wird vom Server bestimmt. Eine leere Maske /any/-1 ohne spezifische Codes begrenzt nicht. Beim Mischen von Platzhaltern und Codes bleiben die spezifischen Codes eine Einschränkung. Nicht-numerische Token werden neben gültigen ignoriert; Eine Maske nur aus fehlerhaften Token findet nichts.
- `nearest` – Standard false. false/0: Listeneintragspriorität zuerst, dann niedrigere Priorität serial. true/1: Zuerst Distanz, dann Aufnahmepriorität, dann serial. Dies ist eine Bestellung, kein zusätzlicher Filter.
- `maxZ` – Akzeptabler absoluter Unterschied zwischen Z und dem Zeichen, einschließlich. Das Standard- oder negative Argument ist UO.FindVertical(); 0 erlaubt nur das gleiche Z. Für einen expliziten serial-Container >1 nehmen Sie Z des geladenen Containers (wenn keiner vorhanden ist, Z Dinge); für andere Modi – Z Kandidat. Die Koordinaten eines Dinges in Gump entsprechen nicht der Höhe der Welt.
- `includeIgnored` – Standardmäßig sind false: serial von Ignore dieser Laufzeit ausgeschlossen. true/1 bezieht sie nur in diese Suche ein und löscht Ignore nicht.

## Rückgabewert

string: Hex-serial des ersten Ergebnisses (zum Beispiel „0x40000011“) oder die leere Zeichenfolge „“, wenn es keine Übereinstimmungen gibt. Dies ist ID, nicht type, Menge und nicht bool: Prüfergebnis != "", nicht Ergebnis == true. Bei einer normalen, nicht leeren Abfrage speichert FindItem dieselbe ID-Nummer, FindCount() – die Anzahl unterschiedlicher Objekte, GetFoundItems() – ein Array ihrer numerischen serial.

## Verhalten

- 1 bis 7 Positionsargumente; Sie können nur den Schwanz überspringen. Um maxZ anzugeben, übergeben Sie die vorhergehenden Argumente explizit. Die Suche erfolgt synchron basierend auf dem lokal geladenen Zustand: Der Container wird nicht geöffnet, Inhalte werden nicht geladen, die Sichtlinie/Verfügbarkeit wird nicht überprüft und es erfolgt kein Angriff.
- Jedes Objekt wird einmal einbezogen, auch wenn es mehreren Regeln entspricht. Seine Priorität ist der erste übereinstimmende Eintrag. Der unbekannte Name versucht, als Typzeichenfolge analysiert zu werden. unlesbar type/hue führt zu einem Konvertierungsfehler.
- Eine nicht leere Abfrage löscht vorherige FindItem/FindCount/GetFoundItems vor der Auswahl; Keine Übereinstimmungen hinterlassen leere Ergebnisse. Ausnahme: Ein leeres Array oder eine leere String-Liste gibt „“ VOR der Suche zurück und behält die vorherigen Ergebnisse bei. Zählen Sie FindCount nach einem solchen Aufruf nicht als neues Ergebnis.
- Durch das Ändern der Definitionen von AddFindList/ClearFindList/DeleteFindList wird der bereits gefundene Satz nicht geändert. Die andere Suche in dieser Laufzeit ersetzt FindItem und das gesamte Array, also speichern Sie GetFoundItems vor der verschachtelten Suche.
- Definitionen befinden sich im Status der angegebenen Skriptlaufzeit. Eine unabhängige andere Laufzeit verfügt über einen eigenen Satz. Durch das Schließen des IDE-Fensters werden diese Regeln nicht gelöscht. Dies ist keine Einstellungsdatei oder eine Liste globaler Spielobjekte.
- AddFindList hängt den Eintrag am Ende an; Wiederholungen werden nicht gelöscht. Um Ihr Kit erneut bereitzustellen, rufen Sie zunächst ClearFindList("Name") auf. Durch das Ändern von Definitionen werden bereits empfangene FindItem/FindCount/GetFoundItems nicht gelöscht.
- Der Datensatz speichert Textfelder. Das numerische Literal 0x0EED wird als „3821“ gespeichert, die Zeichenfolge „0x0EED“ wird als „0x0EED“ gespeichert. Die Suche wandelt beide Optionen in eine Zahl um und DeleteFindList vergleicht den gespeicherten Text. Verwenden Sie beim Hinzufügen und Löschen dasselbe Formular.
- Der unbekannte Name in FindList ist kein leerer registrierter Satz: Die Engine versucht, ihn als Liste numerischer Typen zu analysieren. Ein nicht numerischer Name verursacht einen Konvertierungsfehler. Erstellen Sie nach dem Löschen des letzten Eintrags einen neuen Satz, bevor Sie nach diesem Namen suchen.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Wählen Sie eine Ressource nach Priorität aus und übertragen Sie einen Stapel – direktes Skript

**Parameter und Ablauf:**

- Bei false hat Gold auch bei größeren Entfernungen Vorrang vor dem zweiten type. Radius 2 und maxZ=5 begrenzen die Kandidaten; Sie garantieren nicht das Recht, die Sache abzuholen.
- Dies ist eine echte Spielaktion: Nur der erste gefundene Gegenstand wird übertragen. Das Ergebnis MoveItem bedeutet nicht, dass der Server den gesamten Umzug bestätigt hat.

```csharp
BuildLoot();
var item = UO.FindList("loot", "ground", 2, -1, false, 5);
if (Truth(item == ""))
{
    return null;
}
var accepted = UO.MoveItem(item, 0, "backpack");
if (Truth(accepted == 0))
{
    UO.Print("Move was not accepted");
}

void BuildLoot()
{
    UO.ClearFindList("loot");
    UO.AddFindList("loot", 0x0EED, -1);
    UO.AddFindList("loot", 0x0F7A, -1);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Speichern Sie die nächstgelegene mobile von zwei Bekanntheits-Skriptfunktionen

**Parameter und Ablauf:**

- Sieben Parameter: zwei body, Welt, Radius 12, Codes 5 oder 6, nächster zuerst, Differenz Z nicht größer als 10, ignoriert ausgeschlossen. Es gibt nur Auswahl und Speicherung; Das angreifende Skript muss separat prüfen, ob geeignete Bedingungen vorliegen.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.FindList("0x0190|0x0191", "ground", 12, "5|6", true, 10, false);
    if (Truth(target != ""))
    {
        UO.AddObject("candidate", target);
        UO.Print("Candidate: " + UO.GetName(target));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Bestände mehrerer Typen aus einem Array zählen – Skriptklasse

**Parameter und Ablauf:**

- Durch die Deklaration der Variablentypen [1] werden in dieser Engine die Indizes 0 und 1 erstellt. Die Einheiten der beiden Typen werden summiert, nicht die Anzahl der Stapel. backpack beschränkt auf direkte Inhalte; Eingelegte Taschen gehören hier nicht zum Lieferumfang.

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
        dynamic[] types = new dynamic[checked((int)(1) + 1)];
        types[0] = 0x0EED;
        types[1] = 0x0F7A;
        var first = UO.FindList(types, "backpack");
        var total = 0;
        if (Truth(first != ""))
        {
            var items = UO.GetFoundItems();
            foreach (var item in items)
            {
                total += UO.FindCount(item);
            }
        }

        if (Truth(total < 100))
        {
            UO.Print("Stock below limit: " + Convert.ToString(total));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
