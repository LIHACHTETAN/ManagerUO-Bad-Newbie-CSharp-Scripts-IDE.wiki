# Comandos UO 2

<a name="entry-api-uo-attacknearest"></a>

[Українська](UO-Commands-02#entry-api-uo-attacknearest) · [Русский](RU-UO-Commands-02#entry-api-uo-attacknearest) · [English](EN-UO-Commands-01#entry-api-uo-attacknearest) · [Deutsch](DE-UO-Commands-02#entry-api-uo-attacknearest) · [Français](FR-UO-Commands-02#entry-api-uo-attacknearest) · [Italiano](IT-UO-Commands-02#entry-api-uo-attacknearest) · [Español](ES-UO-Commands-02#entry-api-uo-attacknearest) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-attacknearest) · [日本語](JA-UO-Commands-02#entry-api-uo-attacknearest) · [한국어](KO-UO-Commands-02#entry-api-uo-attacknearest)

<a name="entry-api-uo-attacknearest-uoattacknearest"></a>
## UO.AttackNearest

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-attacknearest-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.AttackNearest(object? notoriety);
int UO.AttackNearest(object? notoriety, object? distance);
int UO.AttackNearest(object? notoriety, object? distance, object? body);
int UO.AttackNearest(object? notoriety, object? distance, object? body, object? maxZ);
int UO.AttackNearest(object? notoriety, object? distance, object? body, object? maxZ, object? nearest);
int UO.AttackNearest(object? notoriety, object? distance, object? body, object? maxZ, object? nearest, object? color);
int UO.AttackNearest(object? notoriety, object? distance, object? body, object? maxZ, object? nearest, object? color, object? classMask);
int UO.AttackNearest(object? notoriety, object? distance, object? body, object? maxZ, object? nearest, object? color, object? classMask, object? aliveOnly);
int UO.AttackNearest(object? notoriety, object? distance, object? body, object? maxZ, object? nearest, object? color, object? classMask, object? aliveOnly, object? visibleOnly);
```

Selecciona un objetivo de combate adecuado y se lo pasa al responsable del ataque. Los filtros limitan los caracteres aceptables; personalizado classMask establece la prioridad de equipo y clase, la opción más cercana dentro de una clase.

<a name="entry-api-uo-attacknearest-parámetros"></a>
### Parámetros

- `notoriety` — Estado de relación con el personaje recibido del servidor: 0 — desconocido, 1 — Inocente, 2 — Aliado, 3 — Gris, 4 — Criminal, 5 — Enemigo, 6 — Asesino, 7 - Invulnerable. El número significa un estado; "5|6" o una serie de números: cualquiera de los anteriores. No es el color de la ropa ni la clase. Un número negativo (normalmente -1), 0xFFFF, "cualquiera", una cadena vacía o una matriz vacía desactivan este filtro por separado. Una cadena no válida sin números válidos no encuentra a nadie. El orden de los estados no establece prioridad. El filtro 5 selecciona Enemigo en lugar de seleccionar automáticamente cualquier NPC/monstruo; Los valores reales dependen del servidor.
- `distance` — Radio horizontal en celdas inclusive: 5 permite la distancia 0..5. La distancia es máxima (abs (dx), abs (dy)), por lo que la diagonal adyacente también es 1. De forma predeterminada o si el número es negativo, se toma UO.FindDistance() en lugar de una búsqueda ilimitada. 0 sale de la misma celda X/Y. No la longitud de la ruta; Los obstáculos y los suelos no se controlan con este parámetro.
- `body` - Gráfico del cuerpo del personaje/NPC, no ID de un personaje específico y no type de la armadura usada. Un número, una cadena hexadecimal, la cadena "0x0190|0x0191" o una matriz de números. 0x0190 (400) - hombre humano; 0x0191 (401) - humana femenina. La máscara une ambos cuerpos. La lista no incluye automáticamente otras razas, fantasmas o transformaciones; tabla de tipos de cuerpos gráficos estándar. Un número negativo (-1 por defecto), 0xFFFF, "cualquiera", una cadena vacía o una matriz vacía sola: cualquier cuerpo. El texto desconocido sin un número válido produce un resultado vacío.
- `maxZ` — Abs máximos (Z del objetivo - Z del propio personaje), inclusive, en unidades Z del mundo. Este no es el número de pisos o celdas X/Y. maxZ=4 con el jugador Z 10 permite el objetivo Z 6..14; 0 requiere exactamente la misma altura. De forma predeterminada/para un número negativo, se toma UO.FindVertical(). En las escaleras, una Z igual puede eliminar el objetivo deseado. Incluso una pequeña diferencia en Z no demuestra la accesibilidad del suelo.
- `nearest` - true/1 selecciona el carácter coincidente más cercano de forma predeterminada; Se permite la misma distancia con un serial más pequeño. false/0 mantiene el primer objeto coincidente en el orden de la lista de clientes, no selecciona el más alejado. Con classMask, se aplica primero la prioridad de clase y luego la distancia dentro de la clase.
- `color` — Tono del propio mobile: int o cadena numérica/hexadecimal. Número negativo (-1 por defecto) y 0xFFFF - cualquier hue; 0 es exactamente hue 0, y no cualquier valor. Ni el color de la franja de notoriedad ni el tono de la ropa. Este parámetro no verifica el color del artículo que se usa.
- `classMask`: nombres de reglas predefinidas por UO.SetClassMask en el mismo tiempo de ejecución del script. Por ejemplo, "DTMH|hunter|spare" - prioridad de izquierda a derecha; También se permite una serie de cadenas. Cualquier nombre, el caso no es importante. Separadores de línea: |, coma o ;. Cualquier nombre desconocido/elemento vacío dentro de la lista anula la selección completa: resultado 0, sin ataque. Esta no es una máscara de bits numérica: 7 no significa tres clases. Un argumento faltante, -1, "-1", "cualquiera", "todos" o la cadena vacía deshabilita por separado el filtro de clase. Mago/Tanque/Arquero no están integrados: sin registrar dichas reglas, no habrá coincidencias.
- `aliveOnly` - true/1 excluye móviles con IsDead != 0; false/0 no agrega esta condición de forma predeterminada. No comparar HP con cero, no buscar elementos del cadáver y no garantizar que el objetivo permanecerá vivo después de ser convocado.
- `visibleOnly` - true/1 requiere IsVisible=1 según el estado actual ClassicUO; false/0 no agrega una condición de forma predeterminada. Esta es la visibilidad del objeto cargado para el cliente, no una verificación de la pared/línea de visión. Para la verificación geométrica hay un UO.CheckLOS separado con coordenadas; el servidor aún puede rechazar la acción.

<a name="entry-api-uo-attacknearest-valor-devuelto"></a>
### Valor devuelto

int - serial seleccionado mobile, o 0 cuando no hay un objetivo adecuado o classMask no es válido. Esta no es una bandera 1/0, ni una body/type, ni una distancia o confirmación de un ataque. ¡Comprueba enemigo! = 0; enemigo == true no es válido en C#: int no se compara con bool. Si ID es distinto de cero, el controlador ClassicUO aún puede mostrar la confirmación del ataque Inocente; el servidor puede rechazar la acción.

<a name="entry-api-uo-attacknearest-comportamiento"></a>
### Comportamiento

- Búsqueda local: sólo móviles ya descargados. se tiene en cuenta Ignore; self está excluido, excepto el includeSelf=true explícito en los comandos que lo admiten. Los contenedores y artículos no son móviles.
- Las condiciones se aplican juntas (AND). Las alternativas válidas dentro de body/notoriedad se combinan a través de OR. La búsqueda no cambia FindItem, FindCount y GetFoundItems.
- En body/notoriedad, la máscara con números válidos usa estos: "cualquier|5" todavía la limita a 5. Los elementos en blanco/no válidos junto a números válidos se ignoran. Sin restricciones, pase -1 por separado. No lleve esta regla a classMask: el nombre de clase desconocido rechaza la lista completa.
- Los equipos no abren una zona del mundo, no corren hacia la meta y no comprueban la transitabilidad de la ruta. Entre la selección y el procesamiento del servidor, el estado del mundo puede cambiar.
- La transmisión de true y 1 es equivalente para las banderas, false y 0 también. Otros números distintos de cero también se convierten a true, pero 8/9 no son modos separados; use claro true/false.
- El nombre es una etiqueta personalizada, no una profesión de servidor. Puedes llamar a la regla DTMH, my_group o cualquier otra palabra. El motor no determina las habilidades/clase en el servidor por el nombre del personaje.
- En caso necesario, un type o una matriz plana significa al menos una cosa de la lista. Una variedad de grupos significa: necesitas al menos una cosa de CADA grupo. Por ejemplo, [cuero, duelas] requiere cuero Y un bastón. Este es un conjunto de alternativas y no un requisito para usar todo el guardarropa enumerado.
- Cualquier artículo usado de prohibido excluye al personaje de esta regla, incluso si se cumplen las requeridas. El cuero más una cadena prohibida no pasa la regla del cuero. Se siguen poniendo a prueba otras reglas.
- Solo se cuentan los artículos cargados que se usan en las capas 1..24, excepto la mochila 21. El contenido de la mochila/cofre, la montura 25, el cargador 26...28 y el banco 29 no se consideran ropa. Compara graphic/type; Las cosas serial, nombre y hue no se utilizan aquí.
- La lista no coincide sin el equipo adecuado cargado. La ausencia de un artículo prohibido en los datos locales no prueba su ausencia en el servidor si el servidor aún no ha enviado el equipo. El cliente no adivina datos ocultos.
- Las reglas pertenecen a un script en tiempo de ejecución, incluidas sus funciones e Incluye; no se transfieren a otros lanzamientos independientes y no se guardan en el perfil. Al comenzar de nuevo, defínalos nuevamente, por ejemplo mediante el procedimiento de configuración general. Un SetClassMask repetido reemplaza la regla con el mismo nombre, solo después de que los nuevos datos se hayan verificado por completo.
- Las matrices se copian durante el registro. Cambiar la matriz original no cambia la regla: repita SetClassMask. Varias reglas de coincidencia se resuelven según el orden de los nombres en classMask. No hay mesas de ropa para servidores estándar.
- 1..9 se admiten argumentos posicionales. Puedes saltarte la cola; para establecer classMask se deben pasar los primeros seis argumentos. Utilice el nombre var para ver el significado de cada posición.
- Se selecciona un objetivo y el ataque se envía una vez. Este no es un ciclo de combate automático. Sin classMask no se realiza el filtro del equipo ni la lectura de ítems.
- Primero los filtros generales, luego la prioridad de izquierda a derecha, luego el más cercano. near=false todavía conserva la prioridad de clase, pero dentro de la primera clase coincidente selecciona el primer mobile en la lista del cliente.
- El antiguo intento de buscar una subcadena en un nombre/título ha sido reemplazado por reglas de equipo. Mueva dichos scripts a un SetClassMask explícito; El nombre del personaje ya no lo identifica como una clase específica.

<a name="entry-api-uo-attacknearest-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-attacknearest-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.AttackNearest(5, 5);
UO.Print("AttackNearest: " + Convert.ToString(result));
```

<a name="entry-api-uo-attacknearest-1-enemigo-más-cercano-en-cinco-celdas-forma-corta---guión-directo"></a>
#### 1. Enemigo más cercano en cinco celdas: forma corta - guión directo

**Parámetros y flujo de ejecución:**

- body=-1, maxZ=FindVertical(), más cercano=true, color=-1, classMask deshabilitado, aliveOnly=false, visibleOnly=false. Para asegurarse de excluir a las personas fallecidas, utilice el formulario completo a continuación.

```csharp
var enemy = UO.AttackNearest(5, 5);
if (Truth(enemy == 0))
{
    return null;
}
UO.AddObject("combat_target", enemy);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-attacknearest-2-sólo-cuerpos-dados-y-la-misma-altura-todas-las-banderas-sin-clases---función-de-script"></a>
#### 2. Sólo cuerpos dados y la misma altura: todas las banderas sin clases - función de script

**Parámetros y flujo de ejecución:**

- maxZ=0 es útil para comparaciones estrictas de altura, pero puede cortar el objetivo en el escalón. visibleOnly no revisa la pared. Los nueve argumentos están firmados; devuelve ID, no true.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var status = "5|6";
    var radius = 8;
    var bodies = "0x0190|0x0191";
    var heightTolerance = 0;
    dynamic chooseNearest = true;
    var bodyHue = -1;
    var equipmentClasses = -1;
    dynamic requireAlive = true;
    dynamic requireVisible = true;
    var enemy = UO.AttackNearest(status, radius, bodies, heightTolerance, chooseNearest, bodyHue, equipmentClasses, requireAlive, requireVisible);
    if (Truth(enemy != 0))
    {
        UO.AddObject("enemy_same_height", enemy);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-attacknearest-3-tus-propios-nombres-tus-propias-cosas-y-orden-de-ataque---clase-de-escenario"></a>
#### 3. Tus propios nombres, tus propias cosas y orden de ataque - clase de escenario

**Parámetros y flujo de ejecución:**

- DTMH se selecciona primero; solo si no hay DTMH adecuados - pesado, entonces cazador. DTMH en las celdas 10 tiene prioridad sobre el pesado en las celdas 2. Para invertir el orden, cambie la línea classMask. De los dos DTMH, se selecciona el más cercano.
- Gear es una función de usuario completamente reducida C#, no un comando separado UO. Las dos matrices en Gear (cuero, duelas) forman dos grupos requeridos. Agregar un tipo al cuero amplía las alternativas; No requiere usar dos prendas de cuero.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var leather = Gear(0x13C4, 0x13C7);
        var staves = Gear(0x0DF0, 0x0E81);
        var chain = Gear(0x13BF, 0x13C0);
        var plate = Gear(0x1415, 0x1411);
        var bows = Gear(0x13B2, 0x0F50);
        UO.SetClassMask("DTMH", Gear(leather, staves), chain);
        UO.SetClassMask("охотник", bows);
        UO.SetClassMask("тяжёлый", plate);
        var notoriety = "5|6";
        var distance = 12;
        var body = -1;
        var maxZ = 8;
        dynamic nearest = true;
        var color = -1;
        var classMask = "DTMH|тяжёлый|охотник";
        dynamic aliveOnly = true;
        dynamic visibleOnly = true;
        var enemy = UO.AttackNearest(notoriety, distance, body, maxZ, nearest, color, classMask, aliveOnly, visibleOnly);
        if (Truth(enemy == 0))
        {
            UO.Print("No matching enemy; no attack sent");
            return null;
        }

        UO.AddObject("selected_enemy", enemy);
        return null;
    }

    dynamic Gear(params dynamic[] values)
    {
        return values;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="entry-api-uo-attacknearest-4-más-cercanofalse-primero-en-la-lista-no-el-más-lejano---script-directo"></a>
#### 4. más cercano=false: primero en la lista, no el más lejano - script directo

**Parámetros y flujo de ejecución:**

- 10 es el radio, 4 es la diferencia permitida Z, ambos -1 después de la bandera desactivan el color y classMask. El orden de la lista de clientes no está garantizado entre actualizaciones mundiales. Para una proximidad predecible, utilice true.

```csharp
dynamic sortByDistance = false;
var target = UO.AttackNearest(5, 10, -1, 4, sortByDistance, -1, -1, true, true);
if (Truth(target == 0))
{
    return null;
}
UO.AddObject("current_enemy", target);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-attacknearest-5-reordenar-grupos-de-usuarios-función-de-secuencia-de-comandos"></a>
#### 5. Reordenar grupos de usuarios: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Sólo cambia el orden de las etiquetas: no es necesario añadir nuevas tablas de ropa ni nombres al cliente. Para evitar recurrir a uno pesado, elimínelo de la prioridad.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var leather = Gear(0x13C4, 0x13C7);
    var staves = Gear(0x0DF0, 0x0E81);
    var chain = Gear(0x13BF, 0x13C0);
    var plate = Gear(0x1415, 0x1411);
    var bows = Gear(0x13B2, 0x0F50);
    UO.SetClassMask("DTMH", Gear(leather, staves), chain);
    UO.SetClassMask("охотник", bows);
    UO.SetClassMask("тяжёлый", plate);
    var priority = "охотник|DTMH|тяжёлый";
    var enemy = UO.AttackNearest(5, 12, -1, 8, true, -1, priority, true, true);
    if (Truth(enemy != 0))
    {
        UO.AddObject("priority_enemy", enemy);
    }

    return null;
}

