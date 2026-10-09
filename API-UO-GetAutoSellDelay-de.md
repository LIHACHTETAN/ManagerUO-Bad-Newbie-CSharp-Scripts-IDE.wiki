# UO.GetAutoSellDelay

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest die aktuelle automatische Verkaufsverzögerung aus dem Kundenprofil.

## Genaue Syntax

```text
UO.GetAutoSellDelay() -> Any
```

## Parameter

Keine Parameter.

## Rückgabewert

Integer – aktuelle Verzögerung in Millisekunden. Die von setter aufgezeichneten Werte sind auf 0…65535 beschränkt. 0 bedeutet keine zusätzliche Verzögerung; Das ist kein Fehler. Wenn kein geladenes Profil vorhanden ist, wird 3 zurückgegeben. Beim Lesen wird weder die Artikelmenge zurückgegeben noch die Transaktion bestätigt.

## Verhalten

- Die Einstellung gilt allgemein für das aktuelle Profil: Änderungen in einem anderen Skript oder UI sind beim nächsten Lesen sichtbar. Null ist eine gültige Einstellung, kein Zeichen fehlender Daten und kein Grund, den alten Skript-Cache zurückzugeben.
- Der Standardwert ist 3 ms. Nach dem Senden eines automatischen Vorgangs legt der Manager die Zeit für den nächsten zulässigen Vorgang fest. Früher eingetroffene Lieferantenlisten werden von diesem Durchlauf nicht verarbeitet; getter löst keine Wartezeit aus und sendet selbst keinen Kauf/Verkauf.
- Dies ist keine Verzögerung gegenüber MassMove, Drag/Drop oder dem manuellen Handel. Der neue Wert wird bei der Planung der nächsten Verzögerung angewendet; das bereits zugeordnete Moment wird nicht neu berechnet.
- Primäre Verzeichnisse:  und 

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Liest die aktuelle automatische Verkaufsverzögerung aus dem Kundenprofil. Zu diesem Zeitpunkt werden `GetAutoSellDelay` aufgerufen. Die Einstellung gilt allgemein für das aktuelle Profil: Änderungen in einem anderen Skript oder UI sind beim nächsten Lesen sichtbar. Null ist eine gültige Einstellung, kein Zeichen fehlender Daten und kein Grund, den alten Skript-Cache zurückzugeben. Der Standardwert ist 3 ms. Nach dem Senden eines automatischen Vorgangs legt der Manager die Zeit für den nächsten zulässigen Vorgang fest. Früher eingetroffene Lieferantenlisten werden von diesem Durchlauf nicht verarbeitet; getter löst keine Wartezeit aus und sendet selbst keinen Kauf/Verkauf. Dies ist keine Verzögerung gegenüber MassMove, Drag/Drop oder dem manuellen Handel. Der neue Wert wird bei der Planung der nächsten Verzögerung angewendet; das bereits zugeordnete Moment wird nicht neu berechnet. Primäre Verzeichnisse:  und 

```csharp
case "getautoselldelay":
                    return new InjectionValue(bridge.GetAutoSellDelay());
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. GetAutoSellDelay

Die `GetAutoSellDelay`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int GetAutoSellDelay() => Invoke(() => ProfileManager.CurrentProfile?.BackNewbieAutoSellDelay ?? 3);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetAutoSellDelay`.

Ergebnis des externen Befehls: Integer – aktuelle Verzögerung in Millisekunden. Die von setter aufgezeichneten Werte sind auf 0…65535 beschränkt. 0 bedeutet keine zusätzliche Verzögerung; Das ist kein Fehler. Wenn kein geladenes Profil vorhanden ist, wird 3 zurückgegeben. Beim Lesen wird weder die Artikelmenge zurückgegeben noch die Transaktion bestätigt.


## Beispiele

### Zeigt die aktuelle Verzögerung an

