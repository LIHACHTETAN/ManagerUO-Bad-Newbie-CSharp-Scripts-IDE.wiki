[Українська](API-UO-FindMobile) · [Русский](RU-API-UO-FindMobile) · [English](EN-API-UO-FindMobile) · [Deutsch](DE-API-UO-FindMobile) · [Français](FR-API-UO-FindMobile) · [Italiano](IT-API-UO-FindMobile) · [Español](ES-API-UO-FindMobile) · [繁體中文](ZH-TW-API-UO-FindMobile) · [日本語](JA-API-UO-FindMobile) · [한국어](KO-API-UO-FindMobile)

# UO.FindMobile

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.FindMobile();
int UO.FindMobile(object? arg0);
int UO.FindMobile(object? arg0, object? arg1);
int UO.FindMobile(object? arg0, object? arg1, object? arg2);
int UO.FindMobile(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.FindMobile(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

Encuentra el personaje/criatura cargado más cercano usando filtros de cadena conjunta. El propio jugador queda excluido.

## Parámetros

- `stateFilter` - Generalmente todos/vivos/muertos; opcional. Todos los argumentos de la implementación son cadenas de filtro, por lo que es aceptable combinar varias palabras en un argumento.
- `rangeFilter`: normalmente todo/cerca (0..4)/medio (5..9)/lejos (desde 10 hasta el radio total). En esta posición no se aceptan radios numéricos; el límite general cambia a través de UO.FindDistance(value).
- `verticalFilter` - todo/arriba/abajo. arriba: candidato.Z > self.Z, abajo: candidato.Z < self.Z. Esto no es un piso ni una tolerancia numérica Z.
- `directionOrKind` — La cuarta posición del formulario con cuatro argumentos: todos, norte/sur/este/oeste o humano/npc/mob. Puede ser una cadena compuesta.
- `directionFilter` — La cuarta posición del formulario con cinco argumentos: todos o la comparación X/Y norte/sur/este/oeste. Esta es la ubicación relativa a self, no la dirección de visión.
- `kindFilter` - Quinta posición: todos/humanos/npc/mob. humano incluye cuerpos masculinos y femeninos: 0x0190 - humano masculino, 0x0191 - humana femenina, así como los cuerpos estándar de elfo/gárgola y fantasma. Lista completa: humano. npc - IsNpc y humano; mafia - IsNpc y NO humano. No se aceptan las palabras monstruo y mujer.

## Valor devuelto

int: serial de un mobile, o 0 si no hay coincidencias. No es una cantidad, ni una matriz, ni type ni bool. ¡Comprobación encontrada! = 0 significa la presencia del resultado; comparación encontrada == true no es válido en C#: int no es comparable a bool.

## Comportamiento

- Se aplica a UO.FindMobile: argumentos de 0 a 5. Los argumentos de cola que faltan son todos. Cada argumento puede contener una palabra o varias palabras separadas por espacio, tabulación, coma, punto y coma, | o +. Todas las condiciones se combinan a través de AND; símbolo | no significa OR aquí.
- La búsqueda solo analiza los móviles descargados, excluye self y limita la distancia al máximo (1, UO.FindDistance()). La distancia se mide según la regla max(abs(dx), abs(dy)); un cuadrado diagonal cuenta como uno. Para objetos en movimiento, la distancia puede tener en cuenta la cola de pasos, y las comparaciones X/Y/Z leen las coordenadas actuales.
- Se selecciona el más cercano entre los que son adecuados; a la misma distancia - más pequeño serial. Devuelve int serial o 0 en lugar de true/false, recuento o matriz.
- UO.FindMobile no cambia FindItem/FindCount/GetFoundItems, no aplica Ignore y UO.FindVertical, y no comprueba visibilidad, transitabilidad o línea de visión. No mueve, apunta ni carga objetos remotos.
- Radios numéricos/Z/direcciones, palabras monstruo, noreste, noroeste, sureste, suroeste no son filtros. Una palabra desconocida provoca un error al comprobar un candidato; Si no hay candidatos, este apartado no podrá ejecutarse. Para un área diagonal, combine noreste, etc.; para verificación numérica, use propiedades de objetos encontrados o UO.GetMobiles().

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Busca y comprueba el resultado - script directo

**Parámetros y flujo de ejecución:**

- Pasó todo, todo, arriba: la altura del objeto es estrictamente mayor que la Z del personaje. Igual Z no es adecuado.
- 0 se procesa antes de leer las propiedades. Print muestra ID, nombre y alturas; no se activa ninguna acción del juego.

```csharp
var found = UO.FindMobile("all", "all", "above");
if (Truth(found == 0))
{
    UO.Print("No matching mobile");
    return null;
}
UO.Print("ID: " + Convert.ToString(found) + " | Name: " + UO.GetName(found));
UO.Print("Z: " + Convert.ToString(UO.GetZ(found)) + " | Self Z: " + Convert.ToString(UO.GetZ("self")));

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Combinación de condiciones con radio de tiempo - función script

**Parámetros y flujo de ejecución:**

- 18—límite externo; vivo, cerca, todos, todos, la multitud establece condiciones cooperativas. cerca sigue siendo el rango hasta 4, medio - 5...9, lejos - de 10.
- Finalmente devuelve el radio anterior al finalizar normalmente o en un error controlado. El guión no expande la carga mundial.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var previous = UO.FindDistance();
    try
    {
        UO.FindDistance(18);
        var found = UO.FindMobile("alive", "near", "all", "all", "mob");
        if (Truth(found != 0))
        {
            UO.Print("Match: " + Convert.ToString(found));
            UO.Print("Distance: " + Convert.ToString(UO.GetDistance(found)));
        }
        else
        {
            UO.Print("No match in the loaded area");
        }
    }
    finally
    {
        UO.FindDistance(previous);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Función completa para filtro compuesto: clase de script

**Parámetros y flujo de ejecución:**

- La cadena "noreste" se pasa al ayudante. Estas son varias condiciones de una solicitud y no una búsqueda secuencial de diferentes objetivos.
- FindAndDescribe se declara en su totalidad. Devuelve ID/0 sin cambiar el objetivo o el personaje.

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
        var id = FindAndDescribe("north east");
        UO.Print("Returned ID: " + Convert.ToString(id));
        return null;
    }

    dynamic FindAndDescribe(dynamic filters)
    {
        var id = UO.FindMobile(filters);
        if (Truth(id == 0))
        {
            UO.Print("Nothing matched: " + filters);
            return 0;
        }

        UO.Print(UO.GetName(id) + " | " + Convert.ToString(id));
        return id;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 4. Encuentra la criatura y comprueba por separado la distancia exacta - guión directo

**Parámetros y flujo de ejecución:**

- vivo/todos/todos/todos/mob: cinco posiciones admitidas. La distancia 2 se verifica después de obtener el resultado más cercano.
- Un script de este tipo no comprueba el camino hacia la criatura y no comienza a moverse.

```csharp
var found = UO.FindMobile("alive", "all", "all", "all", "mob");
if (Truth(found == 0))
{
    UO.Print("No loaded creature");
    return null;
}
if (Truth(UO.GetDistance(found) <= 2))
{
    UO.Print("Creature within two tiles: " + Convert.ToString(found));
}
else
{
    UO.Print("Nearest creature is farther away");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
