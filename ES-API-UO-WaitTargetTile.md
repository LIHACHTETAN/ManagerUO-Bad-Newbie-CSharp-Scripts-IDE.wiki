[Українська](API-UO-WaitTargetTile) · [Русский](RU-API-UO-WaitTargetTile) · [English](EN-API-UO-WaitTargetTile) · [Deutsch](DE-API-UO-WaitTargetTile) · [Français](FR-API-UO-WaitTargetTile) · [Italiano](IT-API-UO-WaitTargetTile) · [Español](ES-API-UO-WaitTargetTile) · [繁體中文](ZH-TW-API-UO-WaitTargetTile) · [日本語](JA-API-UO-WaitTargetTile) · [한국어](KO-API-UO-WaitTargetTile)

# UO.WaitTargetTile

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.WaitTargetTile(object? arg0);
void UO.WaitTargetTile(object? arg0, object? arg1, object? arg2);
void UO.WaitTargetTile(object? arg0, object? arg1, object? arg2, object? arg3);
```

Prepara un objetivo de coordenadas con gráficos en mosaico opcionales.

## Parámetros

- `selector` - Solo en forma de un argumento: la cadena "lasttile" que repite el punto almacenado.
- `type` - Gráfico/mosaico type, 0...65535, no serial. Cero indica un objetivo de coordenadas sin gráficos especificados. Presente en forma de cuatro argumentos; en la forma x/y/z es igual a 0.
- `X` — Coordenada mundial X en el mapa actual, 0...65535. Este no es un píxel de pantalla ni una coordenada de gump.
- `x` — Coordenada mundial X en el mapa actual, 0...65535. Este no es un píxel de pantalla ni una coordenada de gump.
- `Y` — Coordenada mundial Y en el mapa actual, 0...65535.
- `y` — Coordenada mundial Y en el mapa actual, 0...65535.
- `Z` - Altura del punto de juego, para un objetivo de red use -128..127. Esto no es un piso ni una capa de equipo.
- `z` - Altura del punto de juego, para un objetivo de red use -128..127. Esto no es un piso ni una capa de equipo.

## Valor devuelto

void: sin valor de retorno. Llame en una línea separada; no lo utilice como true/false, serial o type. ¿Metadatos object? para formularios compatibles no cambia el resultado real void.

## Comportamiento

- El equipo sólo prepara una respuesta: no utiliza el objeto, habilidad o hechizo en sí. El siguiente destino del servidor recibe el destino preparado al procesar la trama del cliente.
- Las llamadas consecutivas forman una cola de clientes común. Los objetos y los objetivos de coordenadas se procesan uno a la vez; Las ventanas de selección local ClientRequest*/Info/container no lo consumen.
- CancelWaitTarget borra la cola. TerminateAll lo limpia por completo; detener un procedimiento que aún se está ejecutando también invalida sus propias respuestas pendientes. Completar un procedimiento corto normalmente no cancela el objetivo preparado.
- Enviar una respuesta no garantiza la acción en el servidor: verifica el alcance, la accesibilidad del objeto, la visibilidad y las reglas de acción. Para controlar, use el resultado del juego e inicie sesión.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Coordenadas sin graphic - guión directo

**Parámetros y flujo de ejecución:**

- x=1445, y=1690, z=0; el type que falta es igual a 0.
- Éste es el objetivo del mundo. El comando no mueve al personaje ni coloca el elemento en el gump.

```csharp
UO.CancelWaitTarget();
UO.WaitTargetTile(1445, 1690, 0);
```

### 2. Especifique explícitamente mosaico graphic - función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- type=0x0CCA — ejemplo de gráficos; use el type real del mosaico seleccionado. x/y/z es su posición mundial.
- Los gráficos y las coordenadas deben describir el objeto del mapa deseado; el servidor comprueba la validez del objetivo.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.CancelWaitTarget();
    UO.WaitTargetTile(0x0CCA, 1445, 1690, 0);
    return null;
}
```

### 3. Repetir el punto guardado del último objetivo: clase de script

**Parámetros y flujo de ejecución:**

- El selector solo permite la última cadena, no distingue entre mayúsculas y minúsculas. Otra cadena o número en formato de un argumento provoca un error.
- Se utilizan los últimos campos del mosaico en TargetManager. Antes de la primera elección, pueden ser cero: primero selecciona el punto deseado en el juego. Tres o cuatro argumentos le permiten configurarlo explícitamente.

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
        UO.WaitTargetTile("lasttile");
        return null;
    }
}
```
