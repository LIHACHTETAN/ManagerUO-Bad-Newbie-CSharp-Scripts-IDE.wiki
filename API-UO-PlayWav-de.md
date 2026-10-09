# UO.PlayWav

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Spielt eine lokale Audiodatei ab.

## Genaue Syntax

```text
UO.PlayWav(FileName:Any) -> Any
UO.PlayWav(file:String) -> Integer
```

## Parameter

- `file` — Pfad zur Audiodatei. Der absolute Pfad bleibt erhalten, der relative Pfad wird ab CUOEnviroment.ExecutablePath aufgelöst. Die Erweiterung selbst wird nicht überprüft: Die Datei lautet SoundEffect.FromStream.
- `FileName` — Pfad zur Audiodatei. Der absolute Pfad bleibt erhalten, der relative Pfad wird ab CUOEnviroment.ExecutablePath aufgelöst. Die Erweiterung selbst wird nicht überprüft: Die Datei lautet SoundEffect.FromStream.

## Rückgabewert

Integer Boolean: 1 – sound.Play() akzeptiert, 0 – keine Datei, Wiedergabefehler oder Fehler abgefangen. Dies ist nicht das Ende der Wiedergabe.

## Verhalten

- Bridge öffnet die Datei zum Lesen, dekodiert SoundEffect.FromStream, speichert empfangene Sounds in einer begrenzten Liste _sounds und löscht/Dispose alte, wenn das Limit erreicht ist.
- Wenn eine Datei/ein Fehler nicht existiert, wird eine Meldung angezeigt, das Ergebnis ist 0. Der Befehl wartet nicht auf das Ende des Tons und überträgt die Datei nicht auf den Server.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. PlayWav

Spielt eine lokale Audiodatei ab.

Bridge öffnet die Datei zum Lesen, dekodiert SoundEffect.FromStream, speichert empfangene Sounds in einer begrenzten Liste _sounds und löscht/Dispose alte, wenn das Limit erreicht ist.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `PlayWav`.

#### 2. PlayWav

Bridge öffnet die Datei zum Lesen, dekodiert SoundEffect.FromStream, speichert empfangene Sounds in einer begrenzten Liste _sounds und löscht/Dispose alte, wenn das Limit erreicht ist.

Integer Boolean: 1 – sound.Play() akzeptiert, 0 – keine Datei, Wiedergabefehler oder Fehler abgefangen. Dies ist nicht das Ende der Wiedergabe.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `PlayWav`.

Wenn eine Datei/ein Fehler nicht existiert, wird eine Meldung angezeigt, das Ergebnis ist 0. Der Befehl wartet nicht auf das Ende des Tons und überträgt die Datei nicht auf den Server.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Spielt eine lokale Audiodatei ab.
#
# Integer Boolean: 1 – sound.Play() akzeptiert, 0 – keine Datei, Wiedergabe fehlgeschlagen oder abgefangen
# Fehler. Dies ist nicht das Ende der Wiedergabe.

Sub Main()
    # Spielt eine lokale Audiodatei ab.

    # Spielt eine lokale Audiodatei ab.
    UO.Print(UO.PlayWav("alert.wav"))
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Spielt eine lokale Audiodatei ab.

### Explizite Option

```vb
# Explizite Option
#
# Spielt eine lokale Audiodatei ab.
#
# Integer Boolean: 1 – sound.Play() akzeptiert, 0 – keine Datei, Wiedergabe fehlgeschlagen oder abgefangen
# Fehler. Dies ist nicht das Ende der Wiedergabe.

Sub Main()
    # Bridge öffnet die Datei zum Lesen, dekodiert SoundEffect.FromStream und speichert empfangene Töne darin
    # begrenzte _sounds-Liste und löscht/Dispose alte, wenn das Limit erreicht ist.

    # Bridge öffnet die Datei zum Lesen, dekodiert SoundEffect.FromStream, speichert empfangene Sounds in einer begrenzten Liste _sounds und löscht/Dispose alte, wenn das Limit erreicht ist.
    UO.Print(UO.PlayWav("C:\UO Sounds\alert.wav"))
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Bridge öffnet die Datei zum Lesen, dekodiert SoundEffect.FromStream, speichert empfangene Sounds in einer begrenzten Liste _sounds und löscht/Dispose alte, wenn das Limit erreicht ist.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Spielt eine lokale Audiodatei ab.
#
# Integer Boolean: 1 – sound.Play() akzeptiert, 0 – keine Datei, Wiedergabe fehlgeschlagen oder abgefangen
# Fehler. Dies ist nicht das Ende der Wiedergabe.

Sub Main()
    # Wenn eine Datei/ein Fehler nicht existiert, wird eine Meldung angezeigt, das Ergebnis ist 0. Das Team wartet nicht auf das Ende
    # Ton und überträgt die Datei nicht an den Server.

    # Wenn eine Datei/ein Fehler nicht existiert, wird eine Meldung angezeigt, das Ergebnis ist 0. Der Befehl wartet nicht auf das Ende des Tons und überträgt die Datei nicht auf den Server.
    Dim accepted = UO.PlayWav("alert.wav")
    If accepted = 0 Then
        UO.Print("Audio file could not be played")
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Wenn eine Datei/ein Fehler nicht existiert, wird eine Meldung angezeigt, das Ergebnis ist 0. Der Befehl wartet nicht auf das Ende des Tons und überträgt die Datei nicht auf den Server.

---

[ru](API-UO-PlayWav) · [en](API-UO-PlayWav-en) · [uk](API-UO-PlayWav-uk) · [de](API-UO-PlayWav-de) · [fr](API-UO-PlayWav-fr) · [it](API-UO-PlayWav-it) · [es](API-UO-PlayWav-es) · [zh-tw](API-UO-PlayWav-zh-tw) · [ja](API-UO-PlayWav-ja) · [ko](API-UO-PlayWav-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
