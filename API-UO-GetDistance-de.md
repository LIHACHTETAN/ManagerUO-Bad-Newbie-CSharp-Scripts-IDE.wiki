# UO.GetDistance

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Misst den Abstand in Zellen basierend auf den maximalen Differenzen X/Y. Dies ist eine geometrische Schätzung ohne Wegfindung.

## Genaue Syntax

```text
UO.GetDistance(ObjID:Any) -> Any
UO.GetDistance(id1:Any, x2:Any, y2:Any) -> Integer
UO.GetDistance(id:Integer) -> Integer
UO.GetDistance(id:String) -> Integer
UO.GetDistance(x1:Integer, y1:Integer, x2:Integer, y2:Integer) -> Integer
UO.GetDistance(x:Integer, y:Integer) -> Integer
```

## Parameter

- `id` — Ein Argument: serial oder der Alias des geladenen Objekts, die Entfernung, die Sie erreichen möchten.
- `ObjID` — Ein Argument: serial oder der Alias des geladenen Objekts, die Entfernung, die Sie erreichen möchten.
- `x` — Zwei Argumente: Weltziel. Der Anfang ist GetX(self), GetY(self).
- `y` — Zwei Argumente: Weltziel. Der Anfang ist GetX(self), GetY(self).
- `id1` — In der Form mit drei Argumenten - serial/Alias des Objekts, dessen Koordinaten als Ursprung dienen.
- `x1` — In Form von vier Argumenten die Ursprungskoordinaten. Für dieses Formular wird kein Objekt benötigt.
- `y1` — In Form von vier Argumenten die Ursprungskoordinaten. Für dieses Formular wird kein Objekt benötigt.
- `x2` — Bei Formularen mit drei/vier Argumenten die Endkoordinaten. Verwechseln Sie sie nicht mit serial des zweiten Objekts.
- `y2` — Bei Formularen mit drei/vier Argumenten die Endkoordinaten. Verwechseln Sie sie nicht mit serial des zweiten Objekts.

## Rückgabewert

Integer - max(abs(x2-x1), abs(y2-y1)): Horizontal, vertikal und diagonal zu einer benachbarten Zelle haben einen Abstand von 1. Z Höhe und Hindernisse werden nicht berücksichtigt. Für den unbekannten serial gibt die Ein-Argument-Form 0 zurück; für ein vorhandenes Objekt ohne Zeichen - 65535. Für das unbekannte id1 verwendet die Drei-Argument-Form (0,0), also überprüfen Sie zuerst Exists(id1).

## Verhalten

- Die Einzelobjektform verwendet das aktuelle Bereichszentrum World.RangeSize und die letzte Position in der Schrittwarteschlange des sich bewegenden Mobs. Während der Fahrt kann das Ergebnis von der Berechnung über GetX/GetY abweichen.
- Koordinatenformulare funktionieren mit übergebenen Zahlen. Für Spielkoordinaten verwenden Sie den Bereich 0..65535; Integer-Extremwerte und Delta-Überlauf sind keine unterstützten Koordinaten.
- Das Team verspricht nicht, dass das Ziel erreichbar sein wird. Zum Verschieben benötigen Sie MoveXY/NewMoveXY und die Überprüfung des Ergebnisses. Wände können den eigentlichen Weg verlängern.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. GetDistance

Misst den Abstand in Zellen basierend auf den maximalen Differenzen X/Y. Dies ist eine geometrische Schätzung ohne Wegfindung. Die Einzelobjektform verwendet das aktuelle Bereichszentrum World.RangeSize und die letzte Position in der Schrittwarteschlange des sich bewegenden Mobs. Während der Fahrt kann das Ergebnis von der Berechnung über GetX/GetY abweichen. Koordinatenformulare funktionieren mit übergebenen Zahlen. Für Spielkoordinaten verwenden Sie den Bereich 0..65535; Extremwerte Integer und Differenzüberlauf sind keine unterstützten Koordinaten. Das Team verspricht nicht, dass das Ziel erreichbar sein wird. Zum Verschieben benötigen Sie MoveXY/NewMoveXY und überprüfen das Ergebnis. Wände können den eigentlichen Weg verlängern.

```csharp
public int GetDistance(string id) => GetDistance(GetObject(id));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetDistance`.

#### 2. GetDistance

Die `GetDistance`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `GetDistance` aufgerufen.

```csharp
public int GetDistance(int id) => bridge.GetDistance(id);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetDistance`.

#### 3. GetDistance

Die `GetDistance`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `GetX` und `GetY` aufgerufen.

