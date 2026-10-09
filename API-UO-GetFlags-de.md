# UO.GetFlags

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest die Bitmaske Entity.Flags von einem lokal bekannten Objekt.

## Genaue Syntax

```text
UO.GetFlags(id:Any) -> Integer
```

## Parameter

- `id` — Serial-Objekt oder unterstützter Name self/backpack/lasttarget/gespeichertes Objekt; Numerische Zeichenfolgen und 0x-Zeichenfolgen sind von runtime zulässig.

## Rückgabewert

Integer - Original Entity.Flags. Unbekannt/fehlend Entity gibt 0 zurück; es ist eine Maske, kein logisches Ergebnis.

## Verhalten

- GetObject löst den Link auf, dann liest bridge.World.Get Entity.Flags im Spielstream. Ein Nullwert könnte ein Objekt ohne Flags oder ohne Modell bedeuten; Exists trennt diese Fälle. Der Befehl fordert keine Statusaktualisierung an.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. GetFlags

Liest die Bitmaske Entity.Flags von einem lokal bekannten Objekt. Zu diesem Zeitpunkt werden `GetFlags` aufgerufen. GetObject löst den Link auf, dann liest bridge.World.Get Entity.Flags im Spielstream. Ein Nullwert könnte ein Objekt ohne Flags oder ohne Modell bedeuten; Exists trennt diese Fälle. Der Befehl fordert keine Statusaktualisierung an.

```csharp
public int GetFlags(InjectionValue id) => bridge.GetFlags(GetObject(id));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetFlags`.

#### 2. GetFlags

Die `GetFlags`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `Get` aufgerufen.

```csharp
public int GetFlags(int id) => Invoke(() => _world.Get((uint)id) is Entity entity ? (int)entity.Flags : 0);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetFlags`.

Ergebnis des externen Befehls: Integer - Original Entity.Flags. Unbekannt/fehlend Entity gibt 0 zurück; es ist eine Maske, kein logisches Ergebnis.


## Beispiele

### Markiert sich selbst

```vb
# Markiert sich selbst
#
# Liest die Bitmaske Entity.Flags von einem lokal bekannten Objekt.
#
# Integer - Original Entity.Flags. Unbekannt/fehlend Entity gibt 0 zurück; es ist eine Maske,
# kein logisches Ergebnis.

SUB Main()
    # Die Maske des aktuellen Zeichens wird angezeigt.

    # Die Maske des aktuellen Zeichens wird angezeigt.
    VAR flags = UO.GetFlags('self')
    UO.Print(STR(flags))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die Maske des aktuellen Zeichens wird angezeigt.

### Bekannte Zielflaggen

```vb
# Bekannte Zielflaggen
#
# Liest die Bitmaske Entity.Flags von einem lokal bekannten Objekt.
#
# Integer - Original Entity.Flags. Unbekannt/fehlend Entity gibt 0 zurück; es ist eine Maske,
# kein logisches Ergebnis.

SUB Main()
    # Die Exists-Prüfung erkennt das fehlende Modell.

    # Die Exists-Prüfung erkennt das fehlende Modell.
    VAR id = UO.LastTarget()
    IF UO.Exists(id) THEN
        VAR flags = UO.GetFlags(id)
        UO.Print(STR(flags))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die Exists-Prüfung erkennt das fehlende Modell.

### serial fehlt

```vb
# serial fehlt
#
# Liest die Bitmaske Entity.Flags von einem lokal bekannten Objekt.
#
# Integer - Original Entity.Flags. Unbekannt/fehlend Entity gibt 0 zurück; es ist eine Maske,
# kein logisches Ergebnis.

SUB Main()
    # Ein Nullwert serial stimmt normalerweise nicht mit Entity überein und gibt 0 zurück.

    # Ein Nullwert serial stimmt normalerweise nicht mit Entity überein und gibt 0 zurück.
    VAR flags = UO.GetFlags(0)
    UO.Print(STR(flags))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Ein Nullwert serial stimmt normalerweise nicht mit Entity überein und gibt 0 zurück.

---

[ru](API-UO-GetFlags) · [en](API-UO-GetFlags-en) · [uk](API-UO-GetFlags-uk) · [de](API-UO-GetFlags-de) · [fr](API-UO-GetFlags-fr) · [it](API-UO-GetFlags-it) · [es](API-UO-GetFlags-es) · [zh-tw](API-UO-GetFlags-zh-tw) · [ja](API-UO-GetFlags-ja) · [ko](API-UO-GetFlags-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
