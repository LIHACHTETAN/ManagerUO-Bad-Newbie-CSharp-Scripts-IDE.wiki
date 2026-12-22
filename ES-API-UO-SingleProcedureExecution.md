<a name="uo-singleprocedureexecution"></a>
# UO.SingleProcedureExecution

[Implementación del punto de entrada](ES-Runtime-Entry-Points#entry-uo-singleprocedureexecution)

[Українська](UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [English](EN-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [Русский](RU-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [Français](FR-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [Italiano](IT-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [Español](ES-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [日本語](JA-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [한국어](KO-UO-Topic-gameplay-settings#uo-singleprocedureexecution)

<a name="uo-singleprocedureexecution-signatures"></a>
## Firmas de C#

```csharp
bool UO.SingleProcedureExecution();
void UO.SingleProcedureExecution(bool value);
```

<a name="uo-singleprocedureexecution-purpose"></a>
## Finalidad

Leer sin argumentos; cambiar con un argumento — admisión de un solo procedimiento.

<a name="uo-singleprocedureexecution-parameters"></a>
## Parámetros

| Parámetro | Tipo | Significado |
| --- | --- | --- |
| `value` | `bool` | `true` activa la política indicada; `false` la desactiva. |

Sin parámetros. → getter.

<a name="uo-singleprocedureexecution-returns"></a>
## Valor devuelto

`bool` — El valor actual; leerlo no inicia una acción. El setter no devuelve un valor.

Valor inicial: `false`.

<a name="uo-singleprocedureexecution-ownership"></a>
## Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

Estas opciones de la API pertenecen al contexto de ejecución del script. Las tres casillas de la interfaz tienen sus propias [reglas de inicio de AutoLoad](ES-AutoLoad-and-Macros#autoload-launch-rules).

<a name="uo-singleprocedureexecution-behavior"></a>
## Comportamiento real

El gestor comprueba nuevas solicitudes de procedimientos. true rechaza la admisión mientras otro procedimiento está activo, pausado o deteniéndose; no termina ejecuciones existentes.

`ProcedureLaunchRequest.ExecutionState → RejectOverlappingProcedure / TryAddRunning`.

<a name="uo-singleprocedureexecution-examples"></a>
## Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
bool current = UO.SingleProcedureExecution();
UO.Print("SingleProcedureExecution: " + current);
```

```csharp
UO.SingleProcedureExecution(true);
int Square(int value) => value * value;
UO.Print("Ordinary C# call: " + Square(7));
UO.Print("Launch policy: " + UO.SingleProcedureExecution());
```

<a name="uo-singleprocedureexecution-chat"></a>
## En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,SingleProcedureExecution
,SingleProcedureExecution true
```

<a name="uo-singleprocedureexecution-related"></a>
## Órdenes relacionadas

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings)