```csharp
public int GetDistance(int x, int y) => GetDistance(bridge.GetX(bridge.Self), bridge.GetY(bridge.Self), x, y);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetDistance`.

#### 4. GetDistance

Die `GetDistance`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int GetDistance(int x1, int y1, int x2, int y2)
        {
            int dx = Math.Abs(x1 - x2);
            int dy = Math.Abs(y1 - y2);

            return Math.Max(dx, dy);
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetDistance`.

#### 5. GetDistance

Die `GetDistance`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `GetX` und `GetY` aufgerufen.

```csharp
public int GetDistance(InjectionValue id1, InjectionValue x2, InjectionValue y2)
        {
            var obj1 = GetObject(id1);
            int x1 = bridge.GetX(obj1);
            int y1 = bridge.GetY(obj1);

            return GetDistance(x1, y1, NumberConversions.ToInt(x2), NumberConversions.ToInt(y2));
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetDistance`.

#### 6. GetDistance

Die `GetDistance`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `GetHP`, `GetMaxHP` und `GetNotoriety` aufgerufen.

```csharp
return GetDistance(x1, y1, NumberConversions.ToInt(x2), NumberConversions.ToInt(y2));
        }

        public int GetHP() => GetHP("self");
        public int GetHP(string id) => GetHP(GetObject(id));
        public int GetHP(int id) => bridge.GetHP(id);

        public int GetMaxHP() => GetMaxHP("self");
        public int GetMaxHP(string id) => GetMaxHP(GetObject(id));
        public int GetMaxHP(int id) => bridge.GetMaxHP(id);

        public int GetNotoriety(string id) => GetNotoriety(GetObject(id));
        public int GetNotoriety(int id) => bridge.GetNotoriety(id);

        private string GetInfo(string arg)
        {
            if (arg.Equals("character", StringComparison.Ordinal))
                return GetName("self");
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetDistance`.

#### 7. ExecuteClientApiCompatibility

Die `ExecuteClientApiCompatibility`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `GetDistance` aufgerufen.

```csharp
case "getdistance": return new InjectionValue(bridge.GetDistance(Arg(0)));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 8. GetDistance

Die `GetDistance`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int GetDistance(int id) => WithEntity(id, e => e.Distance);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetDistance`.

#### 9. GetX

Die `GetX`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetX`.

#### 10. GetY

Die `GetY`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetY`.

#### 11. GetHP

Die `GetHP`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int GetHP(int id) => WithEntity(id, e => e.Hits);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetHP`.

#### 12. GetMaxHP

Die `GetMaxHP`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int GetMaxHP(int id) => WithEntity(id, e => e.HitsMax);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetMaxHP`.

#### 13. GetNotoriety

Die `GetNotoriety`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `Get` aufgerufen.

```csharp
public int GetNotoriety(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)m.NotorietyFlag : 0);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetNotoriety`.

Ergebnis des externen Befehls: Integer - max(abs(x2-x1), abs(y2-y1)): Die Horizontale, Vertikale und Diagonale zur Nachbarzelle haben einen Abstand von 1. Z Höhe und Hindernisse werden nicht berücksichtigt. Für den unbekannten serial gibt die Ein-Argument-Form 0 zurück; für ein vorhandenes Objekt ohne Zeichen - 65535. Für das unbekannte id1 verwendet die Drei-Argument-Form (0,0), also überprüfen Sie zuerst Exists(id1).


## Beispiele

### Überprüfen Sie die Entfernung zum Ziel

```vb
# Überprüfen Sie die Entfernung zum Ziel
#
# Misst den Abstand in Zellen basierend auf den maximalen Differenzen X/Y. Dies ist eine
# geometrische Schätzung ohne Wegfindung.
#
# Integer - max(abs(x2-x1), abs(y2-y1)): Horizontal, vertikal und diagonal zu einer benachbarten
# Zelle haben einen Abstand von 1. Z Höhe und Hindernisse werden nicht berücksichtigt. Für den
# unbekannten serial gibt die Ein-Argument-Form 0 zurück; für ein vorhandenes Objekt ohne
# Zeichen - 65535. Für das unbekannte id1 verwendet die Drei-Argument-Form (0,0), also
# überprüfen Sie zuerst Exists(id1).

SUB Main()
    # target - serial, nicht type. Die Exists-Prüfung verhindert, dass der Nullpunkt eines
    # unbekannten Objekts mit einem nahen Ziel verwechselt wird.
    # distance<=2 prüft den Bereich anhand von X/Y. Sichtbarkeit und Passierbarkeit werden separat
    # geprüft.

    # target - serial, nicht type. Die Exists-Prüfung verhindert, dass der Nullpunkt eines unbekannten Objekts mit einem nahen Ziel verwechselt wird.
    VAR target = UO.GetSerial('lasttarget')
    IF UO.Exists(target) THEN
        VAR distance = UO.GetDistance(target)
        IF distance <= 2 THEN
            UO.Print('Target is within two tiles')
        END IF
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- target - serial, nicht type. Die Exists-Prüfung verhindert, dass der Nullpunkt eines unbekannten Objekts mit einem nahen Ziel verwechselt wird.
- distance<=2 prüft den Bereich anhand von X/Y. Sichtbarkeit und Passierbarkeit werden separat geprüft.

### Abstand zwischen zwei Punkten

```vb
# Abstand zwischen zwei Punkten
#
# Misst den Abstand in Zellen basierend auf den maximalen Differenzen X/Y. Dies ist eine
# geometrische Schätzung ohne Wegfindung.
#
# Integer - max(abs(x2-x1), abs(y2-y1)): Horizontal, vertikal und diagonal zu einer benachbarten
# Zelle haben einen Abstand von 1. Z Höhe und Hindernisse werden nicht berücksichtigt. Für den
# unbekannten serial gibt die Ein-Argument-Form 0 zurück; für ein vorhandenes Objekt ohne
# Zeichen - 65535. Für das unbekannte id1 verwendet die Drei-Argument-Form (0,0), also
# überprüfen Sie zuerst Exists(id1).

SUB Main()
    # x1=100, y1=200, x2=103, y2=204. Die Unterschiede sind 3 und 4.
    # Das Ergebnis ist 4, nicht 7 und nicht euklidisches 5.

    # x1=100, y1=200, x2=103, y2=204. Die Unterschiede sind 3 und 4.
    VAR distance = UO.GetDistance(100, 200, 103, 204)
    UO.Print(STR(distance))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- x1=100, y1=200, x2=103, y2=204. Die Unterschiede sind 3 und 4.
- Das Ergebnis ist 4, nicht 7 und nicht euklidisches 5.

### Beginnen Sie mit dem Objekt und Ihrem Charakter

```vb
# Beginnen Sie mit dem Objekt und Ihrem Charakter
#
# Misst den Abstand in Zellen basierend auf den maximalen Differenzen X/Y. Dies ist eine
# geometrische Schätzung ohne Wegfindung.
#
# Integer - max(abs(x2-x1), abs(y2-y1)): Horizontal, vertikal und diagonal zu einer benachbarten
# Zelle haben einen Abstand von 1. Z Höhe und Hindernisse werden nicht berücksichtigt. Für den
# unbekannten serial gibt die Ein-Argument-Form 0 zurück; für ein vorhandenes Objekt ohne
# Zeichen - 65535. Für das unbekannte id1 verwendet die Drei-Argument-Form (0,0), also
# überprüfen Sie zuerst Exists(id1).

SUB Main()
    # Die beiden Argumente x/y verwenden die aktuelle Position von self. Mit den drei Argumenten
    # id1/x2/y2 können Sie das Startobjekt explizit angeben.
    # Bei konstanter Position sind beide Größen gleich 3. Die Koordinaten müssen innerhalb der
    # Grenzen der Karte bleiben.

    # Die beiden Argumente x/y verwenden die aktuelle Position von self. Mit den drei Argumenten id1/x2/y2 können Sie das Startobjekt explizit angeben.
    VAR x = UO.GetX() + 3
    VAR y = UO.GetY() + 1
    VAR fromSelf = UO.GetDistance(x, y)
    VAR fromObject = UO.GetDistance('self', x, y)
    UO.Print(STR(fromSelf) + ' / ' + STR(fromObject))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die beiden Argumente x/y verwenden die aktuelle Position von self. Mit den drei Argumenten id1/x2/y2 können Sie das Startobjekt explizit angeben.
- Bei konstanter Position sind beide Größen gleich 3. Die Koordinaten müssen innerhalb der Grenzen der Karte bleiben.

---

[ru](API-UO-GetDistance) · [en](API-UO-GetDistance-en) · [uk](API-UO-GetDistance-uk) · [de](API-UO-GetDistance-de) · [fr](API-UO-GetDistance-fr) · [it](API-UO-GetDistance-it) · [es](API-UO-GetDistance-es) · [zh-tw](API-UO-GetDistance-zh-tw) · [ja](API-UO-GetDistance-ja) · [ko](API-UO-GetDistance-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
