[Українська](API-UO-GetGumpFullLines) · [Русский](RU-API-UO-GetGumpFullLines) · [English](EN-API-UO-GetGumpFullLines) · [Deutsch](DE-API-UO-GetGumpFullLines) · [Français](FR-API-UO-GetGumpFullLines) · [Italiano](IT-API-UO-GetGumpFullLines) · [Español](ES-API-UO-GetGumpFullLines) · [繁體中文](ZH-TW-API-UO-GetGumpFullLines) · [日本語](JA-API-UO-GetGumpFullLines) · [한국어](KO-API-UO-GetGumpFullLines)

# UO.GetGumpFullLines

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
dynamic UO.GetGumpFullLines(object? arg0);
```

Devuelve descripciones de todos los elementos vivos, incluidos los gumps de servidor anidados.

## Parámetros

- `GumpIndex` — Obligatorio int — índice del servidor activo gump, de 0 a GetGumpsCount()-1. Este no es GumpID/serial. Los números negativos y los índices fuera de la lista no son válidos. Abrir, cerrar y reordenar ventanas puede cambiar el índice; marque GetGumpID/GetGumpSerial antes de actuar.

## Valor devuelto

Matriz<string>: descripciones de todos los elementos vivos, incluidos los anidados. [] - índice no válido o elementos no coincidentes. El índice de la fila comienza con 0; no es un control ID.

## Comportamiento

- Funciona con gumps de servidor activos. La mochila, el mapa, la configuración y otras ventanas locales no están incluidas en esta lista. Una llamada lee datos en el hilo del juego; diferentes llamadas pueden ver diferentes estados de la lista.
- Descripciones del árbol de control actual: tipo, página, ID, X/Y, tamaños y campos admitidos. Este no es un paquete de marcado de servidor sin formato.
- Cuando SilentMode=0 el resultado no vacío también se agrega a la ventana de texto y la abre. SetSilentMode(1) deja solo devolver la matriz.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Leer la primera línea - guión directo

**Parámetros y flujo de ejecución:**

- 0 — índice de ventana. ArrayLength comprueba la presencia de una línea antes de llamar a las líneas[0].

```csharp
var lines = UO.GetGumpFullLines(0);
if (Truth(ArrayLength(lines) > 0))
{
    UO.Print(lines[0]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Recorrer todas las líneas sin ventana automática - función de script

**Parámetros y flujo de ejecución:**

- SetSilentMode(1) desactiva la ventana de texto adicional. El Print explícito en el ejemplo todavía genera las líneas.
- i es el índice de la matriz; Tome ID del botón/interruptor deseado de la descripción correspondiente.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetSilentMode(1);
    var lines = UO.GetGumpFullLines(0);
    var i = 0;
    while (Truth(i < ArrayLength(lines)))
    {
        UO.Print(lines[i]);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Leer los últimos datos de la ventana del servidor abierto: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- El recuento se convierte al índice de la última ventana. Los datos se leen desde el servidor cargado; Las ventanas locales no se incluyen aquí.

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
        if (count == 0)
            return null;
        int index = count - 1;
        var lines = UO.GetGumpFullLines(index);
        foreach (object? line in (object? [])lines)
            UO.Print(Convert.ToString(line) ?? "");
        return null;
    }
}
```
