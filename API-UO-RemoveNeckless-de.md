# UO.RemoveNeckless

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Fordert die Entfernung eines Elements aus der Ebene Neck an.

## Genaue Syntax

```text
UO.RemoveNeckless() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- ExecuteLegacyManualAlias ruft Unequip("Neck") auf. ConvertLayer wählt die numerische Ebene aus, bridge.Unequip fordert die Übertragung zum Rucksack an.
- Das Ergebnis des internen Unequip (1/0) des legacy-Befehls wird verworfen; Rufen Sie auf einer separaten Leitung an. Wenn kein Artikel/Rucksack vorhanden ist, kann die Anfrage möglicherweise nicht ausgeführt werden. Die ObjAtLayer-Prüfung nach dem Aufruf liest nur den lokalen Status.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteLegacyManualAlias

Fordert die Entfernung eines Elements aus der Ebene Neck an.

ExecuteLegacyManualAlias ruft Unequip("Neck") auf. ConvertLayer wählt die numerische Ebene aus, bridge.Unequip fordert die Übertragung zum Rucksack an.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteLegacyManualAlias`.

#### 2. Unequip

ExecuteLegacyManualAlias ruft Unequip("Neck") auf. ConvertLayer wählt die numerische Ebene aus, bridge.Unequip fordert die Übertragung zum Rucksack an.

Das Ergebnis des internen Unequip (1/0) des legacy-Befehls wird verworfen; Rufen Sie auf einer separaten Leitung an. Wenn kein Artikel/Rucksack vorhanden ist, kann die Anfrage möglicherweise nicht ausgeführt werden. Die ObjAtLayer-Prüfung nach dem Aufruf liest nur den lokalen Status.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `Unequip`.

#### 3. Unequip

Das Ergebnis des internen Unequip (1/0) des legacy-Befehls wird verworfen; Rufen Sie auf einer separaten Leitung an. Wenn kein Artikel/Rucksack vorhanden ist, kann die Anfrage möglicherweise nicht ausgeführt werden. Die ObjAtLayer-Prüfung nach dem Aufruf liest nur den lokalen Status.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `Unequip`.

Das Ergebnis des internen Unequip (1/0) des legacy-Befehls wird verworfen; Rufen Sie auf einer separaten Leitung an. Wenn kein Artikel/Rucksack vorhanden ist, kann die Anfrage möglicherweise nicht ausgeführt werden. Die ObjAtLayer-Prüfung nach dem Aufruf liest nur den lokalen Status.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Fordert die Entfernung eines Elements aus der Ebene Neck an.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Fordert die Entfernung eines Elements aus der Ebene Neck an.

    # Fordert die Entfernung eines Elements aus der Ebene Neck an.
    UO.RemoveNeckless()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Fordert die Entfernung eines Elements aus der Ebene Neck an.

### Explizite Option

```vb
# Explizite Option
#
# Fordert die Entfernung eines Elements aus der Ebene Neck an.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # ExecuteLegacyManualAlias ruft Unequip("Neck") auf. ConvertLayer wählt die Zahlenebene aus,
    # bridge.Unequip fordert den Transfer in einen Rucksack an.

    # ExecuteLegacyManualAlias ruft Unequip("Neck") auf. ConvertLayer wählt die numerische Ebene aus, bridge.Unequip fordert die Übertragung zum Rucksack an.
    UO.Print(UO.ObjAtLayer("Neck"))
    UO.RemoveNeckless()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- ExecuteLegacyManualAlias ruft Unequip("Neck") auf. ConvertLayer wählt die numerische Ebene aus, bridge.Unequip fordert die Übertragung zum Rucksack an.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Fordert die Entfernung eines Elements aus der Ebene Neck an.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Das Ergebnis des internen Unequip (1/0) des legacy-Befehls wird verworfen; separat anrufen
    # Linie. Wenn kein Artikel/Rucksack vorhanden ist, kann die Anfrage möglicherweise nicht ausgeführt werden. Überprüfen Sie anschließend ObjAtLayer
    # Der Aufruf liest nur den lokalen Status.

    # Das Ergebnis des internen Unequip (1/0) des legacy-Befehls wird verworfen; Rufen Sie auf einer separaten Leitung an. Wenn kein Artikel/Rucksack vorhanden ist, kann die Anfrage möglicherweise nicht ausgeführt werden. Die ObjAtLayer-Prüfung nach dem Aufruf liest nur den lokalen Status.
    UO.RemoveNeckless()
    UO.Wait(500)
    UO.Print(UO.ObjAtLayer("Neck"))
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Das Ergebnis des internen Unequip (1/0) des legacy-Befehls wird verworfen; Rufen Sie auf einer separaten Leitung an. Wenn kein Artikel/Rucksack vorhanden ist, kann die Anfrage möglicherweise nicht ausgeführt werden. Die ObjAtLayer-Prüfung nach dem Aufruf liest nur den lokalen Status.

---

[ru](API-UO-RemoveNeckless) · [en](API-UO-RemoveNeckless-en) · [uk](API-UO-RemoveNeckless-uk) · [de](API-UO-RemoveNeckless-de) · [fr](API-UO-RemoveNeckless-fr) · [it](API-UO-RemoveNeckless-it) · [es](API-UO-RemoveNeckless-es) · [zh-tw](API-UO-RemoveNeckless-zh-tw) · [ja](API-UO-RemoveNeckless-ja) · [ko](API-UO-RemoveNeckless-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
