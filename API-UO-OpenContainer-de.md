# UO.OpenContainer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Anfragen zum Öffnen eines Containers.

## Genaue Syntax

```text
UO.OpenContainer(id:Any) -> Unit
UO.OpenContainer(id:Any, timeout:Any) -> Unit
```

## Parameter

- `id` — Serial/ID-Objekt: Integer, numerische/hex-Zeichenfolge oder etablierter Alias, zum Beispiel "lasttarget". Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.
- `timeout` — Optional Integer, Millisekunden; Standard 0. Ein negativer Wert erhöht die Vorfreude nicht.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- Bridge.OpenContainer ruft UseObject(id) auf, dann Wait(timeout), nur wenn timeout>0. Die Pause ist festgelegt; die Anwesenheit/der Inhalt des Behälters wird nicht überprüft.
- Ohne timeout gibt es keine Pause. Das Ende der Pause sollte nicht als Beweis dafür gewertet werden, dass der Inhalt geöffnet oder vollständig geladen wurde.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. OpenContainer

Anfragen zum Öffnen eines Containers.

Bridge.OpenContainer ruft UseObject(id) auf, dann Wait(timeout), nur wenn timeout>0. Die Pause ist festgelegt; die Anwesenheit/der Inhalt des Behälters wird nicht überprüft.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `OpenContainer`.

#### 2. OpenContainer

Bridge.OpenContainer ruft UseObject(id) auf, dann Wait(timeout), nur wenn timeout>0. Die Pause ist festgelegt; die Anwesenheit/der Inhalt des Behälters wird nicht überprüft.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `OpenContainer`.

Ohne timeout gibt es keine Pause. Das Ende der Pause sollte nicht als Beweis dafür gewertet werden, dass der Inhalt geöffnet oder vollständig geladen wurde.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Anfragen zum Öffnen eines Containers.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Anfragen zum Öffnen eines Containers.

    # Anfragen zum Öffnen eines Containers.
    UO.OpenContainer("lasttarget")
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Anfragen zum Öffnen eines Containers.

### Explizite Option

```vb
# Explizite Option
#
# Anfragen zum Öffnen eines Containers.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Bridge.OpenContainer ruft UseObject(id) auf, dann Wait(timeout), nur wenn timeout>0. Pause
    # behoben; die Anwesenheit/der Inhalt des Behälters wird nicht überprüft.

    # Bridge.OpenContainer ruft UseObject(id) auf, dann Wait(timeout), nur wenn timeout>0. Die Pause ist festgelegt; die Anwesenheit/der Inhalt des Behälters wird nicht überprüft.
    If UO.Exists("lasttarget") Then
        UO.OpenContainer("lasttarget", 1000)
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Bridge.OpenContainer ruft UseObject(id) auf, dann Wait(timeout), nur wenn timeout>0. Die Pause ist festgelegt; die Anwesenheit/der Inhalt des Behälters wird nicht überprüft.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Anfragen zum Öffnen eines Containers.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Ohne timeout gibt es keine Pause. Das Ende einer Pause sollte nicht als Beweis für eine Öffnung oder Vollendung gewertet werden
    # Inhalte herunterladen.

    # Ohne timeout gibt es keine Pause. Das Ende der Pause sollte nicht als Beweis dafür gewertet werden, dass der Inhalt geöffnet oder vollständig geladen wurde.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.OpenContainer(id, 1000)
        UO.Print(UO.GetName(id))
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Ohne timeout gibt es keine Pause. Das Ende der Pause sollte nicht als Beweis dafür gewertet werden, dass der Inhalt geöffnet oder vollständig geladen wurde.

---

[ru](API-UO-OpenContainer) · [en](API-UO-OpenContainer-en) · [uk](API-UO-OpenContainer-uk) · [de](API-UO-OpenContainer-de) · [fr](API-UO-OpenContainer-fr) · [it](API-UO-OpenContainer-it) · [es](API-UO-OpenContainer-es) · [zh-tw](API-UO-OpenContainer-zh-tw) · [ja](API-UO-OpenContainer-ja) · [ko](API-UO-OpenContainer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
