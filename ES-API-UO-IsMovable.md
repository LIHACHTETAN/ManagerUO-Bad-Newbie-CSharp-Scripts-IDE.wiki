[Українська](API-UO-IsMovable) · [Русский](RU-API-UO-IsMovable) · [English](EN-API-UO-IsMovable) · [Deutsch](DE-API-UO-IsMovable) · [Français](FR-API-UO-IsMovable) · [Italiano](IT-API-UO-IsMovable) · [Español](ES-API-UO-IsMovable) · [繁體中文](ZH-TW-API-UO-IsMovable) · [日本語](JA-API-UO-IsMovable) · [한국어](KO-API-UO-IsMovable)

# UO.IsMovable

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.IsMovable(object? arg0);
```

Comprueba las señales locales de portabilidad de un artículo conocido utilizando las reglas de selección clásicas UO.

## Parámetros

- `ObjID` — Obligatorio serial/ID de un objeto específico: int, cadena hexadecimal o alias self, backpack, lasttarget, lastobject, lastcontainer, último estado, elemento de búsqueda, último cadáver o nombre AddObject. Esto no es graphic/type. El nombre no especificado se resuelve en 0; el comando no abre ningún objetivo nuevo.

## Valor devuelto

int 1: el artículo no se retira, no es múltiple y no está bloqueado por la regla local de peso/movimiento para artículos en el suelo. int 0 - mobile, objeto múltiple, desconocido/eliminado u objeto bloqueado en el suelo. 1 no garantiza un Drag/MoveItem exitoso: el rango, el acceso, el estado del cursor y la decisión final del servidor se verifican por separado.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

## Comportamiento

- Se lee el modelo del cliente local; No hay solicitudes al servidor, ni esperas ni movimientos.
- El resultado se refiere al momento de la lectura. Después de UO.Wait u otra acción, el objeto y sus indicadores pueden cambiar.
- En el terreno, un elemento se considera bloqueado cuando el peso de su entrada de datos de mosaico es mayor que 90 y falta la bandera del servidor móvil. Los pesos 90 y menores no requieren esta bandera.
- Dentro de un contenedor, no se aplica la regla de bloquear un artículo en el suelo. El peso de Tiledata aquí es un atributo de servicio, no GetQuantity ni el peso actual del carácter.
- Otra documentación del cliente puede tener descripciones de peso diferentes. La regla real de este cliente GameActions.PickUp se describe aquí.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Verifique el último elemento sin moverse: guión directo

**Parámetros y flujo de ejecución:**

- artículo: serial del último artículo utilizado. El número de un bien mueble no es su cantidad.
- El ejemplo no recoge nada ni envía nada al servidor.

```csharp
var item = UO.GetSerial("lastobject");
var movable = UO.IsMovable(item);
UO.Print("Locally movable 1/0: " + Convert.ToString(movable));
```

### 2. Calcule por separado el signo y la distancia - función de script

**Parámetros y flujo de ejecución:**

- Para un elemento en el suelo, GetDistance muestra el alcance conocido del cliente.
- Incluso con movable=1 el elemento puede estar demasiado lejos. Un resultado positivo no indica permiso del servidor para realizar la transferencia.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(item)))
    {
        var movable = UO.IsMovable(item);
        var distance = UO.GetDistance(item);
        UO.Print("Movable: " + Convert.ToString(movable));
        UO.Print("Distance: " + Convert.ToString(distance));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Verificar toda la pila encontrada - clase de script

**Parámetros y flujo de ejecución:**

- FindType selecciona un serial dorado de cualquier color en la mochila.
- IsMovable verifica todo el artículo. GetQuantity lee el número de unidades por separado; el resultado IsMovable no reemplaza este contador.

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
        var item = UO.FindType(0x0EED, -1, "backpack");
        if (Truth(item != ""))
        {
            if (Truth(UO.IsMovable(item)))
            {
                var units = UO.GetQuantity(item);
                UO.Print("Selected stack units: " + Convert.ToString(units));
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
