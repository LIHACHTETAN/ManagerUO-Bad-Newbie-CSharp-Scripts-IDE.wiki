[Українська](UO-Topic-targeting) · [Русский](RU-UO-Topic-targeting) · [English](EN-UO-Topic-targeting) · [Deutsch](DE-UO-Topic-targeting) · [Français](FR-UO-Topic-targeting) · [Italiano](IT-UO-Topic-targeting) · [Español](ES-UO-Topic-targeting) · [繁體中文](ZH-TW-UO-Topic-targeting) · [日本語](JA-UO-Topic-targeting) · [한국어](KO-UO-Topic-targeting)

# Targeting

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Respuesta manual con cursor de destino y respuesta preestablecida WaitTarget. Establecer una meta esperada y realizar una acción son operaciones separadas.

## Secciones

| Tema | Comandos y explicaciones |
| --- | --- |
| Target | [UO.Target](ES-UO-Topic-targeting#uo-target) |
| TargetID | [UO.TargetID](ES-UO-Topic-targeting#uo-targetid) |
| TargetToObject | [UO.TargetToObject](ES-UO-Topic-targeting#uo-targettoobject) |
| TargetToTile | [UO.TargetToTile](ES-UO-Topic-targeting#uo-targettotile) |
| TargetToXYZ | [UO.TargetToXYZ](ES-UO-Topic-targeting#uo-targettoxyz) |
| TargetByResource | [UO.TargetByResource](ES-UO-Topic-targeting#uo-targetbyresource) |
| WaitTarget | [UO.WaitTarget](ES-UO-Topic-targeting#uo-waittarget) |
| WaitTargetObject | [UO.WaitTargetObject](ES-UO-Topic-targeting#uo-waittargetobject) |
| WaitTargetType | [UO.WaitTargetType](ES-UO-Topic-targeting#uo-waittargettype) |
| WaitTargetTile | [UO.WaitTargetTile](ES-UO-Topic-targeting#uo-waittargettile) |
| WaitTargetXYZ | [UO.WaitTargetXYZ](ES-UO-Topic-targeting#uo-waittargetxyz) |
| WaitTargetSelf | [UO.WaitTargetSelf](ES-UO-Topic-targeting#uo-waittargetself) |
| LastTarget | [UO.LastTarget](ES-UO-Topic-targeting#uo-lasttarget) |
| CancelTarget | [UO.CancelTarget](ES-UO-Topic-targeting#uo-canceltarget) |
| Client Target Response | [UO.ClientRequestObjectTarget](ES-UO-Topic-targeting#uo-clientrequestobjecttarget) · [UO.ClientRequestTileTarget](ES-UO-Topic-targeting#uo-clientrequesttiletarget) · [UO.WaitForClientTargetResponse](ES-UO-Topic-targeting#uo-waitforclienttargetresponse) · [UO.ClientTargetResponse](ES-UO-Topic-targeting#uo-clienttargetresponse) |

<a id="все-команды-темы"></a>
## Todos los comandos del tema

### Objetivos

[UO.Target](ES-UO-Topic-targeting#uo-target) · [UO.TargetID](ES-UO-Topic-targeting#uo-targetid) · [UO.Targeting](ES-UO-Topic-targeting#uo-targeting) · [UO.TargetPresent](ES-UO-Topic-targeting#uo-targetpresent) · [UO.TargetToObject](ES-UO-Topic-targeting#uo-targettoobject) · [UO.TargetToTile](ES-UO-Topic-targeting#uo-targettotile) · [UO.TargetToXYZ](ES-UO-Topic-targeting#uo-targettoxyz) · [UO.TargetByResource](ES-UO-Topic-targeting#uo-targetbyresource) · [UO.LastTarget](ES-UO-Topic-targeting#uo-lasttarget) · [UO.LastTargetX](ES-UO-Topic-targeting#uo-lasttargetx) · [UO.LastTargetY](ES-UO-Topic-targeting#uo-lasttargety) · [UO.LastTile](ES-UO-Topic-targeting#uo-lasttile) · [UO.TicksTarget](ES-UO-Topic-targeting#uo-tickstarget)

### Waiting / Cancelar

[UO.WaitTarget](ES-UO-Topic-targeting#uo-waittarget) · [UO.WaitTargetObject](ES-UO-Topic-targeting#uo-waittargetobject) · [UO.WaitTargetType](ES-UO-Topic-targeting#uo-waittargettype) · [UO.WaitTargetObjectType](ES-UO-Topic-targeting#uo-waittargetobjecttype) · [UO.WaitTargetTile](ES-UO-Topic-targeting#uo-waittargettile) · [UO.WaitTargetXYZ](ES-UO-Topic-targeting#uo-waittargetxyz) · [UO.WaitTargetSelf](ES-UO-Topic-targeting#uo-waittargetself) · [UO.WaitTargetGround](ES-UO-Topic-targeting#uo-waittargetground) · [UO.WaitTargetLast](ES-UO-Topic-targeting#uo-waittargetlast) · [UO.WaitForTarget](ES-UO-Topic-targeting#uo-waitfortarget) · [UO.IsWaitTargetActive](ES-UO-Topic-targeting#uo-iswaittargetactive) · [UO.CancelTarget](ES-UO-Topic-targeting#uo-canceltarget) · [UO.CancelWaitTarget](ES-UO-Topic-targeting#uo-cancelwaittarget)

### Cliente Target Respuesta

[UO.ClientRequestObjectTarget](ES-UO-Topic-targeting#uo-clientrequestobjecttarget) · [UO.ClientRequestTileTarget](ES-UO-Topic-targeting#uo-clientrequesttiletarget) · [UO.ClientTargetResponse](ES-UO-Topic-targeting#uo-clienttargetresponse) · [UO.ClientTargetResponsePresent](ES-UO-Topic-targeting#uo-clienttargetresponsepresent) · [UO.WaitForClientTargetResponse](ES-UO-Topic-targeting#uo-waitforclienttargetresponse)

## Ejemplos sobre el tema.

Cada tarjeta de comando tiene varios escenarios independientes: código directo, funciones y clases. A continuación se muestran escenarios breves seleccionados; restricciones y análisis completos están en las cartas.

### UO.WaitTargetObject

[Parámetros, resultado y todos los escenarios](ES-UO-Topic-targeting#uo-waittargetobject)

```csharp
UO.CancelWaitTarget();
UO.WaitTargetObject("self");
UO.UseSkill("Anatomy");
```

### UO.TargetToXYZ

[Parámetros, resultado y todos los escenarios](ES-UO-Topic-targeting#uo-targettoxyz)

```csharp
if (Truth(UO.TargetPresent()))
{
    UO.TargetToXYZ(1445, 1690, 0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

## Referencia completa de comandos

---

<a name="uo-canceltarget"></a>
## UO.CancelTarget

[Українська](UO-Topic-targeting#uo-canceltarget) · [Русский](RU-UO-Topic-targeting#uo-canceltarget) · [English](EN-UO-Topic-targeting#uo-canceltarget) · [Deutsch](DE-UO-Topic-targeting#uo-canceltarget) · [Français](FR-UO-Topic-targeting#uo-canceltarget) · [Italiano](IT-UO-Topic-targeting#uo-canceltarget) · [Español](ES-UO-Topic-targeting#uo-canceltarget) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-canceltarget) · [日本語](JA-UO-Topic-targeting#uo-canceltarget) · [한국어](KO-UO-Topic-targeting#uo-canceltarget)

<a name="uo-canceltarget-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.CancelTarget();
```

Cancela el cursor activo y borra las respuestas en forma de cruz preparadas.

<a name="uo-canceltarget-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-canceltarget-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno. Llame en una línea separada; no lo utilice como true/false, serial o type. ¿Metadatos object? para formularios compatibles no cambia el resultado real void.

<a name="uo-canceltarget-comportamiento"></a>
### Comportamiento

- Las respuestas ya enviadas al servidor no se recuperan.
- Se cancela el destino de devolución de llamada local; Para un destino de servidor activo, se envía una cancelación de destino.
- La cola es común al cliente: su limpieza se aplica a las respuestas preparadas de todos los procedimientos.

<a name="uo-canceltarget-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-canceltarget-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.CancelTarget");
UO.CancelTarget();
```

<a name="uo-canceltarget-1-no-estar-preparado---guión-directo"></a>
#### 1. No estar preparado - guión directo

**Parámetros y flujo de ejecución:**

- No hay argumentos.
- Se elimina la respuesta pendiente a self.

```csharp
UO.WaitTargetSelf();
UO.CancelTarget();
```

<a name="uo-canceltarget-2-reemplazar-un-punto-previamente-preparado---función-de-script"></a>
#### 2. Reemplazar un punto previamente preparado - función de script

**Parámetros y flujo de ejecución:**

- 1445/1690/0 es un ejemplo de un nuevo punto en el mundo.
- Las respuestas antiguas se eliminan antes de establecer una nueva meta.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.CancelTarget();
    UO.WaitTargetXYZ(1445, 1690, 0);
    return null;
}
```

<a name="uo-canceltarget-3-rechazar-después-del-tiempo-de-espera---clase-de-script"></a>
#### 3. Rechazar después del tiempo de espera - clase de script

**Parámetros y flujo de ejecución:**

- UO.Wait=1000 ms es una limitación de este ejemplo.
- Se comprueba la cola restante, no el éxito de la habilidad. Si no hay un punto de mira del servidor, el siguiente comando externo no recibirá la respuesta anterior.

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
        UO.WaitTargetSelf();
        UO.UseSkill("Anatomy");
        await Delay(1000);
        if (Truth(UO.IsWaitTargetActive()))
        {
            UO.CancelTarget();
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-canceltarget-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-canceltarget-uocanceltarget--uocanceltarget"></a>
#### `UO.CancelTarget()` — `UO.CancelTarget()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.CancelTarget`](ES-Runtime-Helpers-1#helper-114c01138961e82b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWaitTargetQueue`](ES-Runtime-Helpers-6#helper-645bfb722a27829f): `bridge.GetWaitTargetQueue()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsTargeting`](ES-Runtime-Helpers-A#helper-a46e9004df627c9d): `bridge.IsTargeting()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelTarget`](ES-Runtime-Helpers-9#helper-9022a5fcc749b807): `bridge.CancelTarget()`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ES-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("Targeting cancelled")`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void CancelTarget()

        {

            var waitTargetQueue = bridge.GetWaitTargetQueue();

            if (waitTargetQueue.Length > 0 || bridge.IsTargeting() != 0)

            {

                bridge.CancelTarget();

                SystemMessage("Targeting cancelled");

            }

            else

                SystemMessage("Error: no target to cancel");

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-cancelwaittarget"></a>
## UO.CancelWaitTarget

[Українська](UO-Topic-targeting#uo-cancelwaittarget) · [Русский](RU-UO-Topic-targeting#uo-cancelwaittarget) · [English](EN-UO-Topic-targeting#uo-cancelwaittarget) · [Deutsch](DE-UO-Topic-targeting#uo-cancelwaittarget) · [Français](FR-UO-Topic-targeting#uo-cancelwaittarget) · [Italiano](IT-UO-Topic-targeting#uo-cancelwaittarget) · [Español](ES-UO-Topic-targeting#uo-cancelwaittarget) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-cancelwaittarget) · [日本語](JA-UO-Topic-targeting#uo-cancelwaittarget) · [한국어](KO-UO-Topic-targeting#uo-cancelwaittarget)

<a name="uo-cancelwaittarget-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.CancelWaitTarget();
```

Borra las respuestas en forma de cruz preparadas.

<a name="uo-cancelwaittarget-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-cancelwaittarget-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno. Llame en una línea separada; no lo utilice como true/false, serial o type. ¿Metadatos object? para formularios compatibles no cambia el resultado real void.

<a name="uo-cancelwaittarget-comportamiento"></a>
### Comportamiento

- Las respuestas ya enviadas al servidor no se recuperan.
- El cursor abierto permanece activo; se puede procesar manualmente más tarde.
- La cola es común al cliente: su limpieza se aplica a las respuestas preparadas de todos los procedimientos.

<a name="uo-cancelwaittarget-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-cancelwaittarget-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.CancelWaitTarget");
UO.CancelWaitTarget();
```

<a name="uo-cancelwaittarget-1-no-estar-preparado---guión-directo"></a>
#### 1. No estar preparado - guión directo

**Parámetros y flujo de ejecución:**

- No hay argumentos.
- Se elimina la respuesta pendiente a self.

```csharp
UO.WaitTargetSelf();
UO.CancelWaitTarget();
```

<a name="uo-cancelwaittarget-2-reemplazar-un-punto-previamente-preparado---función-de-script"></a>
#### 2. Reemplazar un punto previamente preparado - función de script

**Parámetros y flujo de ejecución:**

- 1445/1690/0 es un ejemplo de un nuevo punto en el mundo.
- Las respuestas antiguas se eliminan antes de establecer una nueva meta.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.CancelWaitTarget();
    UO.WaitTargetXYZ(1445, 1690, 0);
    return null;
}
```

<a name="uo-cancelwaittarget-3-rechazar-después-del-tiempo-de-espera---clase-de-script"></a>
#### 3. Rechazar después del tiempo de espera - clase de script

**Parámetros y flujo de ejecución:**

- UO.Wait=1000 ms es una limitación de este ejemplo.
- Se comprueba la cola restante, no el éxito de la habilidad. Si no hay un punto de mira del servidor, el siguiente comando externo no recibirá la respuesta anterior.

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
        UO.WaitTargetSelf();
        UO.UseSkill("Anatomy");
        await Delay(1000);
        if (Truth(UO.IsWaitTargetActive()))
        {
            UO.CancelWaitTarget();
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-cancelwaittarget-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-cancelwaittarget-uocancelwaittarget--uocancelwaittarget"></a>
#### `UO.CancelWaitTarget()` — `UO.CancelWaitTarget()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-8#helper-8a41c22f02754ec9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelWaitTarget`](ES-Runtime-Helpers-D#helper-d2b93e82972cdefd): `bridge.CancelWaitTarget()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "cancelwaittarget": bridge.CancelWaitTarget(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clientrequestobjecttarget"></a>
## UO.ClientRequestObjectTarget

[Українська](UO-Topic-targeting#uo-clientrequestobjecttarget) · [Русский](RU-UO-Topic-targeting#uo-clientrequestobjecttarget) · [English](EN-UO-Topic-targeting#uo-clientrequestobjecttarget) · [Deutsch](DE-UO-Topic-targeting#uo-clientrequestobjecttarget) · [Français](FR-UO-Topic-targeting#uo-clientrequestobjecttarget) · [Italiano](IT-UO-Topic-targeting#uo-clientrequestobjecttarget) · [Español](ES-UO-Topic-targeting#uo-clientrequestobjecttarget) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-clientrequestobjecttarget) · [日本語](JA-UO-Topic-targeting#uo-clientrequestobjecttarget) · [한국어](KO-UO-Topic-targeting#uo-clientrequestobjecttarget)

<a name="uo-clientrequestobjecttarget-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.ClientRequestObjectTarget();
```

Abre una mira local para seleccionar manualmente un elemento o personaje.

<a name="uo-clientrequestobjecttarget-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-clientrequestobjecttarget-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno. Llame en una línea separada; no lo utilice como true/false, serial o type. ¿Metadatos object? para formularios compatibles no cambia el resultado real void.

<a name="uo-clientrequestobjecttarget-comportamiento"></a>
### Comportamiento

- Se restablece el resultado anterior de este tiempo de ejecución. El comando regresa inmediatamente, sin esperar un clic.
- El resultado se lee ClientTargetResponse después de WaitForClientTargetResponse o ClientTargetResponsePresent.
- Al detener un procedimiento en ejecución se elimina el alcance que le pertenece en el marco más cercano. Si otra solicitud ya ha reemplazado el cursor, cancelarla no se ve afectada.
- Una cruz de interfaz de cliente no se puede utilizar simultáneamente para dos selecciones manuales independientes. No inicie una nueva solicitud hasta que la anterior haya sido procesada.

<a name="uo-clientrequestobjecttarget-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-clientrequestobjecttarget-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.ClientRequestObjectTarget");
UO.ClientRequestObjectTarget();
```

<a name="uo-clientrequestobjecttarget-1-selecciona-un-elemento-o-personaje---guión-directo"></a>
#### 1. Selecciona un elemento o personaje - guión directo

**Parámetros y flujo de ejecución:**

- 5000: haga clic en tiempo de espera de espera en milisegundos. La nueva consulta restablece el resultado anterior.
- Una matriz de cinco campos indica el objeto seleccionado. el resultado[0] es serial, no type.

```csharp
UO.ClientRequestObjectTarget();
if (Truth(UO.WaitForClientTargetResponse(5000)))
{
    var result = UO.ClientTargetResponse();
    if (Truth(ArrayLength(result) == 5))
    {
        UO.Print("Serial: " + UO.Int2Hex(result[0]));
    }
    else
    {
        UO.Print("Selection cancelled");
    }
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clientrequestobjecttarget-2-cancelar-es-una-respuesta-pero-no-un-objeto-función-de-script"></a>
#### 2. Cancelar es una respuesta, pero no un objeto: función de script

**Parámetros y flujo de ejecución:**

- CancelTarget cancela la selección local; la devolución de llamada devuelve un resultado vacío.
- ClientTargetResponsePresent da 1, pero la longitud de la matriz es 0. No acceda al resultado[0] sin verificar la longitud.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClientRequestObjectTarget();
    UO.CancelTarget();
    if (Truth(UO.ClientTargetResponsePresent()))
    {
        var result = UO.ClientTargetResponse();
        UO.Print("Fields: " + Convert.ToString(ArrayLength(result)));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clientrequestobjecttarget-3-seleccione-el-objeto-y-guarde-la-referencia-con-nombre-clase-de-secuencia-de-comandos"></a>
#### 3. Seleccione el objeto y guarde la referencia con nombre: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- La respuesta contiene cinco campos; serial está en el resultado[0]. El tiempo de espera y la cancelación no producen un serial utilizable.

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
        UO.ClientRequestObjectTarget();
        if (UO.WaitForClientTargetResponse(5000) == 0)
            return false;
        var result = UO.ClientTargetResponse();
        if (((object? [])result).Length != 5 || Convert.ToInt32(result[0]) == 0)
            return false;
        UO.AddObject("selected_object", result[0]);
        UO.Print($"Saved object: {UO.GetName(result[0])}");
        return true;
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clientrequestobjecttarget-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-clientrequestobjecttarget-uoclientrequestobjecttarget--uoclientrequestobjecttarget"></a>
#### `UO.ClientRequestObjectTarget()` — `UO.ClientRequestObjectTarget()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-8#helper-80310dd9ab0dcfee).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestClientTarget`](ES-Runtime-Helpers-2#helper-2468e7f368bf3a7c): `bridge.RequestClientTarget(false)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "clientrequestobjecttarget": bridge.RequestClientTarget(false); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clientrequesttiletarget"></a>
## UO.ClientRequestTileTarget

[Українська](UO-Topic-targeting#uo-clientrequesttiletarget) · [Русский](RU-UO-Topic-targeting#uo-clientrequesttiletarget) · [English](EN-UO-Topic-targeting#uo-clientrequesttiletarget) · [Deutsch](DE-UO-Topic-targeting#uo-clientrequesttiletarget) · [Français](FR-UO-Topic-targeting#uo-clientrequesttiletarget) · [Italiano](IT-UO-Topic-targeting#uo-clientrequesttiletarget) · [Español](ES-UO-Topic-targeting#uo-clientrequesttiletarget) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-clientrequesttiletarget) · [日本語](JA-UO-Topic-targeting#uo-clientrequesttiletarget) · [한국어](KO-UO-Topic-targeting#uo-clientrequesttiletarget)

<a name="uo-clientrequesttiletarget-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.ClientRequestTileTarget();
```

Abre una mira local para seleccionar manualmente un punto/mosaico u objeto.

<a name="uo-clientrequesttiletarget-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-clientrequesttiletarget-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno. Llame en una línea separada; no lo utilice como true/false, serial o type. ¿Metadatos object? para formularios compatibles no cambia el resultado real void.

<a name="uo-clientrequesttiletarget-comportamiento"></a>
### Comportamiento

- Se restablece el resultado anterior de este tiempo de ejecución. El comando regresa inmediatamente, sin esperar un clic.
- El resultado se lee ClientTargetResponse después de WaitForClientTargetResponse o ClientTargetResponsePresent.
- Al detener un procedimiento en ejecución se elimina el alcance que le pertenece en el marco más cercano. Si otra solicitud ya ha reemplazado el cursor, cancelarla no se ve afectada.
- Una cruz de interfaz de cliente no se puede utilizar simultáneamente para dos selecciones manuales independientes. No inicie una nueva solicitud hasta que la anterior haya sido procesada.

<a name="uo-clientrequesttiletarget-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-clientrequesttiletarget-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.ClientRequestTileTarget");
UO.ClientRequestTileTarget();
```

<a name="uo-clientrequesttiletarget-1-leer-las-coordenadas-del-mosaico-seleccionado---guión-directo"></a>
#### 1. Leer las coordenadas del mosaico seleccionado - guión directo

**Parámetros y flujo de ejecución:**

- resultado[1] - graphic, resultado[2]/[3]/[4] - X/Y/Z. El mosaico mundial serial tiene un resultado[0] igual a 0.
- El tipo, las coordenadas y serial son campos separados. No hay ningún índice de capa estática en esta matriz.

```csharp
UO.ClientRequestTileTarget();
if (Truth(UO.WaitForClientTargetResponse(5000)))
{
    var result = UO.ClientTargetResponse();
    if (Truth(ArrayLength(result) == 5))
    {
        UO.Print("Type: " + UO.Int2Hex(result[1]));
        UO.Print(Convert.ToString(result[2]) + "," + Convert.ToString(result[3]) + "," + Convert.ToString(result[4]));
    }
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clientrequesttiletarget-2-guarde-las-coordenadas-de-la-celda-seleccionada---función-de-script"></a>
#### 2. Guarde las coordenadas de la celda seleccionada - función de script

**Parámetros y flujo de ejecución:**

- Para la celda, X/Y/Z están en los campos 2/3/4. Cadenas de tiendas globales; graphic y serial no reemplazan las coordenadas aquí.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClientRequestTileTarget();
    if (UO.WaitForClientTargetResponse(5000) == 0)
        return false;
    var selection = (object? [])UO.ClientTargetResponse();
    if (selection.Length != 5)
        return false;
    UO.SetGlobal("route.x", Convert.ToString(selection[2]));
    UO.SetGlobal("route.y", Convert.ToString(selection[3]));
    UO.SetGlobal("route.z", Convert.ToString(selection[4]));
    return true;
    return null;
}
```

<a name="uo-clientrequesttiletarget-3-abortar-la-selección-de-celda-local---clase-de-script"></a>
#### 3. Abortar la selección de celda local - clase de script

**Parámetros y flujo de ejecución:**

- CancelTarget anula el cursor local. La presencia de una devolución de llamada después de la cancelación no significa la presencia de una selección exitosa.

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
        UO.ClientRequestTileTarget();
        await WaitAsync(1000);
        UO.CancelTarget();
        if (UO.ClientTargetResponsePresent() != 0)
        {
            var result = (object? [])UO.ClientTargetResponse();
            UO.Print($"Response after cancel: {result.Length} fields");
        }

        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clientrequesttiletarget-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-clientrequesttiletarget-uoclientrequesttiletarget--uoclientrequesttiletarget"></a>
#### `UO.ClientRequestTileTarget()` — `UO.ClientRequestTileTarget()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-D#helper-d4ab0f2e13bebcc3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestClientTarget`](ES-Runtime-Helpers-2#helper-2468e7f368bf3a7c): `bridge.RequestClientTarget(true)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "clientrequesttiletarget": bridge.RequestClientTarget(true); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clienttargetresponse"></a>
## UO.ClientTargetResponse

[Українська](UO-Topic-targeting#uo-clienttargetresponse) · [Русский](RU-UO-Topic-targeting#uo-clienttargetresponse) · [English](EN-UO-Topic-targeting#uo-clienttargetresponse) · [Deutsch](DE-UO-Topic-targeting#uo-clienttargetresponse) · [Français](FR-UO-Topic-targeting#uo-clienttargetresponse) · [Italiano](IT-UO-Topic-targeting#uo-clienttargetresponse) · [Español](ES-UO-Topic-targeting#uo-clienttargetresponse) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-clienttargetresponse) · [日本語](JA-UO-Topic-targeting#uo-clienttargetresponse) · [한국어](KO-UO-Topic-targeting#uo-clienttargetresponse)

<a name="uo-clienttargetresponse-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.ClientTargetResponse();
```

Copia el resultado del último ClientRequest* local a una matriz.

<a name="uo-clienttargetresponse-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-clienttargetresponse-valor-devuelto"></a>
### Valor devuelto

Conjunto de cinco int: [0]=serial objeto (0 cerca del suelo/estático), [1]=graphic/type, [2]=X, [3]=Y, [4]=Z. Se devuelve una matriz vacía antes de la selección, después de restablecerla mediante una nueva solicitud o tras una cancelación o selección inapropiada. Falta hue, mapa, índice de capa estática y atributo terrestre/estático. Este no es un objeto con campos con nombre.

<a name="uo-clienttargetresponse-comportamiento"></a>
### Comportamiento

- La lectura no consume el resultado: se puede volver a leer. El nuevo ClientRequest* lo reemplaza.
- Siempre marque ArrayLength(resultado)=5 antes de acceder a los índices.

<a name="uo-clienttargetresponse-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-clienttargetresponse-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.ClientTargetResponse();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-clienttargetresponse-1-selecciona-un-elemento-o-personaje---guión-directo"></a>
#### 1. Selecciona un elemento o personaje - guión directo

**Parámetros y flujo de ejecución:**

- 5000: haga clic en tiempo de espera de espera en milisegundos. La nueva consulta restablece el resultado anterior.
- Una matriz de cinco campos indica el objeto seleccionado. el resultado[0] es serial, no type.

```csharp
UO.ClientRequestObjectTarget();
if (Truth(UO.WaitForClientTargetResponse(5000)))
{
    var result = UO.ClientTargetResponse();
    if (Truth(ArrayLength(result) == 5))
    {
        UO.Print("Serial: " + UO.Int2Hex(result[0]));
    }
    else
    {
        UO.Print("Selection cancelled");
    }
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clienttargetresponse-2-leer-las-coordenadas-del-mosaico-seleccionado---función-de-script"></a>
#### 2. Leer las coordenadas del mosaico seleccionado - función de script

**Parámetros y flujo de ejecución:**

- resultado[1] - graphic, resultado[2]/[3]/[4] - X/Y/Z. El mosaico mundial serial tiene un resultado[0] igual a 0.
- El tipo, las coordenadas y serial son campos separados. No hay ningún índice de capa estática en esta matriz.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClientRequestTileTarget();
    if (Truth(UO.WaitForClientTargetResponse(5000)))
    {
        var result = UO.ClientTargetResponse();
        if (Truth(ArrayLength(result) == 5))
        {
            UO.Print("Type: " + UO.Int2Hex(result[1]));
            UO.Print(Convert.ToString(result[2]) + "," + Convert.ToString(result[3]) + "," + Convert.ToString(result[4]));
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clienttargetresponse-3-cancelar-es-una-respuesta-pero-no-un-objeto---clase-de-script"></a>
#### 3. Cancelar es una respuesta, pero no un objeto - clase de script

**Parámetros y flujo de ejecución:**

- CancelTarget cancela la selección local; la devolución de llamada devuelve un resultado vacío.
- ClientTargetResponsePresent da 1, pero la longitud de la matriz es 0. No acceda al resultado[0] sin verificar la longitud.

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
        UO.ClientRequestObjectTarget();
        UO.CancelTarget();
        if (Truth(UO.ClientTargetResponsePresent()))
        {
            var result = UO.ClientTargetResponse();
            UO.Print("Fields: " + Convert.ToString(ArrayLength(result)));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clienttargetresponse-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-clienttargetresponse-uoclienttargetresponse--uoclienttargetresponse"></a>
#### `UO.ClientTargetResponse()` — `UO.ClientTargetResponse()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-3#helper-3c581e99cee5b27f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientTargetResponse`](ES-Runtime-Helpers-D#helper-d974c43074e2aa90): `bridge.ClientTargetResponse()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "clienttargetresponse":

                    return new InjectionValue(bridge.ClientTargetResponse().Select(value => new InjectionValue(value)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clienttargetresponsepresent"></a>
## UO.ClientTargetResponsePresent

[Українська](UO-Topic-targeting#uo-clienttargetresponsepresent) · [Русский](RU-UO-Topic-targeting#uo-clienttargetresponsepresent) · [English](EN-UO-Topic-targeting#uo-clienttargetresponsepresent) · [Deutsch](DE-UO-Topic-targeting#uo-clienttargetresponsepresent) · [Français](FR-UO-Topic-targeting#uo-clienttargetresponsepresent) · [Italiano](IT-UO-Topic-targeting#uo-clienttargetresponsepresent) · [Español](ES-UO-Topic-targeting#uo-clienttargetresponsepresent) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-clienttargetresponsepresent) · [日本語](JA-UO-Topic-targeting#uo-clienttargetresponsepresent) · [한국어](KO-UO-Topic-targeting#uo-clienttargetresponsepresent)

<a name="uo-clienttargetresponsepresent-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.ClientTargetResponsePresent();
```

Comprueba si se recibió una respuesta a la última solicitud de selección local.

<a name="uo-clienttargetresponsepresent-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-clienttargetresponsepresent-valor-devuelto"></a>
### Valor devuelto

int 1: la devolución de llamada ya respondió, incluida la cancelación; 0: la nueva selección aún no se ha completado. El valor 1 no garantiza la existencia del objeto: cuando se cancela, ClientTargetResponse devuelve un Array vacío.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

<a name="uo-clienttargetresponsepresent-comportamiento"></a>
### Comportamiento

- No indica la presencia de una vista del servidor y no describe la cola WaitTarget.
- Leer el resultado no borra este indicador; se restablece con el siguiente ClientRequest*.

<a name="uo-clienttargetresponsepresent-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-clienttargetresponsepresent-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.ClientTargetResponsePresent();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-clienttargetresponsepresent-1-cancelar-es-una-respuesta-pero-no-un-objeto-guión-sencillo"></a>
#### 1. Cancelar es una respuesta, pero no un objeto: guión sencillo

**Parámetros y flujo de ejecución:**

- CancelTarget cancela la selección local; la devolución de llamada devuelve un resultado vacío.
- ClientTargetResponsePresent da 1, pero la longitud de la matriz es 0. No acceda al resultado[0] sin verificar la longitud.

```csharp
UO.ClientRequestObjectTarget();
UO.CancelTarget();
if (Truth(UO.ClientTargetResponsePresent()))
{
    var result = UO.ClientTargetResponse();
    UO.Print("Fields: " + Convert.ToString(ArrayLength(result)));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clienttargetresponsepresent-2-verificar-la-preparación-después-de-seleccionar-un-objeto---función-de-script"></a>
#### 2. Verificar la preparación después de seleccionar un objeto - función de script

**Parámetros y flujo de ejecución:**

- Se comprueba tanto la preparación de la respuesta como su contenido. El signo 1 no es un objeto serial.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClientRequestObjectTarget();
    if (UO.WaitForClientTargetResponse(5000) == 0)
        return false;
    if (UO.ClientTargetResponsePresent() == 0)
        return false;
    var response = (object? [])UO.ClientTargetResponse();
    return response.Length == 5 && Convert.ToInt32(response[0]) != 0;
    return null;
}
```

<a name="uo-clienttargetresponsepresent-3-encuesta-de-preparación-para-la-selección-de-celdas-clase-de-secuencia-de-comandos"></a>
#### 3. Encuesta de preparación para la selección de celdas: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- El sondeo está limitado a cinco segundos. Si no hay respuesta, el cursor se cancela; Los campos X/Y/Z se leen solo a partir de la respuesta completa.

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
        UO.ClientRequestTileTarget();
        for (int attempt = 0; attempt < 50; attempt++)
        {
            if (UO.ClientTargetResponsePresent() != 0)
            {
                var response = (object? [])UO.ClientTargetResponse();
                if (response.Length == 5)
                    UO.Print($"Selected tile: {response[2]},{response[3]},{response[4]}");
                return null;
            }

            await WaitAsync(100);
        }

        UO.CancelTarget();
        UO.Print("Selection timed out");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clienttargetresponsepresent-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-clienttargetresponsepresent-uoclienttargetresponsepresent--uoclienttargetresponsepresent"></a>
#### `UO.ClientTargetResponsePresent()` — `UO.ClientTargetResponsePresent()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-0#helper-03a6165886209873).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientTargetResponsePresent`](ES-Runtime-Helpers-8#helper-8f06eadea671866c): `bridge.ClientTargetResponsePresent()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "clienttargetresponsepresent": return new InjectionValue(bridge.ClientTargetResponsePresent());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-iswaittargetactive"></a>
## UO.IsWaitTargetActive

[Українська](UO-Topic-targeting#uo-iswaittargetactive) · [Русский](RU-UO-Topic-targeting#uo-iswaittargetactive) · [English](EN-UO-Topic-targeting#uo-iswaittargetactive) · [Deutsch](DE-UO-Topic-targeting#uo-iswaittargetactive) · [Français](FR-UO-Topic-targeting#uo-iswaittargetactive) · [Italiano](IT-UO-Topic-targeting#uo-iswaittargetactive) · [Español](ES-UO-Topic-targeting#uo-iswaittargetactive) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-iswaittargetactive) · [日本語](JA-UO-Topic-targeting#uo-iswaittargetactive) · [한국어](KO-UO-Topic-targeting#uo-iswaittargetactive)

<a name="uo-iswaittargetactive-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.IsWaitTargetActive();
```

Comprueba si las respuestas preparadas permanecen en la cola de destino.

<a name="uo-iswaittargetactive-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-iswaittargetactive-valor-devuelto"></a>
### Valor devuelto

int 1: hay un objetivo diferido no cancelado de un objeto, mosaico o cancelación de la siguiente vista; 0: la cola está vacía. Es no tener un cursor abierto; para el cursor utilice TargetPresent/Targeting.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

<a name="uo-iswaittargetactive-comportamiento"></a>
### Comportamiento

- Se lee toda la cola del cliente. Si se ejecutan varios procedimientos simultáneamente, se tienen en cuenta las respuestas de cada uno de ellos.
- Cero sólo significa que no hay respuesta pendiente. No confirma el uso exitoso de una habilidad o hechizo en el servidor.

<a name="uo-iswaittargetactive-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-iswaittargetactive-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.IsWaitTargetActive();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-iswaittargetactive-1-preparación-del-cheque---guión-directo"></a>
#### 1. Preparación del cheque - guión directo

**Parámetros y flujo de ejecución:**

- Después de WaitTargetSelf y antes de que se espere el destino del servidor 1.
- CancelWaitTarget borra la cola; la siguiente prueba da 0.

```csharp
UO.WaitTargetSelf();
UO.Print(Convert.ToString(UO.IsWaitTargetActive()));
UO.CancelWaitTarget();
```

<a name="uo-iswaittargetactive-2-esperar-de-forma-limitada-a-que-se-gaste-la-respuesta-función-de-script"></a>
#### 2. Esperar de forma limitada a que se gaste la respuesta: función de script

**Parámetros y flujo de ejecución:**

- El cheque no tiene parámetros. UO.Wait=50 ms, expectativas máximas de 20.
- Si la respuesta permanece, se cancela. Agregue una verificación del resultado de la acción del servidor por separado.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var attempts = 0;
    while (Truth(UO.IsWaitTargetActive()) && Truth(attempts < 20))
    {
        await Delay(50);
        attempts = attempts + 1;
    }

    if (Truth(UO.IsWaitTargetActive()))
    {
        UO.CancelWaitTarget();
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-iswaittargetactive-3-mostrar-diferencia-entre-cola-y-vista---clase-de-script"></a>
#### 3. Mostrar diferencia entre cola y vista - clase de script

**Parámetros y flujo de ejecución:**

- La primera línea muestra las respuestas diferidas, la segunda, el estado de la vista.
- Son posibles una cola sin cursor y un cursor sin cola; Estos valores no son intercambiables.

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
        UO.Print("Queued: " + Convert.ToString(UO.IsWaitTargetActive()));
        UO.Print("Cursor: " + Convert.ToString(UO.TargetPresent()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-iswaittargetactive-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-iswaittargetactive-uoiswaittargetactive--uoiswaittargetactive"></a>
#### `UO.IsWaitTargetActive()` — `UO.IsWaitTargetActive()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-7#helper-78ff6b4281589647).
- [`InjectionScript.Runtime.InjectionApiUO.Waiting`](ES-Runtime-Helpers-E#helper-e1bada92fcb5c152): `Waiting()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "iswaittargetactive": return new InjectionValue(Waiting());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-lasttarget"></a>
## UO.LastTarget

[Українська](UO-Topic-targeting#uo-lasttarget) · [Русский](RU-UO-Topic-targeting#uo-lasttarget) · [English](EN-UO-Topic-targeting#uo-lasttarget) · [Deutsch](DE-UO-Topic-targeting#uo-lasttarget) · [Français](FR-UO-Topic-targeting#uo-lasttarget) · [Italiano](IT-UO-Topic-targeting#uo-lasttarget) · [Español](ES-UO-Topic-targeting#uo-lasttarget) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-lasttarget) · [日本語](JA-UO-Topic-targeting#uo-lasttarget) · [한국어](KO-UO-Topic-targeting#uo-lasttarget)

<a name="uo-lasttarget-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.LastTarget();
```

Lee serial del último objeto de destino guardado.

<a name="uo-lasttarget-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-lasttarget-valor-devuelto"></a>
### Valor devuelto

int - serial/ID, no type y no bool. 0 significa la ausencia de un objetivo-objeto; terrestre y estático también tienen serial 0, aunque se pueden almacenar coordenadas. Se conservan todos los bits 32. Para verificar si hay un ID distinto de cero, use != 0, no > 0, o == true.

<a name="uo-lasttarget-comportamiento"></a>
### Comportamiento

- Sin parámetros. No enciende la mira, no selecciona un nuevo objetivo, no ataca ni envía paquetes. LastTarget es diferente de LastAttack y LastStatus. La elección normal self no reemplaza el último objetivo; un ClientMarkChar explícito puede cambiarlo.
- En SetEntity se conserva la Entidad.X/Y conocida; para un artículo en un contenedor, estas podrían ser las coordenadas del contenido. SetLand/SetStatic guarda el mundo X/Y del punto seleccionado. El movimiento/eliminación posterior del objeto no cambia las coordenadas guardadas. Para la posición actual utilice GetX/GetY(serial).
- Clear y World.Clear grabación clara, incluso cuando se guardan los guiones. La incógnita serial en un escenario explícito no hereda las anteriores X/Y: se convierten en 0. Esto no garantiza que el destino exista en el servidor.
- Leer serial y X/Y mediante comandos separados no es atómico. Para el objeto de destino, LastTile almacena la red X/Y=65535; esta no es una posición de objeto guardada. Para tierra/estática LastTile(1)/(2) lea seleccionado X/Y. lasttarget sin paréntesis es un valor activo incorporado a menos que lo anule una variable.
- Llamadas World.Clear ClearWorldState: restablece la devolución de llamada activa, el objetivo guardado y el paquete de reproducción. Un reinicio normal guarda el historial. El TargetLast interno envía el paquete almacenado solo al destino del servidor activo; sin historial o para una devolución de llamada local, no envía nada y guarda el objetivo. Una devolución de llamada de un cliente activo recibe null una vez como cancelación: ClientTargetResponsePresent se convierte en 1 si la respuesta está vacía. Una selección completa no se notifica nuevamente.

<a name="uo-lasttarget-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-lasttarget-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.LastTarget();
UO.Print("LastTarget: " + Convert.ToString(result));
```

<a name="uo-lasttarget-1-leer-valor-almacenado---script-directo"></a>
#### 1. Leer valor almacenado - script directo

**Parámetros y flujo de ejecución:**

- el valor es el único resultado del comando; HEX muestra ID, Convertir.ToString es la coordenada. La llamada no selecciona nada.

```csharp
var value = UO.LastTarget();
UO.Print("Saved value: " + Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-lasttarget-2-comparar-la-posición-guardada-y-la-actual-función-de-script"></a>
#### 2. Comparar la posición guardada y la actual: función de script

**Parámetros y flujo de ejecución:**

- id - guardado serial. Exists comprueba la presencia de un objeto antes de GetX/GetY. Las coordenadas guardadas y las actuales pueden diferir. Con serial=0 el ejemplo imprime el punto seleccionado, pero 0 en sí no prueba que el punto fue seleccionado.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.LastTarget();
    var x = UO.LastTargetX();
    var y = UO.LastTargetY();
    UO.Print("Saved XY: " + Convert.ToString(x) + "," + Convert.ToString(y));
    if (Truth(id != 0) && Truth(UO.Exists(id)))
    {
        UO.Print("Live XY: " + Convert.ToString(UO.GetX(id)) + "," + Convert.ToString(UO.GetY(id)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-lasttarget-3-ayudante-completo-readtargetvalue---clase-de-script"></a>
#### 3. Ayudante completo ReadTargetValue - Clase de script

**Parámetros y flujo de ejecución:**

- mínimo/máximo especifica el rango aceptable del resultado del asistente, no los parámetros API. El asistente está completamente definido; -1 es su propia señal de estar fuera de rango. Para ID, el cheque almacena cualquier serial distinto de cero, incluido el bit más significativo, en lugar del rango.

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
        var value = ReadTargetValue();
        UO.Print("Checked value: " + Convert.ToString(value));
        return null;
    }

    dynamic ReadTargetValue()
    {
        var value = UO.LastTarget();
        if (Truth(value == 0))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-lasttarget-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-lasttarget-uolasttarget--uolasttarget"></a>
#### `UO.LastTarget()` — `UO.LastTarget()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-9#helper-943919f6cf2f615d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](ES-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "lasttarget": return new InjectionValue(bridge.LastTarget);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-lasttargetx"></a>
## UO.LastTargetX

[Українська](UO-Topic-targeting#uo-lasttargetx) · [Русский](RU-UO-Topic-targeting#uo-lasttargetx) · [English](EN-UO-Topic-targeting#uo-lasttargetx) · [Deutsch](DE-UO-Topic-targeting#uo-lasttargetx) · [Français](FR-UO-Topic-targeting#uo-lasttargetx) · [Italiano](IT-UO-Topic-targeting#uo-lasttargetx) · [Español](ES-UO-Topic-targeting#uo-lasttargetx) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-lasttargetx) · [日本語](JA-UO-Topic-targeting#uo-lasttargetx) · [한국어](KO-UO-Topic-targeting#uo-lasttargetx)

<a name="uo-lasttargetx-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.LastTargetX();
```

Lee la coordenada X guardada cuando se seleccionó el último objetivo.

<a name="uo-lasttargetx-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-lasttargetx-valor-devuelto"></a>
### Valor devuelto

int es la coordenada guardada de X, no un píxel de la pantalla. Antes/después de Borrar o para un objeto desconocido - 0; la coordenada real 0 también es aceptable. No es bool. Para tierra/estático también funciona con LastTarget()=0.

<a name="uo-lasttargetx-comportamiento"></a>
### Comportamiento

- Sin parámetros. No enciende la mira, no selecciona un nuevo objetivo, no ataca ni envía paquetes. LastTarget es diferente de LastAttack y LastStatus. La elección normal self no reemplaza el último objetivo; un ClientMarkChar explícito puede cambiarlo.
- En SetEntity se conserva la Entidad.X/Y conocida; para un artículo en un contenedor, estas podrían ser las coordenadas del contenido. SetLand/SetStatic guarda el mundo X/Y del punto seleccionado. El movimiento/eliminación posterior del objeto no cambia las coordenadas guardadas. Para la posición actual utilice GetX/GetY(serial).
- Clear y World.Clear grabación clara, incluso cuando se guardan los guiones. La incógnita serial en un escenario explícito no hereda las anteriores X/Y: se convierten en 0. Esto no garantiza que el destino exista en el servidor.
- Leer serial y X/Y mediante comandos separados no es atómico. Para el objeto de destino, LastTile almacena la red X/Y=65535; esta no es una posición de objeto guardada. Para tierra/estática LastTile(1)/(2) lea seleccionado X/Y. lasttarget sin paréntesis es un valor activo incorporado a menos que lo anule una variable.
- Llamadas World.Clear ClearWorldState: restablece la devolución de llamada activa, el objetivo guardado y el paquete de reproducción. Un reinicio normal guarda el historial. El TargetLast interno envía el paquete almacenado solo al destino del servidor activo; sin historial o para una devolución de llamada local, no envía nada y guarda el objetivo. Una devolución de llamada de un cliente activo recibe null una vez como cancelación: ClientTargetResponsePresent se convierte en 1 si la respuesta está vacía. Una selección completa no se notifica nuevamente.

<a name="uo-lasttargetx-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-lasttargetx-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.LastTargetX();
UO.Print("LastTargetX: " + Convert.ToString(result));
```

<a name="uo-lasttargetx-1-leer-valor-almacenado---script-directo"></a>
#### 1. Leer valor almacenado - script directo

**Parámetros y flujo de ejecución:**

- el valor es el único resultado del comando; HEX muestra ID, Convertir.ToString es la coordenada. La llamada no selecciona nada.

```csharp
var value = UO.LastTargetX();
UO.Print("Saved value: " + Convert.ToString(value));
```

<a name="uo-lasttargetx-2-comparar-la-posición-guardada-y-la-actual-función-de-script"></a>
#### 2. Comparar la posición guardada y la actual: función de script

**Parámetros y flujo de ejecución:**

- id - guardado serial. Exists comprueba la presencia de un objeto antes de GetX/GetY. Las coordenadas guardadas y las actuales pueden diferir. Con serial=0 el ejemplo imprime el punto seleccionado, pero 0 en sí no prueba que el punto fue seleccionado.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.LastTarget();
    var x = UO.LastTargetX();
    var y = UO.LastTargetY();
    UO.Print("Saved XY: " + Convert.ToString(x) + "," + Convert.ToString(y));
    if (Truth(id != 0) && Truth(UO.Exists(id)))
    {
        UO.Print("Live XY: " + Convert.ToString(UO.GetX(id)) + "," + Convert.ToString(UO.GetY(id)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-lasttargetx-3-ayudante-completo-readtargetvalue---clase-de-script"></a>
#### 3. Ayudante completo ReadTargetValue - Clase de script

**Parámetros y flujo de ejecución:**

- mínimo/máximo especifica el rango aceptable del resultado del asistente, no los parámetros API. El asistente está completamente definido; -1 es su propia señal de estar fuera de rango. Para ID, el cheque almacena cualquier serial distinto de cero, incluido el bit más significativo, en lugar del rango.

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
        var value = ReadTargetValue(0, 65535);
        UO.Print("Checked value: " + Convert.ToString(value));
        return null;
    }

    dynamic ReadTargetValue(dynamic minimum, dynamic maximum)
    {
        var value = UO.LastTargetX();
        if (Truth(value < minimum) || Truth(value > maximum))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-lasttargetx-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-lasttargetx-uolasttargetx--uolasttargetx"></a>
#### `UO.LastTargetX()` — `UO.LastTargetX()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.LastTargetX`](ES-Runtime-Helpers-A#helper-a7aa0244cda16d72).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](ES-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](ES-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int LastTargetX() => bridge is ITargetSnapshotBridge snapshot ? snapshot.LastTargetX : bridge.GetX(bridge.LastTarget);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-lasttargety"></a>
## UO.LastTargetY

[Українська](UO-Topic-targeting#uo-lasttargety) · [Русский](RU-UO-Topic-targeting#uo-lasttargety) · [English](EN-UO-Topic-targeting#uo-lasttargety) · [Deutsch](DE-UO-Topic-targeting#uo-lasttargety) · [Français](FR-UO-Topic-targeting#uo-lasttargety) · [Italiano](IT-UO-Topic-targeting#uo-lasttargety) · [Español](ES-UO-Topic-targeting#uo-lasttargety) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-lasttargety) · [日本語](JA-UO-Topic-targeting#uo-lasttargety) · [한국어](KO-UO-Topic-targeting#uo-lasttargety)

<a name="uo-lasttargety-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.LastTargetY();
```

Lee la coordenada Y guardada cuando se seleccionó el último objetivo.

<a name="uo-lasttargety-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-lasttargety-valor-devuelto"></a>
### Valor devuelto

int es la coordenada guardada de Y, no un píxel de la pantalla. Antes/después de Borrar o para un objeto desconocido - 0; la coordenada real 0 también es aceptable. No es bool. Para tierra/estático también funciona con LastTarget()=0.

<a name="uo-lasttargety-comportamiento"></a>
### Comportamiento

- Sin parámetros. No enciende la mira, no selecciona un nuevo objetivo, no ataca ni envía paquetes. LastTarget es diferente de LastAttack y LastStatus. La elección normal self no reemplaza el último objetivo; un ClientMarkChar explícito puede cambiarlo.
- En SetEntity se conserva la Entidad.X/Y conocida; para un artículo en un contenedor, estas podrían ser las coordenadas del contenido. SetLand/SetStatic guarda el mundo X/Y del punto seleccionado. El movimiento/eliminación posterior del objeto no cambia las coordenadas guardadas. Para la posición actual utilice GetX/GetY(serial).
- Clear y World.Clear grabación clara, incluso cuando se guardan los guiones. La incógnita serial en un escenario explícito no hereda las anteriores X/Y: se convierten en 0. Esto no garantiza que el destino exista en el servidor.
- Leer serial y X/Y mediante comandos separados no es atómico. Para el objeto de destino, LastTile almacena la red X/Y=65535; esta no es una posición de objeto guardada. Para tierra/estática LastTile(1)/(2) lea seleccionado X/Y. lasttarget sin paréntesis es un valor activo incorporado a menos que lo anule una variable.
- Llamadas World.Clear ClearWorldState: restablece la devolución de llamada activa, el objetivo guardado y el paquete de reproducción. Un reinicio normal guarda el historial. El TargetLast interno envía el paquete almacenado solo al destino del servidor activo; sin historial o para una devolución de llamada local, no envía nada y guarda el objetivo. Una devolución de llamada de un cliente activo recibe null una vez como cancelación: ClientTargetResponsePresent se convierte en 1 si la respuesta está vacía. Una selección completa no se notifica nuevamente.

<a name="uo-lasttargety-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-lasttargety-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.LastTargetY();
UO.Print("LastTargetY: " + Convert.ToString(result));
```

<a name="uo-lasttargety-1-leer-valor-almacenado---script-directo"></a>
#### 1. Leer valor almacenado - script directo

**Parámetros y flujo de ejecución:**

- el valor es el único resultado del comando; HEX muestra ID, Convertir.ToString es la coordenada. La llamada no selecciona nada.

```csharp
var value = UO.LastTargetY();
UO.Print("Saved value: " + Convert.ToString(value));
```

<a name="uo-lasttargety-2-comparar-la-posición-guardada-y-la-actual-función-de-script"></a>
#### 2. Comparar la posición guardada y la actual: función de script

**Parámetros y flujo de ejecución:**

- id - guardado serial. Exists comprueba la presencia de un objeto antes de GetX/GetY. Las coordenadas guardadas y las actuales pueden diferir. Con serial=0 el ejemplo imprime el punto seleccionado, pero 0 en sí no prueba que el punto fue seleccionado.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.LastTarget();
    var x = UO.LastTargetX();
    var y = UO.LastTargetY();
    UO.Print("Saved XY: " + Convert.ToString(x) + "," + Convert.ToString(y));
    if (Truth(id != 0) && Truth(UO.Exists(id)))
    {
        UO.Print("Live XY: " + Convert.ToString(UO.GetX(id)) + "," + Convert.ToString(UO.GetY(id)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-lasttargety-3-ayudante-completo-readtargetvalue---clase-de-script"></a>
#### 3. Ayudante completo ReadTargetValue - Clase de script

**Parámetros y flujo de ejecución:**

- mínimo/máximo especifica el rango aceptable del resultado del asistente, no los parámetros API. El asistente está completamente definido; -1 es su propia señal de estar fuera de rango. Para ID, el cheque almacena cualquier serial distinto de cero, incluido el bit más significativo, en lugar del rango.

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
        var value = ReadTargetValue(0, 65535);
        UO.Print("Checked value: " + Convert.ToString(value));
        return null;
    }

    dynamic ReadTargetValue(dynamic minimum, dynamic maximum)
    {
        var value = UO.LastTargetY();
        if (Truth(value < minimum) || Truth(value > maximum))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-lasttargety-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-lasttargety-uolasttargety--uolasttargety"></a>
#### `UO.LastTargetY()` — `UO.LastTargetY()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.LastTargetY`](ES-Runtime-Helpers-1#helper-15518b60f8a79430).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](ES-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](ES-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int LastTargetY() => bridge is ITargetSnapshotBridge snapshot ? snapshot.LastTargetY : bridge.GetY(bridge.LastTarget);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-lasttile"></a>
## UO.LastTile

[Українська](UO-Topic-targeting#uo-lasttile) · [Русский](RU-UO-Topic-targeting#uo-lasttile) · [English](EN-UO-Topic-targeting#uo-lasttile) · [Deutsch](DE-UO-Topic-targeting#uo-lasttile) · [Français](FR-UO-Topic-targeting#uo-lasttile) · [Italiano](IT-UO-Topic-targeting#uo-lasttile) · [Español](ES-UO-Topic-targeting#uo-lasttile) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-lasttile) · [日本語](JA-UO-Topic-targeting#uo-lasttile) · [한국어](KO-UO-Topic-targeting#uo-lasttile)

<a name="uo-lasttile-firmas-de-c"></a>
### Firmas de C#

```csharp
string UO.LastTile();
int UO.LastTile(object? index);
```

Lee el último destino de mosaico guardado.

<a name="uo-lasttile-parámetros"></a>
### Parámetros

- `index` - Opcional int 0..3: 0=graphic, 1=X, 2=Y, 3=Z. Fuera de rango - 0. Sin índice, se devuelve la fila de todo el registro.

<a name="uo-lasttile-valor-devuelto"></a>
### Valor devuelto

Sin argumentos string "graphic X Y Z" con campos decimales; con índice - int de un campo. La entrada faltante/corta se rellena con ceros.

<a name="uo-lasttile-comportamiento"></a>
### Comportamiento

- NormalizeLastTile completa los campos que faltan hasta cuatro. La línea no contiene map/hue/serial. El valor 0 puede significar una graphic/coordenada real o ningún campo.
- El comando solo lee el destino del mosaico guardado; no crea un objetivo y no selecciona una nueva celda. WaitTargetTile("lasttile") utiliza una verificación de presencia de registros separada.

<a name="uo-lasttile-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-lasttile-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.LastTile();
UO.Print("LastTile: " + Convert.ToString(result));
```

<a name="uo-lasttile-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Lee el último destino de mosaico guardado.

```csharp
UO.Print(UO.LastTile());
```

<a name="uo-lasttile-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- NormalizeLastTile completa los campos que faltan hasta cuatro. La línea no contiene map/hue/serial. El valor 0 puede significar una graphic/coordenada real o ningún campo.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.LastTile(1));
    UO.Print(UO.LastTile(2));
    UO.Print(UO.LastTile(3));
    return null;
}
```

<a name="uo-lasttile-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- El comando solo lee el destino del mosaico guardado; no crea un objetivo y no selecciona una nueva celda. WaitTargetTile("lasttile") utiliza una verificación de presencia de registros separada.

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
        var graphic = UO.LastTile(0);
        var x = UO.LastTile(1);
        var y = UO.LastTile(2);
        var z = UO.LastTile(3);
        UO.Print(Convert.ToString(graphic) + " " + Convert.ToString(x) + " " + Convert.ToString(y) + " " + Convert.ToString(z));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-lasttile-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-lasttile-uolasttile--uolasttile"></a>
#### `UO.LastTile()` — `UO.LastTile()`

**Parámetros:** Sin parámetros.

**Resultado:** `string` / `String`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.LastTile`](ES-Runtime-Helpers-E#helper-ef038c5ed03de882).
- [`InjectionScript.Runtime.InjectionApiUO.NormalizeLastTile`](ES-Runtime-Helpers-9#helper-9d362ea67928a55f): `NormalizeLastTile(bridge.LastTile())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTile`](ES-Runtime-Helpers-6#helper-6b1024548571bd2e): `bridge.LastTile()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public string LastTile()

        {

            int[] tileInfo = NormalizeLastTile(bridge.LastTile());



            return $"{tileInfo[0]} {tileInfo[1]} {tileInfo[2]} {tileInfo[3]}";

        }
```

<a name="uo-lasttile-uolasttileindex--uolasttileany"></a>
#### `UO.LastTile(index)` — `UO.LastTile(Any)`

**Parámetros:** `index` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.LastTile`](ES-Runtime-Helpers-A#helper-a1e741a1e7ef9294).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.NormalizeLastTile`](ES-Runtime-Helpers-9#helper-9d362ea67928a55f): `NormalizeLastTile(bridge?.LastTile())`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int LastTile(InjectionValue index)

        {

            var i = NumberConversions.ToInt(index);

            if (i < 0 || i > 3)

                return 0;



            return NormalizeLastTile(bridge?.LastTile())[i];



        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-target"></a>
## UO.Target

[Українська](UO-Topic-targeting#uo-target) · [Русский](RU-UO-Topic-targeting#uo-target) · [English](EN-UO-Topic-targeting#uo-target) · [Deutsch](DE-UO-Topic-targeting#uo-target) · [Français](FR-UO-Topic-targeting#uo-target) · [Italiano](IT-UO-Topic-targeting#uo-target) · [Español](ES-UO-Topic-targeting#uo-target) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-target) · [日本語](JA-UO-Topic-targeting#uo-target) · [한국어](KO-UO-Topic-targeting#uo-target)

<a name="uo-target-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.Target();
void UO.Target(object? @object);
void UO.Target(object? targetKey, object? target);
void UO.Target(object? targetKey, object? target, object? targetType, object? @type, object? x, object? y, object? z);
```

Cancela/establece el objetivo esperado o envía un paquete de destino explícito.

<a name="uo-target-parámetros"></a>
### Parámetros

- `object`: un argumento: serial/alias se coloca a través de WaitTargetObject. Sin argumentos - CancelTarget.
- `targetKey`: en las formas 2/7 de los argumentos int de la consulta de destino ID, generalmente UO.TargetID(). Se pasa directamente al paquete y no es una pulsación de tecla.
- `target` — Formulario 2: serial/alias o "lasttile". Forma 7: objeto serial; "ground" deja serial=0.
- `targetType` - 7 solo formulario: destino de tipo de protocolo, generalmente objeto 0, mosaico 1. Reducible a byte.
- `type` - 7 solo forma: graphic y coordenadas mundiales para mosaico/objeto desconocido; graphic/X/Y se reducen a ushort, Z a sbyte. Para un puente de entidad conocido, reemplácelos con los campos de entidad reales.
- `x` - 7 solo forma: graphic y coordenadas mundiales para mosaico/objeto desconocido; graphic/X/Y se reducen a ushort, Z a sbyte. Para un puente de entidad conocido, reemplácelos con los campos de entidad reales.
- `y` - 7 solo forma: graphic y coordenadas mundiales para mosaico/objeto desconocido; graphic/X/Y se reducen a ushort, Z a sbyte. Para un puente de entidad conocido, reemplácelos con los campos de entidad reales.
- `z` - 7 solo forma: graphic y coordenadas mundiales para mosaico/objeto desconocido; graphic/X/Y se reducen a ushort, Z a sbyte. Para un puente de entidad conocido, reemplácelos con los campos de entidad reales.

<a name="uo-target-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="uo-target-comportamiento"></a>
### Comportamiento

- Los formularios sin ningún argumento van junto con ExecuteLegacyManualAlias y controlan la cola. Los formularios 2/7 llaman a Target directamente y envían Send_TargetObject, no la cola del siguiente objetivo.
- En la forma 2, "lasttile" toma el graphic/X/Y/Z del mosaico de destino almacenado; su ausencia muestra un mensaje. Un alias de objeto desconocido también muestra un mensaje. El formulario 7 con targetType=0 intenta resolver serial; otros tipos dejan serial=0.
- Bridge.Target no comprueba el cursor activo/coincidencia targetKey; pase el ID actual. No utilice la llave antigua de la solicitud anterior. La llamada no espera a ser aceptada por el servidor.
- Las formas explícitas de los argumentos 2/7 envían el paquete directamente: el serial negativo se convierte en 0, targetKey se convierte en uint; esta rama no borra el cursor/cola local ni actualiza TicksTarget. TargetToObject/TargetToTile utilizan una ruta diferente para la vista activa del cliente.

<a name="uo-target-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-target-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.Target");
UO.Target();
```

<a name="uo-target-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Cancela/establece el objetivo esperado o envía un paquete de destino explícito.

```csharp
UO.Target("self");
UO.Print(UO.Waiting());
UO.Target();
```

<a name="uo-target-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Los formularios sin ningún argumento van junto con ExecuteLegacyManualAlias y controlan la cola. Los formularios 2/7 llaman a Target directamente y envían Send_TargetObject, no la cola del siguiente objetivo.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.TargetPresent()))
    {
        UO.Target(UO.TargetID(), "self");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-target-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Bridge.Target no comprueba el cursor activo/coincidencia targetKey; pase el ID actual. No utilice la llave antigua de la solicitud anterior. La llamada no espera a ser aceptada por el servidor.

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
        if (Truth(UO.TargetPresent()))
        {
            UO.Target(UO.TargetID(), "ground", 1, 0, UO.GetX(), UO.GetY(), UO.GetZ());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-target-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-target-uotarget--uotarget"></a>
#### `UO.Target()` — `UO.Target()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-4#helper-42d2b3d13c72f52c).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](ES-Runtime-Helpers-2#helper-2ffb92e92dd69aeb): `WaitTargetObject(arguments[0].ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ES-Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[0].ToString()`.
- [`InjectionScript.Runtime.InjectionApiUO.CancelTarget`](ES-Runtime-Helpers-1#helper-114c01138961e82b): `CancelTarget()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "target":

                    if (arguments.Length > 0) WaitTargetObject(arguments[0].ToString());

                    else CancelTarget();

                    break;
```

<a name="uo-target-uotargetobject--uotargetany"></a>
#### `UO.Target(object)` — `UO.Target(Any)`

**Parámetros:** `object` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-4#helper-42d2b3d13c72f52c).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](ES-Runtime-Helpers-2#helper-2ffb92e92dd69aeb): `WaitTargetObject(arguments[0].ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ES-Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[0].ToString()`.
- [`InjectionScript.Runtime.InjectionApiUO.CancelTarget`](ES-Runtime-Helpers-1#helper-114c01138961e82b): `CancelTarget()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "target":

                    if (arguments.Length > 0) WaitTargetObject(arguments[0].ToString());

                    else CancelTarget();

                    break;
```

<a name="uo-target-uotargettargetkey-target--uotargetanyany"></a>
#### `UO.Target(targetKey, target)` — `UO.Target(Any,Any)`

**Parámetros:** `targetKey` (Any), `target` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Target`](ES-Runtime-Helpers-B#helper-b83d8e306a5bf074).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(targetKey)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTile`](ES-Runtime-Helpers-6#helper-6b1024548571bd2e): `bridge.LastTile()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Target`](ES-Runtime-Helpers-A#helper-a8684079cf6de9b7): `bridge.Target(key, 0, 1, tile[0], tile[1], tile[2], tile[3])`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ES-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("UO.Target: lasttile is unavailable")`.
- [`InjectionScript.Runtime.InjectionApiUO.TryGetObject`](ES-Runtime-Helpers-F#helper-f5c47458d1e7c6ae): `TryGetObject(target, out int serial)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void Target(InjectionValue targetKey, InjectionValue target)

        {

            int key = NumberConversions.ToInt(targetKey);

            string selector = target.Kind == InjectionValueKind.String ? target.String : string.Empty;



            if (selector.Equals("lasttile", StringComparison.OrdinalIgnoreCase))

            {

                int[] tile = bridge.LastTile() ?? Array.Empty<int>();

                if (tile.Length >= 4)

                    bridge.Target(key, 0, 1, tile[0], tile[1], tile[2], tile[3]);

                else

                    SystemMessage("UO.Target: lasttile is unavailable");

                return;

            }



            if (TryGetObject(target, out int serial))

                bridge.Target(key, serial, 0, 0, 0, 0, 0);

            else

                SystemMessage($"UO.Target: invalid target '{selector}'");

        }
```

<a name="uo-target-uotargettargetkey-target-targettype-type-x-y-z--uotargetanyanyanyanyanyanyany"></a>
#### `UO.Target(targetKey, target, targetType, type, x, y, z)` — `UO.Target(Any,Any,Any,Any,Any,Any,Any)`

**Parámetros:** `targetKey` (Any), `target` (Any), `targetType` (Any), `type` (Any), `x` (Any), `y` (Any), `z` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Target`](ES-Runtime-Helpers-0#helper-0b33b8a261f4e332).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(targetType)`.
- [`InjectionScript.Runtime.InjectionApiUO.TryGetObject`](ES-Runtime-Helpers-F#helper-f5c47458d1e7c6ae): `TryGetObject(target, out serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Target`](ES-Runtime-Helpers-A#helper-a8684079cf6de9b7): `bridge.Target ( NumberConversions.ToInt(targetKey), serial, targetTypeValue, ResolveType(type), NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(z) )`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](ES-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void Target

        (

            InjectionValue targetKey,

            InjectionValue target,

            InjectionValue targetType,

            InjectionValue type,

            InjectionValue x,

            InjectionValue y,

            InjectionValue z

        )

        {

            int targetTypeValue = NumberConversions.ToInt(targetType);

            string selector = target.Kind == InjectionValueKind.String ? target.String : string.Empty;

            int serial = 0;



            if (targetTypeValue == 0 && !selector.Equals("ground", StringComparison.OrdinalIgnoreCase))

                TryGetObject(target, out serial);



            bridge.Target

            (

                NumberConversions.ToInt(targetKey),

                serial,

                targetTypeValue,

                ResolveType(type),

                NumberConversions.ToInt(x),

                NumberConversions.ToInt(y),

                NumberConversions.ToInt(z)

            );

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-targetbyresource"></a>
## UO.TargetByResource

[Українська](UO-Topic-targeting#uo-targetbyresource) · [Русский](RU-UO-Topic-targeting#uo-targetbyresource) · [English](EN-UO-Topic-targeting#uo-targetbyresource) · [Deutsch](DE-UO-Topic-targeting#uo-targetbyresource) · [Français](FR-UO-Topic-targeting#uo-targetbyresource) · [Italiano](IT-UO-Topic-targeting#uo-targetbyresource) · [Español](ES-UO-Topic-targeting#uo-targetbyresource) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-targetbyresource) · [日本語](JA-UO-Topic-targeting#uo-targetbyresource) · [한국어](KO-UO-Topic-targeting#uo-targetbyresource)

<a name="uo-targetbyresource-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.TargetByResource(object? objID, object? resource);
```

Busca un elemento en graphic, prepara un objetivo determinado y utiliza el elemento encontrado.

<a name="uo-targetbyresource-parámetros"></a>
### Parámetros

- `objID` — Objeto serial/ID: int, cadena numérica/hexadecimal o alias establecido, por ejemplo "lasttarget". Esto no es graphic/type. Verifique el objeto cargado antes de actuar.
- `resource` — Gráfico/type elemento a buscar, ResolveType permitido; este no es el número de campo de recurso de Pascal API.

<a name="uo-targetbyresource-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="uo-targetbyresource-comportamiento"></a>
### Comportamiento

- En esta implementación, FindType(ResolveType(Recurso), -1, 0, -1, true) busca un elemento. Si se encuentra! = 0, primero puente.WaitTargetObject(ObjID), luego puente.UseObject(encontrado).
- No se encontró nada; no hay nada instalado ni utilizado. El comando no envía un paquete de destino de recursos separado; alcance=0 selecciona elementos con RootContainer=Player.Serial, incluido el contenido/equipo del inventario; recursive=true se pasa al puente, pero esta rama de alcance0 usa RootContainer.

<a name="uo-targetbyresource-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-targetbyresource-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.TargetByResource");
UO.TargetByResource("self", "0x0E21");
```

<a name="uo-targetbyresource-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Busca un elemento en graphic, prepara un objetivo determinado y utiliza el elemento encontrado.

```csharp
UO.TargetByResource("self", "0x0E21");
```

<a name="uo-targetbyresource-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- En esta implementación, FindType(ResolveType(Recurso), -1, 0, -1, true) busca un elemento. Si se encuentra! = 0, primero puente.WaitTargetObject(ObjID), luego puente.UseObject(encontrado).

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        UO.TargetByResource("lasttarget", "0x0E21");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-targetbyresource-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- No se encontró nada; no hay nada instalado ni utilizado. El comando no envía un paquete de destino de recursos separado; alcance=0 selecciona elementos con RootContainer=Player.Serial, incluido el contenido/equipo del inventario; recursive=true se pasa al puente, pero esta rama de alcance0 usa RootContainer.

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
        UO.TargetByResource("self", "0x0E21");
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-targetbyresource-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-targetbyresource-uotargetbyresourceobjid-resource--uotargetbyresourceanyany"></a>
#### `UO.TargetByResource(objID, resource)` — `UO.TargetByResource(Any,Any)`

**Parámetros:** `objID` (Any), `resource` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-B#helper-b581b36419b1652e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](ES-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(ResolveType(arguments[1]), -1, 0, -1, true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](ES-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](ES-Runtime-Helpers-8#helper-8632242dbf20d835): `bridge.WaitTargetObject(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](ES-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(found)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "targetbyresource":

                {

                    int found = bridge.FindType(ResolveType(arguments[1]), -1, 0, -1, true);

                    if (found != 0) { bridge.WaitTargetObject(Arg(0)); bridge.UseObject(found); }

                    return InjectionValue.Unit;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-targetid"></a>
## UO.TargetID

[Українська](UO-Topic-targeting#uo-targetid) · [Русский](RU-UO-Topic-targeting#uo-targetid) · [English](EN-UO-Topic-targeting#uo-targetid) · [Deutsch](DE-UO-Topic-targeting#uo-targetid) · [Français](FR-UO-Topic-targeting#uo-targetid) · [Italiano](IT-UO-Topic-targeting#uo-targetid) · [Español](ES-UO-Topic-targeting#uo-targetid) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-targetid) · [日本語](JA-UO-Topic-targeting#uo-targetid) · [한국어](KO-UO-Topic-targeting#uo-targetid)

<a name="uo-targetid-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.TargetID();
```

Lee el ID del cursor de destino actual.

<a name="uo-targetid-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-targetid-valor-devuelto"></a>
### Valor devuelto

int - 32 bit ID del cursor, no serial del último objeto. Si no hay cursor, se devuelve 0. Si se establece el bit más significativo, int es negativo; Int2Hex guarda sus bits. Real cursorID=0 y el alcance local también pueden dar 0: marque TargetPresent para ver si hay actividad. En este cliente, no se utiliza la sustitución especial no nula para el nulo ID.

<a name="uo-targetid-comportamiento"></a>
### Comportamiento

- LastTarget/GetSerial("lasttarget") se refiere al objeto seleccionado, TargetID se refiere a la solicitud de destino. Estos valores no se pueden reemplazar entre sí.

<a name="uo-targetid-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-targetid-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.TargetID();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-targetid-1-imprimir-id-del-cursor-activo---script-directo"></a>
#### 1. Imprimir ID del cursor activo - script directo

**Parámetros y flujo de ejecución:**

- No hay argumentos.
- Int2Hex le permite ver todos los bits de ID, incluido el bit más significativo.

```csharp
if (Truth(UO.TargetPresent()))
{
    UO.Print(UO.Int2Hex(UO.TargetID()));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-targetid-2-distinguir-entre-dos-tipos-id---función-de-script"></a>
#### 2. Distinguir entre dos tipos ID - función de script

**Parámetros y flujo de ejecución:**

- cursor - ID de la vista, object - serial del objeto.
- En TargetToObject, se pasa object, no el cursor.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var cursor = UO.TargetID();
    var targetSerial = UO.GetSerial("lasttarget");
    UO.Print("Cursor: " + UO.Int2Hex(cursor));
    UO.Print("Object: " + targetSerial);
    return null;
}
```

<a name="uo-targetid-3-verificar-después-de-esperar-clase-de-secuencia-de-comandos"></a>
#### 3. Verificar después de esperar: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- 1000: tiempo de espera en milisegundos.
- El signo de ocurrencia es el resultado WaitForTarget; Para ello no se comprueba el signo del cursor.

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
        if (Truth(UO.WaitForTarget(1000)))
        {
            var cursor = UO.TargetID();
            UO.Print("Request: " + UO.Int2Hex(cursor));
        }
        else
        {
            UO.Print("No cursor arrived");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-targetid-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-targetid-uotargetid--uotargetid"></a>
#### `UO.TargetID()` — `UO.TargetID()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-6#helper-6111d2cfd43a168b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTargetCursorId`](ES-Runtime-Helpers-C#helper-c3c0278903ac764d): `bridge.GetTargetCursorId()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "targetid": return new InjectionValue(bridge.GetTargetCursorId());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-targetpresent"></a>
## UO.TargetPresent

[Українська](UO-Topic-targeting#uo-targetpresent) · [Русский](RU-UO-Topic-targeting#uo-targetpresent) · [English](EN-UO-Topic-targeting#uo-targetpresent) · [Deutsch](DE-UO-Topic-targeting#uo-targetpresent) · [Français](FR-UO-Topic-targeting#uo-targetpresent) · [Italiano](IT-UO-Topic-targeting#uo-targetpresent) · [Español](ES-UO-Topic-targeting#uo-targetpresent) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-targetpresent) · [日本語](JA-UO-Topic-targeting#uo-targetpresent) · [한국어](KO-UO-Topic-targeting#uo-targetpresent)

<a name="uo-targetpresent-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.TargetPresent();
```

Comprueba si hay un cursor de selección de destino activo en el cliente.

<a name="uo-targetpresent-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-targetpresent-valor-devuelto"></a>
### Valor devuelto

int 1 - TargetManager.IsTargeting establecido; 0: sin cursor activo. También se tiene en cuenta el destino de devolución de llamada local. Esto no es serial ni el estado de la cola WaitTarget.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

<a name="uo-targetpresent-comportamiento"></a>
### Comportamiento

- Lee el estado una vez; no espera a que aparezca el cursor.
- Para esperar una mira del servidor después de una acción del juego, use WaitForTarget. Para el resultado del local ClientRequest* - WaitForClientTargetResponse.

<a name="uo-targetpresent-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-targetpresent-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.TargetPresent();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-targetpresent-1-mostrar-estado---guión-directo"></a>
#### 1. Mostrar estado - guión directo

**Parámetros y flujo de ejecución:**

- No hay argumentos.
- Se muestra 1 o 0.

```csharp
UO.Print(Convert.ToString(UO.TargetPresent()));
```

<a name="uo-targetpresent-2-cancelar-cursor-abierto---función-de-script"></a>
#### 2. Cancelar cursor abierto - función de script

**Parámetros y flujo de ejecución:**

- La condición es verificada por el cursor activo.
- CancelTarget en este cliente también borra las respuestas preparadas.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.TargetPresent()))
    {
        UO.CancelTarget();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-targetpresent-3-después-de-solicitar-una-acción-de-juego---clase-de-escenario"></a>
#### 3. Después de solicitar una acción de juego - clase de escenario

**Parámetros y flujo de ejecución:**

- UseSkill solicita la habilidad, WaitForTarget espera hasta que 3000 ms.
- TargetToObject responde sólo al objetivo del servidor activo; Si hay un tiempo de espera, la rama no se ejecuta.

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
        UO.UseSkill("Anatomy");
        if (Truth(UO.WaitForTarget(3000)))
        {
            if (Truth(UO.TargetPresent()))
            {
                UO.TargetToObject("self");
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-targetpresent-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-targetpresent-uotargetpresent--uotargetpresent"></a>
#### `UO.TargetPresent()` — `UO.TargetPresent()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-0#helper-08fc82ffa4885afa).
- [`InjectionScript.Runtime.InjectionApiUO.IsTargeting`](ES-Runtime-Helpers-9#helper-9b373f1db195c12b): `IsTargeting()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "targetpresent": return new InjectionValue(IsTargeting());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-targettoobject"></a>
## UO.TargetToObject

[Українська](UO-Topic-targeting#uo-targettoobject) · [Русский](RU-UO-Topic-targeting#uo-targettoobject) · [English](EN-UO-Topic-targeting#uo-targettoobject) · [Deutsch](DE-UO-Topic-targeting#uo-targettoobject) · [Français](FR-UO-Topic-targeting#uo-targettoobject) · [Italiano](IT-UO-Topic-targeting#uo-targettoobject) · [Español](ES-UO-Topic-targeting#uo-targettoobject) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-targettoobject) · [日本語](JA-UO-Topic-targeting#uo-targettoobject) · [한국어](KO-UO-Topic-targeting#uo-targettoobject)

<a name="uo-targettoobject-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.TargetToObject(object? objID);
```

Responde inmediatamente a un objeto serial de destino del servidor ya activo.

<a name="uo-targettoobject-parámetros"></a>
### Parámetros

- `objID` — Serie/ID de un elemento o carácter, número o cadena hexadecimal/decimal, self/backpack/lasttarget/lastobject o nombre guardado AddObject. Esto no es type. Antes de actuar sobre un objeto con nombre, marque Exists; un alias no resuelto da serial 0.

<a name="uo-targettoobject-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno. Llame en una línea separada; no lo utilice como true/false, serial o type. ¿Metadatos object? para formularios compatibles no cambia el resultado real void.

<a name="uo-targettoobject-comportamiento"></a>
### Comportamiento

- Sin un cursor de servidor activo, no hace nada y no crea una respuesta diferida. Para la preparación preliminar, utilice WaitTargetObject/WaitTargetTile/WaitTargetXYZ.
- Este comando no procesa el ClientRequest* local y otras vistas de devolución de llamada.
- El servidor determina si el objetivo es válido. Para un serial sin memoria, ID se envía con cero campos de gráficos/coordenadas.

<a name="uo-targettoobject-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-targettoobject-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.TargetToObject");
UO.TargetToObject("self");
```

<a name="uo-targettoobject-1-responder-a-vista-abierta---guión-directo"></a>
#### 1. Responder a vista abierta - guión directo

**Parámetros y flujo de ejecución:**

- Los parámetros definen el personaje en sí.
- No se agrega nada a la cola de alcance futuro.

```csharp
if (Truth(UO.TargetPresent()))
{
    UO.TargetToObject("self");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-targettoobject-2-primero-espere-a-ver-función-de-script"></a>
#### 2. Primero espere a ver: función de script

**Parámetros y flujo de ejecución:**

- 3000 — espera máxima en milisegundos; La acción que solicitó la vista debe realizarse previamente.
- El comando se llama solo después de que aparece la vista; La acción del juego puede entonces terminar en una falla del servidor.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.WaitForTarget(3000)))
    {
        UO.TargetToObject("self");
    }
    else
    {
        UO.Print("Target timeout");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-targettoobject-3-verificar-respuesta-diferida---clase-de-script"></a>
#### 3. Verificar respuesta diferida - clase de script

**Parámetros y flujo de ejecución:**

- CancelTarget cierra la vista anterior y borra la cola.
- A falta de un nuevo alcance, el desafío no genera anticipación. La salida de la cola permanece 0 a menos que otro script la haya cambiado.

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
        UO.CancelTarget();
        UO.TargetToObject("self");
        UO.Print("Queued: " + Convert.ToString(UO.IsWaitTargetActive()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-targettoobject-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-targettoobject-uotargettoobjectobjid--uotargettoobjectany"></a>
#### `UO.TargetToObject(objID)` — `UO.TargetToObject(Any)`

**Parámetros:** `objID` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-A#helper-a5d9c9fbd6ef904b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TargetToObject`](ES-Runtime-Helpers-A#helper-a85a2a8befb4e862): `bridge.TargetToObject(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "targettoobject": bridge.TargetToObject(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-targettotile"></a>
## UO.TargetToTile

[Українська](UO-Topic-targeting#uo-targettotile) · [Русский](RU-UO-Topic-targeting#uo-targettotile) · [English](EN-UO-Topic-targeting#uo-targettotile) · [Deutsch](DE-UO-Topic-targeting#uo-targettotile) · [Français](FR-UO-Topic-targeting#uo-targettotile) · [Italiano](IT-UO-Topic-targeting#uo-targettotile) · [Español](ES-UO-Topic-targeting#uo-targettotile) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-targettotile) · [日本語](JA-UO-Topic-targeting#uo-targettotile) · [한국어](KO-UO-Topic-targeting#uo-targettotile)

<a name="uo-targettotile-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.TargetToTile(object? tile, object? x, object? y, object? z);
```

Responde inmediatamente a un objetivo de servidor ya activo con coordenadas de mosaico.

<a name="uo-targettotile-parámetros"></a>
### Parámetros

- `tile` - Gráfico/mosaico type, 0...65535, no serial. Cero indica un objetivo de coordenadas sin gráficos especificados.
- `x` — Coordenada mundial X en el mapa actual, 0...65535. Este no es un píxel de pantalla ni una coordenada de gump.
- `y` — Coordenada mundial Y en el mapa actual, 0...65535.
- `z` - Altura del punto de juego, para un objetivo de red use -128..127. Esto no es un piso ni una capa de equipo.

<a name="uo-targettotile-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno. Llame en una línea separada; no lo utilice como true/false, serial o type. ¿Metadatos object? para formularios compatibles no cambia el resultado real void.

<a name="uo-targettotile-comportamiento"></a>
### Comportamiento

- Sin un cursor de servidor activo, no hace nada y no crea una respuesta diferida. Para la preparación preliminar, utilice WaitTargetObject/WaitTargetTile/WaitTargetXYZ.
- Este comando no procesa el ClientRequest* local y otras vistas de devolución de llamada.
- Un objetivo con graphic=0 requiere una mira; La mira del objeto no acepta el suelo.

<a name="uo-targettotile-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-targettotile-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.TargetToTile");
UO.TargetToTile(0x0CCA, 1445, 1690, 0);
```

<a name="uo-targettotile-1-responder-a-vista-abierta---guión-directo"></a>
#### 1. Responder a vista abierta - guión directo

**Parámetros y flujo de ejecución:**

- Los parámetros dan un ejemplo de un punto real: reemplace las coordenadas y graphic con los valores deseados.
- No se agrega nada a la cola de alcance futuro.

```csharp
if (Truth(UO.TargetPresent()))
{
    UO.TargetToTile(0x0CCA, 1445, 1690, 0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-targettotile-2-primero-espere-a-ver-función-de-script"></a>
#### 2. Primero espere a ver: función de script

**Parámetros y flujo de ejecución:**

- 3000 — espera máxima en milisegundos; La acción que solicitó la vista debe realizarse previamente.
- El comando se llama solo después de que aparece la vista; La acción del juego puede entonces terminar en una falla del servidor.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.WaitForTarget(3000)))
    {
        UO.TargetToTile(0x0CCA, 1445, 1690, 0);
    }
    else
    {
        UO.Print("Target timeout");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-targettotile-3-verificar-respuesta-diferida---clase-de-script"></a>
#### 3. Verificar respuesta diferida - clase de script

**Parámetros y flujo de ejecución:**

- CancelTarget cierra la vista anterior y borra la cola.
- A falta de un nuevo alcance, el desafío no genera anticipación. La salida de la cola permanece 0 a menos que otro script la haya cambiado.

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
        UO.CancelTarget();
        UO.TargetToTile(0x0CCA, 1445, 1690, 0);
        UO.Print("Queued: " + Convert.ToString(UO.IsWaitTargetActive()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-targettotile-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-targettotile-uotargettotiletile-x-y-z--uotargettotileanyanyanyany"></a>
#### `UO.TargetToTile(tile, x, y, z)` — `UO.TargetToTile(Any,Any,Any,Any)`

**Parámetros:** `tile` (Any), `x` (Any), `y` (Any), `z` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-2#helper-24ad0fd53c70d6a9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TargetToTile`](ES-Runtime-Helpers-7#helper-78aa6e9faffa305f): `bridge.TargetToTile(Arg(0), Arg(1), Arg(2), Arg(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "targettotile":

                    bridge.TargetToTile(Arg(0), Arg(1), Arg(2), Arg(3)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-targettoxyz"></a>
## UO.TargetToXYZ

[Українська](UO-Topic-targeting#uo-targettoxyz) · [Русский](RU-UO-Topic-targeting#uo-targettoxyz) · [English](EN-UO-Topic-targeting#uo-targettoxyz) · [Deutsch](DE-UO-Topic-targeting#uo-targettoxyz) · [Français](FR-UO-Topic-targeting#uo-targettoxyz) · [Italiano](IT-UO-Topic-targeting#uo-targettoxyz) · [Español](ES-UO-Topic-targeting#uo-targettoxyz) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-targettoxyz) · [日本語](JA-UO-Topic-targeting#uo-targettoxyz) · [한국어](KO-UO-Topic-targeting#uo-targettoxyz)

<a name="uo-targettoxyz-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.TargetToXYZ(object? x, object? y, object? z);
```

Responde inmediatamente a un objetivo de servidor ya activo con coordenadas de mosaico.

<a name="uo-targettoxyz-parámetros"></a>
### Parámetros

- `x` — Coordenada mundial X en el mapa actual, 0...65535. Este no es un píxel de pantalla ni una coordenada de gump.
- `y` — Coordenada mundial Y en el mapa actual, 0...65535.
- `z` - Altura del punto de juego, para un objetivo de red use -128..127. Esto no es un piso ni una capa de equipo.

<a name="uo-targettoxyz-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno. Llame en una línea separada; no lo utilice como true/false, serial o type. ¿Metadatos object? para formularios compatibles no cambia el resultado real void.

<a name="uo-targettoxyz-comportamiento"></a>
### Comportamiento

- Sin un cursor de servidor activo, no hace nada y no crea una respuesta diferida. Para la preparación preliminar, utilice WaitTargetObject/WaitTargetTile/WaitTargetXYZ.
- Este comando no procesa el ClientRequest* local y otras vistas de devolución de llamada.
- Un objetivo con graphic=0 requiere una mira; La mira del objeto no acepta el suelo.

<a name="uo-targettoxyz-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-targettoxyz-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.TargetToXYZ");
UO.TargetToXYZ(1445, 1690, 0);
```

<a name="uo-targettoxyz-1-responder-a-vista-abierta---guión-directo"></a>
#### 1. Responder a vista abierta - guión directo

**Parámetros y flujo de ejecución:**

- Los parámetros dan un ejemplo de un punto real: reemplace las coordenadas y graphic con los valores deseados.
- No se agrega nada a la cola de alcance futuro.

```csharp
if (Truth(UO.TargetPresent()))
{
    UO.TargetToXYZ(1445, 1690, 0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-targettoxyz-2-primero-espere-a-ver-función-de-script"></a>
#### 2. Primero espere a ver: función de script

**Parámetros y flujo de ejecución:**

- 3000 — espera máxima en milisegundos; La acción que solicitó la vista debe realizarse previamente.
- El comando se llama solo después de que aparece la vista; La acción del juego puede entonces terminar en una falla del servidor.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.WaitForTarget(3000)))
    {
        UO.TargetToXYZ(1445, 1690, 0);
    }
    else
    {
        UO.Print("Target timeout");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-targettoxyz-3-verificar-respuesta-diferida---clase-de-script"></a>
#### 3. Verificar respuesta diferida - clase de script

**Parámetros y flujo de ejecución:**

- CancelTarget cierra la vista anterior y borra la cola.
- A falta de un nuevo alcance, el desafío no genera anticipación. La salida de la cola permanece 0 a menos que otro script la haya cambiado.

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
        UO.CancelTarget();
        UO.TargetToXYZ(1445, 1690, 0);
        UO.Print("Queued: " + Convert.ToString(UO.IsWaitTargetActive()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-targettoxyz-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-targettoxyz-uotargettoxyzx-y-z--uotargettoxyzanyanyany"></a>
#### `UO.TargetToXYZ(x, y, z)` — `UO.TargetToXYZ(Any,Any,Any)`

**Parámetros:** `x` (Any), `y` (Any), `z` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-8#helper-8c27fea0507cb4b8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TargetToTile`](ES-Runtime-Helpers-7#helper-78aa6e9faffa305f): `bridge.TargetToTile(0, Arg(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "targettoxyz":

                    bridge.TargetToTile(0, Arg(0), Arg(1), Arg(2)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-targeting"></a>
## UO.Targeting

[Українська](UO-Topic-targeting#uo-targeting) · [Русский](RU-UO-Topic-targeting#uo-targeting) · [English](EN-UO-Topic-targeting#uo-targeting) · [Deutsch](DE-UO-Topic-targeting#uo-targeting) · [Français](FR-UO-Topic-targeting#uo-targeting) · [Italiano](IT-UO-Topic-targeting#uo-targeting) · [Español](ES-UO-Topic-targeting#uo-targeting) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-targeting) · [日本語](JA-UO-Topic-targeting#uo-targeting) · [한국어](KO-UO-Topic-targeting#uo-targeting)

<a name="uo-targeting-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.Targeting();
```

Comprueba si hay un cursor de selección de destino activo en el cliente.

<a name="uo-targeting-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-targeting-valor-devuelto"></a>
### Valor devuelto

int 1 - TargetManager.IsTargeting establecido; 0: sin cursor activo. También se tiene en cuenta el destino de devolución de llamada local. Esto no es serial ni el estado de la cola WaitTarget.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

<a name="uo-targeting-comportamiento"></a>
### Comportamiento

- Lee el estado una vez; no espera a que aparezca el cursor.
- Para esperar una mira del servidor después de una acción del juego, use WaitForTarget. Para el resultado del local ClientRequest* - WaitForClientTargetResponse.

<a name="uo-targeting-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-targeting-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.Targeting();
UO.Print("Targeting: " + Convert.ToString(result));
```

<a name="uo-targeting-1-mostrar-estado---guión-directo"></a>
#### 1. Mostrar estado - guión directo

**Parámetros y flujo de ejecución:**

- No hay argumentos.
- Se muestra 1 o 0.

```csharp
UO.Print(Convert.ToString(UO.Targeting()));
```

<a name="uo-targeting-2-cancelar-cursor-abierto---función-de-script"></a>
#### 2. Cancelar cursor abierto - función de script

**Parámetros y flujo de ejecución:**

- La condición es verificada por el cursor activo.
- CancelTarget en este cliente también borra las respuestas preparadas.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Targeting()))
    {
        UO.CancelTarget();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-targeting-3-después-de-solicitar-una-acción-de-juego---clase-de-escenario"></a>
#### 3. Después de solicitar una acción de juego - clase de escenario

**Parámetros y flujo de ejecución:**

- UseSkill solicita la habilidad, WaitForTarget espera hasta que 3000 ms.
- TargetToObject responde sólo al objetivo del servidor activo; Si hay un tiempo de espera, la rama no se ejecuta.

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
        UO.UseSkill("Anatomy");
        if (Truth(UO.WaitForTarget(3000)))
        {
            if (Truth(UO.Targeting()))
            {
                UO.TargetToObject("self");
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-targeting-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-targeting-uotargeting--uotargeting"></a>
#### `UO.Targeting()` — `UO.Targeting()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.IsTargeting`](ES-Runtime-Helpers-9#helper-9b373f1db195c12b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsTargeting`](ES-Runtime-Helpers-A#helper-a46e9004df627c9d): `bridge.IsTargeting()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int IsTargeting() => bridge.IsTargeting();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-tickstarget"></a>
## UO.TicksTarget

[Українська](UO-Topic-targeting#uo-tickstarget) · [Русский](RU-UO-Topic-targeting#uo-tickstarget) · [English](EN-UO-Topic-targeting#uo-tickstarget) · [Deutsch](DE-UO-Topic-targeting#uo-tickstarget) · [Français](FR-UO-Topic-targeting#uo-tickstarget) · [Italiano](IT-UO-Topic-targeting#uo-tickstarget) · [Español](ES-UO-Topic-targeting#uo-tickstarget) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-tickstarget) · [日本語](JA-UO-Topic-targeting#uo-tickstarget) · [한국어](KO-UO-Topic-targeting#uo-tickstarget)

<a name="uo-tickstarget-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.TicksTarget();
```

Lee la última marca de tiempo de aprovisionamiento del objetivo a través de WaitTargetObject/WaitTargetTile y sus shells de llamada.

<a name="uo-tickstarget-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-tickstarget-valor-devuelto"></a>
### Valor devuelto

int: el valor de UO.Timer en el momento de la preparación, en décimas de segundo desde el inicio del tiempo de ejecución. Antes del primer entrenamiento de este tipo: 0. Esta es una marca, no una duración de espera, ni un milisegundo, ni un objetivo ID.

<a name="uo-tickstarget-comportamiento"></a>
### Comportamiento

- Inmediato TargetToObject/TargetToTile/TargetToXYZ no prepara la cola y no actualiza esta marca.
- Algunos comandos de búsqueda envían la respuesta directamente a través del puente; TicksTarget no es la hora universal de ningún cambio de objetivo.

<a name="uo-tickstarget-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-tickstarget-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.TicksTarget();
UO.Print("TicksTarget: " + Convert.ToString(result));
```

<a name="uo-tickstarget-1-recuerda-el-momento-de-preparación---guión-directo"></a>
#### 1. Recuerda el momento de preparación - guión directo

**Parámetros y flujo de ejecución:**

- No hay argumentos; WaitTargetSelf actualiza la elevación.
- El sello se mide en décimas de segundo.

```csharp
UO.WaitTargetSelf();
var stamp = UO.TicksTarget();
UO.Print(Convert.ToString(stamp));
UO.CancelWaitTarget();
```

<a name="uo-tickstarget-2-calcular-el-tiempo-transcurrido-función-de-secuencia-de-comandos"></a>
#### 2. Calcular el tiempo transcurrido: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- UO.Wait=250 milisegundos.
- Debido a la discreción de la marca, el tiempo transcurrido suele ser 2 o 3 en lugar de 250.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitTargetObject("self");
    await Delay(250);
    var elapsed = UO.Timer() - UO.TicksTarget();
    UO.Print("Tenths: " + Convert.ToString(elapsed));
    UO.CancelWaitTarget();
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-tickstarget-3-asegure-el-mismo-tiempo-para-serial-numérico---clase-de-escenario"></a>
#### 3. Asegure el mismo tiempo para serial numérico - clase de escenario

**Parámetros y flujo de ejecución:**

- selfId - int serial de tu personaje.
- La forma numérica actualiza la marca como la forma de cadena; TicksTarget no tiene parámetros.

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
        var selfId = UO.Hex2Int(UO.GetSerial("self"));
        UO.WaitTargetObject(selfId);
        UO.Print(Convert.ToString(UO.TicksTarget()));
        UO.CancelWaitTarget();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-tickstarget-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-tickstarget-uotickstarget--uotickstarget"></a>
#### `UO.TicksTarget()` — `UO.TicksTarget()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.TicksTarget`](ES-Runtime-Helpers-1#helper-1b7ec99ebaac6a6e).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int TicksTarget() => ticksTarget;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-waitforclienttargetresponse"></a>
## UO.WaitForClientTargetResponse

[Українська](UO-Topic-targeting#uo-waitforclienttargetresponse) · [Русский](RU-UO-Topic-targeting#uo-waitforclienttargetresponse) · [English](EN-UO-Topic-targeting#uo-waitforclienttargetresponse) · [Deutsch](DE-UO-Topic-targeting#uo-waitforclienttargetresponse) · [Français](FR-UO-Topic-targeting#uo-waitforclienttargetresponse) · [Italiano](IT-UO-Topic-targeting#uo-waitforclienttargetresponse) · [Español](ES-UO-Topic-targeting#uo-waitforclienttargetresponse) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-waitforclienttargetresponse) · [日本語](JA-UO-Topic-targeting#uo-waitforclienttargetresponse) · [한국어](KO-UO-Topic-targeting#uo-waitforclienttargetresponse)

<a name="uo-waitforclienttargetresponse-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.WaitForClientTargetResponse(object? maxWaitTimeMS);
```

Espera a que se complete la selección local ClientRequestObjectTarget/ClientRequestTileTarget.

<a name="uo-waitforclienttargetresponse-parámetros"></a>
### Parámetros

- `maxWaitTimeMS` — Tiempo máximo en milisegundos. 0 y los valores negativos dan un cheque, sin esperar indefinidamente.

<a name="uo-waitforclienttargetresponse-valor-devuelto"></a>
### Valor devuelto

int 1: ya se recibió la respuesta, incluida la cancelación; 0: el tiempo de espera ha expirado. Para 1, aún verifique la longitud de ClientTargetResponse. Con 0 el cursor en sí no se cierra automáticamente.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

<a name="uo-waitforclienttargetresponse-comportamiento"></a>
### Comportamiento

- El motor nativo reanuda la espera cuando cambia el estado del objetivo. Detener el script interrumpe la espera.
- Sin el ClientRequest* anterior no se inicia la nueva selección.

<a name="uo-waitforclienttargetresponse-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-waitforclienttargetresponse-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.WaitForClientTargetResponse(5000);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-waitforclienttargetresponse-1-selecciona-un-elemento-o-personaje---guión-directo"></a>
#### 1. Selecciona un elemento o personaje - guión directo

**Parámetros y flujo de ejecución:**

- 5000: haga clic en tiempo de espera de espera en milisegundos. La nueva consulta restablece el resultado anterior.
- Una matriz de cinco campos indica el objeto seleccionado. el resultado[0] es serial, no type.

```csharp
UO.ClientRequestObjectTarget();
if (Truth(UO.WaitForClientTargetResponse(5000)))
{
    var result = UO.ClientTargetResponse();
    if (Truth(ArrayLength(result) == 5))
    {
        UO.Print("Serial: " + UO.Int2Hex(result[0]));
    }
    else
    {
        UO.Print("Selection cancelled");
    }
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-waitforclienttargetresponse-2-leer-las-coordenadas-del-mosaico-seleccionado---función-de-script"></a>
#### 2. Leer las coordenadas del mosaico seleccionado - función de script

**Parámetros y flujo de ejecución:**

- resultado[1] - graphic, resultado[2]/[3]/[4] - X/Y/Z. El mosaico mundial serial tiene un resultado[0] igual a 0.
- El tipo, las coordenadas y serial son campos separados. No hay ningún índice de capa estática en esta matriz.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClientRequestTileTarget();
    if (Truth(UO.WaitForClientTargetResponse(5000)))
    {
        var result = UO.ClientTargetResponse();
        if (Truth(ArrayLength(result) == 5))
        {
            UO.Print("Type: " + UO.Int2Hex(result[1]));
            UO.Print(Convert.ToString(result[2]) + "," + Convert.ToString(result[3]) + "," + Convert.ToString(result[4]));
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-waitforclienttargetresponse-3-separe-el-tiempo-de-espera-de-la-estructura-de-respuesta-completa-clase-de-script"></a>
#### 3. Separe el tiempo de espera de la estructura de respuesta completa: clase de script

**Parámetros y flujo de ejecución:**

- El tiempo de espera se especifica en milisegundos. Una espera exitosa significa una respuesta cuyo contenido debe verificarse por separado.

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
        UO.ClientRequestTileTarget();
        int ready = UO.WaitForClientTargetResponse(3000);
        if (ready == 0)
        {
            UO.CancelTarget();
            UO.Print("Selection timed out");
            return false;
        }

        var response = (object? [])UO.ClientTargetResponse();
        if (response.Length != 5)
            return false;
        UO.Print($"Tile coordinates: {response[2]}, {response[3]}, {response[4]}");
        return true;
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-waitforclienttargetresponse-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-waitforclienttargetresponse-uowaitforclienttargetresponsemaxwaittimems--uowaitforclienttargetresponseany"></a>
#### `UO.WaitForClientTargetResponse(maxWaitTimeMS)` — `UO.WaitForClientTargetResponse(Any)`

**Parámetros:** `maxWaitTimeMS` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-2#helper-20001757852bc73e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitForClientTargetResponse`](ES-Runtime-Helpers-A#helper-a69013b2bfee3b54): `bridge.WaitForClientTargetResponse(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "waitforclienttargetresponse": return new InjectionValue(bridge.WaitForClientTargetResponse(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-waitfortarget"></a>
## UO.WaitForTarget

[Українська](UO-Topic-targeting#uo-waitfortarget) · [Русский](RU-UO-Topic-targeting#uo-waitfortarget) · [English](EN-UO-Topic-targeting#uo-waitfortarget) · [Deutsch](DE-UO-Topic-targeting#uo-waitfortarget) · [Français](FR-UO-Topic-targeting#uo-waitfortarget) · [Italiano](IT-UO-Topic-targeting#uo-waitfortarget) · [Español](ES-UO-Topic-targeting#uo-waitfortarget) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-waitfortarget) · [日本語](JA-UO-Topic-targeting#uo-waitfortarget) · [한국어](KO-UO-Topic-targeting#uo-waitfortarget)

<a name="uo-waitfortarget-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.WaitForTarget(object? maxWaitTimeMS);
```

Espera a que aparezca el cursor de destino activo dentro del tiempo de espera.

<a name="uo-waitfortarget-parámetros"></a>
### Parámetros

- `maxWaitTimeMS`: espera máxima en milisegundos. Los valores cero y negativos dan una verificación inmediata; No es una espera interminable.

<a name="uo-waitfortarget-valor-devuelto"></a>
### Valor devuelto

int 1 — el cursor estuvo activo durante la verificación; 0 - tiempo de espera sin cursor. El objetivo de devolución de llamada local también cumple esta prueba. Esto no es una confirmación del uso del WaitTarget preparado: es posible que la respuesta automática ya haya agotado el cursor antes de verificar.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

<a name="uo-waitfortarget-comportamiento"></a>
### Comportamiento

- El motor nativo reanuda la espera cuando cambia el estado del objetivo. Detener el script interrumpe la espera.
- El método en sí no crea una mira ni selecciona un objetivo.

<a name="uo-waitfortarget-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-waitfortarget-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.WaitForTarget(3000);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-waitfortarget-1-espere-a-ver-la-habilidad---guión-directo"></a>
#### 1. Espere a ver la habilidad - guión directo

**Parámetros y flujo de ejecución:**

- MaxWaitTimeMS=3000, luego se selecciona self.
- WaitTargetSelf no está preestablecido: este ejemplo responde explícitamente.

```csharp
UO.UseSkill("Anatomy");
if (Truth(UO.WaitForTarget(3000)))
{
    UO.TargetToObject("self");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-waitfortarget-2-un-cheque---función-de-script"></a>
#### 2. Un cheque - función de script

**Parámetros y flujo de ejecución:**

- MaxWaitTimeMS=0.
- listo - 1 o 0; No hay una pausa larga.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ready = UO.WaitForTarget(0);
    UO.Print(Convert.ToString(ready));
    return null;
}
```

<a name="uo-waitfortarget-3-manejar-el-tiempo-de-espera-clase-de-secuencia-de-comandos"></a>
#### 3. Manejar el tiempo de espera: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- 500 - medio segundo.
- La ausencia de una vista puede significar que la acción ha fallado o se está procesando automáticamente: consulta el registro del juego.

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
        if (Truth(UO.WaitForTarget(500) == 0))
        {
            UO.CancelWaitTarget();
            UO.Print("Cursor did not arrive");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-waitfortarget-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-waitfortarget-uowaitfortargetmaxwaittimems--uowaitfortargetany"></a>
#### `UO.WaitForTarget(maxWaitTimeMS)` — `UO.WaitForTarget(Any)`

**Parámetros:** `maxWaitTimeMS` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-6#helper-65df593943a129e2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitUntilTargeting`](ES-Runtime-Helpers-A#helper-ace2f0e0c4f1f2b4): `bridge.WaitUntilTargeting(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "waitfortarget": return new InjectionValue(bridge.WaitUntilTargeting(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-waittarget"></a>
## UO.WaitTarget

[Українська](UO-Topic-targeting#uo-waittarget) · [Русский](RU-UO-Topic-targeting#uo-waittarget) · [English](EN-UO-Topic-targeting#uo-waittarget) · [Deutsch](DE-UO-Topic-targeting#uo-waittarget) · [Français](FR-UO-Topic-targeting#uo-waittarget) · [Italiano](IT-UO-Topic-targeting#uo-waittarget) · [Español](ES-UO-Topic-targeting#uo-waittarget) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-waittarget) · [日本語](JA-UO-Topic-targeting#uo-waittarget) · [한국어](KO-UO-Topic-targeting#uo-waittarget)

<a name="uo-waittarget-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.WaitTarget(object? target);
void UO.WaitTarget(object? target, object? @type);
void UO.WaitTarget(object? target, object? @type, object? color);
void UO.WaitTarget(object? target, object? @type, object? color, object? distance);
void UO.WaitTarget(object? target, object? @type, object? color, object? distance, object? notoriety);
void UO.WaitTarget(object? target, object? @type, object? color, object? distance, object? notoriety, object? nearest);
void UO.WaitTarget(object? target, object? @type, object? color, object? distance, object? notoriety, object? nearest, object? maxZ);
```

Coloca el serial en la cola de la siguiente solicitud de destino o selecciona un destino mediante filtros.

<a name="uo-waittarget-parámetros"></a>
### Parámetros

- `target`: se establece directamente un serial/alias positivo permitido, se ignoran otros parámetros. 0 o -1 habilita la búsqueda; otro centinela numérico cancela el siguiente objetivo.
- `type` - Opcional graphic/type o tipo máscara; -1 sin limitación. Los tipos con nombre se resuelven mediante ResolveType/ParseTypeMask.
- `color` - Opcional hue: -1 o 0xFFFF sin limitación.
- `distance` — Distancia máxima opcional en celdas; el valor predeterminado es GetFindDistance. El análisis ResolveCompactDistance permite valores especiales según la configuración de búsqueda.
- `notoriety` - Notoriedad de número/máscara opcional. Una máscara no vacía restringe a los candidatos móviles; sin él, se consideran móviles y artículos world.
- `nearest` - Opcional bool, predeterminado true: ordena por distancia, luego serial.
- `maxZ` — Abs máximos opcionales (Z-selfZ), predeterminado GetFindVertical.

<a name="uo-waittarget-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="uo-waittarget-comportamiento"></a>
### Comportamiento

- Al realizar la búsqueda, se excluyen self, serial=0, la lista de ignorados normal y los filtros type seleccionados con nombre; se eliminan los duplicados. El positivo directo serial no pasa estos filtros.
- La búsqueda sólo lee objetos cargados. No hay coincidencias/centinela no válido: mensaje y CancelNextTarget. Una selección exitosa llama a WaitTargetObject y actualiza TicksTarget. WaitTarget en sí no utiliza el elemento, no abre el objetivo y no espera a que el servidor lo procese.

<a name="uo-waittarget-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-waittarget-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.WaitTarget");
UO.WaitTarget("self");
```

<a name="uo-waittarget-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Coloca el serial en la cola de la siguiente solicitud de destino o selecciona un destino mediante filtros.

```csharp
UO.WaitTarget("self");
```

<a name="uo-waittarget-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Al realizar la búsqueda, se excluyen self, serial=0, la lista de ignorados normal y los filtros type seleccionados con nombre; se eliminan los duplicados. El positivo directo serial no pasa estos filtros.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.WaitTarget(0, -1, -1, 10, 3, true, 20);
    return null;
}
```

<a name="uo-waittarget-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- La búsqueda sólo lee objetos cargados. No hay coincidencias/centinela no válido: mensaje y CancelNextTarget. Una selección exitosa llama a WaitTargetObject y actualiza TicksTarget. WaitTarget en sí no utiliza el elemento, no abre el objetivo y no espera a que el servidor lo procese.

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
        UO.WaitTarget("lasttarget");
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-waittarget-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-waittarget-uowaittargettarget--uowaittargetany"></a>
#### `UO.WaitTarget(target)` — `UO.WaitTarget(Any)`

**Parámetros:** `target` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitTarget]`](ES-Runtime-Helpers-F#helper-fa7cd2e63ae3843c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitTarget`](ES-Runtime-Helpers-F#helper-ff030e1413b18c29): `CompactWaitTarget(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitTarget(values);

                        return InjectionValue.Unit;

                    }
```

<a name="uo-waittarget-uowaittargettarget-type--uowaittargetanyany"></a>
#### `UO.WaitTarget(target, type)` — `UO.WaitTarget(Any,Any)`

**Parámetros:** `target` (Any), `type` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitTarget]`](ES-Runtime-Helpers-F#helper-fa7cd2e63ae3843c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitTarget`](ES-Runtime-Helpers-F#helper-ff030e1413b18c29): `CompactWaitTarget(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitTarget(values);

                        return InjectionValue.Unit;

                    }
```

<a name="uo-waittarget-uowaittargettarget-type-color--uowaittargetanyanyany"></a>
#### `UO.WaitTarget(target, type, color)` — `UO.WaitTarget(Any,Any,Any)`

**Parámetros:** `target` (Any), `type` (Any), `color` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitTarget]`](ES-Runtime-Helpers-F#helper-fa7cd2e63ae3843c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitTarget`](ES-Runtime-Helpers-F#helper-ff030e1413b18c29): `CompactWaitTarget(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitTarget(values);

                        return InjectionValue.Unit;

                    }
```

<a name="uo-waittarget-uowaittargettarget-type-color-distance--uowaittargetanyanyanyany"></a>
#### `UO.WaitTarget(target, type, color, distance)` — `UO.WaitTarget(Any,Any,Any,Any)`

**Parámetros:** `target` (Any), `type` (Any), `color` (Any), `distance` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitTarget]`](ES-Runtime-Helpers-F#helper-fa7cd2e63ae3843c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitTarget`](ES-Runtime-Helpers-F#helper-ff030e1413b18c29): `CompactWaitTarget(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitTarget(values);

                        return InjectionValue.Unit;

                    }
```

<a name="uo-waittarget-uowaittargettarget-type-color-distance-notoriety--uowaittargetanyanyanyanyany"></a>
#### `UO.WaitTarget(target, type, color, distance, notoriety)` — `UO.WaitTarget(Any,Any,Any,Any,Any)`

**Parámetros:** `target` (Any), `type` (Any), `color` (Any), `distance` (Any), `notoriety` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitTarget]`](ES-Runtime-Helpers-F#helper-fa7cd2e63ae3843c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitTarget`](ES-Runtime-Helpers-F#helper-ff030e1413b18c29): `CompactWaitTarget(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitTarget(values);

                        return InjectionValue.Unit;

                    }
```

<a name="uo-waittarget-uowaittargettarget-type-color-distance-notoriety-nearest--uowaittargetanyanyanyanyanyany"></a>
#### `UO.WaitTarget(target, type, color, distance, notoriety, nearest)` — `UO.WaitTarget(Any,Any,Any,Any,Any,Any)`

**Parámetros:** `target` (Any), `type` (Any), `color` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitTarget]`](ES-Runtime-Helpers-F#helper-fa7cd2e63ae3843c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitTarget`](ES-Runtime-Helpers-F#helper-ff030e1413b18c29): `CompactWaitTarget(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitTarget(values);

                        return InjectionValue.Unit;

                    }
```

<a name="uo-waittarget-uowaittargettarget-type-color-distance-notoriety-nearest-maxz--uowaittargetanyanyanyanyanyanyany"></a>
#### `UO.WaitTarget(target, type, color, distance, notoriety, nearest, maxZ)` — `UO.WaitTarget(Any,Any,Any,Any,Any,Any,Any)`

**Parámetros:** `target` (Any), `type` (Any), `color` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any), `maxZ` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitTarget]`](ES-Runtime-Helpers-F#helper-fa7cd2e63ae3843c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitTarget`](ES-Runtime-Helpers-F#helper-ff030e1413b18c29): `CompactWaitTarget(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitTarget(values);

                        return InjectionValue.Unit;

                    }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-waittargetground"></a>
## UO.WaitTargetGround

[Українська](UO-Topic-targeting#uo-waittargetground) · [Русский](RU-UO-Topic-targeting#uo-waittargetground) · [English](EN-UO-Topic-targeting#uo-waittargetground) · [Deutsch](DE-UO-Topic-targeting#uo-waittargetground) · [Français](FR-UO-Topic-targeting#uo-waittargetground) · [Italiano](IT-UO-Topic-targeting#uo-waittargetground) · [Español](ES-UO-Topic-targeting#uo-waittargetground) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-waittargetground) · [日本語](JA-UO-Topic-targeting#uo-waittargetground) · [한국어](KO-UO-Topic-targeting#uo-waittargetground)

<a name="uo-waittargetground-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.WaitTargetGround(object? @type);
void UO.WaitTargetGround(object? @type, object? color);
```

Busca un elemento en graphic/hue y lo coloca en la cola del siguiente objetivo.

<a name="uo-waittargetground-parámetros"></a>
### Parámetros

- `type` - Gráfico/type int, cadena hexadecimal o conjunto denominado type. Este no es un elemento serial.
- `color` - Opcional int hue; predeterminado -1 - cualquier color.

<a name="uo-waittargetground-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="uo-waittargetground-comportamiento"></a>
### Comportamiento

- Alcance: ground/selector de contenedor 1 sin búsqueda recursiva. Puente.FindType devuelve el serial encontrado; cuando se llama a serial>0 bridge.WaitTargetObject. Estos métodos no actualizan directamente el tiempo de ejecución TicksTarget.
- Sin elemento: mensaje y CancelNextTarget. La búsqueda puede cambiar el FindItem/FoundItems general; El comando no utiliza el elemento encontrado y no espera el cursor.

<a name="uo-waittargetground-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-waittargetground-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.WaitTargetGround");
UO.WaitTargetGround("0x0E21");
```

<a name="uo-waittargetground-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Busca un elemento en graphic/hue y lo coloca en la cola del siguiente objetivo.

```csharp
UO.WaitTargetGround("0x0E21");
```

<a name="uo-waittargetground-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Alcance: ground/selector de contenedor 1 sin búsqueda recursiva. Puente.FindType devuelve el serial encontrado; cuando se llama a serial>0 bridge.WaitTargetObject. Estos métodos no actualizan directamente el tiempo de ejecución TicksTarget.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.WaitTargetGround("0x0E21", -1);
    return null;
}
```

<a name="uo-waittargetground-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Sin elemento: mensaje y CancelNextTarget. La búsqueda puede cambiar el FindItem/FoundItems general; El comando no utiliza el elemento encontrado y no espera el cursor.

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
        UO.WaitTargetGround("0x0E21", -1);
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-waittargetground-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-waittargetground-uowaittargetgroundtype--uowaittargetgroundany"></a>
#### `UO.WaitTargetGround(type)` — `UO.WaitTargetGround(Any)`

**Parámetros:** `type` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetGround`](ES-Runtime-Helpers-2#helper-2b069287c7aaf367).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetGround`](ES-Runtime-Helpers-C#helper-c58b187a00fd3fc5): `WaitTargetGround(type, new InjectionValue(-1))`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetGround(InjectionValue type) => WaitTargetGround(type, new InjectionValue(-1));
```

<a name="uo-waittargetground-uowaittargetgroundtype-color--uowaittargetgroundanyany"></a>
#### `UO.WaitTargetGround(type, color)` — `UO.WaitTargetGround(Any,Any)`

**Parámetros:** `type` (Any), `color` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetGround`](ES-Runtime-Helpers-C#helper-c58b187a00fd3fc5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](ES-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(ResolveType(type), NumberConversions.ToInt(color), 1, -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](ES-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ES-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("No ground item found. Next target request will be canceled")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelNextTarget`](ES-Runtime-Helpers-1#helper-144c9f8a441eb698): `bridge.CancelNextTarget()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](ES-Runtime-Helpers-8#helper-8632242dbf20d835): `bridge.WaitTargetObject(item)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetGround(InjectionValue type, InjectionValue color)

        {

            int item = bridge.FindType(ResolveType(type), NumberConversions.ToInt(color), 1, -1, false);

            if (item <= 0)

            {

                SystemMessage("No ground item found. Next target request will be canceled");

                bridge.CancelNextTarget();

            }

            else

                bridge.WaitTargetObject(item);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-waittargetlast"></a>
## UO.WaitTargetLast

[Українська](UO-Topic-targeting#uo-waittargetlast) · [Русский](RU-UO-Topic-targeting#uo-waittargetlast) · [English](EN-UO-Topic-targeting#uo-waittargetlast) · [Deutsch](DE-UO-Topic-targeting#uo-waittargetlast) · [Français](FR-UO-Topic-targeting#uo-waittargetlast) · [Italiano](IT-UO-Topic-targeting#uo-waittargetlast) · [Español](ES-UO-Topic-targeting#uo-waittargetlast) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-waittargetlast) · [日本語](JA-UO-Topic-targeting#uo-waittargetlast) · [한국어](KO-UO-Topic-targeting#uo-waittargetlast)

<a name="uo-waittargetlast-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.WaitTargetLast();
```

Prepara una respuesta para el siguiente destino del servidor mediante el alias lasttarget.

<a name="uo-waittargetlast-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-waittargetlast-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno. Llame en una línea separada; no lo utilice como true/false, serial o type. ¿Metadatos object? para formularios compatibles no cambia el resultado real void.

<a name="uo-waittargetlast-comportamiento"></a>
### Comportamiento

- El equipo sólo prepara una respuesta: no utiliza el objeto, habilidad o hechizo en sí. El siguiente destino del servidor recibe el destino preparado al procesar la trama del cliente.
- Las llamadas consecutivas forman una cola de clientes común. Los objetos y los objetivos de coordenadas se procesan uno a la vez; Las ventanas de selección local ClientRequest*/Info/container no lo consumen.
- CancelWaitTarget borra la cola. TerminateAll lo limpia por completo; detener un procedimiento que aún se está ejecutando también invalida sus propias respuestas pendientes. Completar un procedimiento corto normalmente no cancela el objetivo preparado.
- Enviar una respuesta no garantiza la acción en el servidor: verifica el alcance, la accesibilidad del objeto, la visibilidad y las reglas de acción. Para controlar, use el resultado del juego e inicie sesión.

<a name="uo-waittargetlast-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-waittargetlast-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.WaitTargetLast");
UO.WaitTargetLast();
```

<a name="uo-waittargetlast-1-preparar-objetivo---guión-directo"></a>
#### 1. Preparar objetivo - guión directo

**Parámetros y flujo de ejecución:**

- No hay argumentos; Se utiliza lasttarget.
- El comando no abre la mira ni realiza la acción en sí.

```csharp
UO.WaitTargetLast();
```

<a name="uo-waittargetlast-2-comprobar-la-presencia-del-objeto-seleccionado---función-de-script"></a>
#### 2. Comprobar la presencia del objeto seleccionado - función de script

**Parámetros y flujo de ejecución:**

- lasttarget debe resolverse en el personaje cargado para esta habilidad.
- La verificación Exists elimina el objeto desconocido; la elección del tipo de objeto y la validez de la habilidad siguen siendo condiciones del guión.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        UO.CancelWaitTarget();
        UO.WaitTargetLast();
        UO.UseSkill("Anatomy");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-waittargetlast-3-cancelar-objetivo-preparado-clase-de-secuencia-de-comandos"></a>
#### 3. Cancelar objetivo preparado: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- IsWaitTargetActive comprueba la cola de respuestas.
- CancelWaitTarget se desprepara sin cerrar la mira personalizada ya abierta.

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
        UO.WaitTargetLast();
        if (Truth(UO.IsWaitTargetActive()))
        {
            UO.CancelWaitTarget();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-waittargetlast-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-waittargetlast-uowaittargetlast--uowaittargetlast"></a>
#### `UO.WaitTargetLast()` — `UO.WaitTargetLast()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetLast`](ES-Runtime-Helpers-9#helper-9343a34c9dfd2c69).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](ES-Runtime-Helpers-2#helper-2ffb92e92dd69aeb): `WaitTargetObject("lasttarget")`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetLast() => WaitTargetObject("lasttarget");
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-waittargetobject"></a>
## UO.WaitTargetObject

[Українська](UO-Topic-targeting#uo-waittargetobject) · [Русский](RU-UO-Topic-targeting#uo-waittargetobject) · [English](EN-UO-Topic-targeting#uo-waittargetobject) · [Deutsch](DE-UO-Topic-targeting#uo-waittargetobject) · [Français](FR-UO-Topic-targeting#uo-waittargetobject) · [Italiano](IT-UO-Topic-targeting#uo-waittargetobject) · [Español](ES-UO-Topic-targeting#uo-waittargetobject) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-waittargetobject) · [日本語](JA-UO-Topic-targeting#uo-waittargetobject) · [한국어](KO-UO-Topic-targeting#uo-waittargetobject)

<a name="uo-waittargetobject-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.WaitTargetObject(object? objID);
void UO.WaitTargetObject(object? id1, object? id2);
```

Prepara una o dos respuestas serial consecutivas a las vistas del servidor.

<a name="uo-waittargetobject-parámetros"></a>
### Parámetros

- `objID / id1 / id2` — Serie/ID de un elemento o carácter, número o cadena hexadecimal/decimal, self/backpack/lasttarget/lastobject o nombre guardado AddObject. Esto no es type. Antes de actuar sobre un objeto con nombre, marque Exists; un alias no resuelto da serial 0. Un solo argumento especifica un objetivo. Las formas numérica y de cadena se actualizan TicksTarget de la misma manera.
- `objID` — Serie/ID de un elemento o carácter, número o cadena hexadecimal/decimal, self/backpack/lasttarget/lastobject o nombre guardado AddObject. Esto no es type. Antes de actuar sobre un objeto con nombre, marque Exists; un alias no resuelto da serial 0. Un solo argumento especifica un objetivo. Las formas numérica y de cadena se actualizan TicksTarget de la misma manera.
- `id1` — Serie/ID de un elemento o carácter, número o cadena hexadecimal/decimal, self/backpack/lasttarget/lastobject o nombre guardado AddObject. Esto no es type. Antes de actuar sobre un objeto con nombre, marque Exists; un alias no resuelto da serial 0. El primer objetivo del formulario es con dos líneas.
- `id2` — Serie/ID de un elemento o carácter, número o cadena hexadecimal/decimal, self/backpack/lasttarget/lastobject o nombre guardado AddObject. Esto no es type. Antes de actuar sobre un objeto con nombre, marque Exists; un alias no resuelto da serial 0. El segundo propósito del formulario es de dos líneas; se aplica al siguiente alcance individual.

<a name="uo-waittargetobject-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno. Llame en una línea separada; no lo utilice como true/false, serial o type. ¿Metadatos object? para formularios compatibles no cambia el resultado real void.

<a name="uo-waittargetobject-comportamiento"></a>
### Comportamiento

- El equipo sólo prepara una respuesta: no utiliza el objeto, habilidad o hechizo en sí. El siguiente destino del servidor recibe el destino preparado al procesar la trama del cliente.
- Las llamadas consecutivas forman una cola de clientes común. Los objetos y los objetivos de coordenadas se procesan uno a la vez; Las ventanas de selección local ClientRequest*/Info/container no lo consumen.
- CancelWaitTarget borra la cola. TerminateAll lo limpia por completo; detener un procedimiento que aún se está ejecutando también invalida sus propias respuestas pendientes. Completar un procedimiento corto normalmente no cancela el objetivo preparado.
- Enviar una respuesta no garantiza la acción en el servidor: verifica el alcance, la accesibilidad del objeto, la visibilidad y las reglas de acción. Para controlar, use el resultado del juego e inicie sesión.

<a name="uo-waittargetobject-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-waittargetobject-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.WaitTargetObject");
UO.WaitTargetObject("self");
```

<a name="uo-waittargetobject-1-preseleccione-usted-mismo-para-una-habilidad-guión-directo"></a>
#### 1. Preseleccione usted mismo para una habilidad: guión directo

**Parámetros y flujo de ejecución:**

- id="self" - serial de tu personaje. CancelWaitTarget elimina respuestas preparadas previamente.
- UseSkill solicita una habilidad; la vista de su servidor recibe un objetivo preparado.

```csharp
UO.CancelWaitTarget();
UO.WaitTargetObject("self");
UO.UseSkill("Anatomy");
```

<a name="uo-waittargetobject-2-seleccionar-objeto-conocido-por-serial-numérico---función-de-script"></a>
#### 2. Seleccionar objeto conocido por serial numérico - función de script

**Parámetros y flujo de ejecución:**

- objectId - ejemplo serial: reemplaza por el tuyo. Esto no es graphic/type.
- Aquí el objetivo acaba de ser preparado. El siguiente paso del script debería llamar a una acción que realmente espera el objetivo.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var objectId = 0x40001234;
    if (Truth(UO.Exists(objectId)))
    {
        UO.WaitTargetObject(objectId);
        UO.Print("Object target prepared");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-waittargetobject-3-dos-miras-el-primer-objeto-y-el-segundo-objeto-la-clase-de-script"></a>
#### 3. Dos miras: el primer objeto y el segundo objeto: la clase de script

**Parámetros y flujo de ejecución:**

- El origen y el destino son nombres predefinidos AddObject. GetSerial devuelve filas que coinciden con el formulario id1/id2.
- La primera vista del servidor usa la primera, la segunda, la segunda. Sólo apto para acción con dos miras secuenciales; Elimina un segundo objetivo innecesario antes de realizar otra acción.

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
        var first = UO.GetSerial("source");
        var second = UO.GetSerial("destination");
        if (Truth(UO.Exists(first)) && Truth(UO.Exists(second)))
        {
            UO.CancelWaitTarget();
            UO.WaitTargetObject(first, second);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-waittargetobject-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-waittargetobject-uowaittargetobjectobjid--uowaittargetobjectany"></a>
#### `UO.WaitTargetObject(objID)` — `UO.WaitTargetObject(Any)`

**Parámetros:** `objID` (Any/String)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-8#helper-87940edd095a8ce0).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](ES-Runtime-Helpers-0#helper-07761552562c6d2e): `WaitTargetObject(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "waittargetobject": WaitTargetObject(Arg(0)); return InjectionValue.Unit;
```

<a name="uo-waittargetobject-uowaittargetobjectobjid--uowaittargetobjectstring"></a>
#### `UO.WaitTargetObject(objID)` — `UO.WaitTargetObject(String)`

**Parámetros:** `objID` (Any/String)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](ES-Runtime-Helpers-2#helper-2ffb92e92dd69aeb).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](ES-Runtime-Helpers-0#helper-07761552562c6d2e): `WaitTargetObject(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ES-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetObject(string id) => WaitTargetObject(GetObject(id));
```

<a name="uo-waittargetobject-uowaittargetobjectid1-id2--uowaittargetobjectstringstring"></a>
#### `UO.WaitTargetObject(id1, id2)` — `UO.WaitTargetObject(String,String)`

**Parámetros:** `id1` (String), `id2` (String)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](ES-Runtime-Helpers-B#helper-bc82b8d5576134d1).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](ES-Runtime-Helpers-7#helper-781ec0078ea6e9dd): `WaitTargetObject(GetObject(id1), GetObject(id2))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ES-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id1)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetObject(string id1, string id2) => WaitTargetObject(GetObject(id1), GetObject(id2));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-waittargetobjecttype"></a>
## UO.WaitTargetObjectType

[Українська](UO-Topic-targeting#uo-waittargetobjecttype) · [Русский](RU-UO-Topic-targeting#uo-waittargetobjecttype) · [English](EN-UO-Topic-targeting#uo-waittargetobjecttype) · [Deutsch](DE-UO-Topic-targeting#uo-waittargetobjecttype) · [Français](FR-UO-Topic-targeting#uo-waittargetobjecttype) · [Italiano](IT-UO-Topic-targeting#uo-waittargetobjecttype) · [Español](ES-UO-Topic-targeting#uo-waittargetobjecttype) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-waittargetobjecttype) · [日本語](JA-UO-Topic-targeting#uo-waittargetobjecttype) · [한국어](KO-UO-Topic-targeting#uo-waittargetobjecttype)

<a name="uo-waittargetobjecttype-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.WaitTargetObjectType(object? id, object? @type);
void UO.WaitTargetObjectType(object? id, object? @type, object? color);
```

Prepara dos objetivos secuenciales: un objeto determinado y un objeto encontrado en el suelo.

<a name="uo-waittargetobjecttype-parámetros"></a>
### Parámetros

- `id` — Objeto serial/ID: int, cadena numérica/hexadecimal o alias establecido, por ejemplo "lasttarget". Esto no es graphic/type. Verifique el objeto cargado antes de actuar.
- `type` - Gráfico/type del segundo elemento, int/hex/llamado type.
- `color` - Opcional hue de la segunda asignatura; -1 cualquiera por defecto.

<a name="uo-waittargetobjecttype-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="uo-waittargetobjecttype-comportamiento"></a>
### Comportamiento

- Permite desde el primer serial hasta el GetObject; el segundo busca FindType(type,color,1,-1,false). Si ambos son positivos, llama al puente.WaitTargetObject(primero,segundo). Se mantiene el orden de los objetivos.
- Si falta al menos un objetivo o no es positivo: mensaje y CancelNextTarget, ambos objetivos no están establecidos. La sucursal no actualiza TicksTarget y no utiliza el artículo.

<a name="uo-waittargetobjecttype-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-waittargetobjecttype-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.WaitTargetObjectType");
UO.WaitTargetObjectType("self", "0x0E21");
```

<a name="uo-waittargetobjecttype-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Prepara dos objetivos secuenciales: un objeto determinado y un objeto encontrado en el suelo.

```csharp
UO.WaitTargetObjectType("self", "0x0E21");
```

<a name="uo-waittargetobjecttype-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Permite desde el primer serial hasta el GetObject; el segundo busca FindType(type,color,1,-1,false). Si ambos son positivos, llama al puente.WaitTargetObject(primero,segundo). Se mantiene el orden de los objetivos.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.WaitTargetObjectType("lasttarget", "0x0E21", -1);
    return null;
}
```

<a name="uo-waittargetobjecttype-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Si falta al menos un objetivo o no es positivo: mensaje y CancelNextTarget, ambos objetivos no están establecidos. La sucursal no actualiza TicksTarget y no utiliza el artículo.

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
        UO.WaitTargetObjectType("self", "0x0E21", -1);
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-waittargetobjecttype-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-waittargetobjecttype-uowaittargetobjecttypeid-type--uowaittargetobjecttypeanyany"></a>
#### `UO.WaitTargetObjectType(id, type)` — `UO.WaitTargetObjectType(Any,Any)`

**Parámetros:** `id` (Any), `type` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObjectType`](ES-Runtime-Helpers-4#helper-4765b1a464e17a90).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObjectType`](ES-Runtime-Helpers-8#helper-8cc3fe90ea182ad3): `WaitTargetObjectType(id, type, new InjectionValue(-1))`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetObjectType(InjectionValue id, InjectionValue type)

            => WaitTargetObjectType(id, type, new InjectionValue(-1));
```

<a name="uo-waittargetobjecttype-uowaittargetobjecttypeid-type-color--uowaittargetobjecttypeanyanyany"></a>
#### `UO.WaitTargetObjectType(id, type, color)` — `UO.WaitTargetObjectType(Any,Any,Any)`

**Parámetros:** `id` (Any), `type` (Any), `color` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObjectType`](ES-Runtime-Helpers-8#helper-8cc3fe90ea182ad3).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ES-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](ES-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(ResolveType(type), NumberConversions.ToInt(color), 1, -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](ES-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ES-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("UO.WaitTargetObjectType: object or ground item not found")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelNextTarget`](ES-Runtime-Helpers-1#helper-144c9f8a441eb698): `bridge.CancelNextTarget()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](ES-Runtime-Helpers-F#helper-f8090edc466b00b8): `bridge.WaitTargetObject(first, second)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetObjectType(InjectionValue id, InjectionValue type, InjectionValue color)

        {

            int first = GetObject(id);

            int second = bridge.FindType(ResolveType(type), NumberConversions.ToInt(color), 1, -1, false);

            if (first <= 0 || second <= 0)

            {

                SystemMessage("UO.WaitTargetObjectType: object or ground item not found");

                bridge.CancelNextTarget();

                return;

            }

            bridge.WaitTargetObject(first, second);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-waittargetself"></a>
## UO.WaitTargetSelf

[Українська](UO-Topic-targeting#uo-waittargetself) · [Русский](RU-UO-Topic-targeting#uo-waittargetself) · [English](EN-UO-Topic-targeting#uo-waittargetself) · [Deutsch](DE-UO-Topic-targeting#uo-waittargetself) · [Français](FR-UO-Topic-targeting#uo-waittargetself) · [Italiano](IT-UO-Topic-targeting#uo-waittargetself) · [Español](ES-UO-Topic-targeting#uo-waittargetself) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-waittargetself) · [日本語](JA-UO-Topic-targeting#uo-waittargetself) · [한국어](KO-UO-Topic-targeting#uo-waittargetself)

<a name="uo-waittargetself-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.WaitTargetSelf();
```

Prepara una respuesta para el siguiente destino del servidor mediante el alias self.

<a name="uo-waittargetself-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-waittargetself-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno. Llame en una línea separada; no lo utilice como true/false, serial o type. ¿Metadatos object? para formularios compatibles no cambia el resultado real void.

<a name="uo-waittargetself-comportamiento"></a>
### Comportamiento

- El equipo sólo prepara una respuesta: no utiliza el objeto, habilidad o hechizo en sí. El siguiente destino del servidor recibe el destino preparado al procesar la trama del cliente.
- Las llamadas consecutivas forman una cola de clientes común. Los objetos y los objetivos de coordenadas se procesan uno a la vez; Las ventanas de selección local ClientRequest*/Info/container no lo consumen.
- CancelWaitTarget borra la cola. TerminateAll lo limpia por completo; detener un procedimiento que aún se está ejecutando también invalida sus propias respuestas pendientes. Completar un procedimiento corto normalmente no cancela el objetivo preparado.
- Enviar una respuesta no garantiza la acción en el servidor: verifica el alcance, la accesibilidad del objeto, la visibilidad y las reglas de acción. Para controlar, use el resultado del juego e inicie sesión.

<a name="uo-waittargetself-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-waittargetself-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.WaitTargetSelf");
UO.WaitTargetSelf();
```

<a name="uo-waittargetself-1-preparar-objetivo---guión-directo"></a>
#### 1. Preparar objetivo - guión directo

**Parámetros y flujo de ejecución:**

- No hay argumentos; Se utiliza self.
- El comando no abre la mira ni realiza la acción en sí.

```csharp
UO.WaitTargetSelf();
```

<a name="uo-waittargetself-2-comprobar-la-presencia-del-objeto-seleccionado---función-de-script"></a>
#### 2. Comprobar la presencia del objeto seleccionado - función de script

**Parámetros y flujo de ejecución:**

- self debe resolverse en el personaje cargado para esta habilidad.
- La verificación Exists elimina el objeto desconocido; la elección del tipo de objeto y la validez de la habilidad siguen siendo condiciones del guión.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("self")))
    {
        UO.CancelWaitTarget();
        UO.WaitTargetSelf();
        UO.UseSkill("Anatomy");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-waittargetself-3-cancelar-objetivo-preparado-clase-de-secuencia-de-comandos"></a>
#### 3. Cancelar objetivo preparado: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- IsWaitTargetActive comprueba la cola de respuestas.
- CancelWaitTarget se desprepara sin cerrar la mira personalizada ya abierta.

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
        UO.WaitTargetSelf();
        if (Truth(UO.IsWaitTargetActive()))
        {
            UO.CancelWaitTarget();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-waittargetself-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-waittargetself-uowaittargetself--uowaittargetself"></a>
#### `UO.WaitTargetSelf()` — `UO.WaitTargetSelf()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetSelf`](ES-Runtime-Helpers-D#helper-d4c5fc651b84da08).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](ES-Runtime-Helpers-2#helper-2ffb92e92dd69aeb): `WaitTargetObject("self")`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetSelf() => WaitTargetObject("self");
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-waittargettile"></a>
## UO.WaitTargetTile

[Українська](UO-Topic-targeting#uo-waittargettile) · [Русский](RU-UO-Topic-targeting#uo-waittargettile) · [English](EN-UO-Topic-targeting#uo-waittargettile) · [Deutsch](DE-UO-Topic-targeting#uo-waittargettile) · [Français](FR-UO-Topic-targeting#uo-waittargettile) · [Italiano](IT-UO-Topic-targeting#uo-waittargettile) · [Español](ES-UO-Topic-targeting#uo-waittargettile) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-waittargettile) · [日本語](JA-UO-Topic-targeting#uo-waittargettile) · [한국어](KO-UO-Topic-targeting#uo-waittargettile)

<a name="uo-waittargettile-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.WaitTargetTile(object? selector);
void UO.WaitTargetTile(object? x, object? y, object? z);
void UO.WaitTargetTile(object? @type, object? x, object? y, object? z);
```

Prepara un objetivo de coordenadas con gráficos en mosaico opcionales.

<a name="uo-waittargettile-parámetros"></a>
### Parámetros

- `selector` - Solo en forma de un argumento: la cadena "lasttile" que repite el punto almacenado.
- `type` - Gráfico/mosaico type, 0...65535, no serial. Cero indica un objetivo de coordenadas sin gráficos especificados. Presente en forma de cuatro argumentos; en la forma x/y/z es igual a 0.
- `x` — Coordenada mundial X en el mapa actual, 0...65535. Este no es un píxel de pantalla ni una coordenada de gump.
- `y` — Coordenada mundial Y en el mapa actual, 0...65535.
- `z` - Altura del punto de juego, para un objetivo de red use -128..127. Esto no es un piso ni una capa de equipo.

<a name="uo-waittargettile-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno. Llame en una línea separada; no lo utilice como true/false, serial o type. ¿Metadatos object? para formularios compatibles no cambia el resultado real void.

<a name="uo-waittargettile-comportamiento"></a>
### Comportamiento

- El equipo sólo prepara una respuesta: no utiliza el objeto, habilidad o hechizo en sí. El siguiente destino del servidor recibe el destino preparado al procesar la trama del cliente.
- Las llamadas consecutivas forman una cola de clientes común. Los objetos y los objetivos de coordenadas se procesan uno a la vez; Las ventanas de selección local ClientRequest*/Info/container no lo consumen.
- CancelWaitTarget borra la cola. TerminateAll lo limpia por completo; detener un procedimiento que aún se está ejecutando también invalida sus propias respuestas pendientes. Completar un procedimiento corto normalmente no cancela el objetivo preparado.
- Enviar una respuesta no garantiza la acción en el servidor: verifica el alcance, la accesibilidad del objeto, la visibilidad y las reglas de acción. Para controlar, use el resultado del juego e inicie sesión.

<a name="uo-waittargettile-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-waittargettile-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.WaitTargetTile");
UO.WaitTargetTile("lasttile");
```

<a name="uo-waittargettile-1-coordenadas-sin-graphic---guión-directo"></a>
#### 1. Coordenadas sin graphic - guión directo

**Parámetros y flujo de ejecución:**

- x=1445, y=1690, z=0; el type que falta es igual a 0.
- Éste es el objetivo del mundo. El comando no mueve al personaje ni coloca el elemento en el gump.

```csharp
UO.CancelWaitTarget();
UO.WaitTargetTile(1445, 1690, 0);
```

<a name="uo-waittargettile-2-especifique-explícitamente-mosaico-graphic---función-de-secuencia-de-comandos"></a>
#### 2. Especifique explícitamente mosaico graphic - función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- type=0x0CCA — ejemplo de gráficos; use el type real del mosaico seleccionado. x/y/z es su posición mundial.
- Los gráficos y las coordenadas deben describir el objeto del mapa deseado; el servidor comprueba la validez del objetivo.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.CancelWaitTarget();
    UO.WaitTargetTile(0x0CCA, 1445, 1690, 0);
    return null;
}
```

<a name="uo-waittargettile-3-repetir-el-punto-guardado-del-último-objetivo-clase-de-script"></a>
#### 3. Repetir el punto guardado del último objetivo: clase de script

**Parámetros y flujo de ejecución:**

- El selector solo permite la última cadena, no distingue entre mayúsculas y minúsculas. Otra cadena o número en formato de un argumento provoca un error.
- Se utilizan los últimos campos del mosaico en TargetManager. Antes de la primera elección, pueden ser cero: primero selecciona el punto deseado en el juego. Tres o cuatro argumentos le permiten configurarlo explícitamente.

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
        UO.WaitTargetTile("lasttile");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-waittargettile-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-waittargettile-uowaittargettileselector--uowaittargettileany"></a>
#### `UO.WaitTargetTile(selector)` — `UO.WaitTargetTile(Any)`

**Parámetros:** `selector` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetTile`](ES-Runtime-Helpers-8#helper-8ab9f78c6f8a4f9f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTile`](ES-Runtime-Helpers-6#helper-6b1024548571bd2e): `bridge.LastTile()`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ES-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("UO.WaitTargetTile: lasttile is unavailable; next target request canceled.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelNextTarget`](ES-Runtime-Helpers-1#helper-144c9f8a441eb698): `bridge.CancelNextTarget()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetTile`](ES-Runtime-Helpers-0#helper-0272bb374f8ce9dc): `bridge.WaitTargetTile(tile[0], tile[1], tile[2], tile[3])`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](ES-Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetTile(InjectionValue selector)

        {

            string name = selector.Kind == InjectionValueKind.String

                ? (selector.String ?? string.Empty).Trim()

                : string.Empty;

            if (!name.Equals("lasttile", StringComparison.OrdinalIgnoreCase))

                throw new NativeSubrutineException("UO.WaitTargetTile(one argument) accepts only 'lasttile'.");



            int[] tile = bridge.LastTile() ?? Array.Empty<int>();

            if (tile.Length < 4)

            {

                SystemMessage("UO.WaitTargetTile: lasttile is unavailable; next target request canceled.");

                bridge.CancelNextTarget();

                return;

            }

            bridge.WaitTargetTile(tile[0], tile[1], tile[2], tile[3]);

            ticksTarget = Timer();

        }
```

<a name="uo-waittargettile-uowaittargettilex-y-z--uowaittargettileanyanyany"></a>
#### `UO.WaitTargetTile(x, y, z)` — `UO.WaitTargetTile(Any,Any,Any)`

**Parámetros:** `x` (Any), `y` (Any), `z` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetTile`](ES-Runtime-Helpers-C#helper-cbbadbdf9fb639ac).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetTile`](ES-Runtime-Helpers-A#helper-a9bda87af54bd258): `WaitTargetTile(new InjectionValue(0), x, y, z)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetTile(InjectionValue x, InjectionValue y, InjectionValue z)

            => WaitTargetTile(new InjectionValue(0), x, y, z);
```

<a name="uo-waittargettile-uowaittargettiletype-x-y-z--uowaittargettileanyanyanyany"></a>
#### `UO.WaitTargetTile(type, x, y, z)` — `UO.WaitTargetTile(Any,Any,Any,Any)`

**Parámetros:** `type` (Any), `x` (Any), `y` (Any), `z` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetTile`](ES-Runtime-Helpers-A#helper-a9bda87af54bd258).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetTile`](ES-Runtime-Helpers-0#helper-0272bb374f8ce9dc): `bridge.WaitTargetTile(ResolveType(type), NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(z))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](ES-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x)`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](ES-Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetTile(InjectionValue type, InjectionValue x, InjectionValue y, InjectionValue z)

        {

            bridge.WaitTargetTile(ResolveType(type), NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(z));

            ticksTarget = Timer();

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-waittargettype"></a>
## UO.WaitTargetType

[Українська](UO-Topic-targeting#uo-waittargettype) · [Русский](RU-UO-Topic-targeting#uo-waittargettype) · [English](EN-UO-Topic-targeting#uo-waittargettype) · [Deutsch](DE-UO-Topic-targeting#uo-waittargettype) · [Français](FR-UO-Topic-targeting#uo-waittargettype) · [Italiano](IT-UO-Topic-targeting#uo-waittargettype) · [Español](ES-UO-Topic-targeting#uo-waittargettype) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-waittargettype) · [日本語](JA-UO-Topic-targeting#uo-waittargettype) · [한국어](KO-UO-Topic-targeting#uo-waittargettype)

<a name="uo-waittargettype-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.WaitTargetType(object? @type);
void UO.WaitTargetType(object? @type, object? color);
```

Busca un elemento en graphic/hue y lo coloca en la cola del siguiente objetivo.

<a name="uo-waittargettype-parámetros"></a>
### Parámetros

- `type` - Gráfico/type int, cadena hexadecimal o conjunto denominado type. Este no es un elemento serial.
- `color` - Opcional int hue; predeterminado -1 - cualquier color.

<a name="uo-waittargettype-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="uo-waittargettype-comportamiento"></a>
### Comportamiento

- Alcance: Mochila con búsqueda recursiva. Bridge.FindType devuelve el serial encontrado; con serial>0 puente.WaitTargetObject se llama. Estos métodos no actualizan directamente el tiempo de ejecución TicksTarget.
- Sin elemento: mensaje y CancelNextTarget. La búsqueda puede cambiar el FindItem/FoundItems general; El comando no utiliza el elemento encontrado y no espera el cursor.

<a name="uo-waittargettype-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-waittargettype-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.WaitTargetType");
UO.WaitTargetType("0x0E21");
```

<a name="uo-waittargettype-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Busca un elemento en graphic/hue y lo coloca en la cola del siguiente objetivo.

```csharp
UO.WaitTargetType("0x0E21");
```

<a name="uo-waittargettype-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Alcance: Mochila con búsqueda recursiva. Bridge.FindType devuelve el serial encontrado; con serial>0 puente.WaitTargetObject se llama. Estos métodos no actualizan directamente el tiempo de ejecución TicksTarget.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.WaitTargetType("0x0E21", -1);
    return null;
}
```

<a name="uo-waittargettype-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Sin elemento: mensaje y CancelNextTarget. La búsqueda puede cambiar el FindItem/FoundItems general; El comando no utiliza el elemento encontrado y no espera el cursor.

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
        UO.WaitTargetType("0x0E21", -1);
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-waittargettype-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-waittargettype-uowaittargettypetype--uowaittargettypeany"></a>
#### `UO.WaitTargetType(type)` — `UO.WaitTargetType(Any)`

**Parámetros:** `type` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetType`](ES-Runtime-Helpers-0#helper-0ea55e88db2a87cd).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetType`](ES-Runtime-Helpers-4#helper-4cb2d937f897bccb): `WaitTargetType(ResolveType(type), -1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](ES-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetType(InjectionValue type) => WaitTargetType(ResolveType(type), -1);
```

<a name="uo-waittargettype-uowaittargettypetype-color--uowaittargettypeanyany"></a>
#### `UO.WaitTargetType(type, color)` — `UO.WaitTargetType(Any,Any)`

**Parámetros:** `type` (Any), `color` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetType`](ES-Runtime-Helpers-B#helper-b15f43fecd5b6920).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetType`](ES-Runtime-Helpers-4#helper-4cb2d937f897bccb): `WaitTargetType(ResolveType(type), NumberConversions.ToInt(color))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](ES-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetType(InjectionValue type, InjectionValue color)

            => WaitTargetType(ResolveType(type), NumberConversions.ToInt(color));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-waittargetxyz"></a>
## UO.WaitTargetXYZ

[Українська](UO-Topic-targeting#uo-waittargetxyz) · [Русский](RU-UO-Topic-targeting#uo-waittargetxyz) · [English](EN-UO-Topic-targeting#uo-waittargetxyz) · [Deutsch](DE-UO-Topic-targeting#uo-waittargetxyz) · [Français](FR-UO-Topic-targeting#uo-waittargetxyz) · [Italiano](IT-UO-Topic-targeting#uo-waittargetxyz) · [Español](ES-UO-Topic-targeting#uo-waittargetxyz) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-waittargetxyz) · [日本語](JA-UO-Topic-targeting#uo-waittargetxyz) · [한국어](KO-UO-Topic-targeting#uo-waittargetxyz)

<a name="uo-waittargetxyz-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.WaitTargetXYZ(object? x, object? y, object? z);
```

Prepara un objetivo de coordenadas con graphic=0 para la siguiente vista del servidor.

<a name="uo-waittargetxyz-parámetros"></a>
### Parámetros

- `x` — Coordenada mundial X en el mapa actual, 0...65535. Este no es un píxel de pantalla ni una coordenada de gump.
- `y` — Coordenada mundial Y en el mapa actual, 0...65535.
- `z` - Altura del punto de juego, para un objetivo de red use -128..127. Esto no es un piso ni una capa de equipo.

<a name="uo-waittargetxyz-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno. Llame en una línea separada; no lo utilice como true/false, serial o type. ¿Metadatos object? para formularios compatibles no cambia el resultado real void.

<a name="uo-waittargetxyz-comportamiento"></a>
### Comportamiento

- El equipo sólo prepara una respuesta: no utiliza el objeto, habilidad o hechizo en sí. El siguiente destino del servidor recibe el destino preparado al procesar la trama del cliente.
- Las llamadas consecutivas forman una cola de clientes común. Los objetos y los objetivos de coordenadas se procesan uno a la vez; Las ventanas de selección local ClientRequest*/Info/container no lo consumen.
- CancelWaitTarget borra la cola. TerminateAll lo limpia por completo; detener un procedimiento que aún se está ejecutando también invalida sus propias respuestas pendientes. Completar un procedimiento corto normalmente no cancela el objetivo preparado.
- Enviar una respuesta no garantiza la acción en el servidor: verifica el alcance, la accesibilidad del objeto, la visibilidad y las reglas de acción. Para controlar, use el resultado del juego e inicie sesión.

<a name="uo-waittargetxyz-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-waittargetxyz-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.WaitTargetXYZ");
UO.WaitTargetXYZ(1445, 1690, 0);
```

<a name="uo-waittargetxyz-1-especificar-un-punto-en-el-mundo---guión-directo"></a>
#### 1. Especificar un punto en el mundo - guión directo

**Parámetros y flujo de ejecución:**

- X=1445, Y=1690, Z=0. El gráfico es igual a 0.
- La respuesta se enviará cuando aparezca la vista de coordenadas del servidor.

```csharp
UO.WaitTargetXYZ(1445, 1690, 0);
```

<a name="uo-waittargetxyz-2-usar-punto-debajo-del-carácter---función-de-script"></a>
#### 2. Usar punto debajo del carácter - función de script

**Parámetros y flujo de ejecución:**

- X/Y/Z se leen desde tu propio personaje.
- Este es un objetivo de coordenadas, no un objetivo object en el serial del personaje. Para este último necesitas WaitTargetSelf.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var z = UO.GetZ();
    UO.WaitTargetXYZ(x, y, z);
    return null;
}
```

<a name="uo-waittargetxyz-3-preparar-punto-de-herramienta-clase-de-secuencia-de-comandos"></a>
#### 3. Preparar punto de herramienta: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Reemplace las coordenadas con el punto de extracción. UseType busca una pala type=0x0F39 de cualquier color en la mochila.
- Si no dispone de una herramienta adecuada, retire la preparación mediante CancelWaitTarget antes de pasar a otra acción.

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
        UO.CancelWaitTarget();
        UO.WaitTargetXYZ(1445, 1690, 0);
        UO.UseType(0x0F39, -1);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-waittargetxyz-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-waittargetxyz-uowaittargetxyzx-y-z--uowaittargetxyzanyanyany"></a>
#### `UO.WaitTargetXYZ(x, y, z)` — `UO.WaitTargetXYZ(Any,Any,Any)`

**Parámetros:** `x` (Any), `y` (Any), `z` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-C#helper-cef153fea5fceef5).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetTile`](ES-Runtime-Helpers-A#helper-a9bda87af54bd258): `WaitTargetTile(new InjectionValue(0), arguments[0], arguments[1], arguments[2])`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "waittargetxyz": WaitTargetTile(new InjectionValue(0), arguments[0], arguments[1], arguments[2]); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
