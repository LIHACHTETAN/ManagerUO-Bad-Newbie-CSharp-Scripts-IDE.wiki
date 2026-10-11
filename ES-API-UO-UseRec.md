[Українська](API-UO-UseRec) · [Русский](RU-API-UO-UseRec) · [English](EN-API-UO-UseRec) · [Deutsch](DE-API-UO-UseRec) · [Français](FR-API-UO-UseRec) · [Italiano](IT-API-UO-UseRec) · [Español](ES-API-UO-UseRec) · [繁體中文](ZH-TW-API-UO-UseRec) · [日本語](JA-API-UO-UseRec) · [한국어](KO-API-UO-UseRec)

# UO.UseRec

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.UseRec();
```

Repite el comando heredado guardado UO.

## Parámetros

No hay parámetros.

## Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- TryDeserializeRecordedLegacyAction verifica el prefijo YOKOREC1 y los argumentos escritos. Entrada no válida/no válida: mensaje local, ninguna acción. Una entrada válida llama a ExecuteLegacyManualAlias con el nombre y los argumentos guardados.
- El indicador replayingLegacyAction protege la repetición para que no se escriba y se borra `finally`, incluso en caso de error. La entrada no se elimina después de repetirla: se puede volver a llamar a UseRec. Los nombres/serial se resuelven según los tipos guardados y el mundo actual.
- En un host de cliente normal, estos datos de estado se toman del administrador GetPersistentState y son comunes a los scripts/chat/macros del mismo mundo/perfil, y no pertenecen a un solo script. Otro proceso o un InjectionRuntimeState aparentemente separado tiene un estado diferente. Cargar/borrar un perfil puede reemplazarlo; guardados serial todavía se comparan con el mundo cargado.
- La entrada conserva los tipos de argumento int, double, string, recursive Array y void. Otros objetos se escriben como texto ToString; el objeto/identificador activo no se restaura cuando se repite.
- RecordedAction es el estado general del perfil, y recordNextLegacyAction/replayingLegacyAction son los campos privados de este InjectionApiUO. Sólo esta instancia registra su próxima llamada heredada. Otro script puede borrar o rehacer una escritura compartida, pero no consume el indicador de espera de escritura de esa instancia.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Repite el comando heredado guardado UO.

```csharp
UO.SetRec();
UO.Light(15);
UO.UseRec();
```

### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- TryDeserializeRecordedLegacyAction verifica el prefijo YOKOREC1 y los argumentos escritos. Entrada no válida/no válida: mensaje local, ninguna acción. Una entrada válida llama a ExecuteLegacyManualAlias con el nombre y los argumentos guardados.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetRec();
    UO.Sound(0x0040);
    UO.Wait(250);
    UO.UseRec();
    return null;
}
```

### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- El indicador replayingLegacyAction protege la repetición para que no se escriba y se borra `finally`, incluso en caso de error. La entrada no se elimina después de repetirla: se puede volver a llamar a UseRec. Los nombres/serial se resuelven según los tipos guardados y el mundo actual.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        UO.SetRec();
        UO.Light(15);
        UO.UseRec();
        UO.Wait(250);
        UO.UseRec();
        return null;
    }
}
```