dynamic Gear(params dynamic[] values)
{
    return values;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-attacknearest-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-attacknearest-uoattacknearestnotoriety--uoattacknearestany"></a>
#### `UO.AttackNearest(notoriety)` — `UO.AttackNearest(Any)`

**Parámetros:** `notoriety` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [AttackNearest]`](ES-Runtime-Helpers-E#helper-e61359b64229721f).
- [`InjectionScript.Runtime.InjectionApiUO.CompactAttackNearest`](ES-Runtime-Helpers-6#helper-6a29afe700d3139b): `CompactAttackNearest(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactAttackNearest(values))
```

<a name="entry-api-uo-attacknearest-uoattacknearestnotoriety-distance--uoattacknearestanyany"></a>
#### `UO.AttackNearest(notoriety, distance)` — `UO.AttackNearest(Any,Any)`

**Parámetros:** `notoriety` (Any), `distance` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [AttackNearest]`](ES-Runtime-Helpers-E#helper-e61359b64229721f).
- [`InjectionScript.Runtime.InjectionApiUO.CompactAttackNearest`](ES-Runtime-Helpers-6#helper-6a29afe700d3139b): `CompactAttackNearest(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactAttackNearest(values))
```

<a name="entry-api-uo-attacknearest-uoattacknearestnotoriety-distance-body--uoattacknearestanyanyany"></a>
#### `UO.AttackNearest(notoriety, distance, body)` — `UO.AttackNearest(Any,Any,Any)`

**Parámetros:** `notoriety` (Any), `distance` (Any), `body` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [AttackNearest]`](ES-Runtime-Helpers-E#helper-e61359b64229721f).
- [`InjectionScript.Runtime.InjectionApiUO.CompactAttackNearest`](ES-Runtime-Helpers-6#helper-6a29afe700d3139b): `CompactAttackNearest(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactAttackNearest(values))
```

<a name="entry-api-uo-attacknearest-uoattacknearestnotoriety-distance-body-maxz--uoattacknearestanyanyanyany"></a>
#### `UO.AttackNearest(notoriety, distance, body, maxZ)` — `UO.AttackNearest(Any,Any,Any,Any)`

**Parámetros:** `notoriety` (Any), `distance` (Any), `body` (Any), `maxZ` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [AttackNearest]`](ES-Runtime-Helpers-E#helper-e61359b64229721f).
- [`InjectionScript.Runtime.InjectionApiUO.CompactAttackNearest`](ES-Runtime-Helpers-6#helper-6a29afe700d3139b): `CompactAttackNearest(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactAttackNearest(values))
```

<a name="entry-api-uo-attacknearest-uoattacknearestnotoriety-distance-body-maxz-nearest--uoattacknearestanyanyanyanyany"></a>
#### `UO.AttackNearest(notoriety, distance, body, maxZ, nearest)` — `UO.AttackNearest(Any,Any,Any,Any,Any)`

**Parámetros:** `notoriety` (Any), `distance` (Any), `body` (Any), `maxZ` (Any), `nearest` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [AttackNearest]`](ES-Runtime-Helpers-E#helper-e61359b64229721f).
- [`InjectionScript.Runtime.InjectionApiUO.CompactAttackNearest`](ES-Runtime-Helpers-6#helper-6a29afe700d3139b): `CompactAttackNearest(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactAttackNearest(values))
```

<a name="entry-api-uo-attacknearest-uoattacknearestnotoriety-distance-body-maxz-nearest-color--uoattacknearestanyanyanyanyanyany"></a>
#### `UO.AttackNearest(notoriety, distance, body, maxZ, nearest, color)` — `UO.AttackNearest(Any,Any,Any,Any,Any,Any)`

**Parámetros:** `notoriety` (Any), `distance` (Any), `body` (Any), `maxZ` (Any), `nearest` (Any), `color` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [AttackNearest]`](ES-Runtime-Helpers-E#helper-e61359b64229721f).
- [`InjectionScript.Runtime.InjectionApiUO.CompactAttackNearest`](ES-Runtime-Helpers-6#helper-6a29afe700d3139b): `CompactAttackNearest(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactAttackNearest(values))
```

<a name="entry-api-uo-attacknearest-uoattacknearestnotoriety-distance-body-maxz-nearest-color-classmask--uoattacknearestanyanyanyanyanyanyany"></a>
#### `UO.AttackNearest(notoriety, distance, body, maxZ, nearest, color, classMask)` — `UO.AttackNearest(Any,Any,Any,Any,Any,Any,Any)`

**Parámetros:** `notoriety` (Any), `distance` (Any), `body` (Any), `maxZ` (Any), `nearest` (Any), `color` (Any), `classMask` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [AttackNearest]`](ES-Runtime-Helpers-E#helper-e61359b64229721f).
- [`InjectionScript.Runtime.InjectionApiUO.CompactAttackNearest`](ES-Runtime-Helpers-6#helper-6a29afe700d3139b): `CompactAttackNearest(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactAttackNearest(values))
```

<a name="entry-api-uo-attacknearest-uoattacknearestnotoriety-distance-body-maxz-nearest-color-classmask-aliveonly--uoattacknearestanyanyanyanyanyanyanyany"></a>
#### `UO.AttackNearest(notoriety, distance, body, maxZ, nearest, color, classMask, aliveOnly)` — `UO.AttackNearest(Any,Any,Any,Any,Any,Any,Any,Any)`

**Parámetros:** `notoriety` (Any), `distance` (Any), `body` (Any), `maxZ` (Any), `nearest` (Any), `color` (Any), `classMask` (Any), `aliveOnly` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [AttackNearest]`](ES-Runtime-Helpers-E#helper-e61359b64229721f).
- [`InjectionScript.Runtime.InjectionApiUO.CompactAttackNearest`](ES-Runtime-Helpers-6#helper-6a29afe700d3139b): `CompactAttackNearest(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactAttackNearest(values))
```

<a name="entry-api-uo-attacknearest-uoattacknearestnotoriety-distance-body-maxz-nearest-color-classmask-aliveonly-visibleonly--uoattacknearestanyanyanyanyanyanyanyanyany"></a>
#### `UO.AttackNearest(notoriety, distance, body, maxZ, nearest, color, classMask, aliveOnly, visibleOnly)` — `UO.AttackNearest(Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parámetros:** `notoriety` (Any), `distance` (Any), `body` (Any), `maxZ` (Any), `nearest` (Any), `color` (Any), `classMask` (Any), `aliveOnly` (Any), `visibleOnly` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [AttackNearest]`](ES-Runtime-Helpers-E#helper-e61359b64229721f).
- [`InjectionScript.Runtime.InjectionApiUO.CompactAttackNearest`](ES-Runtime-Helpers-6#helper-6a29afe700d3139b): `CompactAttackNearest(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactAttackNearest(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-autobuy"></a>

<a name="entry-api-uo-autobuy-uo-autobuy"></a>
<a name="entry-api-uo-autobuy-uoautobuy"></a>
## UO.AutoBuy

[Implementación del punto de entrada](ES-Runtime-Entry-Points#entry-uo-autobuy)

[Українська](UO-Topic-shops-vendors#uo-autobuy) · [English](EN-UO-Topic-shops-vendors#uo-autobuy) · [Русский](RU-UO-Topic-shops-vendors#uo-autobuy) · [Deutsch](DE-UO-Topic-shops-vendors#uo-autobuy) · [Français](FR-UO-Topic-shops-vendors#uo-autobuy) · [Italiano](IT-UO-Topic-shops-vendors#uo-autobuy) · [Español](ES-UO-Topic-shops-vendors#uo-autobuy) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-autobuy) · [日本語](JA-UO-Topic-shops-vendors#uo-autobuy) · [한국어](KO-UO-Topic-shops-vendors#uo-autobuy)

<a name="entry-api-uo-autobuy-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.AutoBuy(object? itemType, object? itemColor, object? quantity);
```

<a name="entry-api-uo-autobuy-finalidad"></a>
### Finalidad

Crea, actualiza o elimina una regla en la lista default de esta ejecución. Una regla nueva se activa, pero una lista desactivada no se activa automáticamente. El perfil gráfico no cambia.

<a name="entry-api-uo-autobuy-parámetros"></a>
### Parámetros

- `type` / `itemType` — Gráfico/tipo exacto del objeto, 0…65535, no su serial.
- `color` / `itemColor` — -1 o 65535 indica cualquier color;0 indica sin teñir. Use 0…65534 para un color exacto.
- `quantity` — Límite positivo de unidades por oferta, como máximo 65535. Cero o un valor negativo elimina la regla, a diferencia de Amount=0 en el DTO tipado. No es una cantidad objetivo en la mochila.

<a name="entry-api-uo-autobuy-valor-devuelto"></a>
### Valor devuelto

`void`. La lectura solo consulta el estado. La escritura configura las próximas acciones correspondientes y no confirma resultados del servidor.

<a name="entry-api-uo-autobuy-ámbito"></a>
### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

<a name="entry-api-uo-autobuy-comportamiento-real"></a>
### Comportamiento real

El controlador procesa una oferta real del vendedor recibida del servidor, aplica límites de cantidad/precio y envía solicitudes de compra/venta. Leer no abre el comercio. El retraso se programa después de la solicitud, no es Wait ni cambia un plazo existente. La automatización del script termina al finalizar su ejecución o detenerla con Stop. Mantenga la ejecución activa durante las acciones deseadas; un script que solo configura reglas y termina no deja un controlador en segundo plano.

La automatización del script funciona mientras su ejecución está activa; finalizar o Stop retira su controlador. En el ejemplo, 5000 es la espera en milisegundos durante la cual abre manualmente la oferta del PNJ deseado. Configurar una regla no abre el comercio ni confirma una transacción.

Se procesan las reglas de todas las listas activadas (`Enabled=true`), con independencia de la lista mostrada por el editor gráfico. Se conserva la lista `default`; las referencias huérfanas se recuperan como listas desactivadas.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

<a name="entry-api-uo-autobuy-ejemplos-independientes"></a>
### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
UO.AutoBuy(0x0E21, -1, 10);
UO.Wait(5000);
```

```csharp
UO.AutoBuy(0x0E21, -1, 10);
UO.Wait(5000);
UO.AutoBuy(0x0E21, -1, 0);
```

<a name="entry-api-uo-autobuy-en-el-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,AutoBuy 0x0E21 -1 10
```

[Compra y venta: propietarios de reglas y ofertas del vendedor](ES-Shop-Lists)


<a name="entry-api-uo-autobuydelay"></a>

<a name="entry-api-uo-autobuydelay-uo-autobuydelay"></a>
<a name="entry-api-uo-autobuydelay-uoautobuydelay"></a>
## UO.AutoBuyDelay

[Implementación del punto de entrada](ES-Runtime-Entry-Points#entry-uo-autobuydelay)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay)

<a name="entry-api-uo-autobuydelay-uo-autobuydelay-signatures"></a>
<a name="entry-api-uo-autobuydelay-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.AutoBuyDelay();
void UO.AutoBuyDelay(int value);
```

<a name="entry-api-uo-autobuydelay-uo-autobuydelay-purpose"></a>
<a name="entry-api-uo-autobuydelay-finalidad"></a>
### Finalidad

Leer sin argumentos; cambiar con un argumento — retraso de las compras automáticas.

<a name="entry-api-uo-autobuydelay-uo-autobuydelay-parameters"></a>
<a name="entry-api-uo-autobuydelay-parámetros"></a>
### Parámetros

| Parámetro | Tipo | Significado |
| --- | --- | --- |
| `value` | `int` | retraso de las compras automáticas. milisegundos. El valor se limita a 0…65535. |

Sin parámetros. → getter.

<a name="entry-api-uo-autobuydelay-uo-autobuydelay-returns"></a>
<a name="entry-api-uo-autobuydelay-valor-devuelto"></a>
### Valor devuelto

`int` — El valor actual; leerlo no inicia una acción. El setter no devuelve un valor.

Valor inicial: `3`.

<a name="entry-api-uo-autobuydelay-uo-autobuydelay-ownership"></a>
<a name="entry-api-uo-autobuydelay-ámbito"></a>
### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

<a name="entry-api-uo-autobuydelay-uo-autobuydelay-behavior"></a>
<a name="entry-api-uo-autobuydelay-comportamiento-real"></a>
### Comportamiento real

El controlador procesa una oferta real del vendedor recibida del servidor, aplica límites de cantidad/precio y envía solicitudes de compra/venta. Leer no abre el comercio. El retraso se programa después de la solicitud, no es Wait ni cambia un plazo existente. La automatización del script termina al finalizar su ejecución o detenerla con Stop. Mantenga la ejecución activa durante las acciones deseadas; un script que solo configura reglas y termina no deja un controlador en segundo plano.

`BackNewbieAutomationManager → per-owner next-operation deadline`.

<a name="entry-api-uo-autobuydelay-uo-autobuydelay-examples"></a>
<a name="entry-api-uo-autobuydelay-ejemplos-independientes"></a>
### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
int current = UO.AutoBuyDelay();
UO.Print("AutoBuyDelay: " + current);
```

```csharp
UO.AutoBuyDelay(70000);
UO.Print("Effective buy delay: " + UO.GetAutoBuyDelay());
```

<a name="entry-api-uo-autobuydelay-uo-autobuydelay-chat"></a>
<a name="entry-api-uo-autobuydelay-en-el-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,AutoBuyDelay
,AutoBuyDelay 250
```

<a name="entry-api-uo-autobuydelay-uo-autobuydelay-related"></a>
<a name="entry-api-uo-autobuydelay-órdenes-relacionadas"></a>
### Órdenes relacionadas

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyRules](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [UO.AutoBuyLists](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuylists)


<a name="entry-api-uo-autobuyenabled"></a>

<a name="entry-api-uo-autobuyenabled-uo-autobuyenabled"></a>
<a name="entry-api-uo-autobuyenabled-uoautobuyenabled"></a>
## UO.AutoBuyEnabled

[Implementación del punto de entrada](ES-Runtime-Entry-Points#entry-uo-autobuyenabled)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled)

<a name="entry-api-uo-autobuyenabled-uo-autobuyenabled-signatures"></a>
<a name="entry-api-uo-autobuyenabled-firmas-de-c"></a>
### Firmas de C

```csharp
bool UO.AutoBuyEnabled();
void UO.AutoBuyEnabled(bool value);
```

<a name="entry-api-uo-autobuyenabled-uo-autobuyenabled-purpose"></a>
<a name="entry-api-uo-autobuyenabled-finalidad"></a>
### Finalidad

Leer sin argumentos; cambiar con un argumento — compra automática.

<a name="entry-api-uo-autobuyenabled-uo-autobuyenabled-parameters"></a>
<a name="entry-api-uo-autobuyenabled-parámetros"></a>
### Parámetros

| Parámetro | Tipo | Significado |
| --- | --- | --- |
| `value` | `bool` | `true` activa la política indicada; `false` la desactiva. |

Sin parámetros. → getter.

<a name="entry-api-uo-autobuyenabled-uo-autobuyenabled-returns"></a>
<a name="entry-api-uo-autobuyenabled-valor-devuelto"></a>
### Valor devuelto

`bool` — El valor actual; leerlo no inicia una acción. El setter no devuelve un valor.

Valor inicial: `false`.

<a name="entry-api-uo-autobuyenabled-uo-autobuyenabled-ownership"></a>
<a name="entry-api-uo-autobuyenabled-ámbito"></a>
### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

<a name="entry-api-uo-autobuyenabled-uo-autobuyenabled-behavior"></a>
<a name="entry-api-uo-autobuyenabled-comportamiento-real"></a>
### Comportamiento real

El controlador procesa una oferta real del vendedor recibida del servidor, aplica límites de cantidad/precio y envía solicitudes de compra/venta. Leer no abre el comercio. El retraso se programa después de la solicitud, no es Wait ni cambia un plazo existente. La automatización del script termina al finalizar su ejecución o detenerla con Stop. Mantenga la ejecución activa durante las acciones deseadas; un script que solo configura reglas y termina no deja un controlador en segundo plano.

`BadNewbieGameplayContexts → BackNewbieAutomationManager.TryAutoBuy`.

<a name="entry-api-uo-autobuyenabled-uo-autobuyenabled-examples"></a>
<a name="entry-api-uo-autobuyenabled-ejemplos-independientes"></a>
### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
bool current = UO.AutoBuyEnabled();
UO.Print("AutoBuyEnabled: " + current);
```

```csharp
UO.AutoBuyRules(new[] { new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10, MaxPrice = 4 } });
UO.AutoBuyEnabled(true);
UO.Print("Buy automation is active for this run.");
UO.Wait(5000);
```

<a name="entry-api-uo-autobuyenabled-uo-autobuyenabled-chat"></a>
<a name="entry-api-uo-autobuyenabled-en-el-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,AutoBuyEnabled
,AutoBuyEnabled true
```

<a name="entry-api-uo-autobuyenabled-uo-autobuyenabled-related"></a>
<a name="entry-api-uo-autobuyenabled-órdenes-relacionadas"></a>
### Órdenes relacionadas

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings) · [UO.AutoBuyDelay](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyRules](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [UO.AutoBuyLists](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuylists)


<a name="entry-api-uo-autobuyex"></a>

<a name="entry-api-uo-autobuyex-uo-autobuyex"></a>
<a name="entry-api-uo-autobuyex-uoautobuyex"></a>
## UO.AutoBuyEx

[Implementación del punto de entrada](ES-Runtime-Entry-Points#entry-uo-autobuyex)

[Українська](UO-Topic-shops-vendors#uo-autobuyex) · [English](EN-UO-Topic-shops-vendors#uo-autobuyex) · [Русский](RU-UO-Topic-shops-vendors#uo-autobuyex) · [Deutsch](DE-UO-Topic-shops-vendors#uo-autobuyex) · [Français](FR-UO-Topic-shops-vendors#uo-autobuyex) · [Italiano](IT-UO-Topic-shops-vendors#uo-autobuyex) · [Español](ES-UO-Topic-shops-vendors#uo-autobuyex) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-autobuyex) · [日本語](JA-UO-Topic-shops-vendors#uo-autobuyex) · [한국어](KO-UO-Topic-shops-vendors#uo-autobuyex)

<a name="entry-api-uo-autobuyex-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.AutoBuyEx(object? itemType, object? itemColor, object? quantity, object? price, object? name);
```

<a name="entry-api-uo-autobuyex-finalidad"></a>
### Finalidad

Crea, actualiza o elimina una regla en la lista default de esta ejecución. Una regla nueva se activa, pero una lista desactivada no se activa automáticamente. El perfil gráfico no cambia.

<a name="entry-api-uo-autobuyex-parámetros"></a>
### Parámetros

- `type` / `itemType` — Gráfico/tipo exacto del objeto, 0…65535, no su serial.
- `color` / `itemColor` — -1 o 65535 indica cualquier color;0 indica sin teñir. Use 0…65534 para un color exacto.
- `quantity` — Límite positivo de unidades por oferta, como máximo 65535. Cero o un valor negativo elimina la regla, a diferencia de Amount=0 en el DTO tipado. No es una cantidad objetivo en la mochila.
- `maxPrice` / `price` — Precio unitario máximo de la oferta del vendedor; 0 es ilimitado. No se usa para botín.
- `name` — Fragmento opcional del nombre sin distinguir mayúsculas; vacío acepta cualquier nombre.

<a name="entry-api-uo-autobuyex-valor-devuelto"></a>
### Valor devuelto

`void`. La lectura solo consulta el estado. La escritura configura las próximas acciones correspondientes y no confirma resultados del servidor.

<a name="entry-api-uo-autobuyex-ámbito"></a>
### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

<a name="entry-api-uo-autobuyex-comportamiento-real"></a>
### Comportamiento real

El controlador procesa una oferta real del vendedor recibida del servidor, aplica límites de cantidad/precio y envía solicitudes de compra/venta. Leer no abre el comercio. El retraso se programa después de la solicitud, no es Wait ni cambia un plazo existente. La automatización del script termina al finalizar su ejecución o detenerla con Stop. Mantenga la ejecución activa durante las acciones deseadas; un script que solo configura reglas y termina no deja un controlador en segundo plano.

La automatización del script funciona mientras su ejecución está activa; finalizar o Stop retira su controlador. En el ejemplo, 5000 es la espera en milisegundos durante la cual abre manualmente la oferta del PNJ deseado. Configurar una regla no abre el comercio ni confirma una transacción.

Se procesan las reglas de todas las listas activadas (`Enabled=true`), con independencia de la lista mostrada por el editor gráfico. Se conserva la lista `default`; las referencias huérfanas se recuperan como listas desactivadas.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

<a name="entry-api-uo-autobuyex-ejemplos-independientes"></a>
### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
UO.AutoBuyEx(0x0E21, -1, 10, 4, "");
UO.Wait(5000);
```

```csharp
UO.AutoBuyEx(0x0E21, 0, 5, 4, "bandage");
UO.Wait(5000);
UO.AutoBuyEx(0x0E21, 0, 0, 0, "");
```

<a name="entry-api-uo-autobuyex-en-el-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,AutoBuyEx 0x0E21 -1 10 4 ""
```

[Compra y venta: propietarios de reglas y ofertas del vendedor](ES-Shop-Lists)


<a name="entry-api-uo-autobuylists"></a>

<a name="entry-api-uo-autobuylists-uo-autobuylists"></a>
<a name="entry-api-uo-autobuylists-uoautobuylists"></a>
## UO.AutoBuyLists

[Implementación del punto de entrada](ES-Runtime-Entry-Points#entry-uo-autobuylists)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuylists)

<a name="entry-api-uo-autobuylists-uo-autobuylists-signatures"></a>
<a name="entry-api-uo-autobuylists-firmas-de-c"></a>
### Firmas de C

```csharp
ClassicUO.CSharp.GameplayRuleList[] UO.AutoBuyLists();
void UO.AutoBuyLists(ClassicUO.CSharp.GameplayRuleList[] value);
```

<a name="entry-api-uo-autobuylists-uo-autobuylists-purpose"></a>
<a name="entry-api-uo-autobuylists-finalidad"></a>
### Finalidad

Leer sin argumentos; cambiar con un argumento — listas de reglas de compra.

<a name="entry-api-uo-autobuylists-uo-autobuylists-parameters"></a>
<a name="entry-api-uo-autobuylists-parámetros"></a>
### Parámetros

| Parámetro | Tipo | Significado |
| --- | --- | --- |
| `value` | `GameplayRuleList[]` | C# usa un array tipado: la lectura devuelve una copia independiente y la escritura reemplaza todo el array. Modificar solo el objeto devuelto no cambia la automatización. El chat recibe JSON con nombres de campos snake_case. |

Sin parámetros. → getter.

<a name="entry-api-uo-autobuylists-uo-autobuylists-returns"></a>
<a name="entry-api-uo-autobuylists-valor-devuelto"></a>
### Valor devuelto

`GameplayRuleList[]` — C# usa un array tipado: la lectura devuelve una copia independiente y la escritura reemplaza todo el array. Modificar solo el objeto devuelto no cambia la automatización. El chat recibe JSON con nombres de campos snake_case.

Valor inicial: `[{"Id":"default","Name":"Default","Enabled":true}]`.

<a name="entry-api-uo-autobuylists-uo-autobuylists-ownership"></a>
<a name="entry-api-uo-autobuylists-ámbito"></a>
### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

<a name="entry-api-uo-autobuylists-uo-autobuylists-behavior"></a>
<a name="entry-api-uo-autobuylists-comportamiento-real"></a>
### Comportamiento real

El controlador procesa una oferta real del vendedor recibida del servidor, aplica límites de cantidad/precio y envía solicitudes de compra/venta. Leer no abre el comercio. El retraso se programa después de la solicitud, no es Wait ni cambia un plazo existente. La automatización del script termina al finalizar su ejecución o detenerla con Stop. Mantenga la ejecución activa durante las acciones deseadas; un script que solo configura reglas y termina no deja un controlador en segundo plano.

`typed C# DTO[] ↔ JSON native value → BackNewbieRuleLists.IsEnabled`.

Se procesan las reglas de todas las listas activadas (`Enabled=true`), con independencia de la lista mostrada por el editor gráfico. Se conserva la lista `default`; las referencias huérfanas se recuperan como listas desactivadas.

<a name="entry-api-uo-autobuylists-uo-autobuylists-fields"></a>
<a name="entry-api-uo-autobuylists-campos-del-elemento"></a>
### Campos del elemento

| C# / JSON | Tipo | Significado |
| --- | --- | --- |
| `Id` / `id` | `string` | ID de lista; inicialmente default. |
| `Name` / `name` | `string` | Etiqueta visible, no un filtro de nombre. |
| `Enabled` / `enabled` | `bool` | `true` activa la política indicada; `false` la desactiva. |


<a name="entry-api-uo-autobuylists-uo-autobuylists-examples"></a>
<a name="entry-api-uo-autobuylists-ejemplos-independientes"></a>
### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
foreach (var list in UO.AutoBuyLists())
    UO.Print(list.Id + ": " + list.Name + " enabled=" + list.Enabled);
```

```csharp
UO.AutoBuyLists(new[]
{
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true },
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "supplies", Name = "Supplies", Enabled = false }
});
UO.Print("Lists: " + UO.AutoBuyLists().Length);
```

<a name="entry-api-uo-autobuylists-uo-autobuylists-chat"></a>
<a name="entry-api-uo-autobuylists-en-el-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,AutoBuyLists
,AutoBuyLists '[{"id":"default","name":"Default","enabled":true}]'
```

<a name="entry-api-uo-autobuylists-uo-autobuylists-related"></a>
<a name="entry-api-uo-autobuylists-órdenes-relacionadas"></a>
### Órdenes relacionadas

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyDelay](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyRules](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules)


<a name="entry-api-uo-autobuyrules"></a>

<a name="entry-api-uo-autobuyrules-uo-autobuyrules"></a>
<a name="entry-api-uo-autobuyrules-uoautobuyrules"></a>
## UO.AutoBuyRules

[Implementación del punto de entrada](ES-Runtime-Entry-Points#entry-uo-autobuyrules)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules)

<a name="entry-api-uo-autobuyrules-uo-autobuyrules-signatures"></a>
<a name="entry-api-uo-autobuyrules-firmas-de-c"></a>
### Firmas de C

```csharp
ClassicUO.CSharp.GameplayItemRule[] UO.AutoBuyRules();
void UO.AutoBuyRules(ClassicUO.CSharp.GameplayItemRule[] value);
```

<a name="entry-api-uo-autobuyrules-uo-autobuyrules-purpose"></a>
<a name="entry-api-uo-autobuyrules-finalidad"></a>
### Finalidad

Leer sin argumentos; cambiar con un argumento — reglas de compra.

<a name="entry-api-uo-autobuyrules-uo-autobuyrules-parameters"></a>
<a name="entry-api-uo-autobuyrules-parámetros"></a>
### Parámetros

| Parámetro | Tipo | Significado |
| --- | --- | --- |
| `value` | `GameplayItemRule[]` | C# usa un array tipado: la lectura devuelve una copia independiente y la escritura reemplaza todo el array. Modificar solo el objeto devuelto no cambia la automatización. El chat recibe JSON con nombres de campos snake_case. |

Sin parámetros. → getter.

<a name="entry-api-uo-autobuyrules-uo-autobuyrules-returns"></a>
<a name="entry-api-uo-autobuyrules-valor-devuelto"></a>
### Valor devuelto

`GameplayItemRule[]` — C# usa un array tipado: la lectura devuelve una copia independiente y la escritura reemplaza todo el array. Modificar solo el objeto devuelto no cambia la automatización. El chat recibe JSON con nombres de campos snake_case.

Valor inicial: `[]`.

<a name="entry-api-uo-autobuyrules-uo-autobuyrules-ownership"></a>
<a name="entry-api-uo-autobuyrules-ámbito"></a>
### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

<a name="entry-api-uo-autobuyrules-uo-autobuyrules-behavior"></a>
<a name="entry-api-uo-autobuyrules-comportamiento-real"></a>
### Comportamiento real

El controlador procesa una oferta real del vendedor recibida del servidor, aplica límites de cantidad/precio y envía solicitudes de compra/venta. Leer no abre el comercio. El retraso se programa después de la solicitud, no es Wait ni cambia un plazo existente. La automatización del script termina al finalizar su ejecución o detenerla con Stop. Mantenga la ejecución activa durante las acciones deseadas; un script que solo configura reglas y termina no deja un controlador en segundo plano.

`typed C# DTO[] ↔ JSON native value → owner Profile data → BackNewbieAutomationManager`.

Se procesan las reglas de todas las listas activadas (`Enabled=true`), con independencia de la lista mostrada por el editor gráfico. Se conserva la lista `default`; las referencias huérfanas se recuperan como listas desactivadas.

<a name="entry-api-uo-autobuyrules-uo-autobuyrules-fields"></a>
<a name="entry-api-uo-autobuyrules-campos-del-elemento"></a>
### Campos del elemento

| C# / JSON | Tipo | Significado |
| --- | --- | --- |
| `ListId` / `list_id` | `string` | ID de lista; inicialmente default. |
| `Name` / `name` | `string` | Etiqueta visible, no un filtro de nombre. |
| `Graphic` / `graphic` | `ushort` | Gráfico/tipo exacto del objeto, 0…65535, no su serial. |
| `Hue` / `hue` | `ushort` | Color exacto 0…65535 cuando AnyHue=false. |
| `AnyHue` / `any_hue` | `bool` | true acepta cualquier color. |
| `Amount` / `amount` | `ushort` | 0 significa toda la pila disponible; en otro caso limita la cantidad. Para el vendedor cubre las líneas de esta regla dentro de una oferta. |
| `MaxPrice` / `max_price` | `uint` | Precio unitario máximo de la oferta del vendedor; 0 es ilimitado. No se usa para botín. |
| `MatchName` / `match_name` | `string` | Fragmento opcional del nombre sin distinguir mayúsculas; vacío acepta cualquier nombre. |
| `Enabled` / `enabled` | `bool` | La regla se aplica solo con true y si su lista también tiene Enabled=true. |


<a name="entry-api-uo-autobuyrules-uo-autobuyrules-examples"></a>
<a name="entry-api-uo-autobuyrules-ejemplos-independientes"></a>
### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
global::ClassicUO.CSharp.GameplayItemRule[] rules = UO.AutoBuyRules();
foreach (var rule in rules)
    UO.Print(rule.Name + " type=0x" + rule.Graphic.ToString("X4") + " enabled=" + rule.Enabled);
```

```csharp
UO.AutoBuyRules(new[]
{
    new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10, MaxPrice = 4 }
});
UO.Print("Rules: " + UO.AutoBuyRules().Length);
```

<a name="entry-api-uo-autobuyrules-uo-autobuyrules-chat"></a>
<a name="entry-api-uo-autobuyrules-en-el-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,AutoBuyRules
,AutoBuyRules '[{"list_id":"default","name":"Bandages","graphic":3617,"hue":0,"any_hue":true,"amount":10,"max_price":4,"match_name":"","enabled":true}]'
```

<a name="entry-api-uo-autobuyrules-uo-autobuyrules-related"></a>
<a name="entry-api-uo-autobuyrules-órdenes-relacionadas"></a>
### Órdenes relacionadas

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyDelay](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyLists](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuylists)


<a name="entry-api-uo-autoclosedoordelayms"></a>

<a name="entry-api-uo-autoclosedoordelayms-uo-autoclosedoordelayms"></a>
<a name="entry-api-uo-autoclosedoordelayms-uoautoclosedoordelayms"></a>
## UO.AutoCloseDoorDelayMs

[Implementación del punto de entrada](ES-Runtime-Entry-Points#entry-uo-autoclosedoordelayms)

[Українська](UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [English](EN-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [Русский](RU-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [Français](FR-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [Italiano](IT-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [Español](ES-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [日本語](JA-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [한국어](KO-UO-Topic-gameplay-settings#uo-autoclosedoordelayms)

<a name="entry-api-uo-autoclosedoordelayms-uo-autoclosedoordelayms-signatures"></a>
<a name="entry-api-uo-autoclosedoordelayms-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.AutoCloseDoorDelayMs();
void UO.AutoCloseDoorDelayMs(int value);
```

<a name="entry-api-uo-autoclosedoordelayms-uo-autoclosedoordelayms-purpose"></a>
<a name="entry-api-uo-autoclosedoordelayms-finalidad"></a>
### Finalidad

Leer sin argumentos; cambiar con un argumento — retraso del cierre de puertas.

<a name="entry-api-uo-autoclosedoordelayms-uo-autoclosedoordelayms-parameters"></a>
<a name="entry-api-uo-autoclosedoordelayms-parámetros"></a>
### Parámetros

| Parámetro | Tipo | Significado |
| --- | --- | --- |
| `value` | `int` | retraso del cierre de puertas. milisegundos. El valor se limita a 0…5000. |

Sin parámetros. → getter.

<a name="entry-api-uo-autoclosedoordelayms-uo-autoclosedoordelayms-returns"></a>
<a name="entry-api-uo-autoclosedoordelayms-valor-devuelto"></a>
### Valor devuelto

`int` — El valor actual; leerlo no inicia una acción. El setter no devuelve un valor.

Valor inicial: `0`.

<a name="entry-api-uo-autoclosedoordelayms-uo-autoclosedoordelayms-ownership"></a>
<a name="entry-api-uo-autoclosedoordelayms-ámbito"></a>
### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

<a name="entry-api-uo-autoclosedoordelayms-uo-autoclosedoordelayms-behavior"></a>
<a name="entry-api-uo-autoclosedoordelayms-comportamiento-real"></a>
### Comportamiento real

El controlador recuerda una puerta atravesada y los ajustes de su propietario. Cierra solo una puerta observada abierta desde una posición alcanzable. Stop cancela acciones pendientes; el retraso no cambia las reglas del servidor.

`InjectionRuntimeState.AutoCloseDoorDelayMs → PendingAutoCloseDoor owner → PlayerMobile.TryCloseTrackedDoor`.

<a name="entry-api-uo-autoclosedoordelayms-uo-autoclosedoordelayms-examples"></a>
<a name="entry-api-uo-autoclosedoordelayms-ejemplos-independientes"></a>
### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
int current = UO.AutoCloseDoorDelayMs();
UO.Print("AutoCloseDoorDelayMs: " + current);
```

```csharp
UO.AutoCloseDoorDelayMs(7000);
int applied = UO.AutoCloseDoorDelayMs();
UO.Print("Clamped delay: " + applied);
```

<a name="entry-api-uo-autoclosedoordelayms-uo-autoclosedoordelayms-chat"></a>
<a name="entry-api-uo-autoclosedoordelayms-en-el-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,AutoCloseDoorDelayMs
,AutoCloseDoorDelayMs 250
```

<a name="entry-api-uo-autoclosedoordelayms-uo-autoclosedoordelayms-related"></a>
<a name="entry-api-uo-autoclosedoordelayms-órdenes-relacionadas"></a>
### Órdenes relacionadas

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings) · [UO.AutoCloseDoors](ES-UO-Topic-gameplay-settings#uo-autoclosedoors)


<a name="entry-api-uo-autoclosedoors"></a>

<a name="entry-api-uo-autoclosedoors-uo-autoclosedoors"></a>
<a name="entry-api-uo-autoclosedoors-uoautoclosedoors"></a>
## UO.AutoCloseDoors

[Implementación del punto de entrada](ES-Runtime-Entry-Points#entry-uo-autoclosedoors)

[Українська](UO-Topic-gameplay-settings#uo-autoclosedoors) · [English](EN-UO-Topic-gameplay-settings#uo-autoclosedoors) · [Русский](RU-UO-Topic-gameplay-settings#uo-autoclosedoors) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-autoclosedoors) · [Français](FR-UO-Topic-gameplay-settings#uo-autoclosedoors) · [Italiano](IT-UO-Topic-gameplay-settings#uo-autoclosedoors) · [Español](ES-UO-Topic-gameplay-settings#uo-autoclosedoors) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-autoclosedoors) · [日本語](JA-UO-Topic-gameplay-settings#uo-autoclosedoors) · [한국어](KO-UO-Topic-gameplay-settings#uo-autoclosedoors)

<a name="entry-api-uo-autoclosedoors-uo-autoclosedoors-signatures"></a>
<a name="entry-api-uo-autoclosedoors-firmas-de-c"></a>
### Firmas de C

```csharp
bool UO.AutoCloseDoors();
void UO.AutoCloseDoors(bool value);
```

<a name="entry-api-uo-autoclosedoors-uo-autoclosedoors-purpose"></a>
<a name="entry-api-uo-autoclosedoors-finalidad"></a>
### Finalidad

Leer sin argumentos; cambiar con un argumento — cierre de puertas detrás del jugador.

<a name="entry-api-uo-autoclosedoors-uo-autoclosedoors-parameters"></a>
<a name="entry-api-uo-autoclosedoors-parámetros"></a>
### Parámetros

| Parámetro | Tipo | Significado |
| --- | --- | --- |
| `value` | `bool` | `true` activa la política indicada; `false` la desactiva. |

Sin parámetros. → getter.

<a name="entry-api-uo-autoclosedoors-uo-autoclosedoors-returns"></a>
<a name="entry-api-uo-autoclosedoors-valor-devuelto"></a>
### Valor devuelto

`bool` — El valor actual; leerlo no inicia una acción. El setter no devuelve un valor.

Valor inicial: `false`.

<a name="entry-api-uo-autoclosedoors-uo-autoclosedoors-ownership"></a>
<a name="entry-api-uo-autoclosedoors-ámbito"></a>
### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

<a name="entry-api-uo-autoclosedoors-uo-autoclosedoors-behavior"></a>
<a name="entry-api-uo-autoclosedoors-comportamiento-real"></a>
### Comportamiento real

El controlador recuerda una puerta atravesada y los ajustes de su propietario. Cierra solo una puerta observada abierta desde una posición alcanzable. Stop cancela acciones pendientes; el retraso no cambia las reglas del servidor.

`PlayerMobile.TrackDoorForAutoClose / UpdateTrackedDoorMovement / TryCloseTrackedDoor`.

<a name="entry-api-uo-autoclosedoors-uo-autoclosedoors-examples"></a>
<a name="entry-api-uo-autoclosedoors-ejemplos-independientes"></a>
### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
bool current = UO.AutoCloseDoors();
UO.Print("AutoCloseDoors: " + current);
```

```csharp
UO.AutoCloseDoors(true);
UO.AutoCloseDoorDelayMs(250);
UO.Print("Doors close behind this script after " + UO.AutoCloseDoorDelayMs() + " ms.");
```

<a name="entry-api-uo-autoclosedoors-uo-autoclosedoors-chat"></a>
<a name="entry-api-uo-autoclosedoors-en-el-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,AutoCloseDoors
,AutoCloseDoors true
```

<a name="entry-api-uo-autoclosedoors-uo-autoclosedoors-related"></a>
<a name="entry-api-uo-autoclosedoors-órdenes-relacionadas"></a>
### Órdenes relacionadas

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings) · [UO.AutoCloseDoorDelayMs](ES-UO-Topic-gameplay-settings#uo-autoclosedoordelayms)


<a name="entry-api-uo-autolootbagserial"></a>

<a name="entry-api-uo-autolootbagserial-uo-autolootbagserial"></a>
<a name="entry-api-uo-autolootbagserial-uoautolootbagserial"></a>
## UO.AutoLootBagSerial

[Implementación del punto de entrada](ES-Runtime-Entry-Points#entry-uo-autolootbagserial)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial)

<a name="entry-api-uo-autolootbagserial-uo-autolootbagserial-signatures"></a>
<a name="entry-api-uo-autolootbagserial-firmas-de-c"></a>
### Firmas de C

```csharp
uint UO.AutoLootBagSerial();
void UO.AutoLootBagSerial(uint value);
```

<a name="entry-api-uo-autolootbagserial-uo-autolootbagserial-purpose"></a>
<a name="entry-api-uo-autolootbagserial-finalidad"></a>
### Finalidad

Leer sin argumentos; cambiar con un argumento — bolsa de destino del botín.

<a name="entry-api-uo-autolootbagserial-uo-autolootbagserial-parameters"></a>
<a name="entry-api-uo-autolootbagserial-parámetros"></a>
### Parámetros

| Parámetro | Tipo | Significado |
| --- | --- | --- |
| `value` | `uint` | Serial de un contenedor cargado; `0` representa la mochila actual. Establecer una bolsa desconocida o inadecuada no la hace accesible. |

Sin parámetros. → getter.

<a name="entry-api-uo-autolootbagserial-uo-autolootbagserial-returns"></a>
<a name="entry-api-uo-autolootbagserial-valor-devuelto"></a>
### Valor devuelto

`uint` — El valor actual; leerlo no inicia una acción. El setter no devuelve un valor.

Valor inicial: `0`.

<a name="entry-api-uo-autolootbagserial-uo-autolootbagserial-ownership"></a>
<a name="entry-api-uo-autolootbagserial-ámbito"></a>
### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

<a name="entry-api-uo-autolootbagserial-uo-autolootbagserial-behavior"></a>
<a name="entry-api-uo-autolootbagserial-comportamiento-real"></a>
### Comportamiento real

Un controlador de sesión independiente revisa objetos ya cargados y reglas activadas. Requiere un contenedor/cadáver accesible o recogida del suelo permitida, y una bolsa adecuada. Leer no carga contenido oculto; el servidor confirma el traslado. La automatización del script termina al finalizar su ejecución o detenerla con Stop. Mantenga la ejecución activa durante las acciones deseadas; un script que solo configura reglas y termina no deja un controlador en segundo plano.

`BackNewbieAutomationManager.ResolveLootBag → script pickup/drop request`.

<a name="entry-api-uo-autolootbagserial-uo-autolootbagserial-examples"></a>
<a name="entry-api-uo-autolootbagserial-ejemplos-independientes"></a>
### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
uint current = UO.AutoLootBagSerial();
UO.Print("AutoLootBagSerial: " + current);
```

```csharp
UO.AutoLootBagSerial(0u);
uint configuredBag = UO.AutoLootBagSerial();
UO.Print(configuredBag == 0 ? "Destination: current backpack" : "Bag: 0x" + configuredBag.ToString("X8"));
```

<a name="entry-api-uo-autolootbagserial-uo-autolootbagserial-chat"></a>
<a name="entry-api-uo-autolootbagserial-en-el-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,AutoLootBagSerial
,AutoLootBagSerial 0u
```

<a name="entry-api-uo-autolootbagserial-uo-autolootbagserial-related"></a>
<a name="entry-api-uo-autolootbagserial-órdenes-relacionadas"></a>
### Órdenes relacionadas

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings) · [UO.AutoLootEnabled](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [UO.AutoLootDelay](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [UO.AutoLootRules](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootrules)


<a name="entry-api-uo-autolootdelay"></a>

<a name="entry-api-uo-autolootdelay-uo-autolootdelay"></a>
<a name="entry-api-uo-autolootdelay-uoautolootdelay"></a>
## UO.AutoLootDelay

[Implementación del punto de entrada](ES-Runtime-Entry-Points#entry-uo-autolootdelay)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay)

<a name="entry-api-uo-autolootdelay-uo-autolootdelay-signatures"></a>
<a name="entry-api-uo-autolootdelay-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.AutoLootDelay();
void UO.AutoLootDelay(int value);
```

<a name="entry-api-uo-autolootdelay-uo-autolootdelay-purpose"></a>
<a name="entry-api-uo-autolootdelay-finalidad"></a>
### Finalidad

Leer sin argumentos; cambiar con un argumento — retraso de recogida del botín.

<a name="entry-api-uo-autolootdelay-uo-autolootdelay-parameters"></a>
<a name="entry-api-uo-autolootdelay-parámetros"></a>
### Parámetros

| Parámetro | Tipo | Significado |
| --- | --- | --- |
| `value` | `int` | retraso de recogida del botín. milisegundos. El valor se limita a 0…10000. |

Sin parámetros. → getter.

<a name="entry-api-uo-autolootdelay-uo-autolootdelay-returns"></a>
<a name="entry-api-uo-autolootdelay-valor-devuelto"></a>
### Valor devuelto

`int` — El valor actual; leerlo no inicia una acción. El setter no devuelve un valor.

Valor inicial: `600`.

<a name="entry-api-uo-autolootdelay-uo-autolootdelay-ownership"></a>
<a name="entry-api-uo-autolootdelay-ámbito"></a>
### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

<a name="entry-api-uo-autolootdelay-uo-autolootdelay-behavior"></a>
<a name="entry-api-uo-autolootdelay-comportamiento-real"></a>
### Comportamiento real

Un controlador de sesión independiente revisa objetos ya cargados y reglas activadas. Requiere un contenedor/cadáver accesible o recogida del suelo permitida, y una bolsa adecuada. Leer no carga contenido oculto; el servidor confirma el traslado. La automatización del script termina al finalizar su ejecución o detenerla con Stop. Mantenga la ejecución activa durante las acciones deseadas; un script que solo configura reglas y termina no deja un controlador en segundo plano.

`BackNewbieAutomationManager → per-owner next-operation deadline`.

<a name="entry-api-uo-autolootdelay-uo-autolootdelay-examples"></a>
<a name="entry-api-uo-autolootdelay-ejemplos-independientes"></a>
### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
int current = UO.AutoLootDelay();
UO.Print("AutoLootDelay: " + current);
```

```csharp
UO.AutoLootDelay(750);
UO.Print("Applied: " + UO.AutoLootDelay());
```

<a name="entry-api-uo-autolootdelay-uo-autolootdelay-chat"></a>
<a name="entry-api-uo-autolootdelay-en-el-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,AutoLootDelay
,AutoLootDelay 750
```

<a name="entry-api-uo-autolootdelay-uo-autolootdelay-related"></a>
<a name="entry-api-uo-autolootdelay-órdenes-relacionadas"></a>
### Órdenes relacionadas

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings) · [UO.AutoLootEnabled](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [UO.AutoLootRules](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [UO.AutoLootLists](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootlists)


<a name="entry-api-uo-autolootenabled"></a>

<a name="entry-api-uo-autolootenabled-uo-autolootenabled"></a>
<a name="entry-api-uo-autolootenabled-uoautolootenabled"></a>
## UO.AutoLootEnabled

[Implementación del punto de entrada](ES-Runtime-Entry-Points#entry-uo-autolootenabled)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled)

<a name="entry-api-uo-autolootenabled-uo-autolootenabled-signatures"></a>
<a name="entry-api-uo-autolootenabled-firmas-de-c"></a>
### Firmas de C

```csharp
bool UO.AutoLootEnabled();
void UO.AutoLootEnabled(bool value);
```

<a name="entry-api-uo-autolootenabled-uo-autolootenabled-purpose"></a>
<a name="entry-api-uo-autolootenabled-finalidad"></a>
### Finalidad

Leer sin argumentos; cambiar con un argumento — recogida automática del botín.

<a name="entry-api-uo-autolootenabled-uo-autolootenabled-parameters"></a>
<a name="entry-api-uo-autolootenabled-parámetros"></a>
### Parámetros

| Parámetro | Tipo | Significado |
| --- | --- | --- |
| `value` | `bool` | `true` activa la política indicada; `false` la desactiva. |

Sin parámetros. → getter.

<a name="entry-api-uo-autolootenabled-uo-autolootenabled-returns"></a>
<a name="entry-api-uo-autolootenabled-valor-devuelto"></a>
### Valor devuelto

`bool` — El valor actual; leerlo no inicia una acción. El setter no devuelve un valor.

Valor inicial: `false`.

<a name="entry-api-uo-autolootenabled-uo-autolootenabled-ownership"></a>
<a name="entry-api-uo-autolootenabled-ámbito"></a>
### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

<a name="entry-api-uo-autolootenabled-uo-autolootenabled-behavior"></a>
<a name="entry-api-uo-autolootenabled-comportamiento-real"></a>
### Comportamiento real

Un controlador de sesión independiente revisa objetos ya cargados y reglas activadas. Requiere un contenedor/cadáver accesible o recogida del suelo permitida, y una bolsa adecuada. Leer no carga contenido oculto; el servidor confirma el traslado. La automatización del script termina al finalizar su ejecución o detenerla con Stop. Mantenga la ejecución activa durante las acciones deseadas; un script que solo configura reglas y termina no deja un controlador en segundo plano.

`BadNewbieGameplayContexts → BackNewbieAutomationManager.Update`.

<a name="entry-api-uo-autolootenabled-uo-autolootenabled-examples"></a>
<a name="entry-api-uo-autolootenabled-ejemplos-independientes"></a>
### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
bool current = UO.AutoLootEnabled();
UO.Print("AutoLootEnabled: " + current);
```

```csharp
UO.AutoLootRules(new[] { new global::ClassicUO.CSharp.GameplayItemRule { Name = "Gold", Graphic = 0x0EED, AnyHue = true, Amount = 0 } });
UO.AutoLootEnabled(true);
UO.Print("Loot automation is active for this run.");
UO.Wait(5000);
```

<a name="entry-api-uo-autolootenabled-uo-autolootenabled-chat"></a>
<a name="entry-api-uo-autolootenabled-en-el-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,AutoLootEnabled
,AutoLootEnabled true
```

<a name="entry-api-uo-autolootenabled-uo-autolootenabled-related"></a>
<a name="entry-api-uo-autolootenabled-órdenes-relacionadas"></a>
### Órdenes relacionadas

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings) · [UO.AutoLootDelay](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [UO.AutoLootRules](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [UO.AutoLootLists](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootlists)


<a name="entry-api-uo-autolootfromground"></a>

<a name="entry-api-uo-autolootfromground-uo-autolootfromground"></a>
<a name="entry-api-uo-autolootfromground-uoautolootfromground"></a>
## UO.AutoLootFromGround

[Implementación del punto de entrada](ES-Runtime-Entry-Points#entry-uo-autolootfromground)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground)

<a name="entry-api-uo-autolootfromground-uo-autolootfromground-signatures"></a>
<a name="entry-api-uo-autolootfromground-firmas-de-c"></a>
### Firmas de C

```csharp
bool UO.AutoLootFromGround();
void UO.AutoLootFromGround(bool value);
```

<a name="entry-api-uo-autolootfromground-uo-autolootfromground-purpose"></a>
<a name="entry-api-uo-autolootfromground-finalidad"></a>
### Finalidad

Leer sin argumentos; cambiar con un argumento — recogida desde el suelo.

<a name="entry-api-uo-autolootfromground-uo-autolootfromground-parameters"></a>
<a name="entry-api-uo-autolootfromground-parámetros"></a>
### Parámetros

| Parámetro | Tipo | Significado |
| --- | --- | --- |
| `value` | `bool` | `true` activa la política indicada; `false` la desactiva. |

Sin parámetros. → getter.

<a name="entry-api-uo-autolootfromground-uo-autolootfromground-returns"></a>
<a name="entry-api-uo-autolootfromground-valor-devuelto"></a>
### Valor devuelto

`bool` — El valor actual; leerlo no inicia una acción. El setter no devuelve un valor.

Valor inicial: `false`.

<a name="entry-api-uo-autolootfromground-uo-autolootfromground-ownership"></a>
<a name="entry-api-uo-autolootfromground-ámbito"></a>
### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

<a name="entry-api-uo-autolootfromground-uo-autolootfromground-behavior"></a>
<a name="entry-api-uo-autolootfromground-comportamiento-real"></a>
### Comportamiento real

Un controlador de sesión independiente revisa objetos ya cargados y reglas activadas. Requiere un contenedor/cadáver accesible o recogida del suelo permitida, y una bolsa adecuada. Leer no carga contenido oculto; el servidor confirma el traslado. La automatización del script termina al finalizar su ejecución o detenerla con Stop. Mantenga la ejecución activa durante las acciones deseadas; un script que solo configura reglas y termina no deja un controlador en segundo plano.

`BackNewbieAutomationManager.IsLootSourceAllowed`.

<a name="entry-api-uo-autolootfromground-uo-autolootfromground-examples"></a>
<a name="entry-api-uo-autolootfromground-ejemplos-independientes"></a>
### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
bool current = UO.AutoLootFromGround();
UO.Print("AutoLootFromGround: " + current);
```

```csharp
UO.AutoLootFromGround(true);
UO.AutoLootRange(2);
UO.Print("Ground sources: " + UO.AutoLootFromGround());
```

<a name="entry-api-uo-autolootfromground-uo-autolootfromground-chat"></a>
<a name="entry-api-uo-autolootfromground-en-el-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,AutoLootFromGround
,AutoLootFromGround true
```

<a name="entry-api-uo-autolootfromground-uo-autolootfromground-related"></a>
<a name="entry-api-uo-autolootfromground-órdenes-relacionadas"></a>
### Órdenes relacionadas

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings) · [UO.AutoLootEnabled](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [UO.AutoLootDelay](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [UO.AutoLootRules](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootrules)


<a name="entry-api-uo-autolootlists"></a>

<a name="entry-api-uo-autolootlists-uo-autolootlists"></a>
<a name="entry-api-uo-autolootlists-uoautolootlists"></a>
## UO.AutoLootLists

[Implementación del punto de entrada](ES-Runtime-Entry-Points#entry-uo-autolootlists)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootlists)

<a name="entry-api-uo-autolootlists-uo-autolootlists-signatures"></a>
<a name="entry-api-uo-autolootlists-firmas-de-c"></a>
### Firmas de C

```csharp
ClassicUO.CSharp.GameplayRuleList[] UO.AutoLootLists();
void UO.AutoLootLists(ClassicUO.CSharp.GameplayRuleList[] value);
```

<a name="entry-api-uo-autolootlists-uo-autolootlists-purpose"></a>
<a name="entry-api-uo-autolootlists-finalidad"></a>
### Finalidad

Leer sin argumentos; cambiar con un argumento — listas de reglas de botín.

<a name="entry-api-uo-autolootlists-uo-autolootlists-parameters"></a>
<a name="entry-api-uo-autolootlists-parámetros"></a>
### Parámetros

| Parámetro | Tipo | Significado |
| --- | --- | --- |
| `value` | `GameplayRuleList[]` | C# usa un array tipado: la lectura devuelve una copia independiente y la escritura reemplaza todo el array. Modificar solo el objeto devuelto no cambia la automatización. El chat recibe JSON con nombres de campos snake_case. |

Sin parámetros. → getter.

<a name="entry-api-uo-autolootlists-uo-autolootlists-returns"></a>
<a name="entry-api-uo-autolootlists-valor-devuelto"></a>
### Valor devuelto

`GameplayRuleList[]` — C# usa un array tipado: la lectura devuelve una copia independiente y la escritura reemplaza todo el array. Modificar solo el objeto devuelto no cambia la automatización. El chat recibe JSON con nombres de campos snake_case.

Valor inicial: `[{"Id":"default","Name":"Default","Enabled":true}]`.

<a name="entry-api-uo-autolootlists-uo-autolootlists-ownership"></a>
<a name="entry-api-uo-autolootlists-ámbito"></a>
### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

<a name="entry-api-uo-autolootlists-uo-autolootlists-behavior"></a>
<a name="entry-api-uo-autolootlists-comportamiento-real"></a>
### Comportamiento real

Un controlador de sesión independiente revisa objetos ya cargados y reglas activadas. Requiere un contenedor/cadáver accesible o recogida del suelo permitida, y una bolsa adecuada. Leer no carga contenido oculto; el servidor confirma el traslado. La automatización del script termina al finalizar su ejecución o detenerla con Stop. Mantenga la ejecución activa durante las acciones deseadas; un script que solo configura reglas y termina no deja un controlador en segundo plano.

`typed C# DTO[] ↔ JSON native value → BackNewbieRuleLists.IsEnabled`.

Se procesan las reglas de todas las listas activadas (`Enabled=true`), con independencia de la lista mostrada por el editor gráfico. Se conserva la lista `default`; las referencias huérfanas se recuperan como listas desactivadas.

<a name="entry-api-uo-autolootlists-uo-autolootlists-fields"></a>
<a name="entry-api-uo-autolootlists-campos-del-elemento"></a>
### Campos del elemento

| C# / JSON | Tipo | Significado |
| --- | --- | --- |
| `Id` / `id` | `string` | ID de lista; inicialmente default. |
| `Name` / `name` | `string` | Etiqueta visible, no un filtro de nombre. |
| `Enabled` / `enabled` | `bool` | `true` activa la política indicada; `false` la desactiva. |


<a name="entry-api-uo-autolootlists-uo-autolootlists-examples"></a>
<a name="entry-api-uo-autolootlists-ejemplos-independientes"></a>
### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
foreach (var list in UO.AutoLootLists())
    UO.Print(list.Id + ": " + list.Name + " enabled=" + list.Enabled);
```

```csharp
UO.AutoLootLists(new[]
{
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true },
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "supplies", Name = "Supplies", Enabled = false }
});
UO.Print("Lists: " + UO.AutoLootLists().Length);
```

<a name="entry-api-uo-autolootlists-uo-autolootlists-chat"></a>
<a name="entry-api-uo-autolootlists-en-el-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,AutoLootLists
,AutoLootLists '[{"id":"default","name":"Default","enabled":true}]'
```

<a name="entry-api-uo-autolootlists-uo-autolootlists-related"></a>
<a name="entry-api-uo-autolootlists-órdenes-relacionadas"></a>
### Órdenes relacionadas

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings) · [UO.AutoLootEnabled](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [UO.AutoLootDelay](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [UO.AutoLootRules](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootrules)


<a name="entry-api-uo-autolootrange"></a>

<a name="entry-api-uo-autolootrange-uo-autolootrange"></a>
<a name="entry-api-uo-autolootrange-uoautolootrange"></a>
## UO.AutoLootRange

[Implementación del punto de entrada](ES-Runtime-Entry-Points#entry-uo-autolootrange)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootrange)

<a name="entry-api-uo-autolootrange-uo-autolootrange-signatures"></a>
<a name="entry-api-uo-autolootrange-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.AutoLootRange();
void UO.AutoLootRange(int value);
```

<a name="entry-api-uo-autolootrange-uo-autolootrange-purpose"></a>
<a name="entry-api-uo-autolootrange-finalidad"></a>
### Finalidad

Leer sin argumentos; cambiar con un argumento — radio de recogida.

<a name="entry-api-uo-autolootrange-uo-autolootrange-parameters"></a>
<a name="entry-api-uo-autolootrange-parámetros"></a>
### Parámetros

| Parámetro | Tipo | Significado |
| --- | --- | --- |
| `value` | `int` | radio de recogida. casillas del mundo. El valor se limita a 0…30. |

Sin parámetros. → getter.

<a name="entry-api-uo-autolootrange-uo-autolootrange-returns"></a>
<a name="entry-api-uo-autolootrange-valor-devuelto"></a>
### Valor devuelto

`int` — El valor actual; leerlo no inicia una acción. El setter no devuelve un valor.

Valor inicial: `2`.

<a name="entry-api-uo-autolootrange-uo-autolootrange-ownership"></a>
<a name="entry-api-uo-autolootrange-ámbito"></a>
### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

<a name="entry-api-uo-autolootrange-uo-autolootrange-behavior"></a>
<a name="entry-api-uo-autolootrange-comportamiento-real"></a>
### Comportamiento real

Un controlador de sesión independiente revisa objetos ya cargados y reglas activadas. Requiere un contenedor/cadáver accesible o recogida del suelo permitida, y una bolsa adecuada. Leer no carga contenido oculto; el servidor confirma el traslado. La automatización del script termina al finalizar su ejecución o detenerla con Stop. Mantenga la ejecución activa durante las acciones deseadas; un script que solo configura reglas y termina no deja un controlador en segundo plano.

`BackNewbieAutomationManager.IsLootSourceAllowed`.

<a name="entry-api-uo-autolootrange-uo-autolootrange-examples"></a>
<a name="entry-api-uo-autolootrange-ejemplos-independientes"></a>
### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
int current = UO.AutoLootRange();
UO.Print("AutoLootRange: " + current);
```

```csharp
UO.AutoLootRange(3);
UO.Print("Applied: " + UO.AutoLootRange());
```

<a name="entry-api-uo-autolootrange-uo-autolootrange-chat"></a>
<a name="entry-api-uo-autolootrange-en-el-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,AutoLootRange
,AutoLootRange 3
```

<a name="entry-api-uo-autolootrange-uo-autolootrange-related"></a>
<a name="entry-api-uo-autolootrange-órdenes-relacionadas"></a>
### Órdenes relacionadas

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings) · [UO.AutoLootEnabled](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [UO.AutoLootDelay](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [UO.AutoLootRules](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootrules)


<a name="entry-api-uo-autolootrules"></a>

<a name="entry-api-uo-autolootrules-uo-autolootrules"></a>
<a name="entry-api-uo-autolootrules-uoautolootrules"></a>
## UO.AutoLootRules

[Implementación del punto de entrada](ES-Runtime-Entry-Points#entry-uo-autolootrules)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootrules)

<a name="entry-api-uo-autolootrules-uo-autolootrules-signatures"></a>
<a name="entry-api-uo-autolootrules-firmas-de-c"></a>
### Firmas de C

```csharp
ClassicUO.CSharp.GameplayItemRule[] UO.AutoLootRules();
void UO.AutoLootRules(ClassicUO.CSharp.GameplayItemRule[] value);
```

<a name="entry-api-uo-autolootrules-uo-autolootrules-purpose"></a>
<a name="entry-api-uo-autolootrules-finalidad"></a>
### Finalidad

Leer sin argumentos; cambiar con un argumento — reglas de botín.

<a name="entry-api-uo-autolootrules-uo-autolootrules-parameters"></a>
<a name="entry-api-uo-autolootrules-parámetros"></a>
### Parámetros

| Parámetro | Tipo | Significado |
| --- | --- | --- |
| `value` | `GameplayItemRule[]` | C# usa un array tipado: la lectura devuelve una copia independiente y la escritura reemplaza todo el array. Modificar solo el objeto devuelto no cambia la automatización. El chat recibe JSON con nombres de campos snake_case. |

Sin parámetros. → getter.

<a name="entry-api-uo-autolootrules-uo-autolootrules-returns"></a>
<a name="entry-api-uo-autolootrules-valor-devuelto"></a>
### Valor devuelto

`GameplayItemRule[]` — C# usa un array tipado: la lectura devuelve una copia independiente y la escritura reemplaza todo el array. Modificar solo el objeto devuelto no cambia la automatización. El chat recibe JSON con nombres de campos snake_case.

Valor inicial: `[]`.

<a name="entry-api-uo-autolootrules-uo-autolootrules-ownership"></a>
<a name="entry-api-uo-autolootrules-ámbito"></a>
### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

<a name="entry-api-uo-autolootrules-uo-autolootrules-behavior"></a>
<a name="entry-api-uo-autolootrules-comportamiento-real"></a>
### Comportamiento real

Un controlador de sesión independiente revisa objetos ya cargados y reglas activadas. Requiere un contenedor/cadáver accesible o recogida del suelo permitida, y una bolsa adecuada. Leer no carga contenido oculto; el servidor confirma el traslado. La automatización del script termina al finalizar su ejecución o detenerla con Stop. Mantenga la ejecución activa durante las acciones deseadas; un script que solo configura reglas y termina no deja un controlador en segundo plano.

`typed C# DTO[] ↔ JSON native value → owner Profile data → BackNewbieAutomationManager`.

Se procesan las reglas de todas las listas activadas (`Enabled=true`), con independencia de la lista mostrada por el editor gráfico. Se conserva la lista `default`; las referencias huérfanas se recuperan como listas desactivadas.

<a name="entry-api-uo-autolootrules-uo-autolootrules-fields"></a>
<a name="entry-api-uo-autolootrules-campos-del-elemento"></a>
### Campos del elemento

| C# / JSON | Tipo | Significado |
| --- | --- | --- |
| `ListId` / `list_id` | `string` | ID de lista; inicialmente default. |
| `Name` / `name` | `string` | Etiqueta visible, no un filtro de nombre. |
| `Graphic` / `graphic` | `ushort` | Gráfico/tipo exacto del objeto, 0…65535, no su serial. |
| `Hue` / `hue` | `ushort` | Color exacto 0…65535 cuando AnyHue=false. |
| `AnyHue` / `any_hue` | `bool` | true acepta cualquier color. |
| `Amount` / `amount` | `ushort` | 0 significa toda la pila disponible; en otro caso limita la cantidad. Para el vendedor cubre las líneas de esta regla dentro de una oferta. |
| `MaxPrice` / `max_price` | `uint` | Precio unitario máximo de la oferta del vendedor; 0 es ilimitado. No se usa para botín. |
| `MatchName` / `match_name` | `string` | Fragmento opcional del nombre sin distinguir mayúsculas; vacío acepta cualquier nombre. |
| `Enabled` / `enabled` | `bool` | La regla se aplica solo con true y si su lista también tiene Enabled=true. |


<a name="entry-api-uo-autolootrules-uo-autolootrules-examples"></a>
<a name="entry-api-uo-autolootrules-ejemplos-independientes"></a>
### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
global::ClassicUO.CSharp.GameplayItemRule[] rules = UO.AutoLootRules();
foreach (var rule in rules)
    UO.Print(rule.Name + " type=0x" + rule.Graphic.ToString("X4") + " enabled=" + rule.Enabled);
```

```csharp
UO.AutoLootRules(new[]
{
    new global::ClassicUO.CSharp.GameplayItemRule { Name = "Gold", Graphic = 0x0EED, AnyHue = true, Amount = 0 }
});
UO.Print("Rules: " + UO.AutoLootRules().Length);
```

<a name="entry-api-uo-autolootrules-uo-autolootrules-chat"></a>
<a name="entry-api-uo-autolootrules-en-el-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,AutoLootRules
,AutoLootRules '[{"list_id":"default","name":"Gold","graphic":3821,"hue":0,"any_hue":true,"amount":0,"max_price":0,"match_name":"","enabled":true}]'
```

<a name="entry-api-uo-autolootrules-uo-autolootrules-related"></a>
<a name="entry-api-uo-autolootrules-órdenes-relacionadas"></a>
### Órdenes relacionadas

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings) · [UO.AutoLootEnabled](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [UO.AutoLootDelay](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [UO.AutoLootLists](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootlists)


<a name="entry-api-uo-automenu"></a>

[Українська](UO-Commands-02#entry-api-uo-automenu) · [Русский](RU-UO-Commands-02#entry-api-uo-automenu) · [English](EN-UO-Commands-02#entry-api-uo-automenu) · [Deutsch](DE-UO-Commands-02#entry-api-uo-automenu) · [Français](FR-UO-Commands-02#entry-api-uo-automenu) · [Italiano](IT-UO-Commands-02#entry-api-uo-automenu) · [Español](ES-UO-Commands-02#entry-api-uo-automenu) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-automenu) · [日本語](JA-UO-Commands-02#entry-api-uo-automenu) · [한국어](KO-UO-Commands-02#entry-api-uo-automenu)

<a name="entry-api-uo-automenu-uoautomenu"></a>
## UO.AutoMenu

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-automenu-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.AutoMenu(object? prompt, object? choice);
```

En cada actualización, el cliente busca un menú abierto con `prompt` en su título y una opción con `choice`, sin distinguir mayúsculas. La regla puede responder de nuevo mientras su propietario esté activo o hasta una cancelación explícita.

<a name="entry-api-uo-automenu-parámetros"></a>
### Parámetros

- `prompt`: subcadena del título del menú del servidor.
- `choice`: subcadena de la firma del elemento del menú.

<a name="entry-api-uo-automenu-valor-devuelto"></a>
### Valor devuelto

`void`. La llamada solo registra un gancho y no informa si se encontró el menú o si el elemento se seleccionó exitosamente.

<a name="entry-api-uo-automenu-comportamiento"></a>
### Comportamiento

- En cada actualización, el cliente busca un menú abierto con `prompt` en su título y una opción con `choice`, sin distinguir mayúsculas. La regla puede responder de nuevo mientras su propietario esté activo o hasta una cancelación explícita.


<!-- MENU-HOOK-OWNER-LIFETIME -->
<a name="entry-api-uo-automenu-duración-de-las-respuestas-automáticas"></a>
### Duración de las respuestas automáticas

Una regla creada por un script pertenece a esa ejecución y a la invocación actual del procedimiento nombrado en segundo plano. Stop, la finalización normal o una excepción no controlada del propietario hacen caducar automáticamente sus reglas.

`UO.WaitMenu` consume cada regla tras una selección correcta. `UO.AutoMenu` y `UO.VendorMenu` con dos argumentos pueden responder repetidamente solo mientras el propietario esté activo. «Persistente» significa repetible durante esa vida útil.

Detener un procedimiento en segundo plano conserva las reglas del procedimiento principal, de otros scripts y los ajustes manuales de la consola. `UO.CancelMenu()` sigue borrando explícitamente todas las respuestas automáticas del cliente; no lo añadas a `finally` para limpiar al propietario.

`UO.MenuHookPresent()` elimina los registros caducados y devuelve `1` si el cliente tiene alguna regla activa de cualquier propietario; en caso contrario, `0`.

En los ejemplos con registro, `UO.Wait(10000)` mantiene activo al propietario durante una espera de 10 segundos. No abre un menú: abre el objeto de juego adecuado durante ese tiempo. Las reglas no utilizadas caducan al finalizar su propietario.

<!-- END-MENU-HOOK-OWNER-LIFETIME -->

<a name="entry-api-uo-automenu-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-automenu-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.AutoMenu");
UO.AutoMenu("Choose material", "Copper");
// Mantener activo al propietario mientras se espera el menú.
UO.Wait(10000);
```

<a name="entry-api-uo-automenu-1-espere-un-menú-con-el-título-elegir-material-y-seleccione-el-elemento-con-el-texto-cobre---guión-directo"></a>
#### 1. Espere un menú con el título "Elegir material" y seleccione el elemento con el texto "Cobre". - guión directo

**Parámetros y flujo de ejecución:**

- Espere un menú con el título "Elegir material" y seleccione el elemento con el texto "Cobre".

```csharp
UO.AutoMenu("Choose material", "Copper");
// Mantener activo al propietario mientras se espera el menú.
UO.Wait(10000);
```

<a name="entry-api-uo-automenu-2-las-subcadenas-se-comparan-sin-distinguir-entre-mayúsculas-y-minúsculas-el-gancho-también-afecta-a-los-menús-coincidentes-posteriores---función-de-guión"></a>
#### 2. Las subcadenas se comparan sin distinguir entre mayúsculas y minúsculas; El gancho también afecta a los menús coincidentes posteriores. - función de guión

**Parámetros y flujo de ejecución:**

- Las subcadenas se comparan sin distinguir entre mayúsculas y minúsculas; El gancho también afecta a los menús coincidentes posteriores.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var menuCaption = "choose color";
    var itemCaption = "blue";
    UO.AutoMenu(menuCaption, itemCaption);
    // Mantener activo al propietario mientras se espera el menú.
    UO.Wait(10000);
    return null;
}
```

<a name="entry-api-uo-automenu-3-la-regla-pertenece-a-esta-ejecución--clase-del-escenario"></a>
#### 3. La regla pertenece a esta ejecución — clase del escenario

**Parámetros y flujo de ejecución:**

- Esta regla caduca automáticamente al terminar su propietario; las reglas de otros propietarios siguen activas.
- Se pueden realizar otras acciones del script antes de que aparezca el menú.


```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.AutoMenu("Choose material", "Iron");
        // Mantener activo al propietario mientras se espera el menú.
        UO.Wait(10000);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-automenu-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-automenu-uoautomenuprompt-choice--uoautomenuanyany"></a>
#### `UO.AutoMenu(prompt, choice)` — `UO.AutoMenu(Any,Any)`

**Parámetros:** `prompt` (Any), `choice` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-B#helper-b5a1aaeac4db1917).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddMenuHook`](ES-Runtime-Helpers-6#helper-62800ff204dc86e1): `bridge.AddMenuHook(arguments[0].ToString(), arguments[1].ToString(), true)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ES-Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[0].ToString()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "automenu":

                    if (arguments.Length >= 2) bridge.AddMenuHook(arguments[0].ToString(), arguments[1].ToString(), true);

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-autonavigatearoundobstacles"></a>

<a name="entry-api-uo-autonavigatearoundobstacles-uo-autonavigatearoundobstacles"></a>
<a name="entry-api-uo-autonavigatearoundobstacles-uoautonavigatearoundobstacles"></a>
## UO.AutoNavigateAroundObstacles

[Implementación del punto de entrada](ES-Runtime-Entry-Points#entry-uo-autonavigatearoundobstacles)

[Українська](UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [English](EN-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [Русский](RU-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [Français](FR-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [Italiano](IT-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [Español](ES-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [日本語](JA-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [한국어](KO-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles)

<a name="entry-api-uo-autonavigatearoundobstacles-uo-autonavigatearoundobstacles-signatures"></a>
<a name="entry-api-uo-autonavigatearoundobstacles-firmas-de-c"></a>
### Firmas de C

```csharp
bool UO.AutoNavigateAroundObstacles();
void UO.AutoNavigateAroundObstacles(bool value);
```

<a name="entry-api-uo-autonavigatearoundobstacles-uo-autonavigatearoundobstacles-purpose"></a>
<a name="entry-api-uo-autonavigatearoundobstacles-finalidad"></a>
### Finalidad

Leer sin argumentos; cambiar con un argumento — evasión de obstáculos para Step.

<a name="entry-api-uo-autonavigatearoundobstacles-uo-autonavigatearoundobstacles-parameters"></a>
<a name="entry-api-uo-autonavigatearoundobstacles-parámetros"></a>
### Parámetros

| Parámetro | Tipo | Significado |
| --- | --- | --- |
| `value` | `bool` | `true` activa la política indicada; `false` la desactiva. |

Sin parámetros. → getter.

<a name="entry-api-uo-autonavigatearoundobstacles-uo-autonavigatearoundobstacles-returns"></a>
<a name="entry-api-uo-autonavigatearoundobstacles-valor-devuelto"></a>
### Valor devuelto

`bool` — El valor actual; leerlo no inicia una acción. El setter no devuelve un valor.

Valor inicial: `false`.

<a name="entry-api-uo-autonavigatearoundobstacles-uo-autonavigatearoundobstacles-ownership"></a>
<a name="entry-api-uo-autonavigatearoundobstacles-ámbito"></a>
### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

<a name="entry-api-uo-autonavigatearoundobstacles-uo-autonavigatearoundobstacles-behavior"></a>
<a name="entry-api-uo-autonavigatearoundobstacles-comportamiento-real"></a>
### Comportamiento real

Los comandos Step usan el planificador local y limitado de desvíos. La búsqueda avanza en pasos pequeños; un presupuesto 0 desactiva los desvíos. Se comprueba la próxima casilla incluso con anticipación 0. Las rutas MoveTo tienen parámetros explícitos propios.

`ClassicUOInjectionApiBridge.SelectScriptStep → BackNewbieObstaclePlanner.BeginAhead / Advance`.

<a name="entry-api-uo-autonavigatearoundobstacles-uo-autonavigatearoundobstacles-examples"></a>
<a name="entry-api-uo-autonavigatearoundobstacles-ejemplos-independientes"></a>
### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
bool current = UO.AutoNavigateAroundObstacles();
UO.Print("AutoNavigateAroundObstacles: " + current);
```

```csharp
UO.AutoNavigateAroundObstacles(true);
UO.ObstacleScanDistance(3);
UO.ObstacleLookAhead(4);
UO.Print("Step result: " + UO.Step(0, false));
```

<a name="entry-api-uo-autonavigatearoundobstacles-uo-autonavigatearoundobstacles-chat"></a>
<a name="entry-api-uo-autonavigatearoundobstacles-en-el-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,AutoNavigateAroundObstacles
,AutoNavigateAroundObstacles true
```

<a name="entry-api-uo-autonavigatearoundobstacles-uo-autonavigatearoundobstacles-related"></a>
<a name="entry-api-uo-autonavigatearoundobstacles-órdenes-relacionadas"></a>
### Órdenes relacionadas

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings) · [UO.ObstacleScanDistance](ES-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [UO.ObstacleLookAhead](ES-UO-Topic-gameplay-settings#uo-obstaclelookahead)


<a name="entry-api-uo-autosell"></a>

<a name="entry-api-uo-autosell-uo-autosell"></a>
<a name="entry-api-uo-autosell-uoautosell"></a>
## UO.AutoSell

[Implementación del punto de entrada](ES-Runtime-Entry-Points#entry-uo-autosell)

[Українська](UO-Topic-shops-vendors#uo-autosell) · [English](EN-UO-Topic-shops-vendors#uo-autosell) · [Русский](RU-UO-Topic-shops-vendors#uo-autosell) · [Deutsch](DE-UO-Topic-shops-vendors#uo-autosell) · [Français](FR-UO-Topic-shops-vendors#uo-autosell) · [Italiano](IT-UO-Topic-shops-vendors#uo-autosell) · [Español](ES-UO-Topic-shops-vendors#uo-autosell) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-autosell) · [日本語](JA-UO-Topic-shops-vendors#uo-autosell) · [한국어](KO-UO-Topic-shops-vendors#uo-autosell)

<a name="entry-api-uo-autosell-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.AutoSell(object? itemType, object? itemColor, object? quantity);
```

<a name="entry-api-uo-autosell-finalidad"></a>
### Finalidad

Crea, actualiza o elimina una regla en la lista default de esta ejecución. Una regla nueva se activa, pero una lista desactivada no se activa automáticamente. El perfil gráfico no cambia.

<a name="entry-api-uo-autosell-parámetros"></a>
### Parámetros

- `type` / `itemType` — Gráfico/tipo exacto del objeto, 0…65535, no su serial.
- `color` / `itemColor` — -1 o 65535 indica cualquier color;0 indica sin teñir. Use 0…65534 para un color exacto.
- `quantity` — Límite positivo de unidades por oferta, como máximo 65535. Cero o un valor negativo elimina la regla, a diferencia de Amount=0 en el DTO tipado. No es una cantidad objetivo en la mochila.

<a name="entry-api-uo-autosell-valor-devuelto"></a>
### Valor devuelto

`void`. La lectura solo consulta el estado. La escritura configura las próximas acciones correspondientes y no confirma resultados del servidor.

<a name="entry-api-uo-autosell-ámbito"></a>
### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

<a name="entry-api-uo-autosell-comportamiento-real"></a>
### Comportamiento real

El controlador procesa una oferta real del vendedor recibida del servidor, aplica límites de cantidad/precio y envía solicitudes de compra/venta. Leer no abre el comercio. El retraso se programa después de la solicitud, no es Wait ni cambia un plazo existente. La automatización del script termina al finalizar su ejecución o detenerla con Stop. Mantenga la ejecución activa durante las acciones deseadas; un script que solo configura reglas y termina no deja un controlador en segundo plano.

La automatización del script funciona mientras su ejecución está activa; finalizar o Stop retira su controlador. En el ejemplo, 5000 es la espera en milisegundos durante la cual abre manualmente la oferta del PNJ deseado. Configurar una regla no abre el comercio ni confirma una transacción.

Se procesan las reglas de todas las listas activadas (`Enabled=true`), con independencia de la lista mostrada por el editor gráfico. Se conserva la lista `default`; las referencias huérfanas se recuperan como listas desactivadas.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

<a name="entry-api-uo-autosell-ejemplos-independientes"></a>
### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
UO.AutoSell(0x0F51, -1, 3);
UO.Wait(5000);
```

```csharp
UO.AutoSell(0x0F51, -1, 3);
UO.Wait(5000);
UO.AutoSell(0x0F51, -1, 0);
```

<a name="entry-api-uo-autosell-en-el-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,AutoSell 0x0F51 -1 3
```

[Compra y venta: propietarios de reglas y ofertas del vendedor](ES-Shop-Lists)


<a name="entry-api-uo-autoselldelay"></a>

<a name="entry-api-uo-autoselldelay-uo-autoselldelay"></a>
<a name="entry-api-uo-autoselldelay-uoautoselldelay"></a>
## UO.AutoSellDelay

[Implementación del punto de entrada](ES-Runtime-Entry-Points#entry-uo-autoselldelay)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay)

<a name="entry-api-uo-autoselldelay-uo-autoselldelay-signatures"></a>
<a name="entry-api-uo-autoselldelay-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.AutoSellDelay();
void UO.AutoSellDelay(int value);
```

<a name="entry-api-uo-autoselldelay-uo-autoselldelay-purpose"></a>
<a name="entry-api-uo-autoselldelay-finalidad"></a>
### Finalidad

Leer sin argumentos; cambiar con un argumento — retraso de las ventas automáticas.

<a name="entry-api-uo-autoselldelay-uo-autoselldelay-parameters"></a>
<a name="entry-api-uo-autoselldelay-parámetros"></a>
### Parámetros

| Parámetro | Tipo | Significado |
| --- | --- | --- |
| `value` | `int` | retraso de las ventas automáticas. milisegundos. El valor se limita a 0…65535. |

Sin parámetros. → getter.

<a name="entry-api-uo-autoselldelay-uo-autoselldelay-returns"></a>
<a name="entry-api-uo-autoselldelay-valor-devuelto"></a>
### Valor devuelto

`int` — El valor actual; leerlo no inicia una acción. El setter no devuelve un valor.

Valor inicial: `3`.

<a name="entry-api-uo-autoselldelay-uo-autoselldelay-ownership"></a>
<a name="entry-api-uo-autoselldelay-ámbito"></a>
### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

<a name="entry-api-uo-autoselldelay-uo-autoselldelay-behavior"></a>
<a name="entry-api-uo-autoselldelay-comportamiento-real"></a>
### Comportamiento real

El controlador procesa una oferta real del vendedor recibida del servidor, aplica límites de cantidad/precio y envía solicitudes de compra/venta. Leer no abre el comercio. El retraso se programa después de la solicitud, no es Wait ni cambia un plazo existente. La automatización del script termina al finalizar su ejecución o detenerla con Stop. Mantenga la ejecución activa durante las acciones deseadas; un script que solo configura reglas y termina no deja un controlador en segundo plano.

`BackNewbieAutomationManager → per-owner next-operation deadline`.

<a name="entry-api-uo-autoselldelay-uo-autoselldelay-examples"></a>
<a name="entry-api-uo-autoselldelay-ejemplos-independientes"></a>
### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
int current = UO.AutoSellDelay();
UO.Print("AutoSellDelay: " + current);
```

```csharp
UO.AutoSellDelay(0);
UO.Print("No additional sell delay: " + UO.GetAutoSellDelay());
```

<a name="entry-api-uo-autoselldelay-uo-autoselldelay-chat"></a>
<a name="entry-api-uo-autoselldelay-en-el-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,AutoSellDelay
,AutoSellDelay 250
```

<a name="entry-api-uo-autoselldelay-uo-autoselldelay-related"></a>
<a name="entry-api-uo-autoselldelay-órdenes-relacionadas"></a>
### Órdenes relacionadas

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyDelay](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyRules](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules)


<a name="entry-api-uo-autosellenabled"></a>

<a name="entry-api-uo-autosellenabled-uo-autosellenabled"></a>
<a name="entry-api-uo-autosellenabled-uoautosellenabled"></a>
## UO.AutoSellEnabled

[Implementación del punto de entrada](ES-Runtime-Entry-Points#entry-uo-autosellenabled)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled)

<a name="entry-api-uo-autosellenabled-uo-autosellenabled-signatures"></a>
<a name="entry-api-uo-autosellenabled-firmas-de-c"></a>
### Firmas de C

```csharp
bool UO.AutoSellEnabled();
void UO.AutoSellEnabled(bool value);
```

<a name="entry-api-uo-autosellenabled-uo-autosellenabled-purpose"></a>
<a name="entry-api-uo-autosellenabled-finalidad"></a>
### Finalidad

Leer sin argumentos; cambiar con un argumento — venta automática.

<a name="entry-api-uo-autosellenabled-uo-autosellenabled-parameters"></a>
<a name="entry-api-uo-autosellenabled-parámetros"></a>
### Parámetros

| Parámetro | Tipo | Significado |
| --- | --- | --- |
| `value` | `bool` | `true` activa la política indicada; `false` la desactiva. |

Sin parámetros. → getter.

<a name="entry-api-uo-autosellenabled-uo-autosellenabled-returns"></a>
<a name="entry-api-uo-autosellenabled-valor-devuelto"></a>
### Valor devuelto

`bool` — El valor actual; leerlo no inicia una acción. El setter no devuelve un valor.

Valor inicial: `false`.

<a name="entry-api-uo-autosellenabled-uo-autosellenabled-ownership"></a>
<a name="entry-api-uo-autosellenabled-ámbito"></a>
### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

<a name="entry-api-uo-autosellenabled-uo-autosellenabled-behavior"></a>
<a name="entry-api-uo-autosellenabled-comportamiento-real"></a>
### Comportamiento real

El controlador procesa una oferta real del vendedor recibida del servidor, aplica límites de cantidad/precio y envía solicitudes de compra/venta. Leer no abre el comercio. El retraso se programa después de la solicitud, no es Wait ni cambia un plazo existente. La automatización del script termina al finalizar su ejecución o detenerla con Stop. Mantenga la ejecución activa durante las acciones deseadas; un script que solo configura reglas y termina no deja un controlador en segundo plano.

`BadNewbieGameplayContexts → BackNewbieAutomationManager.TryAutoSell`.

<a name="entry-api-uo-autosellenabled-uo-autosellenabled-examples"></a>
<a name="entry-api-uo-autosellenabled-ejemplos-independientes"></a>
### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
bool current = UO.AutoSellEnabled();
UO.Print("AutoSellEnabled: " + current);
```

```csharp
UO.AutoSellRules(new[] { new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10 } });
UO.AutoSellEnabled(true);
UO.Print("Sell automation is active for this run.");
UO.Wait(5000);
```

<a name="entry-api-uo-autosellenabled-uo-autosellenabled-chat"></a>
<a name="entry-api-uo-autosellenabled-en-el-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,AutoSellEnabled
,AutoSellEnabled true
```

<a name="entry-api-uo-autosellenabled-uo-autosellenabled-related"></a>
<a name="entry-api-uo-autosellenabled-órdenes-relacionadas"></a>
### Órdenes relacionadas

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyDelay](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyRules](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules)


<a name="entry-api-uo-autoselllists"></a>

<a name="entry-api-uo-autoselllists-uo-autoselllists"></a>
<a name="entry-api-uo-autoselllists-uoautoselllists"></a>
## UO.AutoSellLists

[Implementación del punto de entrada](ES-Runtime-Entry-Points#entry-uo-autoselllists)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autoselllists)

<a name="entry-api-uo-autoselllists-uo-autoselllists-signatures"></a>
<a name="entry-api-uo-autoselllists-firmas-de-c"></a>
### Firmas de C

```csharp
ClassicUO.CSharp.GameplayRuleList[] UO.AutoSellLists();
void UO.AutoSellLists(ClassicUO.CSharp.GameplayRuleList[] value);
```

<a name="entry-api-uo-autoselllists-uo-autoselllists-purpose"></a>
<a name="entry-api-uo-autoselllists-finalidad"></a>
### Finalidad

Leer sin argumentos; cambiar con un argumento — listas de reglas de venta.

<a name="entry-api-uo-autoselllists-uo-autoselllists-parameters"></a>
<a name="entry-api-uo-autoselllists-parámetros"></a>
### Parámetros

| Parámetro | Tipo | Significado |
| --- | --- | --- |
| `value` | `GameplayRuleList[]` | C# usa un array tipado: la lectura devuelve una copia independiente y la escritura reemplaza todo el array. Modificar solo el objeto devuelto no cambia la automatización. El chat recibe JSON con nombres de campos snake_case. |

Sin parámetros. → getter.

<a name="entry-api-uo-autoselllists-uo-autoselllists-returns"></a>
<a name="entry-api-uo-autoselllists-valor-devuelto"></a>
### Valor devuelto

`GameplayRuleList[]` — C# usa un array tipado: la lectura devuelve una copia independiente y la escritura reemplaza todo el array. Modificar solo el objeto devuelto no cambia la automatización. El chat recibe JSON con nombres de campos snake_case.

Valor inicial: `[{"Id":"default","Name":"Default","Enabled":true}]`.

<a name="entry-api-uo-autoselllists-uo-autoselllists-ownership"></a>
<a name="entry-api-uo-autoselllists-ámbito"></a>
### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

<a name="entry-api-uo-autoselllists-uo-autoselllists-behavior"></a>
<a name="entry-api-uo-autoselllists-comportamiento-real"></a>
### Comportamiento real

El controlador procesa una oferta real del vendedor recibida del servidor, aplica límites de cantidad/precio y envía solicitudes de compra/venta. Leer no abre el comercio. El retraso se programa después de la solicitud, no es Wait ni cambia un plazo existente. La automatización del script termina al finalizar su ejecución o detenerla con Stop. Mantenga la ejecución activa durante las acciones deseadas; un script que solo configura reglas y termina no deja un controlador en segundo plano.

`typed C# DTO[] ↔ JSON native value → BackNewbieRuleLists.IsEnabled`.

Se procesan las reglas de todas las listas activadas (`Enabled=true`), con independencia de la lista mostrada por el editor gráfico. Se conserva la lista `default`; las referencias huérfanas se recuperan como listas desactivadas.

<a name="entry-api-uo-autoselllists-uo-autoselllists-fields"></a>
<a name="entry-api-uo-autoselllists-campos-del-elemento"></a>
### Campos del elemento

| C# / JSON | Tipo | Significado |
| --- | --- | --- |
| `Id` / `id` | `string` | ID de lista; inicialmente default. |
| `Name` / `name` | `string` | Etiqueta visible, no un filtro de nombre. |
| `Enabled` / `enabled` | `bool` | `true` activa la política indicada; `false` la desactiva. |


<a name="entry-api-uo-autoselllists-uo-autoselllists-examples"></a>
<a name="entry-api-uo-autoselllists-ejemplos-independientes"></a>
### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
foreach (var list in UO.AutoSellLists())
    UO.Print(list.Id + ": " + list.Name + " enabled=" + list.Enabled);
```

```csharp
UO.AutoSellLists(new[]
{
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true },
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "supplies", Name = "Supplies", Enabled = false }
});
UO.Print("Lists: " + UO.AutoSellLists().Length);
```

<a name="entry-api-uo-autoselllists-uo-autoselllists-chat"></a>
<a name="entry-api-uo-autoselllists-en-el-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,AutoSellLists
,AutoSellLists '[{"id":"default","name":"Default","enabled":true}]'
```

<a name="entry-api-uo-autoselllists-uo-autoselllists-related"></a>
<a name="entry-api-uo-autoselllists-órdenes-relacionadas"></a>
### Órdenes relacionadas

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyDelay](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyRules](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules)


<a name="entry-api-uo-autosellrules"></a>

<a name="entry-api-uo-autosellrules-uo-autosellrules"></a>
<a name="entry-api-uo-autosellrules-uoautosellrules"></a>
## UO.AutoSellRules

[Implementación del punto de entrada](ES-Runtime-Entry-Points#entry-uo-autosellrules)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autosellrules)

<a name="entry-api-uo-autosellrules-uo-autosellrules-signatures"></a>
<a name="entry-api-uo-autosellrules-firmas-de-c"></a>
### Firmas de C

```csharp
ClassicUO.CSharp.GameplayItemRule[] UO.AutoSellRules();
void UO.AutoSellRules(ClassicUO.CSharp.GameplayItemRule[] value);
```

<a name="entry-api-uo-autosellrules-uo-autosellrules-purpose"></a>
<a name="entry-api-uo-autosellrules-finalidad"></a>
### Finalidad

Leer sin argumentos; cambiar con un argumento — reglas de venta.

<a name="entry-api-uo-autosellrules-uo-autosellrules-parameters"></a>
<a name="entry-api-uo-autosellrules-parámetros"></a>
### Parámetros

| Parámetro | Tipo | Significado |
| --- | --- | --- |
| `value` | `GameplayItemRule[]` | C# usa un array tipado: la lectura devuelve una copia independiente y la escritura reemplaza todo el array. Modificar solo el objeto devuelto no cambia la automatización. El chat recibe JSON con nombres de campos snake_case. |

Sin parámetros. → getter.

<a name="entry-api-uo-autosellrules-uo-autosellrules-returns"></a>
<a name="entry-api-uo-autosellrules-valor-devuelto"></a>
### Valor devuelto

`GameplayItemRule[]` — C# usa un array tipado: la lectura devuelve una copia independiente y la escritura reemplaza todo el array. Modificar solo el objeto devuelto no cambia la automatización. El chat recibe JSON con nombres de campos snake_case.

Valor inicial: `[]`.

<a name="entry-api-uo-autosellrules-uo-autosellrules-ownership"></a>
<a name="entry-api-uo-autosellrules-ámbito"></a>
### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

<a name="entry-api-uo-autosellrules-uo-autosellrules-behavior"></a>
<a name="entry-api-uo-autosellrules-comportamiento-real"></a>
### Comportamiento real

El controlador procesa una oferta real del vendedor recibida del servidor, aplica límites de cantidad/precio y envía solicitudes de compra/venta. Leer no abre el comercio. El retraso se programa después de la solicitud, no es Wait ni cambia un plazo existente. La automatización del script termina al finalizar su ejecución o detenerla con Stop. Mantenga la ejecución activa durante las acciones deseadas; un script que solo configura reglas y termina no deja un controlador en segundo plano.

`typed C# DTO[] ↔ JSON native value → owner Profile data → BackNewbieAutomationManager`.

Se procesan las reglas de todas las listas activadas (`Enabled=true`), con independencia de la lista mostrada por el editor gráfico. Se conserva la lista `default`; las referencias huérfanas se recuperan como listas desactivadas.

<a name="entry-api-uo-autosellrules-uo-autosellrules-fields"></a>
<a name="entry-api-uo-autosellrules-campos-del-elemento"></a>
### Campos del elemento

| C# / JSON | Tipo | Significado |
| --- | --- | --- |
| `ListId` / `list_id` | `string` | ID de lista; inicialmente default. |
| `Name` / `name` | `string` | Etiqueta visible, no un filtro de nombre. |
| `Graphic` / `graphic` | `ushort` | Gráfico/tipo exacto del objeto, 0…65535, no su serial. |
| `Hue` / `hue` | `ushort` | Color exacto 0…65535 cuando AnyHue=false. |
| `AnyHue` / `any_hue` | `bool` | true acepta cualquier color. |
| `Amount` / `amount` | `ushort` | 0 significa toda la pila disponible; en otro caso limita la cantidad. Para el vendedor cubre las líneas de esta regla dentro de una oferta. |
| `MaxPrice` / `max_price` | `uint` | Precio unitario máximo de la oferta del vendedor; 0 es ilimitado. No se usa para botín. |
| `MatchName` / `match_name` | `string` | Fragmento opcional del nombre sin distinguir mayúsculas; vacío acepta cualquier nombre. |
| `Enabled` / `enabled` | `bool` | La regla se aplica solo con true y si su lista también tiene Enabled=true. |


<a name="entry-api-uo-autosellrules-uo-autosellrules-examples"></a>
<a name="entry-api-uo-autosellrules-ejemplos-independientes"></a>
### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
global::ClassicUO.CSharp.GameplayItemRule[] rules = UO.AutoSellRules();
foreach (var rule in rules)
    UO.Print(rule.Name + " type=0x" + rule.Graphic.ToString("X4") + " enabled=" + rule.Enabled);
```

```csharp
UO.AutoSellRules(new[]
{
    new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10 }
});
UO.Print("Rules: " + UO.AutoSellRules().Length);
```

<a name="entry-api-uo-autosellrules-uo-autosellrules-chat"></a>
<a name="entry-api-uo-autosellrules-en-el-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,AutoSellRules
,AutoSellRules '[{"list_id":"default","name":"Bandages","graphic":3617,"hue":0,"any_hue":true,"amount":10,"max_price":0,"match_name":"","enabled":true}]'
```

<a name="entry-api-uo-autosellrules-uo-autosellrules-related"></a>
<a name="entry-api-uo-autosellrules-órdenes-relacionadas"></a>
### Órdenes relacionadas

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyDelay](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyRules](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules)


<a name="entry-api-uo-autoloadfile"></a>

<a name="entry-api-uo-autoloadfile-uo-autoloadfile"></a>
<a name="entry-api-uo-autoloadfile-uoautoloadfile"></a>
## UO.AutoloadFile

[Implementación del punto de entrada](ES-Runtime-Entry-Points#entry-uo-autoloadfile)

[Українська](UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [English](EN-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [Русский](RU-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [Français](FR-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [Italiano](IT-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [Español](ES-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [日本語](JA-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [한국어](KO-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile)

<a name="entry-api-uo-autoloadfile-uo-autoloadfile-signatures"></a>
<a name="entry-api-uo-autoloadfile-firmas-de-c"></a>
### Firmas de C

```csharp
string UO.AutoloadFile();
void UO.AutoloadFile(string path);
```

<a name="entry-api-uo-autoloadfile-uo-autoloadfile-purpose"></a>
<a name="entry-api-uo-autoloadfile-finalidad"></a>
### Finalidad

Leer sin argumentos; cambiar con un argumento — selección del archivo de inicio.

<a name="entry-api-uo-autoloadfile-uo-autoloadfile-parameters"></a>
<a name="entry-api-uo-autoloadfile-parámetros"></a>
### Parámetros

| Parámetro | Tipo | Significado |
| --- | --- | --- |
| `path` | `string` | Nombre de un archivo existente y compatible en el directorio Autoload de esta sesión. El selector del gestor valida y guarda la elección; no ejecuta ni reinicia el archivo. |

Sin parámetros. → getter.

<a name="entry-api-uo-autoloadfile-uo-autoloadfile-returns"></a>
<a name="entry-api-uo-autoloadfile-valor-devuelto"></a>
### Valor devuelto

`string` — El valor actual; leerlo no inicia una acción. El setter no devuelve un valor.

Valor inicial: `"autoload.csx"`.

<a name="entry-api-uo-autoloadfile-uo-autoloadfile-ownership"></a>
<a name="entry-api-uo-autoloadfile-ámbito"></a>
### Ámbito

Este es un ajuste compartido del host para el personaje o sesión actual. Es una excepción explícita a los ajustes locales de ejecución; el script y el chat modifican la misma configuración validada.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

<a name="entry-api-uo-autoloadfile-uo-autoloadfile-behavior"></a>
<a name="entry-api-uo-autoloadfile-comportamiento-real"></a>
### Comportamiento real

Se aceptan archivos existentes `.csx`, `.cs`, `.csproj`, `.cse`, `.dll`, `.exe` del espacio Autoload del gestor. La selección guarda la elección de inicio sin reiniciar scripts activos. Un archivo ausente produce un error.

`BadNewbieInjectionManager.SelectAutoloadFileName → SetSelectedAutoloadFile`.

<a name="entry-api-uo-autoloadfile-uo-autoloadfile-examples"></a>
<a name="entry-api-uo-autoloadfile-ejemplos-independientes"></a>
### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
string selected = UO.AutoloadFile();
UO.Print(string.IsNullOrEmpty(selected) ? "No available startup file is selected." : selected);
```

```csharp
string existing = UO.AutoloadFile();
if (!string.IsNullOrEmpty(existing))
{
    UO.AutoloadFile(existing);
    UO.Print("Selection saved without running: " + UO.AutoloadFile());
}
```

<a name="entry-api-uo-autoloadfile-uo-autoloadfile-chat"></a>
<a name="entry-api-uo-autoloadfile-en-el-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,AutoloadFile
,AutoloadFile "Autoload.csx"
```

<a name="entry-api-uo-autoloadfile-uo-autoloadfile-related"></a>
<a name="entry-api-uo-autoloadfile-órdenes-relacionadas"></a>
### Órdenes relacionadas

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings) · [UO.AutoloadFile](ES-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile)


<a name="entry-api-uo-backpack"></a>

[Українська](UO-Commands-03#entry-api-uo-backpack) · [Русский](RU-UO-Commands-03#entry-api-uo-backpack) · [English](EN-UO-Commands-02#entry-api-uo-backpack) · [Deutsch](DE-UO-Commands-02#entry-api-uo-backpack) · [Français](FR-UO-Commands-02#entry-api-uo-backpack) · [Italiano](IT-UO-Commands-02#entry-api-uo-backpack) · [Español](ES-UO-Commands-02#entry-api-uo-backpack) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-backpack) · [日本語](JA-UO-Commands-02#entry-api-uo-backpack) · [한국어](KO-UO-Commands-02#entry-api-uo-backpack)

<a name="entry-api-uo-backpack-uobackpack"></a>
## UO.Backpack

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-backpack-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.Backpack();
```

Devuelve el ID de la mochila equipada del personaje actual.

<a name="entry-api-uo-backpack-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-backpack-valor-devuelto"></a>
### Valor devuelto

int - serial/ID, no graphic/type, capa, número de elementos o bool. 0: no hay ningún objeto actual. Se guardan todos los bits 32 serial; marque != 0, no == true o > 0. El resultado guardado no se actualiza por sí solo. Busca un elemento recuperado en la capa Backpack del reproductor actual. No hay jugador/destruido, no se ha quitado ninguna mochila o bolsa - 0. Devuelve el contenedor, no el contenido; no crea una nueva bolsa.

<a name="entry-api-uo-backpack-comportamiento"></a>
### Comportamiento

- No hay parámetros. Lee datos locales a través de Invoke en la transmisión del juego; cancelar el script interrumpe la espera de ese hilo. No envía el paquete, no abre el contenedor/destino y no transfiere el artículo.
- El self/backpack integrado sin paréntesis se lee nuevamente a menos que lo anule una variable de script. Los nombres de cadenas son procesados ​​por el comando de recepción. En el destino de transporte, "self" significa la mochila y UO.Self() devuelve el serial del personaje. Para el contenedor ID, utilice UO.Backpack() explícitamente.
- World.Clear elimina al jugador; las lecturas posteriores arrojan 0. Entrar al mundo o cambiar la bolsa equipada puede cambiar ID. Las lecturas individuales no son atómicas. Un ID distinto de cero no prueba la conexión, la resolución del servidor ni la carga de contenido.

<a name="entry-api-uo-backpack-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-backpack-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.Backpack();
UO.Print("Backpack: " + Convert.ToString(result));
```

<a name="entry-api-uo-backpack-1-lectura-y-salida-id---script-directo"></a>
#### 1. Lectura y salida ID - script directo

**Parámetros y flujo de ejecución:**

- id almacena el resultado de una llamada; HEX formatea serial para el registro. El ejemplo no selecciona ni usa nada.

```csharp
var id = UO.Backpack();
UO.Print("ID: " + Hex(id));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="entry-api-uo-backpack-2-detectar-cambio-id---función-de-secuencia-de-comandos"></a>
#### 2. Detectar cambio ID - Función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- antes/después se leen a intervalos de 250 ms. UO.Wait agregado solo por ejemplo. Igualdad significa idéntica final ID; Es posible que se pasen por alto los cambios intermedios.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Backpack();
    await Delay(250);
    var after = UO.Backpack();
    if (Truth(before != after))
    {
        UO.Print("ID changed: " + Hex(after));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-backpack-3-función-completa-isownserial---clase-de-script"></a>
#### 3. Función completa IsOwnSerial - clase de script

**Parámetros y flujo de ejecución:**

- candidato - guardado ID LastTarget. IsOwnSerial(candidato) toma uno serial y devuelve bool: true para el actual ID distinto de cero; de lo contrario, false. La definición de la función se proporciona en su totalidad; El objetivo no cambia.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var candidate = UO.LastTarget();
        if (Truth(Truth(IsOwnSerial(candidate)) == true))
        {
            UO.Print("Own object selected");
        }
        else
        {
            UO.Print("Different object or no own object");
        }

        return null;
    }

    dynamic IsOwnSerial(dynamic candidate)
    {
        var current = UO.Backpack();
        return Truth(current != 0) && Truth(current == candidate);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-backpack-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-backpack-uobackpack--uobackpack"></a>
#### `UO.Backpack()` — `UO.Backpack()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-A#helper-a66c65e9431dafe7).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](ES-Runtime-Helpers-8#helper-81fd871a61dae74c): `bridge.Backpack`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "backpack": return new InjectionValue(bridge.Backpack);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-bandageself"></a>

[Українська](UO-Commands-03#entry-api-uo-bandageself) · [Русский](RU-UO-Commands-03#entry-api-uo-bandageself) · [English](EN-UO-Commands-02#entry-api-uo-bandageself) · [Deutsch](DE-UO-Commands-02#entry-api-uo-bandageself) · [Français](FR-UO-Commands-02#entry-api-uo-bandageself) · [Italiano](IT-UO-Commands-02#entry-api-uo-bandageself) · [Español](ES-UO-Commands-02#entry-api-uo-bandageself) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-bandageself) · [日本語](JA-UO-Commands-02#entry-api-uo-bandageself) · [한국어](KO-UO-Commands-02#entry-api-uo-bandageself)

<a name="entry-api-uo-bandageself-uobandageself"></a>
## UO.BandageSelf

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-bandageself-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.BandageSelf();
```

Coloca al personaje como UO.Wait-objetivo y usa un vendaje del tipo `0x0E21` seleccionado de la mochila. La operación es enviada por el cliente y ejecutada de forma asincrónica por el servidor.

<a name="entry-api-uo-bandageself-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-bandageself-valor-devuelto"></a>
### Valor devuelto

`void`. El método no devuelve el estado del tratamiento y no espera a que se complete el vendaje.

<a name="entry-api-uo-bandageself-comportamiento"></a>
### Comportamiento

- Runtime establece el objetivo `Self`, luego busca en la mochila el elemento de tipo `0x0E21` que coincida más con cualquier hue y lo usa. Si no se encuentra el vendaje, la búsqueda lo informa en el registro del sistema; el resultado de la búsqueda no se devuelve al script de llamada. La posibilidad y el resultado del tratamiento dependen del estado servidor del personaje.

<a name="entry-api-uo-bandageself-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-bandageself-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.BandageSelf");
UO.BandageSelf();
```

<a name="entry-api-uo-bandageself-1-usa-el-vendaje-que-se-encuentra-en-la-mochila-sobre-ti-mismo-una-vez---guión-directo"></a>
#### 1. Usa el vendaje que se encuentra en la mochila sobre ti mismo una vez. - guión directo

**Parámetros y flujo de ejecución:**

- Usa el vendaje que se encuentra en la mochila sobre ti mismo una vez.

```csharp
UO.BandageSelf();
```

<a name="entry-api-uo-bandageself-2-primero-verifique-la-conexión-y-luego-envíe-la-acción-la-llamada-no-espera-al-final-del-tratamiento---función-de-guión"></a>
#### 2. Primero verifique la conexión y luego envíe la acción; la llamada no espera al final del tratamiento. - función de guión

**Parámetros y flujo de ejecución:**

- Primero verifique la conexión y luego envíe la acción; la llamada no espera al final del tratamiento.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Connected()))
    {
        UO.BandageSelf();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-bandageself-3-el-procedimiento-sólo-informa-del-uso-del-vendaje-y-no-informa-del-éxito-del-tratamiento---clase-de-guión"></a>
#### 3. El procedimiento sólo informa del uso del vendaje y no informa del éxito del tratamiento. - clase de guión

**Parámetros y flujo de ejecución:**

- El procedimiento sólo informa del uso del vendaje y no informa del éxito del tratamiento.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        ApplyBandage();
        return null;
    }

    void ApplyBandage()
    {
        UO.BandageSelf();
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-bandageself-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-bandageself-uobandageself--uobandageself"></a>
#### `UO.BandageSelf()` — `UO.BandageSelf()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.BandageSelf`](ES-Runtime-Helpers-2#helper-257a7a7130e3fa8e).
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](ES-Runtime-Helpers-8#helper-8060738c230a8785): `FindType(new InjectionValue(0x0e21), new InjectionValue(0), new InjectionValue("my"))`.
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetSelf`](ES-Runtime-Helpers-D#helper-d4c5fc651b84da08): `WaitTargetSelf()`.
- [`InjectionScript.Runtime.InjectionApiUO.UseObject`](ES-Runtime-Helpers-6#helper-61f77dc98822ac2d): `UseObject(foundBandages)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ES-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("No bandages found.")`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void BandageSelf()

        {

            var foundBandages = FindType(new InjectionValue(0x0e21), new InjectionValue(0), new InjectionValue("my"));

            if (foundBandages != string.Empty)

            {

                WaitTargetSelf();

                UseObject(foundBandages);

            }

            else

                SystemMessage("No bandages found.");

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-bookcleartext"></a>

[Українська](UO-Commands-03#entry-api-uo-bookcleartext) · [Русский](RU-UO-Commands-03#entry-api-uo-bookcleartext) · [English](EN-UO-Commands-02#entry-api-uo-bookcleartext) · [Deutsch](DE-UO-Commands-02#entry-api-uo-bookcleartext) · [Français](FR-UO-Commands-02#entry-api-uo-bookcleartext) · [Italiano](IT-UO-Commands-02#entry-api-uo-bookcleartext) · [Español](ES-UO-Commands-02#entry-api-uo-bookcleartext) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-bookcleartext) · [日本語](JA-UO-Commands-02#entry-api-uo-bookcleartext) · [한국어](KO-UO-Commands-02#entry-api-uo-bookcleartext)

<a name="entry-api-uo-bookcleartext-uobookcleartext"></a>
## UO.BookClearText

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-bookcleartext-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.BookClearText();
```

Elimina el texto de todas las páginas de un libro editable abierto, conservando el título y el autor.

<a name="entry-api-uo-bookcleartext-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-bookcleartext-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Esta es una solicitud de escritura, no true/false ni una confirmación del servidor. El servidor puede prohibir la edición.

<a name="entry-api-uo-bookcleartext-comportamiento"></a>
### Comportamiento

- Primero, abre el libro deseado usando una acción del juego. Los comandos utilizan el último libro abierto: ID el libro no se acepta. Si tiene varios libros, asegúrese de seleccionar el correcto. Get lee páginas ya cargadas y no solicita la página que falta.
- En el administrador, el contenido del libro se almacena en la sesión y está disponible sin gráficos. Al cerrar la ventana del juego se guarda el libro y el borrador, al abrirla nuevamente se restauran. Al cerrar un libro, se elimina de los libros abiertos; Al romper la conexión se restablecen los libros del servidor.
- Los cambios solo están disponibles para el libro que estás editando. Se rechaza la página no válida o el texto demasiado largo. BookSetText comprueba todas las páginas antes del primer envío: una página tardía errónea no provoca una escritura parcial.
- BookClearText envía texto vacío para cada página. Esto destruye el texto anterior del libro; utilizar en su copia editada. El título y el autor siguen siendo los mismos.

<a name="entry-api-uo-bookcleartext-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-bookcleartext-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.BookClearText");
UO.BookClearText();
```

<a name="entry-api-uo-bookcleartext-1-aplicación-directa---guión-directo"></a>
#### 1. Aplicación directa - guión directo

**Parámetros y flujo de ejecución:**

- Todos los ejemplos suponen que el libro requerido ya está abierto, se han recibido las páginas requeridas y el libro se está editando para su grabación. Los números 1, 2 y 3 son números de página; asegúrese de que existan. Los textos/nombres son para fines de demostración.

```csharp
UO.BookClearText();
```

<a name="entry-api-uo-bookcleartext-2-escenario-de-práctica-función-de-escenario"></a>
#### 2. Escenario de práctica: función de escenario

**Parámetros y flujo de ejecución:**

- Todos los ejemplos suponen que el libro requerido ya está abierto, se han recibido las páginas requeridas y el libro se está editando para su grabación. Los números 1, 2 y 3 son números de página; asegúrese de que existan. Los textos/nombres son para fines de demostración.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.BookClearText();
    UO.BookSetHeader("New expedition", "Alice");
    UO.BookSetPageText(1, "Bring bandages");
    return null;
}
```

<a name="entry-api-uo-bookcleartext-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Todos los ejemplos suponen que el libro requerido ya está abierto, se han recibido las páginas requeridas y el libro se está editando para su grabación. Los números 1, 2 y 3 son números de página; asegúrese de que existan. Los textos/nombres son para fines de demostración.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        ResetNotebook("Supply list", "Alice", "Bandages" + Chr(10) + "Food");
        return null;
    }

    void ResetNotebook(dynamic title, dynamic author, dynamic firstPage)
    {
        UO.BookClearText();
        UO.BookSetHeader(title, author);
        UO.BookSetPageText(1, firstPage);
    }

    string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-bookcleartext-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-bookcleartext-uobookcleartext--uobookcleartext"></a>
#### `UO.BookClearText()` — `UO.BookClearText()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-E#helper-e3eab5e7c1bde597).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookClearText`](ES-Runtime-Helpers-4#helper-4db928076a593dac): `bridge.BookClearText()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "bookcleartext":

                    state.BookPages.Clear();

                    bridge.BookClearText();

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-bookgetpagetext"></a>

[Українська](UO-Commands-03#entry-api-uo-bookgetpagetext) · [Русский](RU-UO-Commands-03#entry-api-uo-bookgetpagetext) · [English](EN-UO-Commands-02#entry-api-uo-bookgetpagetext) · [Deutsch](DE-UO-Commands-02#entry-api-uo-bookgetpagetext) · [Français](FR-UO-Commands-02#entry-api-uo-bookgetpagetext) · [Italiano](IT-UO-Commands-02#entry-api-uo-bookgetpagetext) · [Español](ES-UO-Commands-02#entry-api-uo-bookgetpagetext) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-bookgetpagetext) · [日本語](JA-UO-Commands-02#entry-api-uo-bookgetpagetext) · [한국어](KO-UO-Commands-02#entry-api-uo-bookgetpagetext)

<a name="entry-api-uo-bookgetpagetext-uobookgetpagetext"></a>
## UO.BookGetPageText

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-bookgetpagetext-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.BookGetPageText(object? page);
```

Lee el texto de una página del último libro abierto.

<a name="entry-api-uo-bookgetpagetext-parámetros"></a>
### Parámetros

- `page`: número de página del libro 1, no del libro serial. El límite superior es el número de páginas reportadas por el servidor.

<a name="entry-api-uo-bookgetpagetext-valor-devuelto"></a>
### Valor devuelto

string: líneas de página separadas por un carácter de nueva línea, sin líneas vacías al final. También se devuelve una cadena vacía si el libro no está abierto, la página aún no se ha recibido o el número es incorrecto. Esto no es una indicación de que la página exista o se pueda escribir.

<a name="entry-api-uo-bookgetpagetext-comportamiento"></a>
### Comportamiento

- Primero, abre el libro deseado usando una acción del juego. Los comandos utilizan el último libro abierto: ID el libro no se acepta. Si tiene varios libros, asegúrese de seleccionar el correcto. Get lee páginas ya cargadas y no solicita la página que falta.
- En el administrador, el contenido del libro se almacena en la sesión y está disponible sin gráficos. Al cerrar la ventana del juego se guarda el libro y el borrador, al abrirla nuevamente se restauran. Al cerrar un libro, se elimina de los libros abiertos; Al romper la conexión se restablecen los libros del servidor.
- Los cambios solo están disponibles para el libro que estás editando. Se rechaza la página no válida o el texto demasiado largo. BookSetText comprueba todas las páginas antes del primer envío: una página tardía errónea no provoca una escritura parcial.

<a name="entry-api-uo-bookgetpagetext-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-bookgetpagetext-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.BookGetPageText(1);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-bookgetpagetext-1-aplicación-directa---guión-directo"></a>
#### 1. Aplicación directa - guión directo

**Parámetros y flujo de ejecución:**

- Todos los ejemplos suponen que el libro requerido ya está abierto, se han recibido las páginas requeridas y el libro se está editando para su grabación. Los números 1, 2 y 3 son números de página; asegúrese de que existan. Los textos/nombres son para fines de demostración.

```csharp
var text = UO.BookGetPageText(1);
if (Truth(text != ""))
{
    UO.Print(text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-bookgetpagetext-2-escenario-de-práctica-función-de-escenario"></a>
#### 2. Escenario de práctica: función de escenario

**Parámetros y flujo de ejecución:**

- Todos los ejemplos suponen que el libro requerido ya está abierto, se han recibido las páginas requeridas y el libro se está editando para su grabación. Los números 1, 2 y 3 son números de página; asegúrese de que existan. Los textos/nombres son para fines de demostración.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var firstPage = UO.BookGetPageText(1);
    if (Truth(firstPage != ""))
    {
        UO.BookSetPageText(3, firstPage);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-bookgetpagetext-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Todos los ejemplos suponen que el libro requerido ya está abierto, se han recibido las páginas requeridas y el libro se está editando para su grabación. Los números 1, 2 y 3 son números de página; asegúrese de que existan. Los textos/nombres son para fines de demostración.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        ReplaceCampNote(2);
        return null;
    }

    void ReplaceCampNote(dynamic page)
    {
        var text = UO.BookGetPageText(page);
        if (Truth(text == "Camp A"))
        {
            UO.BookSetPageText(page, "Camp B");
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-bookgetpagetext-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-bookgetpagetext-uobookgetpagetextpage--uobookgetpagetextany"></a>
#### `UO.BookGetPageText(page)` — `UO.BookGetPageText(Any)`

**Parámetros:** `page` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-4#helper-465000504b0a8abf).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookGetPageText`](ES-Runtime-Helpers-B#helper-b3e14f363e684ee9): `bridge.BookGetPageText(pageNumber)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "bookgetpagetext":

                {

                    int pageNumber = Math.Max(1, Arg(0));

                    string liveText = bridge.BookGetPageText(pageNumber);

                    if (!string.IsNullOrEmpty(liveText))

                        return new InjectionValue(liveText);

                    int page = pageNumber - 1;

                    return new InjectionValue(page < state.BookPages.Count ? state.BookPages[page] : string.Empty);

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-booksetheader"></a>

[Українська](UO-Commands-03#entry-api-uo-booksetheader) · [Русский](RU-UO-Commands-03#entry-api-uo-booksetheader) · [English](EN-UO-Commands-02#entry-api-uo-booksetheader) · [Deutsch](DE-UO-Commands-02#entry-api-uo-booksetheader) · [Français](FR-UO-Commands-02#entry-api-uo-booksetheader) · [Italiano](IT-UO-Commands-02#entry-api-uo-booksetheader) · [Español](ES-UO-Commands-02#entry-api-uo-booksetheader) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-booksetheader) · [日本語](JA-UO-Commands-02#entry-api-uo-booksetheader) · [한국어](KO-UO-Commands-02#entry-api-uo-booksetheader)

<a name="entry-api-uo-booksetheader-uobooksetheader"></a>
## UO.BookSetHeader

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-booksetheader-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.BookSetHeader(object? title, object? author);
```

Especifica el título y el autor del libro editable abierto.

<a name="entry-api-uo-booksetheader-parámetros"></a>
### Parámetros

- `title` - Título; El editor gráfico y el comando guardan los primeros caracteres 47.
- `author` — Autor; Se guardan los primeros caracteres 29.

<a name="entry-api-uo-booksetheader-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Esta es una solicitud de escritura, no true/false ni una confirmación del servidor. El servidor puede prohibir la edición.

<a name="entry-api-uo-booksetheader-comportamiento"></a>
### Comportamiento

- Primero, abre el libro deseado usando una acción del juego. Los comandos utilizan el último libro abierto: ID el libro no se acepta. Si tiene varios libros, asegúrese de seleccionar el correcto. Get lee páginas ya cargadas y no solicita la página que falta.
- En el administrador, el contenido del libro se almacena en la sesión y está disponible sin gráficos. Al cerrar la ventana del juego se guarda el libro y el borrador, al abrirla nuevamente se restauran. Al cerrar un libro, se elimina de los libros abiertos; Al romper la conexión se restablecen los libros del servidor.
- Los cambios solo están disponibles para el libro que estás editando. Se rechaza la página no válida o el texto demasiado largo. BookSetText comprueba todas las páginas antes del primer envío: una página tardía errónea no provoca una escritura parcial.

<a name="entry-api-uo-booksetheader-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-booksetheader-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.BookSetHeader");
UO.BookSetHeader("Mining route", "Alice");
```

<a name="entry-api-uo-booksetheader-1-aplicación-directa---guión-directo"></a>
#### 1. Aplicación directa - guión directo

**Parámetros y flujo de ejecución:**

- Todos los ejemplos suponen que el libro requerido ya está abierto, se han recibido las páginas requeridas y el libro se está editando para su grabación. Los números 1, 2 y 3 son números de página; asegúrese de que existan. Los textos/nombres son para fines de demostración.

```csharp
UO.BookSetHeader("Mining route", "Alice");
```

<a name="entry-api-uo-booksetheader-2-escenario-de-práctica-función-de-escenario"></a>
#### 2. Escenario de práctica: función de escenario

**Parámetros y flujo de ejecución:**

- Todos los ejemplos suponen que el libro requerido ya está abierto, se han recibido las páginas requeridas y el libro se está editando para su grabación. Los números 1, 2 y 3 son números de página; asegúrese de que existan. Los textos/nombres son para fines de demostración.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var route = "Northern mine";
    var author = "Alice";
    UO.BookSetHeader("Route: " + route, author);
    return null;
}
```

<a name="entry-api-uo-booksetheader-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Todos los ejemplos suponen que el libro requerido ya está abierto, se han recibido las páginas requeridas y el libro se está editando para su grabación. Los números 1, 2 y 3 son números de página; asegúrese de que existan. Los textos/nombres son para fines de demostración.
- La función auxiliar se da en su totalidad. Su true significa realizar solo verificación y llamada local; no devuelve confirmación de la grabación por parte del servidor.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var requested = SetNotebookHeader("Supply list", "Alice");
        return null;
    }

    dynamic SetNotebookHeader(dynamic title, dynamic author)
    {
        if (Truth(Len(title) > 47) || Truth(Len(author) > 29))
        {
            return false;
        }

        UO.BookSetHeader(title, author);
        return true;
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-booksetheader-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-booksetheader-uobooksetheadertitle-author--uobooksetheaderanyany"></a>
#### `UO.BookSetHeader(title, author)` — `UO.BookSetHeader(Any,Any)`

**Parámetros:** `title` (Any), `author` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-5#helper-579aec939d22a9b8).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookSetHeader`](ES-Runtime-Helpers-4#helper-49eba810446d32e3): `bridge.BookSetHeader(state.BookTitle, state.BookAuthor)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "booksetheader":

                    state.BookTitle = Text(0);

                    state.BookAuthor = Text(1);

                    bridge.BookSetHeader(state.BookTitle, state.BookAuthor);

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-booksetpagetext"></a>

[Українська](UO-Commands-03#entry-api-uo-booksetpagetext) · [Русский](RU-UO-Commands-03#entry-api-uo-booksetpagetext) · [English](EN-UO-Commands-02#entry-api-uo-booksetpagetext) · [Deutsch](DE-UO-Commands-02#entry-api-uo-booksetpagetext) · [Français](FR-UO-Commands-02#entry-api-uo-booksetpagetext) · [Italiano](IT-UO-Commands-02#entry-api-uo-booksetpagetext) · [Español](ES-UO-Commands-02#entry-api-uo-booksetpagetext) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-booksetpagetext) · [日本語](JA-UO-Commands-02#entry-api-uo-booksetpagetext) · [한국어](KO-UO-Commands-02#entry-api-uo-booksetpagetext)

<a name="entry-api-uo-booksetpagetext-uobooksetpagetext"></a>
## UO.BookSetPageText

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-booksetpagetext-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.BookSetPageText(object? page, object? text);
```

Reemplaza el texto de una página de un libro editable abierto.

<a name="entry-api-uo-booksetpagetext-parámetros"></a>
### Parámetros

- `page`: número de página del libro 1, no del libro serial. El límite superior es el número de páginas reportadas por el servidor.
- `text` — Texto. Las líneas están separadas por Chr(10); Se elimina Chr(13). Hasta 10 líneas por página y 53 caracteres por línea. El carácter nulo está prohibido.

<a name="entry-api-uo-booksetpagetext-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Esta es una solicitud de escritura, no true/false ni una confirmación del servidor. El servidor puede prohibir la edición.

<a name="entry-api-uo-booksetpagetext-comportamiento"></a>
### Comportamiento

- Primero, abre el libro deseado usando una acción del juego. Los comandos utilizan el último libro abierto: ID el libro no se acepta. Si tiene varios libros, asegúrese de seleccionar el correcto. Get lee páginas ya cargadas y no solicita la página que falta.
- En el administrador, el contenido del libro se almacena en la sesión y está disponible sin gráficos. Al cerrar la ventana del juego se guarda el libro y el borrador, al abrirla nuevamente se restauran. Al cerrar un libro, se elimina de los libros abiertos; Al romper la conexión se restablecen los libros del servidor.
- Los cambios solo están disponibles para el libro que estás editando. Se rechaza la página no válida o el texto demasiado largo. BookSetText comprueba todas las páginas antes del primer envío: una página tardía errónea no provoca una escritura parcial.

<a name="entry-api-uo-booksetpagetext-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-booksetpagetext-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.BookSetPageText");
UO.BookSetPageText(2, "Camp A");
```

<a name="entry-api-uo-booksetpagetext-1-aplicación-directa---guión-directo"></a>
#### 1. Aplicación directa - guión directo

**Parámetros y flujo de ejecución:**

- Todos los ejemplos suponen que el libro requerido ya está abierto, se han recibido las páginas requeridas y el libro se está editando para su grabación. Los números 1, 2 y 3 son números de página; asegúrese de que existan. Los textos/nombres son para fines de demostración.

```csharp
UO.BookSetPageText(2, "Camp A");
```

<a name="entry-api-uo-booksetpagetext-2-escenario-de-práctica-función-de-escenario"></a>
#### 2. Escenario de práctica: función de escenario

**Parámetros y flujo de ejecución:**

- Todos los ejemplos suponen que el libro requerido ya está abierto, se han recibido las páginas requeridas y el libro se está editando para su grabación. Los números 1, 2 y 3 son números de página; asegúrese de que existan. Los textos/nombres son para fines de demostración.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.BookSetPageText(1, "Supplies" + Chr(10) + "Bandages" + Chr(10) + "Food");
    return null;
}

string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
```

<a name="entry-api-uo-booksetpagetext-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Todos los ejemplos suponen que el libro requerido ya está abierto, se han recibido las páginas requeridas y el libro se está editando para su grabación. Los números 1, 2 y 3 son números de página; asegúrese de que existan. Los textos/nombres son para fines de demostración.
- La función auxiliar se da en su totalidad. Su true significa realizar solo verificación y llamada local; no devuelve confirmación de la grabación por parte del servidor.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var requested = AppendNote(1, "Return before night");
        return null;
    }

    dynamic AppendNote(dynamic page, dynamic line)
    {
        if (Truth(Len(line) > 53))
        {
            return false;
        }

        var previous = UO.BookGetPageText(page);
        if (Truth(previous == ""))
        {
            UO.BookSetPageText(page, line);
            return true;
        }

        var lineCount = 1;
        for (int index = (int)(1); index <= Len(previous); index += (int)(1))
        {
            if (Truth(Mid(previous, index, 1) == Chr(10)))
            {
                lineCount = lineCount + 1;
            }
        }

        if (Truth(lineCount >= 10))
        {
            return false;
        }

        UO.BookSetPageText(page, previous + Chr(10) + line);
        return true;
    }

    string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    string Mid(object? value, int start, int length = int.MaxValue)
    {
        string text = Convert.ToString(value) ?? "";
        int offset = Math.Clamp(start - 1, 0, text.Length);
        return text.Substring(offset, Math.Min(Math.Max(0, length), text.Length - offset));
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-booksetpagetext-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-booksetpagetext-uobooksetpagetextpage-text--uobooksetpagetextanyany"></a>
#### `UO.BookSetPageText(page, text)` — `UO.BookSetPageText(Any,Any)`

**Parámetros:** `page` (Any), `text` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-1#helper-1e19e43953f9ca87).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookSetPageText`](ES-Runtime-Helpers-7#helper-73460fb3f74c0e45): `bridge.BookSetPageText(page + 1, state.BookPages[page])`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "booksetpagetext":

                {

                    int page = Math.Max(0, Arg(0) - 1);

                    while (state.BookPages.Count <= page) state.BookPages.Add(string.Empty);

                    state.BookPages[page] = Text(1);

                    bridge.BookSetPageText(page + 1, state.BookPages[page]);

                    return InjectionValue.Unit;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-booksettext"></a>

[Українська](UO-Commands-03#entry-api-uo-booksettext) · [Русский](RU-UO-Commands-03#entry-api-uo-booksettext) · [English](EN-UO-Commands-02#entry-api-uo-booksettext) · [Deutsch](DE-UO-Commands-02#entry-api-uo-booksettext) · [Français](FR-UO-Commands-02#entry-api-uo-booksettext) · [Italiano](IT-UO-Commands-02#entry-api-uo-booksettext) · [Español](ES-UO-Commands-02#entry-api-uo-booksettext) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-booksettext) · [日本語](JA-UO-Commands-03#entry-api-uo-booksettext) · [한국어](KO-UO-Commands-02#entry-api-uo-booksettext)

<a name="entry-api-uo-booksettext-uobooksettext"></a>
## UO.BookSetText

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-booksettext-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.BookSetText(object? text);
```

Escribe texto desde la primera página de un libro editable abierto.

<a name="entry-api-uo-booksettext-parámetros"></a>
### Parámetros

- `text` — Texto. Las líneas están separadas por Chr(10); Se elimina Chr(13). Hasta 10 líneas por página y 53 caracteres por línea. El carácter nulo está prohibido.

<a name="entry-api-uo-booksettext-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Esta es una solicitud de escritura, no true/false ni una confirmación del servidor. El servidor puede prohibir la edición.

<a name="entry-api-uo-booksettext-comportamiento"></a>
### Comportamiento

- Primero, abre el libro deseado usando una acción del juego. Los comandos utilizan el último libro abierto: ID el libro no se acepta. Si tiene varios libros, asegúrese de seleccionar el correcto. Get lee páginas ya cargadas y no solicita la página que falta.
- En el administrador, el contenido del libro se almacena en la sesión y está disponible sin gráficos. Al cerrar la ventana del juego se guarda el libro y el borrador, al abrirla nuevamente se restauran. Al cerrar un libro, se elimina de los libros abiertos; Al romper la conexión se restablecen los libros del servidor.
- Los cambios solo están disponibles para el libro que estás editando. Se rechaza la página no válida o el texto demasiado largo. BookSetText comprueba todas las páginas antes del primer envío: una página tardía errónea no provoca una escritura parcial.
- BookSetText: Chr(12) separa páginas explícitamente. Si Chr(12) no está presente, cada línea 10 forma una página. Las páginas antiguas restantes no se borran: para reemplazarlas por completo, primero llame a BookClearText por separado. El texto en blanco reemplaza sólo la primera página.

<a name="entry-api-uo-booksettext-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-booksettext-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.BookSetText");
UO.BookSetText("Camp A\nReturn home");
```

<a name="entry-api-uo-booksettext-1-aplicación-directa---guión-directo"></a>
#### 1. Aplicación directa - guión directo

**Parámetros y flujo de ejecución:**

- Todos los ejemplos suponen que el libro requerido ya está abierto, se han recibido las páginas requeridas y el libro se está editando para su grabación. Los números 1, 2 y 3 son números de página; asegúrese de que existan. Los textos/nombres son para fines de demostración.

```csharp
UO.BookSetText("Mining route" + Chr(10) + "Start at camp");

string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
```

<a name="entry-api-uo-booksettext-2-escenario-de-práctica-función-de-escenario"></a>
#### 2. Escenario de práctica: función de escenario

**Parámetros y flujo de ejecución:**

- Todos los ejemplos suponen que el libro requerido ya está abierto, se han recibido las páginas requeridas y el libro se está editando para su grabación. Los números 1, 2 y 3 son números de página; asegúrese de que existan. Los textos/nombres son para fines de demostración.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.BookSetText("Camp A" + Chr(12) + "Camp B" + Chr(12) + "Return home");
    return null;
}

string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
```

<a name="entry-api-uo-booksettext-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Todos los ejemplos suponen que el libro requerido ya está abierto, se han recibido las páginas requeridas y el libro se está editando para su grabación. Los números 1, 2 y 3 son números de página; asegúrese de que existan. Los textos/nombres son para fines de demostración.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        WriteRoute("Northern mine", "Bring bandages");
        return null;
    }

    void WriteRoute(dynamic destination, dynamic supplies)
    {
        var firstPage = "Destination" + Chr(10) + destination;
        var secondPage = "Supplies" + Chr(10) + supplies;
        UO.BookSetText(firstPage + Chr(12) + secondPage);
    }

    string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-booksettext-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-booksettext-uobooksettexttext--uobooksettextany"></a>
#### `UO.BookSetText(text)` — `UO.BookSetText(Any)`

**Parámetros:** `text` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-B#helper-b2e2c2aba8883238).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookSetText`](ES-Runtime-Helpers-0#helper-0c15188c1ae2b350): `bridge.BookSetText(bookText)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "booksettext":

                {

                    string bookText = Text(0) ?? string.Empty;

                    state.BookPages.Clear();

                    state.BookPages.AddRange(bookText.Split(new[] { '\f' }, StringSplitOptions.None));

                    bridge.BookSetText(bookText);

                    return InjectionValue.Unit;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-bow"></a>

[Українська](UO-Commands-03#entry-api-uo-bow) · [Русский](RU-UO-Commands-03#entry-api-uo-bow) · [English](EN-UO-Commands-02#entry-api-uo-bow) · [Deutsch](DE-UO-Commands-02#entry-api-uo-bow) · [Français](FR-UO-Commands-02#entry-api-uo-bow) · [Italiano](IT-UO-Commands-02#entry-api-uo-bow) · [Español](ES-UO-Commands-02#entry-api-uo-bow) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-bow) · [日本語](JA-UO-Commands-03#entry-api-uo-bow) · [한국어](KO-UO-Commands-02#entry-api-uo-bow)

<a name="entry-api-uo-bow-uobow"></a>
## UO.Bow

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-bow-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.Bow();
```

Envía la acción del personaje del arco a través de GameActions.EmoteAction.

<a name="entry-api-uo-bow-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-bow-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno.

<a name="entry-api-uo-bow-comportamiento"></a>
### Comportamiento

- Esta es la animación/acción del personaje. El comando no devuelve una confirmación del servidor y no espera a que finalice la animación.

<a name="entry-api-uo-bow-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-bow-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.Bow");
UO.Bow();
```

<a name="entry-api-uo-bow-1-arco---guión-directo"></a>
#### 1. Arco - guión directo

**Parámetros y flujo de ejecución:**

- Envía una reverencia.

```csharp
UO.Bow();
```

<a name="entry-api-uo-bow-2-arco-al-conectar---función-de-script"></a>
#### 2. Arco al conectar - función de script

**Parámetros y flujo de ejecución:**

- La verificación de la conexión precede al envío de la acción.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Connected()))
    {
        UO.Bow();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-bow-3-hola-procedimiento---clase-de-script"></a>
#### 3. Hola procedimiento - Clase de script

**Parámetros y flujo de ejecución:**

- El procedimiento completamente declarado envía la misma acción.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        Greet();
        return null;
    }

    void Greet()
    {
        UO.Bow();
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-bow-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-bow-uobow--uobow"></a>
#### `UO.Bow()` — `UO.Bow()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-B#helper-b5c49ece93be294e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Bow`](ES-Runtime-Helpers-7#helper-7e1c42317e683b25): `bridge.Bow()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "bow": bridge.Bow(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-buy"></a>

<a name="entry-api-uo-buy-uo-buy"></a>
<a name="entry-api-uo-buy-uobuy"></a>
## UO.Buy

[Implementación del punto de entrada](ES-Runtime-Entry-Points#entry-uo-buy)

[Українська](UO-Topic-shops-vendors#uo-buy) · [English](EN-UO-Topic-shops-vendors#uo-buy) · [Русский](RU-UO-Topic-shops-vendors#uo-buy) · [Deutsch](DE-UO-Topic-shops-vendors#uo-buy) · [Français](FR-UO-Topic-shops-vendors#uo-buy) · [Italiano](IT-UO-Topic-shops-vendors#uo-buy) · [Español](ES-UO-Topic-shops-vendors#uo-buy) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-buy) · [日本語](JA-UO-Topic-shops-vendors#uo-buy) · [한국어](KO-UO-Topic-shops-vendors#uo-buy)

<a name="entry-api-uo-buy-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.Buy(object? type);
void UO.Buy(object? type, object? color);
void UO.Buy(object? type, object? color, object? quantity);
void UO.Buy(object? type, object? color, object? quantity, object? maxPrice);
void UO.Buy(object? type, object? color, object? quantity, object? maxPrice, object? name);
```

<a name="entry-api-uo-buy-finalidad"></a>
### Finalidad

Crea, actualiza o elimina una regla en la lista default de esta ejecución. Una regla nueva se activa, pero una lista desactivada no se activa automáticamente. El perfil gráfico no cambia.

<a name="entry-api-uo-buy-parámetros"></a>
### Parámetros

- `type` / `itemType` — Gráfico/tipo exacto del objeto, 0…65535, no su serial.
- `color` / `itemColor` — -1 o 65535 indica cualquier color;0 indica sin teñir. Use 0…65534 para un color exacto.
- `quantity` — Límite positivo de unidades por oferta, como máximo 65535. Cero o un valor negativo elimina la regla, a diferencia de Amount=0 en el DTO tipado. No es una cantidad objetivo en la mochila.
- `maxPrice` / `price` — Precio unitario máximo de la oferta del vendedor; 0 es ilimitado. No se usa para botín.
- `name` — Fragmento opcional del nombre sin distinguir mayúsculas; vacío acepta cualquier nombre.

Valor inicial: `color=-1`, `quantity=1`, `maxPrice=0`, `name=""`.

<a name="entry-api-uo-buy-valor-devuelto"></a>
### Valor devuelto

`void`. La lectura solo consulta el estado. La escritura configura las próximas acciones correspondientes y no confirma resultados del servidor.

<a name="entry-api-uo-buy-ámbito"></a>
### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

<a name="entry-api-uo-buy-comportamiento-real"></a>
### Comportamiento real

El controlador procesa una oferta real del vendedor recibida del servidor, aplica límites de cantidad/precio y envía solicitudes de compra/venta. Leer no abre el comercio. El retraso se programa después de la solicitud, no es Wait ni cambia un plazo existente. La automatización del script termina al finalizar su ejecución o detenerla con Stop. Mantenga la ejecución activa durante las acciones deseadas; un script que solo configura reglas y termina no deja un controlador en segundo plano.

La automatización del script funciona mientras su ejecución está activa; finalizar o Stop retira su controlador. En el ejemplo, 5000 es la espera en milisegundos durante la cual abre manualmente la oferta del PNJ deseado. Configurar una regla no abre el comercio ni confirma una transacción.

Se procesan las reglas de todas las listas activadas (`Enabled=true`), con independencia de la lista mostrada por el editor gráfico. Se conserva la lista `default`; las referencias huérfanas se recuperan como listas desactivadas.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

<a name="entry-api-uo-buy-ejemplos-independientes"></a>
### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
UO.Buy(0x0E21);
UO.Wait(5000);
```

```csharp
UO.Buy(0x0E21, -1, 10, 4, "");
UO.Wait(5000);
UO.Buy(0x0E21, -1, 0);
```

<a name="entry-api-uo-buy-en-el-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,Buy 0x0E21 -1 10 4 ""
```

[Compra y venta: propietarios de reglas y ofertas del vendedor](ES-Shop-Lists)


<a name="entry-api-uo-calcdir"></a>

<a name="entry-api-uo-calcdir-uocalcdir"></a>
## UO.CalcDir

[Українська](UO-Topic-movement#uo-calcdir) · [Русский](RU-UO-Topic-movement#uo-calcdir) · [English](EN-UO-Topic-movement#uo-calcdir) · [Deutsch](DE-UO-Topic-movement#uo-calcdir) · [Français](FR-UO-Topic-movement#uo-calcdir) · [Italiano](IT-UO-Topic-movement#uo-calcdir) · [Español](ES-UO-Topic-movement#uo-calcdir) · [繁體中文](ZH-TW-UO-Topic-movement#uo-calcdir) · [日本語](JA-UO-Topic-movement#uo-calcdir) · [한국어](KO-UO-Topic-movement#uo-calcdir)

<a name="entry-api-uo-calcdir-uo-calcdir-firmas-de-c"></a>
<a name="entry-api-uo-calcdir-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.CalcDir(object? xfrom, object? yfrom, object? xto, object? yto);
```

Calcula la dirección de un punto del mundo a otro. El personaje no se mueve.

<a name="entry-api-uo-calcdir-uo-calcdir-parámetros"></a>
<a name="entry-api-uo-calcdir-parámetros"></a>
### Parámetros

- `xfrom` — Coordenada X del punto de partida.
- `yfrom` — Coordenada Y del punto de partida.
- `xto`: la coordenada de asignación X.
- `yto`: la coordenada de asignación Y.

<a name="entry-api-uo-calcdir-uo-calcdir-valor-devuelto"></a>
<a name="entry-api-uo-calcdir-valor-devuelto"></a>
### Valor devuelto

int - código de dirección: 0=norte, 1=noreste, 2=este, 3=sureste, 4=sur, 5=suroeste, 6=oeste, 7=noroeste. Los puntos coincidentes dan 100. Esto no es un bool: 0 significa norte, no fracaso; 1 significa noreste, no éxito. No pase 100 al comando de paso como dirección.

<a name="entry-api-uo-calcdir-uo-calcdir-comportamiento"></a>
<a name="entry-api-uo-calcdir-comportamiento"></a>
### Comportamiento

- Calcule solo coordenadas: sin lotes, sin esperas, sin carga de mapas, sin verificación de obstáculos, sin Z, sin mapa mundial. El equipo no busca una ruta transitable y no garantiza la consecución del objetivo. Los puntos deben pertenecer al mismo sistema de coordenadas; Evitar obstáculos puede alargar el camino.
- Se necesitan los cuatro parámetros. Envíe las coordenadas mundiales int en el rango documentado 0...65535. object? en la firma indica un adaptador universal, no el ID del artículo. Estos comandos no tienen valores predeterminados, coordenadas dentro del cofre, quinto Z y sobrecarga con un objeto.
- Las coordenadas originales se restan de las coordenadas de destino y luego se verifican los signos de las diferencias. Y decreciente es el norte, X creciente es el este. Si ambas coordenadas cambian, se elige la diagonal independientemente de la magnitud de las diferencias. Si ambas diferencias son cero - 100.

<a name="entry-api-uo-calcdir-uo-calcdir-scripts-independientes-de-c"></a>
<a name="entry-api-uo-calcdir-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-calcdir-uo-calcdir-ejemplo-sencillo"></a>
<a name="entry-api-uo-calcdir-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.CalcDir(100, 100, 101, 100);
UO.Print("CalcDir: " + Convert.ToString(result));
```

<a name="entry-api-uo-calcdir-uo-calcdir-1-cálculo-directo---guión-directo"></a>
<a name="entry-api-uo-calcdir-1-cálculo-directo---guión-directo"></a>
#### 1. Cálculo directo - guión directo

**Parámetros y flujo de ejecución:**

- Origen (100,100), destino (101,100): X aumenta, Y no cambia. Retornos principales int 2 - este. El comando de movimiento no se llama.
- int - código de dirección: 0=norte, 1=noreste, 2=este, 3=sureste, 4=sur, 5=suroeste, 6=oeste, 7=noroeste. Los puntos coincidentes dan 100. Esto no es un bool: 0 significa norte, no fracaso; 1 significa noreste, no éxito. No pase 100 al comando de paso como dirección.
- Las coordenadas originales se restan de las coordenadas de destino y luego se verifican los signos de las diferencias. Y decreciente es el norte, X creciente es el este. Si ambas coordenadas cambian, se elige la diagonal independientemente de la magnitud de las diferencias. Si ambas diferencias son cero - 100.

```csharp
return UO.CalcDir(100,100,101,100);
```

<a name="entry-api-uo-calcdir-uo-calcdir-2-comprobar-correctamente-el-resultado-es-función-del-script"></a>
<a name="entry-api-uo-calcdir-2-comprobar-correctamente-el-resultado-es-función-del-script"></a>
#### 2. Comprobar correctamente el resultado es función del script

**Parámetros y flujo de ejecución:**

- Ambos puntos son iguales (100,100). dirección=100 significa una coincidencia, por lo que Main devuelve string "ya está allí". En diferentes puntos funcionará otra sucursal. Es 100 el que está marcado, no true.
- int - código de dirección: 0=norte, 1=noreste, 2=este, 3=sureste, 4=sur, 5=suroeste, 6=oeste, 7=noroeste. Los puntos coincidentes dan 100. Esto no es un bool: 0 significa norte, no fracaso; 1 significa noreste, no éxito. No pase 100 al comando de paso como dirección.
- Las coordenadas originales se restan de las coordenadas de destino y luego se verifican los signos de las diferencias. Y decreciente es el norte, X creciente es el este. Si ambas coordenadas cambian, se elige la diagonal independientemente de la magnitud de las diferencias. Si ambas diferencias son cero - 100.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var direction = UO.CalcDir(100, 100, 100, 100);
    if (Truth(direction == 100))
    {
        return "already there";
    }

    return "different point";
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-calcdir-uo-calcdir-3-análisis-completo-del-script-clase-de-script"></a>
<a name="entry-api-uo-calcdir-3-análisis-completo-del-script-clase-de-script"></a>
#### 3. Análisis completo del script: clase de script

**Parámetros y flujo de ejecución:**

- Al pasar de (20,20) a (19,21), X disminuye, Y aumenta: UO.CalcDir devuelve 5. RebuildDirection muestra todas las ramas de este algoritmo y también proporciona 5. Principal devuelve "5:5". Los cuatro parámetros del asistente tienen el mismo significado de coordenadas.
- int - código de dirección: 0=norte, 1=noreste, 2=este, 3=sureste, 4=sur, 5=suroeste, 6=oeste, 7=noroeste. Los puntos coincidentes dan 100. Esto no es un bool: 0 significa norte, no fracaso; 1 significa noreste, no éxito. No pase 100 al comando de paso como dirección.
- Las coordenadas originales se restan de las coordenadas de destino y luego se verifican los signos de las diferencias. Y decreciente es el norte, X creciente es el este. Si ambas coordenadas cambian, se elige la diagonal independientemente de la magnitud de las diferencias. Si ambas diferencias son cero - 100.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var actual = UO.CalcDir(20, 20, 19, 21);
        var rebuilt = RebuildDirection(20, 20, 19, 21);
        return Convert.ToString(actual) + ":" + Convert.ToString(rebuilt);
        return null;
    }

    dynamic RebuildDirection(dynamic Xfrom, dynamic Yfrom, dynamic Xto, dynamic Yto)
    {
        var dx = Xto - Xfrom;
        var dy = Yto - Yfrom;
        if (Truth(dx == 0) && Truth(dy == 0))
        {
            return 100;
        }

        if (Truth(dx == 0))
        {
            if (Truth(dy < 0))
            {
                return 0;
            }

            return 4;
        }

        if (Truth(dy == 0))
        {
            if (Truth(dx > 0))
            {
                return 2;
            }

            return 6;
        }

        if (Truth(dx > 0))
        {
            if (Truth(dy < 0))
            {
                return 1;
            }

            return 3;
        }

        if (Truth(dy > 0))
        {
            return 5;
        }

        return 7;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-calcdir-uo-calcdir-implementación-del-comando"></a>
<a name="entry-api-uo-calcdir-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-calcdir-uo-calcdir-uocalcdirxfrom-yfrom-xto-yto--uocalcdiranyanyanyany"></a>
<a name="entry-api-uo-calcdir-uocalcdirxfrom-yfrom-xto-yto--uocalcdiranyanyanyany"></a>
#### `UO.CalcDir(xfrom, yfrom, xto, yto)` — `UO.CalcDir(Any,Any,Any,Any)`

**Parámetros:** `xfrom` (Any), `yfrom` (Any), `xto` (Any), `yto` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-3#helper-32ffd4a835a5d606).
- [`InjectionScript.Runtime.InjectionApiUO.CalculateDirection`](ES-Runtime-Helpers-6#helper-6ae8d30e9c9f4c69): `CalculateDirection(Arg(0), Arg(1), Arg(2), Arg(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "calcdir": return new InjectionValue(CalculateDirection(Arg(0), Arg(1), Arg(2), Arg(3)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-calcdir-uo-cancelmove"></a>


