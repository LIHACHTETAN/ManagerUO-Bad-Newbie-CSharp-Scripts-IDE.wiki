# UO.UnsetCatchBag

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Löscht den Empfangscontainer für Grab.

## Genaue Syntax

```text
UO.UnsetCatchBag() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- ExecuteLegacyManualAlias ruft UnsetReceivingContainer auf; bridge weist ReceivingContainer=0 zu. Der nachfolgende Grab verwendet einen Rucksack. Dies ist keine Beutelentfernung.
- Ändert oder zeigt nur die angegebenen lokalen Daten an. Für diesen Befehl gibt es keine Serverbestätigung.
- Im normalen Clienthost kommen diese Zustandsdaten aus GetPersistentState des Managers und sind für Skripte/Chat/Makros derselben Welt/desselben Profils gemeinsam, nicht privat für ein Skript. Ein anderer Prozess oder ausdrücklich unabhängiger InjectionRuntimeState hat einen anderen Zustand. Profil-Laden/-Bereinigen kann ihn ersetzen; gespeicherte serials müssen im geladenen Weltzustand geprüft werden.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteLegacyManualAlias

Löscht den Empfangscontainer für Grab.

ExecuteLegacyManualAlias ruft UnsetReceivingContainer auf; bridge weist ReceivingContainer=0 zu. Der nachfolgende Grab verwendet einen Rucksack. Dies ist keine Beutelentfernung.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteLegacyManualAlias`.

#### 2. UnsetReceivingContainer

ExecuteLegacyManualAlias ruft UnsetReceivingContainer auf; bridge weist ReceivingContainer=0 zu. Der nachfolgende Grab verwendet einen Rucksack. Dies ist keine Beutelentfernung.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `UnsetReceivingContainer`.

Ändert oder zeigt nur die angegebenen lokalen Daten an. Für diesen Befehl gibt es keine Serverbestätigung.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Löscht den Empfangscontainer für Grab.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Löscht den Empfangscontainer für Grab.

    # Löscht den Empfangscontainer für Grab.
    UO.UnsetCatchBag()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Löscht den Empfangscontainer für Grab.

### Explizite Option

```vb
# Explizite Option
#
# Löscht den Empfangscontainer für Grab.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # ExecuteLegacyManualAlias ruft UnsetReceivingContainer auf; bridge weist zu
    # ReceivingContainer=0. Der nachfolgende Grab verwendet einen Rucksack. Dies ist keine Beutelentfernung.

    # ExecuteLegacyManualAlias ruft UnsetReceivingContainer auf; bridge weist ReceivingContainer=0 zu. Der nachfolgende Grab verwendet einen Rucksack. Dies ist keine Beutelentfernung.
    UO.SetCatchBag("backpack")
    UO.UnsetCatchBag()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- ExecuteLegacyManualAlias ruft UnsetReceivingContainer auf; bridge weist ReceivingContainer=0 zu. Der nachfolgende Grab verwendet einen Rucksack. Dies ist keine Beutelentfernung.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Löscht den Empfangscontainer für Grab.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Ändert oder zeigt nur die angegebenen lokalen Daten an. Serverbestätigung hiervon
    # es gibt kein Team.

    # Ändert oder zeigt nur die angegebenen lokalen Daten an. Für diesen Befehl gibt es keine Serverbestätigung.
    UO.UnsetCatchBag()
    UO.Print(UO.Backpack())
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Ändert oder zeigt nur die angegebenen lokalen Daten an. Für diesen Befehl gibt es keine Serverbestätigung.

---

[ru](API-UO-UnsetCatchBag) · [en](API-UO-UnsetCatchBag-en) · [uk](API-UO-UnsetCatchBag-uk) · [de](API-UO-UnsetCatchBag-de) · [fr](API-UO-UnsetCatchBag-fr) · [it](API-UO-UnsetCatchBag-it) · [es](API-UO-UnsetCatchBag-es) · [zh-tw](API-UO-UnsetCatchBag-zh-tw) · [ja](API-UO-UnsetCatchBag-ja) · [ko](API-UO-UnsetCatchBag-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
