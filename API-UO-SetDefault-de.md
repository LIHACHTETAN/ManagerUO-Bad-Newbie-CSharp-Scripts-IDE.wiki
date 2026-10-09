# UO.SetDefault

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Speichert den benannten alias serial im Status runtime.

## Genaue Syntax

```text
UO.SetDefault(name:Any, object:Any) -> Unit
```

## Parameter

- `name` — Der Name alias als Text, Groß- und Kleinschreibung wird vom Wörterbuch Objects verarbeitet.
- `object` — Serial/alias über Arg/GetObject. Name und serial folgen in dieser Reihenfolge.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- ExecuteLegacyManualAlias ruft state.Objects.Set(Text(0),Arg(1)) auf. Es gibt keine interaktive Auswahl; Die Existenz von serial ist nicht bestätigt.
- Dadurch wird der Objektname aufgezeichnet, nicht das Profil zurückgesetzt oder alle Einstellungen auf defaults geändert. Bei nachfolgenden Aufrufen wird alias wieder aktiviert.
- Im normalen Clienthost kommen diese Zustandsdaten aus GetPersistentState des Managers und sind für Skripte/Chat/Makros derselben Welt/desselben Profils gemeinsam, nicht privat für ein Skript. Ein anderer Prozess oder ausdrücklich unabhängiger InjectionRuntimeState hat einen anderen Zustand. Profil-Laden/-Bereinigen kann ihn ersetzen; gespeicherte serials müssen im geladenen Weltzustand geprüft werden.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteLegacyManualAlias

Speichert den benannten alias serial im Status runtime.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteLegacyManualAlias`.

Dadurch wird der Objektname aufgezeichnet, nicht das Profil zurückgesetzt oder alle Einstellungen auf defaults geändert. Bei nachfolgenden Aufrufen wird alias wieder aktiviert.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Speichert den benannten alias serial im Status runtime.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Speichert den benannten alias serial im Status runtime.

    # Speichert den benannten alias serial im Status runtime.
    UO.SetDefault("manualObject", UO.Self())
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Speichert den benannten alias serial im Status runtime.

### Explizite Option

```vb
# Explizite Option
#
# Speichert den benannten alias serial im Status runtime.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # ExecuteLegacyManualAlias ruft state.Objects.Set(Text(0),Arg(1)) auf. Interaktive Auswahl
    # nein; die Existenz von serial wird nicht geprüft.

    # ExecuteLegacyManualAlias ruft state.Objects.Set(Text(0),Arg(1)) auf. Es gibt keine interaktive Auswahl; Die Existenz von serial ist nicht bestätigt.
    UO.SetDefault("manualBag", UO.Backpack())
    UO.Print(UO.GetSerial("manualBag"))
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- ExecuteLegacyManualAlias ruft state.Objects.Set(Text(0),Arg(1)) auf. Es gibt keine interaktive Auswahl; Die Existenz von serial ist nicht bestätigt.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Speichert den benannten alias serial im Status runtime.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Dadurch wird der Objektname aufgezeichnet, nicht das Profil zurückgesetzt oder alle Einstellungen auf defaults geändert. Wann
    # Nachfolgende Aufrufe von alias werden wieder aktiviert.

    # Dadurch wird der Objektname aufgezeichnet, nicht das Profil zurückgesetzt oder alle Einstellungen auf defaults geändert. Bei nachfolgenden Aufrufen wird alias wieder aktiviert.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.SetDefault("manualTarget", id)
        UO.Print(UO.GetName("manualTarget"))
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Dadurch wird der Objektname aufgezeichnet, nicht das Profil zurückgesetzt oder alle Einstellungen auf defaults geändert. Bei nachfolgenden Aufrufen wird alias wieder aktiviert.

---

[ru](API-UO-SetDefault) · [en](API-UO-SetDefault-en) · [uk](API-UO-SetDefault-uk) · [de](API-UO-SetDefault-de) · [fr](API-UO-SetDefault-fr) · [it](API-UO-SetDefault-it) · [es](API-UO-SetDefault-es) · [zh-tw](API-UO-SetDefault-zh-tw) · [ja](API-UO-SetDefault-ja) · [ko](API-UO-SetDefault-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
