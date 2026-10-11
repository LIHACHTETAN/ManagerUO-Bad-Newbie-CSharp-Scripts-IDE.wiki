[Українська](API-UO-UnsetDress) · [Русский](RU-API-UO-UnsetDress) · [English](EN-API-UO-UnsetDress) · [Deutsch](DE-API-UO-UnsetDress) · [Français](FR-API-UO-UnsetDress) · [Italiano](IT-API-UO-UnsetDress) · [Español](ES-API-UO-UnsetDress) · [繁體中文](ZH-TW-API-UO-UnsetDress) · [日本語](JA-API-UO-UnsetDress) · [한국어](KO-API-UO-UnsetDress)

# UO.UnsetDress

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.UnsetDress(object? arg0);
```

Elimina una entrada para un conjunto de ropa con nombre sin eliminar las prendas.

## Parámetros

- `name`: nombre de cadena del conjunto, como "viaje" o "batalla". Los nombres no distinguen entre mayúsculas y minúsculas. Los conjuntos de ropa y armas se almacenan por separado: se permite el mismo nombre en ambos. Esto no es una cosa ID ni un nombre de archivo. Sólo SetDress permite la ausencia de un nombre: entonces se registra un conjunto separado para DressSavedSet/EquipDressSet.

## Valor devuelto

void - sin valor. Llame en una línea separada; no asigne el resultado ni lo compare con true. Guardar y eliminar cambia la entrada, no el equipo.

## Comportamiento

- Ropa: capas 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Armas: 1 y 2 únicamente. Pelo, barba, mochila, animal y banco no están incluidos en estos sets.
- Los elementos específicos serial ya cargados se registran en sus propias capas. Guardar el mismo nombre nuevamente reemplaza la entrada. Las capas vacías también tienen sentido: cuando se restauren, la capa ocupada correspondiente se liberará en su propia mochila. Por lo tanto, un conjunto guardado completamente vacío elimina elementos de sus capas.
- El conjunto se almacena en el estado de tiempo de ejecución. La llamada en sí no crea un archivo y no garantiza que el conjunto se transfiera a otro perfil o a un nuevo tiempo de ejecución. Primero, guarde el conjunto deseado en su estado usado. Cargar/guardar el estado general del cliente es un mecanismo separado.
- La eliminación sólo afecta a la entrada del nombre seleccionado. Los elementos permanecen en el personaje, otros nombres y otros tipos de conjuntos no se ven afectados. Es aceptable volver a eliminar una entrada faltante. UnsetDress y UnsetArm tienen un nombre obligatorio.
- [UO.SetDress](ES-API-UO-SetDress) · [UO.Dress](ES-API-UO-Dress) · [UO.DressSavedSet](ES-API-UO-DressSavedSet) · [UO.SetArm](ES-API-UO-SetArm) · [UO.Arm](ES-API-UO-Arm) · [UO.DressSpeed](ES-API-UO-DressSpeed)
- En un host de cliente normal, estos datos de estado se toman del administrador GetPersistentState y son comunes a los scripts/chat/macros del mismo mundo/perfil, y no pertenecen a un solo script. Otro proceso o un InjectionRuntimeState aparentemente separado tiene un estado diferente. Cargar/borrar un perfil puede reemplazarlo; guardados serial todavía se comparan con el mundo cargado.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Uso directo - guión directo

**Parámetros y flujo de ejecución:**

- Sólo se elimina la entrada especificada. La ropa/armas no se pueden quitar.

```csharp
UO.UnsetDress("travel");
```

### 2. Nombres y modo de consulta: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Los nombres de viaje y batalla se eliminan por separado. Se conserva el mismo nombre de un tipo diferente de conjunto.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.UnsetDress("travel");
    UO.UnsetDress("battle");
    return null;
}
```

### 3. Script auxiliar completo - Clase de script

**Parámetros y flujo de ejecución:**

- CleanupSets es un procedimiento completamente declarado para limpiar dos nombres propios. El prefijo genera nombres de entradas, no rutas de archivos.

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
        CleanupSets("mine_");
        return null;
    }

    void CleanupSets(dynamic prefix)
    {
        UO.UnsetDress(prefix + "travel");
        UO.UnsetDress(prefix + "battle");
    }
}
```
