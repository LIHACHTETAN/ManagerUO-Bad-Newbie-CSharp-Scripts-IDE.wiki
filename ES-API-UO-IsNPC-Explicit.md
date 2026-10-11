[Українська](API-UO-IsNPC-Explicit) · [Русский](RU-API-UO-IsNPC-Explicit) · [English](EN-API-UO-IsNPC-Explicit) · [Deutsch](DE-API-UO-IsNPC-Explicit) · [Français](FR-API-UO-IsNPC-Explicit) · [Italiano](IT-API-UO-IsNPC-Explicit) · [Español](ES-API-UO-IsNPC-Explicit) · [繁體中文](ZH-TW-API-UO-IsNPC-Explicit) · [日本語](JA-API-UO-IsNPC-Explicit) · [한국어](KO-API-UO-IsNPC-Explicit)

# UO.IsNPC

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.IsNPC(object? arg0);
```

Comprueba el mobile cargado con el serial pasado explícitamente.

## Parámetros

- `id` - Obligatorio serial/ID de un objeto específico: int, cadena hexadecimal o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nombre AddObject. Esto no es graphic/type. El nombre no especificado se resuelve en 0; el comando no abre ningún objetivo nuevo. Sólo IsNpc también tiene un formulario sin argumentos registrado: se utiliza self.
- `ObjID` - Obligatorio serial/ID de un objeto específico: int, cadena hexadecimal o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nombre AddObject. Esto no es graphic/type. El nombre no especificado se resuelve en 0; el comando no abre ningún objetivo nuevo. Sólo IsNpc también tiene un formulario sin argumentos registrado: se utiliza self.

## Valor devuelto

int 1 - cargado, no eliminado mobile. int 0: un objeto desconocido serial o un objeto remoto. El nombre IsNPC no significa "solo personaje no jugador": tu propio personaje y otros jugadores también dan 1.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

## Comportamiento

- Se lee el modelo del cliente local; No hay solicitudes al servidor, ni esperas ni movimientos.
- El resultado se refiere al momento de la lectura. Después de UO.Wait u otra acción, el objeto y sus indicadores pueden cambiar.
- El administrador del juego trata a IsNpc e IsNPC como variantes del mismo nombre; en el código fuente C#, utilice la ortografía exacta del formulario público. Este resultado no puede distinguir de manera confiable al jugador de NPC; Las reglas para esta distinción dependen del servidor.

En C# los caracteres del nombre distinguen entre mayúsculas y minúsculas: UO.IsNPC requiere un argumento; el formulario UO.IsNpc() sin argumentos selecciona self. Ambos nombres buscan mobile, incluidos los jugadores, en lugar de exclusivamente NPC.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Comprueba serial de tu propio personaje - guión directo

**Parámetros y flujo de ejecución:**

- Esta forma C# requiere un argumento. El propio personaje también da 1; esta es una prueba de mobile y no exclusivamente de NPC.

```csharp
int mobile = UO.IsNPC(UO.Self());
UO.Print($"Self is a loaded mobile: {mobile != 0}");
```

### 2. Seleccione el objetivo cargado antes de leer las coordenadas: función de script

**Parámetros y flujo de ejecución:**

- La serie se toma de lasttarget. Las coordenadas se leen solo si el cliente conoce mobile.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    string target = UO.GetSerial("lasttarget");
    if (UO.IsNPC(target) == 0)
        return false;
    UO.Print($"Mobile coordinates: {UO.GetX(target)}, {UO.GetY(target)}, {UO.GetZ(target)}");
    return true;
    return null;
}
```

### 3. Comparar personaje y mochila - Clase de escenario

**Parámetros y flujo de ejecución:**

- El personaje que entra al mundo es mobile y la mochila es un objeto. El resultado se refiere al momento de la lectura local.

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
        int character = UO.IsNPC(UO.Self());
        int bag = UO.IsNPC(UO.Backpack());
        UO.Print($"Character mobile flag: {character}; backpack mobile flag: {bag}");
        return null;
    }
}
```
