# remain

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Prüft, ob eine vom Logger SetRec für UseRec gespeicherte Aktion vorliegt.

## Genaue Syntax

```text
remain() -> Integer
```

## Parameter

Keine Parameter.

## Rückgabewert

Integer Boolean: 1 – die gespeicherte Aktionszeichenfolge ist nicht leer, 0 – es gibt keinen Datensatz. Hierbei handelt es sich nicht um den Warteschlangenzähler, die Anzahl der verbleibenden Spiele oder die Zeit. Der Aufruf von UseRec verbraucht keinen Datensatz: Nach dem Aufruf von remain bleibt 1 übrig.

## Verhalten

- SetRec löscht den vorherigen Eintrag und ermöglicht die Erfassung des nächsten unterstützten legacy-Befehls. Nach einer Aufnahme wird die Aufnahme deaktiviert; Der Name und die typisierten Argumente der Aktion bleiben erhalten.
- remain liest nur das Vorhandensein eines Datensatzes. Es gibt keinen separaten Namen UO.Remain im Verzeichnis: Rufen Sie remain() auf.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. Remain

Prüft, ob eine vom Logger SetRec für UseRec gespeicherte Aktion vorliegt. SetRec löscht den vorherigen Eintrag und ermöglicht die Erfassung des nächsten unterstützten legacy-Befehls. Nach einer Aufnahme wird die Aufnahme deaktiviert; Der Name und die typisierten Argumente der Aktion bleiben erhalten. remain liest nur das Vorhandensein eines Datensatzes. Es gibt keinen separaten Namen UO.Remain im Verzeichnis: Rufen Sie remain() auf.

```csharp
public int Remain() => UO.RecordedActionRemain();
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; Funktion `Remain`.

Ergebnis des externen Befehls: Integer Boolean: 1 – die gespeicherte Aktionszeile ist nicht leer, 0 – es gibt keinen Datensatz. Hierbei handelt es sich nicht um den Warteschlangenzähler, die Anzahl der verbleibenden Spiele oder die Zeit. Der Aufruf von UseRec verbraucht keinen Datensatz: Nach dem Aufruf von remain bleibt 1 übrig.


## Beispiele

### Verfügbarkeit anzeigen

```vb
# Verfügbarkeit anzeigen
#
# Prüft, ob eine vom Logger SetRec für UseRec gespeicherte Aktion vorliegt.
#
# Integer Boolean: 1 – die gespeicherte Aktionszeichenfolge ist nicht leer, 0 – es gibt keinen
# Datensatz. Hierbei handelt es sich nicht um den Warteschlangenzähler, die Anzahl der
# verbleibenden Spiele oder die Zeit. Der Aufruf von UseRec verbraucht keinen Datensatz: Nach
# dem Aufruf von remain bleibt 1 übrig.

SUB Main()
    # Es gibt keine Argumente; Die gespeicherte Aktion dieses runtime wird überprüft.
    # 1 bedeutet einen nicht leeren Datensatz, 0 bedeutet dessen Abwesenheit.

    # Es gibt keine Argumente; Die gespeicherte Aktion dieses runtime wird überprüft.
    VAR available = remain()
    UO.Print('Recording available 1/0: ' + STR(available))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Es gibt keine Argumente; Die gespeicherte Aktion dieses runtime wird überprüft.
- 1 bedeutet einen nicht leeren Datensatz, 0 bedeutet dessen Abwesenheit.

### Lokale Objektnamenseinstellung aufzeichnen und wiederholen

```vb
# Lokale Objektnamenseinstellung aufzeichnen und wiederholen
#
# Prüft, ob eine vom Logger SetRec für UseRec gespeicherte Aktion vorliegt.
#
# Integer Boolean: 1 – die gespeicherte Aktionszeichenfolge ist nicht leer, 0 – es gibt keinen
# Datensatz. Hierbei handelt es sich nicht um den Warteschlangenzähler, die Anzahl der
# verbleibenden Spiele oder die Zeit. Der Aufruf von UseRec verbraucht keinen Datensatz: Nach
# dem Aufruf von remain bleibt 1 übrig.

SUB Main()
    # SetRec löscht zuerst die alte Aktion. Der nächste SetDefault wird mit dem Namen saved_bag und
    # dem Argument backpack gespeichert.
    # UseRec wiederholt das gespeicherte SetDefault. Die Aufzeichnung bleibt verfügbar; Es handelt
    # sich hierbei nicht um eine Objektübertragung.

    # SetRec löscht zuerst die alte Aktion. Der nächste SetDefault wird mit dem Namen saved_bag und dem Argument backpack gespeichert.
    UO.SetRec()
    UO.SetDefault('saved_bag', 'backpack')
    IF remain() = 1 THEN
        UO.UseRec()
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- SetRec löscht zuerst die alte Aktion. Der nächste SetDefault wird mit dem Namen saved_bag und dem Argument backpack gespeichert.
- UseRec wiederholt das gespeicherte SetDefault. Die Aufzeichnung bleibt verfügbar; Es handelt sich hierbei nicht um eine Objektübertragung.

### Setzen Sie den Datensatz zurück und überprüfen Sie den Status vor der Erfassung

```vb
# Setzen Sie den Datensatz zurück und überprüfen Sie den Status vor der Erfassung
#
# Prüft, ob eine vom Logger SetRec für UseRec gespeicherte Aktion vorliegt.
#
# Integer Boolean: 1 – die gespeicherte Aktionszeichenfolge ist nicht leer, 0 – es gibt keinen
# Datensatz. Hierbei handelt es sich nicht um den Warteschlangenzähler, die Anzahl der
# verbleibenden Spiele oder die Zeit. Der Aufruf von UseRec verbraucht keinen Datensatz: Nach
# dem Aufruf von remain bleibt 1 übrig.

SUB Main()
    # Unmittelbar nach SetRec ist die Eingabezeile leer.
    # available empfängt 0. Der Rekorder bleibt bis zum nächsten kompatiblen legacy-Befehl
    # eingeschaltet; Das Lesen von remain selbst schreibt nichts.

    # Unmittelbar nach SetRec ist die Eingabezeile leer.
    UO.SetRec()
    VAR available = remain()
    UO.Print(STR(available))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Unmittelbar nach SetRec ist die Eingabezeile leer.
- available empfängt 0. Der Rekorder bleibt bis zum nächsten kompatiblen legacy-Befehl eingeschaltet; Das Lesen von remain selbst schreibt nichts.

---

[ru](API-remain) · [en](API-remain-en) · [uk](API-remain-uk) · [de](API-remain-de) · [fr](API-remain-fr) · [it](API-remain-it) · [es](API-remain-es) · [zh-tw](API-remain-zh-tw) · [ja](API-remain-ja) · [ko](API-remain-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
