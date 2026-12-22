# Comandos UO 23

<a name="entry-api-uo-setrec"></a>

[Українська](UO-Commands-27#entry-api-uo-setrec) · [Русский](RU-UO-Commands-27#entry-api-uo-setrec) · [English](EN-UO-Commands-21#entry-api-uo-setrec) · [Deutsch](DE-UO-Commands-23#entry-api-uo-setrec) · [Français](FR-UO-Commands-23#entry-api-uo-setrec) · [Italiano](IT-UO-Commands-22#entry-api-uo-setrec) · [Español](ES-UO-Commands-23#entry-api-uo-setrec) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setrec) · [日本語](JA-UO-Commands-25#entry-api-uo-setrec) · [한국어](KO-UO-Commands-23#entry-api-uo-setrec)

<a name="entry-api-uo-setrec-uosetrec"></a>
## UO.SetRec

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-setrec-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.SetRec();
```

Prepara la grabación del siguiente comando heredado UO.

<a name="entry-api-uo-setrec-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-setrec-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="entry-api-uo-setrec-comportamiento"></a>
### Comportamiento

- ExecuteLegacyManualAlias borra el estado. RecordedAction y establece recordNextLegacyAction=true. La siguiente llamada al mismo despachador heredado, excepto SetRec/UseRec, serializa el nombre y los argumentos antes de ejecutar el comando y luego borra la bandera.
- Esto no registra todas las acciones del mouse, ningún captador UO ni eventos del servidor. Repite solo un comando de un despachador heredado compatible. El antiguo guardado se borra inmediatamente.
- El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado. Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.
- La entrada conserva los tipos de argumento int, double, string, recursive Array y void. Otros objetos se escriben como texto ToString; el objeto/identificador activo no se restaura cuando se repite.
- RecordedAction es el estado general del perfil, y recordNextLegacyAction/replayingLegacyAction son los campos privados de este InjectionApiUO. Sólo esta instancia registra su próxima llamada heredada. Otro script puede borrar o rehacer una escritura compartida, pero no consume el indicador de espera de escritura de esa instancia.
- Solo se registra SetRec(), estrictamente sin argumentos. Borra RecordedAction inmediatamente, por lo que permanezca() devuelve 0 antes de que esa instancia escriba una acción heredada posterior; Habilitar la espera de escritura no crea en sí una acción guardada. permanecer() solo lee y no consume el indicador de espera.

<a name="entry-api-uo-setrec-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-setrec-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.SetRec");
UO.SetRec();
```

<a name="entry-api-uo-setrec-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Prepara la grabación del siguiente comando heredado UO.

```csharp
UO.SetRec();
UO.Light(15);
```

<a name="entry-api-uo-setrec-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- ExecuteLegacyManualAlias borra el estado. RecordedAction y establece recordNextLegacyAction=true. La siguiente llamada al mismo despachador heredado, excepto SetRec/UseRec, serializa el nombre y los argumentos antes de ejecutar el comando y luego borra la bandera.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetRec();
    UO.Sound(0x0040);
    UO.UseRec();
    return null;
}
```

<a name="entry-api-uo-setrec-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Esto no registra todas las acciones del mouse, ningún captador UO ni eventos del servidor. Repite solo un comando de un despachador heredado compatible. El antiguo guardado se borra inmediatamente.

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
        UO.SetRec();
        UO.TextPrint("This is not a legacy recording route");
        UO.Light(15);
        UO.UseRec();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setrec-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-setrec-uosetrec--uosetrec"></a>
#### `UO.SetRec()` — `UO.SetRec()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-3#helper-3990a714d447d5bb).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "setrec":

                    state.RecordedAction = string.Empty;

                    recordNextLegacyAction = true;

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setreceivingcontainer"></a>

