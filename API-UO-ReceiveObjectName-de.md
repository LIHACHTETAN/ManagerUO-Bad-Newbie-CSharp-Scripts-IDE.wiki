# UO.ReceiveObjectName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Fordert den Objektnamen single-click mit einer Abfrage an.

## Genaue Syntax

```text
UO.ReceiveObjectName(id:Any) -> Unit
UO.ReceiveObjectName(id:Any, timeout:Any) -> Unit
```

## Parameter

- `id` — Serial/ID-Objekt: Integer, numerische/hex-Zeichenfolge oder etablierter Alias, zum Beispiel "lasttarget". Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.
- `timeout` — Optional Integer, Millisekunden; Standard 0. Ein negativer Wert erhöht die Vorfreude nicht.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- Bridge.ReceiveObjectName ruft Click(id) auf und wartet dann, bis max(0,timeout) bis GetName(id) leer ist; pausiert nicht länger als 25 ms. Ein bereits bekannter Name beendet das Warten sofort.
- Ohne timeout wird nur Click ausgeführt. Es gibt keinen Rückgabenamen: GetName separat lesen; Das Ende der Wartezeit kann timeout anzeigen.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ReceiveObjectName

Fordert den Objektnamen single-click mit einer Abfrage an.

Bridge.ReceiveObjectName ruft Click(id) auf und wartet dann, bis max(0,timeout) bis GetName(id) leer ist; pausiert nicht länger als 25 ms. Ein bereits bekannter Name beendet das Warten sofort.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ReceiveObjectName`.

#### 2. ReceiveObjectName

Bridge.ReceiveObjectName ruft Click(id) auf und wartet dann, bis max(0,timeout) bis GetName(id) leer ist; pausiert nicht länger als 25 ms. Ein bereits bekannter Name beendet das Warten sofort.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `ReceiveObjectName`.

Ohne timeout wird nur Click ausgeführt. Es gibt keinen Rückgabenamen: GetName separat lesen; Das Ende der Wartezeit kann timeout anzeigen.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Fordert den Objektnamen single-click mit einer Abfrage an.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Fordert den Objektnamen single-click mit einer Abfrage an.

    # Fordert den Objektnamen single-click mit einer Abfrage an.
    UO.ReceiveObjectName("lasttarget")
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Fordert den Objektnamen single-click mit einer Abfrage an.

### Explizite Option

```vb
# Explizite Option
#
# Fordert den Objektnamen single-click mit einer Abfrage an.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Bridge.ReceiveObjectName ruft Click(id) auf und wartet dann bis max(0,timeout) bis GetName(id)
    # leer; pausiert nicht länger als 25 ms. Ein bereits bekannter Name beendet das Warten sofort.

    # Bridge.ReceiveObjectName ruft Click(id) auf und wartet dann, bis max(0,timeout) bis GetName(id) leer ist; pausiert nicht länger als 25 ms. Ein bereits bekannter Name beendet das Warten sofort.
    If UO.Exists("lasttarget") Then
        UO.ReceiveObjectName("lasttarget", 1000)
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Bridge.ReceiveObjectName ruft Click(id) auf und wartet dann, bis max(0,timeout) bis GetName(id) leer ist; pausiert nicht länger als 25 ms. Ein bereits bekannter Name beendet das Warten sofort.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Fordert den Objektnamen single-click mit einer Abfrage an.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Ohne timeout wird nur Click ausgeführt. Es gibt keinen Rückgabenamen: GetName separat lesen;
    # Das Ende der Wartezeit kann timeout anzeigen.

    # Ohne timeout wird nur Click ausgeführt. Es gibt keinen Rückgabenamen: GetName separat lesen; Das Ende der Wartezeit kann timeout anzeigen.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.ReceiveObjectName(id, 1000)
        UO.Print(UO.GetName(id))
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Ohne timeout wird nur Click ausgeführt. Es gibt keinen Rückgabenamen: GetName separat lesen; Das Ende der Wartezeit kann timeout anzeigen.

---

[ru](API-UO-ReceiveObjectName) · [en](API-UO-ReceiveObjectName-en) · [uk](API-UO-ReceiveObjectName-uk) · [de](API-UO-ReceiveObjectName-de) · [fr](API-UO-ReceiveObjectName-fr) · [it](API-UO-ReceiveObjectName-it) · [es](API-UO-ReceiveObjectName-es) · [zh-tw](API-UO-ReceiveObjectName-zh-tw) · [ja](API-UO-ReceiveObjectName-ja) · [ko](API-UO-ReceiveObjectName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
