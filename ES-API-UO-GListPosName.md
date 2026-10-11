[Українська](API-UO-GListPosName) · [Русский](RU-API-UO-GListPosName) · [English](EN-API-UO-GListPosName) · [Deutsch](DE-API-UO-GListPosName) · [Français](FR-API-UO-GListPosName) · [Italiano](IT-API-UO-GListPosName) · [Español](ES-API-UO-GListPosName) · [繁體中文](ZH-TW-API-UO-GListPosName) · [日本語](JA-API-UO-GListPosName) · [한국어](KO-API-UO-GListPosName)

# UO.GListPosName

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
string UO.GListPosName(object? arg0);
```

Lee el nombre del registro por su posición para enumerar las reglas.

## Parámetros

- `index` - int: índice de 0 a GListSize()-1 inclusive. No es serial, graphic ni el número de unidades en la pila.

## Valor devuelto

string es el nombre en la última forma registrada del registro. El índice no válido devuelve ""; una clave vacía también devuelve "".

## Comportamiento

- La lista pertenece a la instancia de tiempo de ejecución. Otras ejecuciones de scripts tienen sus propias listas. GList no es un almacenamiento compartido entre perfiles; Estos comandos no escriben un archivo y no ingresan a un estado de perfil guardado. El nuevo tiempo de ejecución obtiene una lista vacía. Tampoco es var/declaración de variable ni UO.SetGlobal.
- El nuevo nombre se añade al final. La repetición de un nombre que no distingue entre mayúsculas y minúsculas reemplaza el significado y la ortografía del nombre en su lugar original. La lectura no borra nada. No puede borrar ni agregar registros en medio de una búsqueda si necesita índices estables.
- Las operaciones son locales: sin paquetes, sin búsquedas de objetos, sin latencia. Set/Get busca el nombre de forma secuencial; para conjuntos más grandes utilice el Diccionario. No existe un comando independiente para eliminar una clave de esta familia; Borrar borra todas las entradas.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. GListPosName - 1 - guión directo

**Parámetros y flujo de ejecución:**

- El índice 0 significa la primera regla. Antes de leer se comprueba que la lista no esté vacía.

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
if (Truth(UO.GListSize() > 0))
{
    var first = UO.GListPosName(0);
    UO.Print("First rule: " + first);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. GListPosName — 2 — función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- HasEntry devuelve true para un contador cero registrado y false para un nombre faltante.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.GListClear();
    UO.GListSet("processed", 0);
    if (Truth(HasEntry("processed")))
    {
        var count = UO.GListGet("processed");
        UO.Print("Recorded count: " + Convert.ToString(count));
    }

    if (!(Truth(HasEntry("missing"))))
    {
        UO.Print("No entry named missing");
    }

    return null;
}

dynamic HasEntry(dynamic name)
{
    var i = 0;
    while (Truth(i < UO.GListSize()))
    {
        if (Truth(Convert.ToString(UO.GListPosName(i)) == Convert.ToString(name)))
        {
            return true;
        }

        i = i + 1;
    }

    return false;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. GListPosName - 3 - clase de escenario

**Parámetros y flujo de ejecución:**

- Repetir BANDAGE cambia la ortografía del nombre en la primera posición; el oro sigue en segundo lugar.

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
        UO.GListSet("BANDAGE", 0x0E21);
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
}
```
