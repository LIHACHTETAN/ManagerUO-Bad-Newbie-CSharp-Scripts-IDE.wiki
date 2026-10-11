[Українська](API-UO-InParty) · [Русский](RU-API-UO-InParty) · [English](EN-API-UO-InParty) · [Deutsch](DE-API-UO-InParty) · [Français](FR-API-UO-InParty) · [Italiano](IT-API-UO-InParty) · [Español](ES-API-UO-InParty) · [繁體中文](ZH-TW-API-UO-InParty) · [日本語](JA-API-UO-InParty) · [한국어](KO-API-UO-InParty)

# UO.InParty

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.InParty();
```

Comprueba la presencia de un grupo actual según el estado de Parte del cliente.

## Parámetros

No hay parámetros.

## Valor devuelto

int 1: un líder serial distinto de cero es conocido en el Partido. int 0 - no hay líder. Este no es el número de participantes ni el índice de su propio personaje en la lista.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

## Comportamiento

- Se lee el modelo del cliente local; No hay solicitudes al servidor, ni esperas ni movimientos.
- El resultado se refiere al momento de la lectura. Después de UO.Wait u otra acción, el objeto y sus indicadores pueden cambiar.
- Este cliente verifica Party.Leader, no solo el número de líneas de lista no vacías. Si se acepta la invitación, el estado cambiará después de la actualización del servidor.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Guión de bifurcación basado en la presencia del grupo - guión directo

**Parámetros y flujo de ejecución:**

- No hay argumentos. El grupo del personaje actual está marcado.
- El equipo no crea un grupo y no acepta la invitación.

```csharp
if (Truth(UO.InParty()))
{
    UO.Print("Party is active");
}
else
{
    UO.Print("No active party");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Guardar estado una vez: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- inParty es numérico bool, no el número de participantes.
- La reutilización de una variable no vuelve a leer el grupo modificado.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var inParty = UO.InParty();
    UO.Print("Party 1/0: " + Convert.ToString(inParty));
    return null;
}
```

### 3. Espere una actualización, no más que unas pocas comprobaciones: clase de script

**Parámetros y flujo de ejecución:**

- No más de 10 pausas durante 200 ms; El ciclo está limitado a aproximadamente dos segundos más la ejecución del comando.
- Esperar no envía invitaciones ni garantiza la membresía en el grupo.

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
        var attempts = 0;
        while (Truth(UO.InParty() == 0) && Truth(attempts < 10))
        {
            await Delay(200);
            attempts = attempts + 1;
        }

        if (Truth(UO.InParty()))
        {
            UO.Print("Party state received");
        }
        else
        {
            UO.Print("Party still absent");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
