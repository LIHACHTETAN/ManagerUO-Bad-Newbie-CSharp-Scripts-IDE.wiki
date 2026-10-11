[Українська](API-UO-SetDress) · [Русский](RU-API-UO-SetDress) · [English](EN-API-UO-SetDress) · [Deutsch](DE-API-UO-SetDress) · [Français](FR-API-UO-SetDress) · [Italiano](IT-API-UO-SetDress) · [Español](ES-API-UO-SetDress) · [繁體中文](ZH-TW-API-UO-SetDress) · [日本語](JA-API-UO-SetDress) · [한국어](KO-API-UO-SetDress)

# UO.SetDress

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.SetDress();
void UO.SetDress(object? arg0);
```

Recuerda ropa y armaduras actualmente usadas para su posterior restauración.

## Parámetros

- `name`: nombre de cadena del conjunto, como "viaje" o "batalla". Los nombres no distinguen entre mayúsculas y minúsculas. Los conjuntos de ropa y armas se almacenan por separado: se permite el mismo nombre en ambos. Esto no es una cosa ID ni un nombre de archivo. Sólo SetDress permite la ausencia de un nombre: entonces se registra un conjunto separado para DressSavedSet/EquipDressSet.

## Valor devuelto

void - sin valor. Llame en una línea separada; no asigne el resultado ni lo compare con true. Guardar y eliminar cambia la entrada, no el equipo.

## Comportamiento

- Ropa: capas 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Armas: 1 y 2 únicamente. Pelo, barba, mochila, animal y banco no están incluidos en estos sets.
- Los elementos específicos serial ya cargados se registran en sus propias capas. Guardar el mismo nombre nuevamente reemplaza la entrada. Las capas vacías también tienen sentido: cuando se restauren, la capa ocupada correspondiente se liberará en su propia mochila. Por lo tanto, un conjunto guardado completamente vacío elimina elementos de sus capas.
- El conjunto se almacena en el estado de tiempo de ejecución. La llamada en sí no crea un archivo y no garantiza que el conjunto se transfiera a otro perfil o a un nuevo tiempo de ejecución. Primero, guarde el conjunto deseado en su estado usado. Cargar/guardar el estado general del cliente es un mecanismo separado.
- [UO.SetDress](ES-API-UO-SetDress) · [UO.Dress](ES-API-UO-Dress) · [UO.DressSavedSet](ES-API-UO-DressSavedSet) · [UO.SetArm](ES-API-UO-SetArm) · [UO.Arm](ES-API-UO-Arm) · [UO.DressSpeed](ES-API-UO-DressSpeed)
- En un host de cliente normal, estos datos de estado se toman del administrador GetPersistentState y son comunes a los scripts/chat/macros del mismo mundo/perfil, y no pertenecen a un solo script. Otro proceso o un InjectionRuntimeState aparentemente separado tiene un estado diferente. Cargar/borrar un perfil puede reemplazarlo; guardados serial todavía se comparan con el mundo cargado.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Uso directo - guión directo

**Parámetros y flujo de ejecución:**

- La foto está tomada ahora, cuando ya se han puesto las cosas necesarias. El desafío no equipa elementos de la mochila.

```csharp
UO.SetDress("travel");
```

### 2. Nombres y modo de consulta: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- El mismo nombre se utiliza en diferentes repositorios. SetDress() también almacena el conjunto sin nombre por separado; no es una selección de un nombre previamente grabado.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetArm("battle");
    UO.SetDress("battle");
    UO.SetDress();
    return null;
}
```

### 3. Script auxiliar completo - Clase de script

**Parámetros y flujo de ejecución:**

- SaveIfReady comprueba la capa de control: 3 - zapatos para ropa, 1 - mano derecha para armas. Si está vacío, la instantánea no se sobrescribe. El 1/0 devuelto pertenece al ayudante, no a SetDress/SetArm.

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
        return SaveIfReady("travel");
        return null;
    }

    dynamic SaveIfReady(dynamic name)
    {
        if (Truth(UO.ObjAtLayerEx(3, UO.Self()) == 0))
        {
            return 0;
        }

        UO.SetDress(name);
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
