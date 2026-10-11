[Українська](API-UO-ClearBadObjectList) · [Русский](RU-API-UO-ClearBadObjectList) · [English](EN-API-UO-ClearBadObjectList) · [Deutsch](DE-API-UO-ClearBadObjectList) · [Français](FR-API-UO-ClearBadObjectList) · [Italiano](IT-API-UO-ClearBadObjectList) · [Español](ES-API-UO-ClearBadObjectList) · [繁體中文](ZH-TW-API-UO-ClearBadObjectList) · [日本語](JA-API-UO-ClearBadObjectList) · [한국어](KO-API-UO-ClearBadObjectList)

# UO.ClearBadObjectList

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.ClearBadObjectList();
```

Elimina todas las reglas type/hue/radius agregadas por SetBadObject en el tiempo de ejecución actual.

## Parámetros

No hay parámetros.

## Valor devuelto

void: sin valor de retorno. Llame en una línea separada; no es true/false ni el número de pasos.

## Comportamiento

- No hay parámetros. Llamar nuevamente cuando la lista está vacía es seguro.
- No limpia SetBadLocation ni elimina obstrucciones naturales. Una nueva solicitud de movimiento o ruta utiliza la lista borrada; la ruta iniciada anteriormente guarda su propia instantánea.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Restablecer reglas de elementos: secuencia de comandos directa

**Parámetros y flujo de ejecución:**

- No hay argumentos; la llamada se graba en una línea separada.
- No hay ningún resultado true/false y no hay ningún número de reglas eliminadas.

```csharp
UO.ClearBadObjectList();
```

### 2. Reemplazar conjunto de reglas: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Después de borrar, solo se agrega type=0x398C de cualquier color.
- Radio=2 excluye un cuadrado 5×5 alrededor de elementos adecuados en la siguiente ruta.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearBadObjectList();
    UO.SetBadObject(0x398C, -1, 2);
    return null;
}
```

### 3. Volver a calcular la ruta después del restablecimiento completo de las prohibiciones de la aplicación: clase de script

**Parámetros y flujo de ejecución:**

- Las dos listas son independientes: ambos comandos se llaman para restablecer ambos.
- Los tres cuadrados al este son un ejemplo de objetivo. Se conservan la transitabilidad, la altitud y el límite de búsqueda del mapa; una matriz vacía sigue siendo un resultado válido.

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
        UO.ClearBadObjectList();
        UO.ClearBadLocationList();
        var path = UO.GetPathArray(UO.GetX() + 3, UO.GetY(), true, 0);
        UO.Print(Convert.ToString(ArrayLength(path)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
