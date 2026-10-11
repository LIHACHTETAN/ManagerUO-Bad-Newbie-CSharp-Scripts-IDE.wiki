[Українська](API-UO-UnsetDress) · [Русский](RU-API-UO-UnsetDress) · [English](EN-API-UO-UnsetDress) · [Deutsch](DE-API-UO-UnsetDress) · [Français](FR-API-UO-UnsetDress) · [Italiano](IT-API-UO-UnsetDress) · [Español](ES-API-UO-UnsetDress) · [繁體中文](ZH-TW-API-UO-UnsetDress) · [日本語](JA-API-UO-UnsetDress) · [한국어](KO-API-UO-UnsetDress)

# UO.UnsetDress

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.UnsetDress(object? arg0);
```

Löscht einen Eintrag für ein benanntes Kleidungsstück, ohne die Artikel zu entfernen.

## Parameter

- `name` – String-Name des Sets, z. B. „travel“ oder „battle“. Bei Namen wird die Groß-/Kleinschreibung nicht beachtet. Kleidungsstücke und Waffen werden getrennt aufbewahrt, in beiden ist der gleiche Name erlaubt. Dies ist kein ID-Ding oder Dateiname. Nur SetDress erlaubt das Fehlen eines Namens: Dann wird für DressSavedSet/EquipDressSet ein separater Satz aufgezeichnet.

## Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Ordnen Sie das Ergebnis nicht zu und vergleichen Sie es nicht mit true. Durch das Speichern und Löschen wird der Eintrag verändert, nicht das Gerät.

## Verhalten

- Kleidung: Schichten 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Waffen: nur 1 und 2. Haare, Bart, Rucksack, Tier und Bank sind in diesen Sets nicht enthalten.
- Bestimmte serial bereits geladene Dinge werden in eigenen Ebenen aufgezeichnet. Durch erneutes Speichern desselben Namens wird der Eintrag ersetzt. Auch leere Schichten machen Sinn: Bei der Wiederherstellung wird die entsprechende belegte Schicht in einen eigenen Rucksack freigegeben. Daher entfernt ein gespeicherter, vollständig leerer Satz Dinge aus seinen Ebenen.
- Der Satz wird im Laufzeitzustand gespeichert. Der Aufruf selbst erstellt keine Datei und garantiert nicht, dass der Satz in ein anderes Profil oder eine neue Laufzeit übertragen wird. Speichern Sie zunächst das gewünschte Set im gebrauchten Zustand. Das Laden/Speichern des allgemeinen Zustands des Clients ist ein separater Mechanismus.
- Die Löschung betrifft nur die Eingabe des ausgewählten Namens. Gegenstände bleiben auf dem Charakter, andere Namen und andere Arten von Sets sind davon nicht betroffen. Das erneute Löschen eines fehlenden Eintrags ist akzeptabel. Für UnsetDress und UnsetArm ist ein Name erforderlich.
- [UO.SetDress](DE-API-UO-SetDress) · [UO.Dress](DE-API-UO-Dress) · [UO.DressSavedSet](DE-API-UO-DressSavedSet) · [UO.SetArm](DE-API-UO-SetArm) · [UO.Arm](DE-API-UO-Arm) · [UO.DressSpeed](DE-API-UO-DressSpeed)
- In einem regulären Client-Host werden diese Statusdaten vom GetPersistentState-Manager übernommen und gelten für Skripte/Chat/Makros derselben Welt/dieselben Profils und gehören nicht zu einem einzigen Skript. Ein anderer Prozess oder ein scheinbar separater InjectionRuntimeState hat einen anderen Zustand. Das Laden/Löschen eines Profils kann es ersetzen; Die gespeicherten serial werden weiterhin mit der geladenen Welt verglichen.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Direkte Nutzung – direktes Skript

**Parameter und Ablauf:**

- Nur der angegebene Eintrag wird gelöscht. Kleidung/Waffen können nicht entfernt werden.

```csharp
UO.UnsetDress("travel");
```

### 2. Namen und Abfragemodus – Skriptfunktion

**Parameter und Ablauf:**

- Die Namen Reisen und Kampf werden separat gelöscht. Der gleiche Name eines anderen Satztyps bleibt erhalten.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.UnsetDress("travel");
    UO.UnsetDress("battle");
    return null;
}
```

### 3. Vollständiges Hilfsskript – Skriptklasse

**Parameter und Ablauf:**

- CleanupSets ist eine vollständig deklarierte Prozedur zum Bereinigen zweier Eigennamen. Präfix generiert Eintragsnamen, keine Dateipfade.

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
        CleanupSets("mine_");
        return null;
    }

    void CleanupSets(dynamic prefix)
    {
        UO.UnsetDress(prefix + "travel");
        UO.UnsetDress(prefix + "battle");
    }
}
```