```vb
# Zeigt die aktuelle Verzögerung an
#
# Liest die aktuelle automatische Verkaufsverzögerung aus dem Kundenprofil.
#
# Integer – aktuelle Verzögerung in Millisekunden. Die von setter aufgezeichneten Werte sind auf
# 0…65535 beschränkt. 0 bedeutet keine zusätzliche Verzögerung; Das ist kein Fehler. Wenn kein
# geladenes Profil vorhanden ist, wird 3 zurückgegeben. Beim Lesen wird weder die Artikelmenge
# zurückgegeben noch die Transaktion bestätigt.

SUB Main()
    # Es gibt keine Argumente. delay – Zeit in Millisekunden.
    # Der Wert spiegelt das Profil zum Zeitpunkt des Anrufs wider. Das gespeicherte VAR wird später
    # nicht aktualisiert.

    # Es gibt keine Argumente. delay – Zeit in Millisekunden.
    VAR delay = UO.GetAutoSellDelay()
    UO.Print('Delay ms: ' + STR(delay))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Es gibt keine Argumente. delay – Zeit in Millisekunden.
- Der Wert spiegelt das Profil zum Zeitpunkt des Anrufs wider. Das gespeicherte VAR wird später nicht aktualisiert.

### Einstellung ändern und Grenzwert ablesen

```vb
# Einstellung ändern und Grenzwert ablesen
#
# Liest die aktuelle automatische Verkaufsverzögerung aus dem Kundenprofil.
#
# Integer – aktuelle Verzögerung in Millisekunden. Die von setter aufgezeichneten Werte sind auf
# 0…65535 beschränkt. 0 bedeutet keine zusätzliche Verzögerung; Das ist kein Fehler. Wenn kein
# geladenes Profil vorhanden ist, wird 3 zurückgegeben. Beim Lesen wird weder die Artikelmenge
# zurückgegeben noch die Transaktion bestätigt.

SUB Main()
    # setter empfängt 70000 ms; das zulässige Maximum ist 65535. Das Beispiel ändert die
    # Profileinstellung.
    # actual muss 65535 enthalten, wenn das Profil geladen wird. Getter gibt den tatsächlichen
    # eingeschränkten Wert zurück und nicht das ursprüngliche Argument 70000.

    # setter empfängt 70000 ms; das zulässige Maximum ist 65535. Das Beispiel ändert die Profileinstellung.
    UO.SetAutoSellDelay(70000)
    VAR actual = UO.GetAutoSellDelay()
    UO.Print(STR(actual))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- setter empfängt 70000 ms; das zulässige Maximum ist 65535. Das Beispiel ändert die Profileinstellung.
- actual muss 65535 enthalten, wenn das Profil geladen wird. Getter gibt den tatsächlichen eingeschränkten Wert zurück und nicht das ursprüngliche Argument 70000.

### Unterscheiden Sie zwischen Null- und Nicht-Null-Latenz

```vb
# Unterscheiden Sie zwischen Null- und Nicht-Null-Latenz
#
# Liest die aktuelle automatische Verkaufsverzögerung aus dem Kundenprofil.
#
# Integer – aktuelle Verzögerung in Millisekunden. Die von setter aufgezeichneten Werte sind auf
# 0…65535 beschränkt. 0 bedeutet keine zusätzliche Verzögerung; Das ist kein Fehler. Wenn kein
# geladenes Profil vorhanden ist, wird 3 zurückgegeben. Beim Lesen wird weder die Artikelmenge
# zurückgegeben noch die Transaktion bestätigt.

SUB Main()
    # Null wird explizit geprüft. Dieses Beispiel ändert das Profil nicht.
    # Null Latenz bedeutet nicht, dass der Vorgang abgeschlossen wurde. Überprüfen Sie die
    # Spielobjekte, um das Ergebnis der Transaktion zu ermitteln.

    # Null wird explizit geprüft. Dieses Beispiel ändert das Profil nicht.
    VAR current = UO.GetAutoSellDelay()
    IF current = 0 THEN
        UO.Print('No additional delay')
    ELSE
        UO.Print('Delay: ' + STR(current) + ' ms')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Null wird explizit geprüft. Dieses Beispiel ändert das Profil nicht.
- Null Latenz bedeutet nicht, dass der Vorgang abgeschlossen wurde. Überprüfen Sie die Spielobjekte, um das Ergebnis der Transaktion zu ermitteln.

---

[ru](API-UO-GetAutoSellDelay) · [en](API-UO-GetAutoSellDelay-en) · [uk](API-UO-GetAutoSellDelay-uk) · [de](API-UO-GetAutoSellDelay-de) · [fr](API-UO-GetAutoSellDelay-fr) · [it](API-UO-GetAutoSellDelay-it) · [es](API-UO-GetAutoSellDelay-es) · [zh-tw](API-UO-GetAutoSellDelay-zh-tw) · [ja](API-UO-GetAutoSellDelay-ja) · [ko](API-UO-GetAutoSellDelay-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
