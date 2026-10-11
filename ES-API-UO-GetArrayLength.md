[Українська](API-UO-GetArrayLength) · [Русский](RU-API-UO-GetArrayLength) · [English](EN-API-UO-GetArrayLength) · [Deutsch](DE-API-UO-GetArrayLength) · [Français](FR-API-UO-GetArrayLength) · [Italiano](IT-API-UO-GetArrayLength) · [Español](ES-API-UO-GetArrayLength) · [繁體中文](ZH-TW-API-UO-GetArrayLength) · [日本語](JA-API-UO-GetArrayLength) · [한국어](KO-API-UO-GetArrayLength)

# UO.GetArrayLength

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
dynamic UO.GetArrayLength(object? arg0);
```

Cuenta las celdas de la matriz inmediata para una iteración limitada y una lectura segura del índice.

## Parámetros

## Valor devuelto

int >= 0. Una matriz vacía y un valor de otro tipo dan 0: el resultado por sí solo no puede verificar el tipo. Esta es una cantidad, no un bool ni el último índice.

## Comportamiento

- Comprobación local: no envía una solicitud al servidor, no mueve elementos ni modifica la matriz. Los ejemplos contienen datos de entrenamiento, no inventario en vivo.
- Comprueba el tipo de valor y lee Array.Length sin recorrer ni sumar. declarar los valores de la variable (2) crea tres celdas, índices 0..2, incluidas las vacías.
- Los elementos anidados no se cuentan de forma recursiva. Para una cadena está Len, para Lista/Diccionario está su Count. UO.GetArrayLength es un nombre compatible para el mismo cheque local.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Agregue cantidades de una lista limitada: secuencia de comandos directa

**Parámetros y flujo de ejecución:**

- declarar los montos variables (2) crea tres entradas. El bucle itera sobre los índices 0...2 y devuelve 150. Las cantidades se suman por ciclo, no por ArrayLength.
- Comprobación local: no envía una solicitud al servidor, no mueve elementos ni modifica la matriz. Los ejemplos contienen datos de entrenamiento, no inventario en vivo.

```csharp
dynamic[] amounts = new dynamic[checked((int)(2) + 1)];
amounts[0] = 50;
amounts[1] = 75;
amounts[2] = 25;
var total = 0;
for (int index = (int)(0); index <= UO.GetArrayLength(amounts) - 1; index += (int)(1))
{
    total += amounts[index];
}
return total;
```

### 2. Cuente por separado puntos y campos de coordenadas: función de script

**Parámetros y flujo de ejecución:**

- Hay dos puntos de matriz en la ruta, cada uno con tres celdas de coordenadas. El resultado es 2|3, no seis. El personaje no se mueve.
- Comprobación local: no envía una solicitud al servidor, no mueve elementos ni modifica la matriz. Los ejemplos contienen datos de entrenamiento, no inventario en vivo.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] first = new dynamic[checked((int)(2) + 1)];
    first[0] = 100;
    first[1] = 200;
    first[2] = 0;
    dynamic[] second = new dynamic[checked((int)(2) + 1)];
    second[0] = 101;
    second[1] = 200;
    second[2] = 0;
    dynamic[] route = new dynamic[checked((int)(1) + 1)];
    route[0] = first;
    route[1] = second;
    return Convert.ToString(UO.GetArrayLength(route)) + "|" + Convert.ToString(UO.GetArrayLength(route[0]));
    return null;
}
```

### 3. Verifique el primer índice: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- La línea da 0; Main no devuelve ninguna ruta antes de acceder al índice. La verificación también es adecuada para un Array vacío, pero no distingue entre estos casos.
- Comprobación local: no envía una solicitud al servidor, no mueve elementos ni modifica la matriz. Los ejemplos contienen datos de entrenamiento, no inventario en vivo.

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
        var route = "not an array";
        if (Truth(UO.GetArrayLength(route) == 0))
        {
            return "no route";
        }

        return route[0];
        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
