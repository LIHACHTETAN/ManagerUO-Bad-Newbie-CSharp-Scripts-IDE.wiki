# UO.CloseSimpleGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Schließt lokal einen Server-Gump, der durch einen strikten Index geschlossen werden darf.

## Genaue Syntax

```text
UO.CloseSimpleGump(GumpIndex:Any) -> Unit
```

## Parameter

- `GumpIndex` — Obligatorisch Integer ist der Index des aktiven Server-Gumps, von 0 bis GetGumpsCount()-1. Dies ist nicht GumpID/serial. Negative Zahlen und Indizes außerhalb der Liste sind ungültig. Das Öffnen, Schließen und Neuanordnen von Fenstern kann den Index ändern; Bitte überprüfen Sie GetGumpID/GetGumpSerial, bevor Sie fortfahren.

## Rückgabewert

Unit – gibt nichts zurück. Das Ergebnis kann nicht als Bestätigung des Servers oder Boolean interpretiert werden.

## Verhalten

- Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Unterschiedliche Anrufe sehen möglicherweise unterschiedliche Zustände der Liste.
- Ein ungültiger Index und NoClose ändern nichts. Der Befehl sendet die Schaltflächenantwort nicht an den Server. Verwenden Sie für diese Antwort SendGumpSelect.
- Durch das Schließen werden die Liste und die Indizes geändert. Um einen Massenabschluss durchzuführen, durchlaufen Sie die Liste vom letzten Index zum ersten.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Schließt lokal einen Server-Gump, der durch einen strikten Index geschlossen werden darf. Zu diesem Zeitpunkt werden `CloseSimpleGump` aufgerufen. Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Unterschiedliche Anrufe sehen möglicherweise unterschiedliche Zustände der Liste. Ein ungültiger Index und NoClose ändern nichts. Der Befehl sendet die Schaltflächenantwort nicht an den Server. Verwenden Sie für diese Antwort SendGumpSelect. Durch das Schließen werden die Liste und die Indizes geändert. Um einen Massenabschluss durchzuführen, durchlaufen Sie die Liste vom letzten Index zum ersten.

```csharp
case "closesimplegump":
                    if (bridge is IApiGumpAccess gumpAccess) gumpAccess.CloseGumpAtIndex(Arg(0));
                    else bridge.CloseSimpleGump(Arg(0));
                    return InjectionValue.Unit;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. CloseSimpleGump

Die `CloseSimpleGump`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public void CloseSimpleGump(int index) => Invoke(() =>
        {
            Gump gump = ResolveGumpUnsafe(index);
            CloseGumpUnsafe(gump);
        });
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `CloseSimpleGump`.

Ergebnis des externen Befehls: Unit – gibt nichts zurück. Das Ergebnis kann nicht als Bestätigung des Servers oder Boolean interpretiert werden.


## Beispiele

### Schließen Sie das erste Fenster

```vb
# Schließen Sie das erste Fenster
#
# Schließt lokal einen Server-Gump, der durch einen strikten Index geschlossen werden darf.
#
# Unit – gibt nichts zurück. Das Ergebnis kann nicht als Bestätigung des Servers oder Boolean
# interpretiert werden.

SUB Main()
    # 0 ist ein Index, nicht ID. Wenn das Fenster das Schließen verbietet, bleibt es geöffnet.

    # 0 ist ein Index, nicht ID. Wenn das Fenster das Schließen verbietet, bleibt es geöffnet.
    UO.CloseSimpleGump(0)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 0 ist ein Index, nicht ID. Wenn das Fenster das Schließen verbietet, bleibt es geöffnet.

### Schließen Sie alle aktivierten Fenster

```vb
# Schließen Sie alle aktivierten Fenster
#
# Schließt lokal einen Server-Gump, der durch einen strikten Index geschlossen werden darf.
#
# Unit – gibt nichts zurück. Das Ergebnis kann nicht als Bestätigung des Servers oder Boolean
# interpretiert werden.

SUB Main()
    # Durch die umgekehrte Durchquerung werden die Auswirkungen von Indexverschiebungen nach dem
    # Börsenschluss reduziert. Überprüfen Sie beim parallelen Öffnen neuer Fenster die Liste erneut.

    # Durch die umgekehrte Durchquerung werden die Auswirkungen von Indexverschiebungen nach dem Börsenschluss reduziert. Überprüfen Sie beim parallelen Öffnen neuer Fenster die Liste erneut.
    VAR i = UO.GetGumpsCount() - 1
    WHILE i >= 0
        UO.CloseSimpleGump(i)
        i = i - 1
    WEND
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Durch die umgekehrte Durchquerung werden die Auswirkungen von Indexverschiebungen nach dem Börsenschluss reduziert. Überprüfen Sie beim parallelen Öffnen neuer Fenster die Liste erneut.

### Speichern Sie die Informationen vor dem Schließen

```vb
# Speichern Sie die Informationen vor dem Schließen
#
# Schließt lokal einen Server-Gump, der durch einen strikten Index geschlossen werden darf.
#
# Unit – gibt nichts zurück. Das Ergebnis kann nicht als Bestätigung des Servers oder Boolean
# interpretiert werden.

SUB Main()
    # info[1] – GumpID gespeichert. Die Aktion gibt nichts zurück, daher wird das Ergebnis nicht der
    # Variablen zugewiesen.

    # info[1] – GumpID gespeichert. Die Aktion gibt nichts zurück, daher wird das Ergebnis nicht der Variablen zugewiesen.
    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        UO.CloseSimpleGump(0)
        UO.Print(Hex(info[1]))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- info[1] – GumpID gespeichert. Die Aktion gibt nichts zurück, daher wird das Ergebnis nicht der Variablen zugewiesen.

---

[ru](API-UO-CloseSimpleGump) · [en](API-UO-CloseSimpleGump-en) · [uk](API-UO-CloseSimpleGump-uk) · [de](API-UO-CloseSimpleGump-de) · [fr](API-UO-CloseSimpleGump-fr) · [it](API-UO-CloseSimpleGump-it) · [es](API-UO-CloseSimpleGump-es) · [zh-tw](API-UO-CloseSimpleGump-zh-tw) · [ja](API-UO-CloseSimpleGump-ja) · [ko](API-UO-CloseSimpleGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
