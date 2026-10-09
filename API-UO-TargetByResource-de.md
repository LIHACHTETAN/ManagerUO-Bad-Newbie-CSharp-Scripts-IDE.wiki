# UO.TargetByResource

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Sucht nach einem Element in graphic, bereitet ein bestimmtes Ziel vor und verwendet das gefundene Element.

## Genaue Syntax

```text
UO.TargetByResource(ObjID:Any, Resource:Any) -> Unit
```

## Parameter

- `ObjID` — Serial/ID-Objekt: Integer, numerische/hex-Zeichenfolge oder etablierter Alias, zum Beispiel "lasttarget". Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.
- `Resource` — Graphic/type zu durchsuchendes Element, ResolveType zulässig; Dies ist nicht die Feldnummer resource von Pascal API.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- In dieser Implementierung sucht FindType(ResolveType(Resource), -1, 0, -1, true) nach einem Element. Wenn found != 0, zuerst bridge.WaitTargetObject(ObjID), dann bridge.UseObject(found).
- Es wurde nichts gefunden - nichts ist installiert oder verwendet. Der Befehl sendet kein separates resource-target-Paket; scope=0 wählt Artikel mit RootContainer=Player.Serial aus, einschließlich Inventarinhalt/Ausrüstung; recursive=true wird von bridge übertragen, aber dieser Zweig scope0 selbst verwendet RootContainer.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Sucht nach einem Element in graphic, bereitet ein bestimmtes Ziel vor und verwendet das gefundene Element.

In dieser Implementierung sucht FindType(ResolveType(Resource), -1, 0, -1, true) nach einem Element. Wenn found != 0, zuerst bridge.WaitTargetObject(ObjID), dann bridge.UseObject(found).

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. FindType

In dieser Implementierung sucht FindType(ResolveType(Resource), -1, 0, -1, true) nach einem Element. Wenn found != 0, zuerst bridge.WaitTargetObject(ObjID), dann bridge.UseObject(found).

Es wurde nichts gefunden - nichts ist installiert oder verwendet. Der Befehl sendet kein separates resource-target-Paket; scope=0 wählt Artikel mit RootContainer=Player.Serial aus, einschließlich Inventarinhalt/Ausrüstung; recursive=true wird von bridge übertragen, aber dieser Zweig scope0 selbst verwendet RootContainer.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `FindType`.

#### 3. WaitTargetObject

Es wurde nichts gefunden - nichts ist installiert oder verwendet. Der Befehl sendet kein separates resource-target-Paket; scope=0 wählt Artikel mit RootContainer=Player.Serial aus, einschließlich Inventarinhalt/Ausrüstung; recursive=true wird von bridge übertragen, aber dieser Zweig scope0 selbst verwendet RootContainer.

Es wurde nichts gefunden - nichts ist installiert oder verwendet. Der Befehl sendet kein separates resource-target-Paket; scope=0 wählt Artikel mit RootContainer=Player.Serial aus, einschließlich Inventarinhalt/Ausrüstung; recursive=true wird von bridge übertragen, aber dieser Zweig scope0 selbst verwendet RootContainer.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `WaitTargetObject`.

#### 4. UseObject

Es wurde nichts gefunden - nichts ist installiert oder verwendet. Der Befehl sendet kein separates resource-target-Paket; scope=0 wählt Artikel mit RootContainer=Player.Serial aus, einschließlich Inventarinhalt/Ausrüstung; recursive=true wird von bridge übertragen, aber dieser Zweig scope0 selbst verwendet RootContainer.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `UseObject`.

Es wurde nichts gefunden - nichts ist installiert oder verwendet. Der Befehl sendet kein separates resource-target-Paket; scope=0 wählt Artikel mit RootContainer=Player.Serial aus, einschließlich Inventarinhalt/Ausrüstung; recursive=true wird von bridge übertragen, aber dieser Zweig scope0 selbst verwendet RootContainer.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Sucht nach einem Element in graphic, bereitet ein bestimmtes Ziel vor und verwendet das gefundene Element.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Sucht nach einem Element in graphic, bereitet ein bestimmtes Ziel vor und verwendet das gefundene Element.

    # Sucht nach einem Element in graphic, bereitet ein bestimmtes Ziel vor und verwendet das gefundene Element.
    UO.TargetByResource("self", "0x0E21")
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Sucht nach einem Element in graphic, bereitet ein bestimmtes Ziel vor und verwendet das gefundene Element.

### Explizite Option

```vb
# Explizite Option
#
# Sucht nach einem Element in graphic, bereitet ein bestimmtes Ziel vor und verwendet das gefundene Element.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # In dieser Implementierung sucht FindType(ResolveType(Resource), -1, 0, -1, true) nach einem Artikel. Wenn found !=
    # 0, zuerst bridge.WaitTargetObject(ObjID), dann bridge.UseObject(found).

    # In dieser Implementierung sucht FindType(ResolveType(Resource), -1, 0, -1, true) nach einem Element. Wenn found != 0, zuerst bridge.WaitTargetObject(ObjID), dann bridge.UseObject(found).
    If UO.Exists("lasttarget") Then
        UO.TargetByResource("lasttarget", "0x0E21")
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- In dieser Implementierung sucht FindType(ResolveType(Resource), -1, 0, -1, true) nach einem Element. Wenn found != 0, zuerst bridge.WaitTargetObject(ObjID), dann bridge.UseObject(found).

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Sucht nach einem Element in graphic, bereitet ein bestimmtes Ziel vor und verwendet das gefundene Element.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Es wurde nichts gefunden - nichts ist installiert oder verwendet. Der Befehl sendet kein separates
    # resource-target-Paket; scope=0 wählt Elemente mit RootContainer=Player.Serial aus, einschließlich
    # Inventarinhalt/Ausrüstung; recursive=true wird von bridge übertragen, aber dieser Zweig ist scope0 selbst
    # verwendet RootContainer.

    # Es wurde nichts gefunden - nichts ist installiert oder verwendet. Der Befehl sendet kein separates resource-target-Paket; scope=0 wählt Artikel mit RootContainer=Player.Serial aus, einschließlich Inventarinhalt/Ausrüstung; recursive=true wird von bridge übertragen, aber dieser Zweig scope0 selbst verwendet RootContainer.
    UO.TargetByResource("self", "0x0E21")
    UO.Print(UO.Waiting())
    UO.CancelWaitTarget()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Es wurde nichts gefunden - nichts ist installiert oder verwendet. Der Befehl sendet kein separates resource-target-Paket; scope=0 wählt Artikel mit RootContainer=Player.Serial aus, einschließlich Inventarinhalt/Ausrüstung; recursive=true wird von bridge übertragen, aber dieser Zweig scope0 selbst verwendet RootContainer.

---

[ru](API-UO-TargetByResource) · [en](API-UO-TargetByResource-en) · [uk](API-UO-TargetByResource-uk) · [de](API-UO-TargetByResource-de) · [fr](API-UO-TargetByResource-fr) · [it](API-UO-TargetByResource-it) · [es](API-UO-TargetByResource-es) · [zh-tw](API-UO-TargetByResource-zh-tw) · [ja](API-UO-TargetByResource-ja) · [ko](API-UO-TargetByResource-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
