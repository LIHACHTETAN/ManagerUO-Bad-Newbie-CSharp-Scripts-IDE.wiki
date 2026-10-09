# UO.CloseClientGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Entfernt den lokalen Server gump, dessen ServerSerial mit dem übergebenen ID übereinstimmt.

## Genaue Syntax

```text
UO.CloseClientGump(ID:Any) -> Unit
```

## Parameter

- `ID` — Integer/numerisch ID gump im Vergleich zu ServerSerial. Dies ist weder ein Listenindex noch local serial.

## Rückgabewert

Unit – Es gibt keinen Rückgabewert.

## Verhalten

- Durchläuft ServerGumpsUnsafe, erstellt einen Schnappschuss aller Übereinstimmungen und ruft Dispose auf. Sendet die 0-Schaltfläche oder das Formularergebnis nicht an den Server. Wenn es keine Übereinstimmungen gibt, ändert sich nichts.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Entfernt den lokalen Server gump, dessen ServerSerial mit dem übergebenen ID übereinstimmt. Zu diesem Zeitpunkt werden `CloseClientGump` aufgerufen. Durchläuft ServerGumpsUnsafe, erstellt einen Schnappschuss aller Übereinstimmungen und ruft Dispose auf. Sendet die 0-Schaltfläche oder das Formularergebnis nicht an den Server. Wenn es keine Übereinstimmungen gibt, ändert sich nichts.

```csharp
case "closeclientgump": bridge.CloseClientGump(Arg(0)); return InjectionValue.Unit;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. CloseClientGump

Die `CloseClientGump`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public void CloseClientGump(int id) => Invoke(() =>
        {
            foreach (Gump gump in ServerGumpsUnsafe().Where(gump => gump.ServerSerial == (uint)id).ToArray())
                gump.Dispose();
        });
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `CloseClientGump`.

Ergebnis des externen Befehls: Unit – kein Rückgabewert.


## Beispiele

### Schließen Sie den ersten gump durch ID

```vb
# Schließen Sie den ersten gump durch ID
#
# Entfernt den lokalen Server gump, dessen ServerSerial mit dem übergebenen ID übereinstimmt.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # GetGumpID bietet server ID; CloseClientGump löscht passende lokale Fenster.

    # GetGumpID bietet server ID; CloseClientGump löscht passende lokale Fenster.
    IF UO.GetGumpsCount() > 0 THEN
        VAR id = UO.GetGumpID(0)
        UO.CloseClientGump(id)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- GetGumpID bietet server ID; CloseClientGump löscht passende lokale Fenster.

### ID aus Variable

```vb
# ID aus Variable
#
# Entfernt den lokalen Server gump, dessen ServerSerial mit dem übergebenen ID übereinstimmt.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Geben Sie ID des gewünschten Servers gump an; Es sind keine Übereinstimmungen akzeptabel.

    # Geben Sie ID des gewünschten Servers gump an; Es sind keine Übereinstimmungen akzeptabel.
    VAR id = 0x12345678
    UO.CloseClientGump(id)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Geben Sie ID des gewünschten Servers gump an; Es sind keine Übereinstimmungen akzeptabel.

### Wieder schließen

```vb
# Wieder schließen
#
# Entfernt den lokalen Server gump, dessen ServerSerial mit dem übergebenen ID übereinstimmt.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Nach dem ersten Dispose wird das Fenster beim zweiten Schließen meist nicht mehr gefunden.

    # Nach dem ersten Dispose wird das Fenster beim zweiten Schließen meist nicht mehr gefunden.
    VAR id = UO.GetGumpID(0)
    IF id <> 0 THEN
        UO.CloseClientGump(id)
        UO.CloseClientGump(id)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Nach dem ersten Dispose wird das Fenster beim zweiten Schließen meist nicht mehr gefunden.

---

[ru](API-UO-CloseClientGump) · [en](API-UO-CloseClientGump-en) · [uk](API-UO-CloseClientGump-uk) · [de](API-UO-CloseClientGump-de) · [fr](API-UO-CloseClientGump-fr) · [it](API-UO-CloseClientGump-it) · [es](API-UO-CloseClientGump-es) · [zh-tw](API-UO-CloseClientGump-zh-tw) · [ja](API-UO-CloseClientGump-ja) · [ko](API-UO-CloseClientGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
