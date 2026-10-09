# UO.ActivateHandle

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Sendet Windows/SDL eine Anfrage, das Fenster des aktuellen Clients in den Vordergrund zu bringen. Es gibt keine Argumente oder Ergebnisse. Dies ist ein Fensterbefehl, kein Gegenstand, keine Fertigkeit oder Zielanwendung; Der tatsächliche Fokus hängt vom Fenstersystem ab.

## Genaue Syntax

```text
UO.ActivateHandle() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

`Unit`. Der Aufruf fordert lediglich die Aktivierung des Fensters an; Es erkennt nicht an, dass das Fenstersystem es in den Vordergrund gebracht hat.

## Verhalten

- Der Client öffnet das Spielansichtsfenster über SDL. Der Befehl sendet kein Spielpaket und führt keine Aktion in der Welt aus. Ein minimiertes Fenster oder Einschränkungen des Fenstersystems können den tatsächlichen Fokus verhindern.
- RequireGameView erfordert Client.Game. Wenn das ClassicUO-Grafikfenster nicht geöffnet ist, wirft bridge InvalidOperationException aus. SDL_RaiseWindow fordert das Erhöhen eines vorhandenen Fensters an; Die Entscheidung über den Fokus bleibt dem Fenstersystem überlassen.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ActivateHandle

Sendet Windows/SDL eine Anfrage, das Fenster des aktuellen Clients in den Vordergrund zu bringen. Es gibt keine Argumente oder Ergebnisse. Dies ist ein Fensterbefehl, kein Gegenstand, keine Fertigkeit oder Zielanwendung; Der tatsächliche Fokus hängt vom Fenstersystem ab. Zu diesem Zeitpunkt werden `ActivateHandle` aufgerufen. Der Client öffnet das Spielansichtsfenster über SDL. Der Befehl sendet kein Spielpaket und führt keine Aktion in der Welt aus. Ein minimiertes Fenster oder Einschränkungen des Fenstersystems können den tatsächlichen Fokus verhindern.

```csharp
public void ActivateHandle() => bridge.ActivateHandle();
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ActivateHandle`.

#### 2. ActivateHandle

Die `ActivateHandle`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public void ActivateHandle() => Invoke(() => SDL3.SDL.SDL_RaiseWindow(RequireGameView("ActivateHandle").Window.Handle));
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `ActivateHandle`.

#### 3. RequireGameView

RequireGameView erfordert Client.Game. Wenn das ClassicUO-Grafikfenster nicht geöffnet ist, wirft bridge InvalidOperationException aus. SDL_RaiseWindow fordert das Erhöhen eines vorhandenen Fensters an; Die Entscheidung über den Fokus bleibt dem Fenstersystem überlassen.

```csharp
private static GameController RequireGameView(string command) => Client.Game
            ?? throw new InvalidOperationException(command + " requires an open graphical ClassicUO window. Open it in Manager.");
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `RequireGameView`.

Externes Befehlsergebnis: `Unit`. Der Aufruf fordert lediglich die Aktivierung des Fensters an; Es erkennt nicht an, dass das Fenstersystem es in den Vordergrund gebracht hat.


## Beispiele

### Fordern Sie an, dass das Clientfenster in den Vordergrund gebracht wird.

```vb
# Fordern Sie an, dass das Clientfenster in den Vordergrund gebracht wird.
#
# Sendet Windows/SDL eine Anfrage, das Fenster des aktuellen Clients in den Vordergrund zu
# bringen. Es gibt keine Argumente oder Ergebnisse. Dies ist ein Fensterbefehl, kein Gegenstand,
# keine Fertigkeit oder Zielanwendung; Der tatsächliche Fokus hängt vom Fenstersystem ab.
#
# `Unit`. Der Aufruf fordert lediglich die Aktivierung des Fensters an; Es erkennt nicht an,
# dass das Fenstersystem es in den Vordergrund gebracht hat.

SUB Main()
    # Fordern Sie an, dass das Clientfenster in den Vordergrund gebracht wird.

    # Fordern Sie an, dass das Clientfenster in den Vordergrund gebracht wird.
    UO.ActivateHandle()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Fordern Sie an, dass das Clientfenster in den Vordergrund gebracht wird.

### Fordern Sie keinen Fensterfokus an, bevor Sie eine Verbindung zum Spiel herstellen.

```vb
# Fordern Sie keinen Fensterfokus an, bevor Sie eine Verbindung zum Spiel herstellen.
#
# Sendet Windows/SDL eine Anfrage, das Fenster des aktuellen Clients in den Vordergrund zu
# bringen. Es gibt keine Argumente oder Ergebnisse. Dies ist ein Fensterbefehl, kein Gegenstand,
# keine Fertigkeit oder Zielanwendung; Der tatsächliche Fokus hängt vom Fenstersystem ab.
#
# `Unit`. Der Aufruf fordert lediglich die Aktivierung des Fensters an; Es erkennt nicht an,
# dass das Fenstersystem es in den Vordergrund gebracht hat.

SUB Main()
    # Fordern Sie keinen Fensterfokus an, bevor Sie eine Verbindung zum Spiel herstellen.

    # Fordern Sie keinen Fensterfokus an, bevor Sie eine Verbindung zum Spiel herstellen.
    IF UO.Connected THEN
        UO.ActivateHandle()
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Fordern Sie keinen Fensterfokus an, bevor Sie eine Verbindung zum Spiel herstellen.

### Wickeln Sie die Fensteraktion in eine wiederverwendbare Prozedur ein.

```vb
# Wickeln Sie die Fensteraktion in eine wiederverwendbare Prozedur ein.
#
# Sendet Windows/SDL eine Anfrage, das Fenster des aktuellen Clients in den Vordergrund zu
# bringen. Es gibt keine Argumente oder Ergebnisse. Dies ist ein Fensterbefehl, kein Gegenstand,
# keine Fertigkeit oder Zielanwendung; Der tatsächliche Fokus hängt vom Fenstersystem ab.
#
# `Unit`. Der Aufruf fordert lediglich die Aktivierung des Fensters an; Es erkennt nicht an,
# dass das Fenstersystem es in den Vordergrund gebracht hat.

SUB RunAction()
    # Wickeln Sie die Fensteraktion in eine wiederverwendbare Prozedur ein.
    UO.ActivateHandle()
END SUB

SUB Main()
    # Wickeln Sie die Fensteraktion in eine wiederverwendbare Prozedur ein.
    # Führen Sie die Anforderung über ein Hilfsverfahren aus.

    # Führen Sie die Anforderung über ein Hilfsverfahren aus.
    RunAction()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Wickeln Sie die Fensteraktion in eine wiederverwendbare Prozedur ein.
- Führen Sie die Anforderung über ein Hilfsverfahren aus.

---

[ru](API-UO-ActivateHandle) · [en](API-UO-ActivateHandle-en) · [uk](API-UO-ActivateHandle-uk) · [de](API-UO-ActivateHandle-de) · [fr](API-UO-ActivateHandle-fr) · [it](API-UO-ActivateHandle-it) · [es](API-UO-ActivateHandle-es) · [zh-tw](API-UO-ActivateHandle-zh-tw) · [ja](API-UO-ActivateHandle-ja) · [ko](API-UO-ActivateHandle-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
