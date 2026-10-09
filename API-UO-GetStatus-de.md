# UO.GetStatus

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Sendet eine Serverstatusanfrage an den angegebenen mobile.

## Genaue Syntax

```text
UO.GetStatus(id:Integer) -> Unit
UO.GetStatus(id:String) -> Unit
```

## Parameter

- `id` — Serial-Objekt oder unterstützter Name self/backpack/lasttarget/gespeichertes Objekt; Numerische Zeichenfolgen und 0x-Zeichenfolgen sind von runtime zulässig.

## Rückgabewert

Unit – Es gibt keinen Rückgabewert.

## Verhalten

- String-form löst den Namen durch GetObject auf; Das Integer-Formular überträgt serial direkt. Bridge ruft GameActions.RequestMobileStatus(world,serial,true) auf. Der Befehl gibt keine Daten zurück und wartet nicht auf eine Antwort. Lesen Sie GetHP/GetMaxHP und andere getters nach dem Welt-Update separat.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. GetStatus

Sendet eine Serverstatusanfrage an den angegebenen mobile. Das String-Formular löst den Namen durch GetObject auf; Das Integer-Formular überträgt serial direkt. Bridge ruft GameActions.RequestMobileStatus(world,serial,true) auf. Der Befehl gibt keine Daten zurück und wartet nicht auf eine Antwort. Lesen Sie GetHP/GetMaxHP und andere getters nach dem Welt-Update separat.

```csharp
public void GetStatus(string id) => GetStatus(GetObject(id));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetStatus`.

#### 2. GetStatus

Die `GetStatus`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `GetStatus` aufgerufen.

```csharp
public void GetStatus(int id) => bridge.GetStatus(id);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetStatus`.

#### 3. GetStatus

Die `GetStatus`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public void GetStatus(int id)
        {
            Invoke(() => GameActions.RequestMobileStatus(_world, (uint)id, true));
        }
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetStatus`.

Ergebnis des externen Befehls: Unit – kein Rückgabewert.


## Beispiele

### Fordern Sie Ihren Status an

```vb
# Fordern Sie Ihren Status an
#
# Sendet eine Serverstatusanfrage an den angegebenen mobile.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Eine Statusanfrage wird gesendet, ohne auf eine Antwort zu warten.

    # Eine Statusanfrage wird gesendet, ohne auf eine Antwort zu warten.
    UO.GetStatus('self')
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Eine Statusanfrage wird gesendet, ohne auf eine Antwort zu warten.

### Anfrage für serial

```vb
# Anfrage für serial
#
# Sendet eine Serverstatusanfrage an den angegebenen mobile.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Das Integer-Formular sendet dieselbe Anfrage.

    # Das Integer-Formular sendet dieselbe Anfrage.
    VAR id = UO.Self()
    UO.GetStatus(id)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das Integer-Formular sendet dieselbe Anfrage.

### Lesung nach einer Pause

```vb
# Lesung nach einer Pause
#
# Sendet eine Serverstatusanfrage an den angegebenen mobile.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Eine Pause garantiert keine neue Antwort; getters gibt das aktuelle lokale Modell zurück.

    # Eine Pause garantiert keine neue Antwort; getters gibt das aktuelle lokale Modell zurück.
    UO.GetStatus('self')
    WAIT(500)
    UO.Print(STR(UO.GetHP())+'/'+STR(UO.GetMaxHP()))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Eine Pause garantiert keine neue Antwort; getters gibt das aktuelle lokale Modell zurück.

---

[ru](API-UO-GetStatus) · [en](API-UO-GetStatus-en) · [uk](API-UO-GetStatus-uk) · [de](API-UO-GetStatus-de) · [fr](API-UO-GetStatus-fr) · [it](API-UO-GetStatus-it) · [es](API-UO-GetStatus-es) · [zh-tw](API-UO-GetStatus-zh-tw) · [ja](API-UO-GetStatus-ja) · [ko](API-UO-GetStatus-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
