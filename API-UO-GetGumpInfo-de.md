# UO.GetGumpInfo

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest einen konsistenten Schnappschuss eines Server-Gumps und seiner Elemente.

## Genaue Syntax

```text
UO.GetGumpInfo(GumpIndex:Any) -> Array
```

## Parameter

- `GumpIndex` — Erforderlicher Integer: Index ab 0 bis GetGumpsCount()-1, keine Serial und keine GumpID. Negative Indizes und Indizes außerhalb der Liste sind ungültig. Öffnen, Schließen oder Umordnen von Fenstern kann den Index ändern.

## Rückgabewert

Array mit genau fünf Feldern: [0] Integer Serial; [1] Integer GumpID; [2] Array<String> nichtleerer Texte; [3] Array<String> Beschreibungen normaler Schaltflächen; [4] Array<String> aller aktiven Elemente einschließlich verschachtelter Elemente. Ungültige, geschlossene oder ignorierte Gumps liefern []. IDs mit höchstem Bit erscheinen als negative Integer; Hex zeigt die Bits.

## Verhalten

- Alle Daten werden in einer Anfrage im Spielthread kopiert. Spätere Änderungen und das Schließen ändern gespeicherte Arrays nicht. Nur aktive Server-Gumps zählen; lokale Rucksack-, Karten- und Einstellungsfenster sind ausgeschlossen.
- Das BASIC-Array ist kein Pascal-TGumpInfo-Datensatz und kein ursprüngliches Layoutpaket. Beschreibungen enthalten Typ, page, ID, X/Y und Abmessungen. Schaltflächen ergänzen ButtonID, action, toPage und Grafiken; Umschalter checked sowie inactive/active. Text kann Leerzeichen und = enthalten. Optionsfelder stehen in [4], nicht [3].
- AddGumpIgnoreByID/BySerial unterdrücken diesen Abruf im aktuellen Skript; ClearGumpsIgnore hebt den Filter auf. GetGumpsCount bleibt unverändert. Auch vorhandene Gumps können leere Textarrays haben. Arraylängen werden mit GetArrayLength statt Len gelesen.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Gibt eine konsistente Momentaufnahme der Bezeichner und Elemente eines einzelnen Server-Gumps zurück. Zu diesem Zeitpunkt werden `GetGumpId`, `GetGumpSerial`, `GetGumpTextLines`, `GetGumpButtonsDescription`, `GetGumpFullLines` aufgerufen. Der Status von `IgnoredGumpIds`, `IgnoredGumpSerials` wird gelesen oder geändert. Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Unterschiedliche Anrufe sehen möglicherweise unterschiedliche Zustände der Liste. Der gesamte Snapshot wird in einer Game-Thread-Anfrage kopiert. Durch Ändern/Schließen des Fensters nach der Rückkehr wird das gespeicherte Array nicht geändert. Dies ist das Projektformat BASIC API, nicht Pascal TGumpInfo: Benannte Felder Pascal werden nicht unterstützt. Elemente werden durch Zeichenfolgen dargestellt, die die aktuellen Steuerelemente beschreiben, und nicht durch das ursprüngliche Markup-Paket. Die Steuerungsbeschreibung gibt den Typ, die Seite, ID, X/Y und die Abmessungen an. Die Tasten enthalten zusätzlich ButtonID, action, toPage und graphic; Schalter - ID, checked, inactive/active. Texte dürfen Leerzeichen und = enthalten; Die Zeichenfolge kann nicht bedingungslos durch Leerzeichen analysiert werden. AddGumpIgnoreByID/AddGumpIgnoreBySerial verbirgt nur das Ergebnis dieser Lesung im aktuellen Skript; Der ClearGumpsIgnore entfernt diese Filter. GetGumpsCount nimmt nicht ab.

