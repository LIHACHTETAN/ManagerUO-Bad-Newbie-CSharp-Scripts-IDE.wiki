[Українська](UO-Topic-sound-visual-environment) · [Русский](RU-UO-Topic-sound-visual-environment) · [English](EN-UO-Topic-sound-visual-environment) · [Deutsch](DE-UO-Topic-sound-visual-environment) · [Français](FR-UO-Topic-sound-visual-environment) · [Italiano](IT-UO-Topic-sound-visual-environment) · [Español](ES-UO-Topic-sound-visual-environment) · [繁體中文](ZH-TW-UO-Topic-sound-visual-environment) · [日本語](JA-UO-Topic-sound-visual-environment) · [한국어](KO-UO-Topic-sound-visual-environment)

# Sound y entorno visual

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Páginas detalladas de comandos: [UO.TicksAnim](ES-API-UO-TicksAnim)

Sonidos, iluminación, efectos de temporada y clima del cliente.

## Secciones

| Tema | Comandos y explicaciones |
| --- | --- |
| Sound | [UO.Sound](ES-UO-Topic-sound-visual-environment#uosound) |
| PlayWav | [UO.PlayWav](ES-UO-Topic-sound-visual-environment#uoplaywav-1) |
| Light | [UO.Light](ES-UO-Topic-sound-visual-environment#uolight-1) |
| Season | [UO.SetSeason](ES-UO-Topic-sound-visual-environment#uosetseason) |
| Weather Filter | [UO.FilterWeather](ES-UO-Topic-sound-visual-environment#uofilterweather) |

<a id="все-команды-темы"></a>
## Todos los comandos del tema

### Ambiente

[UO.Sound](ES-UO-Topic-sound-visual-environment#uosound) · [UO.PlayWav](ES-UO-Topic-sound-visual-environment#uoplaywav-1) · [UO.Alarm](ES-UO-Topic-sound-visual-environment#uoalarm) · [UO.Light](ES-UO-Topic-sound-visual-environment#uolight-1) · [UO.SetSeason](ES-UO-Topic-sound-visual-environment#uosetseason) · [UO.FilterWeather](ES-UO-Topic-sound-visual-environment#uofilterweather) · [UO.TicksAnim](ES-UO-Topic-sound-visual-environment#uoticksanim)

## Ejemplos sobre el tema.

Cada tarjeta de comando tiene varios escenarios independientes: código directo, funciones y clases. A continuación se muestran escenarios breves seleccionados; restricciones y análisis completos están en las cartas.

### UO.PlayWav

[Parámetros, resultado y todos los escenarios](ES-UO-Topic-sound-visual-environment#uoplaywav-1)

```csharp
UO.Print(UO.PlayWav("alert.wav"));
```

### UO.Light

[Parámetros, resultado y todos los escenarios](ES-UO-Topic-sound-visual-environment#uolight-1)

```csharp
UO.Light();
```

## Referencia completa de comandos

---

<a name="uo-alarm"></a>
## UO.Alarm

[Українська](UO-Topic-sound-visual-environment#uoalarm) · [Русский](RU-UO-Topic-sound-visual-environment#uoalarm) · [English](EN-UO-Topic-sound-visual-environment#uoalarm) · [Deutsch](DE-UO-Topic-sound-visual-environment#uoalarm) · [Français](FR-UO-Topic-sound-visual-environment#uoalarm) · [Italiano](IT-UO-Topic-sound-visual-environment#uoalarm) · [Español](ES-UO-Topic-sound-visual-environment#uoalarm) · [繁體中文](ZH-TW-UO-Topic-sound-visual-environment#uoalarm) · [日本語](JA-UO-Topic-sound-visual-environment#uoalarm) · [한국어](KO-UO-Topic-sound-visual-environment#uoalarm)

<a name="uo-alarm-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.Alarm();
```

Imprime la palabra Alarm en el syslog local ClassicUO. Úselo como nota sobre la ocurrencia de una condición en el script.

<a name="uo-alarm-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-alarm-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Ejecutar en una línea separada. Esto no es bool ni una confirmación de que el usuario vio el mensaje.

<a name="uo-alarm-comportamiento"></a>
### Comportamiento

- Sólo se registra el formulario UO.Alarm() sin parámetros. Para su propio texto, utilice UO.Print(text).
- El comando no reproduce ningún sonido, no muestra ningún icono ni activa una ventana. El mensaje sigue siendo local: no se envía al chat del juego.

<a name="uo-alarm-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-alarm-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.Alarm");
UO.Alarm();
```

<a name="uo-alarm-1-marque-el-diario---guión-directo"></a>
#### 1. Marque el diario - guión directo

**Parámetros y flujo de ejecución:**

- No hay parámetros; La palabra Alarm aparece en el registro del sistema.

```csharp
UO.Alarm();
```

<a name="uo-alarm-2-advertir-cuando-la-salud-es-baja-función-de-script"></a>
#### 2. Advertir cuando la salud es baja: función de script

**Parámetros y flujo de ejecución:**

- Alarm no tiene una opción de texto. Life devuelve el número HP; Print agrega una descripción clara del motivo.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Life() < 30))
    {
        UO.Alarm();
        UO.Print("Health is below 30");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-alarm-3-marcar-resultado-de-búsqueda-clase-de-secuencia-de-comandos"></a>
#### 3. Marcar resultado de búsqueda: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- 0x0EED - tipo dorado, -1 - cualquier color, backpack - mochila. Alarm se llama solo cuando se encuentra serial; No pongas esa llamada en un bucle sin demora.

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
        var item = UO.FindType(0x0EED, -1, "backpack");
        if (Truth(item != ""))
        {
            UO.Alarm();
            UO.Print("Gold stack found: " + Convert.ToString(item));
        }
        else
        {
            UO.Print("No gold stack in the loaded backpack");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-alarm-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-alarm-uoalarm--uoalarm"></a>
#### `UO.Alarm()` — `UO.Alarm()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-E#helper-e93ee3951357252b).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ES-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(arguments.Length > 0 ? Text(0) : "Alarm")`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "alarm":

                    SystemMessage(arguments.Length > 0 ? Text(0) : "Alarm"); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-filterweather"></a>
## UO.FilterWeather

[Українська](UO-Topic-sound-visual-environment#uofilterweather) · [Русский](RU-UO-Topic-sound-visual-environment#uofilterweather) · [English](EN-UO-Topic-sound-visual-environment#uofilterweather) · [Deutsch](DE-UO-Topic-sound-visual-environment#uofilterweather) · [Français](FR-UO-Topic-sound-visual-environment#uofilterweather) · [Italiano](IT-UO-Topic-sound-visual-environment#uofilterweather) · [Español](ES-UO-Topic-sound-visual-environment#uofilterweather) · [繁體中文](ZH-TW-UO-Topic-sound-visual-environment#uofilterweather) · [日本語](JA-UO-Topic-sound-visual-environment#uofilterweather) · [한국어](KO-UO-Topic-sound-visual-environment#uofilterweather)

<a name="uo-filterweather-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.FilterWeather();
void UO.FilterWeather(object? enabled);
```

Activa o desactiva el filtro meteorológico del cliente.

<a name="uo-filterweather-parámetros"></a>
### Parámetros

- `enabled` — Valor opcional: sin argumento, el filtro está activado; 0 se apaga, int distinto de cero se enciende.

<a name="uo-filterweather-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno.

<a name="uo-filterweather-comportamiento"></a>
### Comportamiento

- Escribe el indicador normalizado en el estado de tiempo de ejecución y lo pasa al administrador. El filtro afecta el procesamiento del cliente; los eventos del servidor y otras configuraciones de registro permanecen separados.

<a name="uo-filterweather-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-filterweather-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.FilterWeather");
UO.FilterWeather();
```

<a name="uo-filterweather-1-habilitar-sin-argumento---script-directo"></a>
#### 1. Habilitar sin argumento - script directo

**Parámetros y flujo de ejecución:**

- Un número cero de argumentos significa incluir, no leer.

```csharp
UO.FilterWeather();
```

<a name="uo-filterweather-2-apagar---función-de-script"></a>
#### 2. Apagar - función de script

**Parámetros y flujo de ejecución:**

- Un 0 explícito desactiva el filtro del cliente.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.FilterWeather(0);
    return null;
}
```

<a name="uo-filterweather-3-activar-y-luego-desactivar-clase-de-script"></a>
#### 3. Activar y luego desactivar: clase de script

**Parámetros y flujo de ejecución:**

- El filtro se enciende y claramente vuelve al estado apagado.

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
        UO.FilterWeather(1);
        UO.FilterWeather(0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-filterweather-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-filterweather-uofilterweather--uofilterweather"></a>
#### `UO.FilterWeather()` — `UO.FilterWeather()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-D#helper-d3563e5a8bb96ad2).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ES-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetWeatherFilter`](ES-Runtime-Helpers-5#helper-5b46c764fe89922a): `bridge.SetWeatherFilter(state.WeatherFilter)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "filterweather": state.WeatherFilter = arguments.Length == 0 || Arg(0) != 0 ? 1 : 0; bridge.SetWeatherFilter(state.WeatherFilter); break;
```

<a name="uo-filterweather-uofilterweatherenabled--uofilterweatherany"></a>
#### `UO.FilterWeather(enabled)` — `UO.FilterWeather(Any)`

**Parámetros:** `enabled` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-D#helper-d3563e5a8bb96ad2).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ES-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetWeatherFilter`](ES-Runtime-Helpers-5#helper-5b46c764fe89922a): `bridge.SetWeatherFilter(state.WeatherFilter)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "filterweather": state.WeatherFilter = arguments.Length == 0 || Arg(0) != 0 ? 1 : 0; bridge.SetWeatherFilter(state.WeatherFilter); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-light"></a>
## UO.Light

[Українська](UO-Topic-sound-visual-environment#uolight-1) · [Русский](RU-UO-Topic-sound-visual-environment#uolight-1) · [English](EN-UO-Topic-sound-visual-environment#uolight-1) · [Deutsch](DE-UO-Topic-sound-visual-environment#uolight-1) · [Français](FR-UO-Topic-sound-visual-environment#uolight-1) · [Italiano](IT-UO-Topic-sound-visual-environment#uolight-1) · [Español](ES-UO-Topic-sound-visual-environment#uolight-1) · [繁體中文](ZH-TW-UO-Topic-sound-visual-environment#uolight-1) · [日本語](JA-UO-Topic-sound-visual-environment#uolight-1) · [한국어](KO-UO-Topic-sound-visual-environment#uolight-1)

<a name="uo-light-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.Light();
void UO.Light(object? value);
```

Establece localmente la iluminación general del cliente.

<a name="uo-light-parámetros"></a>
### Parámetros

- `value` — Entero opcional: 0..30, limitado a este rango. La forma sin argumentos utiliza 0; Esto es una escritura, no una lectura.

<a name="uo-light-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="uo-light-comportamiento"></a>
### Comportamiento

- ExecuteLegacyManualAlias pasa Arg(0), donde el argumento que falta es 0. SetLight asigna Light.Overall y Light.RealOverall un valor de byte limitado.
- No cambia la iluminación de otros jugadores y no la solicita al servidor. El siguiente paquete de servidor de iluminación puede reemplazar el valor.

<a name="uo-light-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-light-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.Light");
UO.Light();
```

<a name="uo-light-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Establece localmente la iluminación general del cliente.

```csharp
UO.Light();
```

<a name="uo-light-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- ExecuteLegacyManualAlias pasa Arg(0), donde el argumento que falta es 0. SetLight asigna Light.Overall y Light.RealOverall un valor de byte limitado.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Light(15);
    return null;
}
```

<a name="uo-light-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- No cambia la iluminación de otros jugadores y no la solicita al servidor. El siguiente paquete de servidor de iluminación puede reemplazar el valor.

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
        UO.Light(99);
        UO.Print("Light clamped to 30");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-light-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-light-uolight--uolight"></a>
#### `UO.Light()` — `UO.Light()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-F#helper-f39840976ee8ced2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetLight`](ES-Runtime-Helpers-1#helper-152c5cffc72a9404): `bridge.SetLight(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ES-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "light": bridge.SetLight(Arg(0)); break;
```

<a name="uo-light-uolightvalue--uolightany"></a>
#### `UO.Light(value)` — `UO.Light(Any)`

**Parámetros:** `value` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-F#helper-f39840976ee8ced2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetLight`](ES-Runtime-Helpers-1#helper-152c5cffc72a9404): `bridge.SetLight(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ES-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "light": bridge.SetLight(Arg(0)); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-playwav"></a>
## UO.PlayWav

[Українська](UO-Topic-sound-visual-environment#uoplaywav-1) · [Русский](RU-UO-Topic-sound-visual-environment#uoplaywav-1) · [English](EN-UO-Topic-sound-visual-environment#uoplaywav-1) · [Deutsch](DE-UO-Topic-sound-visual-environment#uoplaywav-1) · [Français](FR-UO-Topic-sound-visual-environment#uoplaywav-1) · [Italiano](IT-UO-Topic-sound-visual-environment#uoplaywav-1) · [Español](ES-UO-Topic-sound-visual-environment#uoplaywav-1) · [繁體中文](ZH-TW-UO-Topic-sound-visual-environment#uoplaywav-1) · [日本語](JA-UO-Topic-sound-visual-environment#uoplaywav-1) · [한국어](KO-UO-Topic-sound-visual-environment#uoplaywav-1)

<a name="uo-playwav-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.PlayWav(object? file);
```

Reproduce un archivo de audio local.

<a name="uo-playwav-parámetros"></a>
### Parámetros

- `file`: ruta al archivo de audio. La ruta absoluta se conserva, la ruta relativa se resuelve desde CUOEnviroment.ExecutablePath. La extensión en sí no está marcada: el archivo dice SoundEffect.FromStream.

<a name="uo-playwav-valor-devuelto"></a>
### Valor devuelto

Indicador numérico int: 1 - sonido.Play() aceptado, 0 - no hay archivo, la reproducción falló o se detectó un error. Este no es el final de la reproducción.

<a name="uo-playwav-comportamiento"></a>
### Comportamiento

- Bridge abre el archivo para leerlo, decodifica SoundEffect.FromStream, almacena los sonidos recibidos en una lista limitada de _sonidos y elimina/elimina los antiguos cuando se alcanza el límite.
- Si un archivo/error no existe, se muestra un mensaje y el resultado es 0. El comando no espera a que finalice el sonido y no transfiere el archivo al servidor.

<a name="uo-playwav-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-playwav-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.PlayWav("alert.wav");
UO.Print("PlayWav: " + Convert.ToString(result));
```

<a name="uo-playwav-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Reproduce un archivo de audio local.

```csharp
UO.Print(UO.PlayWav("alert.wav"));
```

<a name="uo-playwav-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Bridge abre el archivo para leerlo, decodifica SoundEffect.FromStream, almacena los sonidos recibidos en una lista limitada de _sonidos y elimina/elimina los antiguos cuando se alcanza el límite.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.PlayWav("C:\\UO Sounds\\alert.wav"));
    return null;
}
```

<a name="uo-playwav-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Si un archivo/error no existe, se muestra un mensaje y el resultado es 0. El comando no espera a que finalice el sonido y no transfiere el archivo al servidor.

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
        var accepted = UO.PlayWav("alert.wav");
        if (Truth(accepted == 0))
        {
            UO.Print("Audio file could not be played");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-playwav-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-playwav-uoplaywavfile--uoplaywavany"></a>
#### `UO.PlayWav(file)` — `UO.PlayWav(Any)`

**Parámetros:** `file` (Any/String)

**Resultado:** `int` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-8#helper-8747d5e23e05a90a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PlayWav`](ES-Runtime-Helpers-C#helper-c05195e3122cc807): `bridge.PlayWav(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "playwav": return new InjectionValue(bridge.PlayWav(Text(0)));
```

<a name="uo-playwav-uoplaywavfile--uoplaywavstring"></a>
#### `UO.PlayWav(file)` — `UO.PlayWav(String)`

**Parámetros:** `file` (Any/String)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.PlayWav`](ES-Runtime-Helpers-0#helper-0c56c2e0e2c64b21).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PlayWav`](ES-Runtime-Helpers-C#helper-c05195e3122cc807): `bridge.PlayWav(file)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int PlayWav(string file) => bridge.PlayWav(file);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setseason"></a>
## UO.SetSeason

[Українська](UO-Topic-sound-visual-environment#uosetseason) · [Русский](RU-UO-Topic-sound-visual-environment#uosetseason) · [English](EN-UO-Topic-sound-visual-environment#uosetseason) · [Deutsch](DE-UO-Topic-sound-visual-environment#uosetseason) · [Français](FR-UO-Topic-sound-visual-environment#uosetseason) · [Italiano](IT-UO-Topic-sound-visual-environment#uosetseason) · [Español](ES-UO-Topic-sound-visual-environment#uosetseason) · [繁體中文](ZH-TW-UO-Topic-sound-visual-environment#uosetseason) · [日本語](JA-UO-Topic-sound-visual-environment#uosetseason) · [한국어](KO-UO-Topic-sound-visual-environment#uosetseason)

<a name="uo-setseason-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.SetSeason(object? season);
```

Cambia localmente la temporada mostrada.

<a name="uo-setseason-parámetros"></a>
### Parámetros

- `season` — int: 0..4; los valores por debajo de 0/por encima de 4 se limitan al límite más cercano. El número corresponde a la enumeración Season del cliente.

<a name="uo-setseason-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="uo-setseason-comportamiento"></a>
### Comportamiento

- Puente.SetSeason llama a _world.ChangeSeason((Temporada)abrazadera(temporada,0,4), -1). Esta es una muestra del mundo del cliente y no una solicitud para cambiar la temporada del servidor.
- Los datos del servidor pueden volver a cambiar la temporada más adelante. El comando no cambia el mapa, el clima del servidor ni la fecha del calendario.

<a name="uo-setseason-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-setseason-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.SetSeason");
UO.SetSeason(0);
```

<a name="uo-setseason-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Cambia localmente la temporada mostrada.

```csharp
UO.SetSeason(0);
```

<a name="uo-setseason-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Puente.SetSeason llama a _world.ChangeSeason((Temporada)abrazadera(temporada,0,4), -1). Esta es una muestra del mundo del cliente y no una solicitud para cambiar la temporada del servidor.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetSeason(4);
    return null;
}
```

<a name="uo-setseason-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Los datos del servidor pueden volver a cambiar la temporada más adelante. El comando no cambia el mapa, el clima del servidor ni la fecha del calendario.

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
        UO.SetSeason(99);
        UO.Print("Season clamped to 4");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setseason-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-setseason-uosetseasonseason--uosetseasonany"></a>
#### `UO.SetSeason(season)` — `UO.SetSeason(Any)`

**Parámetros:** `season` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-5#helper-58f150932377d959).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetSeason`](ES-Runtime-Helpers-1#helper-1a8ab3f50f01fd2c): `bridge.SetSeason(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ES-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "setseason": bridge.SetSeason(Arg(0)); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-sound"></a>
## UO.Sound

[Українська](UO-Topic-sound-visual-environment#uosound) · [Русский](RU-UO-Topic-sound-visual-environment#uosound) · [English](EN-UO-Topic-sound-visual-environment#uosound) · [Deutsch](DE-UO-Topic-sound-visual-environment#uosound) · [Français](FR-UO-Topic-sound-visual-environment#uosound) · [Italiano](IT-UO-Topic-sound-visual-environment#uosound) · [Español](ES-UO-Topic-sound-visual-environment#uosound) · [繁體中文](ZH-TW-UO-Topic-sound-visual-environment#uosound) · [日本語](JA-UO-Topic-sound-visual-environment#uosound) · [한국어](KO-UO-Topic-sound-visual-environment#uosound)

<a name="uo-sound-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.Sound(object? soundId);
```

Reproduce sonido en ID desde los recursos del cliente.

<a name="uo-sound-parámetros"></a>
### Parámetros

- `soundId` - int ID sonido de recurso UO; ni el camino a WAV ni la duración.

<a name="uo-sound-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="uo-sound-comportamiento"></a>
### Comportamiento

- ExecuteLegacyManualAlias llama a bridge.PlaySound, donde RequireGameView("PlaySound").Audio.PlaySound(sound) se ejecuta en el hilo del juego.
- Requiere una ventana gráfica abierta con audio. Un error faltante GUI puede finalizar la llamada; Este comando void no devuelve el resultado de la reproducción. Para un archivo local, use PlayWav.

<a name="uo-sound-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-sound-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.Sound");
UO.Sound(0x0040);
```

<a name="uo-sound-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Reproduce sonido en ID desde los recursos del cliente.

```csharp
UO.Sound(0x0040);
```

<a name="uo-sound-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- ExecuteLegacyManualAlias llama a bridge.PlaySound, donde RequireGameView("PlaySound").Audio.PlaySound(sound) se ejecuta en el hilo del juego.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var soundId = 0x0040;
    UO.Sound(soundId);
    return null;
}
```

<a name="uo-sound-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Requiere una ventana gráfica abierta con audio. Un error faltante GUI puede finalizar la llamada; Este comando de unidad no devuelve un resultado de reproducción. Para un archivo local, use PlayWav.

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
        UO.Sound(0x0040);
        UO.Wait(250);
        UO.Print("Sound request made");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-sound-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-sound-uosoundsoundid--uosoundany"></a>
#### `UO.Sound(soundId)` — `UO.Sound(Any)`

**Parámetros:** `soundId` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-3#helper-37309b211b6d5c48).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PlaySound`](ES-Runtime-Helpers-A#helper-abbca7b8e344f051): `bridge.PlaySound(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ES-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "sound": bridge.PlaySound(Arg(0)); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-ticksanim"></a>
## UO.TicksAnim

[Українська](UO-Topic-sound-visual-environment#uoticksanim) · [Русский](RU-UO-Topic-sound-visual-environment#uoticksanim) · [English](EN-UO-Topic-sound-visual-environment#uoticksanim) · [Deutsch](DE-UO-Topic-sound-visual-environment#uoticksanim) · [Français](FR-UO-Topic-sound-visual-environment#uoticksanim) · [Italiano](IT-UO-Topic-sound-visual-environment#uoticksanim) · [Español](ES-UO-Topic-sound-visual-environment#uoticksanim) · [繁體中文](ZH-TW-UO-Topic-sound-visual-environment#uoticksanim) · [日本語](JA-UO-Topic-sound-visual-environment#uoticksanim) · [한국어](KO-UO-Topic-sound-visual-environment#uoticksanim)

<a name="uo-ticksanim-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.TicksAnim();
```

Lee la marca guardada TicksAnim.

<a name="uo-ticksanim-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-ticksanim-valor-devuelto"></a>
### Valor devuelto

int: marca UO.Timer en décimas de segundo desde el inicio del tiempo de ejecución. 0 - la marca aún no se ha fijado o el evento ocurrió en la primera décima de segundo; No son milisegundos ni tiempo calendario.

<a name="uo-ticksanim-comportamiento"></a>
### Comportamiento

- Devuelve el campo ticksAnim. Se actualiza mediante Morph o mediante un resultado distinto de cero Move; no es una observación automática de todas las actividades manuales/del servidor. El comando en sí no cambia la marca.
- UO.Timer() - la marca calcula la edad en décimas de segundo. Las marcas no se comparan entre diferentes tiempos de ejecución.

<a name="uo-ticksanim-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-ticksanim-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.TicksAnim();
UO.Print("TicksAnim: " + Convert.ToString(result));
```

<a name="uo-ticksanim-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Lee la marca guardada TicksAnim.

```csharp
var stamp = UO.TicksAnim();
UO.Print(stamp);
```

<a name="uo-ticksanim-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Devuelve el campo ticksAnim. Se actualiza mediante Morph o mediante un resultado distinto de cero Move; no es una observación automática de todas las actividades manuales/del servidor. El comando en sí no cambia la marca.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var stamp = UO.TicksAnim();
    var ageTenths = UO.Timer() - stamp;
    UO.Print(ageTenths);
    return null;
}
```

<a name="uo-ticksanim-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- UO.Timer() - la marca calcula la edad en décimas de segundo. Las marcas no se comparan entre diferentes tiempos de ejecución.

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
        var before = UO.TicksAnim();
        UO.Wait(250);
        var after = UO.TicksAnim();
        UO.Print(before == after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-ticksanim-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-ticksanim-uoticksanim--uoticksanim"></a>
#### `UO.TicksAnim()` — `UO.TicksAnim()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.TicksAnim`](ES-Runtime-Helpers-9#helper-957d579448ef70b2).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int TicksAnim() => ticksAnim;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
