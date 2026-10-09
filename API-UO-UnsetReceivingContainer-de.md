# UO.UnsetReceivingContainer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Löscht den gespeicherten Empfangscontainer.

## Genaue Syntax

```text
UO.UnsetReceivingContainer() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- UnsetReceivingContainer weist ReceivingContainer=0 zu. Der nachfolgende Grab verwendet einen Rucksack ohne expliziten Zweck. Artikel werden nicht übertragen.
- Ändert oder zeigt nur die angegebenen lokalen Daten an. Für diesen Befehl gibt es keine Serverbestätigung.
- Im normalen Clienthost kommen diese Zustandsdaten aus GetPersistentState des Managers und sind für Skripte/Chat/Makros derselben Welt/desselben Profils gemeinsam, nicht privat für ein Skript. Ein anderer Prozess oder ausdrücklich unabhängiger InjectionRuntimeState hat einen anderen Zustand. Profil-Laden/-Bereinigen kann ihn ersetzen; gespeicherte serials müssen im geladenen Weltzustand geprüft werden.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. UnsetReceivingContainer

Löscht den gespeicherten Empfangscontainer.

UnsetReceivingContainer weist ReceivingContainer=0 zu. Der nachfolgende Grab verwendet einen Rucksack ohne expliziten Zweck. Artikel werden nicht übertragen.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `UnsetReceivingContainer`.

#### 2. UnsetReceivingContainer

UnsetReceivingContainer weist ReceivingContainer=0 zu. Der nachfolgende Grab verwendet einen Rucksack ohne expliziten Zweck. Artikel werden nicht übertragen.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `UnsetReceivingContainer`.

Ändert oder zeigt nur die angegebenen lokalen Daten an. Für diesen Befehl gibt es keine Serverbestätigung.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Löscht den gespeicherten Empfangscontainer.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Löscht den gespeicherten Empfangscontainer.

    # Löscht den gespeicherten Empfangscontainer.
    UO.UnsetReceivingContainer()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Löscht den gespeicherten Empfangscontainer.

### Explizite Option

```vb
# Explizite Option
#
# Löscht den gespeicherten Empfangscontainer.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # UnsetReceivingContainer weist ReceivingContainer=0 zu. Nachfolgende Grab ohne explizite
    # Zielort nutzt einen Rucksack. Artikel werden nicht übertragen.

    # UnsetReceivingContainer weist ReceivingContainer=0 zu. Der nachfolgende Grab verwendet einen Rucksack ohne expliziten Zweck. Artikel werden nicht übertragen.
    UO.SetReceivingContainer("backpack")
    UO.UnsetReceivingContainer()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- UnsetReceivingContainer weist ReceivingContainer=0 zu. Der nachfolgende Grab verwendet einen Rucksack ohne expliziten Zweck. Artikel werden nicht übertragen.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Löscht den gespeicherten Empfangscontainer.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Ändert oder zeigt nur die angegebenen lokalen Daten an. Serverbestätigung hiervon
    # es gibt kein Team.

    # Ändert oder zeigt nur die angegebenen lokalen Daten an. Für diesen Befehl gibt es keine Serverbestätigung.
    UO.UnsetReceivingContainer()
    UO.Print(UO.Backpack())
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Ändert oder zeigt nur die angegebenen lokalen Daten an. Für diesen Befehl gibt es keine Serverbestätigung.

---

[ru](API-UO-UnsetReceivingContainer) · [en](API-UO-UnsetReceivingContainer-en) · [uk](API-UO-UnsetReceivingContainer-uk) · [de](API-UO-UnsetReceivingContainer-de) · [fr](API-UO-UnsetReceivingContainer-fr) · [it](API-UO-UnsetReceivingContainer-it) · [es](API-UO-UnsetReceivingContainer-es) · [zh-tw](API-UO-UnsetReceivingContainer-zh-tw) · [ja](API-UO-UnsetReceivingContainer-ja) · [ko](API-UO-UnsetReceivingContainer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
