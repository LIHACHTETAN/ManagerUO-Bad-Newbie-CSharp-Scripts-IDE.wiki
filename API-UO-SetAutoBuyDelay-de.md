# UO.SetAutoBuyDelay

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Legt die automatische Kaufverzögerung fest und speichert das aktuelle Profil.

## Genaue Syntax

```text
UO.SetAutoBuyDelay(Value:Any) -> Unit
```

## Parameter

- `Value` — Erforderliche Anzahl Millisekunden. Ein negativer Wert ist auf 0 begrenzt, ein Wert größer als 65535 ist auf die Zahl 65535 begrenzt. 0 deaktiviert die zusätzliche Verzögerung, deaktiviert jedoch nicht den automatischen Handel selbst.

## Rückgabewert

Unit – kein Rückgabewert. Rufen Sie in einer separaten Leitung auf und lesen Sie dann mit GetAutoBuyDelay() die effektive Einstellung aus. Wenn kein Profil vorhanden ist, speichert setter nichts; getter liefert in diesem Zustand Standard-3-ms.

## Verhalten

- Die Einstellung gilt allgemein für das aktuelle Profil: Änderungen in einem anderen Skript oder UI sind beim nächsten Lesen sichtbar. Null ist eine gültige Einstellung, kein Zeichen fehlender Daten und kein Grund, den alten Skript-Cache zurückzugeben.
- Der Standardwert ist 3 ms. Nach dem Senden eines automatischen Vorgangs legt der Manager die Zeit für den nächsten zulässigen Vorgang fest. Früher eingetroffene Lieferantenlisten werden von diesem Durchlauf nicht verarbeitet; getter löst keine Wartezeit aus und sendet selbst keinen Kauf/Verkauf.
- Dies ist keine Verzögerung gegenüber MassMove, Drag/Drop oder dem manuellen Handel. Der neue Wert wird bei der Planung der nächsten Verzögerung angewendet; das bereits zugeordnete Moment wird nicht neu berechnet.
- Primäre Verzeichnisse:  und 
- Im normalen Clienthost kommen diese Zustandsdaten aus GetPersistentState des Managers und sind für Skripte/Chat/Makros derselben Welt/desselben Profils gemeinsam, nicht privat für ein Skript. Ein anderer Prozess oder ausdrücklich unabhängiger InjectionRuntimeState hat einen anderen Zustand. Profil-Laden/-Bereinigen kann ihn ersetzen; gespeicherte serials müssen im geladenen Weltzustand geprüft werden.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Legt die automatische Kaufverzögerung fest und speichert das aktuelle Profil.

Eingetragene Formulare:
```text
UO.SetAutoBuyDelay(Value:Any) -> Unit
```

Die Einstellung gilt allgemein für das aktuelle Profil: Änderungen in einem anderen Skript oder UI sind beim nächsten Lesen sichtbar. Null ist eine gültige Einstellung, kein Zeichen für fehlende Daten und kein Grund, den alten Skript-Cache zurückzugeben.

Getestetes Fragment C#:
```csharp
case "setautobuydelay":
                    state.AutoBuyDelay = Math.Max(0, Arg(0));
                    bridge.SetAutoBuyDelay(state.AutoBuyDelay);
                    return InjectionValue.Unit;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. SetAutoBuyDelay

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Der Standardwert ist 3 ms. Nach dem Senden einer automatischen Operation legt der Manager die Zeit für die nächste erlaubte Operation fest. Früher eingetroffene Lieferantenlisten werden von diesem Durchlauf nicht verarbeitet; getter löst keine Wartezeit aus und sendet selbst keinen Kauf/Verkauf.

Getestetes Fragment C#:
```csharp
public void SetAutoBuyDelay(int value) => Invoke(() =>
        {
            if (ProfileManager.CurrentProfile == null) return;
            ProfileManager.CurrentProfile.BackNewbieAutoBuyDelay = Math.Clamp(value, 0, ushort.MaxValue);
            ProfileManager.SaveCurrentProfile();
        });
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `SetAutoBuyDelay`.

Unit – kein Rückgabewert. Rufen Sie in einer separaten Leitung auf und lesen Sie dann mit GetAutoBuyDelay() die effektive Einstellung aus. Wenn kein Profil vorhanden ist, speichert setter nichts; getter liefert in diesem Zustand Standard-3-ms.