```csharp
case "getgumpinfo":
                {
                    int index = Arg(0);
                    GumpSnapshot snapshot;
                    if (bridge is IApiGumpAccess reader)
                        snapshot = reader.ReadGump(index);
                    else
                    {
                        int id = bridge.GetGumpId(index);
                        snapshot = id == 0 ? null : new GumpSnapshot(bridge.GetGumpSerial(index), id,
                            bridge.GetGumpTextLines(index), bridge.GetGumpButtonsDescription(index), bridge.GetGumpFullLines(index));
                    }
                    if (snapshot == null || state.IgnoredGumpIds.Contains(snapshot.Id)
                        || state.IgnoredGumpSerials.Contains(snapshot.Serial))
                        return new InjectionValue(Array.Empty<InjectionValue>());
                    return new InjectionValue(new[]
                    {
                        new InjectionValue(snapshot.Serial), new InjectionValue(snapshot.Id), StringArray(snapshot.Text),
                        StringArray(snapshot.Buttons), StringArray(snapshot.Controls)
                    });
                }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. StringArray

Die `StringArray`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
private static InjectionValue StringArray(IEnumerable<string> values)
            => new InjectionValue((values ?? Array.Empty<string>()).Select(value => new InjectionValue(value)).ToArray());
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `StringArray`.

#### 3. StringArray

Die `StringArray`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
return StringArray(lines);
        }


        private int GetJournalStartAge(InjectionValue value)
        {
            double raw = value.Kind == InjectionValueKind.Decimal ? value.Decimal : NumberConversions.ToInt(value);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `StringArray`.

#### 4. GetGumpId

Die `GetGumpId`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int GetGumpId(int index) => Invoke(() => (int)(ServerGumpsUnsafe().ElementAtOrDefault(index)?.ServerSerial ?? 0));
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetGumpId`.

#### 5. GetGumpSerial

Die `GetGumpSerial`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int GetGumpSerial(int index) => Invoke(() => (int)(ServerGumpsUnsafe().ElementAtOrDefault(index)?.LocalSerial ?? 0));
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetGumpSerial`.

#### 6. GetGumpTextLines

Die `GetGumpTextLines`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public string[] GetGumpTextLines(int index) => Invoke(() =>
        {
            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index);
            return gump == null ? Array.Empty<string>() : Descendants(gump).Select(GetControlText).Where(text => !string.IsNullOrWhiteSpace(text)).ToArray();
        });
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetGumpTextLines`.

#### 7. GetGumpButtonsDescription

Die `GetGumpButtonsDescription`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public string[] GetGumpButtonsDescription(int index) => Invoke(() =>
        {
            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index);
            return gump == null ? Array.Empty<string>() : Descendants(gump)
                .Where(IsButtonControl).Select(DescribeControl).ToArray();
        });
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetGumpButtonsDescription`.

#### 8. GetGumpFullLines

Die `GetGumpFullLines`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public string[] GetGumpFullLines(int index) => Invoke(() =>
        {
            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index);
            return gump == null ? Array.Empty<string>() : Descendants(gump).Select(DescribeControl).ToArray();
        });
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetGumpFullLines`.

Ergebnis des externen Befehls: Array - genau fünf Elemente: [0] Integer serial; [1] Integer GumpID; [2] Array<String> nicht leere Texte; [3] Array<String> Beschreibungen der regulären Schaltflächen; [4] Array<String> Beschreibungen aller lebenden Elemente, einschließlich verschachtelter Elemente. Ein ungültiger/geschlossener oder von diesem Skript ignorierter Gump erzeugt ein leeres Array []. ID mit dem höchstwertigen Bit wird durch negatives Integer dargestellt. Ein leeres Textarray an sich bedeutet nicht, dass kein Fenster vorhanden ist.


## Beispiele

### Beide IDs lesen