[Українська](UO-Commands-27#entry-api-uo-setreceivingcontainer) · [Русский](RU-UO-Commands-28#entry-api-uo-setreceivingcontainer) · [English](EN-UO-Commands-21#entry-api-uo-setreceivingcontainer) · [Deutsch](DE-UO-Commands-23#entry-api-uo-setreceivingcontainer) · [Français](FR-UO-Commands-23#entry-api-uo-setreceivingcontainer) · [Italiano](IT-UO-Commands-22#entry-api-uo-setreceivingcontainer) · [Español](ES-UO-Commands-23#entry-api-uo-setreceivingcontainer) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setreceivingcontainer) · [日本語](JA-UO-Commands-25#entry-api-uo-setreceivingcontainer) · [한국어](KO-UO-Commands-23#entry-api-uo-setreceivingcontainer)

<a name="entry-api-uo-setreceivingcontainer-uosetreceivingcontainer"></a>
## UO.SetReceivingContainer

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-setreceivingcontainer-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.SetReceivingContainer();
void UO.SetReceivingContainer(object? id);
```

Establece el contenedor receptor para el futuro Grab.

<a name="entry-api-uo-setreceivingcontainer-parámetros"></a>
### Parámetros

- `id` - Opcional serial/alias. "my"/"backpack" - mochila actual. El positivo ID se conserva sin verificación de existencia; 0/negativo/sin argumento borra la configuración.

<a name="entry-api-uo-setreceivingcontainer-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="entry-api-uo-setreceivingcontainer-comportamiento"></a>
### Comportamiento

- La cadena se resuelve GetObject, excepto el especial my/backpack. Puente.SetReceivingContainer asigna Estado.ReceivingContainer. El artículo no es transferido por esta llamada.
- Después de limpiar, Grab usa la mochila sin un propósito explícito. Un ID positivo por sí solo no confirma que el contenedor esté cargado o sea accesible para el servidor.
- El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado. Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

<a name="entry-api-uo-setreceivingcontainer-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-setreceivingcontainer-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.SetReceivingContainer");
UO.SetReceivingContainer();
```

<a name="entry-api-uo-setreceivingcontainer-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Establece el contenedor receptor para el futuro Grab.

```csharp
UO.SetReceivingContainer("backpack");
```

<a name="entry-api-uo-setreceivingcontainer-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- La cadena se resuelve GetObject, excepto el especial my/backpack. Puente.SetReceivingContainer asigna Estado.ReceivingContainer. El artículo no es transferido por esta llamada.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetReceivingContainer();
    return null;
}
```

<a name="entry-api-uo-setreceivingcontainer-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Después de limpiar, Grab usa la mochila sin un propósito explícito. Un ID positivo por sí solo no confirma que el contenedor esté cargado o sea accesible para el servidor.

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
        var bag = UO.GetSerial("lastcontainer");
        if (Truth(UO.IsContainer(bag)))
        {
            UO.SetReceivingContainer(bag);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setreceivingcontainer-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-setreceivingcontainer-uosetreceivingcontainer--uosetreceivingcontainer"></a>
#### `UO.SetReceivingContainer()` — `UO.SetReceivingContainer()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`](ES-Runtime-Helpers-8#helper-89796c5f99edc758).
- [`InjectionScript.Runtime.InjectionApiUO.UnsetReceivingContainer`](ES-Runtime-Helpers-6#helper-6e1579df57826268): `UnsetReceivingContainer()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void SetReceivingContainer() => UnsetReceivingContainer();
```

<a name="entry-api-uo-setreceivingcontainer-uosetreceivingcontainerid--uosetreceivingcontainerinteger"></a>
#### `UO.SetReceivingContainer(id)` — `UO.SetReceivingContainer(Integer)`

**Parámetros:** `id` (Integer/String)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`](ES-Runtime-Helpers-3#helper-3d8a5f52e74cacb2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UnsetReceivingContainer`](ES-Runtime-Helpers-7#helper-77f7bed12f84aed1): `bridge.UnsetReceivingContainer()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetReceivingContainer`](ES-Runtime-Helpers-D#helper-dea455047ce3c896): `bridge.SetReceivingContainer(id)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void SetReceivingContainer(int id)

        {

            if (id <= 0)

                bridge.UnsetReceivingContainer();

            else

                bridge.SetReceivingContainer(id);

        }
```

<a name="entry-api-uo-setreceivingcontainer-uosetreceivingcontainerid--uosetreceivingcontainerstring"></a>
#### `UO.SetReceivingContainer(id)` — `UO.SetReceivingContainer(String)`

**Parámetros:** `id` (Integer/String)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`](ES-Runtime-Helpers-9#helper-9e425a6d23b4daea).
- [`InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`](ES-Runtime-Helpers-3#helper-3d8a5f52e74cacb2): `SetReceivingContainer(bridge.Backpack)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ES-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](ES-Runtime-Helpers-8#helper-81fd871a61dae74c): `bridge.Backpack`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void SetReceivingContainer(string id)

        {

            string name = (id ?? string.Empty).Trim();

            if (name.Equals("my", StringComparison.OrdinalIgnoreCase)

                || name.Equals("backpack", StringComparison.OrdinalIgnoreCase))

            {

                SetReceivingContainer(bridge.Backpack);

                return;

            }

            SetReceivingContainer(GetObject(id));

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setrunmounttimer"></a>

<a name="entry-api-uo-setrunmounttimer-uosetrunmounttimer"></a>
## UO.SetRunMountTimer

[Українська](UO-Topic-movement-Part-2#uo-setrunmounttimer) · [Русский](RU-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [English](EN-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [Français](FR-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [Italiano](IT-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [Español](ES-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [日本語](JA-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [한국어](KO-UO-Topic-movement-Part-2#uo-setrunmounttimer)

<a name="entry-api-uo-setrunmounttimer-uo-setrunmounttimer-firmas-de-c"></a>
<a name="entry-api-uo-setrunmounttimer-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.SetRunMountTimer(object? value);
```

Establece el intervalo de pasos para correr a caballo. Úselo para reducir la velocidad intencionalmente o volver a la velocidad estándar. No puedes acelerar el movimiento más allá del tempo estándar con este comando.

<a name="entry-api-uo-setrunmounttimer-uo-setrunmounttimer-parámetros"></a>
<a name="entry-api-uo-setrunmounttimer-parámetros"></a>
### Parámetros

- `value`: número entero requerido de milisegundos. Rango 100..2000; los valores más pequeños, incluidos 0 y los negativos, aumentan a 100, los valores más grandes disminuyen a 2000.

<a name="entry-api-uo-setrunmounttimer-uo-setrunmounttimer-valor-devuelto"></a>
<a name="entry-api-uo-setrunmounttimer-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada. Para leer el espaciado aplicado, use UO.GetRunMountTimer(). Esto no es una confirmación del paso por parte del servidor.

<a name="entry-api-uo-setrunmounttimer-uo-setrunmounttimer-comportamiento"></a>
<a name="entry-api-uo-setrunmounttimer-comportamiento"></a>
### Comportamiento

- El ajuste se aplica al modo de conducción. El valor estándar y mínimo permitido es 100 ms; el límite superior es 2000 ms. Los otros tres modos tienen configuraciones separadas.
- Este es el intervalo de movimiento local del personaje, no el ping, FPS, el tiempo de espera de búsqueda de ruta o la duración medida del paso del servidor. Aumentar el número ralentiza el movimiento; disminuir por debajo del intervalo estándar no acelera el envío de paquetes.
- El equipo en sí no comienza a moverse, no se monta en la montura y no cambia el modo de caminar/correr. El modo se selecciona mientras se conduce; El cliente también tiene en cuenta el modo de velocidad y el vuelo especificados por el servidor.
- La configuración es general para el movimiento de este cliente: se puede utilizar mediante control manual, ruta de mapa y otros scripts. Cambiándolo temporalmente, mantiene el valor anterior y lo restablece después de la operación; no cambie un modo al mismo tiempo de varios procedimientos.
- Los pasos giratorios y desviados son diferentes de los movimientos normales. La confirmación del servidor, los retrasos en la comunicación y los obstáculos pueden aumentar el tiempo real. El cliente no envía una serie de pasos acelerados para ponerse al día con los fotogramas faltantes.
- El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado. Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

<a name="entry-api-uo-setrunmounttimer-uo-setrunmounttimer-scripts-independientes-de-c"></a>
<a name="entry-api-uo-setrunmounttimer-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-setrunmounttimer-uo-setrunmounttimer-ejemplo-sencillo"></a>
<a name="entry-api-uo-setrunmounttimer-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.SetRunMountTimer");
UO.SetRunMountTimer(100);
```

<a name="entry-api-uo-setrunmounttimer-uo-setrunmounttimer-1-restaurar-el-tempo-estándar---guión-directo"></a>
<a name="entry-api-uo-setrunmounttimer-1-restaurar-el-tempo-estándar---guión-directo"></a>
#### 1. Restaurar el tempo estándar - guión directo

**Parámetros y flujo de ejecución:**

- Valor=100 - milisegundos. La llamada establece un movimiento posterior, pero no inicia una ruta.

```csharp
UO.SetRunMountTimer(100);
```

<a name="entry-api-uo-setrunmounttimer-uo-setrunmounttimer-2-reducir-temporalmente-la-velocidad-de-una-solicitud-de-movimiento-función-de-script"></a>
<a name="entry-api-uo-setrunmounttimer-2-reducir-temporalmente-la-velocidad-de-una-solicitud-de-movimiento-función-de-script"></a>
#### 2. Reducir temporalmente la velocidad de una solicitud de movimiento: función de script

**Parámetros y flujo de ejecución:**

- Valor=200 agrega 100 ms al intervalo estándar. El cambio sólo se aplica a las carreras a caballo. Por ejemplo, seleccione una dirección libre.
- UO.Step obtiene Direction=2 y Running=true. El código 7 sólo puede significar girar; otros códigos no son true/false. `finally` restaura la configuración anterior en caso de apagado normal o manejo de errores.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var previous = UO.GetRunMountTimer();
    try
    {
        UO.SetRunMountTimer(200);
        var stepResult = UO.Step(2, true);
        if (Truth(stepResult != 7))
        {
            UO.Print("Step was not confirmed: " + Convert.ToString(stepResult));
        }
    }
    finally
    {
        UO.SetRunMountTimer(previous);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-setrunmounttimer-uo-setrunmounttimer-3-verifique-la-protección-contra-valores-demasiado-bajos-clase-de-secuencia-de-comandos"></a>
<a name="entry-api-uo-setrunmounttimer-3-verifique-la-protección-contra-valores-demasiado-bajos-clase-de-secuencia-de-comandos"></a>
#### 3. Verifique la protección contra valores demasiado bajos: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Después de que el Valor = 1 aplicado sea igual a 100. El ejemplo no mueve el carácter y restaura el espaciado original.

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
        var previous = UO.GetRunMountTimer();
        try
        {
            UO.SetRunMountTimer(1);
            var applied = UO.GetRunMountTimer();
            UO.Print("Applied delay, ms: " + Convert.ToString(applied));
        }
        finally
        {
            UO.SetRunMountTimer(previous);
        }

        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setrunmounttimer-uo-setrunmounttimer-implementación-del-comando"></a>
<a name="entry-api-uo-setrunmounttimer-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-setrunmounttimer-uo-setrunmounttimer-uosetrunmounttimervalue--uosetrunmounttimerany"></a>
<a name="entry-api-uo-setrunmounttimer-uosetrunmounttimervalue--uosetrunmounttimerany"></a>
#### `UO.SetRunMountTimer(value)` — `UO.SetRunMountTimer(Any)`

**Parámetros:** `value` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-9#helper-9c3305da89b5f235).
- [`InjectionScript.Runtime.InjectionApiUO.ClampMoveTimer`](ES-Runtime-Helpers-C#helper-c37e2908ba1bbb7a): `ClampMoveTimer(Arg(0), 100)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMovementTimers`](ES-Runtime-Helpers-5#helper-5ff537eb0063d9d2): `bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "setrunmounttimer":

                    state.RunMountTimer = ClampMoveTimer(Arg(0), 100);

                    bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer);

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-setrunmounttimer-uo-setrununmounttimer"></a>


<a name="entry-api-uo-setrununmounttimer"></a>

<a name="entry-api-uo-setrununmounttimer-uosetrununmounttimer"></a>
## UO.SetRunUnmountTimer

[Українська](UO-Topic-movement-Part-2#uo-setrununmounttimer) · [Русский](RU-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [English](EN-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [Français](FR-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [Italiano](IT-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [Español](ES-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [日本語](JA-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [한국어](KO-UO-Topic-movement-Part-2#uo-setrununmounttimer)

<a name="entry-api-uo-setrununmounttimer-uo-setrununmounttimer-firmas-de-c"></a>
<a name="entry-api-uo-setrununmounttimer-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.SetRunUnmountTimer(object? value);
```

Establece el intervalo de zancada al caminar. Úselo para reducir la velocidad intencionalmente o volver a la velocidad estándar. No puedes acelerar el movimiento más allá del tempo estándar con este comando.

<a name="entry-api-uo-setrununmounttimer-uo-setrununmounttimer-parámetros"></a>
<a name="entry-api-uo-setrununmounttimer-parámetros"></a>
### Parámetros

- `value`: número entero requerido de milisegundos. Rango 200..2000; los valores más pequeños, incluidos 0 y los negativos, aumentan a 200, los valores más grandes disminuyen a 2000.

<a name="entry-api-uo-setrununmounttimer-uo-setrununmounttimer-valor-devuelto"></a>
<a name="entry-api-uo-setrununmounttimer-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada. Para leer el espaciado aplicado, use UO.GetRunUnmountTimer(). Esto no es una confirmación del paso por parte del servidor.

<a name="entry-api-uo-setrununmounttimer-uo-setrununmounttimer-comportamiento"></a>
<a name="entry-api-uo-setrununmounttimer-comportamiento"></a>
### Comportamiento

- La configuración se aplica al modo caminar. El valor estándar y mínimo permitido es 200 ms; el límite superior es 2000 ms. Los otros tres modos tienen configuraciones separadas.
- Este es el intervalo de movimiento local del personaje, no el ping, FPS, el tiempo de espera de búsqueda de ruta o la duración medida del paso del servidor. Aumentar el número ralentiza el movimiento; disminuir por debajo del intervalo estándar no acelera el envío de paquetes.
- El equipo en sí no comienza a moverse, no se monta en la montura y no cambia el modo de caminar/correr. El modo se selecciona mientras se conduce; El cliente también tiene en cuenta el modo de velocidad y el vuelo especificados por el servidor.
- La configuración es general para el movimiento de este cliente: se puede utilizar mediante control manual, ruta de mapa y otros scripts. Cambiándolo temporalmente, mantiene el valor anterior y lo restablece después de la operación; no cambie un modo al mismo tiempo de varios procedimientos.
- Los pasos giratorios y desviados son diferentes de los movimientos normales. La confirmación del servidor, los retrasos en la comunicación y los obstáculos pueden aumentar el tiempo real. El cliente no envía una serie de pasos acelerados para ponerse al día con los fotogramas faltantes.
- El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado. Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

<a name="entry-api-uo-setrununmounttimer-uo-setrununmounttimer-scripts-independientes-de-c"></a>
<a name="entry-api-uo-setrununmounttimer-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-setrununmounttimer-uo-setrununmounttimer-ejemplo-sencillo"></a>
<a name="entry-api-uo-setrununmounttimer-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.SetRunUnmountTimer");
UO.SetRunUnmountTimer(200);
```

<a name="entry-api-uo-setrununmounttimer-uo-setrununmounttimer-1-restaurar-el-tempo-estándar---guión-directo"></a>
<a name="entry-api-uo-setrununmounttimer-1-restaurar-el-tempo-estándar---guión-directo"></a>
#### 1. Restaurar el tempo estándar - guión directo

**Parámetros y flujo de ejecución:**

- Valor=200 - milisegundos. La llamada establece un movimiento posterior, pero no inicia una ruta.

```csharp
UO.SetRunUnmountTimer(200);
```

<a name="entry-api-uo-setrununmounttimer-uo-setrununmounttimer-2-reducir-temporalmente-la-velocidad-de-una-solicitud-de-movimiento-función-de-script"></a>
<a name="entry-api-uo-setrununmounttimer-2-reducir-temporalmente-la-velocidad-de-una-solicitud-de-movimiento-función-de-script"></a>
#### 2. Reducir temporalmente la velocidad de una solicitud de movimiento: función de script

**Parámetros y flujo de ejecución:**

- Valor=300 agrega 100 ms al intervalo estándar. El cambio sólo se aplica a correr a pie. Por ejemplo, seleccione una dirección libre.
- UO.Step obtiene Direction=2 y Running=true. El código 7 sólo puede significar girar; otros códigos no son true/false. `finally` restaura la configuración anterior en caso de apagado normal o manejo de errores.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var previous = UO.GetRunUnMountTimer();
    try
    {
        UO.SetRunUnmountTimer(300);
        var stepResult = UO.Step(2, true);
        if (Truth(stepResult != 7))
        {
            UO.Print("Step was not confirmed: " + Convert.ToString(stepResult));
        }
    }
    finally
    {
        UO.SetRunUnmountTimer(previous);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-setrununmounttimer-uo-setrununmounttimer-3-verifique-la-protección-contra-valores-demasiado-bajos-clase-de-secuencia-de-comandos"></a>
<a name="entry-api-uo-setrununmounttimer-3-verifique-la-protección-contra-valores-demasiado-bajos-clase-de-secuencia-de-comandos"></a>
#### 3. Verifique la protección contra valores demasiado bajos: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Después de que el Valor = 1 aplicado sea igual a 200. El ejemplo no mueve el carácter y restaura el espaciado original.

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
        var previous = UO.GetRunUnMountTimer();
        try
        {
            UO.SetRunUnmountTimer(1);
            var applied = UO.GetRunUnMountTimer();
            UO.Print("Applied delay, ms: " + Convert.ToString(applied));
        }
        finally
        {
            UO.SetRunUnmountTimer(previous);
        }

        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setrununmounttimer-uo-setrununmounttimer-implementación-del-comando"></a>
<a name="entry-api-uo-setrununmounttimer-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-setrununmounttimer-uo-setrununmounttimer-uosetrununmounttimervalue--uosetrununmounttimerany"></a>
<a name="entry-api-uo-setrununmounttimer-uosetrununmounttimervalue--uosetrununmounttimerany"></a>
#### `UO.SetRunUnmountTimer(value)` — `UO.SetRunUnmountTimer(Any)`

**Parámetros:** `value` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-F#helper-f7bbd8d82fe16e41).
- [`InjectionScript.Runtime.InjectionApiUO.ClampMoveTimer`](ES-Runtime-Helpers-C#helper-c37e2908ba1bbb7a): `ClampMoveTimer(Arg(0), 200)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMovementTimers`](ES-Runtime-Helpers-5#helper-5ff537eb0063d9d2): `bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "setrununmounttimer":

                    state.RunUnmountTimer = ClampMoveTimer(Arg(0), 200);

                    bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer);

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-setrununmounttimer-uo-setwalkmounttimer"></a>


<a name="entry-api-uo-setscriptname"></a>

[Українська](UO-Commands-28#entry-api-uo-setscriptname) · [Русский](RU-UO-Commands-28#entry-api-uo-setscriptname) · [English](EN-UO-Commands-21#entry-api-uo-setscriptname) · [Deutsch](DE-UO-Commands-23#entry-api-uo-setscriptname) · [Français](FR-UO-Commands-23#entry-api-uo-setscriptname) · [Italiano](IT-UO-Commands-23#entry-api-uo-setscriptname) · [Español](ES-UO-Commands-23#entry-api-uo-setscriptname) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-setscriptname) · [日本語](JA-UO-Commands-25#entry-api-uo-setscriptname) · [한국어](KO-UO-Commands-23#entry-api-uo-setscriptname)

<a name="entry-api-uo-setscriptname-uosetscriptname"></a>
## UO.SetScriptName

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-setscriptname-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.SetScriptName(object? scriptIndex, object? value);
```

Cambia el nombre para mostrar de una ejecución activa. Ayuda a distinguir entre tareas en ejecución en la lista y a través de GetScriptName.

<a name="entry-api-uo-setscriptname-parámetros"></a>
### Parámetros

- `scriptIndex` - Obligatorio ScriptIndex - índice de lanzamiento actual: 0 significa el primero, luego 1, 2... Consíguelo a través de GetScriptsList; no es serial, el nombre del archivo y no el resultado StartScript. Un índice negativo/faltante no cambia nada.
- `value` - Valor requerido - nuevo nombre, convertido en una cadena. Se permiten espacios; también es aceptable una cadena vacía. Esta es la firma de la ejecución actual y no el nuevo nombre del archivo o procedimiento en el origen.

<a name="entry-api-uo-setscriptname-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno. No compares la llamada con true/1. Verifique la condición leyendo por separado GetScriptState; el resultado de dicha lectura es 0 (sin inicio), 1 (en funcionamiento), 2 (pausa).

<a name="entry-api-uo-setscriptname-comportamiento"></a>
### Comportamiento

- Funciona sólo con ejecuciones de la sesión actual. Una pestaña abierta sin ejecución no es un inicio activo. La detención no elimina el archivo original ni desconecta la conexión al servidor.
- Los índices son dinámicos: las posiciones pueden moverse después de que se completa otra ejecución. Múltiples llamadas API no son una operación atómica. Los ejemplos están diseñados para la ausencia de cambios paralelos en la lista; busque la ejecución deseada nuevamente antes de la acción y no almacene el índice a través de UO.Wait.

<a name="entry-api-uo-setscriptname-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-setscriptname-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

```csharp
for (int index = 0; index < UO.GetScriptsCount(); index++)
    if (UO.GetScriptName(index) == "Worker")
    { UO.SetScriptName(index, "Worker renamed"); break; }
```

<a name="entry-api-uo-setscriptname-1-dale-a-la-tarea-un-nombre-claro-guión-directo"></a>
#### 1. Dale a la tarea un nombre claro: guión directo

**Parámetros y flujo de ejecución:**

- MineOre se busca en ejecuciones activas, Minería es la nueva firma. Los nombres entre comillas son creados por el usuario y se pueden reemplazar.
- Los índices son dinámicos: las posiciones pueden moverse después de que se completa otra ejecución. Múltiples llamadas API no son una operación atómica. Los ejemplos están diseñados para la ausencia de cambios paralelos en la lista; busque la ejecución deseada nuevamente antes de la acción y no almacene el índice a través de UO.Wait.

```csharp
var index = FindNamedRun("MineOre");
if (Truth(index >= 0))
{
    UO.SetScriptName(index, "Mining");
}

dynamic FindNamedRun(dynamic wanted)
{
    var indices = UO.GetScriptsList();
    foreach (var index in indices)
    {
        if (Truth(UO.GetScriptName(index) == wanted))
        {
            return index;
        }
    }
    return -1;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-setscriptname-2-distinguir-entre-tareas-de-diferentes-archivos-función-de-script"></a>
#### 2. Distinguir entre tareas de diferentes archivos: función de script

**Parámetros y flujo de ejecución:**

- Reemplace wantedPath con su ruta absoluta. La firma del primer inicio activo de este archivo cambia, pero el archivo en el disco permanece en el mismo lugar.
- Los índices son dinámicos: las posiciones pueden moverse después de que se completa otra ejecución. Múltiples llamadas API no son una operación atómica. Los ejemplos están diseñados para la ausencia de cambios paralelos en la lista; busque la ejecución deseada nuevamente antes de la acción y no almacene el índice a través de UO.Wait.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var wantedPath = "D:/Game/AutoLoad/Scripts/Worker.csx";
    var index = FindFileRun(wantedPath);
    if (Truth(index >= 0))
    {
        UO.SetScriptName(index, "Worker A");
    }

    return null;
}

dynamic FindFileRun(dynamic wantedPath)
{
    var indices = UO.GetScriptsList();
    foreach (var index in indices)
    {
        if (Truth(Convert.ToString(ReplaceText(UO.GetScriptPath(index), Chr(92), "/")) == Convert.ToString(ReplaceText(wantedPath, Chr(92), "/"))))
        {
            return index;
        }
    }

    return -1;
}

string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
string ReplaceText(object? value, object? oldValue, object? newValue) => (Convert.ToString(value) ?? "").Replace(Convert.ToString(oldValue) ?? "", Convert.ToString(newValue) ?? "");
```

<a name="entry-api-uo-setscriptname-3-agregar-estado-a-la-firma-clase-de-secuencia-de-comandos"></a>
#### 3. Agregar estado a la firma: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- GetScriptState = 2 agrega el texto pausado al nombre. Esta es una firma única: no se actualiza automáticamente después de continuar y no controla la pausa en sí.
- Los índices son dinámicos: las posiciones pueden moverse después de que se completa otra ejecución. Múltiples llamadas API no son una operación atómica. Los ejemplos están diseñados para la ausencia de cambios paralelos en la lista; busque la ejecución deseada nuevamente antes de la acción y no almacene el índice a través de UO.Wait.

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
        var index = FindNamedRun("Mining");
        if (Truth(index >= 0))
        {
            var newName = "Mining";
            if (Truth(UO.GetScriptState(index) == 2))
            {
                newName = "Mining (paused)";
            }

            UO.SetScriptName(index, newName);
        }

        return null;
    }

    dynamic FindNamedRun(dynamic wanted)
    {
        var indices = UO.GetScriptsList();
        foreach (var index in indices)
        {
            if (Truth(UO.GetScriptName(index) == wanted))
            {
                return index;
            }
        }

        return -1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setscriptname-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-setscriptname-uosetscriptnamescriptindex-value--uosetscriptnameanyany"></a>
#### `UO.SetScriptName(scriptIndex, value)` — `UO.SetScriptName(Any,Any)`

**Parámetros:** `scriptIndex` (Any), `value` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-9#helper-9a2b91d921b5e9eb).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetScriptName`](ES-Runtime-Helpers-1#helper-1c5a38d2cc7b62ef): `bridge.SetScriptName(Arg(0), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "setscriptname": bridge.SetScriptName(Arg(0), Text(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setseason"></a>

[Українська](UO-Commands-28#entry-api-uo-setseason) · [Русский](RU-UO-Commands-28#entry-api-uo-setseason) · [English](EN-UO-Commands-21#entry-api-uo-setseason) · [Deutsch](DE-UO-Commands-23#entry-api-uo-setseason) · [Français](FR-UO-Commands-23#entry-api-uo-setseason) · [Italiano](IT-UO-Commands-23#entry-api-uo-setseason) · [Español](ES-UO-Commands-23#entry-api-uo-setseason) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-setseason) · [日本語](JA-UO-Commands-25#entry-api-uo-setseason) · [한국어](KO-UO-Commands-24#entry-api-uo-setseason)

<a name="entry-api-uo-setseason-uosetseason"></a>
## UO.SetSeason

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-setseason-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.SetSeason(object? season);
```

Cambia localmente la temporada mostrada.

<a name="entry-api-uo-setseason-parámetros"></a>
### Parámetros

- `season` — int: 0..4; los valores por debajo de 0/por encima de 4 se limitan al límite más cercano. El número corresponde a la enumeración Season del cliente.

<a name="entry-api-uo-setseason-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="entry-api-uo-setseason-comportamiento"></a>
### Comportamiento

- Puente.SetSeason llama a _world.ChangeSeason((Temporada)abrazadera(temporada,0,4), -1). Esta es una muestra del mundo del cliente y no una solicitud para cambiar la temporada del servidor.
- Los datos del servidor pueden volver a cambiar la temporada más adelante. El comando no cambia el mapa, el clima del servidor ni la fecha del calendario.

<a name="entry-api-uo-setseason-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-setseason-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.SetSeason");
UO.SetSeason(0);
```

<a name="entry-api-uo-setseason-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Cambia localmente la temporada mostrada.

```csharp
UO.SetSeason(0);
```

<a name="entry-api-uo-setseason-2-opción-explícita-función-de-script"></a>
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

<a name="entry-api-uo-setseason-3-función-auxiliar-completa-clase-de-script"></a>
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
<a name="entry-api-uo-setseason-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-setseason-uosetseasonseason--uosetseasonany"></a>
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


<a name="entry-api-uo-setshowz"></a>

[Українська](UO-Commands-28#entry-api-uo-setshowz) · [Русский](RU-UO-Commands-28#entry-api-uo-setshowz) · [English](EN-UO-Commands-21#entry-api-uo-setshowz) · [Deutsch](DE-UO-Commands-23#entry-api-uo-setshowz) · [Français](FR-UO-Commands-23#entry-api-uo-setshowz) · [Italiano](IT-UO-Commands-23#entry-api-uo-setshowz) · [Español](ES-UO-Commands-23#entry-api-uo-setshowz) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-setshowz) · [日本語](JA-UO-Commands-25#entry-api-uo-setshowz) · [한국어](KO-UO-Commands-24#entry-api-uo-setshowz)

<a name="entry-api-uo-setshowz-uosetshowz"></a>
## UO.SetShowZ

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-setshowz-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.SetShowZ(object? stateValue);
```

Cambia el indicador local showZ tiempo de ejecución.

<a name="entry-api-uo-setshowz-parámetros"></a>
### Parámetros

- `stateValue` - 0 se apaga; cualquier número entero distinto de cero incluye.

<a name="entry-api-uo-setshowz-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="entry-api-uo-setshowz-comportamiento"></a>
### Comportamiento

- Asigna showZ el valor de 0 o 1 después de NumberConversions.ToInt. Esta función en sí no cambia las coordenadas y no envía el paquete.
- Este es el almacenamiento de compatibilidad del tiempo de ejecución actual. No hay consumidores en el proyecto privado mulPath/showZ; el cambio no recarga los recursos ni cambia la visualización de la altura.

<a name="entry-api-uo-setshowz-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-setshowz-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.SetShowZ");
UO.SetShowZ(1);
```

<a name="entry-api-uo-setshowz-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Cambia el indicador local showZ tiempo de ejecución.

```csharp
UO.SetShowZ(1);
```

<a name="entry-api-uo-setshowz-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Asigna showZ el valor de 0 o 1 después de NumberConversions.ToInt. Esta función en sí no cambia las coordenadas y no envía el paquete.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetShowZ(0);
    return null;
}
```

<a name="entry-api-uo-setshowz-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Este es el almacenamiento de compatibilidad del tiempo de ejecución actual. No hay consumidores en el proyecto privado mulPath/showZ; el cambio no recarga los recursos ni cambia la visualización de la altura.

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
        ApplyValue(1);
        return null;
    }

    void ApplyValue(dynamic value)
    {
        UO.SetShowZ(value);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setshowz-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-setshowz-uosetshowzstatevalue--uosetshowzany"></a>
#### `UO.SetShowZ(stateValue)` — `UO.SetShowZ(Any)`

**Parámetros:** `stateValue` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.SetShowZ`](ES-Runtime-Helpers-0#helper-0001c359ff180853).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(stateValue)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void SetShowZ(InjectionValue stateValue) => showZ = NumberConversions.ToInt(stateValue) != 0 ? 1 : 0;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setsilentmode"></a>

[Українська](UO-Commands-28#entry-api-uo-setsilentmode) · [Русский](RU-UO-Commands-28#entry-api-uo-setsilentmode) · [English](EN-UO-Commands-21#entry-api-uo-setsilentmode) · [Deutsch](DE-UO-Commands-23#entry-api-uo-setsilentmode) · [Français](FR-UO-Commands-23#entry-api-uo-setsilentmode) · [Italiano](IT-UO-Commands-23#entry-api-uo-setsilentmode) · [Español](ES-UO-Commands-23#entry-api-uo-setsilentmode) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-setsilentmode) · [日本語](JA-UO-Commands-25#entry-api-uo-setsilentmode) · [한국어](KO-UO-Commands-24#entry-api-uo-setsilentmode)

<a name="entry-api-uo-setsilentmode-uosetsilentmode"></a>
## UO.SetSilentMode

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-setsilentmode-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.SetSilentMode(object? value);
```

Cambia el indicador local SilentMode tiempo de ejecución.

<a name="entry-api-uo-setsilentmode-parámetros"></a>
### Parámetros

- `value` - 0 se apaga; cualquier número entero distinto de cero incluye.

<a name="entry-api-uo-setsilentmode-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="entry-api-uo-setsilentmode-comportamiento"></a>
### Comportamiento

- Almacena SilentMode como 0/1. GumpLinesResult lee la bandera: con 0 los resultados no vacíos GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription se imprimen adicionalmente en una ventana de texto y se abren; con 1 se suprime esta visualización adicional. La matriz devuelta no cambia. Otros sonidos de Print y mensajes del servidor no se suprimen.
- El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado. Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

<a name="entry-api-uo-setsilentmode-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-setsilentmode-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.SetSilentMode");
UO.SetSilentMode(1);
```

<a name="entry-api-uo-setsilentmode-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Almacena SilentMode como 0/1. GumpLinesResult lee la bandera: con 0 los resultados no vacíos GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription se imprimen adicionalmente en una ventana de texto y se abren; con 1 se suprime esta visualización adicional. La matriz devuelta no cambia. Otros sonidos de Print y mensajes del servidor no se suprimen.

```csharp
UO.SetSilentMode(1);
```

<a name="entry-api-uo-setsilentmode-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Almacena SilentMode como 0/1. GumpLinesResult lee la bandera: con 0 los resultados no vacíos GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription se imprimen adicionalmente en una ventana de texto y se abren; con 1 se suprime esta visualización adicional. La matriz devuelta no cambia. Otros sonidos de Print y mensajes del servidor no se suprimen.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetSilentMode(0);
    return null;
}
```

<a name="entry-api-uo-setsilentmode-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Almacena SilentMode como 0/1. GumpLinesResult lee la bandera: con 0 los resultados no vacíos GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription se imprimen adicionalmente en una ventana de texto y se abren; con 1 se suprime esta visualización adicional. La matriz devuelta no cambia. Otros sonidos de Print y mensajes del servidor no se suprimen.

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
        ApplyValue(1);
        return null;
    }

    void ApplyValue(dynamic value)
    {
        UO.SetSilentMode(value);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setsilentmode-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-setsilentmode-uosetsilentmodevalue--uosetsilentmodeany"></a>
#### `UO.SetSilentMode(value)` — `UO.SetSilentMode(Any)`

**Parámetros:** `value` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-6#helper-647432a633a9e16d).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "setsilentmode": state.SilentMode = Arg(0) != 0 ? 1 : 0; return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setskilllockstate"></a>

[Українська](UO-Commands-28#entry-api-uo-setskilllockstate) · [Русский](RU-UO-Commands-28#entry-api-uo-setskilllockstate) · [English](EN-UO-Commands-22#entry-api-uo-setskilllockstate) · [Deutsch](DE-UO-Commands-23#entry-api-uo-setskilllockstate) · [Français](FR-UO-Commands-23#entry-api-uo-setskilllockstate) · [Italiano](IT-UO-Commands-23#entry-api-uo-setskilllockstate) · [Español](ES-UO-Commands-23#entry-api-uo-setskilllockstate) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-setskilllockstate) · [日本語](JA-UO-Commands-25#entry-api-uo-setskilllockstate) · [한국어](KO-UO-Commands-24#entry-api-uo-setskilllockstate)

<a name="entry-api-uo-setskilllockstate-uosetskilllockstate"></a>
## UO.SetSkillLockState

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-setskilllockstate-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.SetSkillLockState(object? skillName, object? skillState);
```

Solicita un cambio al modo de habilidad.

<a name="entry-api-uo-setskilllockstate-parámetros"></a>
### Parámetros

- `skillName` - Habilidad requerida: un nombre de los datos del cliente, como "Minería" o "Conocimiento de animales", o un índice decimal de 0 a Skills.Length−1, número o cadena. El caso del nombre no es importante, los espacios finales se eliminan y _ se reemplaza por un espacio. El índice no es el ID de la materia ni el índice de 1. Una cadena numérica siempre significa un índice.
- `skillState` — Modo obligatorio: 0 — aumentar, 1 — disminuir, 2 — bloquear. Estos son tres códigos, no bool; true/false no reemplazan los nombres de todos los modos.

<a name="entry-api-uo-setskilllockstate-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno. El resultado no puede utilizarse como éxito/fracaso ni compararse con true. La lectura posterior muestra el modelo local, no la confirmación del servidor.

<a name="entry-api-uo-setskilllockstate-comportamiento"></a>
### Comportamiento

- Una solicitud válida envía un paquete a través de GameActions e inmediatamente cambia el modo local. El servidor puede aplicar sus propias restricciones; No se garantizan aumentos en habilidades o estadísticas. La habilidad desconocida, el índice/modo no válido y el carácter faltante se ignoran sin un paquete.
- Habilidad requerida: un nombre de los datos del cliente, como "Minería" o "Conocimiento de animales", o un índice decimal de 0 a Skills.Length−1, número o cadena. El caso del nombre no es importante, los espacios finales se eliminan y _ se reemplaza por un espacio. El índice no es el ID del sujeto ni el índice de 1. Una cadena numérica siempre significa un índice.
- ExecuteClientApiCompatibility selecciona la rama de comando. El texto lee el selector de habilidades, Arg lee los números y modos numéricos. Un argumento no convertible puede fallar en la llamada con un error de conversión.

<a name="entry-api-uo-setskilllockstate-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-setskilllockstate-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.SetSkillLockState");
UO.SetSkillLockState("Mining", 2);
```

<a name="entry-api-uo-setskilllockstate-1-lectura-y-salida-guión-directo"></a>
#### 1. Lectura y salida: guión directo

**Parámetros y flujo de ejecución:**

- En el ejemplo, el selector y, al grabar, el modo se especifican explícitamente. La primera línea selecciona una habilidad por nombre o una característica por número. Print solo muestra el resultado.

```csharp
var selector = "Mining";
var mode = 2;
UO.SetSkillLockState(selector, mode);
UO.Print(Convert.ToString(UO.GetSkillLockState(selector)));
```

<a name="entry-api-uo-setskilllockstate-2-aplicar-en-condición-o-comparación---función-de-script"></a>
#### 2. Aplicar en condición o comparación - función de script

**Parámetros y flujo de ejecución:**

- El umbral 95.1 y los modos 0/1/2 se dan como ejemplo. −1 se marca antes de cambiar de modo. Después de escribir, sólo se lee la copia local; no está esperando que el servidor responda.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var selector = "Mining";
    var before = UO.GetSkillLockState(selector);
    if (Truth(before >= 0) && Truth(before <= 2))
    {
        UO.SetSkillLockState(selector, 0);
        UO.Print(Convert.ToString(UO.GetSkillLockState(selector)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-setskilllockstate-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Todo el código de ayuda se proporciona debajo de Principal. El selector selecciona una habilidad/característica, el modo establece el modo de grabación. ReadValue/ReadMode devuelve el número original; ApplyMode verifica los argumentos, realiza la acción y no devuelve ningún valor. UO.Wait(1000) en el ejemplo de lectura separa dos imágenes.

<a name="entry-api-uo-setskilllockstate-habilidades"></a>
### Habilidades

[Habilidades](ES-Skill-Catalog)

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
        ApplyMode("Mining", 2);
        return null;
    }

    void ApplyMode(dynamic selector, dynamic mode)
    {
        if (Truth(mode < 0) || Truth(mode > 2))
        {
            return;
        }

        if (Truth(UO.GetSkillLockState(selector) < 0))
        {
            return;
        }

        UO.SetSkillLockState(selector, mode);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setskilllockstate-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-setskilllockstate-uosetskilllockstateskillname-skillstate--uosetskilllockstateanyany"></a>
#### `UO.SetSkillLockState(skillName, skillState)` — `UO.SetSkillLockState(Any,Any)`

**Parámetros:** `skillName` (Any), `skillState` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-9#helper-9a257937f8dcf08e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetSkillLockState`](ES-Runtime-Helpers-E#helper-ed1b5b511a5836cd): `bridge.SetSkillLockState(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "setskilllockstate":

                case "skilllockstate": bridge.SetSkillLockState(Text(0), Arg(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setstatlockstate"></a>

[Українська](UO-Commands-28#entry-api-uo-setstatlockstate) · [Русский](RU-UO-Commands-28#entry-api-uo-setstatlockstate) · [English](EN-UO-Commands-22#entry-api-uo-setstatlockstate) · [Deutsch](DE-UO-Commands-23#entry-api-uo-setstatlockstate) · [Français](FR-UO-Commands-24#entry-api-uo-setstatlockstate) · [Italiano](IT-UO-Commands-23#entry-api-uo-setstatlockstate) · [Español](ES-UO-Commands-23#entry-api-uo-setstatlockstate) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-setstatlockstate) · [日本語](JA-UO-Commands-25#entry-api-uo-setstatlockstate) · [한국어](KO-UO-Commands-24#entry-api-uo-setstatlockstate)

<a name="entry-api-uo-setstatlockstate-uosetstatlockstate"></a>
## UO.SetStatLockState

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-setstatlockstate-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.SetStatLockState(object? statNum, object? statState);
```

Solicita un cambio al modo característico.

<a name="entry-api-uo-setstatlockstate-parámetros"></a>
### Parámetros

- `statNum` - Número de característica obligatoria: 0 - Convertir.ToString, 1 - DEX, 2 - INT. Este no es su valor actual ni el nombre de la cadena.
- `statState` — Modo obligatorio: 0 — aumentar, 1 — disminuir, 2 — bloquear. Estos son tres códigos, no bool; true/false no reemplazan los nombres de todos los modos.

<a name="entry-api-uo-setstatlockstate-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno. El resultado no puede utilizarse como éxito/fracaso ni compararse con true. La lectura posterior muestra el modelo local, no la confirmación del servidor.

<a name="entry-api-uo-setstatlockstate-comportamiento"></a>
### Comportamiento

- Una solicitud válida envía un paquete a través de GameActions e inmediatamente cambia el modo local. El servidor puede aplicar sus propias restricciones; No se garantizan aumentos en habilidades o estadísticas. La habilidad desconocida, el índice/modo no válido y el carácter faltante se ignoran sin un paquete.
- Número de característica obligatoria: 0 - Convertir.ToString, 1 - DEX, 2 - INT. Este no es su valor actual ni el nombre de la cadena.
- ExecuteClientApiCompatibility selecciona la rama de comando. El texto lee el selector de habilidades, Arg lee los números y modos numéricos. Un argumento no convertible puede fallar en la llamada con un error de conversión.

<a name="entry-api-uo-setstatlockstate-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-setstatlockstate-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.SetStatLockState");
UO.SetStatLockState(0, 2);
```

<a name="entry-api-uo-setstatlockstate-1-lectura-y-salida-guión-directo"></a>
#### 1. Lectura y salida: guión directo

**Parámetros y flujo de ejecución:**

- En el ejemplo, el selector y, al grabar, el modo se especifican explícitamente. La primera línea selecciona una habilidad por nombre o una característica por número. Print solo muestra el resultado.

```csharp
var selector = 0;
var mode = 2;
UO.SetStatLockState(selector, mode);
UO.Print(Convert.ToString(UO.GetStatLockState(selector)));
```

<a name="entry-api-uo-setstatlockstate-2-aplicar-en-condición-o-comparación---función-de-script"></a>
#### 2. Aplicar en condición o comparación - función de script

**Parámetros y flujo de ejecución:**

- El umbral 95.1 y los modos 0/1/2 se dan como ejemplo. −1 se marca antes de cambiar de modo. Después de escribir, sólo se lee la copia local; no está esperando que el servidor responda.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var selector = 0;
    var before = UO.GetStatLockState(selector);
    if (Truth(before >= 0) && Truth(before <= 2))
    {
        UO.SetStatLockState(selector, 0);
        UO.Print(Convert.ToString(UO.GetStatLockState(selector)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-setstatlockstate-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Todo el código de ayuda se proporciona debajo de Principal. El selector selecciona una habilidad/característica, el modo establece el modo de grabación. ReadValue/ReadMode devuelve el número original; ApplyMode verifica los argumentos, realiza la acción y no devuelve ningún valor. UO.Wait(1000) en el ejemplo de lectura separa dos imágenes.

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
        ApplyMode(0, 2);
        return null;
    }

    void ApplyMode(dynamic selector, dynamic mode)
    {
        if (Truth(mode < 0) || Truth(mode > 2))
        {
            return;
        }

        if (Truth(UO.GetStatLockState(selector) < 0))
        {
            return;
        }

        UO.SetStatLockState(selector, mode);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setstatlockstate-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-setstatlockstate-uosetstatlockstatestatnum-statstate--uosetstatlockstateanyany"></a>
#### `UO.SetStatLockState(statNum, statState)` — `UO.SetStatLockState(Any,Any)`

**Parámetros:** `statNum` (Any), `statState` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-A#helper-ab5aff54196d1699).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetStatLockState`](ES-Runtime-Helpers-0#helper-0ef80484f0dfc9e0): `bridge.SetStatLockState(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "setstatlockstate":

                case "setstatstate": bridge.SetStatLockState(Arg(0), Arg(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setstatstate"></a>

[Українська](UO-Commands-28#entry-api-uo-setstatstate) · [Русский](RU-UO-Commands-28#entry-api-uo-setstatstate) · [English](EN-UO-Commands-22#entry-api-uo-setstatstate) · [Deutsch](DE-UO-Commands-23#entry-api-uo-setstatstate) · [Français](FR-UO-Commands-24#entry-api-uo-setstatstate) · [Italiano](IT-UO-Commands-23#entry-api-uo-setstatstate) · [Español](ES-UO-Commands-23#entry-api-uo-setstatstate) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-setstatstate) · [日本語](JA-UO-Commands-25#entry-api-uo-setstatstate) · [한국어](KO-UO-Commands-24#entry-api-uo-setstatstate)

<a name="entry-api-uo-setstatstate-uosetstatstate"></a>
## UO.SetStatState

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-setstatstate-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.SetStatState(object? statNum, object? statState);
```

Solicita un cambio al modo característico.

<a name="entry-api-uo-setstatstate-parámetros"></a>
### Parámetros

- `statNum` - Número de característica obligatoria: 0 - Convertir.ToString, 1 - DEX, 2 - INT. Este no es su valor actual ni el nombre de la cadena.
- `statState` — Modo obligatorio: 0 — aumentar, 1 — disminuir, 2 — bloquear. Estos son tres códigos, no bool; true/false no reemplazan los nombres de todos los modos.

<a name="entry-api-uo-setstatstate-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno. El resultado no puede utilizarse como éxito/fracaso ni compararse con true. La lectura posterior muestra el modelo local, no la confirmación del servidor.

<a name="entry-api-uo-setstatstate-comportamiento"></a>
### Comportamiento

- Una solicitud válida envía un paquete a través de GameActions e inmediatamente cambia el modo local. El servidor puede aplicar sus propias restricciones; No se garantizan aumentos en habilidades o estadísticas. La habilidad desconocida, el índice/modo no válido y el carácter faltante se ignoran sin un paquete.
- Número de característica obligatoria: 0 - Convertir.ToString, 1 - DEX, 2 - INT. Este no es su valor actual ni el nombre de la cadena.
- ExecuteClientApiCompatibility selecciona la rama de comando. El texto lee el selector de habilidades, Arg lee los números y modos numéricos. Un argumento no convertible puede fallar en la llamada con un error de conversión.

<a name="entry-api-uo-setstatstate-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-setstatstate-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.SetStatState");
UO.SetStatState(0, 2);
```

<a name="entry-api-uo-setstatstate-1-lectura-y-salida-guión-directo"></a>
#### 1. Lectura y salida: guión directo

**Parámetros y flujo de ejecución:**

- En el ejemplo, el selector y, al grabar, el modo se especifican explícitamente. La primera línea selecciona una habilidad por nombre o una característica por número. Print solo muestra el resultado.

```csharp
var selector = 0;
var mode = 2;
UO.SetStatState(selector, mode);
UO.Print(Convert.ToString(UO.GetStatLockState(selector)));
```

<a name="entry-api-uo-setstatstate-2-aplicar-en-condición-o-comparación---función-de-script"></a>
#### 2. Aplicar en condición o comparación - función de script

**Parámetros y flujo de ejecución:**

- El umbral 95.1 y los modos 0/1/2 se dan como ejemplo. −1 se marca antes de cambiar de modo. Después de escribir, sólo se lee la copia local; no está esperando que el servidor responda.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var selector = 0;
    var before = UO.GetStatLockState(selector);
    if (Truth(before >= 0) && Truth(before <= 2))
    {
        UO.SetStatState(selector, 0);
        UO.Print(Convert.ToString(UO.GetStatLockState(selector)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-setstatstate-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Todo el código de ayuda se proporciona debajo de Principal. El selector selecciona una habilidad/característica, el modo establece el modo de grabación. ReadValue/ReadMode devuelve el número original; ApplyMode verifica los argumentos, realiza la acción y no devuelve ningún valor. UO.Wait(1000) en el ejemplo de lectura separa dos imágenes.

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
        ApplyMode(0, 2);
        return null;
    }

    void ApplyMode(dynamic selector, dynamic mode)
    {
        if (Truth(mode < 0) || Truth(mode > 2))
        {
            return;
        }

        if (Truth(UO.GetStatLockState(selector) < 0))
        {
            return;
        }

        UO.SetStatState(selector, mode);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setstatstate-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-setstatstate-uosetstatstatestatnum-statstate--uosetstatstateanyany"></a>
#### `UO.SetStatState(statNum, statState)` — `UO.SetStatState(Any,Any)`

**Parámetros:** `statNum` (Any), `statState` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-D#helper-d00762d3636a1d0e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetStatLockState`](ES-Runtime-Helpers-0#helper-0ef80484f0dfc9e0): `bridge.SetStatLockState(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "setstatlockstate":

                case "setstatstate": bridge.SetStatLockState(Arg(0), Arg(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setwalkmounttimer"></a>

<a name="entry-api-uo-setwalkmounttimer-uosetwalkmounttimer"></a>
## UO.SetWalkMountTimer

[Українська](UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [Русский](RU-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [English](EN-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [Français](FR-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [Italiano](IT-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [Español](ES-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [日本語](JA-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [한국어](KO-UO-Topic-movement-Part-2#uo-setwalkmounttimer)

<a name="entry-api-uo-setwalkmounttimer-uo-setwalkmounttimer-firmas-de-c"></a>
<a name="entry-api-uo-setwalkmounttimer-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.SetWalkMountTimer(object? value);
```

Establece el intervalo de pasos para caminar a caballo. Úselo para reducir la velocidad intencionalmente o volver a la velocidad estándar. No puedes acelerar el movimiento más allá del tempo estándar con este comando.

<a name="entry-api-uo-setwalkmounttimer-uo-setwalkmounttimer-parámetros"></a>
<a name="entry-api-uo-setwalkmounttimer-parámetros"></a>
### Parámetros

- `value`: número entero requerido de milisegundos. Rango 200..2000; los valores más pequeños, incluidos 0 y los negativos, aumentan a 200, los valores más grandes disminuyen a 2000.

<a name="entry-api-uo-setwalkmounttimer-uo-setwalkmounttimer-valor-devuelto"></a>
<a name="entry-api-uo-setwalkmounttimer-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada. Para leer el espaciado aplicado, use UO.GetWalkMountTimer(). Esto no es una confirmación del paso por parte del servidor.

<a name="entry-api-uo-setwalkmounttimer-uo-setwalkmounttimer-comportamiento"></a>
<a name="entry-api-uo-setwalkmounttimer-comportamiento"></a>
### Comportamiento

- El ajuste se aplica al modo de conducción. El valor estándar y mínimo permitido es 200 ms; el límite superior es 2000 ms. Los otros tres modos tienen configuraciones separadas.
- Este es el intervalo de movimiento local del personaje, no el ping, FPS, el tiempo de espera de búsqueda de ruta o la duración medida del paso del servidor. Aumentar el número ralentiza el movimiento; disminuir por debajo del intervalo estándar no acelera el envío de paquetes.
- El equipo en sí no comienza a moverse, no se monta en la montura y no cambia el modo de caminar/correr. El modo se selecciona mientras se conduce; El cliente también tiene en cuenta el modo de velocidad y el vuelo especificados por el servidor.
- La configuración es general para el movimiento de este cliente: se puede utilizar mediante control manual, ruta de mapa y otros scripts. Cambiándolo temporalmente, mantiene el valor anterior y lo restablece después de la operación; no cambie un modo al mismo tiempo de varios procedimientos.
- Los pasos giratorios y desviados son diferentes de los movimientos normales. La confirmación del servidor, los retrasos en la comunicación y los obstáculos pueden aumentar el tiempo real. El cliente no envía una serie de pasos acelerados para ponerse al día con los fotogramas faltantes.
- El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado. Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

<a name="entry-api-uo-setwalkmounttimer-uo-setwalkmounttimer-scripts-independientes-de-c"></a>
<a name="entry-api-uo-setwalkmounttimer-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-setwalkmounttimer-uo-setwalkmounttimer-ejemplo-sencillo"></a>
<a name="entry-api-uo-setwalkmounttimer-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.SetWalkMountTimer");
UO.SetWalkMountTimer(200);
```

<a name="entry-api-uo-setwalkmounttimer-uo-setwalkmounttimer-1-restaurar-el-tempo-estándar---guión-directo"></a>
<a name="entry-api-uo-setwalkmounttimer-1-restaurar-el-tempo-estándar---guión-directo"></a>
#### 1. Restaurar el tempo estándar - guión directo

**Parámetros y flujo de ejecución:**

- Valor=200 - milisegundos. La llamada establece un movimiento posterior, pero no inicia una ruta.

```csharp
UO.SetWalkMountTimer(200);
```

<a name="entry-api-uo-setwalkmounttimer-uo-setwalkmounttimer-2-reducir-temporalmente-la-velocidad-de-una-solicitud-de-movimiento-función-de-script"></a>
<a name="entry-api-uo-setwalkmounttimer-2-reducir-temporalmente-la-velocidad-de-una-solicitud-de-movimiento-función-de-script"></a>
#### 2. Reducir temporalmente la velocidad de una solicitud de movimiento: función de script

**Parámetros y flujo de ejecución:**

- Valor=300 agrega 100 ms al intervalo estándar. El cambio sólo aplica para paseos a caballo. Por ejemplo, seleccione una dirección libre.
- UO.Step obtiene Direction=2 y Running=false. El código 7 sólo puede significar girar; otros códigos no son true/false. `finally` restaura la configuración anterior en caso de apagado normal o manejo de errores.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var previous = UO.GetWalkMountTimer();
    try
    {
        UO.SetWalkMountTimer(300);
        var stepResult = UO.Step(2, false);
        if (Truth(stepResult != 7))
        {
            UO.Print("Step was not confirmed: " + Convert.ToString(stepResult));
        }
    }
    finally
    {
        UO.SetWalkMountTimer(previous);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-setwalkmounttimer-uo-setwalkmounttimer-3-verifique-la-protección-contra-valores-demasiado-bajos-clase-de-secuencia-de-comandos"></a>
<a name="entry-api-uo-setwalkmounttimer-3-verifique-la-protección-contra-valores-demasiado-bajos-clase-de-secuencia-de-comandos"></a>
#### 3. Verifique la protección contra valores demasiado bajos: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Después de que el Valor = 1 aplicado sea igual a 200. El ejemplo no mueve el carácter y restaura el espaciado original.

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
        var previous = UO.GetWalkMountTimer();
        try
        {
            UO.SetWalkMountTimer(1);
            var applied = UO.GetWalkMountTimer();
            UO.Print("Applied delay, ms: " + Convert.ToString(applied));
        }
        finally
        {
            UO.SetWalkMountTimer(previous);
        }

        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setwalkmounttimer-uo-setwalkmounttimer-implementación-del-comando"></a>
<a name="entry-api-uo-setwalkmounttimer-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-setwalkmounttimer-uo-setwalkmounttimer-uosetwalkmounttimervalue--uosetwalkmounttimerany"></a>
<a name="entry-api-uo-setwalkmounttimer-uosetwalkmounttimervalue--uosetwalkmounttimerany"></a>
#### `UO.SetWalkMountTimer(value)` — `UO.SetWalkMountTimer(Any)`

**Parámetros:** `value` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-A#helper-a0626f26deffd451).
- [`InjectionScript.Runtime.InjectionApiUO.ClampMoveTimer`](ES-Runtime-Helpers-C#helper-c37e2908ba1bbb7a): `ClampMoveTimer(Arg(0), 200)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMovementTimers`](ES-Runtime-Helpers-5#helper-5ff537eb0063d9d2): `bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "setwalkmounttimer":

                    state.WalkMountTimer = ClampMoveTimer(Arg(0), 200);

                    bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer);

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-setwalkmounttimer-uo-setwalkunmounttimer"></a>


<a name="entry-api-uo-setwalkunmounttimer"></a>

<a name="entry-api-uo-setwalkunmounttimer-uosetwalkunmounttimer"></a>
## UO.SetWalkUnmountTimer

[Українська](UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [Русский](RU-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [English](EN-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [Français](FR-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [Italiano](IT-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [Español](ES-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [日本語](JA-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [한국어](KO-UO-Topic-movement-Part-2#uo-setwalkunmounttimer)

<a name="entry-api-uo-setwalkunmounttimer-uo-setwalkunmounttimer-firmas-de-c"></a>
<a name="entry-api-uo-setwalkunmounttimer-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.SetWalkUnmountTimer(object? value);
```

Establece el intervalo de pasos para caminar. Úselo para reducir la velocidad intencionalmente o volver a la velocidad estándar. No puedes acelerar el movimiento más allá del tempo estándar con este comando.

<a name="entry-api-uo-setwalkunmounttimer-uo-setwalkunmounttimer-parámetros"></a>
<a name="entry-api-uo-setwalkunmounttimer-parámetros"></a>
### Parámetros

- `value`: número entero requerido de milisegundos. Rango 400..2000; los valores más pequeños, incluidos 0 y los negativos, aumentan a 400, los valores más grandes disminuyen a 2000.

<a name="entry-api-uo-setwalkunmounttimer-uo-setwalkunmounttimer-valor-devuelto"></a>
<a name="entry-api-uo-setwalkunmounttimer-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada. Para leer el espaciado aplicado, use UO.GetWalkUnmountTimer(). Esto no es una confirmación del paso por parte del servidor.

<a name="entry-api-uo-setwalkunmounttimer-uo-setwalkunmounttimer-comportamiento"></a>
<a name="entry-api-uo-setwalkunmounttimer-comportamiento"></a>
### Comportamiento

- La configuración se aplica al modo caminar. El valor estándar y mínimo permitido es 400 ms; el límite superior es 2000 ms. Los otros tres modos tienen configuraciones separadas.
- Este es el intervalo de movimiento local del personaje, no el ping, FPS, el tiempo de espera de búsqueda de ruta o la duración medida del paso del servidor. Aumentar el número ralentiza el movimiento; disminuir por debajo del intervalo estándar no acelera el envío de paquetes.
- El equipo en sí no comienza a moverse, no se monta en la montura y no cambia el modo de caminar/correr. El modo se selecciona mientras se conduce; El cliente también tiene en cuenta el modo de velocidad y el vuelo especificados por el servidor.
- La configuración es general para el movimiento de este cliente: se puede utilizar mediante control manual, ruta de mapa y otros scripts. Cambiándolo temporalmente, mantiene el valor anterior y lo restablece después de la operación; no cambie un modo al mismo tiempo de varios procedimientos.
- Los pasos giratorios y desviados son diferentes de los movimientos normales. La confirmación del servidor, los retrasos en la comunicación y los obstáculos pueden aumentar el tiempo real. El cliente no envía una serie de pasos acelerados para ponerse al día con los fotogramas faltantes.
- El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado. Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

<a name="entry-api-uo-setwalkunmounttimer-uo-setwalkunmounttimer-scripts-independientes-de-c"></a>
<a name="entry-api-uo-setwalkunmounttimer-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-setwalkunmounttimer-uo-setwalkunmounttimer-ejemplo-sencillo"></a>
<a name="entry-api-uo-setwalkunmounttimer-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.SetWalkUnmountTimer");
UO.SetWalkUnmountTimer(400);
```

<a name="entry-api-uo-setwalkunmounttimer-uo-setwalkunmounttimer-1-restaurar-el-tempo-estándar---guión-directo"></a>
<a name="entry-api-uo-setwalkunmounttimer-1-restaurar-el-tempo-estándar---guión-directo"></a>
#### 1. Restaurar el tempo estándar - guión directo

**Parámetros y flujo de ejecución:**

- Valor=400 - milisegundos. La llamada establece un movimiento posterior, pero no inicia una ruta.

```csharp
UO.SetWalkUnmountTimer(400);
```

<a name="entry-api-uo-setwalkunmounttimer-uo-setwalkunmounttimer-2-reducir-temporalmente-la-velocidad-de-una-solicitud-de-movimiento-función-de-script"></a>
<a name="entry-api-uo-setwalkunmounttimer-2-reducir-temporalmente-la-velocidad-de-una-solicitud-de-movimiento-función-de-script"></a>
#### 2. Reducir temporalmente la velocidad de una solicitud de movimiento: función de script

**Parámetros y flujo de ejecución:**

- Valor=500 agrega 100 ms al intervalo estándar. El cambio sólo aplica para caminar. Por ejemplo, seleccione una dirección libre.
- UO.Step obtiene Direction=2 y Running=false. El código 7 sólo puede significar girar; otros códigos no son true/false. `finally` restaura la configuración anterior en caso de apagado normal o manejo de errores.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var previous = UO.GetWalkUnmountTimer();
    try
    {
        UO.SetWalkUnmountTimer(500);
        var stepResult = UO.Step(2, false);
        if (Truth(stepResult != 7))
        {
            UO.Print("Step was not confirmed: " + Convert.ToString(stepResult));
        }
    }
    finally
    {
        UO.SetWalkUnmountTimer(previous);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-setwalkunmounttimer-uo-setwalkunmounttimer-3-verifique-la-protección-contra-valores-demasiado-bajos-clase-de-secuencia-de-comandos"></a>
<a name="entry-api-uo-setwalkunmounttimer-3-verifique-la-protección-contra-valores-demasiado-bajos-clase-de-secuencia-de-comandos"></a>
#### 3. Verifique la protección contra valores demasiado bajos: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Después de que el Valor = 1 aplicado sea igual a 400. El ejemplo no mueve el carácter y restaura el espaciado original.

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
        var previous = UO.GetWalkUnmountTimer();
        try
        {
            UO.SetWalkUnmountTimer(1);
            var applied = UO.GetWalkUnmountTimer();
            UO.Print("Applied delay, ms: " + Convert.ToString(applied));
        }
        finally
        {
            UO.SetWalkUnmountTimer(previous);
        }

        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setwalkunmounttimer-uo-setwalkunmounttimer-implementación-del-comando"></a>
<a name="entry-api-uo-setwalkunmounttimer-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-setwalkunmounttimer-uo-setwalkunmounttimer-uosetwalkunmounttimervalue--uosetwalkunmounttimerany"></a>
<a name="entry-api-uo-setwalkunmounttimer-uosetwalkunmounttimervalue--uosetwalkunmounttimerany"></a>
#### `UO.SetWalkUnmountTimer(value)` — `UO.SetWalkUnmountTimer(Any)`

**Parámetros:** `value` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-B#helper-b560dc2de798ee58).
- [`InjectionScript.Runtime.InjectionApiUO.ClampMoveTimer`](ES-Runtime-Helpers-C#helper-c37e2908ba1bbb7a): `ClampMoveTimer(Arg(0), 400)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMovementTimers`](ES-Runtime-Helpers-5#helper-5ff537eb0063d9d2): `bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "setwalkunmounttimer":

                    state.WalkUnmountTimer = ClampMoveTimer(Arg(0), 400);

                    bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer);

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-setwalkunmounttimer-uo-step"></a>


<a name="entry-api-uo-setwarmode"></a>

[Українська](UO-Commands-28#entry-api-uo-setwarmode) · [Русский](RU-UO-Commands-28#entry-api-uo-setwarmode) · [English](EN-UO-Commands-22#entry-api-uo-setwarmode) · [Deutsch](DE-UO-Commands-23#entry-api-uo-setwarmode) · [Français](FR-UO-Commands-24#entry-api-uo-setwarmode) · [Italiano](IT-UO-Commands-23#entry-api-uo-setwarmode) · [Español](ES-UO-Commands-23#entry-api-uo-setwarmode) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-setwarmode) · [日本語](JA-UO-Commands-25#entry-api-uo-setwarmode) · [한국어](KO-UO-Commands-24#entry-api-uo-setwarmode)

<a name="entry-api-uo-setwarmode-uosetwarmode"></a>
## UO.SetWarMode

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-setwarmode-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.SetWarMode(object? value);
```

Solicita el modo combate o pacífico del personaje.

<a name="entry-api-uo-setwarmode-parámetros"></a>
### Parámetros

- `value` - 0 - modo pacífico; cualquier número entero distinto de cero es el modo de combate.

<a name="entry-api-uo-setwarmode-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="entry-api-uo-setwarmode-comportamiento"></a>
### Comportamiento

- WarMode pasa el modo a GameActions.ToggleWarMode: 0 lo deshabilita, cualquier valor distinto de cero lo habilita. Sin Jugador no hay acción.
- Bridge envía la solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.

<a name="entry-api-uo-setwarmode-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-setwarmode-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.SetWarMode");
UO.SetWarMode(1);
```

<a name="entry-api-uo-setwarmode-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Solicita el modo combate o pacífico del personaje.

```csharp
UO.SetWarMode(1);
```

<a name="entry-api-uo-setwarmode-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- WarMode pasa el modo a GameActions.ToggleWarMode: 0 lo deshabilita, cualquier valor distinto de cero lo habilita. Sin Jugador no hay acción.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetWarMode(0);
    return null;
}
```

<a name="entry-api-uo-setwarmode-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Bridge envía la solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.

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
        ApplyMode(1);
        return null;
    }

    void ApplyMode(dynamic mode)
    {
        UO.SetWarMode(mode);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setwarmode-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-setwarmode-uosetwarmodevalue--uosetwarmodeany"></a>
#### `UO.SetWarMode(value)` — `UO.SetWarMode(Any)`

**Parámetros:** `value` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-6#helper-6ecae46e8bf2dcf7).
- [`InjectionScript.Runtime.InjectionApiUO.WarMode`](ES-Runtime-Helpers-5#helper-5d3d2d95f9f743bd): `WarMode(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "setwarmode": WarMode(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-sex"></a>

[Українська](UO-Commands-28#entry-api-uo-sex) · [Русский](RU-UO-Commands-28#entry-api-uo-sex) · [English](EN-UO-Commands-22#entry-api-uo-sex) · [Deutsch](DE-UO-Commands-23#entry-api-uo-sex) · [Français](FR-UO-Commands-24#entry-api-uo-sex) · [Italiano](IT-UO-Commands-23#entry-api-uo-sex) · [Español](ES-UO-Commands-23#entry-api-uo-sex) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-sex) · [日本語](JA-UO-Commands-25#entry-api-uo-sex) · [한국어](KO-UO-Commands-24#entry-api-uo-sex)

<a name="entry-api-uo-sex-uosex"></a>
## UO.Sex

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-sex-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.Sex();
```

Lee el código de género y raza del modelo del cliente.

<a name="entry-api-uo-sex-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-sex-valor-devuelto"></a>
### Valor devuelto

int - código compatible: 0=hombre humano, 1=mujer humana, 2=hombre elfo, 3=mujer elfo, 4=hombre gárgola, 5=mujer gárgola. Sin carácter también 0, así que verifique la disponibilidad de Exists(self). Esta no es una simple hembra bool.

<a name="entry-api-uo-sex-comportamiento"></a>
### Comportamiento

- Se leen los datos locales ya recibidos. La solicitud no abre el estado y no obliga al servidor a enviar una actualización. Después de la muerte, la transición del mapa o la eliminación de un objeto, los valores pueden cambiar entre dos llamadas.
- C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-sex-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-sex-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.Sex();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-sex-1-muestra-el-valor-actual-de-tu-personaje---script-directo"></a>
#### 1. Muestra el valor actual de tu personaje - script directo

**Parámetros y flujo de ejecución:**

- La llamada sin argumentos hace referencia a self. El código de género y raza se almacena en valor.
- Convertir.ToString convierte el número que se generará y no cambia el significado del resultado.

```csharp
var value = UO.Sex();
UO.Print("Sex: " + Convert.ToString(value));
```

<a name="entry-api-uo-sex-2-usar-valor-en-la-validación-de-la-aplicación-función-de-secuencia-de-comandos"></a>
#### 2. Usar valor en la validación de la aplicación: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- El valor se lee una vez sin ningún argumento. El código de género y raza se utiliza en el cálculo o condición que se muestra.
- Los umbrales numéricos son ejemplos de condiciones de script y no de límites de nuevos clientes. El campo almacena las unidades de servidor y las restricciones descritas anteriormente.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.Sex();
    if (Truth(value == 4) || Truth(value == 5))
    {
        UO.Print("Gargoyle sex/race code");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-sex-3-mira-el-cambio-en-un-segundo---clase-de-guión"></a>
#### 3. Mira el cambio en un segundo - clase de guión

**Parámetros y flujo de ejecución:**

- Ambas llamadas sin argumento leen su valor actual. UO.Wait(1000) da una pausa de milisegundos entre disparos.
- Se compara el cambio: género y código racial. Un ejemplo no cambia nada en el mundo y no espera sin cesar. Es posible que se pierdan los eventos ocurridos dentro de este segundo.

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
        var before = UO.Sex();
        await Delay(1000);
        var after = UO.Sex();
        if (Truth(before != after))
        {
            UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-sex-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-sex-uosex--uosex"></a>
#### `UO.Sex()` — `UO.Sex()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-A#helper-a943393601a7ed0b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Sex`](ES-Runtime-Helpers-1#helper-1d76d6b205b0b213): `bridge.Sex`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "sex": return new InjectionValue(bridge.Sex);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-shop"></a>

[Українська](UO-Commands-28#entry-api-uo-shop) · [Русский](RU-UO-Commands-28#entry-api-uo-shop) · [English](EN-UO-Commands-22#entry-api-uo-shop) · [Deutsch](DE-UO-Commands-23#entry-api-uo-shop) · [Français](FR-UO-Commands-24#entry-api-uo-shop) · [Italiano](IT-UO-Commands-23#entry-api-uo-shop) · [Español](ES-UO-Commands-23#entry-api-uo-shop) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-shop) · [日本語](JA-UO-Commands-25#entry-api-uo-shop) · [한국어](KO-UO-Commands-24#entry-api-uo-shop)

<a name="entry-api-uo-shop-uoshop"></a>
## UO.Shop

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-shop-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.Shop();
```

Imprime una lista local de líneas comerciales.

<a name="entry-api-uo-shop-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-shop-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="entry-api-uo-shop-comportamiento"></a>
### Comportamiento

- ExecuteLegacyManualAlias lee bridge.GetShopList y concatena las líneas mediante "|" para SystemMessage. El menú del vendedor no se abre, no se realiza compra/venta.
- Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.

<a name="entry-api-uo-shop-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-shop-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.Shop");
UO.Shop();
```

<a name="entry-api-uo-shop-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Imprime una lista local de líneas comerciales.

```csharp
UO.Shop();
```

<a name="entry-api-uo-shop-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- ExecuteLegacyManualAlias lee bridge.GetShopList y concatena las líneas mediante "|" para SystemMessage. El menú del vendedor no se abre, no se realiza compra/venta.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Shop();
    UO.Print(UO.GetArrayLength(UO.GetShopList()));
    return null;
}
```

<a name="entry-api-uo-shop-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.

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
        UO.Shop();
        UO.TextOpen();
        UO.TextPrint("Shop list was printed in the journal");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-shop-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-shop-uoshop--uoshop"></a>
#### `UO.Shop()` — `UO.Shop()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-4#helper-4d33b58c3cd2975f).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ES-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(string.Join(" | ", bridge.GetShopList()))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetShopList`](ES-Runtime-Helpers-B#helper-b861abcc841afd40): `bridge.GetShopList()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "shop": SystemMessage(string.Join(" | ", bridge.GetShopList())); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-showjournal"></a>

[Українська](UO-Commands-28#entry-api-uo-showjournal) · [Русский](RU-UO-Commands-28#entry-api-uo-showjournal) · [English](EN-UO-Commands-22#entry-api-uo-showjournal) · [Deutsch](DE-UO-Commands-23#entry-api-uo-showjournal) · [Français](FR-UO-Commands-24#entry-api-uo-showjournal) · [Italiano](IT-UO-Commands-23#entry-api-uo-showjournal) · [Español](ES-UO-Commands-23#entry-api-uo-showjournal) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-showjournal) · [日本語](JA-UO-Commands-25#entry-api-uo-showjournal) · [한국어](KO-UO-Commands-24#entry-api-uo-showjournal)

<a name="entry-api-uo-showjournal-uoshowjournal"></a>
## UO.ShowJournal

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-showjournal-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.ShowJournal();
```

Abre una ventana de registro de cliente local.

<a name="entry-api-uo-showjournal-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-showjournal-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="entry-api-uo-showjournal-comportamiento"></a>
### Comportamiento

- ShowJournal llama a GameActions.OpenJournal(_world). Los registros no se borran y el texto no se envía al servidor.
- Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.

<a name="entry-api-uo-showjournal-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-showjournal-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.ShowJournal");
UO.ShowJournal();
```

<a name="entry-api-uo-showjournal-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Abre una ventana de registro de cliente local.

```csharp
UO.ShowJournal();
```

<a name="entry-api-uo-showjournal-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- ShowJournal llama a GameActions.OpenJournal(_world). Los registros no se borran y el texto no se envía al servidor.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print("Journal example");
    UO.ShowJournal();
    return null;
}
```

<a name="entry-api-uo-showjournal-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.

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
        UO.ShowJournal();
        UO.Print(UO.LineCount());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-showjournal-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-showjournal-uoshowjournal--uoshowjournal"></a>
#### `UO.ShowJournal()` — `UO.ShowJournal()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-1#helper-1eba0520ab4ebf71).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShowJournal`](ES-Runtime-Helpers-B#helper-b1efd5ddca8003bd): `bridge.ShowJournal()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "showjournal": bridge.ShowJournal(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-shutdownwindows"></a>

[Українська](UO-Commands-28#entry-api-uo-shutdownwindows) · [Русский](RU-UO-Commands-28#entry-api-uo-shutdownwindows) · [English](EN-UO-Commands-22#entry-api-uo-shutdownwindows) · [Deutsch](DE-UO-Commands-23#entry-api-uo-shutdownwindows) · [Français](FR-UO-Commands-24#entry-api-uo-shutdownwindows) · [Italiano](IT-UO-Commands-23#entry-api-uo-shutdownwindows) · [Español](ES-UO-Commands-23#entry-api-uo-shutdownwindows) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-shutdownwindows) · [日本語](JA-UO-Commands-25#entry-api-uo-shutdownwindows) · [한국어](KO-UO-Commands-24#entry-api-uo-shutdownwindows)

<a name="entry-api-uo-shutdownwindows-uoshutdownwindows"></a>
## UO.ShutdownWindows

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-shutdownwindows-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.ShutdownWindows(object? state);
```

Siempre rechaza un intento de apagar Windows desde un script.

<a name="entry-api-uo-shutdownwindows-parámetros"></a>
### Parámetros

- `state`: el argumento heredado se almacena en la firma, pero no se utiliza: cualquier llamada se bloquea.

<a name="entry-api-uo-shutdownwindows-valor-devuelto"></a>
### Valor devuelto

No hay un resultado normal: NativeSubrutineException con el mensaje "el cierre de Windows está bloqueado intencionalmente: es posible que los scripts no cierren Windows".

<a name="entry-api-uo-shutdownwindows-comportamiento"></a>
### Comportamiento

- ExecuteLegacyManualAlias lanza una excepción inmediatamente. No se realiza ningún apagado, reinicio o inicio de un proceso externo.
- Los tres ejemplos muestran deliberadamente llamadas prohibidas y fallan cuando se ejecutan. No pueden utilizarse como condición para un cierre exitoso.

<a name="entry-api-uo-shutdownwindows-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-shutdownwindows-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

```csharp
try { UO.ShutdownWindows(0); }
catch (Exception error) { UO.Print(error.Message); }
```

<a name="entry-api-uo-shutdownwindows-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Siempre rechaza un intento de apagar Windows desde un script.

```csharp
UO.ShutdownWindows(0);
```

<a name="entry-api-uo-shutdownwindows-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- ExecuteLegacyManualAlias lanza una excepción inmediatamente. No se realiza ningún apagado, reinicio o inicio de un proceso externo.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ShutdownWindows(1);
    return null;
}
```

<a name="entry-api-uo-shutdownwindows-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Los tres ejemplos muestran deliberadamente llamadas prohibidas y fallan cuando se ejecutan. No pueden utilizarse como condición para un cierre exitoso.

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
        UO.Print("The next command is expected to fail");
        UO.ShutdownWindows(0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-shutdownwindows-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-shutdownwindows-uoshutdownwindowsstate--uoshutdownwindowsany"></a>
#### `UO.ShutdownWindows(state)` — `UO.ShutdownWindows(Any)`

**Parámetros:** `state` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-1#helper-1a75130fcbd459ed).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "shutdownwindows":

                    throw new NativeSubrutineException("shutdownwindows is intentionally blocked: scripts may not shut down Windows.");
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-skilllockstate"></a>

[Українська](UO-Commands-28#entry-api-uo-skilllockstate) · [Русский](RU-UO-Commands-28#entry-api-uo-skilllockstate) · [English](EN-UO-Commands-22#entry-api-uo-skilllockstate) · [Deutsch](DE-UO-Commands-23#entry-api-uo-skilllockstate) · [Français](FR-UO-Commands-24#entry-api-uo-skilllockstate) · [Italiano](IT-UO-Commands-23#entry-api-uo-skilllockstate) · [Español](ES-UO-Commands-23#entry-api-uo-skilllockstate) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-skilllockstate) · [日本語](JA-UO-Commands-26#entry-api-uo-skilllockstate) · [한국어](KO-UO-Commands-24#entry-api-uo-skilllockstate)

<a name="entry-api-uo-skilllockstate-uoskilllockstate"></a>
## UO.SkillLockState

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-skilllockstate-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.SkillLockState(object? skillName, object? skillState);
```

Solicita un cambio al modo de habilidad.

<a name="entry-api-uo-skilllockstate-parámetros"></a>
### Parámetros

- `skillName` - Habilidad requerida: un nombre de los datos del cliente, como "Minería" o "Conocimiento de animales", o un índice decimal de 0 a Skills.Length−1, número o cadena. El caso del nombre no es importante, los espacios finales se eliminan y _ se reemplaza por un espacio. El índice no es el ID de la materia ni el índice de 1. Una cadena numérica siempre significa un índice.
- `skillState` — Modo obligatorio: 0 — aumentar, 1 — disminuir, 2 — bloquear. Estos son tres códigos, no bool; true/false no reemplazan los nombres de todos los modos.

<a name="entry-api-uo-skilllockstate-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno. El resultado no puede utilizarse como éxito/fracaso ni compararse con true. La lectura posterior muestra el modelo local, no la confirmación del servidor.

<a name="entry-api-uo-skilllockstate-comportamiento"></a>
### Comportamiento

- Una solicitud válida envía un paquete a través de GameActions e inmediatamente cambia el modo local. El servidor puede aplicar sus propias restricciones; No se garantizan aumentos en habilidades o estadísticas. La habilidad desconocida, el índice/modo no válido y el carácter faltante se ignoran sin un paquete.
- Habilidad requerida: un nombre de los datos del cliente, como "Minería" o "Conocimiento de animales", o un índice decimal de 0 a Skills.Length−1, número o cadena. El caso del nombre no es importante, los espacios finales se eliminan y _ se reemplaza por un espacio. El índice no es el ID del sujeto ni el índice de 1. Una cadena numérica siempre significa un índice.
- ExecuteClientApiCompatibility selecciona la rama de comando. El texto lee el selector de habilidades, Arg lee los números y modos numéricos. Un argumento no convertible puede fallar en la llamada con un error de conversión.

<a name="entry-api-uo-skilllockstate-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-skilllockstate-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.SkillLockState");
UO.SkillLockState("Mining", 2);
```

<a name="entry-api-uo-skilllockstate-1-lectura-y-salida-guión-directo"></a>
#### 1. Lectura y salida: guión directo

**Parámetros y flujo de ejecución:**

- En el ejemplo, el selector y, al grabar, el modo se especifican explícitamente. La primera línea selecciona una habilidad por nombre o una característica por número. Print solo muestra el resultado.

```csharp
var selector = "Mining";
var mode = 2;
UO.SkillLockState(selector, mode);
UO.Print(Convert.ToString(UO.GetSkillLockState(selector)));
```

<a name="entry-api-uo-skilllockstate-2-aplicar-en-condición-o-comparación---función-de-script"></a>
#### 2. Aplicar en condición o comparación - función de script

**Parámetros y flujo de ejecución:**

- El umbral 95.1 y los modos 0/1/2 se dan como ejemplo. −1 se marca antes de cambiar de modo. Después de escribir, sólo se lee la copia local; no está esperando que el servidor responda.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var selector = "Mining";
    var before = UO.GetSkillLockState(selector);
    if (Truth(before >= 0) && Truth(before <= 2))
    {
        UO.SkillLockState(selector, 0);
        UO.Print(Convert.ToString(UO.GetSkillLockState(selector)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-skilllockstate-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Todo el código de ayuda se proporciona debajo de Principal. El selector selecciona una habilidad/característica, el modo establece el modo de grabación. ReadValue/ReadMode devuelve el número original; ApplyMode verifica los argumentos, realiza la acción y no devuelve ningún valor. UO.Wait(1000) en el ejemplo de lectura separa dos imágenes.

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
        ApplyMode("Mining", 2);
        return null;
    }

    void ApplyMode(dynamic selector, dynamic mode)
    {
        if (Truth(mode < 0) || Truth(mode > 2))
        {
            return;
        }

        if (Truth(UO.GetSkillLockState(selector) < 0))
        {
            return;
        }

        UO.SkillLockState(selector, mode);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-skilllockstate-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-skilllockstate-uoskilllockstateskillname-skillstate--uoskilllockstateanyany"></a>
#### `UO.SkillLockState(skillName, skillState)` — `UO.SkillLockState(Any,Any)`

**Parámetros:** `skillName` (Any), `skillState` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-A#helper-a6bbf283af267e7a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetSkillLockState`](ES-Runtime-Helpers-E#helper-ed1b5b511a5836cd): `bridge.SetSkillLockState(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "setskilllockstate":

                case "skilllockstate": bridge.SetSkillLockState(Text(0), Arg(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-skillval"></a>

[Українська](UO-Commands-28#entry-api-uo-skillval) · [Русский](RU-UO-Commands-28#entry-api-uo-skillval) · [English](EN-UO-Commands-22#entry-api-uo-skillval) · [Deutsch](DE-UO-Commands-23#entry-api-uo-skillval) · [Français](FR-UO-Commands-24#entry-api-uo-skillval) · [Italiano](IT-UO-Commands-23#entry-api-uo-skillval) · [Español](ES-UO-Commands-23#entry-api-uo-skillval) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-skillval) · [日本語](JA-UO-Commands-26#entry-api-uo-skillval) · [한국어](KO-UO-Commands-24#entry-api-uo-skillval)

<a name="entry-api-uo-skillval-uoskillval"></a>
## UO.SkillVal

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-skillval-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.SkillVal(object? skillName);
int UO.SkillVal(object? skill, object? variant);
```

Lee el valor heredado de una habilidad o su modo/crecimiento.

<a name="entry-api-uo-skillval-parámetros"></a>
### Parámetros

- `variant` - Opcional int: 0 - valor efectivo (predeterminado), 1 - valor base, 2 - aumento en el valor base desde la primera lectura de esta habilidad en tiempo de ejecución, 3 - modo de bloqueo.
- `skillName`: nombre del diccionario de tiempo de ejecución skillNameToSkillId, por ejemplo, "Minería". Las mayúsculas y minúsculas no son importantes, pero los espacios no se recortan y _ no se reemplaza. El texto numérico de esta función heredada no es un índice; El nombre desconocido muestra un mensaje y da 0.
- `skill`: nombre del diccionario de tiempo de ejecución skillNameToSkillId, por ejemplo, "Minería". Las mayúsculas y minúsculas no son importantes, pero los espacios no se recortan y _ no se reemplaza. El texto numérico de esta función heredada no es un índice; El nombre desconocido muestra un mensaje y da 0.

<a name="entry-api-uo-skillval-valor-devuelto"></a>
### Valor devuelto

int: opciones 0/1/2 - décimas de puntos de habilidad (951 = 95.1); opción 3 - modo 0/1/2 o -1 si no hay ningún jugador/habilidad. El nombre/variante desconocido da 0. La opción 2 puede ser negativa si la base es menor que el tiempo de ejecución de referencia guardado, incluso en ausencia de Player y base=0. Este no es bool.

<a name="entry-api-uo-skillval-comportamiento"></a>
### Comportamiento

- Antes de elegir la variante, se toma SkillBaseVal y, si la habilidad se lee por primera vez, se guarda la línea base. Por lo tanto, incluso leer variante=0/1/3 establece el punto de partida para el crecimiento futuro variante=2.
- Una variante incorrecta muestra un mensaje y muestra 0, pero es posible que la línea base ya se haya creado. Los valores GetSkillValue/GetSkillCurrentValue se miden con gafas double y tienen una escala diferente.

<a name="entry-api-uo-skillval-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-skillval-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.SkillVal("Mining");
UO.Print("SkillVal: " + Convert.ToString(result));
```

<a name="entry-api-uo-skillval-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Lee el valor heredado de una habilidad o su modo/crecimiento.

```csharp
UO.Print(UO.SkillVal("Mining"));
UO.Print(UO.SkillVal("Mining", 1));
```

<a name="entry-api-uo-skillval-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Antes de elegir la variante, se toma SkillBaseVal y, si la habilidad se lee por primera vez, se guarda la línea base. Por lo tanto, incluso leer variante=0/1/3 establece el punto de partida para el crecimiento futuro variante=2.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var baseline = UO.SkillVal("Mining", 2);
    UO.Wait(1000);
    UO.Print(UO.SkillVal("Mining", 2) - baseline);
    return null;
}
```

<a name="entry-api-uo-skillval-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Una variante incorrecta muestra un mensaje y muestra 0, pero es posible que la línea base ya se haya creado. Los valores GetSkillValue/GetSkillCurrentValue se miden con gafas double y tienen una escala diferente.

<a name="entry-api-uo-skillval-habilidades"></a>
### Habilidades

[Habilidades](ES-Skill-Catalog)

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
        var lockMode = UO.SkillVal("Mining", 3);
        if (Truth(lockMode == 2))
        {
            UO.Print("Skill locked");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-skillval-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-skillval-uoskillvalskillname--uoskillvalstring"></a>
#### `UO.SkillVal(skillName)` — `UO.SkillVal(String)`

**Parámetros:** `skillName` (String)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.SkillVal`](ES-Runtime-Helpers-C#helper-cd2c5ac597adcd0a).
- [`InjectionScript.Runtime.InjectionApiUO.SkillVal`](ES-Runtime-Helpers-F#helper-ffca0e5f05af8228): `SkillVal(skillName, 0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int SkillVal(string skillName) => SkillVal(skillName, 0);
```

<a name="entry-api-uo-skillval-uoskillvalskill-variant--uoskillvalanyany"></a>
#### `UO.SkillVal(skill, variant)` — `UO.SkillVal(Any,Any)`

**Parámetros:** `skill` (Any), `variant` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [SkillVal]`](ES-Runtime-Helpers-6#helper-6aed10a9d1f6aee8).
- [`InjectionScript.Runtime.InjectionApiUO.SkillVal`](ES-Runtime-Helpers-F#helper-ffca0e5f05af8228): `SkillVal(values[0].ToString(), NumberConversions.ToInt(values[1]))`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ES-Runtime-Helpers-6#helper-62aab63838058ca3): `values[0].ToString()`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(SkillVal(values[0].ToString(), NumberConversions.ToInt(values[1])))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-snap"></a>

[Українська](UO-Commands-28#entry-api-uo-snap) · [Русский](RU-UO-Commands-28#entry-api-uo-snap) · [English](EN-UO-Commands-22#entry-api-uo-snap) · [Deutsch](DE-UO-Commands-23#entry-api-uo-snap) · [Français](FR-UO-Commands-24#entry-api-uo-snap) · [Italiano](IT-UO-Commands-23#entry-api-uo-snap) · [Español](ES-UO-Commands-23#entry-api-uo-snap) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-snap) · [日本語](JA-UO-Commands-26#entry-api-uo-snap) · [한국어](KO-UO-Commands-24#entry-api-uo-snap)

<a name="entry-api-uo-snap-uosnap"></a>
## UO.Snap

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-snap-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.Snap();
int UO.Snap(object? name);
int UO.Snap(object? name, object? quality);
int UO.Snap(object? file, object? quality, object? includeUI);
```

Guarda una instantánea de la ventana gráfica del cliente.

<a name="entry-api-uo-snap-parámetros"></a>
### Parámetros

- `name`: nombre de archivo opcional. .jpg/.jpeg selecciona JPEG, otro/ninguno selecciona PNG. Se eliminan los directorios del nombre; Sólo se utiliza el nombre base.
- `file`: nombre de archivo opcional. .jpg/.jpeg selecciona JPEG, otro/ninguno selecciona PNG. Se eliminan los directorios del nombre; Sólo se utiliza el nombre base.
- `quality`: int opcional, por defecto es 100, limitado a 1...100. Afecta a JPEG; PNG no utiliza calidad con pérdida.
- `includeUI`: opcional bool, predeterminado true. false dibuja el mundo/la iluminación sin UI.

<a name="entry-api-uo-snap-valor-devuelto"></a>
### Valor devuelto

Indicador numérico int: 1 - archivo de imagen guardado, 0 - error de captura/escritura. Sin una ventana gráfica, RequireGameView arroja un error antes de TakeScreenshot.

<a name="entry-api-uo-snap-comportamiento"></a>
### Comportamiento

- TakeScreenshot escribe en ExecutablePath/Datos/Cliente/Capturas de pantalla, borra los caracteres de nombre no válidos, selecciona automáticamente el nombre por fecha si está vacío, agrega _2/_3 si hay un archivo existente. No se utiliza una ruta absoluta arbitraria.
- Con UI lee el backbuffer; sin UI crea RenderTarget2D y representa el mundo. JPEG fija temporalmente FNA_GRAPHICS_JPEG_SAVE_QUALITY con restauración; PNG SaveAsPng. Los errores dentro de TakeScreenshot se registran y se indican como 0.

<a name="entry-api-uo-snap-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-snap-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.Snap();
UO.Print("Snap: " + Convert.ToString(result));
```

<a name="entry-api-uo-snap-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Guarda una instantánea de la ventana gráfica del cliente.

```csharp
UO.Print(UO.Snap());
```

<a name="entry-api-uo-snap-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- TakeScreenshot escribe en ExecutablePath/Datos/Cliente/Capturas de pantalla, borra los caracteres de nombre no válidos, selecciona automáticamente el nombre por fecha si está vacío, agrega _2/_3 si hay un archivo existente. No se utiliza una ruta absoluta arbitraria.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.Snap("manual-example.jpg", 85));
    return null;
}
```

<a name="entry-api-uo-snap-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Con UI lee el backbuffer; sin UI crea RenderTarget2D y representa el mundo. JPEG fija temporalmente FNA_GRAPHICS_JPEG_SAVE_QUALITY con restauración; PNG SaveAsPng. Los errores dentro de TakeScreenshot se registran y se indican como 0.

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
        UO.Print(UO.Snap("manual-world.png", 100, false));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-snap-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-snap-uosnap--uosnap"></a>
#### `UO.Snap()` — `UO.Snap()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Snap`](ES-Runtime-Helpers-D#helper-dc807891033dd955).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Snap`](ES-Runtime-Helpers-2#helper-2a14269a99e31840): `bridge.Snap(null, 100, true)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Snap() => bridge.Snap(null, 100, true);
```

<a name="entry-api-uo-snap-uosnapname--uosnapstring"></a>
#### `UO.Snap(name)` — `UO.Snap(String)`

**Parámetros:** `name` (String)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Snap`](ES-Runtime-Helpers-D#helper-df92ca5d6a13eed2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Snap`](ES-Runtime-Helpers-2#helper-2a14269a99e31840): `bridge.Snap(name, 100, true)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Snap(string name) => bridge.Snap(name, 100, true);
```

<a name="entry-api-uo-snap-uosnapname-quality--uosnapstringinteger"></a>
#### `UO.Snap(name, quality)` — `UO.Snap(String,Integer)`

**Parámetros:** `name` (String), `quality` (Integer)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Snap`](ES-Runtime-Helpers-7#helper-73e809a5f83cd494).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Snap`](ES-Runtime-Helpers-2#helper-2a14269a99e31840): `bridge.Snap(name, Math.Max(1, Math.Min(100, quality)), true)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Snap(string name, int quality) => bridge.Snap(name, Math.Max(1, Math.Min(100, quality)), true);
```

<a name="entry-api-uo-snap-uosnapfile-quality-includeui--uosnapanyanyany"></a>
#### `UO.Snap(file, quality, includeUI)` — `UO.Snap(Any,Any,Any)`

**Parámetros:** `file` (Any), `quality` (Any), `includeUI` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Snap]`](ES-Runtime-Helpers-B#helper-bd5c7087ebd39f47).
- [`InjectionScript.Runtime.InjectionApiUO.Snap`](ES-Runtime-Helpers-7#helper-7a14a2c9e3eca7f4): `Snap(values[0].ToString(), NumberConversions.ToInt(values[1]), ToBoolean(values[2]))`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ES-Runtime-Helpers-6#helper-62aab63838058ca3): `values[0].ToString()`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](ES-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[2])`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(Snap(values[0].ToString(), NumberConversions.ToInt(values[1]), ToBoolean(values[2])))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-snoop"></a>

[Українська](UO-Commands-28#entry-api-uo-snoop) · [Русский](RU-UO-Commands-28#entry-api-uo-snoop) · [English](EN-UO-Commands-22#entry-api-uo-snoop) · [Deutsch](DE-UO-Commands-23#entry-api-uo-snoop) · [Français](FR-UO-Commands-24#entry-api-uo-snoop) · [Italiano](IT-UO-Commands-23#entry-api-uo-snoop) · [Español](ES-UO-Commands-23#entry-api-uo-snoop) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-snoop) · [日本語](JA-UO-Commands-26#entry-api-uo-snoop) · [한국어](KO-UO-Commands-24#entry-api-uo-snoop)

<a name="entry-api-uo-snoop-uosnoop"></a>
## UO.Snoop

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-snoop-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.Snoop();
void UO.Snoop(object? container);
```

Utiliza un contenedor/objeto y normalmente solicita que se abra.

<a name="entry-api-uo-snoop-parámetros"></a>
### Parámetros

- `container` - Opcional serial/alias. El valor predeterminado es puente.LastTarget. El comando no marca IsContainer ni afiliación.

<a name="entry-api-uo-snoop-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="entry-api-uo-snoop-comportamiento"></a>
### Comportamiento

- ExecuteLegacyManualAlias llama al puente.UseObject(Arg(0,puente.LastTarget)). Esta es una solicitud normal de clic double, no un algoritmo de cliente separado para la habilidad Snooping.
- Bridge envía la solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.

<a name="entry-api-uo-snoop-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-snoop-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.Snoop");
UO.Snoop();
```

<a name="entry-api-uo-snoop-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Utiliza un contenedor/objeto y normalmente solicita que se abra.

```csharp
UO.Snoop();
```

<a name="entry-api-uo-snoop-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- ExecuteLegacyManualAlias llama al puente.UseObject(Arg(0,puente.LastTarget)). Esta es una solicitud normal de clic double, no un algoritmo de cliente separado para la habilidad Snooping.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsContainer("lasttarget")))
    {
        UO.Snoop("lasttarget");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-snoop-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Bridge envía la solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.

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
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.Snoop(id);
            UO.Wait(500);
            UO.Print(UO.GetContent(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-snoop-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-snoop-uosnoop--uosnoop"></a>
#### `UO.Snoop()` — `UO.Snoop()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-1#helper-1cab56e6adce20d0).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](ES-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0, bridge.LastTarget))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ES-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](ES-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "snoop": bridge.UseObject(Arg(0, bridge.LastTarget)); break;
```

<a name="entry-api-uo-snoop-uosnoopcontainer--uosnoopany"></a>
#### `UO.Snoop(container)` — `UO.Snoop(Any)`

**Parámetros:** `container` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-1#helper-1cab56e6adce20d0).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](ES-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0, bridge.LastTarget))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ES-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](ES-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "snoop": bridge.UseObject(Arg(0, bridge.LastTarget)); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-sound"></a>

[Українська](UO-Commands-28#entry-api-uo-sound) · [Русский](RU-UO-Commands-28#entry-api-uo-sound) · [English](EN-UO-Commands-22#entry-api-uo-sound) · [Deutsch](DE-UO-Commands-23#entry-api-uo-sound) · [Français](FR-UO-Commands-24#entry-api-uo-sound) · [Italiano](IT-UO-Commands-23#entry-api-uo-sound) · [Español](ES-UO-Commands-23#entry-api-uo-sound) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-sound) · [日本語](JA-UO-Commands-26#entry-api-uo-sound) · [한국어](KO-UO-Commands-24#entry-api-uo-sound)

<a name="entry-api-uo-sound-uosound"></a>
## UO.Sound

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-sound-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.Sound(object? soundId);
```

Reproduce sonido en ID desde los recursos del cliente.

<a name="entry-api-uo-sound-parámetros"></a>
### Parámetros

- `soundId` - int ID sonido de recurso UO; ni el camino a WAV ni la duración.

<a name="entry-api-uo-sound-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="entry-api-uo-sound-comportamiento"></a>
### Comportamiento

- ExecuteLegacyManualAlias llama a bridge.PlaySound, donde RequireGameView("PlaySound").Audio.PlaySound(sound) se ejecuta en el hilo del juego.
- Requiere una ventana gráfica abierta con audio. Un error faltante GUI puede finalizar la llamada; Este comando void no devuelve el resultado de la reproducción. Para un archivo local, use PlayWav.

<a name="entry-api-uo-sound-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-sound-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.Sound");
UO.Sound(0x0040);
```

<a name="entry-api-uo-sound-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Reproduce sonido en ID desde los recursos del cliente.

```csharp
UO.Sound(0x0040);
```

<a name="entry-api-uo-sound-2-opción-explícita-función-de-script"></a>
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

<a name="entry-api-uo-sound-3-función-auxiliar-completa-clase-de-script"></a>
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
<a name="entry-api-uo-sound-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-sound-uosoundsoundid--uosoundany"></a>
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


<a name="entry-api-uo-specmove"></a>

[Українська](UO-Commands-28#entry-api-uo-specmove) · [Русский](RU-UO-Commands-28#entry-api-uo-specmove) · [English](EN-UO-Commands-22#entry-api-uo-specmove) · [Deutsch](DE-UO-Commands-23#entry-api-uo-specmove) · [Français](FR-UO-Commands-24#entry-api-uo-specmove) · [Italiano](IT-UO-Commands-23#entry-api-uo-specmove) · [Español](ES-UO-Commands-23#entry-api-uo-specmove) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-specmove) · [日本語](JA-UO-Commands-26#entry-api-uo-specmove) · [한국어](KO-UO-Commands-24#entry-api-uo-specmove)

<a name="entry-api-uo-specmove-uospecmove"></a>
## UO.Specmove

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-specmove-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.Specmove(object? direction);
void UO.Specmove(object? direction, object? running);
```

Envía una solicitud de un paso directamente al puente.

<a name="entry-api-uo-specmove-parámetros"></a>
### Parámetros

- `direction` — int; dirección & 7 daët 0..7 N,NE,E,SE,S,SW,W,NW.
- `running` - Indicador numérico opcional int: 0/none - caminar, distinto de cero - correr.

<a name="entry-api-uo-specmove-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="entry-api-uo-specmove-comportamiento"></a>
### Comportamiento

- ExecuteLegacyManualAlias llama al puente.Step(dirección & 7, ejecutando!= 0) y descarta todo el código de resultado 0/2/3/4/5/7; void regresa afuera. Este es un paso/giro, no una ruta. Se mantiene la espera dentro de Step a 10000 ms, pero el script no recibe un código de confirmación, falla o tiempo de espera.
- La rama no cumple las condiciones de tiempo de ejecución MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor de UO.Step. Bridge/Player.Walk y el servidor aún verifican el movimiento.
- QueueStep en la transmisión del juego verifica el jugador, la conexión, la dirección, la cola, el tempo y el tráfico local. Antes de Player.Walk, cada llamada registra por separado las generaciones Confirmar/Denegar de su secuencia y Walker; luego devuelve el resultado junto con esta instantánea. Step y pendiente StepControlled verifican solo este par almacenado, no los campos comunes de la siguiente solicitud; el jugador sustituto/Walker finaliza la espera con una negativa general. La confirmación de otro comando regular no confirma este paso. La rotación sin movimiento sigue siendo un caso aparte.

<a name="entry-api-uo-specmove-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-specmove-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.Specmove");
UO.Specmove(0);
```

<a name="entry-api-uo-specmove-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Envía una solicitud de un paso directamente al puente.

```csharp
UO.Specmove(0);
```

<a name="entry-api-uo-specmove-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- ExecuteLegacyManualAlias llama a bridge.Step(dirección&7,ejecutando!=0), luego descarta el 1/0 devuelto. Este es un paso, no un camino hacia una coordenada.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Specmove(2, 1);
    return null;
}
```

<a name="entry-api-uo-specmove-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- La rama no cumple las condiciones de tiempo de ejecución MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor de UO.Step. Bridge/Player.Walk y el servidor aún verifican el movimiento.

<a name="entry-api-uo-specmove-velocidad-de-conducción-estándar"></a>
### Velocidad de conducción estándar

Intervalo mínimo de paso: caminar - caminar 400 ms, correr 200 ms; montar a caballo - caminar 200 ms, correr 100 ms.

Estos son límites de cliente estándar, no configuraciones definidas automáticamente para su fragmento. La velocidad del servidor y los modos de vuelo se cuentan por separado. Los temporizadores de guiones pueden ralentizar el movimiento, pero no reducen estos límites.

Los pasos, las rutas, Follow, los controles del mouse/teclas y el mapa utilizan la cola compartida del personaje. Reemplazar la ruta, girar o ajustar la posición por parte del servidor no cancela la pausa restante después de la solicitud del paso. Después del retraso, no hay una ráfaga rápida para compensar los fotogramas perdidos. La espera de confirmación, los obstáculos y la mala comunicación pueden ralentizar el movimiento.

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
        var before = UO.GetX();
        UO.Specmove(2, 0);
        UO.Wait(500);
        UO.Print(UO.GetX() - before);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-specmove-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-specmove-uospecmovedirection--uospecmoveany"></a>
#### `UO.Specmove(direction)` — `UO.Specmove(Any)`

**Parámetros:** `direction` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-B#helper-b8c13070340c2688).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Step`](ES-Runtime-Helpers-C#helper-c70034395d6b6275): `bridge.Step(Arg(0) & 7, arguments.Length > 1 && Arg(1) != 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ES-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "specmove": bridge.Step(Arg(0) & 7, arguments.Length > 1 && Arg(1) != 0); break;
```

<a name="entry-api-uo-specmove-uospecmovedirection-running--uospecmoveanyany"></a>
#### `UO.Specmove(direction, running)` — `UO.Specmove(Any,Any)`

**Parámetros:** `direction` (Any), `running` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-B#helper-b8c13070340c2688).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Step`](ES-Runtime-Helpers-C#helper-c70034395d6b6275): `bridge.Step(Arg(0) & 7, arguments.Length > 1 && Arg(1) != 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ES-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "specmove": bridge.Step(Arg(0) & 7, arguments.Length > 1 && Arg(1) != 0); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-stam"></a>

[Українська](UO-Commands-28#entry-api-uo-stam) · [Русский](RU-UO-Commands-28#entry-api-uo-stam) · [English](EN-UO-Commands-22#entry-api-uo-stam) · [Deutsch](DE-UO-Commands-23#entry-api-uo-stam) · [Français](FR-UO-Commands-24#entry-api-uo-stam) · [Italiano](IT-UO-Commands-23#entry-api-uo-stam) · [Español](ES-UO-Commands-23#entry-api-uo-stam) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-stam) · [日本語](JA-UO-Commands-26#entry-api-uo-stam) · [한국어](KO-UO-Commands-24#entry-api-uo-stam)

<a name="entry-api-uo-stam-uostam"></a>
## UO.Stam

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-stam-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.Stam();
```

Lee la resistencia actual del modelo local.

<a name="entry-api-uo-stam-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-stam-valor-devuelto"></a>
### Valor devuelto

int es el valor del campo Stamina, no un porcentaje o bool. 0 puede ser un valor real o una indicación de datos faltantes. El máximo cero no se puede utilizar como divisor. Para el mobile de otra persona, es posible que se desconozcan los significados. HP/HitsMax puede contener una escala relativa del servidor en lugar de puntos exactos. HP=0 no prueba la muerte; hay Dead/IsDead para esto.

<a name="entry-api-uo-stam-comportamiento"></a>
### Comportamiento

- El comando no abre el estado y no solicita una actualización del servidor. El cliente sólo lee los datos ya cargados. No cambia características y no envía paquetes.
- El resultado es una lectura separada. El mundo puede cambiar entre Exists y el próximo desafío; varias consultas no forman una instantánea atómica.
- Al leer un objeto, World.Get rechaza el o IsDestroyed faltante y da como resultado 0. HP/HitsMax se leen de la Entidad, incluidos los elementos con estos campos; Mana/Stamina: solo para dispositivos móviles. Sin argumentos, lea self. La variante del mismo nombre sin parámetros no necesariamente tiene una variante con ID: ver firmas.
- La lectura sin argumentos también devuelve 0 para un jugador perdido o destruido. Esto se aplica a Mana/Stamina directo y sus máximos, no solo a los formularios a través de World.Get. Un personaje muerto presente puede conservar valores.

<a name="entry-api-uo-stam-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-stam-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.Stam();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-stam-1-imprime-el-valor-de-tu-personaje---guión-directo"></a>
#### 1. Imprime el valor de tu personaje - guión directo

**Parámetros y flujo de ejecución:**

- La llamada sin argumentos dice self. value almacena un número, Convert.ToString lo convierte solo para mensaje.

```csharp
var value = UO.Stam();
UO.Print("Stam: " + Convert.ToString(value));
```

<a name="entry-api-uo-stam-2-aplicar-valor-en-verificación-o-cálculo---función-de-script"></a>
#### 2. Aplicar valor en verificación o cálculo - función de script

**Parámetros y flujo de ejecución:**

- Se muestra el umbral o cálculo aplicado para este campo. Los números en la condición son configuraciones de ejemplo, no límites del servidor. Antes de dividir por el máximo se comprueba su positividad.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.Stam();
    if (Truth(value < 15))
    {
        UO.Print("Known stamina is below the movement threshold of 15");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-stam-3-función-auxiliar-completa-readvalue---clase-de-script"></a>
#### 3. Función auxiliar completa ReadValue - Clase de script

**Parámetros y flujo de ejecución:**

- Este nombre no tiene forma con ID. ReadValue sin parámetros lee self; las dos llamadas están separadas por UO.Wait(1000). La comparación de dos instantáneas puede pasar por alto cambios intermedios.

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
        var before = ReadValue();
        await Delay(1000);
        var after = ReadValue();
        UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        return null;
    }

    dynamic ReadValue()
    {
        return UO.Stam();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-stam-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-stam-uostam--uostam"></a>
#### `UO.Stam()` — `UO.Stam()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-C#helper-c9871fdc0f4a45d2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina`](ES-Runtime-Helpers-E#helper-eb1c328eaa78d880): `bridge.Stamina`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "stam": return new InjectionValue(bridge.Stamina);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-stamina"></a>

[Українська](UO-Commands-28#entry-api-uo-stamina) · [Русский](RU-UO-Commands-29#entry-api-uo-stamina) · [English](EN-UO-Commands-22#entry-api-uo-stamina) · [Deutsch](DE-UO-Commands-23#entry-api-uo-stamina) · [Français](FR-UO-Commands-24#entry-api-uo-stamina) · [Italiano](IT-UO-Commands-23#entry-api-uo-stamina) · [Español](ES-UO-Commands-23#entry-api-uo-stamina) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-stamina) · [日本語](JA-UO-Commands-26#entry-api-uo-stamina) · [한국어](KO-UO-Commands-24#entry-api-uo-stamina)

<a name="entry-api-uo-stamina-uostamina"></a>
## UO.Stamina

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-stamina-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.Stamina();
```

Lee la resistencia actual del modelo local.

<a name="entry-api-uo-stamina-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-stamina-valor-devuelto"></a>
### Valor devuelto

int es el valor del campo Stamina, no un porcentaje o bool. 0 puede ser un valor real o una indicación de datos faltantes. El máximo cero no se puede utilizar como divisor. Para el mobile de otra persona, es posible que se desconozcan los significados. HP/HitsMax puede contener una escala relativa del servidor en lugar de puntos exactos. HP=0 no prueba la muerte; hay Dead/IsDead para esto.

<a name="entry-api-uo-stamina-comportamiento"></a>
### Comportamiento

- El comando no abre el estado y no solicita una actualización del servidor. El cliente sólo lee los datos ya cargados. No cambia características y no envía paquetes.
- El resultado es una lectura separada. El mundo puede cambiar entre Exists y el próximo desafío; varias consultas no forman una instantánea atómica.
- Al leer un objeto, World.Get rechaza el o IsDestroyed faltante y da como resultado 0. HP/HitsMax se leen de la Entidad, incluidos los elementos con estos campos; Mana/Stamina: solo para dispositivos móviles. Sin argumentos, lea self. La variante del mismo nombre sin parámetros no necesariamente tiene una variante con ID: ver firmas.
- La lectura sin argumentos también devuelve 0 para un jugador perdido o destruido. Esto se aplica a Mana/Stamina directo y sus máximos, no solo a los formularios a través de World.Get. Un personaje muerto presente puede conservar valores.

<a name="entry-api-uo-stamina-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-stamina-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.Stamina();
UO.Print("Stamina: " + Convert.ToString(result));
```

<a name="entry-api-uo-stamina-1-imprime-el-valor-de-tu-personaje---guión-directo"></a>
#### 1. Imprime el valor de tu personaje - guión directo

**Parámetros y flujo de ejecución:**

- La llamada sin argumentos dice self. value almacena un número, Convert.ToString lo convierte solo para mensaje.

```csharp
var value = UO.Stamina();
UO.Print("Stamina: " + Convert.ToString(value));
```

<a name="entry-api-uo-stamina-2-aplicar-valor-en-verificación-o-cálculo---función-de-script"></a>
#### 2. Aplicar valor en verificación o cálculo - función de script

**Parámetros y flujo de ejecución:**

- Se muestra el umbral o cálculo aplicado para este campo. Los números en la condición son configuraciones de ejemplo, no límites del servidor. Antes de dividir por el máximo se comprueba su positividad.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.Stamina();
    if (Truth(value < 15))
    {
        UO.Print("Known stamina is below the movement threshold of 15");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-stamina-3-función-auxiliar-completa-readvalue---clase-de-script"></a>
#### 3. Función auxiliar completa ReadValue - Clase de script

**Parámetros y flujo de ejecución:**

- Este nombre no tiene forma con ID. ReadValue sin parámetros lee self; las dos llamadas están separadas por UO.Wait(1000). La comparación de dos instantáneas puede pasar por alto cambios intermedios.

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
        var before = ReadValue();
        await Delay(1000);
        var after = ReadValue();
        UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        return null;
    }

    dynamic ReadValue()
    {
        return UO.Stamina();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-stamina-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-stamina-uostamina--uostamina"></a>
#### `UO.Stamina()` — `UO.Stamina()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Stamina]`](ES-Runtime-Helpers-6#helper-6e3f4347ce17cca1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina`](ES-Runtime-Helpers-E#helper-eb1c328eaa78d880): `bridge.Stamina`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => bridge.Stamina
```

**Creación de API:** Estas funciones registran la API. No se ejecutan de nuevo en cada llamada al comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](ES-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-startscript"></a>

[Українська](UO-Commands-28#entry-api-uo-startscript) · [Русский](RU-UO-Commands-29#entry-api-uo-startscript) · [English](EN-UO-Commands-22#entry-api-uo-startscript) · [Deutsch](DE-UO-Commands-24#entry-api-uo-startscript) · [Français](FR-UO-Commands-24#entry-api-uo-startscript) · [Italiano](IT-UO-Commands-23#entry-api-uo-startscript) · [Español](ES-UO-Commands-23#entry-api-uo-startscript) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-startscript) · [日本語](JA-UO-Commands-26#entry-api-uo-startscript) · [한국어](KO-UO-Commands-24#entry-api-uo-startscript)

<a name="entry-api-uo-startscript-uostartscript"></a>
## UO.StartScript

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-startscript-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.StartScript(object? scriptPath);
```

<a name="entry-api-uo-startscript-parámetros"></a>
### Parámetros

<a name="entry-api-uo-startscript-valor-devuelto"></a>
### Valor devuelto

int: número de ejecuciones activas desde la ejecución aceptada; 65535 (0xFFFF) = error de inicio. Este no es el índice del nuevo script, ni es un bool, ni es el resultado de su finalización.

<a name="entry-api-uo-startscript-comportamiento"></a>
### Comportamiento

- Se tienen en cuenta los lanzamientos en ejecución y en pausa; Se excluyen aquellos completados y que hayan recibido una solicitud de cancelación. Un script en ejecución generalmente se tiene en cuenta a sí mismo. Simplemente cargar la pestaña IDE no se considera un inicio.
- Los índices son las posiciones actuales en orden de inicio. Iniciar/detener guiones puede cambiar de posición. Diferentes llamadas no forman una instantánea atómica común; Vuelva a leer la lista antes del siguiente comando de control.
- GetScriptsList da los índices, GetScriptsCount la cantidad, GetScriptState el código de tres estados. No sustituya uno por otro ni trate ningún resultado distinto de cero como el valor de true.

<a name="entry-api-uo-startscript-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-startscript-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.StartScript("Scripts/Worker.csx");
UO.Print("StartScript: " + Convert.ToString(result));
```

<a name="entry-api-uo-startscript-1-primera-convocatoria-y-resultado---guión-directo"></a>
#### 1. Primera convocatoria y resultado - guión directo

**Parámetros y flujo de ejecución:**

- Ejecute el script C# proporcionado. El número 0, donde se pasa, denota el índice; Los paréntesis vacíos significan que no hay argumentos. El texto Print es solo un mensaje de ejemplo.
- Antes de los ejemplos, cree por separado los archivos Worker.csx especificados. Una ruta no válida/inaccesible, una ruta principal inapropiada, un C# deshabilitado o una ejecución paralela deshabilitada resultarán en una falla. Si la ejecución anterior aún está detenida, es posible realizar un reintento retrasado; aceptar el inicio no significa completarlo. Es posible que finalice un breve guión antes de leer la cantidad devuelta.
- int: número de ejecuciones activas desde la ejecución aceptada; 65535 (0xFFFF) = error de inicio. Este no es el índice del nuevo script, ni es un bool, ni es el resultado de su finalización.
- Obligatorio ScriptPath es una cadena. La ruta relativa comienza en la carpeta AutoLoad de este cliente; El camino absoluto es aceptable. Encierre los caminos con espacios entre comillas. Necesita .csx con un código de nivel superior o un .cs/.csproj normal con un punto de entrada compatible C#.

```csharp
var count = UO.StartScript("Scripts/Worker.csx");
if (Truth(count==65535))
{
    UO.Print("launch failed");
}
else
{
    UO.Print("Active executions: " + Convert.ToString(count));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-startscript-2-uso-en-un-bucle-o-condición-función-de-script"></a>
#### 2. Uso en un bucle o condición: función de script

**Parámetros y flujo de ejecución:**

- Este es un ejemplo específico de uso compartido de comandos. La indexación de matrices comienza desde cero; Comprueba la longitud antes de manipularlo. UO.Wait(250), donde se usa, espera 250 milisegundos.
- Antes de los ejemplos, cree por separado los archivos Worker.csx especificados. Una ruta no válida/inaccesible, una ruta principal inapropiada, un C# deshabilitado o una ejecución paralela deshabilitada resultarán en una falla. Si la ejecución anterior aún está detenida, es posible realizar un reintento retrasado; aceptar el inicio no significa completarlo. Es posible que finalice un breve guión antes de leer la cantidad devuelta.
- int: número de ejecuciones activas desde la ejecución aceptada; 65535 (0xFFFF) = error de inicio. Este no es el índice del nuevo script, ni es un bool, ni es el resultado de su finalización.
- Obligatorio ScriptPath es una cadena. La ruta relativa comienza en la carpeta AutoLoad de este cliente; El camino absoluto es aceptable. Encierre los caminos con espacios entre comillas. Necesita .csx con un código de nivel superior o un .cs/.csproj normal con un punto de entrada compatible C#.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var count = UO.StartScript("Scripts/My Worker.csx");
    if (Truth(count != 65535))
    {
        var indices = UO.GetScriptsList();
        foreach (var index in indices)
        {
            UO.Print(Convert.ToString(index) + ": " + UO.GetScriptPath(index));
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-startscript-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Debajo de Main está la función completa. Sus parámetros y resultados se explican por separado del comando API que llama.
- TryStartCSharp compara el resultado con 65535 y devuelve true/false. No espera a que se complete y no convierte la cantidad en un índice.
- int: número de ejecuciones activas desde la ejecución aceptada; 65535 (0xFFFF) = error de inicio. Este no es el índice del nuevo script, ni es un bool, ni es el resultado de su finalización.
- Obligatorio ScriptPath es una cadena. La ruta relativa comienza en la carpeta AutoLoad de este cliente; El camino absoluto es aceptable. Encierre los caminos con espacios entre comillas. Necesita .csx con un código de nivel superior o un .cs/.csproj normal con un punto de entrada compatible C#.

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
        if (Truth(TryStartCSharp("Scripts/Worker.csx")))
        {
            UO.Print("launch accepted");
        }
        else
        {
            UO.Print("check file, Main and execution settings");
        }

        return null;
    }

    dynamic TryStartCSharp(dynamic fileName)
    {
        var count = UO.StartScript(fileName);
        return Truth(count != 65535);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-startscript-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-startscript-uostartscriptscriptpath--uostartscriptany"></a>
#### `UO.StartScript(scriptPath)` — `UO.StartScript(Any)`

**Parámetros:** `scriptPath` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-F#helper-f1b52d1eb691c526).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StartScript`](ES-Runtime-Helpers-6#helper-6daa5764082c0242): `bridge.StartScript(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "startscript": return new InjectionValue(bridge.StartScript(Text(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-stealthcnt"></a>

[Українська](UO-Commands-28#entry-api-uo-stealthcnt) · [Русский](RU-UO-Commands-29#entry-api-uo-stealthcnt) · [English](EN-UO-Commands-22#entry-api-uo-stealthcnt) · [Deutsch](DE-UO-Commands-24#entry-api-uo-stealthcnt) · [Français](FR-UO-Commands-24#entry-api-uo-stealthcnt) · [Italiano](IT-UO-Commands-23#entry-api-uo-stealthcnt) · [Español](ES-UO-Commands-23#entry-api-uo-stealthcnt) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-stealthcnt) · [日本語](JA-UO-Commands-26#entry-api-uo-stealthcnt) · [한국어](KO-UO-Commands-24#entry-api-uo-stealthcnt)

<a name="entry-api-uo-stealthcnt-uostealthcnt"></a>
## UO.StealthCnt

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-stealthcnt-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.StealthCnt();
```

Lee el contador de compensación de sigilo local del personaje.

<a name="entry-api-uo-stealthcnt-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-stealthcnt-valor-devuelto"></a>
### Valor devuelto

int es la suma acumulada max(abs(deltaX),abs(deltaY)) entre llamadas en IsHidden. Este no es un número garantizado de pasos sigilosos del servidor ni el límite restante.

<a name="entry-api-uo-stealthcnt-comportamiento"></a>
### Comportamiento

- Sin el Reproductor o cuando el Reproductor no está oculto, restablece el recuento=0 y guarda el X/Y actual (o -1). Cuando es sigiloso, se compara con el X/Y guardado anteriormente, agrega desplazamiento y actualiza las coordenadas.
- El contador cambia a medida que se lee. Se puede omitir el avance y retroceso entre llamadas; cambiar Z sin X/Y no aumenta el contador.

<a name="entry-api-uo-stealthcnt-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-stealthcnt-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.StealthCnt();
UO.Print("StealthCnt: " + Convert.ToString(result));
```

<a name="entry-api-uo-stealthcnt-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Lee el contador de compensación de sigilo local del personaje.

```csharp
UO.Print(UO.StealthCnt());
```

<a name="entry-api-uo-stealthcnt-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Sin el Reproductor o cuando el Reproductor no está oculto, restablece el recuento=0 y guarda el X/Y actual (o -1). Cuando es sigiloso, se compara con el X/Y guardado anteriormente, agrega desplazamiento y actualiza las coordenadas.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var before = UO.StealthCnt();
    UO.Wait(500);
    UO.Print(UO.StealthCnt() - before);
    return null;
}
```

<a name="entry-api-uo-stealthcnt-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- El contador cambia a medida que se lee. Se puede omitir el avance y retroceso entre llamadas; cambiar Z sin X/Y no aumenta el contador.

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
        if (Truth(UO.Hidden()))
        {
            UO.Print(UO.StealthCnt());
        }
        else
        {
            UO.Print(UO.StealthCnt());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-stealthcnt-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-stealthcnt-uostealthcnt--uostealthcnt"></a>
#### `UO.StealthCnt()` — `UO.StealthCnt()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.StealthCnt`](ES-Runtime-Helpers-2#helper-23e4362d84b102fd).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StealthCnt`](ES-Runtime-Helpers-3#helper-3943568c1fcaa32b): `bridge.StealthCnt()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int StealthCnt() => bridge.StealthCnt();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-step"></a>

<a name="entry-api-uo-step-uostep"></a>
## UO.Step

[Українська](UO-Topic-movement-Part-2#uo-step) · [Русский](RU-UO-Topic-movement-Part-2#uo-step) · [English](EN-UO-Topic-movement-Part-2#uo-step) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-step) · [Français](FR-UO-Topic-movement-Part-2#uo-step) · [Italiano](IT-UO-Topic-movement-Part-2#uo-step) · [Español](ES-UO-Topic-movement-Part-2#uo-step) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-step) · [日本語](JA-UO-Topic-movement-Part-2#uo-step) · [한국어](KO-UO-Topic-movement-Part-2#uo-step)

<a name="entry-api-uo-step-uo-step-firmas-de-c"></a>
<a name="entry-api-uo-step-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.Step(object? direction, object? running);
```

Solicita un solo paso/rotación y, si se envió un paso, espera la confirmación del servidor.

<a name="entry-api-uo-step-uo-step-parámetros"></a>
<a name="entry-api-uo-step-parámetros"></a>
### Parámetros

- `direction` — Dirección 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=O, 7=NW. La implementación aplica un bit a bit &7; utilice 0..7 para mayor claridad.
- `running` - true/1 - ejecutar solicitud, false/0 - paso. Persisten los retrasos en el movimiento del servidor; No es un multiplicador de velocidad.

<a name="entry-api-uo-step-uo-step-valor-devuelto"></a>
<a name="entry-api-uo-step-valor-devuelto"></a>
### Valor devuelto

int: 7 — se confirma el paso o sólo se realiza un giro; 5 — el servidor rechazó el paso; 4 — tiempo de espera agotado (hasta 10000 ms); 3 — paso bloqueado por el cliente; 2 — la cola está llena; 0 - fallo general, parada o resistencia insuficiente. No es true/false: por ejemplo, el código distinto de cero 5 significa falla.

<a name="entry-api-uo-step-uo-step-comportamiento"></a>
<a name="entry-api-uo-step-comportamiento"></a>
### Comportamiento

- Un equipo puede rotar al personaje primero; Esto no significa necesariamente pasar al siguiente cuadrado.
- Se tienen en cuenta moveCheckStamina, moveExitOnDisconnect y moveOpenDoor. La prohibición del servidor y la prohibición local son diferentes.
- No repita el comando en bucle sin analizar el resultado y UO.Wait: La cola de movimiento y la velocidad del servidor están limitadas.
- QueueStep en la transmisión del juego verifica el jugador, la conexión, la dirección, la cola, el tempo y el tráfico local. Antes de Player.Walk, cada llamada registra por separado las generaciones Confirmar/Denegar de su secuencia y Walker; luego devuelve el resultado junto con esta instantánea. Step y pendiente StepControlled verifican solo este par almacenado, no los campos comunes de la siguiente solicitud; el jugador sustituto/Walker finaliza la espera con una negativa general. La confirmación de otro comando regular no confirma este paso. La rotación sin movimiento sigue siendo un caso aparte.

<a name="entry-api-uo-step-uo-step-scripts-independientes-de-c"></a>
<a name="entry-api-uo-step-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-step-uo-step-ejemplo-sencillo"></a>
<a name="entry-api-uo-step-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.Step(2, false);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-step-uo-step-1-paso-al-este---guión-directo"></a>
<a name="entry-api-uo-step-1-paso-al-este---guión-directo"></a>
#### 1. Paso al este - Guión directo

**Parámetros y flujo de ejecución:**

- Direction=2 — E, Corriendo=false — paso.
- Se verifica el código exacto 7; Para confirmar el movimiento, compare X/Y antes y después.

```csharp
var result = UO.Step(2, false);
if (Truth(result == 7))
{
    UO.Print("Step accepted or turn completed");
}
else
{
    UO.Print("Movement status: " + Convert.ToString(result));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-step-uo-step-2-distinguir-rotación-de-traducción---función-de-script"></a>
<a name="entry-api-uo-step-2-distinguir-rotación-de-traducción---función-de-script"></a>
#### 2. Distinguir rotación de traducción - función de script

**Parámetros y flujo de ejecución:**

- Direction=0 - N. Las coordenadas se leen antes y después de la llamada.
- Es posible que se mantenga la posición sin cambios en caso de rotación o falla, por lo que el resultado se necesita por separado.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var result = UO.Step(0, false);
    if (Truth(UO.GetX() == x) && Truth(UO.GetY() == y))
    {
        UO.Print("Position unchanged; status=" + Convert.ToString(result));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-step-uo-step-3-manejar-la-falla-del-servidor-cuando-se-ejecuta-clase-de-script"></a>
<a name="entry-api-uo-step-3-manejar-la-falla-del-servidor-cuando-se-ejecuta-clase-de-script"></a>
#### 3. Manejar la falla del servidor cuando se ejecuta: clase de script

**Parámetros y flujo de ejecución:**

- Direction=4 — S, Running=true.
- Código 5: falla del servidor. UO.Wait=250 ms especifica una pausa para el script y no garantiza que el siguiente intento sea exitoso.

<a name="entry-api-uo-step-uo-step-velocidad-de-conducción-estándar"></a>
<a name="entry-api-uo-step-velocidad-de-conducción-estándar"></a>
### Velocidad de conducción estándar

Intervalo mínimo de paso: caminar - caminar 400 ms, correr 200 ms; montar a caballo - caminar 200 ms, correr 100 ms.

Estos son límites de cliente estándar, no configuraciones definidas automáticamente para su fragmento. La velocidad del servidor y los modos de vuelo se cuentan por separado. Los temporizadores de guiones pueden ralentizar el movimiento, pero no reducen estos límites.

Los pasos, las rutas, Follow, los controles del mouse/teclas y el mapa utilizan la cola compartida del personaje. Reemplazar la ruta, girar o ajustar la posición por parte del servidor no cancela la pausa restante después de la solicitud del paso. Después del retraso, no hay una ráfaga rápida para compensar los fotogramas perdidos. La espera de confirmación, los obstáculos y la mala comunicación pueden ralentizar el movimiento.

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
        var result = UO.Step(4, true);
        if (Truth(result == 5))
        {
            UO.Print("Server denied the step");
            await Delay(250);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-step-uo-step-implementación-del-comando"></a>
<a name="entry-api-uo-step-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-step-uo-step-uostepdirection-running--uostepanyany"></a>
<a name="entry-api-uo-step-uostepdirection-running--uostepanyany"></a>
#### `UO.Step(direction, running)` — `UO.Step(Any,Any)`

**Parámetros:** `direction` (Any), `running` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-8#helper-89f6b9c79991faa6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](ES-Runtime-Helpers-C#helper-c5014b34d35385e7): `bridge.IsOnline()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenDoor`](ES-Runtime-Helpers-D#helper-ddf8ee58689cc375): `bridge.OpenDoor()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Step`](ES-Runtime-Helpers-C#helper-c70034395d6b6275): `bridge.Step(Arg(0) & 7, Arg(1) != 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina`](ES-Runtime-Helpers-E#helper-eb1c328eaa78d880): `bridge.Stamina`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "step":

                    if (state.MoveExitOnDisconnect != 0 && bridge.IsOnline() == 0)

                        return new InjectionValue(0);

                    if (state.MoveCheckStamina > 0 && bridge.Stamina < state.MoveCheckStamina)

                        return new InjectionValue(0);

                    if (state.MoveOpenDoor != 0)

                        bridge.OpenDoor();

                    return new InjectionValue(bridge.Step(Arg(0) & 7, Arg(1) != 0));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-step-uo-stepq"></a>


