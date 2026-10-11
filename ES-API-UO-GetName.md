[Українська](API-UO-GetName) · [Русский](RU-API-UO-GetName) · [English](EN-API-UO-GetName) · [Deutsch](DE-API-UO-GetName) · [Français](FR-API-UO-GetName) · [Italiano](IT-API-UO-GetName) · [Español](ES-API-UO-GetName) · [繁體中文](ZH-TW-API-UO-GetName) · [日本語](JA-API-UO-GetName) · [한국어](KO-API-UO-GetName)

# UO.GetName

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
string UO.GetName();
string UO.GetName(object? arg0);
```

Lee el nombre de un elemento o personaje conocido por el cliente.

## Parámetros

- `id` es el Serie/ID del objeto, no graphic/type. Número, cadena hexadecimal, nombre estándar self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse o nombre AddObject. Se debe establecer el alias; La existencia se verifica mediante Exists. El formulario registrado sin argumentos utiliza self.
- `ObjID` es el Serie/ID del objeto, no graphic/type. Número, cadena hexadecimal, nombre estándar self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse o nombre AddObject. Se debe establecer el alias; La existencia se verifica mediante Exists. El formulario registrado sin argumentos utiliza self.

## Valor devuelto

string — nombre del objeto. Un objeto desconocido o un nombre que aún no se ha obtenido da como resultado la cadena vacía "". Esto no es serial, ni type, ni la lista completa de propiedades de la información sobre herramientas.

## Comportamiento

- Se leen los últimos datos ya conocidos por el cliente; la solicitud de actualización no se envía al servidor.
- Un objeto desconocido y una propiedad que aún no se ha recuperado pueden tener un valor nulo/vacío. Marque Exists y las condiciones de una acción en particular.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Imprimir nombre del personaje - guión directo

**Parámetros y flujo de ejecución:**

- Sin argumento, se utiliza self.
- El resultado es el texto del nombre, se puede mostrar directamente.

```csharp
var name = UO.GetName();
UO.Print(name);
```

### 2. Nombre de destino desconocido del proceso: función de script

**Parámetros y flujo de ejecución:**

- lasttarget: alias del objeto. GetName no abre un nuevo objetivo.
- Un nombre vacío no prueba la ausencia de un objeto: la información sobre serial sin nombre podría haber estado primero.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var name = UO.GetName("lasttarget");
    if (Truth(name == ""))
    {
        UO.Print("Name is not available");
    }
    else
    {
        UO.Print("Target: " + name);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Comparar nombre sin distinguir entre mayúsculas y minúsculas - clase de script

**Parámetros y flujo de ejecución:**

- ToLowerInvariant convierte la cadena a minúsculas para compararla.
- El nombre lo establece el servidor y se puede localizar. Para filtrar por tipo de gráfico, utilice FindType/GetGraphic.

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
        var name = UO.GetName("lastobject");
        if (Truth(Convert.ToString(name) == "gold"))
        {
            UO.Print("Known name matches");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
