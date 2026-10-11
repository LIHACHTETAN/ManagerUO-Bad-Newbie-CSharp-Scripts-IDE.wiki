[Українська](API-UO-GetQuantity) · [Русский](RU-API-UO-GetQuantity) · [English](EN-API-UO-GetQuantity) · [Deutsch](DE-API-UO-GetQuantity) · [Français](FR-API-UO-GetQuantity) · [Italiano](IT-API-UO-GetQuantity) · [Español](ES-API-UO-GetQuantity) · [繁體中文](ZH-TW-API-UO-GetQuantity) · [日本語](JA-API-UO-GetQuantity) · [한국어](KO-API-UO-GetQuantity)

# UO.GetQuantity

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.GetQuantity(object? arg0);
```

Lee el número de unidades en una pila de artículos.

## Parámetros

- `id` es el Serie/ID del objeto, no graphic/type. Número, cadena hexadecimal, nombre estándar self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse o nombre AddObject. Se debe establecer el alias; La existencia se verifica mediante Exists. El formulario registrado sin argumentos utiliza self. Para este comando, se requiere identificación.
- `ObjID` es el Serie/ID del objeto, no graphic/type. Número, cadena hexadecimal, nombre estándar self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse o nombre AddObject. Se debe establecer el alias; La existencia se verifica mediante Exists. El formulario registrado sin argumentos utiliza self. Para este comando, se requiere identificación.

## Valor devuelto

int: campo de importe de un artículo específico. Una pila de unidades 1000 normalmente devuelve 1000; artículo único - 1. Para la incógnita serial y para el personaje, regresa 0. Esta no es la cantidad de elementos secundarios del cofre ni el límite de elementos del comando MassMove.

## Comportamiento

- Se leen los últimos datos ya conocidos por el cliente; la solicitud de actualización no se envía al servidor.
- Un objeto desconocido y una propiedad que aún no se ha recuperado pueden tener un valor nulo/vacío. Marque Exists y las condiciones de una acción en particular.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Ver el tamaño de la pila encontrada - script directo

**Parámetros y flujo de ejecución:**

- FindType busca oro type de cualquier color en la mochila.
- el oro contiene un serial, por lo que la cantidad solo se aplica a una pila encontrada.

```csharp
var gold = UO.FindType(0x0EED, -1, "backpack");
if (Truth(gold != ""))
{
    var amount = UO.GetQuantity(gold);
    UO.Print("Units in this stack: " + Convert.ToString(amount));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Comprobar cantidad mínima - función script

**Parámetros y flujo de ejecución:**

- id=muestra: último artículo usado.
- 50 significa los que están en la pila dada. 50 los artículos individuales no se cuentan aquí.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var sample = UO.GetSerial("lastobject");
    if (Truth(UO.Exists(sample)))
    {
        if (Truth(UO.GetQuantity(sample) >= 50))
        {
            UO.Print("At least 50 units in this item");
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Distinguir el número de pilas de las unidades: clase de escenario

**Parámetros y flujo de ejecución:**

- FindCount hace referencia a los resultados de la última búsqueda; GetQuantity - a uno serial.
- Los números pueden variar mucho. MassMove la cantidad limita artículos completos, incluidas las pilas.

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
        var item = UO.FindType(0x0EED, -1, "backpack");
        var stacks = UO.FindCount();
        if (Truth(item != ""))
        {
            var units = UO.GetQuantity(item);
            UO.Print("Matching items: " + Convert.ToString(stacks));
            UO.Print("Units in selected item: " + Convert.ToString(units));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
