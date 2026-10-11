[Українська](API-UO-UseType) · [Русский](RU-API-UO-UseType) · [English](EN-API-UO-UseType) · [Deutsch](DE-API-UO-UseType) · [Français](FR-API-UO-UseType) · [Italiano](IT-API-UO-UseType) · [Español](ES-API-UO-UseType) · [繁體中文](ZH-TW-API-UO-UseType) · [日本語](JA-API-UO-UseType) · [한국어](KO-API-UO-UseType)

# UO.UseType

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.UseType(object? arg0);
int UO.UseType(object? arg0, object? arg1);
int UO.UseType(object? arg0, object? arg1, object? arg2);
int UO.UseType(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.UseType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
int UO.UseType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Encuentra un elemento del graphic/type deseado y lo aplica. Por ejemplo, bebe una poción de una mochila, abre una mochila cercana o usa un artículo de un contenedor seleccionado. Este comando no busca ni mueve el personaje. Si un elemento requiere un alcance, el objetivo debe prepararse por separado.

## Parámetros

- `type` — Gráfico del artículo: número o cadena hexadecimal; por ejemplo, 0x0F0C es un tipo de poción curativa, 0x0E75 es una mochila. Este no es un carácter serial o body. Un número negativo o 0xFFFF permite cualquier type; para una acción significativa, es mejor una graphic precisa.
- `ObjType` — Gráfico del artículo: número o cadena hexadecimal; por ejemplo, 0x0F0C es un tipo de poción curativa, 0x0E75 es una mochila. Este no es un carácter serial o body. Un número negativo o 0xFFFF permite cualquier type; para una acción significativa, es mejor una graphic precisa.
- `color` — Tono del elemento, predeterminado - 1 (cualquiera). Cualquier número negativo o 0xFFFF elimina el filtro; 0 elige el elemento sin pintar. Ni la notoriedad ni el color del texto.
- `Color` — Tono del elemento, predeterminado - 1 (cualquiera). Cualquier número negativo o 0xFFFF elimina el filtro; 0 elige el elemento sin pintar. Ni la notoriedad ni el color del texto.
- `container` — Predeterminado -1: tu mochila y subcontenedores cargados. "my" significa lo mismo. "backpack" o el serial explícito del contenedor especifica la raíz del recorrido recursivo. ground/"ground"/UO.Ground(), numérico 0/1 denotan solo objetos del mundo. Self no es sinónimo de backpack; Utilice una mochila explícita. Un alias de objeto desconocido/nulo se puede resolver como una mochila: primero verifique el contenedor transferido usando Exists.
- `distance`: rango geométrico X/Y máximo, no longitud de ruta. El argumento predeterminado o negativo es FindDistance. 0 significa la misma celda. Para artículos en contenedor, el cliente tiene en cuenta la distancia al propietario.
- `nearest` — Por defecto true: selecciona lo más parecido, si es igual, el más pequeño serial. false: Se encuentra por primera vez en recorrido sin ordenar. No la cantidad de elementos ni el modo de ejecución.
- `maxZ` — Diferencia absoluta máxima entre la altura del mundo Z y el personaje. El argumento predeterminado o negativo es FindVertical. 0 requiere la misma Z. Para el artículo en la bolsa, se utiliza la altura del contenedor exterior en el suelo o el carácter del propietario; Las coordenadas internas de gump no se consideran coordenadas mundiales. Este es un filtro de altura, no una verificación de transitabilidad o línea de visión.

## Valor devuelto

int - serial del artículo para el cual se llama UseObject; 0 si no hay coincidencias. ¿Incluso el registro con ReturnKind object? en realidad devuelve un número. Esto no es true/false ni confirmación de uso por parte del servidor: marque usado != 0 en lugar de usado == true. Se requiere una verificación por separado del estado, el contenido o el registro para que el efecto sea exitoso.

## Comportamiento

- De los argumentos 1 a 6. Para establecer el rango, especifique también el color y el contenedor. Para especificar maxZ, complete las seis posiciones. Matriz type, máscara vía | y este comando no acepta objetivos adicionales.
- Los formularios regulares con int/string y los formularios extendidos usan CompactUseType: solo elementos, Ignore, distancia y altura; Los contenedores se atraviesan de forma recursiva sobre el contenido ya cargado. El contenedor de carga no se abre automáticamente. FindItem/FindCount/GetFoundItems no son actualizados por esta rama.
- La altura de los propietarios y contenedores compartidos se calcula una vez por llamada para evitar repetir el recorrido para cada pila. Una cadena de contenedores circular o excesivamente profunda (eslabones 128 sin raíz encontrada) no se utiliza como coincidencia de altura.
- Se mantuvo un registro compatible común de dos object?: enruta una llamada al puente. UseType usando FindType sobre la mochila, actualizando Buscar* y seleccionando el primer resultado. Para una forma compacta predecible, utilice int/string en lugar de conversiones implícitas de tipos de valores inapropiados.
- UseObject envía una acción de lanzamiento, pero el comando no espera al objetivo, curación, bebida, apertura de una ventana o falla del servidor. El rango de búsqueda no amplía el rango de uso permitido por el servidor.
- Si no hay ninguna coincidencia, el formulario compacto imprime el mensaje y devuelve 0. Si no hay carácter/conexión, el resultado no debe considerarse permiso para actuar. Para ID preciso, utilice [UO.UseObject](ES-API-UO-UseObject).

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Aplicar una poción curativa desde una mochila - guión directo

**Parámetros y flujo de ejecución:**

- 0x0F0C es un ejemplo de un tipo estándar de poción curativa. El servidor puede rechazar la acción debido a la condición del carácter, latencia o sus propias reglas. El color y la gama no se especifican por separado: se aplican los valores predeterminados.

```csharp
if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
{
    return null;
}
var used = UO.UseType(0x0F0C);
if (Truth(used == 0))
{
    UO.Print("No matching healing potion in the loaded backpack");
}
else
{
    UO.Print("Potion use requested; check health and the game message");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Abra la mochila más cercana en el suelo dentro de dos celdas: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- 0x0E75 — type de una mochila, -1 — cualquier hue, ground — objetos del mundo. 2 - celdas X/Y, true - más cercanas, 4 - diferencia Z. Bolsa de devolución — ID. El acceso al contenido lo determina el servidor; el equipo no recoge la mochila.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var bag = UO.UseType(0x0E75, -1, "ground", 2, true, 4);
    if (Truth(bag != 0))
    {
        UO.AddObject("nearby_bag", bag);
    }
    else
    {
        UO.Print("No suitable ground backpack within the selected bounds");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Usar un artículo de un contenedor preseleccionado - clase de escenario

**Parámetros y flujo de ejecución:**

- itemType - graphic cosas, fuente - contenedor serial separado. El ayudante devuelve serial/0 igual que UseType. Incluso el servidor puede prohibir el uso de un elemento encontrado desde un contenedor remoto o de otra persona.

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
        var source = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(source == 0) || !(Truth(UO.Exists(source))))
        {
            return null;
        }

        UO.AddObject("supply", source);
        var used = UseFromNamedSupply(0x0F0C);
        if (Truth(used == 0))
        {
            UO.Print("Supply item was not found with these filters");
        }

        return null;
    }

    dynamic UseFromNamedSupply(dynamic itemType)
    {
        var source = Asc(UO.GetSerial("supply"), 0);
        if (Truth(source == 0) || !(Truth(UO.Exists(source))))
        {
            return 0;
        }

        return UO.UseType(itemType, 0, source, 2, false, 16);
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
