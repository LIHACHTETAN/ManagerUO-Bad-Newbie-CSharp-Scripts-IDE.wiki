# UO.Sound

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Spielt Sound von ID aus Client-Ressourcen ab.

## Genaue Syntax

```text
UO.Sound(soundId:Any) -> Unit
```

## Parameter

- `soundId` — Integer ID Tonressourcen UO; nicht der Pfad zu WAV und nicht duration.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- ExecuteLegacyManualAlias ruft bridge.PlaySound auf, wobei RequireGameView("PlaySound").Audio.PlaySound(sound) im Spielthread ausgeführt wird.
- Erfordert ein geöffnetes Grafikfenster mit audio. Ein Fehler „GUI fehlt“ kann dazu führen, dass der Anruf beendet wird. Dieser Unit-Befehl gibt kein Wiedergabeergebnis zurück. Für eine lokale Datei verwenden Sie PlayWav.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteLegacyManualAlias

Spielt Sound von ID aus Client-Ressourcen ab.

ExecuteLegacyManualAlias ruft bridge.PlaySound auf, wobei RequireGameView("PlaySound").Audio.PlaySound(sound) im Spielthread ausgeführt wird.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteLegacyManualAlias`.

#### 2. PlaySound

ExecuteLegacyManualAlias ruft bridge.PlaySound auf, wobei RequireGameView("PlaySound").Audio.PlaySound(sound) im Spielthread ausgeführt wird.

Erfordert ein geöffnetes Grafikfenster mit audio. Ein Fehler „GUI fehlt“ kann dazu führen, dass der Anruf beendet wird. Dieser Unit-Befehl gibt kein Wiedergabeergebnis zurück. Für eine lokale Datei verwenden Sie PlayWav.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `PlaySound`.

#### 3. RequireGameView

Erfordert ein geöffnetes Grafikfenster mit audio. Ein Fehler „GUI fehlt“ kann dazu führen, dass der Anruf beendet wird. Dieser Unit-Befehl gibt kein Wiedergabeergebnis zurück. Für eine lokale Datei verwenden Sie PlayWav.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `RequireGameView`.

Erfordert ein geöffnetes Grafikfenster mit audio. Ein Fehler „GUI fehlt“ kann dazu führen, dass der Anruf beendet wird. Dieser Unit-Befehl gibt kein Wiedergabeergebnis zurück. Für eine lokale Datei verwenden Sie PlayWav.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Spielt Sound von ID aus Client-Ressourcen ab.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Spielt Sound von ID aus Client-Ressourcen ab.

    # Spielt Sound von ID aus Client-Ressourcen ab.
    UO.Sound(0x0040)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Spielt Sound von ID aus Client-Ressourcen ab.

### Explizite Option

```vb
# Explizite Option
#
# Spielt Sound von ID aus Client-Ressourcen ab.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # ExecuteLegacyManualAlias ruft bridge.PlaySound auf, wo
    # RequireGameView("PlaySound").Audio.PlaySound(sound) wird im Spielthread ausgeführt.

    # ExecuteLegacyManualAlias ruft bridge.PlaySound auf, wobei RequireGameView("PlaySound").Audio.PlaySound(sound) im Spielthread ausgeführt wird.
    Dim soundId = 0x0040
    UO.Sound(soundId)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- ExecuteLegacyManualAlias ruft bridge.PlaySound auf, wobei RequireGameView("PlaySound").Audio.PlaySound(sound) im Spielthread ausgeführt wird.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Spielt Sound von ID aus Client-Ressourcen ab.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Erfordert ein geöffnetes Grafikfenster mit audio. Ein Fehler „GUI fehlt“ kann dazu führen, dass der Anruf beendet wird.
    # Dieser Unit-Befehl gibt kein Wiedergabeergebnis zurück. Für eine lokale Dateiverwendung
    # PlayWav.

    # Erfordert ein geöffnetes Grafikfenster mit audio. Ein Fehler „GUI fehlt“ kann dazu führen, dass der Anruf beendet wird. Dieser Unit-Befehl gibt kein Wiedergabeergebnis zurück. Für eine lokale Datei verwenden Sie PlayWav.
    UO.Sound(0x0040)
    UO.Wait(250)
    UO.Print("Sound request made")
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Erfordert ein geöffnetes Grafikfenster mit audio. Ein Fehler „GUI fehlt“ kann dazu führen, dass der Anruf beendet wird. Dieser Unit-Befehl gibt kein Wiedergabeergebnis zurück. Für eine lokale Datei verwenden Sie PlayWav.

---

[ru](API-UO-Sound) · [en](API-UO-Sound-en) · [uk](API-UO-Sound-uk) · [de](API-UO-Sound-de) · [fr](API-UO-Sound-fr) · [it](API-UO-Sound-it) · [es](API-UO-Sound-es) · [zh-tw](API-UO-Sound-zh-tw) · [ja](API-UO-Sound-ja) · [ko](API-UO-Sound-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
