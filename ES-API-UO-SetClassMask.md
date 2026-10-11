[Українська](API-UO-SetClassMask) · [Русский](RU-API-UO-SetClassMask) · [English](EN-API-UO-SetClassMask) · [Deutsch](DE-API-UO-SetClassMask) · [Français](FR-API-UO-SetClassMask) · [Italiano](IT-API-UO-SetClassMask) · [Español](ES-API-UO-SetClassMask) · [繁體中文](ZH-TW-API-UO-SetClassMask) · [日本語](JA-API-UO-SetClassMask) · [한국어](KO-API-UO-SetClassMask)

# UO.SetClassMask

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.SetClassMask(object? arg0, object? arg1);
int UO.SetClassMask(object? arg0, object? arg1, object? arg2);
```

Crea o reemplaza una clase de equipo personalizada para classMask en UO.AttackNearest. Eliges un nombre y graphic/type cosas; No se requieren títulos de trabajo incorporados.

## Parámetros

- `name`: una cadena no vacía con su nombre, por ejemplo "DTMH", "my_group", "archer_with_shield". El caso no es importante, se eliminan los espacios alrededor de los bordes. | , ; prohibido: estos son separadores de prioridad. any/all/-1 están reservados para deshabilitar el filtro.
- `required` — Un type, una serie plana de alternativas o una serie de grupos obligatorios. Cada grupo es type o una matriz plana. Necesitas al menos una cosa de cada grupo; No se permiten grupos requeridos vacíos. Cada type es una int/numérica/cadena hexadecimal 1..65534. No se acepta anidar a mayor profundidad que una serie de grupos. Estas son cosas graphic, no caracteres serial ni body.
- `forbidden`: type opcional o matriz plana de tipos ilegales. Por defecto, no hay artículos prohibidos; También se permite una matriz vacía. Si se usa alguno de estos artículos, la regla no coincide. Los mismos límites 1..65534; -1/cualquiera no se aceptan aquí. Es imposible prohibir por completo todas las alternativas a un grupo obligatorio.

## Valor devuelto

int 1: la regla ha sido verificada y registrada. Un tipo/nombre/grupo requerido vacío/inconsistencia no válido provoca un error de secuencia de comandos, que puede detectarse mediante try/CATCH; se mantiene la regla anterior. No devuelve serial ni caracteres encontrados, y no inicia un ataque.

## Comportamiento

- El nombre es una etiqueta personalizada, no una profesión de servidor. Puedes llamar a la regla DTMH, my_group o cualquier otra palabra. El motor no determina las habilidades/clase en el servidor por el nombre del personaje.
- En caso necesario, un type o una matriz plana significa al menos una cosa de la lista. Una variedad de grupos significa: necesitas al menos una cosa de CADA grupo. Por ejemplo, [cuero, duelas] requiere cuero Y un bastón. Este es un conjunto de alternativas y no un requisito para usar todo el guardarropa enumerado.
- Cualquier artículo usado de prohibido excluye al personaje de esta regla, incluso si se cumplen las requeridas. El cuero más una cadena prohibida no pasa la regla del cuero. Se siguen poniendo a prueba otras reglas.
- Solo se cuentan los artículos cargados que se usan en las capas 1..24, excepto la mochila 21. El contenido de la mochila/cofre, la montura 25, el cargador 26...28 y el banco 29 no se consideran ropa. Compara graphic/type; Las cosas serial, nombre y hue no se utilizan aquí.
- La lista no coincide sin el equipo adecuado cargado. La ausencia de un artículo prohibido en los datos locales no prueba su ausencia en el servidor si el servidor aún no ha enviado el equipo. El cliente no adivina datos ocultos.
- Las reglas pertenecen a un script en tiempo de ejecución, incluidas sus funciones e Incluye; no se transfieren a otros lanzamientos independientes y no se guardan en el perfil. Al comenzar de nuevo, defínalos nuevamente, por ejemplo mediante el procedimiento de configuración general. Un SetClassMask repetido reemplaza la regla con el mismo nombre, solo después de que los nuevos datos se hayan verificado por completo.
- Las matrices se copian durante el registro. Cambiar la matriz original no cambia la regla: repita SetClassMask. Varias reglas de coincidencia se resuelven según el orden de los nombres en classMask. No hay mesas de ropa para servidores estándar.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. DTMH: tu propia piel sin cadena - guión directo

**Parámetros y flujo de ejecución:**

- DTMH - solo tu nombre. Los valores en myLeather/forbiddenChain son ejemplos: reemplace/complemente con el graphic real de su servidor. Una lista plana significa OR, no un conjunto completo.

```csharp
var myLeather = Gear(0x13C4, 0x13C7);
var forbiddenChain = Gear(0x13BF, 0x13C0);
UO.SetClassMask("DTMH", myLeather, forbiddenChain);
var enemy = UO.AttackNearest(5, 10, -1, 8, true, -1, "DTMH", true, true);
if (Truth(enemy != 0))
{
    UO.AddObject("leather_enemy", enemy);
}

dynamic Gear(params dynamic[] values)
{
    return values;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Tus nombres, tus cosas y el orden de ataque: una función del guión

**Parámetros y flujo de ejecución:**

- DTMH se selecciona primero; solo si no hay DTMH adecuados - pesado, entonces cazador. DTMH en las celdas 10 tiene prioridad sobre el pesado en las celdas 2. Para invertir el orden, cambie la línea classMask. De los dos DTMH, se selecciona el más cercano.
- Gear es una función de usuario completamente reducida C#, no un comando separado UO. Las dos matrices en Gear (cuero, duelas) forman dos grupos requeridos. Agregar un tipo al cuero amplía las alternativas; No requiere usar dos prendas de cuero.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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
```

### 3. Conjunto completo de tipos requeridos mediante declaración de variables: clase de script

**Parámetros y flujo de ejecución:**

- declarar la variable requerida[1] crea dos elementos con índices 0 y 1. Los dos grupos anidados requieren torso Y arma; plano [torsoType,weaponType] significaría torso O arma.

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
        dynamic[] required = new dynamic[checked((int)(1) + 1)];
        dynamic[] torso = new dynamic[checked((int)(0) + 1)];
        dynamic[] weapon = new dynamic[checked((int)(0) + 1)];
        torso[0] = 0x13C4;
        weapon[0] = 0x0DF0;
        required[0] = torso;
        required[1] = weapon;
        UO.SetClassMask("мой_комплект", required);
        var enemy = UO.AttackNearest(5, 6, -1, 4, true, -1, "мой_комплект", true, true);
        if (Truth(enemy != 0))
        {
            UO.AddObject("outfit_enemy", enemy);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 4. Cambiarse de ropa por regla antes del próximo ataque - guión directo

**Parámetros y flujo de ejecución:**

- La reinscripción reemplaza una copia de la regla. El nombre anterior sigue siendo el mismo, por lo que no es necesario volver a escribir la línea de prioridad.

```csharp
dynamic[] allowed = new dynamic[checked((int)(0) + 1)];
allowed[0] = 0x13B2;
UO.SetClassMask("приоритетный", allowed);
allowed[0] = 0x0F50;
UO.SetClassMask("приоритетный", allowed);
var enemy = UO.AttackNearest(5, 10, -1, 8, true, -1, "приоритетный", true, true);
if (Truth(enemy != 0))
{
    UO.AddObject("updated_outfit", enemy);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
