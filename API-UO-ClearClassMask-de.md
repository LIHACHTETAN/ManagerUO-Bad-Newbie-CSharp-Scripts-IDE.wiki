# UO.ClearClassMask

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Entfernt eine benutzerdefinierte Ausrüstungsregel oder alle Regeln des aktuellen Skripts runtime. Nützlich vor dem Neukonfigurieren von Sätzen oder dem Deaktivieren der temporären Priorität.

## Genaue Syntax

```text
UO.ClearClassMask() -> Integer
UO.ClearClassMask(name:Any) -> Integer
```

## Parameter

- `name` — Optionaler Name, der an SetClassMask übergeben wird. Der Fall ist nicht wichtig. Ohne Argumente werden alle Regeln für diesen runtime gelöscht. Dies ist keine Prioritätszeichenfolge: "mage|tank" ist hier nicht zulässig; Entfernen Sie einzeln oder rufen Sie ohne Argumente auf.

## Rückgabewert

Integer – Anzahl der gelöschten Regeln. Der Name 1 bedeutet gelöscht, 0 – eine solche Regel gab es nicht. Gibt 0..N ohne Argumente zurück, kein boolesches Flag. Vergleichen Sie daher das Gesamtergebnis mit > 0 und nicht mit true.

## Verhalten

- Bricht einen bereits gesendeten Angriff nicht ab und stoppt das Skript nicht. Ändert die Charakterausrüstung nicht.
- Nach dem Löschen bleibt der Name dem nächsten AttackNearest unbekannt. Entfernen Sie es auch aus classMask oder registrieren Sie es erneut; Ein unbekannter Name blockiert jede Auswahl.
- Die runtime anderer Personen und deren Regeln bleiben davon unberührt. Für eine reguläre Suche ohne Klassen verwenden Sie classMask=-1 anstelle des leeren obligatorischen Kleidungssatzes.

### Interne Funktionen: Ausführungssequenz

Die Implementierung dieser Engine wird im Folgenden beschrieben. Interne Methodennamen sind keine zusätzlichen BASIC-Befehle.

#### 1. ClearClassMask

Löscht einen Eintrag oder löscht das gesperrte Wörterbuch dieses runtime.

Gibt die Anzahl der gelöschten Datensätze zurück.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs`; функция `ClearClassMask`.

Eine Momentaufnahme der Regeln einer bereits laufenden Auswahl bleibt unverändert; Beim nächsten Anruf wird ein neuer Satz angezeigt.


## Beispiele

### Entfernen Sie die temporäre Klasse und verwenden Sie die verbleibende Klasse

```vb
SUB Main()
    UO.SetClassMask("временный", 0x13B2)
    UO.SetClassMask("основной", 0x1415)
    UO.ClearClassMask("временный")
    # Die Zeile enthält den gelöschten Namen nicht mehr.
    VAR enemy = UO.AttackNearest(5, 10, -1, 8, true, -1, "основной", true, true)
    IF enemy <> 0 THEN
        UO.AddObject("main_enemy", enemy)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Durch das Entfernen wird weder die Waffe gewechselt noch der Kampf beendet. Es verändert lediglich die weitere Klassifizierung.

### Erstellen Sie alle Regeln für eine andere Aufgabe neu

```vb
SUB Main()
    # Wir löschen nur die alten Regeln dieses runtime und erstellen dann neue.
    UO.SetClassMask("старый_набор", 0x13B2)
    VAR removed = UO.ClearClassMask()
    UO.SetClassMask("новый_набор", 0x0F50)
    VAR enemy = UO.AttackNearest(5, 8, -1, 4, true, -1, "новый_набор", true, true)
    IF enemy <> 0 THEN
        UO.AddObject("new_enemy", enemy)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- removed – Anzahl der gelöschten Regeln. Ein neuer Satz wird im selben runtime erstellt, ohne den Client neu zu starten.

### Setzen Sie die Regeln zurück und gehen Sie zum normalen nächstgelegenen Ziel

```vb
SUB Main()
    # Durch das Zurücksetzen wird der alte Angriff nicht abgebrochen; es beeinflusst zukünftige Entscheidungen.
    UO.SetClassMask("по_одежде", 0x13C4)
    UO.ClearClassMask()
    VAR classes = -1 # Deaktivieren Sie den Bekleidungsfilter explizit.
    VAR enemy = UO.AttackNearest(5, 5, -1, 4, true, -1, classes, true, true)
    IF enemy <> 0 THEN
        UO.AddObject("enemy_without_classes", enemy)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Übergeben Sie nicht den Remote-Namen: Das Ergebnis wäre 0. -1 deaktiviert nur Kleidung; Andere Filter funktionieren weiterhin.

---

[ru](API-UO-ClearClassMask) · [en](API-UO-ClearClassMask-en) · [uk](API-UO-ClearClassMask-uk) · [de](API-UO-ClearClassMask-de) · [fr](API-UO-ClearClassMask-fr) · [it](API-UO-ClearClassMask-it) · [es](API-UO-ClearClassMask-es) · [zh-tw](API-UO-ClearClassMask-zh-tw) · [ja](API-UO-ClearClassMask-ja) · [ko](API-UO-ClearClassMask-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
