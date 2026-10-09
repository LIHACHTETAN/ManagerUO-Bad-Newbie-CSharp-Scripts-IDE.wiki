# UO.Target

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Bricht das erwartete Ziel ab bzw. legt es fest oder sendet ein explizites target-Paket.

## Genaue Syntax

```text
UO.Target() -> Unit
UO.Target(object:Any) -> Unit
UO.Target(targetKey:Any, target:Any) -> Unit
UO.Target(targetKey:Any, target:Any, targetType:Any, type:Any, x:Any, y:Any, z:Any) -> Unit
```

## Parameter

- `object` — Ein Argument: serial/alias wird über WaitTargetObject gesetzt. Ohne Argumente - CancelTarget.
- `targetKey` — In den Formen 2/7 werden die Argumente Integer ID target angefordert, normalerweise UO.TargetID(). Es wird direkt an das Paket gesendet, es ist nicht keypress.
- `target` — Form 2: serial/alias oder "lasttile". Formular 7: serial-Objekt; "ground" verlässt serial=0.
- `targetType` — Nur Form 7: Protokolltyp target, normalerweise 0-Objekt, 1 tile. Reduziert auf byte.
- `type` — Nur Form 7: graphic und Weltkoordinaten für tile/unbekanntes Objekt; graphic/X/Y werden auf ushort, Z auf sbyte reduziert. Für die bekannten entity ersetzt bridge diese durch die eigentlichen Felder entity.
- `x` — Nur Form 7: graphic und Weltkoordinaten für tile/unbekanntes Objekt; graphic/X/Y werden auf ushort, Z auf sbyte reduziert. Für die bekannten entity ersetzt bridge diese durch die eigentlichen Felder entity.
- `y` — Nur Form 7: graphic und Weltkoordinaten für tile/unbekanntes Objekt; graphic/X/Y werden auf ushort, Z auf sbyte reduziert. Für die bekannten entity ersetzt bridge diese durch die eigentlichen Felder entity.
- `z` — Nur Form 7: graphic und Weltkoordinaten für tile/unbekanntes Objekt; graphic/X/Y werden auf ushort, Z auf sbyte reduziert. Für die bekannten entity ersetzt bridge diese durch die eigentlichen Felder entity.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- Formulare ohne/eins-Argumente gehen an ExecuteLegacyManualAlias und verwalten die Warteschlange. Die 2/7-Formulare rufen Target direkt auf und senden Send_TargetObject, nicht die Warteschlange des nächsten Ziels.
- In der Form 2 übernimmt "lasttile" graphic/X/Y/Z des gespeicherten tile-Ziels; Bei Abwesenheit wird eine Meldung angezeigt. Bei einem unbekannten Objektalias wird ebenfalls eine Meldung angezeigt. Form 7 mit targetType=0 versucht, serial aufzulösen; Bei anderen Typen bleibt serial=0 übrig.
- Bridge.Target prüft nicht die aktive cursor/targetKey-Übereinstimmung; Übergeben Sie den aktuellen ID. Verwenden Sie nicht den alten key aus der vorherigen Anfrage. Der Anruf wartet nicht darauf, vom Server angenommen zu werden.
- Die expliziten Formen mit 2/7 Argumenten senden direkt das Paket: negative serial wird 0, targetKey wird zu uint; diese Verzweigung leert weder lokalen Zielcursor noch Warteschlange und ändert TicksTarget nicht. TargetToObject/TargetToTile nutzen einen anderen Pfad für den aktiven Clientcursor.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteLegacyManualAlias

Bricht das erwartete Ziel ab bzw. legt es fest oder sendet ein explizites target-Paket.

