# UO.SetReceivingContainer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Gibt den Empfangscontainer für das zukünftige Grab an.

## Genaue Syntax

```text
UO.SetReceivingContainer() -> Unit
UO.SetReceivingContainer(id:Integer) -> Unit
UO.SetReceivingContainer(id:String) -> Unit
```

## Parameter

- `id` — Optional serial/alias. "my"/"backpack" - aktueller Rucksack. Ein positives ID wird ohne Prüfung auf Existenz gespeichert; Das Argument 0/negative/no löscht die Einstellung.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- Die Zeichenfolge GetObject ist zulässig, mit Ausnahme der speziellen Zeichenfolge my/backpack. Bridge.SetReceivingContainer weist State.ReceivingContainer zu. Der Artikel wird durch diesen Aufruf nicht übertragen.
- Nach dem Löschen verwendet Grab einen Rucksack ohne expliziten Zweck. Ein positives ID allein bestätigt nicht, dass der Container geladen ist oder für den Server zugänglich ist.
- Im normalen Clienthost kommen diese Zustandsdaten aus GetPersistentState des Managers und sind für Skripte/Chat/Makros derselben Welt/desselben Profils gemeinsam, nicht privat für ein Skript. Ein anderer Prozess oder ausdrücklich unabhängiger InjectionRuntimeState hat einen anderen Zustand. Profil-Laden/-Bereinigen kann ihn ersetzen; gespeicherte serials müssen im geladenen Weltzustand geprüft werden.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. SetReceivingContainer

Gibt den Empfangscontainer für das zukünftige Grab an.

Die Zeichenfolge GetObject ist zulässig, mit Ausnahme der speziellen Zeichenfolge my/backpack. Bridge.SetReceivingContainer weist State.ReceivingContainer zu. Der Artikel wird durch diesen Aufruf nicht übertragen.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `SetReceivingContainer`.

#### 2. SetReceivingContainer

Die Zeichenfolge GetObject ist zulässig, mit Ausnahme der speziellen Zeichenfolge my/backpack. Bridge.SetReceivingContainer weist State.ReceivingContainer zu. Der Artikel wird durch diesen Aufruf nicht übertragen.

Nach dem Löschen verwendet Grab einen Rucksack ohne expliziten Zweck. Ein positives ID allein bestätigt nicht, dass der Container geladen ist oder für den Server zugänglich ist.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `SetReceivingContainer`.

#### 3. UnsetReceivingContainer

Nach dem Löschen verwendet Grab einen Rucksack ohne expliziten Zweck. Ein positives ID allein bestätigt nicht, dass der Container geladen ist oder für den Server zugänglich ist.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `UnsetReceivingContainer`.

Nach dem Löschen verwendet Grab einen Rucksack ohne expliziten Zweck. Ein positives ID allein bestätigt nicht, dass der Container geladen ist oder für den Server zugänglich ist.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Gibt den Empfangscontainer für das zukünftige Grab an.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Gibt den Empfangscontainer für das zukünftige Grab an.

    # Gibt den Empfangscontainer für das zukünftige Grab an.
    UO.SetReceivingContainer("backpack")
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Gibt den Empfangscontainer für das zukünftige Grab an.

### Explizite Option

```vb
# Explizite Option
#
# Gibt den Empfangscontainer für das zukünftige Grab an.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Die Zeichenfolge GetObject ist zulässig, mit Ausnahme der speziellen Zeichenfolge my/backpack. Bridge.SetReceivingContainer
    # weist State.ReceivingContainer zu. Der Artikel wird durch diesen Aufruf nicht übertragen.

    # Die Zeichenfolge GetObject ist zulässig, mit Ausnahme der speziellen Zeichenfolge my/backpack. Bridge.SetReceivingContainer weist State.ReceivingContainer zu. Der Artikel wird durch diesen Aufruf nicht übertragen.
    UO.SetReceivingContainer()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Die Zeichenfolge GetObject ist zulässig, mit Ausnahme der speziellen Zeichenfolge my/backpack. Bridge.SetReceivingContainer weist State.ReceivingContainer zu. Der Artikel wird durch diesen Aufruf nicht übertragen.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Gibt den Empfangscontainer für das zukünftige Grab an.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Nach dem Löschen verwendet Grab einen Rucksack ohne expliziten Zweck. Positiv ist ID allein nicht
    # bestätigt, dass der Container geladen ist oder für den Server zugänglich ist.

    # Nach dem Löschen verwendet Grab einen Rucksack ohne expliziten Zweck. Ein positives ID allein bestätigt nicht, dass der Container geladen ist oder für den Server zugänglich ist.
    Dim bag = UO.GetSerial("lastcontainer")
    If UO.IsContainer(bag) Then
        UO.SetReceivingContainer(bag)
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Nach dem Löschen verwendet Grab einen Rucksack ohne expliziten Zweck. Ein positives ID allein bestätigt nicht, dass der Container geladen ist oder für den Server zugänglich ist.

---

[ru](API-UO-SetReceivingContainer) · [en](API-UO-SetReceivingContainer-en) · [uk](API-UO-SetReceivingContainer-uk) · [de](API-UO-SetReceivingContainer-de) · [fr](API-UO-SetReceivingContainer-fr) · [it](API-UO-SetReceivingContainer-it) · [es](API-UO-SetReceivingContainer-es) · [zh-tw](API-UO-SetReceivingContainer-zh-tw) · [ja](API-UO-SetReceivingContainer-ja) · [ko](API-UO-SetReceivingContainer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
