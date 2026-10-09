# UO.ShowJournal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Öffnet ein lokales Client-Protokollfenster.

## Genaue Syntax

```text
UO.ShowJournal() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- ShowJournal ruft GameActions.OpenJournal(_world) auf. Die Datensätze werden nicht gelöscht und der Text wird nicht an den Server gesendet.
- Ändert oder zeigt nur die angegebenen lokalen Daten an. Für diesen Befehl gibt es keine Serverbestätigung.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Öffnet ein lokales Client-Protokollfenster.

ShowJournal ruft GameActions.OpenJournal(_world) auf. Die Datensätze werden nicht gelöscht und der Text wird nicht an den Server gesendet.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. ShowJournal

ShowJournal ruft GameActions.OpenJournal(_world) auf. Die Datensätze werden nicht gelöscht und der Text wird nicht an den Server gesendet.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `ShowJournal`.

Ändert oder zeigt nur die angegebenen lokalen Daten an. Für diesen Befehl gibt es keine Serverbestätigung.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Öffnet ein lokales Client-Protokollfenster.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Öffnet ein lokales Client-Protokollfenster.

    # Öffnet ein lokales Client-Protokollfenster.
    UO.ShowJournal()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Öffnet ein lokales Client-Protokollfenster.

### Explizite Option

```vb
# Explizite Option
#
# Öffnet ein lokales Client-Protokollfenster.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # ShowJournal ruft GameActions.OpenJournal(_world) auf. Die Datensätze werden nicht gelöscht und der Text wird nicht an den Server gesendet
    # gesendet wird.

    # ShowJournal ruft GameActions.OpenJournal(_world) auf. Die Datensätze werden nicht gelöscht und der Text wird nicht an den Server gesendet.
    UO.Print("Journal example")
    UO.ShowJournal()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- ShowJournal ruft GameActions.OpenJournal(_world) auf. Die Datensätze werden nicht gelöscht und der Text wird nicht an den Server gesendet.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Öffnet ein lokales Client-Protokollfenster.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Ändert oder zeigt nur die angegebenen lokalen Daten an. Serverbestätigung hiervon
    # es gibt kein Team.

    # Ändert oder zeigt nur die angegebenen lokalen Daten an. Für diesen Befehl gibt es keine Serverbestätigung.
    UO.ShowJournal()
    UO.Print(UO.LineCount())
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Ändert oder zeigt nur die angegebenen lokalen Daten an. Für diesen Befehl gibt es keine Serverbestätigung.

---

[ru](API-UO-ShowJournal) · [en](API-UO-ShowJournal-en) · [uk](API-UO-ShowJournal-uk) · [de](API-UO-ShowJournal-de) · [fr](API-UO-ShowJournal-fr) · [it](API-UO-ShowJournal-it) · [es](API-UO-ShowJournal-es) · [zh-tw](API-UO-ShowJournal-zh-tw) · [ja](API-UO-ShowJournal-ja) · [ko](API-UO-ShowJournal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
