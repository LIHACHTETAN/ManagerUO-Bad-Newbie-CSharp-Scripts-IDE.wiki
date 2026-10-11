[Українська](API-UO-Ignore) · [Русский](RU-API-UO-Ignore) · [English](EN-API-UO-Ignore) · [Deutsch](DE-API-UO-Ignore) · [Français](FR-API-UO-Ignore) · [Italiano](IT-API-UO-Ignore) · [Español](ES-API-UO-Ignore) · [繁體中文](ZH-TW-API-UO-Ignore) · [日本語](JA-API-UO-Ignore) · [한국어](KO-API-UO-Ignore)

# UO.Ignore

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.Ignore(object? arg0);
void UO.Ignore(object? arg0, object? arg1);
```

Agrega o elimina serial de la lista de ignorados de búsqueda normal.

## Parámetros

- `id` — Objeto serial/ID: int, cadena numérica/hexadecimal o alias establecido, por ejemplo "lasttarget". Esto no es graphic/type. Verifique el objeto cargado antes de actuar.
- `ObjID` — Objeto serial/ID: int, cadena numérica/hexadecimal o alias establecido, por ejemplo "lasttarget". Esto no es graphic/type. Verifique el objeto cargado antes de actuar.
- `stateValue` — Modo opcional. El número 0 se apaga, el número distinto de cero se enciende. Las líneas "off", "false" (no distingue entre mayúsculas y minúsculas) y exactamente "0" están desactivadas; cualquier otra línea incluye. Sin un argumento de modo: agregue.

## Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- Ignore(id) llama al puente.Ignore(serial), lo que agrega serial al Estado.IgnoredSerials. Ignore(id,stateValue) selecciona Ignore o Dejar de ignorar. Cualquier cadena que no esté vacía no puede considerarse verdadera: las palabras de escape enumeradas se procesan por separado.
- Este es un filtro de búsqueda, no oculta ni elimina un objeto. Los filtros con nombre de tipos AddIgnoreList se almacenan por separado.
- En un host de cliente normal, estos datos de estado se toman del administrador GetPersistentState y son comunes a los scripts/chat/macros del mismo mundo/perfil, y no pertenecen a un solo script. Otro proceso o un InjectionRuntimeState aparentemente separado tiene un estado diferente. Cargar/borrar un perfil puede reemplazarlo; guardados serial todavía se comparan con el mundo cargado.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Agrega o elimina serial de la lista de ignorados de búsqueda normal.

```csharp
UO.Ignore("lasttarget");
```

### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Ignore(id) llama al puente.Ignore(serial), lo que agrega serial al Estado.IgnoredSerials. Ignore(id,stateValue) selecciona Ignore o Dejar de ignorar. Cualquier cadena que no esté vacía no puede considerarse verdadera: las palabras de escape enumeradas se procesan por separado.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Ignore("lasttarget", "off");
    return null;
}
```

### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Este es un filtro de búsqueda, no oculta ni elimina un objeto. Los filtros con nombre de tipos AddIgnoreList se almacenan por separado.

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
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.Ignore(id, 1);
            UO.Print(UO.GetIgnoreList());
            UO.Ignore(id, 0);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
