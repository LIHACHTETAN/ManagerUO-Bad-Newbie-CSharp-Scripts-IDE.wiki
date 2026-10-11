[Українська](API-UO-Equipt-Integer) · [Русский](RU-API-UO-Equipt-Integer) · [English](EN-API-UO-Equipt-Integer) · [Deutsch](DE-API-UO-Equipt-Integer) · [Français](FR-API-UO-Equipt-Integer) · [Italiano](IT-API-UO-Equipt-Integer) · [Español](ES-API-UO-Equipt-Integer) · [繁體中文](ZH-TW-API-UO-Equipt-Integer) · [日本語](JA-API-UO-Equipt-Integer) · [한국어](KO-API-UO-Equipt-Integer)

# UO.Equipt

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.Equipt(object? arg0, object? arg1);
```

## Parámetros

- `arg0` / capa: número entero de la capa del equipo. Mano derecha - 1, izquierda - 2. Elija un espacio para artículos real.
- `arg1` / type: un graphic completo de un artículo, por ejemplo 0x0F51 para una daga. Esto no es serial. Busca cualquier hue en el contenido cargado de la mochila y los contenedores anidados.

## Valor devuelto

Este formulario C# devuelve int: 1 si el cliente aceptó la solicitud de vestimenta, 0 en caso contrario. Pase dos números enteros (número de capa y graphic); Los valores de cadena seleccionan un contrato de tiempo de ejecución diferente y no son adecuados para este formulario. La llamada no espera la confirmación del servidor. Para un nombre de capa de cadena, use [UO.EquipT](ES-API-UO-EquipT), que devuelve void.

## Comportamiento

- Ambos argumentos son necesarios. Primero FindType busca un artículo en la mochila, luego Equip comprueba su idoneidad. La búsqueda actualiza los resultados generales FindItem/FindCount/GetFoundItems. Si hay varias coincidencias, se selecciona el primer elemento adecuado para la búsqueda; No existe una opción separada para la calidad, hue o el nombre.
- El cliente comprueba la bandera portátil, la capa real del artículo (1..29) y la capacidad de levantarlo. El artículo debe estar cargado. El servidor decide además si se permite su uso; una solicitud local aceptada no demuestra el éxito.
- Si falta un elemento, el formulario null muestra el mensaje No se encontró ningún elemento; la forma numérica devuelve 0. Si necesita seleccionar un elemento específico por color/serial, use FindType y Equip por separado. [UO.Equip](ES-API-UO-Equip) toma ID del elemento encontrado.
- Mientras espera una respuesta, no inicie otra transferencia de artículo al mismo tiempo. Verifique los cambios de capa en lugar de repetir la acción sin cesar.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Solicitar equipo de daga mediante graphic - guión directo

**Parámetros y flujo de ejecución:**

- Ambos argumentos son números enteros: capa 1 y graphic de la daga. El valor 1 confirma que la solicitud fue aceptada por el cliente y no por el servidor.

```csharp
int accepted = UO.Equipt(1, 0x0F51);
UO.Print(accepted != 0 ? "Equip request accepted locally" : "Equip request not accepted");
```

### 2. Comprobar ranura después de la solicitud: función de script

**Parámetros y flujo de ejecución:**

- Esperar no sustituye a la comprobación: se lee lo real en la capa. El guión no repite la transferencia infinitamente.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    int accepted = UO.Equipt(1, 0x0F51);
    if (accepted == 0)
        return false;
    await WaitAsync(300);
    int worn = UO.ObjAtLayer(1);
    return worn != 0 && UO.GetType(worn) == 0x0F51;
    return null;
}
```

### 3. Úselo solo cuando el artículo requerido no esté disponible - clase de escenario

**Parámetros y flujo de ejecución:**

- En primer lugar, se comprueba el equipamiento actual; Después de una solicitud, la verificación se limita a veinte intentos.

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
        return await EnsureDagger();
        return null;
    }

    async Task<bool> EnsureDagger()
    {
        int current = UO.ObjAtLayer(1);
        if (current != 0 && UO.GetType(current) == 0x0F51)
            return true;
        if (UO.Equipt(1, 0x0F51) == 0)
            return false;
        for (int attempt = 0; attempt < 20; attempt++)
        {
            await WaitAsync(100);
            current = UO.ObjAtLayer(1);
            if (current != 0 && UO.GetType(current) == 0x0F51)
                return true;
        }

        return false;
    }
}
```
