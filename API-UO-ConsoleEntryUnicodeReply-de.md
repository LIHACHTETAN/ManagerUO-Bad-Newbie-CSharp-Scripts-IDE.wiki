# UO.ConsoleEntryUnicodeReply

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Antwortet mit Text an den aktiven Server prompt über MessageManager.SendServerPromptResponse.

## Genaue Syntax

```text
UO.ConsoleEntryUnicodeReply(Text:Any) -> Unit
```

## Parameter

- `Text` — Der Wert, der in eine Zeichenfolge konvertiert werden soll. Als leere Antwort wird ein leerer String gesendet.

## Rückgabewert

Unit – Es gibt keinen Rückgabewert.

## Verhalten

- Beide Teams werden an ReplyServerPrompt geschickt. Der Pakettyp ASCII/Unicode wird basierend auf dem gespeicherten Zustand server prompt ausgewählt; Der Befehlsname erzwingt keine separate Kodierung. Wenn kein aktiver prompt vorhanden ist, sendet der Manager keine Antwort.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Antwortet mit Text an den aktiven Server prompt über MessageManager.SendServerPromptResponse. Zu diesem Zeitpunkt werden `ReplyServerPrompt` aufgerufen. Beide Teams gehen zu ReplyServerPrompt. Der Pakettyp ASCII/Unicode wird basierend auf dem gespeicherten Zustand server prompt ausgewählt; Der Befehlsname erzwingt keine separate Kodierung. Wenn kein aktiver prompt vorhanden ist, sendet der Manager keine Antwort.

```csharp
case "consoleentryunicodereply": bridge.ReplyServerPrompt(Text(0)); return InjectionValue.Unit;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. ReplyServerPrompt

Die `ReplyServerPrompt`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public void ReplyServerPrompt(string text) => Invoke(() => _world.MessageManager.SendServerPromptResponse(text ?? string.Empty));
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `ReplyServerPrompt`.

#### 3. SendServerPromptResponse

Die `SendServerPromptResponse`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public void SendServerPromptResponse(string text)
        {
            if (PromptData.Prompt == ConsolePrompt.ASCII)
            {
                NetClient.Socket.Send_ASCIIPromptResponse(_world, text, text.Length < 1);
            }
            else if (PromptData.Prompt == ConsolePrompt.Unicode)
            {
                NetClient.Socket.Send_UnicodePromptResponse(_world, text, Settings.GlobalSettings.Language, text.Length < 1);
            }

            PromptData = default;
        }
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/MessageManager.cs`; Funktion `SendServerPromptResponse`.

Ergebnis des externen Befehls: Unit – kein Rückgabewert.


## Beispiele

### Antwort auf prompt

```vb
# Antwort auf prompt
#
# Antwortet mit Text an den aktiven Server prompt über MessageManager.SendServerPromptResponse.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Das Senden bezieht sich auf die aktuelle Server-Eingabeanforderung.

    # Das Senden bezieht sich auf die aktuelle Server-Eingabeanforderung.
    UO.ConsoleEntryUnicodeReply('reply')
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das Senden bezieht sich auf die aktuelle Server-Eingabeanforderung.

### Leere Antwort

```vb
# Leere Antwort
#
# Antwortet mit Text an den aktiven Server prompt über MessageManager.SendServerPromptResponse.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Leerer Text wird als leere Antwort an den Manager gesendet.

    # Leerer Text wird als leere Antwort an den Manager gesendet.
    UO.ConsoleEntryUnicodeReply('')
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Leerer Text wird als leere Antwort an den Manager gesendet.

### Antwort von Variable

```vb
# Antwort von Variable
#
# Antwortet mit Text an den aktiven Server prompt über MessageManager.SendServerPromptResponse.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Der Variablenname hat keinen Einfluss auf das ausgewählte Format server prompt.

    # Der Variablenname hat keinen Einfluss auf das ausgewählte Format server prompt.
    VAR reply = 'New item name'
    UO.ConsoleEntryUnicodeReply(reply)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Der Variablenname hat keinen Einfluss auf das ausgewählte Format server prompt.

---

[ru](API-UO-ConsoleEntryUnicodeReply) · [en](API-UO-ConsoleEntryUnicodeReply-en) · [uk](API-UO-ConsoleEntryUnicodeReply-uk) · [de](API-UO-ConsoleEntryUnicodeReply-de) · [fr](API-UO-ConsoleEntryUnicodeReply-fr) · [it](API-UO-ConsoleEntryUnicodeReply-it) · [es](API-UO-ConsoleEntryUnicodeReply-es) · [zh-tw](API-UO-ConsoleEntryUnicodeReply-zh-tw) · [ja](API-UO-ConsoleEntryUnicodeReply-ja) · [ko](API-UO-ConsoleEntryUnicodeReply-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
