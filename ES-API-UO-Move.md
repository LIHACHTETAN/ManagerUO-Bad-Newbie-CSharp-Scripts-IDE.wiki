# UO.Move

[Українська](UO-Topic-movement#uo-move) · [Русский](RU-UO-Topic-movement#uo-move) · [English](EN-UO-Topic-movement#uo-move) · [Deutsch](DE-UO-Topic-movement#uo-move) · [Français](FR-UO-Topic-movement#uo-move) · [Italiano](IT-UO-Topic-movement#uo-move) · [Español](ES-UO-Topic-movement#uo-move) · [繁體中文](ZH-TW-UO-Topic-movement#uo-move) · [日本語](JA-UO-Topic-movement#uo-move) · [한국어](KO-UO-Topic-movement#uo-move)

<a name="uo-move-firmas-de-c"></a>
## Firmas de C#

```csharp
int UO.Move();
```

Consulta el desplazamiento actual del personaje en el mapa del cliente.

<a name="uo-move-parámetros"></a>
## Parámetros

No hay parámetros.

<a name="uo-move-valor-devuelto"></a>
## Valor devuelto

Devuelve un entero. `1` indica un paso hacia otra casilla. `0` indica que el personaje está quieto, gira en el sitio o espera el cálculo de la ruta.

En el editor de scripts, `UO.Move() == 1` equivale a `UO.Move() == true` y `UO.Move() == 0` equivale a `UO.Move() == false`.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

<a name="uo-move-comportamiento"></a>
## Comportamiento

- El comando solo lee el estado. Si el resultado es distinto de cero, se actualiza el temporizador compatible TicksAnim. Los pasos solicitados por el mouse/teclas también se cuentan mientras permanecen en la cola.
- Para detener la ruta automática, utilice MoverStop. MoveOff controla otros pasos del teclado.

<a name="uo-move-scripts-independientes-de-c"></a>
## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-move-ejemplo-sencillo"></a>
### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.Move();
UO.Print("Move: " + Convert.ToString(result));
```

<a name="uo-move-1-mostrar-estado---guión-directo"></a>
### 1. Mostrar estado - guión directo

**Parámetros y flujo de ejecución:**

- No hay argumentos.
- 0 no prueba que se haya logrado el objetivo: la ruta podría haberse cancelado.

```csharp
UO.Print("Movement active or queued: " + Convert.ToString(UO.Move()));
```

<a name="uo-move-2-esperar-limitadamente-hasta-que-se-detenga-función-de-script"></a>
### 2. Esperar limitadamente hasta que se detenga: función de script

**Parámetros y flujo de ejecución:**

- 100 espera más de 50 ms y establece el límite aproximado de 5 segundos.
- La realización de esta verificación no inicia ni detiene el movimiento.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var attempts = 0;
    while (Truth(UO.Move()) && Truth(attempts < 100))
    {
        await Delay(50);
        attempts = attempts + 1;
    }

    UO.Print("Still moving: " + Convert.ToString(UO.Move()));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-move-3-detener-ruta-activa---clase-de-script"></a>
### 3. Detener ruta activa - Clase de script

**Parámetros y flujo de ejecución:**

- Move() comprueba la actividad, MoverStop() elimina la ruta.
- El servidor aún puede confirmar los paquetes ya enviados.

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
        if (Truth(UO.Move()))
        {
            UO.MoverStop();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-move-implementación-del-comando"></a>
## Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-move-uomove--uomove"></a>
### `UO.Move()` — `UO.Move()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Move`](ES-Runtime-Helpers-1#helper-154b50b709d95991).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Move`](ES-Runtime-Helpers-5#helper-51e2f2df2f86bdb0): `bridge.Move()`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](ES-Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Move()

        {

            int result = bridge.Move();

            if (result != 0)

                ticksAnim = Timer();

            return result;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-moveoff"></a>
