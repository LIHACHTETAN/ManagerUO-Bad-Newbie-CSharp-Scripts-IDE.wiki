[Українська](API-UO-IsNpc) · [Русский](RU-API-UO-IsNpc) · [English](EN-API-UO-IsNpc) · [Deutsch](DE-API-UO-IsNpc) · [Français](FR-API-UO-IsNpc) · [Italiano](IT-API-UO-IsNpc) · [Español](ES-API-UO-IsNpc) · [繁體中文](ZH-TW-API-UO-IsNpc) · [日本語](JA-API-UO-IsNpc) · [한국어](KO-API-UO-IsNpc)

# UO.IsNpc

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.IsNpc();
int UO.IsNpc(object? arg0);
```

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

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Pon a prueba tu propio personaje - guión directo

**Parámetros y flujo de ejecución:**

- La forma sin argumentos selecciona self. El resultado 1/0 no es serial y no distingue a NPC del jugador.

```csharp
int mobile = UO.IsNpc();
if (mobile != 0) UO.Print("Self is a loaded mobile");
```

### 2. Distinguir entre mobile, objeto y objetivo desconocido es una función del script

**Parámetros y flujo de ejecución:**

- Preseleccione lasttarget. Primero se comprueba la carga del objeto; la clasificación mobile no define su hostilidad.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    string target = UO.GetSerial("lasttarget");
    if (UO.Exists(target) == 0)
        UO.Print("Target is not loaded");
    else
        UO.Print(UO.IsNpc(target) != 0 ? "Mobile: NPC or player" : "Loaded item");
    return null;
}
```

### 3. Leer visitas conocidas por el cliente solo desde mobile - clase de script

**Parámetros y flujo de ejecución:**

- El servidor puede normalizar los accesos de otras personas. El cheque no solicita el estado completo.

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
        string target = UO.GetSerial("lasttarget");
        if (UO.IsNpc(target) != 0)
            UO.Print($"Known hits: {UO.GetHP(target)}/{UO.GetMaxHP(target)}");
        return null;
    }
}
```
