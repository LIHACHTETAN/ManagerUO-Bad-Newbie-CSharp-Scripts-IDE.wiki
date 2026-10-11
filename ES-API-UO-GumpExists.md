[Українська](API-UO-GumpExists) · [Русский](RU-API-UO-GumpExists) · [English](EN-API-UO-GumpExists) · [Deutsch](DE-API-UO-GumpExists) · [Français](FR-API-UO-GumpExists) · [Italiano](IT-API-UO-GumpExists) · [Español](ES-API-UO-GumpExists) · [繁體中文](ZH-TW-API-UO-GumpExists) · [日本語](JA-API-UO-GumpExists) · [한국어](KO-API-UO-GumpExists)

# UO.GumpExists

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.GumpExists(object? arg0);
int UO.GumpExists(object? arg0, object? arg1);
```

Comprueba la presencia de un servidor gump utilizando un selector o el par exacto serial/GumpID.

## Parámetros

- `id`: formato de un argumento: numérico serial, GumpID o índice con 0. -1 no selecciona el último gump aquí.
- `firstId`: forma de dos argumentos: 32 numérico-bit serial, incluido el int negativo con el bit más significativo.
- `secondId` — Forma de dos argumentos: GumpID exacto de 32 bits. 0 es un número exacto, no un comodín. Solo -1 vuelve a la verificación de un argumento de firstId como serial/GumpID/index.

## Valor devuelto

int - 1, si la ventana correspondiente existe ahora; 0 en caso contrario. No devuelve índice, serial ni número de coincidencias.

## Comportamiento

- Funciona con gumps de servidor activos. La mochila, el mapa, la configuración y otras ventanas locales no están incluidas en esta lista. Una llamada lee datos en el hilo del juego; diferentes llamadas pueden ver diferentes estados de la lista.
- El cheque no selecciona una ventana y no la reserva. El par ID se comprueba en su conjunto; ID con el bit más significativo no desactiva el filtro.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Comprobación conocida ID - guión directo

**Parámetros y flujo de ejecución:**

- 0x87654321: el GumpID o serial deseado. Un argumento no distingue entre estos espacios ID.

```csharp
var exists = UO.GumpExists(0x87654321);
UO.Print(Convert.ToString(exists));
```

### 2. Verificar par exacto - función de script

**Parámetros y flujo de ejecución:**

- El primer número es serial, el segundo es GumpID. Ambos son negativos en el int con signo, pero la comparación conserva todos los bits 32.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var exists = UO.GumpExists(0x87654321, 0x98765432);
    if (Truth(exists))
    {
        UO.Print("Matching pair exists");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Verificar identificadores guardados: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- info[0]/info[1] pertenecen a la misma imagen. existe=1 significa que el par existe ahora; una ventana reabierta con el mismo par no es diferente de la anterior.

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
            var exists = UO.GumpExists(info[0], info[1]);
            UO.Print(Convert.ToString(exists));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
