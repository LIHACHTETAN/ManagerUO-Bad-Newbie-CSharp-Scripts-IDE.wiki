[Українська](API-UO-WaitTargetLast) · [Русский](RU-API-UO-WaitTargetLast) · [English](EN-API-UO-WaitTargetLast) · [Deutsch](DE-API-UO-WaitTargetLast) · [Français](FR-API-UO-WaitTargetLast) · [Italiano](IT-API-UO-WaitTargetLast) · [Español](ES-API-UO-WaitTargetLast) · [繁體中文](ZH-TW-API-UO-WaitTargetLast) · [日本語](JA-API-UO-WaitTargetLast) · [한국어](KO-API-UO-WaitTargetLast)

# UO.WaitTargetLast

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.WaitTargetLast();
```

Prepara una respuesta para el siguiente destino del servidor mediante el alias lasttarget.

## Parámetros

No hay parámetros.

## Valor devuelto

void: sin valor de retorno. Llame en una línea separada; no lo utilice como true/false, serial o type. ¿Metadatos object? para formularios compatibles no cambia el resultado real void.

## Comportamiento

- El equipo sólo prepara una respuesta: no utiliza el objeto, habilidad o hechizo en sí. El siguiente destino del servidor recibe el destino preparado al procesar la trama del cliente.
- Las llamadas consecutivas forman una cola de clientes común. Los objetos y los objetivos de coordenadas se procesan uno a la vez; Las ventanas de selección local ClientRequest*/Info/container no lo consumen.
- CancelWaitTarget borra la cola. TerminateAll lo limpia por completo; detener un procedimiento que aún se está ejecutando también invalida sus propias respuestas pendientes. Completar un procedimiento corto normalmente no cancela el objetivo preparado.
- Enviar una respuesta no garantiza la acción en el servidor: verifica el alcance, la accesibilidad del objeto, la visibilidad y las reglas de acción. Para controlar, use el resultado del juego e inicie sesión.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Preparar objetivo - guión directo

**Parámetros y flujo de ejecución:**

- No hay argumentos; Se utiliza lasttarget.
- El comando no abre la mira ni realiza la acción en sí.

```csharp
UO.WaitTargetLast();
```

### 2. Comprobar la presencia del objeto seleccionado - función de script

**Parámetros y flujo de ejecución:**

- lasttarget debe resolverse en el personaje cargado para esta habilidad.
- La verificación Exists elimina el objeto desconocido; la elección del tipo de objeto y la validez de la habilidad siguen siendo condiciones del guión.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        UO.CancelWaitTarget();
        UO.WaitTargetLast();
        UO.UseSkill("Anatomy");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Cancelar objetivo preparado: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- IsWaitTargetActive comprueba la cola de respuestas.
- CancelWaitTarget se desprepara sin cerrar la mira personalizada ya abierta.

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
        UO.WaitTargetLast();
        if (Truth(UO.IsWaitTargetActive()))
        {
            UO.CancelWaitTarget();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
