[Українська](API-UO-Track) · [Русский](RU-API-UO-Track) · [English](EN-API-UO-Track) · [Deutsch](DE-API-UO-Track) · [Français](FR-API-UO-Track) · [Italiano](IT-API-UO-Track) · [Español](ES-API-UO-Track) · [繁體中文](ZH-TW-API-UO-Track) · [日本語](JA-API-UO-Track) · [한국어](KO-API-UO-Track)

# UO.Track

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.Track();
void UO.Track(object? arg0);
void UO.Track(object? arg0, object? arg1, object? arg2);
```

Crea o elimina una flecha local a las coordenadas. Ayuda a marcar el lugar de regreso. No activa la habilidad de Rastreo, no busca criaturas y no mueve al personaje.

## Parámetros

- `flag` — 0 — elimina la flecha local; cualquier otro todo - espectáculo. UO.Track() y UO.Track(1) lo colocan en el X/Y actual del personaje. UO.Track(1, x, y) lo coloca en el punto indicado; UO.Track(0, x, y) ignora las coordenadas. La forma de dos parámetros no está incluida en el API registrado.
- `flagRaw` — 0 — elimina la flecha local; cualquier otro todo - espectáculo. UO.Track() y UO.Track(1) lo colocan en el X/Y actual del personaje. UO.Track(1, x, y) lo coloca en el punto indicado; UO.Track(0, x, y) ignora las coordenadas. La forma de dos parámetros no está incluida en el API registrado.
- `x`: coordenadas de celda en el mapa actual, no píxeles de ventana. No se aceptan Z ni número de tarjeta. Seleccione un punto existente en su mapa; el equipo no comprueba el terreno, no traza una ruta ni sigue un objetivo en movimiento.
- `y`: coordenadas de celda en el mapa actual, no píxeles de ventana. No se aceptan Z ni número de tarjeta. Seleccione un punto existente en su mapa; el equipo no comprueba el terreno, no traza una ruta ni sigue un objetivo en movimiento.

## Valor devuelto

void - sin valor; el comando no devuelve movimiento exitoso o bool. Sólo se cambia el token local.

## Comportamiento

- Las flechas locales y del servidor se almacenan por separado. Track(0) no elimina la flecha del servidor. Sin gráficos, el marcador se guarda y aparece cuando se abre la ventana. Cerrar la ventana del juego no elimina los marcadores; romper la conexión los borra. El servidor puede mover o quitar su flecha. Las coordenadas no prueban que el objetivo sea alcanzable.
- Coordenadas de celda en el mapa actual, no píxeles de ventana. No se aceptan Z ni número de tarjeta. Seleccione un punto existente en su mapa; el equipo no comprueba el terreno, no traza una ruta ni sigue un objetivo en movimiento.
- 0 — elimina la flecha local; cualquier otro todo - espectáculo. UO.Track() y UO.Track(1) lo colocan en el X/Y actual del personaje. UO.Track(1, x, y) lo coloca en el punto indicado; UO.Track(0, x, y) ignora las coordenadas. La forma de dos parámetros no está incluida en el API registrado.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Aplicación directa - guión directo

**Parámetros y flujo de ejecución:**

- UO.Track() recuerda el punto actual: después de salir, la flecha apunta hacia atrás. El punto no se actualiza automáticamente siguiendo el carácter.

```csharp
UO.Track();
```

### 2. Condición de juego - función de escenario

**Parámetros y flujo de ejecución:**

- Muestra una flecha local a 1450,1690 en el mapa actual. Si ya estás dentro de un cuadrado, Track(0) lo elimina. Sustituye tus coordenadas.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = 1450;
    var y = 1690;
    UO.Track(1, x, y);
    if (Truth(UO.GetDistance(x, y) <= 1))
    {
        UO.Track(0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- La función MarkIfDistant usa el mismo X/Y y distancia: si el objetivo está a más de dos celdas, coloca una flecha; de lo contrario, la elimina. La función completa se muestra a continuación; aquí no hay movimiento ni expectativa de logro.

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
        MarkIfDistant(1450, 1690);
        return null;
    }

    void MarkIfDistant(dynamic x, dynamic y)
    {
        if (Truth(UO.GetDistance(x, y) > 2))
        {
            UO.Track(1, x, y);
        }
        else
        {
            UO.Track(0);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
