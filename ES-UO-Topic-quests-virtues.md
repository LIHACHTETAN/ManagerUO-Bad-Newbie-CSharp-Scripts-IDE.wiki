[Українська](UO-Topic-quests-virtues) · [Русский](RU-UO-Topic-quests-virtues) · [English](EN-UO-Topic-quests-virtues) · [Deutsch](DE-UO-Topic-quests-virtues) · [Français](FR-UO-Topic-quests-virtues) · [Italiano](IT-UO-Topic-quests-virtues) · [Español](ES-UO-Topic-quests-virtues) · [繁體中文](ZH-TW-UO-Topic-quests-virtues) · [日本語](JA-UO-Topic-quests-virtues) · [한국어](KO-UO-Topic-quests-virtues)

# Misiones y virtudes

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Solicitudes generales de clientes sobre misiones y virtudes. Las misiones del servidor Age of Power se describen en una sección separada de la Wiki.

## Secciones

| Tema | Comandos y explicaciones |
| --- | --- |
| QuestRequest | [UO.QuestRequest](ES-UO-Topic-quests-virtues#uoquestrequest) |
| Quest Arrow | [UO.GetQuestArrow](ES-UO-Topic-quests-virtues#uogetquestarrow-1) |
| Virtues Gump | [UO.ReqVirtuesGump](ES-UO-Topic-quests-virtues#uoreqvirtuesgump) |
| UseVirtue | [UO.UseVirtue](ES-UO-Topic-quests-virtues#uousevirtue-1) |

<a id="все-команды-темы"></a>
## Todos los comandos del tema

### Misiones / Virtudes

[UO.QuestRequest](ES-UO-Topic-quests-virtues#uoquestrequest) · [UO.GetQuestArrow](ES-UO-Topic-quests-virtues#uogetquestarrow-1) · [UO.ReqVirtuesGump](ES-UO-Topic-quests-virtues#uoreqvirtuesgump) · [UO.UseVirtue](ES-UO-Topic-quests-virtues#uousevirtue-1)

## Ejemplos sobre el tema.

Cada tarjeta de comando tiene varios escenarios independientes: código directo, funciones y clases. A continuación se muestran escenarios breves seleccionados; restricciones y análisis completos están en las cartas.

### UO.GetQuestArrow

[Parámetros, resultado y todos los escenarios](ES-UO-Topic-quests-virtues#uogetquestarrow-1)

```csharp
var arrow = UO.GetQuestArrow();
if (Truth(Truth(arrow[0]) == true))
{
    UO.Print(Convert.ToString(arrow[1]) + ", " + Convert.ToString(arrow[2]));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.UseVirtue

[Parámetros, resultado y todos los escenarios](ES-UO-Topic-quests-virtues#uousevirtue-1)

```csharp
UO.Print(UO.UseVirtue("Honor"));
```

## Referencia completa de comandos

---

<a name="uo-getquestarrow"></a>
## UO.GetQuestArrow

[Українська](UO-Topic-quests-virtues#uogetquestarrow-1) · [Русский](RU-UO-Topic-quests-virtues#uogetquestarrow-1) · [English](EN-UO-Topic-quests-virtues#uogetquestarrow-1) · [Deutsch](DE-UO-Topic-quests-virtues#uogetquestarrow-1) · [Français](FR-UO-Topic-quests-virtues#uogetquestarrow-1) · [Italiano](IT-UO-Topic-quests-virtues#uogetquestarrow-1) · [Español](ES-UO-Topic-quests-virtues#uogetquestarrow-1) · [繁體中文](ZH-TW-UO-Topic-quests-virtues#uogetquestarrow-1) · [日本語](JA-UO-Topic-quests-virtues#uogetquestarrow-1) · [한국어](KO-UO-Topic-quests-virtues#uogetquestarrow-1)

<a name="uo-getquestarrow-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.GetQuestArrow();
dynamic UO.GetQuestArrow(object? point);
```

Lee la posición de la flecha de la tarea servidor. Permite que el script sepa hacia dónde apunta la flecha recibida del servidor; no lee el comando Track.

<a name="uo-getquestarrow-parámetros"></a>
### Parámetros

- `point`: marcador de posición opcional obsoleto. El formulario UO.GetQuestArrow(point) se conserva por motivos de compatibilidad; el argumento no se lee ni se modifica. Utilice UO.GetQuestArrow() y su matriz de retorno.

<a name="uo-getquestarrow-valor-devuelto"></a>
### Valor devuelto

Matriz [existe, x, y], exactamente tres números enteros. [0] - 1 (true), si hay una flecha de servidor, en caso contrario 0 (false); [1] - X, [2] - Y. Sin flecha [0, 0, 0]. Sólo el campo [0] es un atributo booleano; toda la matriz no es bool. Si hay varias flechas se lee la primera guardada, no queda elección por ID.

<a name="uo-getquestarrow-comportamiento"></a>
### Comportamiento

- Las flechas locales y del servidor se almacenan por separado. Track(0) no elimina la flecha del servidor. Sin gráficos, el marcador se guarda y aparece cuando se abre la ventana. Cerrar la ventana del juego no elimina los marcadores; romper la conexión los borra. El servidor puede mover o quitar su flecha. Las coordenadas no prueban que el objetivo sea alcanzable.
- Coordenadas de celda en el mapa actual, no píxeles de ventana. No se aceptan Z ni número de tarjeta. Seleccione un punto existente en su mapa; el equipo no comprueba el terreno, no traza una ruta ni sigue un objetivo en movimiento.
- Marcador de posición opcional obsoleto. El formulario UO.GetQuestArrow(point) se conserva por motivos de compatibilidad; el argumento no se lee ni se modifica. Utilice UO.GetQuestArrow() y su matriz de retorno.

<a name="uo-getquestarrow-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getquestarrow-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetQuestArrow();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getquestarrow-1-aplicación-directa---guión-directo"></a>
#### 1. Aplicación directa - guión directo

**Parámetros y flujo de ejecución:**

- Primero, se marca [0]; entonces [1]/[2] se puede leer como X/Y. No pase toda la matriz como serial o bool.

```csharp
var arrow = UO.GetQuestArrow();
if (Truth(Truth(arrow[0]) == true))
{
    UO.Print(Convert.ToString(arrow[1]) + ", " + Convert.ToString(arrow[2]));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getquestarrow-2-condición-de-juego---función-de-escenario"></a>
#### 2. Condición de juego - función de escenario

**Parámetros y flujo de ejecución:**

- Copia las coordenadas de la flecha del servidor al marcador local Track. Esto no es un movimiento. Si luego el servidor mueve la flecha, el local se quedará en el mismo punto.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var arrow = UO.GetQuestArrow();
    if (Truth(arrow[0] == 1))
    {
        UO.Track(1, arrow[1], arrow[2]);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getquestarrow-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- ArrowDistance devuelve la distancia UO.GetDistance(x,y) al punto del servidor o −1 si no hay flecha. A una distancia de hasta dos celdas, solo se elimina el Track local, permanece la flecha del servidor.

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
        var distance = ArrowDistance();
        if (Truth(distance >= 0) && Truth(distance <= 2))
        {
            UO.Track(0);
        }

        return null;
    }

    dynamic ArrowDistance()
    {
        var arrow = UO.GetQuestArrow();
        if (Truth(arrow[0] == 0))
        {
            return -1;
        }

        return UO.GetDistance(arrow[1], arrow[2]);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getquestarrow-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-getquestarrow-uogetquestarrow--uogetquestarrow"></a>
#### `UO.GetQuestArrow()` — `UO.GetQuestArrow()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Array`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-5#helper-55dc4f0a1c9aac86).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetQuestArrow`](ES-Runtime-Helpers-2#helper-27b53088f3dd3320): `bridge.GetQuestArrow()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "getquestarrow":

                    return new InjectionValue(bridge.GetQuestArrow().Select(value => new InjectionValue(value)).ToArray());
```

<a name="uo-getquestarrow-uogetquestarrowpoint--uogetquestarrowany"></a>
#### `UO.GetQuestArrow(point)` — `UO.GetQuestArrow(Any)`

**Parámetros:** `point` (Any)

**Resultado:** `dynamic` / `Array`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-5#helper-55dc4f0a1c9aac86).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetQuestArrow`](ES-Runtime-Helpers-2#helper-27b53088f3dd3320): `bridge.GetQuestArrow()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "getquestarrow":

                    return new InjectionValue(bridge.GetQuestArrow().Select(value => new InjectionValue(value)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-questrequest"></a>
## UO.QuestRequest

[Українська](UO-Topic-quests-virtues#uoquestrequest) · [Русский](RU-UO-Topic-quests-virtues#uoquestrequest) · [English](EN-UO-Topic-quests-virtues#uoquestrequest) · [Deutsch](DE-UO-Topic-quests-virtues#uoquestrequest) · [Français](FR-UO-Topic-quests-virtues#uoquestrequest) · [Italiano](IT-UO-Topic-quests-virtues#uoquestrequest) · [Español](ES-UO-Topic-quests-virtues#uoquestrequest) · [繁體中文](ZH-TW-UO-Topic-quests-virtues#uoquestrequest) · [日本語](JA-UO-Topic-quests-virtues#uoquestrequest) · [한국어](KO-UO-Topic-quests-virtues#uoquestrequest)

<a name="uo-questrequest-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.QuestRequest();
```

Solicita el menú de tareas del servidor.

<a name="uo-questrequest-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-questrequest-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="uo-questrequest-comportamiento"></a>
### Comportamiento

- QuestRequest pasa GameActions.RequestQuestMenu(_world) a la transmisión del juego. El equipo no lee ni crea tareas.
- En los ejemplos, UO.Wait especifica solo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.

<a name="uo-questrequest-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-questrequest-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.QuestRequest");
UO.QuestRequest();
```

<a name="uo-questrequest-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Solicita el menú de tareas del servidor.

```csharp
UO.QuestRequest();
```

<a name="uo-questrequest-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- QuestRequest pasa GameActions.RequestQuestMenu(_world) a la transmisión del juego. El equipo no lee ni crea tareas.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsOnline()))
    {
        UO.QuestRequest();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-questrequest-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- En los ejemplos, UO.Wait especifica solo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.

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
        UO.QuestRequest();
        UO.Wait(500);
        UO.Print(UO.GetGumpsCount());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-questrequest-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-questrequest-uoquestrequest--uoquestrequest"></a>
#### `UO.QuestRequest()` — `UO.QuestRequest()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-F#helper-ff20f15b59b31eb1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.QuestRequest`](ES-Runtime-Helpers-D#helper-da6b3ab7c1fdb4cf): `bridge.QuestRequest()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "questrequest": bridge.QuestRequest(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-reqvirtuesgump"></a>
## UO.ReqVirtuesGump

[Українська](UO-Topic-quests-virtues#uoreqvirtuesgump) · [Русский](RU-UO-Topic-quests-virtues#uoreqvirtuesgump) · [English](EN-UO-Topic-quests-virtues#uoreqvirtuesgump) · [Deutsch](DE-UO-Topic-quests-virtues#uoreqvirtuesgump) · [Français](FR-UO-Topic-quests-virtues#uoreqvirtuesgump) · [Italiano](IT-UO-Topic-quests-virtues#uoreqvirtuesgump) · [Español](ES-UO-Topic-quests-virtues#uoreqvirtuesgump) · [繁體中文](ZH-TW-UO-Topic-quests-virtues#uoreqvirtuesgump) · [日本語](JA-UO-Topic-quests-virtues#uoreqvirtuesgump) · [한국어](KO-UO-Topic-quests-virtues#uoreqvirtuesgump)

<a name="uo-reqvirtuesgump-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.ReqVirtuesGump();
```

Solicita la ventana de virtudes de un personaje.

<a name="uo-reqvirtuesgump-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-reqvirtuesgump-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="uo-reqvirtuesgump-comportamiento"></a>
### Comportamiento

- RequestVirtuesGump, si hay Jugador, llama a ReplyGump con carácter gumpID=0x1CD, botón=1 y carácter serial. Sin Player no hay petición.
- En los ejemplos, UO.Wait especifica solo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.

<a name="uo-reqvirtuesgump-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-reqvirtuesgump-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.ReqVirtuesGump");
UO.ReqVirtuesGump();
```

<a name="uo-reqvirtuesgump-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Solicita la ventana de virtudes de un personaje.

```csharp
UO.ReqVirtuesGump();
```

<a name="uo-reqvirtuesgump-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- RequestVirtuesGump, si hay Jugador, llama a ReplyGump con carácter gumpID=0x1CD, botón=1 y carácter serial. Sin Player no hay petición.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Self() != 0))
    {
        UO.ReqVirtuesGump();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-reqvirtuesgump-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- En los ejemplos, UO.Wait especifica solo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.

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
        UO.ReqVirtuesGump();
        UO.Wait(500);
        UO.Print(UO.GetGumpsCount());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-reqvirtuesgump-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-reqvirtuesgump-uoreqvirtuesgump--uoreqvirtuesgump"></a>
#### `UO.ReqVirtuesGump()` — `UO.ReqVirtuesGump()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-A#helper-a6d8fc3e1551d9d6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestVirtuesGump`](ES-Runtime-Helpers-6#helper-6289b0b09ce205e6): `bridge.RequestVirtuesGump()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "reqvirtuesgump": bridge.RequestVirtuesGump(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-usevirtue"></a>
## UO.UseVirtue

[Українська](UO-Topic-quests-virtues#uousevirtue-1) · [Русский](RU-UO-Topic-quests-virtues#uousevirtue-1) · [English](EN-UO-Topic-quests-virtues#uousevirtue-1) · [Deutsch](DE-UO-Topic-quests-virtues#uousevirtue-1) · [Français](FR-UO-Topic-quests-virtues#uousevirtue-1) · [Italiano](IT-UO-Topic-quests-virtues#uousevirtue-1) · [Español](ES-UO-Topic-quests-virtues#uousevirtue-1) · [繁體中文](ZH-TW-UO-Topic-quests-virtues#uousevirtue-1) · [日本語](JA-UO-Topic-quests-virtues#uousevirtue-1) · [한국어](KO-UO-Topic-quests-virtues#uousevirtue-1)

<a name="uo-usevirtue-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.UseVirtue(object? virtueName);
```

Pide la aplicación de la virtud.

<a name="uo-usevirtue-parámetros"></a>
### Parámetros

- `virtueName` — El nombre honor/sacrificio/valor/compasión/honestidad/humildad/justicia/espiritualidad no distingue entre mayúsculas y minúsculas, se eliminan los espacios exteriores o el texto double ID 1..8.

<a name="uo-usevirtue-valor-devuelto"></a>
### Valor devuelto

Indicador numérico int: 1 - válido ID 1..8 enviado a través de Send_InvokeVirtueRequest; 0 - nombre desconocido/ID no válido. Esto no es una confirmación del efecto del servidor.

<a name="uo-usevirtue-comportamiento"></a>
### Comportamiento

- Los nombres corresponden a ID: Honor=1, Sacrificio=2, Valor=3, Compasión=4, Honestidad=5, Humildad=6, Justicia=7, Espiritualidad=8. El análisis numérico de esta función utiliza int.TryParse, no conversión 0x.
- El equipo en sí no establece una meta de seguimiento ni verifica los puntos de virtud/disponibilidad; esto lo determina el servidor.

<a name="uo-usevirtue-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-usevirtue-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.UseVirtue("Honor");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-usevirtue-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Pide la aplicación de la virtud.

```csharp
UO.Print(UO.UseVirtue("Honor"));
```

<a name="uo-usevirtue-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Los nombres corresponden a ID: Honor=1, Sacrificio=2, Valor=3, Compasión=4, Honestidad=5, Humildad=6, Justicia=7, Espiritualidad=8. El análisis numérico de esta función utiliza int.TryParse, no conversión 0x.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.UseVirtue("1"));
    return null;
}
```

<a name="uo-usevirtue-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- El equipo en sí no establece una meta de seguimiento ni verifica los puntos de virtud/disponibilidad; esto lo determina el servidor.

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
        var accepted = UO.UseVirtue("Honor");
        if (Truth(accepted))
        {
            UO.Print("Virtue request sent");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-usevirtue-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-usevirtue-uousevirtuevirtuename--uousevirtueany"></a>
#### `UO.UseVirtue(virtueName)` — `UO.UseVirtue(Any)`

**Parámetros:** `virtueName` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-4#helper-4b1bdd32ce5382e1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseVirtue`](ES-Runtime-Helpers-F#helper-fc4696da57854248): `bridge.UseVirtue(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "usevirtue": return new InjectionValue(bridge.UseVirtue(Text(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
