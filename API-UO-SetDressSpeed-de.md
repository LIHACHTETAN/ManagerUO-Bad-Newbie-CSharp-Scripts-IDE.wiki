# UO.SetDressSpeed

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Legt eine Pause zwischen Aufforderungen zum Umziehen fest.

## Genaue Syntax

```text
UO.SetDressSpeed(delayms:Integer) -> Unit
```

## Parameter

- `delayms` — Integer, Millisekunden. Der Wert ist auf einschließlich 10..10000 begrenzt.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- SetDressSpeed speichert state.DressSpeed = max(10, min(10000, delayms)). Die Operationen gespeicherter Sätze machen sich dies zunutze; Die Geschwindigkeit der vom Server zugelassenen Aktionen ändert sich nicht.
- Ein Wert kleiner als 10 wird zu 10, ein Wert größer als 10000 wird zu 10000. Das Team nimmt keine Gegenstände an oder aus.
- Im normalen Clienthost kommen diese Zustandsdaten aus GetPersistentState des Managers und sind für Skripte/Chat/Makros derselben Welt/desselben Profils gemeinsam, nicht privat für ein Skript. Ein anderer Prozess oder ausdrücklich unabhängiger InjectionRuntimeState hat einen anderen Zustand. Profil-Laden/-Bereinigen kann ihn ersetzen; gespeicherte serials müssen im geladenen Weltzustand geprüft werden.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. SetDressSpeed

Legt eine Pause zwischen Aufforderungen zum Umziehen fest.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `SetDressSpeed`.

Ein Wert kleiner als 10 wird zu 10, ein Wert größer als 10000 wird zu 10000. Das Team nimmt keine Gegenstände an oder aus.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Legt eine Pause zwischen Aufforderungen zum Umziehen fest.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Legt eine Pause zwischen Aufforderungen zum Umziehen fest.

    # Legt eine Pause zwischen Aufforderungen zum Umziehen fest.
    UO.SetDressSpeed(250)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Legt eine Pause zwischen Aufforderungen zum Umziehen fest.

### Explizite Option

```vb
# Explizite Option
#
# Legt eine Pause zwischen Aufforderungen zum Umziehen fest.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # SetDressSpeed speichert state.DressSpeed = max(10, min(10000, delayms)). Das machen sie sich zunutze
    # Operationen gespeicherter Sätze; Die Geschwindigkeit der vom Server zugelassenen Aktionen ändert sich nicht.

    # SetDressSpeed speichert state.DressSpeed = max(10, min(10000, delayms)). Die Operationen gespeicherter Sätze machen sich dies zunutze; Die Geschwindigkeit der vom Server zugelassenen Aktionen ändert sich nicht.
    UO.SetDressSpeed(0)
    UO.Print(UO.DressSpeed())
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- SetDressSpeed speichert state.DressSpeed = max(10, min(10000, delayms)). Die Operationen gespeicherter Sätze machen sich dies zunutze; Die Geschwindigkeit der vom Server zugelassenen Aktionen ändert sich nicht.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Legt eine Pause zwischen Aufforderungen zum Umziehen fest.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Ein Wert kleiner als 10 wird zu 10, ein Wert größer als 10000 wird zu 10000. Das Team legt weder an noch ab
    # Artikel.

    # Ein Wert kleiner als 10 wird zu 10, ein Wert größer als 10000 wird zu 10000. Das Team nimmt keine Gegenstände an oder aus.
    UO.SetDressSpeed(20000)
    UO.Print(UO.DressSpeed())
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Ein Wert kleiner als 10 wird zu 10, ein Wert größer als 10000 wird zu 10000. Das Team nimmt keine Gegenstände an oder aus.

---

[ru](API-UO-SetDressSpeed) · [en](API-UO-SetDressSpeed-en) · [uk](API-UO-SetDressSpeed-uk) · [de](API-UO-SetDressSpeed-de) · [fr](API-UO-SetDressSpeed-fr) · [it](API-UO-SetDressSpeed-it) · [es](API-UO-SetDressSpeed-es) · [zh-tw](API-UO-SetDressSpeed-zh-tw) · [ja](API-UO-SetDressSpeed-ja) · [ko](API-UO-SetDressSpeed-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
