# UO.ConsoleEntryUnicodeReply

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Responde con texto al servidor activo prompt a través de MessageManager.SendServerPromptResponse.

## Sintaxis exacta

```text
UO.ConsoleEntryUnicodeReply(Text:Any) -> Unit
```

## Parámetros

- `Text` — El valor que se va a convertir en una cadena. Se envía una cadena vacía como respuesta vacía.

## Devuelve

Unit: no hay valor de retorno.

## Comportamiento

- Ambos equipos son enviados a ReplyServerPrompt. El tipo de paquete ASCII/Unicode se selecciona según el estado guardado server prompt; El nombre del comando no fuerza una codificación separada. Si no hay ningún prompt activo, el administrador no envía respuesta.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Responde con texto al servidor activo prompt vía MessageManager.SendServerPromptResponse. En esta etapa se llama `ReplyServerPrompt`. Ambos equipos se dirigen a ReplyServerPrompt. El tipo de paquete ASCII/Unicode se selecciona según el estado guardado server prompt; El nombre del comando no fuerza una codificación separada. Si no hay ningún prompt activo, el administrador no envía respuesta.

```csharp
case "consoleentryunicodereply": bridge.ReplyServerPrompt(Text(0)); return InjectionValue.Unit;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. ReplyServerPrompt

El método `ReplyServerPrompt` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public void ReplyServerPrompt(string text) => Invoke(() => _world.MessageManager.SendServerPromptResponse(text ?? string.Empty));
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `ReplyServerPrompt`.

#### 3. SendServerPromptResponse

El método `SendServerPromptResponse` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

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

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/MessageManager.cs`; función `SendServerPromptResponse`.

Resultado del comando externo: Unit: sin valor de retorno.


## Ejemplos

### Responder a prompt

```vb
# Responder a prompt
#
# Responde con texto al servidor activo prompt a través de
# MessageManager.SendServerPromptResponse.
#
# Unit: no hay valor de retorno.

SUB Main()
    # El envío se refiere a la solicitud de entrada del servidor actual.

    # El envío se refiere a la solicitud de entrada del servidor actual.
    UO.ConsoleEntryUnicodeReply('reply')
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El envío se refiere a la solicitud de entrada del servidor actual.

### respuesta vacía

```vb
# respuesta vacía
#
# Responde con texto al servidor activo prompt a través de
# MessageManager.SendServerPromptResponse.
#
# Unit: no hay valor de retorno.

SUB Main()
    # El texto vacío se envía al administrador como respuesta vacía.

    # El texto vacío se envía al administrador como respuesta vacía.
    UO.ConsoleEntryUnicodeReply('')
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El texto vacío se envía al administrador como respuesta vacía.

### Respuesta de la variable

```vb
# Respuesta de la variable
#
# Responde con texto al servidor activo prompt a través de
# MessageManager.SendServerPromptResponse.
#
# Unit: no hay valor de retorno.

SUB Main()
    # El nombre de la variable no afecta el formato seleccionado server prompt.

    # El nombre de la variable no afecta el formato seleccionado server prompt.
    VAR reply = 'New item name'
    UO.ConsoleEntryUnicodeReply(reply)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El nombre de la variable no afecta el formato seleccionado server prompt.

---

[ru](API-UO-ConsoleEntryUnicodeReply) · [en](API-UO-ConsoleEntryUnicodeReply-en) · [uk](API-UO-ConsoleEntryUnicodeReply-uk) · [de](API-UO-ConsoleEntryUnicodeReply-de) · [fr](API-UO-ConsoleEntryUnicodeReply-fr) · [it](API-UO-ConsoleEntryUnicodeReply-it) · [es](API-UO-ConsoleEntryUnicodeReply-es) · [zh-tw](API-UO-ConsoleEntryUnicodeReply-zh-tw) · [ja](API-UO-ConsoleEntryUnicodeReply-ja) · [ko](API-UO-ConsoleEntryUnicodeReply-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
