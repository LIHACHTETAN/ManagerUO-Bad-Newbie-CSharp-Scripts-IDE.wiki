[Українська](API-UO-SendGumpSelect) · [Русский](RU-API-UO-SendGumpSelect) · [English](EN-API-UO-SendGumpSelect) · [Deutsch](DE-API-UO-SendGumpSelect) · [Français](FR-API-UO-SendGumpSelect) · [Italiano](IT-API-UO-SendGumpSelect) · [Español](ES-API-UO-SendGumpSelect) · [繁體中文](ZH-TW-API-UO-SendGumpSelect) · [日本語](JA-API-UO-SendGumpSelect) · [한국어](KO-API-UO-SendGumpSelect)

# UO.SendGumpSelect

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.SendGumpSelect(object? arg0);
int UO.SendGumpSelect(object? arg0, object? arg1);
int UO.SendGumpSelect(object? arg0, object? arg1, object? arg2);
int UO.SendGumpSelect(object? arg0, object? arg1, object? arg2, object? arg3);
```

Envía el ID del botón para el servidor seleccionado.

## Parámetros

- `triggerId` - cadena int o numérica - ID del botón del servidor. 0 normalmente significa cerrar/fallar, pero la acción exacta la determina el servidor. No se requiere un ID de botón visible en el árbol.
- `gumpIndex` — Obligatorio int — índice del servidor activo gump, de 0 a GetGumpsCount()-1. Este no es GumpID/serial. Los números negativos y los índices fuera de la lista no son válidos. Abrir, cerrar y reordenar ventanas puede cambiar el índice; marque GetGumpID/GetGumpSerial antes de actuar. Se utiliza únicamente en forma de dos argumentos (gumpIndex, triggerId).
- `serial`: en las formas de argumento 3/4, el bit numérico 32 serial. 0 o -1 desactiva el filtro serial; los números restantes, incluidos los negativos con el bit más significativo, se comparan exactamente.
- `gumpId`: en las formas de argumento 3/4, el GumpID numérico de 32 bits. 0 o -1 desactiva el filtro GumpID. Se permiten cadenas hexagonales; Los nombres AddObject no están permitidos aquí.
- `timeout`: cuarto argumento opcional, int milisegundos para esperar un par ID coincidente. Por defecto, 0 es un intento inmediato; el negativo se limita a 0. Vuelva a comprobar el intervalo 20 ms.

## Valor devuelto

int — 1, si se encuentra un servidor activo y se llama a la respuesta; 0 si no se encuentra la ventana antes de que expire el tiempo de espera. No devuelve el ID seleccionado y no espera a que el servidor confirme el resultado.

## Comportamiento

- Funciona con gumps de servidor activos. La mochila, el mapa, la configuración y otras ventanas locales no están incluidas en esta lista. Una llamada lee datos en el hilo del juego; diferentes llamadas pueden ver diferentes estados de la lista.
- Un argumento selecciona el gump previamente seleccionado por este script; si está cerrado/no seleccionado, el último elemento de la lista actual. Dos argumentos especifican un índice estricto. Tres/cuatro: un par de ID con filtros.
- La selección y la llamada de una respuesta se producen en una solicitud de hilo del juego. La espera se cancela deteniendo el procedimiento. No confunda la respuesta directa del servidor con el cambio de página: el botón SwitchPage requiere NumGumpButton.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Responder a la ventana seleccionada - script directo

**Parámetros y flujo de ejecución:**

- SelectGump selecciona tipo/serial 0x12345678 o reporta ausencia; 100 - ID de botón.
- Si ya no hay una ventana seleccionada, el formulario de un argumento utiliza la última ventana disponible. Para una identidad estricta, utilice un formulario con dos ID.

```csharp
UO.SelectGump(0x12345678);
var sent = UO.SendGumpSelect(100);
UO.Print(Convert.ToString(sent));
```

### 2. Responder al primer elemento de la lista: función de script

**Parámetros y flujo de ejecución:**

- 0 — índice, 100 — ID de botón. Esto no es serial=0 ni GumpID=100.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var sent = UO.SendGumpSelect(0, 100);
    if (Truth(sent == 0))
    {
        UO.Print("No gump at index zero");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Responder específicamente a la ventana desde la instantánea - clase de script

**Parámetros y flujo de ejecución:**

- información[0] - serial, información[1] - GumpID, 100 - BotónID. Cambiar el índice no redirigirá la respuesta a un tipo/propietario diferente.
- Los valores Serial/GumpID 0/-1 son filtros sin restricciones; los pares idénticos no distinguen las instancias reabiertas.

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
        var info = UO.GetGumpInfo(0);
        if (Truth(ArrayLength(info) == 5))
        {
            var sent = UO.SendGumpSelect(info[0], info[1], 100);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 4. Espere un tipo específico: guión directo

**Parámetros y flujo de ejecución:**

- 0 desactiva el filtro serial; 0x87654321 — exacto ID con el bit más significativo; 100 — botón; 2000 — espera máxima en ms. No se utiliza como comodín incondicional.

```csharp
var sent = UO.SendGumpSelect(0, 0x87654321, 100, 2000);
UO.Print(Convert.ToString(sent));
```