Formulare ohne/eins-Argumente gehen an ExecuteLegacyManualAlias und verwalten die Warteschlange. Die 2/7-Formulare rufen Target direkt auf und senden Send_TargetObject, nicht die Warteschlange des nächsten Ziels.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteLegacyManualAlias`.

#### 2. Target

Formulare ohne/eins-Argumente gehen an ExecuteLegacyManualAlias und verwalten die Warteschlange. Die 2/7-Formulare rufen Target direkt auf und senden Send_TargetObject, nicht die Warteschlange des nächsten Ziels.

In der Form 2 übernimmt "lasttile" graphic/X/Y/Z des gespeicherten tile-Ziels; Bei Abwesenheit wird eine Meldung angezeigt. Bei einem unbekannten Objektalias wird ebenfalls eine Meldung angezeigt. Form 7 mit targetType=0 versucht, serial aufzulösen; Bei anderen Typen bleibt serial=0 übrig.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `Target`.

#### 3. Target

In der Form 2 übernimmt "lasttile" graphic/X/Y/Z des gespeicherten tile-Ziels; Bei Abwesenheit wird eine Meldung angezeigt. Bei einem unbekannten Objektalias wird ebenfalls eine Meldung angezeigt. Form 7 mit targetType=0 versucht, serial aufzulösen; Bei anderen Typen bleibt serial=0 übrig.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `Target`.

Bridge.Target prüft nicht die aktive cursor/targetKey-Übereinstimmung; Übergeben Sie den aktuellen ID. Verwenden Sie nicht den alten key aus der vorherigen Anfrage. Der Anruf wartet nicht darauf, vom Server angenommen zu werden.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Bricht das erwartete Ziel ab bzw. legt es fest oder sendet ein explizites target-Paket.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Bricht das erwartete Ziel ab bzw. legt es fest oder sendet ein explizites target-Paket.

    # Bricht das erwartete Ziel ab bzw. legt es fest oder sendet ein explizites target-Paket.
    UO.Target("self")
    UO.Print(UO.Waiting())
    UO.Target()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Bricht das erwartete Ziel ab bzw. legt es fest oder sendet ein explizites target-Paket.

### Explizite Option

```vb
# Explizite Option
#
# Bricht das erwartete Ziel ab bzw. legt es fest oder sendet ein explizites target-Paket.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Formulare ohne/eins-Argumente gehen an ExecuteLegacyManualAlias und verwalten die Warteschlange. Formen 2/7
    # Rufen Sie Target direkt auf und senden Sie Send_TargetObject, nicht die Warteschlange des nächsten Ziels.

    # Formulare ohne/eins-Argumente gehen an ExecuteLegacyManualAlias und verwalten die Warteschlange. Die 2/7-Formulare rufen Target direkt auf und senden Send_TargetObject, nicht die Warteschlange des nächsten Ziels.
    If UO.TargetPresent() Then
        UO.Target(UO.TargetID(), "self")
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Formulare ohne/eins-Argumente gehen an ExecuteLegacyManualAlias und verwalten die Warteschlange. Die 2/7-Formulare rufen Target direkt auf und senden Send_TargetObject, nicht die Warteschlange des nächsten Ziels.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Bricht das erwartete Ziel ab bzw. legt es fest oder sendet ein explizites target-Paket.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Bridge.Target prüft nicht die aktive cursor/targetKey-Übereinstimmung; Übergeben Sie den aktuellen ID. Nicht
    # Verwenden Sie den alten key aus der vorherigen Anfrage. Der Anruf wartet nicht darauf, vom Server angenommen zu werden.

    # Bridge.Target prüft nicht die aktive cursor/targetKey-Übereinstimmung; Übergeben Sie den aktuellen ID. Verwenden Sie nicht den alten key aus der vorherigen Anfrage. Der Anruf wartet nicht darauf, vom Server angenommen zu werden.
    If UO.TargetPresent() Then
        UO.Target(UO.TargetID(), "ground", 1, 0, UO.GetX(), UO.GetY(), UO.GetZ())
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Bridge.Target prüft nicht die aktive cursor/targetKey-Übereinstimmung; Übergeben Sie den aktuellen ID. Verwenden Sie nicht den alten key aus der vorherigen Anfrage. Der Anruf wartet nicht darauf, vom Server angenommen zu werden.

---

[ru](API-UO-Target) · [en](API-UO-Target-en) · [uk](API-UO-Target-uk) · [de](API-UO-Target-de) · [fr](API-UO-Target-fr) · [it](API-UO-Target-it) · [es](API-UO-Target-es) · [zh-tw](API-UO-Target-zh-tw) · [ja](API-UO-Target-ja) · [ko](API-UO-Target-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
