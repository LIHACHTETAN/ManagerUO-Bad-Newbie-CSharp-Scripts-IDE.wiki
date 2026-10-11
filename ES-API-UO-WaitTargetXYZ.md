[Українська](API-UO-WaitTargetXYZ) · [Русский](RU-API-UO-WaitTargetXYZ) · [English](EN-API-UO-WaitTargetXYZ) · [Deutsch](DE-API-UO-WaitTargetXYZ) · [Français](FR-API-UO-WaitTargetXYZ) · [Italiano](IT-API-UO-WaitTargetXYZ) · [Español](ES-API-UO-WaitTargetXYZ) · [繁體中文](ZH-TW-API-UO-WaitTargetXYZ) · [日本語](JA-API-UO-WaitTargetXYZ) · [한국어](KO-API-UO-WaitTargetXYZ)

# UO.WaitTargetXYZ

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.WaitTargetXYZ(object? arg0, object? arg1, object? arg2);
```

Prepara un objetivo de coordenadas con graphic=0 para la siguiente vista del servidor.

## Parámetros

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

### 1. Especificar un punto en el mundo - guión directo

**Parámetros y flujo de ejecución:**

- X=1445, Y=1690, Z=0. El gráfico es igual a 0.
- La respuesta se enviará cuando aparezca la vista de coordenadas del servidor.

```csharp
UO.WaitTargetXYZ(1445, 1690, 0);
```

### 2. Usar punto debajo del carácter - función de script

**Parámetros y flujo de ejecución:**

- X/Y/Z se leen desde tu propio personaje.
- Este es un objetivo de coordenadas, no un objetivo object en el serial del personaje. Para este último necesitas WaitTargetSelf.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var z = UO.GetZ();
    UO.WaitTargetXYZ(x, y, z);
    return null;
}
```

### 3. Preparar punto de herramienta: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Reemplace las coordenadas con el punto de extracción. UseType busca una pala type=0x0F39 de cualquier color en la mochila.
- Si no dispone de una herramienta adecuada, retire la preparación mediante CancelWaitTarget antes de pasar a otra acción.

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
        UO.CancelWaitTarget();
        UO.WaitTargetXYZ(1445, 1690, 0);
        UO.UseType(0x0F39, -1);
        return null;
    }
}
```
