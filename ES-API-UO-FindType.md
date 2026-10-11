[Українська](API-UO-FindType) · [Русский](RU-API-UO-FindType) · [English](EN-API-UO-FindType) · [Deutsch](DE-API-UO-FindType) · [Français](FR-API-UO-FindType) · [Italiano](IT-API-UO-FindType) · [Español](ES-API-UO-FindType) · [繁體中文](ZH-TW-API-UO-FindType) · [日本語](JA-API-UO-FindType) · [한국어](KO-API-UO-FindType)

# UO.FindType

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
string UO.FindType(object? arg0);
string UO.FindType(object? arg0, object? arg1);
string UO.FindType(object? arg0, object? arg1, object? arg2);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13);
```

Busca entre elementos y personajes ya descargados por el cliente. Puedes buscar por tipo, color, contenedor, distancia y filtros adicionales. El resultado es la cadena hexadecimal serial del objeto seleccionado; una cadena vacía significa que no hay coincidencia. El comando en sí no abre contenedores, no recoge ningún objeto y no ataca al objetivo encontrado.

## Parámetros

- `type`: un elemento graphic o un carácter body: entero o cadena numérica. 0x0EED - oro; 0x0190 (400) - hombre humano; 0x0191 (401) - humana femenina. Un type 0x0190 no incluye 0x0191. Para enumerar caracteres de ambos géneros, use GetMobiles con body="0x0190|0x0191"; la máscara no se pasa a este único argumento FindType. Un valor negativo o 0xFFFF borra el filtro de tipo.
- `color` - Tono/color: entero o cadena numérica. -1 o 0xFFFF significa cualquier color; 0 - específicamente hue 0. Característica de la forma de dos argumentos: las líneas "ground", "backpack", "my" en la segunda posición seleccionan el área de búsqueda en lugar del color. "my" permite omitir subcontenedores cargados.
- `container` - Área de búsqueda: "ground" - el mundo, "backpack" - el nivel superior de tu mochila, "my" - una mochila con subcontenedores cargados en formato corto; También puede pasar serial del contenedor o el nombre guardado del objeto. Los contenedores no se abren automáticamente. Las formas extendidas 7–14 de los argumentos iteran sobre el contenido directo del contenedor dado y no tienen un indicador recursivo.
- `range` — El cuarto argumento de la forma de cuatro argumentos: distancia en celdas. Un valor negativo utiliza la configuración general FindDistance; 0 solo deja coincidencias en la misma celda. Para un artículo en un contenedor, se tiene en cuenta la posición del contenedor en el mundo.
- `distance` — Distancia en celdas en la posición 4 en forma de cinco argumentos. -1 usa FindDistance; el número 0 y superior establece un límite explícito. Este es el radio de búsqueda, no la longitud de la ruta.
- `recursive` - SOLO el quinto argumento en forma de cinco argumentos: 1/true - también busca en subcontenedores cargados, 0/false - solo el nivel superior. Esto no es notoriedad. Cambiar a la forma de seis argumentos cambia el significado de la posición 5.
- `notoriety`: posición de 5 en las formas de argumento 6–14. Reputación del personaje: 0 desconocido, 1 inocente, 2 aliado, 3 atacable, 4 criminal, 5 enemigo, 6 asesino, 7 invulnerable. Puede pasar un número, la cadena "3|6" o una matriz de valores. -1, 0xFFFF o "cualquiera" desactiva el filtro. Cuando el filtro está activo, los artículos quedan excluidos: no tienen notoriedad.
- `nearest` - Posición 6: 1/true - seleccione el carácter adecuado más cercano y, en la forma extendida, 7–14 - el candidato más cercano de cualquier tipo permitido; si la distancia es igual, se utiliza serial. 0/false conserva el orden de búsqueda. En la forma de seis argumentos, se utiliza el orden de búsqueda de elementos normal al proceder a buscar elementos.
- `maxZ` - Posición 7: máxima diferencia de altura absoluta Z con carácter propio. 0 - misma altura; -1 toma FindVertical. Para artículos dentro de un contenedor, se verifica la altura del contenedor. Este no es un número de piso.
- `mobileOnly` — Posición 8: 1/true — deja solo personajes y mobs; 0/false: también permite elementos. Si no hay argumentos, false.
- `itemOnly` — Posición 9: 1/true — dejar solo objetos; 0/false: también permite caracteres. Si falta, false. mobileOnly=true y itemOnly=true simultáneamente dan un resultado vacío.
- `includeIgnored` — Posición 10: 1/true — permitir objetos de IgnoreList; 0/false - exclúyalos. El valor predeterminado es false. El comando IgnoreList en sí no cambia.
- `includeSelf` — Posición 11: 1/true — permite tu propio personaje entre los candidatos mobile; 0/false - excluir. El valor predeterminado es false. No afecta los artículos.
- `aliveOnly` - Posición 12: 1/true - excluye caracteres muertos; 0/false: permite ambos estados. El valor predeterminado es false. Este filtro no verifica el estado del artículo.
- `visibleOnly` - Posición 13: 1/true - requiere verificación positiva IsVisible; 0/false - no lo utilices. El valor predeterminado es false. El comando todavía solo funciona con objetos conocidos por el cliente.
- `nameMask` — Posición 14: parte del texto del nombre, sin distinguir entre mayúsculas y minúsculas. La cadena "orc|troll" permite cualquiera de las dos coincidencias; los delimitadores también pueden ser comas y punto y coma. Una cadena vacía, "cualquiera" o "-1" elimina el filtro. Esta es una búsqueda de subcadenas, no una expresión regular o una máscara con *. Si falta el argumento, el filtro está deshabilitado.

## Valor devuelto

string: Por ejemplo, "0x40001234". Si no se encuentra nada - "". Verifique el resultado comparándolo con una cadena vacía. No lo confundas con la cantidad de objetos encontrados o la cantidad de pasos hasta ellos.

## Comportamiento

- Hay formularios con argumentos 1–14, pero esta no es una firma larga con parámetros omitidos arbitrariamente. Seleccione la línea de sintaxis exacta; Los argumentos se pasan posicionalmente.
- Los formularios 1–5 utilizan la búsqueda normal y actualizan la lista FindItem/FindCount/ de resultados. Para los formularios 6–14, use la cadena devuelta directamente: el filtrado de caracteres se realiza de forma separada y no promete actualizar estos valores compartidos.
- Para formularios cortos, por defecto la búsqueda es en el mundo, cualquier color, distancia FindDistance, sin recursividad. La cadena "my" es una forma abreviada especial de una mochila con subcontenedores.
- La forma de seis argumentos primero busca un carácter coincidente; En ausencia de un filtro de notoriedad y de un personaje adecuado, la búsqueda de objetos es posible. Los formularios 7–14 combinan candidatos resueltos y aplican filtros adicionales.
- El cambio en el número de argumentos de cinco a seis es especialmente importante: recursivo es reemplazado por notoriedad y el más cercano se convierte en el sexto argumento. El valor 1 en la posición 5 significa recorrido inocente, no recursivo.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Encuentra oro en el nivel superior de la mochila y procesa la falta de resultado - guión directo

**Parámetros y flujo de ejecución:**

- 1: type=0x0EED - buscando oro.
- 2: color=-1 — cualquier hue.
- 3: contenedor="backpack" - solo el contenido directo de tu mochila.
- el oro recibe la cadena serial. La verificación gold="" separa el elemento faltante del elemento encontrado. Info(oro) muestra información; el oro no se mueve.

```csharp
var gold = UO.FindType(0x0EED, -1, "backpack");
if (Truth(gold == ""))
{
    UO.Print("Gold was not found in the loaded backpack");
}
else
{
    UO.Print("Gold serial: " + gold);
    UO.Info(gold);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Busque recursivamente un artículo en mochilas cargadas: función de script

**Parámetros y flujo de ejecución:**

- 1: wantedType contiene graphic 0x0EED.
- 2: -1 elimina el filtro de color.
- 3: "backpack" selecciona el contenedor raíz.
- 4: -1 usa el FindDistance actual.
- 5: recursive=1 permite atravesar subcontenedores; esta es una forma de cinco argumentos. El contenido de una bolsa cerrada que el servidor aún no ha enviado no se carga de esta forma.
- AddObject guarda el serial encontrado con el nombre found_gold solo después de verificar el resultado.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var wantedType = 0x0EED;
    var recursive = 1;
    var found = UO.FindType(wantedType, -1, "backpack", -1, recursive);
    if (Truth(found != ""))
    {
        UO.AddObject("found_gold", found);
        UO.Print("Saved object: " + found);
    }
    else
    {
        UO.Print("No matching item in loaded containers");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Encuentra el personaje más cercano con una de dos reputaciones: clase de escenario

**Parámetros y flujo de ejecución:**

- 1: body=-1 permite cualquier body.
- 2: color=-1 permite cualquier color.
- 3: "ground" significa objetos del mundo cargados.
- 4: radio=10 limita la distancia a diez celdas.
- 5: reputación="3|6" - atacable o asesino. Es notoriedad, no recursivo.
- 6: más cercano=1 te pide que elijas el más cercano. El filtro de reputación excluye elementos. El ejemplo solo muestra información y no ataca al objetivo.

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
        var body = -1;
        var radius = 10;
        var reputation = "3|6";
        var nearest = 1;
        var found = UO.FindType(body, -1, "ground", radius, reputation, nearest);
        if (Truth(found != ""))
        {
            UO.Print("Matching mobile: " + found);
            UO.Info(found);
        }
        else
        {
            UO.Print("No matching mobile within the radius");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 4. Los catorce parámetros: una mafia visible en vivo con un nombre adecuado - guión directo

**Parámetros y flujo de ejecución:**

- 1 body=-1 y 2 hue=-1 no limitan el tipo ni el color.
- 3 alcance="ground" - buscar en el mundo; 4 radio=5 - no más de cinco celdas.
- 5 reputación=-1 permite cualquier notoriedad; 6 más cercano=1 selecciona el más cercano.
- 7 maxZ=16 permite diferencias de altura absolutas de hasta 16 unidades.
- 8 mobileOnly=1 excluye elementos; 9 itemOnly=0 no prohíbe mobs.
- 10 includeIgnored=0 conserva el efecto de IgnoreList.
- 11 includeSelf=0 excluye tu personaje.
- 12 aliveOnly=1 y 13 visibleOnly=1 dejan con vida a los candidatos visibles.
- 14 nombres="orc|troll" requiere la subcadena orc o troll en un nombre que el cliente ya conoce. Todos los filtros deben ejecutarse simultáneamente.

```csharp
var body = -1;
var hue = -1;
var scope = "ground";
var radius = 5;
var reputation = -1;
var nearest = 1;
var maxZ = 16;
var mobileOnly = 1;
var itemOnly = 0;
var includeIgnored = 0;
var includeSelf = 0;
var aliveOnly = 1;
var visibleOnly = 1;
var names = "orc|troll";
var found = UO.FindType(body, hue, scope, radius, reputation, nearest, maxZ, mobileOnly, itemOnly, includeIgnored, includeSelf, aliveOnly, visibleOnly, names);
if (Truth(found == ""))
{
    UO.Print("No loaded mobile satisfies every filter");
}
else
{
    UO.Print("Selected serial: " + found);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 5. Forma corta de búsqueda de mochila: función de script

**Parámetros y flujo de ejecución:**

- 1 wantedType=0x0EED es oro.
- 2 "my" es una cadena especial de dos argumentos: selecciona una mochila, incluye recursividad y cualquier color. Aquí el segundo argumento no es hue.
- Para el nivel superior, en lugar de "my", pase "backpack"; para el mundo - "ground". El número en la segunda posición, por el contrario, será un filtro de color.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var wantedType = 0x0EED;
    var found = UO.FindType(wantedType, "my");
    if (Truth(found != ""))
    {
        UO.Print("Found in backpack or a loaded subcontainer: " + found);
    }
    else
    {
        UO.Print("Nothing found");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
