[Українська](API-UO-SetRec) · [Русский](RU-API-UO-SetRec) · [English](EN-API-UO-SetRec) · [Deutsch](DE-API-UO-SetRec) · [Français](FR-API-UO-SetRec) · [Italiano](IT-API-UO-SetRec) · [Español](ES-API-UO-SetRec) · [繁體中文](ZH-TW-API-UO-SetRec) · [日本語](JA-API-UO-SetRec) · [한국어](KO-API-UO-SetRec)

# UO.SetRec

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.SetRec();
```

Prepara la grabación del siguiente comando heredado UO.

## Parámetros

No hay parámetros.

## Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- ExecuteLegacyManualAlias borra el estado. RecordedAction y establece recordNextLegacyAction=true. La siguiente llamada al mismo despachador heredado, excepto SetRec/UseRec, serializa el nombre y los argumentos antes de ejecutar el comando y luego borra la bandera.
- Esto no registra todas las acciones del mouse, ningún captador UO ni eventos del servidor. Repite solo un comando de un despachador heredado compatible. El antiguo guardado se borra inmediatamente.
- En un host de cliente normal, estos datos de estado se toman del administrador GetPersistentState y son comunes a los scripts/chat/macros del mismo mundo/perfil, y no pertenecen a un solo script. Otro proceso o un InjectionRuntimeState aparentemente separado tiene un estado diferente. Cargar/borrar un perfil puede reemplazarlo; guardados serial todavía se comparan con el mundo cargado.
- La entrada conserva los tipos de argumento int, double, string, recursive Array y void. Otros objetos se escriben como texto ToString; el objeto/identificador activo no se restaura cuando se repite.
- RecordedAction es el estado general del perfil, y recordNextLegacyAction/replayingLegacyAction son los campos privados de este InjectionApiUO. Sólo esta instancia registra su próxima llamada heredada. Otro script puede borrar o rehacer una escritura compartida, pero no consume el indicador de espera de escritura de esa instancia.
- Solo se registra SetRec(), estrictamente sin argumentos. Borra RecordedAction inmediatamente, por lo que permanezca() devuelve 0 antes de que esa instancia escriba una acción heredada posterior; Habilitar la espera de escritura no crea en sí una acción guardada. permanecer() solo lee y no consume el indicador de espera.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Prepara la grabación del siguiente comando heredado UO.

```csharp
UO.SetRec();
UO.Light(15);
```

### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- ExecuteLegacyManualAlias borra el estado. RecordedAction y establece recordNextLegacyAction=true. La siguiente llamada al mismo despachador heredado, excepto SetRec/UseRec, serializa el nombre y los argumentos antes de ejecutar el comando y luego borra la bandera.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetRec();
    UO.Sound(0x0040);
    UO.UseRec();
    return null;
}
```

### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Esto no registra todas las acciones del mouse, ningún captador UO ni eventos del servidor. Repite solo un comando de un despachador heredado compatible. El antiguo guardado se borra inmediatamente.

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
        UO.TextPrint("This is not a legacy recording route");
        UO.Light(15);
        UO.UseRec();
        return null;
    }
}
```
