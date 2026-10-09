# UO.Alarm

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Gibt das Wort Alarm im lokalen Syslog ClassicUO aus. Wird als Hinweis zum Eintreten einer Bedingung im Skript verwendet.

## Genaue Syntax

```text
UO.Alarm() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit – kein Wert. In einer separaten Zeile ausführen. Dies ist weder Boolean noch eine Bestätigung, dass der Benutzer die Nachricht gesehen hat.

## Verhalten

- Es wird nur die Form UO.Alarm() ohne Parameter registriert. Für Ihren eigenen Text verwenden Sie UO.Print(text).
- Der Befehl spielt keinen Ton ab, blinkt kein Symbol und aktiviert kein Fenster. Die Nachricht bleibt lokal: Sie wird nicht an den Spielchat gesendet.

### Interne Funktionen: Ausführungssequenz

Die Implementierung dieser Engine wird im Folgenden beschrieben. Interne Methodennamen sind keine zusätzlichen BASIC-Befehle.

#### 1. ExecuteClientApiCompatibility

Wählt alarm aus und ruft SystemMessage("Alarm") auf.

SystemMessage sendet einen String an den Client bridge und gibt Unit zurück.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

Überprüfen Sie die verfügbare Registrierungssyntax: Der interne Handler kann das Argument lesen, aber die Form Alarm(text) ist nicht registriert und kann nicht aufgerufen werden.


## Beispiele

### Markiere es im Tagebuch

```vb
# Markiere es im Tagebuch
#
# Gibt das Wort Alarm im lokalen Syslog ClassicUO aus. Wird als Hinweis zum Eintreten einer
# Bedingung im Skript verwendet.
#
# Unit – kein Wert. In einer separaten Zeile ausführen. Dies ist weder Boolean noch eine
# Bestätigung, dass der Benutzer die Nachricht gesehen hat.

SUB Main()
    # Es gibt keine Parameter; Das Wort Alarm erscheint im Systemprotokoll.

    # Es gibt keine Parameter; Das Wort Alarm erscheint im Systemprotokoll.
    UO.Alarm()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Es gibt keine Parameter; Das Wort Alarm erscheint im Systemprotokoll.

### Warnen Sie, wenn die Gesundheit niedrig ist

```vb
# Warnen Sie, wenn die Gesundheit niedrig ist
#
# Gibt das Wort Alarm im lokalen Syslog ClassicUO aus. Wird als Hinweis zum Eintreten einer
# Bedingung im Skript verwendet.
#
# Unit – kein Wert. In einer separaten Zeile ausführen. Dies ist weder Boolean noch eine
# Bestätigung, dass der Benutzer die Nachricht gesehen hat.

SUB Main()
    # Alarm verfügt über keinen Textparameter. Life gibt die Zahl HP zurück; Print fügt eine klare
    # Beschreibung des Grundes hinzu.

    # Wir vergleichen die aktuelle Gesundheit des Charakters mit dem Schwellenwert 30 HP.
    IF UO.Life() < 30 THEN
        UO.Alarm()
        UO.Print("Health is below 30")
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Alarm verfügt über keinen Textparameter. Life gibt die Zahl HP zurück; Print fügt eine klare Beschreibung des Grundes hinzu.

### Suchergebnis markieren

```vb
# Suchergebnis markieren
#
# Gibt das Wort Alarm im lokalen Syslog ClassicUO aus. Wird als Hinweis zum Eintreten einer
# Bedingung im Skript verwendet.
#
# Unit – kein Wert. In einer separaten Zeile ausführen. Dies ist weder Boolean noch eine
# Bestätigung, dass der Benutzer die Nachricht gesehen hat.

SUB Main()
    # 0x0EED – Goldtyp, -1 – jede Farbe, backpack – Rucksack. Alarm wird nur aufgerufen, wenn serial
    # gefunden wird; Setzen Sie einen solchen Anruf nicht ohne Verzögerung in eine Schleife.

    # 0x0EED – Goldtyp, -1 – jede Farbe, backpack – Rucksack. Alarm wird nur aufgerufen, wenn serial gefunden wird; Setzen Sie einen solchen Anruf nicht ohne Verzögerung in eine Schleife.
    VAR item = UO.FindType(0x0EED, -1, "backpack")
    IF item <> "" THEN
        UO.Alarm()
        UO.Print("Gold stack found: " + CStr(item))
    ELSE
        UO.Print("No gold stack in the loaded backpack")
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 0x0EED – Goldtyp, -1 – jede Farbe, backpack – Rucksack. Alarm wird nur aufgerufen, wenn serial gefunden wird; Setzen Sie einen solchen Anruf nicht ohne Verzögerung in eine Schleife.

---

[ru](API-UO-Alarm) · [en](API-UO-Alarm-en) · [uk](API-UO-Alarm-uk) · [de](API-UO-Alarm-de) · [fr](API-UO-Alarm-fr) · [it](API-UO-Alarm-it) · [es](API-UO-Alarm-es) · [zh-tw](API-UO-Alarm-zh-tw) · [ja](API-UO-Alarm-ja) · [ko](API-UO-Alarm-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
