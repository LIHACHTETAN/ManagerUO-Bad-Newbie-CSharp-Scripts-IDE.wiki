[Українська](API-UO-GetGumpSerial) · [Русский](RU-API-UO-GetGumpSerial) · [English](EN-API-UO-GetGumpSerial) · [Deutsch](DE-API-UO-GetGumpSerial) · [Français](FR-API-UO-GetGumpSerial) · [Italiano](IT-API-UO-GetGumpSerial) · [Español](ES-API-UO-GetGumpSerial) · [繁體中文](ZH-TW-API-UO-GetGumpSerial) · [日本語](JA-API-UO-GetGumpSerial) · [한국어](KO-API-UO-GetGumpSerial)

# UO.GetGumpSerial

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.GetGumpSerial(object? arg0);
```

Lee serial propietario de instancia/ventana por índice de gump del servidor.

## Parámetros

- `GumpIndex` — Obligatorio int — índice del servidor activo gump, de 0 a GetGumpsCount()-1. Este no es GumpID/serial. Los números negativos y los índices fuera de la lista no son válidos. Abrir, cerrar y reordenar ventanas puede cambiar el índice; marque GetGumpID/GetGumpSerial antes de actuar.

## Valor devuelto

int es el bit 32 serial de la instancia/propietario de la ventana. 0 es un índice no válido (serial=0 también puede estar presente en la propia ventana). Cuando se establece el bit más significativo, int es negativo: use Hex (valor) para mostrar. Este no es el type del tema y no es un índice.

## Comportamiento

- Funciona con gumps de servidor activos. La mochila, el mapa, la configuración y otras ventanas locales no están incluidas en esta lista. Una llamada lee datos en el hilo del juego; diferentes llamadas pueden ver diferentes estados de la lista.
- Para un par serial/GumpID coincidente, use un GetGumpInfo: los campos info[0] e info[1].

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Mostrar ID en hexadecimal: secuencia de comandos directa

**Parámetros y flujo de ejecución:**

- 0 es el primer índice de la lista de servidores. Hex almacena la representación de bits del int negativo.

```csharp
var value = UO.GetGumpSerial(0);
UO.Print(Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### 2. Límite de la lista de verificación: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Con una lista inmutable, el recuento está después del último índice, por lo que falta =0. El último índice válido es count-1.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var count = UO.GetGumpsCount();
    var missing = UO.GetGumpSerial(count);
    UO.Print(Hex(missing));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### 3. Mostrar propietarios de todas las ventanas del servidor cargadas - clase de script

**Parámetros y flujo de ejecución:**

- El serial es propiedad de la ventana del servidor o de su propietario según el contrato de comando. No se puede utilizar en lugar del índice gump.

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
        int count = UO.GetGumpsCount();
        for (int index = 0; index < count; index++)
        {
            if (index >= UO.GetGumpsCount())
                break;
            int serial = UO.GetGumpSerial(index);
            UO.Print($"Window {index}: serial={UO.Int2Hex(serial)}, ID={UO.GetGumpID(index)}");
        }

        return null;
    }
}
```
