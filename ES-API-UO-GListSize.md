[Українська](API-UO-GListSize) · [Русский](RU-API-UO-GListSize) · [English](EN-API-UO-GListSize) · [Deutsch](DE-API-UO-GListSize) · [Français](FR-API-UO-GListSize) · [Italiano](IT-API-UO-GListSize) · [Español](ES-API-UO-GListSize) · [繁體中文](ZH-TW-API-UO-GListSize) · [日本語](JA-API-UO-GListSize) · [한국어](KO-API-UO-GListSize)

# UO.GListSize

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.GListSize();
```

Cuenta las entradas con nombre en una lista temporal para comprobar si están vacías o limitar la fuerza bruta.

## Parámetros

No hay parámetros.

## Valor devuelto

int >= 0: la cantidad de nombres únicos, no la cantidad de elementos o unidades en las pilas.

## Comportamiento

- La lista pertenece a la instancia de tiempo de ejecución. Otras ejecuciones de scripts tienen sus propias listas. GList no es un almacenamiento compartido entre perfiles; Estos comandos no escriben un archivo y no ingresan a un estado de perfil guardado. El nuevo tiempo de ejecución obtiene una lista vacía. Tampoco es var/declaración de variable ni UO.SetGlobal.
- El nuevo nombre se añade al final. La repetición de un nombre que no distingue entre mayúsculas y minúsculas reemplaza el significado y la ortografía del nombre en su lugar original. La lectura no borra nada. No puede borrar ni agregar registros en medio de una búsqueda si necesita índices estables.
- Las operaciones son locales: sin paquetes, sin búsquedas de objetos, sin latencia. Set/Get busca el nombre de forma secuencial; para conjuntos más grandes utilice el Diccionario. No existe un comando independiente para eliminar una clave de esta familia; Borrar borra todas las entradas.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. GListSize - 1 - guión directo

**Parámetros y flujo de ejecución:**

- Un conjunto vacío detiene el procedimiento antes de que se procesen las reglas.

```csharp
UO.GListClear();
if (Truth(UO.GListSize() == 0))
{
    UO.Print("No batch rules; stop here");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. GListSize — 2 — función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Las dos reglas se repiten sobre los índices 0 y 1; la condición i < Tamaño no permite el acceso al índice 2.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.GListClear();
    UO.GListSet("bandage", 0x0E21);
    UO.GListSet("gold", 0x0EED);
    var i = 0;
    while (Truth(i < UO.GListSize()))
    {
        var name = UO.GListPosName(i);
        var graphic = UO.GListPosValue(i);
        UO.Print(name + " | graphic: " + Convert.ToString(graphic));
        i = i + 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. GListSize - 3 - clase de escenario

**Parámetros y flujo de ejecución:**

- La sustitución BANDAGE no aumenta el número de nombres; antes y después El tamaño es 2.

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
        UO.GListClear();
        UO.GListSet("bandage", 0x0E21);
        UO.GListSet("gold", 0x0EED);
        var before = UO.GListSize();
        UO.GListSet("BANDAGE", 0x0E21);
        if (Truth(UO.GListSize() == before))
        {
            UO.Print("Existing rule updated without an extra entry");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
