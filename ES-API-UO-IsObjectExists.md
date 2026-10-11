[Українська](API-UO-IsObjectExists) · [Русский](RU-API-UO-IsObjectExists) · [English](EN-API-UO-IsObjectExists) · [Deutsch](DE-API-UO-IsObjectExists) · [Français](FR-API-UO-IsObjectExists) · [Italiano](IT-API-UO-IsObjectExists) · [Español](ES-API-UO-IsObjectExists) · [繁體中文](ZH-TW-API-UO-IsObjectExists) · [日本語](JA-API-UO-IsObjectExists) · [한국어](KO-API-UO-IsObjectExists)

# UO.IsObjectExists

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.IsObjectExists(object? arg0);
```

Comprueba la presencia de un objeto no eliminado en el mundo local del cliente.

## Parámetros

- `id` — Obligatorio serial/ID de un objeto específico: int, cadena hexadecimal o alias self, backpack, lasttarget, lastobject, lastcontainer, último estado, elemento de búsqueda, último cadáver o nombre AddObject. Esto no es graphic/type. El nombre no especificado se resuelve en 0; el comando no abre ningún objetivo nuevo.
- `ObjID` — Obligatorio serial/ID de un objeto específico: int, cadena hexadecimal o alias self, backpack, lasttarget, lastobject, lastcontainer, último estado, elemento de búsqueda, último cadáver o nombre AddObject. Esto no es graphic/type. El nombre no especificado se resuelve en 0; el comando no abre ningún objetivo nuevo.

## Valor devuelto

int 1 - serial ahora se resuelve en el elemento cargado o mobile. int 0: el cliente desconoce el objeto, lo elimina o no se establece el alias. Esta no es una respuesta del servidor sobre la existencia de un objeto: un elemento fuera del área visible puede existir en el servidor y dar 0 aquí.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

## Comportamiento

- Se lee el modelo del cliente local; No hay solicitudes al servidor, ni esperas ni movimientos.
- El resultado se refiere al momento de la lectura. Después de UO.Wait u otra acción, el objeto y sus indicadores pueden cambiar.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Comprobar si la mochila está disponible - guión directo

**Parámetros y flujo de ejecución:**

- El argumento backpack es un alias serial de la mochila de tu propio personaje.
- 1 no significa que el contenido de la mochila ya haya sido recibido en su totalidad o que haya sido abierta.

```csharp
var present = UO.IsObjectExists("backpack");
if (Truth(present))
{
    UO.Print("Backpack is loaded");
}
else
{
    UO.Print("Backpack is unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Vuelva a verificar guardado serial - función de script

**Parámetros y flujo de ejecución:**

- El objetivo almacena el serial específico. El nuevo valor lasttarget no lo reemplazará.
- Después de la pausa 500 ms, el objeto podría haber desaparecido de la visibilidad, por lo que se realiza nuevamente la verificación.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    await Delay(500);
    if (Truth(UO.IsObjectExists(target)))
    {
        UO.Print(UO.GetName(target));
    }
    else
    {
        UO.Print("Saved target is no longer loaded");
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Distinguir el formato ID de la presencia de objetos - clase de script

**Parámetros y flujo de ejecución:**

- GetSerial formatea el número 1073746484 como 0x40001234 incluso si no hay ningún objeto.
- Solo la siguiente verificación informa la presencia de este serial en el mundo local actual.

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
        var serial = UO.GetSerial("1073746484");
        UO.Print("Serial: " + serial);
        var present = UO.IsObjectExists(serial);
        UO.Print("Present 1/0: " + Convert.ToString(present));
        return null;
    }
}
```
