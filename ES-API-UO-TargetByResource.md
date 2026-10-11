[Українська](API-UO-TargetByResource) · [Русский](RU-API-UO-TargetByResource) · [English](EN-API-UO-TargetByResource) · [Deutsch](DE-API-UO-TargetByResource) · [Français](FR-API-UO-TargetByResource) · [Italiano](IT-API-UO-TargetByResource) · [Español](ES-API-UO-TargetByResource) · [繁體中文](ZH-TW-API-UO-TargetByResource) · [日本語](JA-API-UO-TargetByResource) · [한국어](KO-API-UO-TargetByResource)

# UO.TargetByResource

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.TargetByResource(object? arg0, object? arg1);
```

Busca un elemento en graphic, prepara un objetivo determinado y utiliza el elemento encontrado.

## Parámetros

- `ObjID` — Objeto serial/ID: int, cadena numérica/hexadecimal o alias establecido, por ejemplo "lasttarget". Esto no es graphic/type. Verifique el objeto cargado antes de actuar.
- `Resource` — Gráfico/type elemento a buscar, ResolveType permitido; este no es el número de campo de recurso de Pascal API.

## Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- En esta implementación, FindType(ResolveType(Recurso), -1, 0, -1, true) busca un elemento. Si se encuentra! = 0, primero puente.WaitTargetObject(ObjID), luego puente.UseObject(encontrado).
- No se encontró nada; no hay nada instalado ni utilizado. El comando no envía un paquete de destino de recursos separado; alcance=0 selecciona elementos con RootContainer=Player.Serial, incluido el contenido/equipo del inventario; recursive=true se pasa al puente, pero esta rama de alcance0 usa RootContainer.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Busca un elemento en graphic, prepara un objetivo determinado y utiliza el elemento encontrado.

```csharp
UO.TargetByResource("self", "0x0E21");
```

### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- En esta implementación, FindType(ResolveType(Recurso), -1, 0, -1, true) busca un elemento. Si se encuentra! = 0, primero puente.WaitTargetObject(ObjID), luego puente.UseObject(encontrado).

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        UO.TargetByResource("lasttarget", "0x0E21");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- No se encontró nada; no hay nada instalado ni utilizado. El comando no envía un paquete de destino de recursos separado; alcance=0 selecciona elementos con RootContainer=Player.Serial, incluido el contenido/equipo del inventario; recursive=true se pasa al puente, pero esta rama de alcance0 usa RootContainer.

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
        UO.TargetByResource("self", "0x0E21");
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```
