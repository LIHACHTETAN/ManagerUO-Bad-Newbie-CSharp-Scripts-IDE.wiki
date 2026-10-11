[Українська](API-UO-AddObject) · [Русский](RU-API-UO-AddObject) · [English](EN-API-UO-AddObject) · [Deutsch](DE-API-UO-AddObject) · [Français](FR-API-UO-AddObject) · [Italiano](IT-API-UO-AddObject) · [Español](ES-API-UO-AddObject) · [繁體中文](ZH-TW-API-UO-AddObject) · [日本語](JA-API-UO-AddObject) · [한국어](KO-API-UO-AddObject)

# UO.AddObject

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.AddObject(object? arg0);
void UO.AddObject(object? arg0, object? arg1);
```

Almacena un objeto serial con nombre para que los scripts lo utilicen más adelante. La forma de dos argumentos especifica el objeto inmediatamente; un argumento desencadena la selección de un objeto por el cursor.

## Parámetros

- `name` es un nombre no vacío por el cual el objeto estará disponible en tiempo de ejecución.
- `objectRawId` — nombre de objeto serial o ya guardado. La sobrecarga de un argumento no acepta este parámetro, sino que solicita la selección de un objeto.

## Valor devuelto

`void`. Verifique el enlace guardado leyendo el objeto por nombre; la llamada no devuelve serial.

## Comportamiento

- Dados dos argumentos, el tiempo de ejecución resuelve `objectRawId` y almacena serial en `name`. Con un argumento, el cliente solicita una selección de objeto: se selecciona el elemento o mobile, pero no la celda de la tarjeta. Antes de seleccionar, se elimina el enlace anterior con el mismo nombre; cancelar/perder el cursor no lo restaura.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Guarde serial de un elemento conocido con un nombre conveniente. - guión directo

**Parámetros y flujo de ejecución:**

- Guarde serial de un elemento conocido con un nombre conveniente.

```csharp
UO.AddObject("supplyBox", "0x40012345");
```

### 2. Solicite la selección de un elemento o mobile con el cursor y asígnele el nombre objetivo. - función de guión

**Parámetros y flujo de ejecución:**

- Solicite la selección de un elemento o mobile con el cursor y asígnele el nombre objetivo.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddObject("target");
    return null;
}
```

### 3. Guardar el nombre nuevamente reemplaza el enlace con un nuevo serial. - clase de guión

**Parámetros y flujo de ejecución:**

- Guardar el nombre nuevamente reemplaza el enlace con un nuevo serial.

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
        var selectedSerial = "0x40012345";
        UO.AddObject("supplyBox", selectedSerial);
        return null;
    }
}
```