## Beispiele

### Stellen Sie das Intervall 350 ms ein

```vb
# Stellen Sie das Intervall 350 ms ein
#
# Legt die automatische Kaufverzögerung fest und speichert das aktuelle Profil.
#
# Unit – kein Rückgabewert. Rufen Sie auf einer separaten Leitung an und nutzen Sie dann
# GetAutoBuyDelay() zum Auslesen der aktuellen Einstellung. Wenn kein setter-Profil vorhanden ist, passiert nichts
# spart; getter liefert in diesem Zustand Standard-3-ms.

SUB Main()
    # Value=350 – Millisekunden zwischen zulässigen automatischen Vorgängen.
    # Die Einstellung wird im aktuellen Profil gespeichert und ist für andere Skripte sichtbar.

    UO.SetAutoBuyDelay(350)
    UO.Print(STR(UO.GetAutoBuyDelay()))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Value=350 – Millisekunden zwischen zulässigen automatischen Vorgängen.
- Die Einstellung wird im aktuellen Profil gespeichert und ist für andere Skripte sichtbar.

### Zusätzliche Verzögerung entfernen

```vb
# Zusätzliche Verzögerung entfernen
#
# Legt die automatische Kaufverzögerung fest und speichert das aktuelle Profil.
#
# Unit – kein Rückgabewert. Rufen Sie auf einer separaten Leitung an und nutzen Sie dann
# GetAutoBuyDelay() zum Auslesen der aktuellen Einstellung. Wenn kein setter-Profil vorhanden ist, passiert nichts
# spart; getter liefert in diesem Zustand Standard-3-ms.

SUB Main()
    # Value=0 hat eine eigenständige Bedeutung; wird nicht durch den vorherigen Wert ungleich Null ersetzt.
    # Lediglich die Verzögerung ändert sich. Regeln, Listen und allgemeine automatische Handelsumschaltung werden festgelegt
    # separat.

    UO.SetAutoBuyDelay(0)
    VAR actual = UO.GetAutoBuyDelay()
    IF actual = 0 THEN
        UO.Print('Delay disabled')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Value=0 hat eine eigenständige Bedeutung; wird nicht durch den vorherigen Wert ungleich Null ersetzt.
- Lediglich die Verzögerung ändert sich. Regeln, Listen und eine allgemeine automatische Handelsumschaltung werden separat festgelegt.

### Berechneten Wert anwenden

```vb
# Berechneten Wert anwenden
#
# Legt die automatische Kaufverzögerung fest und speichert das aktuelle Profil.
#
# Unit – kein Rückgabewert. Rufen Sie auf einer separaten Leitung an und nutzen Sie dann
# GetAutoBuyDelay() zum Auslesen der aktuellen Einstellung. Wenn kein setter-Profil vorhanden ist, passiert nichts
# spart; getter liefert in diesem Zustand Standard-3-ms.

SUB Main()
    # requested=70000 überschreitet das Maximum. applied liest das Profil nach den Einschränkungen von setter.
    # Wenn das Profil geladen wird, ist das Ergebnis 65535. Um zur Standardverzögerung zurückzukehren, rufen Sie explizit auf
    # setter mit 3.

    VAR requested = 70000
    UO.SetAutoBuyDelay(requested)
    VAR applied = UO.GetAutoBuyDelay()
    UO.Print('Requested: ' + STR(requested))
    UO.Print('Applied: ' + STR(applied))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- requested=70000 überschreitet das Maximum. applied liest das Profil nach den Einschränkungen von setter.
- Wenn das Profil geladen wird, lautet das Ergebnis 65535. Um zur Standardverzögerung zurückzukehren, rufen Sie setter explizit mit 3 auf.

---

[ru](API-UO-SetAutoBuyDelay) · [en](API-UO-SetAutoBuyDelay-en) · [uk](API-UO-SetAutoBuyDelay-uk) · [de](API-UO-SetAutoBuyDelay-de) · [fr](API-UO-SetAutoBuyDelay-fr) · [it](API-UO-SetAutoBuyDelay-it) · [es](API-UO-SetAutoBuyDelay-es) · [zh-tw](API-UO-SetAutoBuyDelay-zh-tw) · [ja](API-UO-SetAutoBuyDelay-ja) · [ko](API-UO-SetAutoBuyDelay-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