```vb
# Beide IDs lesen
#
# Liest einen konsistenten Schnappschuss eines Server-Gumps und seiner Elemente.
#
# Array mit genau fünf Feldern: [0] Integer Serial; [1] Integer GumpID; [2] Array<String>
# nichtleerer Texte; [3] Array<String> Beschreibungen normaler Schaltflächen; [4] Array<String>
# aller aktiven Elemente einschließlich verschachtelter Elemente. Ungültige, geschlossene oder
# ignorierte Gumps liefern []. IDs mit höchstem Bit erscheinen als negative Integer; Hex zeigt
# die Bits.

SUB Main()
    # 0 wählt den ersten Server-Gump. Vor dem Feldzugriff GetArrayLength(info)=5 prüfen. info[0] ist
    # die Serial und info[1] die GumpID desselben Schnappschusses.

    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        UO.Print('Serial=' + Hex(info[0]))
        UO.Print('GumpID=' + Hex(info[1]))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 0 wählt den ersten Server-Gump. Vor dem Feldzugriff GetArrayLength(info)=5 prüfen. info[0] ist die Serial und info[1] die GumpID desselben Schnappschusses.

### Tatsächliche ButtonIDs auflisten

```vb
# Tatsächliche ButtonIDs auflisten
#
# Liest einen konsistenten Schnappschuss eines Server-Gumps und seiner Elemente.
#
# Array mit genau fünf Feldern: [0] Integer Serial; [1] Integer GumpID; [2] Array<String>
# nichtleerer Texte; [3] Array<String> Beschreibungen normaler Schaltflächen; [4] Array<String>
# aller aktiven Elemente einschließlich verschachtelter Elemente. Ungültige, geschlossene oder
# ignorierte Gumps liefern []. IDs mit höchstem Bit erscheinen als negative Integer; Hex zeigt
# die Bits.

SUB Main()
    # info[3] enthält Schaltflächenbeschreibungen. i ist der Zeilenindex; ButtonID in der
    # Beschreibung ist die ID für die Antwort. Optionsfelder gehören zur vollständigen Elementliste.

    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        VAR buttons = info[3]
        VAR i = 0
        WHILE i < GetArrayLength(buttons)
            UO.Print(buttons[i])
            i = i + 1
        WEND
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- info[3] enthält Schaltflächenbeschreibungen. i ist der Zeilenindex; ButtonID in der Beschreibung ist die ID für die Antwort. Optionsfelder gehören zur vollständigen Elementliste.

### Text vor dem Schließen speichern

```vb
# Text vor dem Schließen speichern
#
# Liest einen konsistenten Schnappschuss eines Server-Gumps und seiner Elemente.
#
# Array mit genau fünf Feldern: [0] Integer Serial; [1] Integer GumpID; [2] Array<String>
# nichtleerer Texte; [3] Array<String> Beschreibungen normaler Schaltflächen; [4] Array<String>
# aller aktiven Elemente einschließlich verschachtelter Elemente. Ungültige, geschlossene oder
# ignorierte Gumps liefern []. IDs mit höchstem Bit erscheinen als negative Integer; Hex zeigt
# die Bits.

SUB Main()
    # info[2] ist eine Textkopie. CloseSimpleGump(0) schließt nur lokal und nur ohne NoClose; kein
    # Rückgabewert. Gespeicherter Text bleibt erhalten. Vor texts[0] die Arraylänge prüfen.

    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        VAR texts = info[2]
        UO.CloseSimpleGump(0)
        IF GetArrayLength(texts) > 0 THEN
            UO.Print(texts[0])
        END IF
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- info[2] ist eine Textkopie. CloseSimpleGump(0) schließt nur lokal und nur ohne NoClose; kein Rückgabewert. Gespeicherter Text bleibt erhalten. Vor texts[0] die Arraylänge prüfen.

---

[ru](API-UO-GetGumpInfo) · [en](API-UO-GetGumpInfo-en) · [uk](API-UO-GetGumpInfo-uk) · [de](API-UO-GetGumpInfo-de) · [fr](API-UO-GetGumpInfo-fr) · [it](API-UO-GetGumpInfo-it) · [es](API-UO-GetGumpInfo-es) · [zh-tw](API-UO-GetGumpInfo-zh-tw) · [ja](API-UO-GetGumpInfo-ja) · [ko](API-UO-GetGumpInfo-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
