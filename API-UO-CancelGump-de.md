# UO.CancelGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Schließt den ausgewählten Server gump über einen kompatiblen Resolver CloseSimpleGump.

## Genaue Syntax

```text
UO.CancelGump() -> Unit
UO.CancelGump(gumpId:Any) -> Unit
```

## Parameter

- `gumpId` — Optionaler Integer/numerischer Wert. Der Resolver sucht zunächst nach einem passenden server/local serial und dann nach dem Index des Servers gump. Ohne Argument wird -1 übergeben und der letzte gump ausgewählt.

## Rückgabewert

Unit – Es gibt keinen Rückgabewert.

## Verhalten

- Ein Argument namens gumpId garantiert nicht, dass nur ID durchsucht wird. CloseGumpUnsafe für Server gump sendet die Schaltfläche 0 und löscht dann das lokale Fenster. Wenn gump nicht gefunden wird, erfolgt keine Aktion. Dies ist weder CancelMenu noch löscht es das ausstehende WaitGump.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteLegacyManualAlias

Schließt den ausgewählten Server gump über einen kompatiblen CloseSimpleGump-Resolver. Zu diesem Zeitpunkt werden `CloseSimpleGump` aufgerufen. Ein Argument namens gumpId garantiert nicht, dass nur ID durchsucht wird. CloseGumpUnsafe für Server gump sendet die Schaltfläche 0 und löscht dann das lokale Fenster. Wenn gump nicht gefunden wird, erfolgt keine Aktion. Dies ist weder CancelMenu noch löscht es das ausstehende WaitGump.

```csharp
case "cancelgump": bridge.CloseSimpleGump(arguments.Length > 0 ? Arg(0) : -1); break;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteLegacyManualAlias`.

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

#### 3. ResolveGumpUnsafe

Die `ResolveGumpUnsafe`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
private Gump ResolveGumpUnsafe(int gumpId)
        {
            List<Gump> gumps = ServerGumpsUnsafe();
            if (gumpId == -1)
            {
                return _selectedServerGump != null && !_selectedServerGump.IsDisposed ? _selectedServerGump : gumps.LastOrDefault();
            }
            return gumps.FirstOrDefault(g => g.LocalSerial == (uint)gumpId || g.ServerSerial == (uint)gumpId)
                ?? (gumpId >= 0 && gumpId < gumps.Count ? gumps[gumpId] : null);
        }
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `ResolveGumpUnsafe`.

#### 4. CloseGumpUnsafe

Die `CloseGumpUnsafe`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
private void CloseGumpUnsafe(Gump gump)
        {
            if (gump?.CanCloseWithRightClick == true)
            {
                gump.Dispose();
                if (ReferenceEquals(_selectedServerGump, gump))
                    _selectedServerGump = null;
            }
        }
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `CloseGumpUnsafe`.

Ergebnis des externen Befehls: Unit – kein Rückgabewert.


## Beispiele

### Letztes gump schließen

```vb
# Letztes gump schließen
#
# Schließt den ausgewählten Server gump über einen kompatiblen Resolver CloseSimpleGump.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Das Formular ohne Argument wählt den letzten verfügbaren Server gump aus.

    # Das Formular ohne Argument wählt den letzten verfügbaren Server gump aus.
    UO.CancelGump()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das Formular ohne Argument wählt den letzten verfügbaren Server gump aus.

### Schließen Sie gump durch bekanntes ID

```vb
# Schließen Sie gump durch bekanntes ID
#
# Schließt den ausgewählten Server gump über einen kompatiblen Resolver CloseSimpleGump.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Es wird der eigentliche ID des ersten gump verwendet; Die Liste kann sich zwischen Anrufen
    # ändern.

    # Es wird der eigentliche ID des ersten gump verwendet; Die Liste kann sich zwischen Anrufen ändern.
    VAR id = UO.GetGumpID(0)
    IF id <> 0 THEN
        UO.CancelGump(id)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Es wird der eigentliche ID des ersten gump verwendet; Die Liste kann sich zwischen Anrufen ändern.

### Expliziter letzter Index

```vb
# Expliziter letzter Index
#
# Schließt den ausgewählten Server gump über einen kompatiblen Resolver CloseSimpleGump.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Der Wert -1 wählt explizit den letzten gump im Resolver aus.

    # Der Wert -1 wählt explizit den letzten gump im Resolver aus.
    UO.CancelGump(-1)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Der Wert -1 wählt explizit den letzten gump im Resolver aus.

---

[ru](API-UO-CancelGump) · [en](API-UO-CancelGump-en) · [uk](API-UO-CancelGump-uk) · [de](API-UO-CancelGump-de) · [fr](API-UO-CancelGump-fr) · [it](API-UO-CancelGump-it) · [es](API-UO-CancelGump-es) · [zh-tw](API-UO-CancelGump-zh-tw) · [ja](API-UO-CancelGump-ja) · [ko](API-UO-CancelGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
