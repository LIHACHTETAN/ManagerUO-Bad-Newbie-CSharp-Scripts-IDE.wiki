[Українська](UO-Topic-buffs-effects) · [Русский](RU-UO-Topic-buffs-effects) · [English](EN-UO-Topic-buffs-effects) · [Deutsch](DE-UO-Topic-buffs-effects) · [Français](FR-UO-Topic-buffs-effects) · [Italiano](IT-UO-Topic-buffs-effects) · [Español](ES-UO-Topic-buffs-effects) · [繁體中文](ZH-TW-UO-Topic-buffs-effects) · [日本語](JA-UO-Topic-buffs-effects) · [한국어](KO-UO-Topic-buffs-effects)

# Mejoras y efectos

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Panel de verificación de efectos y estado. Una verificación de estado negativa no significa que todos los efectos posibles estén ausentes.

## Secciones

| Tema | Comandos y explicaciones |
| --- | --- |
| Buff Bar | [UO.GetBuffBarInfo](ES-UO-Topic-buffs-effects#uogetbuffbarinfo-1) |
| Poison | [UO.Poisoned](ES-UO-Topic-character-Part-4#uopoisoned) |
| Paralyze | [UO.Paralyzed](ES-UO-Topic-character-Part-4#uoparalyzed) |
| Frozen | [UO.Frozen](ES-UO-Topic-character#uofrozen) |
| Flying | [UO.Flying](ES-UO-Topic-character#uoflying) |
| Resistencia | [UO.GetResist](ES-UO-Topic-character-Part-2#uogetresist) · [UO.GetPhysicalResist](ES-UO-Topic-character-Part-2#uogetphysicalresist) · [UO.GetFireResist](ES-UO-Topic-character-Part-2#uogetfireresist) · [UO.GetColdResist](ES-UO-Topic-character#uogetcoldresist) · [UO.GetPoisonResist](ES-UO-Topic-character-Part-2#uogetpoisonresist) · [UO.GetEnergyResist](ES-UO-Topic-character#uogetenergyresist) |

<a id="все-команды-темы"></a>
## Todos los comandos del tema

### Barra de mejora

[UO.GetBuffBarInfo](ES-UO-Topic-buffs-effects#uogetbuffbarinfo-1)

## Ejemplos sobre el tema.

Cada tarjeta de comando tiene varios escenarios independientes: código directo, funciones y clases. A continuación se muestran escenarios breves seleccionados; restricciones y análisis completos están en las cartas.

### UO.GetBuffBarInfo

[Parámetros, resultado y todos los escenarios](ES-UO-Topic-buffs-effects#uogetbuffbarinfo-1)

```csharp
var buffs = UO.GetBuffBarInfo();
for (int i = (int)(0); i <= ArrayLength(buffs)-1; i += (int)(1))
{
    UO.Print(buffs[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### UO.Paralyzed

[Parámetros, resultado y todos los escenarios](ES-UO-Topic-character-Part-4#uoparalyzed)

```csharp
var state = UO.Paralyzed();
if (Truth(Truth(state) == true))
{
    UO.Print("Paralysis flag is set");
}
else
{
    UO.Print("Paralysis flag is absent or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

## Referencia completa de comandos

---

<a name="uo-getbuffbarinfo"></a>
## UO.GetBuffBarInfo

[Українська](UO-Topic-buffs-effects#uogetbuffbarinfo-1) · [Русский](RU-UO-Topic-buffs-effects#uogetbuffbarinfo-1) · [English](EN-UO-Topic-buffs-effects#uogetbuffbarinfo-1) · [Deutsch](DE-UO-Topic-buffs-effects#uogetbuffbarinfo-1) · [Français](FR-UO-Topic-buffs-effects#uogetbuffbarinfo-1) · [Italiano](IT-UO-Topic-buffs-effects#uogetbuffbarinfo-1) · [Español](ES-UO-Topic-buffs-effects#uogetbuffbarinfo-1) · [繁體中文](ZH-TW-UO-Topic-buffs-effects#uogetbuffbarinfo-1) · [日本語](JA-UO-Topic-buffs-effects#uogetbuffbarinfo-1) · [한국어](KO-UO-Topic-buffs-effects#uogetbuffbarinfo-1)

<a name="uo-getbuffbarinfo-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.GetBuffBarInfo();
```

Devuelve una instantánea de los iconos de mejora del personaje actual.

<a name="uo-getbuffbarinfo-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-getbuffbarinfo-valor-devuelto"></a>
### Valor devuelto

Matriz de líneas de formato type|graphic|remainingMilliseconds|text. remainingMilliseconds=-1 para Timer=uint.MaxValue; else max(0,Timer-Time.Ticks). Sin caracteres/iconos: matriz vacía.

<a name="uo-getbuffbarinfo-comportamiento"></a>
### Comportamiento

- Los datos se toman de Player.BuffIcons.Values, sin una solicitud al servidor. El valor remainingMilliseconds se refiere al temporizador del cliente y puede estar desactualizado; -1 denota un temporizador indefinido, no un error. El texto puede contener | caracteres, por lo que no se espera que tenga exactamente cuatro palabras simples.

<a name="uo-getbuffbarinfo-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getbuffbarinfo-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetBuffBarInfo();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getbuffbarinfo-1-mostrar-una-instantánea-de-la-barra-de-mejora-secuencia-de-comandos-directa"></a>
#### 1. Mostrar una instantánea de la barra de mejora: secuencia de comandos directa

**Parámetros y flujo de ejecución:**

- Cada línea contiene type, graphic, resto del temporizador y texto.

```csharp
var buffs = UO.GetBuffBarInfo();
for (int i = (int)(0); i <= ArrayLength(buffs)-1; i += (int)(1))
{
    UO.Print(buffs[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getbuffbarinfo-2-número-de-beneficios-conocidos-función-de-script"></a>
#### 2. Número de beneficios conocidos: función de script

**Parámetros y flujo de ejecución:**

- El tamaño refleja los iconos del cliente actual.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var buffs = UO.GetBuffBarInfo();
    UO.Print(Convert.ToString(ArrayLength(buffs)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getbuffbarinfo-3-toma-fresca-después-de-un-descanso---clase-de-guión"></a>
#### 3. Toma fresca después de un descanso - clase de guión

**Parámetros y flujo de ejecución:**

- La nueva llamada vuelve a leer el conjunto actual; la antigua matriz sigue siendo una instantánea.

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
        var before = UO.GetBuffBarInfo();
        await Delay(1000);
        var after = UO.GetBuffBarInfo();
        UO.Print(Convert.ToString(ArrayLength(before)) + " " + Convert.ToString(ArrayLength(after)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getbuffbarinfo-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-getbuffbarinfo-uogetbuffbarinfo--uogetbuffbarinfo"></a>
#### `UO.GetBuffBarInfo()` — `UO.GetBuffBarInfo()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-0#helper-02a5ab52bd6b37e4).
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](ES-Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GetBuffBarInfo())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetBuffBarInfo`](ES-Runtime-Helpers-3#helper-37c73cf1b3760623): `bridge.GetBuffBarInfo()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "getbuffbarinfo": return StringArray(bridge.GetBuffBarInfo());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
