[Українська](UO-Topic-gameplay-settings) · [English](EN-UO-Topic-gameplay-settings) · [Русский](RU-UO-Topic-gameplay-settings) · [Deutsch](DE-UO-Topic-gameplay-settings) · [Français](FR-UO-Topic-gameplay-settings) · [Italiano](IT-UO-Topic-gameplay-settings) · [Español](ES-UO-Topic-gameplay-settings) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings) · [日本語](JA-UO-Topic-gameplay-settings) · [한국어](KO-UO-Topic-gameplay-settings)

# Estado de ejecución y ajustes del juego — 1

[Home](ES-Home) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings)

[1](ES-UO-Topic-gameplay-settings) · [2](ES-UO-Topic-gameplay-settings-Part-2) · [3](ES-UO-Topic-gameplay-settings-Part-3)

- [UO.AutoCloseDoorDelayMs](ES-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) — retraso del cierre de puertas.
- [UO.AutoCloseDoors](ES-UO-Topic-gameplay-settings#uo-autoclosedoors) — cierre de puertas detrás del jugador.
- [UO.AutoNavigateAroundObstacles](ES-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) — evasión de obstáculos para Step.
- [UO.ObstacleLookAhead](ES-UO-Topic-gameplay-settings#uo-obstaclelookahead) — comprobación anticipada de la ruta.
- [UO.ObstacleScanDistance](ES-UO-Topic-gameplay-settings#uo-obstaclescandistance) — presupuesto lateral de desvío.
- [UO.ViewRange](ES-UO-Topic-gameplay-settings#uo-viewrange) — alcance de visibilidad solicitado.
- [UO.IgnoreDistanceCheck](ES-UO-Topic-gameplay-settings#uo-ignoredistancecheck) — omisión del control local de distancia.
- [UO.IgnoreStaminaCheck](ES-UO-Topic-gameplay-settings#uo-ignorestaminacheck) — omisión del umbral local de resistencia.
- [UO.PauseScriptsOnDisconnect](ES-UO-Topic-gameplay-settings#uo-pausescriptsondisconnect) — pausa tras perder la conexión.
- [UO.SingleProcedureExecution](ES-UO-Topic-gameplay-settings#uo-singleprocedureexecution) — admisión de un solo procedimiento.
- [UO.SingleProcedurePerFile](ES-UO-Topic-gameplay-settings#uo-singleprocedureperfile) — ejecución secuencial de procedimientos de un archivo.

---

<a name="uo-autoclosedoordelayms"></a>
## UO.AutoCloseDoorDelayMs

[Українська](UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [English](EN-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [Русский](RU-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [Français](FR-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [Italiano](IT-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [Español](ES-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [日本語](JA-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [한국어](KO-UO-Topic-gameplay-settings#uo-autoclosedoordelayms)

<a name="uo-autoclosedoordelayms-signatures"></a>
### Firmas de C#

```csharp
int UO.AutoCloseDoorDelayMs();
void UO.AutoCloseDoorDelayMs(int value);
```

<a name="uo-autoclosedoordelayms-purpose"></a>
### Finalidad

Leer sin argumentos; cambiar con un argumento — retraso del cierre de puertas.

<a name="uo-autoclosedoordelayms-parameters"></a>
### Parámetros

| Parámetro | Tipo | Significado |
| --- | --- | --- |
| `value` | `int` | retraso del cierre de puertas. milisegundos. El valor se limita a 0…5000. |

Sin parámetros. → getter.

<a name="uo-autoclosedoordelayms-returns"></a>
### Valor devuelto

`int` — El valor actual; leerlo no inicia una acción. El setter no devuelve un valor.

Valor inicial: `0`.

<a name="uo-autoclosedoordelayms-ownership"></a>
### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

<a name="uo-autoclosedoordelayms-behavior"></a>
### Comportamiento real

El controlador recuerda una puerta atravesada y los ajustes de su propietario. Cierra solo una puerta observada abierta desde una posición alcanzable. Stop cancela acciones pendientes; el retraso no cambia las reglas del servidor.

`InjectionRuntimeState.AutoCloseDoorDelayMs → PendingAutoCloseDoor owner → PlayerMobile.TryCloseTrackedDoor`.

<a name="uo-autoclosedoordelayms-examples"></a>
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

<a name="uo-autoclosedoordelayms-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,AutoCloseDoorDelayMs
,AutoCloseDoorDelayMs 250
```

<a name="uo-autoclosedoordelayms-related"></a>
### Órdenes relacionadas

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings) · [UO.AutoCloseDoors](ES-UO-Topic-gameplay-settings#uo-autoclosedoors)

---

<a name="uo-autoclosedoors"></a>
## UO.AutoCloseDoors

[Українська](UO-Topic-gameplay-settings#uo-autoclosedoors) · [English](EN-UO-Topic-gameplay-settings#uo-autoclosedoors) · [Русский](RU-UO-Topic-gameplay-settings#uo-autoclosedoors) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-autoclosedoors) · [Français](FR-UO-Topic-gameplay-settings#uo-autoclosedoors) · [Italiano](IT-UO-Topic-gameplay-settings#uo-autoclosedoors) · [Español](ES-UO-Topic-gameplay-settings#uo-autoclosedoors) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-autoclosedoors) · [日本語](JA-UO-Topic-gameplay-settings#uo-autoclosedoors) · [한국어](KO-UO-Topic-gameplay-settings#uo-autoclosedoors)

<a name="uo-autoclosedoors-signatures"></a>
### Firmas de C#

```csharp
bool UO.AutoCloseDoors();
void UO.AutoCloseDoors(bool value);
```

<a name="uo-autoclosedoors-purpose"></a>
### Finalidad

Leer sin argumentos; cambiar con un argumento — cierre de puertas detrás del jugador.

<a name="uo-autoclosedoors-parameters"></a>
### Parámetros

| Parámetro | Tipo | Significado |
| --- | --- | --- |
| `value` | `bool` | `true` activa la política indicada; `false` la desactiva. |

Sin parámetros. → getter.

<a name="uo-autoclosedoors-returns"></a>
### Valor devuelto

`bool` — El valor actual; leerlo no inicia una acción. El setter no devuelve un valor.

Valor inicial: `false`.

<a name="uo-autoclosedoors-ownership"></a>
### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

<a name="uo-autoclosedoors-behavior"></a>
### Comportamiento real

El controlador recuerda una puerta atravesada y los ajustes de su propietario. Cierra solo una puerta observada abierta desde una posición alcanzable. Stop cancela acciones pendientes; el retraso no cambia las reglas del servidor.

`PlayerMobile.TrackDoorForAutoClose / UpdateTrackedDoorMovement / TryCloseTrackedDoor`.

<a name="uo-autoclosedoors-examples"></a>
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

<a name="uo-autoclosedoors-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,AutoCloseDoors
,AutoCloseDoors true
```

<a name="uo-autoclosedoors-related"></a>
### Órdenes relacionadas

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings) · [UO.AutoCloseDoorDelayMs](ES-UO-Topic-gameplay-settings#uo-autoclosedoordelayms)

---

<a name="uo-autonavigatearoundobstacles"></a>
## UO.AutoNavigateAroundObstacles

[Українська](UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [English](EN-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [Русский](RU-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [Français](FR-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [Italiano](IT-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [Español](ES-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [日本語](JA-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [한국어](KO-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles)

<a name="uo-autonavigatearoundobstacles-signatures"></a>
### Firmas de C#

```csharp
bool UO.AutoNavigateAroundObstacles();
void UO.AutoNavigateAroundObstacles(bool value);
```

<a name="uo-autonavigatearoundobstacles-purpose"></a>
### Finalidad

Leer sin argumentos; cambiar con un argumento — evasión de obstáculos para Step.

<a name="uo-autonavigatearoundobstacles-parameters"></a>
### Parámetros

| Parámetro | Tipo | Significado |
| --- | --- | --- |
| `value` | `bool` | `true` activa la política indicada; `false` la desactiva. |

Sin parámetros. → getter.

<a name="uo-autonavigatearoundobstacles-returns"></a>
### Valor devuelto

`bool` — El valor actual; leerlo no inicia una acción. El setter no devuelve un valor.

Valor inicial: `false`.

<a name="uo-autonavigatearoundobstacles-ownership"></a>
### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

<a name="uo-autonavigatearoundobstacles-behavior"></a>
### Comportamiento real

Los comandos Step usan el planificador local y limitado de desvíos. La búsqueda avanza en pasos pequeños; un presupuesto 0 desactiva los desvíos. Se comprueba la próxima casilla incluso con anticipación 0. Las rutas MoveTo tienen parámetros explícitos propios.

`ClassicUOInjectionApiBridge.SelectScriptStep → BackNewbieObstaclePlanner.BeginAhead / Advance`.

<a name="uo-autonavigatearoundobstacles-examples"></a>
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

<a name="uo-autonavigatearoundobstacles-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,AutoNavigateAroundObstacles
,AutoNavigateAroundObstacles true
```

<a name="uo-autonavigatearoundobstacles-related"></a>
### Órdenes relacionadas

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings) · [UO.ObstacleScanDistance](ES-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [UO.ObstacleLookAhead](ES-UO-Topic-gameplay-settings#uo-obstaclelookahead)

---

<a name="uo-obstaclelookahead"></a>
## UO.ObstacleLookAhead

[Українська](UO-Topic-gameplay-settings#uo-obstaclelookahead) · [English](EN-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [Русский](RU-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [Français](FR-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [Italiano](IT-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [Español](ES-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [日本語](JA-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [한국어](KO-UO-Topic-gameplay-settings#uo-obstaclelookahead)

<a name="uo-obstaclelookahead-signatures"></a>
### Firmas de C#

```csharp
int UO.ObstacleLookAhead();
void UO.ObstacleLookAhead(int value);
```

<a name="uo-obstaclelookahead-purpose"></a>
### Finalidad

Leer sin argumentos; cambiar con un argumento — comprobación anticipada de la ruta.

<a name="uo-obstaclelookahead-parameters"></a>
### Parámetros

| Parámetro | Tipo | Significado |
| --- | --- | --- |
| `value` | `int` | comprobación anticipada de la ruta. casillas del mundo. El valor se limita a 0…5. |

Sin parámetros. → getter.

<a name="uo-obstaclelookahead-returns"></a>
### Valor devuelto

`int` — El valor actual; leerlo no inicia una acción. El setter no devuelve un valor.

Valor inicial: `3`.

<a name="uo-obstaclelookahead-ownership"></a>
### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

<a name="uo-obstaclelookahead-behavior"></a>
### Comportamiento real

Los comandos Step usan el planificador local y limitado de desvíos. La búsqueda avanza en pasos pequeños; un presupuesto 0 desactiva los desvíos. Se comprueba la próxima casilla incluso con anticipación 0. Las rutas MoveTo tienen parámetros explícitos propios.

`InjectionRuntimeState.ObstacleLookAhead → BackNewbieNavigationRoute.IsClearAhead`.

<a name="uo-obstaclelookahead-examples"></a>
### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
int current = UO.ObstacleLookAhead();
UO.Print("ObstacleLookAhead: " + current);
```

```csharp
UO.AutoNavigateAroundObstacles(true);
UO.ObstacleLookAhead(5);
UO.Print("Look-ahead: " + UO.ObstacleLookAhead());
UO.Print("Step result: " + UO.Step(2, false));
```

<a name="uo-obstaclelookahead-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,ObstacleLookAhead
,ObstacleLookAhead 5
```

<a name="uo-obstaclelookahead-related"></a>
### Órdenes relacionadas

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings) · [UO.AutoNavigateAroundObstacles](ES-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [UO.ObstacleScanDistance](ES-UO-Topic-gameplay-settings#uo-obstaclescandistance)

---

<a name="uo-obstaclescandistance"></a>
## UO.ObstacleScanDistance

[Українська](UO-Topic-gameplay-settings#uo-obstaclescandistance) · [English](EN-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [Русский](RU-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [Français](FR-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [Italiano](IT-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [Español](ES-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [日本語](JA-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [한국어](KO-UO-Topic-gameplay-settings#uo-obstaclescandistance)

<a name="uo-obstaclescandistance-signatures"></a>
### Firmas de C#

```csharp
int UO.ObstacleScanDistance();
void UO.ObstacleScanDistance(int value);
```

<a name="uo-obstaclescandistance-purpose"></a>
### Finalidad

Leer sin argumentos; cambiar con un argumento — presupuesto lateral de desvío.

<a name="uo-obstaclescandistance-parameters"></a>
### Parámetros

| Parámetro | Tipo | Significado |
| --- | --- | --- |
| `value` | `int` | presupuesto lateral de desvío. casillas del mundo. El valor se limita a 0…5. |

Sin parámetros. → getter.

<a name="uo-obstaclescandistance-returns"></a>
### Valor devuelto

`int` — El valor actual; leerlo no inicia una acción. El setter no devuelve un valor.

Valor inicial: `2`.

<a name="uo-obstaclescandistance-ownership"></a>
### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

<a name="uo-obstaclescandistance-behavior"></a>
### Comportamiento real

Los comandos Step usan el planificador local y limitado de desvíos. La búsqueda avanza en pasos pequeños; un presupuesto 0 desactiva los desvíos. Se comprueba la próxima casilla incluso con anticipación 0. Las rutas MoveTo tienen parámetros explícitos propios.

`InjectionRuntimeState.ObstacleScanDistance → bounded Step detour planner`.

<a name="uo-obstaclescandistance-examples"></a>
### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
int current = UO.ObstacleScanDistance();
UO.Print("ObstacleScanDistance: " + current);
```

```csharp
UO.AutoNavigateAroundObstacles(true);
UO.ObstacleScanDistance(0);
UO.Print("No detour search: " + UO.ObstacleScanDistance());
UO.ObstacleScanDistance(3);
UO.Print("Lateral budget: " + UO.ObstacleScanDistance());
```

<a name="uo-obstaclescandistance-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,ObstacleScanDistance
,ObstacleScanDistance 3
```

<a name="uo-obstaclescandistance-related"></a>
### Órdenes relacionadas

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings) · [UO.AutoNavigateAroundObstacles](ES-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [UO.ObstacleLookAhead](ES-UO-Topic-gameplay-settings#uo-obstaclelookahead)

---

<a name="uo-viewrange"></a>
## UO.ViewRange

[Українська](UO-Topic-gameplay-settings#uo-viewrange) · [English](EN-UO-Topic-gameplay-settings#uo-viewrange) · [Русский](RU-UO-Topic-gameplay-settings#uo-viewrange) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-viewrange) · [Français](FR-UO-Topic-gameplay-settings#uo-viewrange) · [Italiano](IT-UO-Topic-gameplay-settings#uo-viewrange) · [Español](ES-UO-Topic-gameplay-settings#uo-viewrange) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-viewrange) · [日本語](JA-UO-Topic-gameplay-settings#uo-viewrange) · [한국어](KO-UO-Topic-gameplay-settings#uo-viewrange)

<a name="uo-viewrange-signatures"></a>
### Firmas de C#

```csharp
int UO.ViewRange();
void UO.ViewRange(int value);
```

<a name="uo-viewrange-purpose"></a>
### Finalidad

Leer sin argumentos; cambiar con un argumento — alcance de visibilidad solicitado.

<a name="uo-viewrange-parameters"></a>
### Parámetros

| Parámetro | Tipo | Significado |
| --- | --- | --- |
| `value` | `int` | alcance de visibilidad solicitado. casillas del mundo. El valor se limita a 5…24. |

Sin parámetros. → getter.

<a name="uo-viewrange-returns"></a>
### Valor devuelto

`int` — El valor actual; leerlo no inicia una acción. El setter no devuelve un valor.

Valor inicial: `18`.

<a name="uo-viewrange-ownership"></a>
### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

<a name="uo-viewrange-behavior"></a>
### Comportamiento real

El cliente envía una solicitud de alcance `0xC8`: el máximo entre la interfaz, los scripts activos y el alcance explícito del chat. Terminar un propietario libera su solicitud. La respuesta del servidor limita los objetos conservados sin modificar los valores solicitados. `FindDistance` es independiente.

`BadNewbieGameplayContexts.RefreshSessionViewRange → Send_ClientViewRange (0xC8) → World.EffectiveObjectViewRange`.

En la revisión 13, los personajes, objetos del suelo y edificios desaparecen gradualmente en el límite de visión según la posición interpolada de la cámara. `World.AttachEquipment` conserva el equipo hasta que llega su propietario. `WorldViewFade.Opacity` fija la opacidad. Los scripts usan los datos procesados en cuanto están disponibles y conservan su propio `FindDistance`.

<a name="uo-viewrange-examples"></a>
### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
int current = UO.ViewRange();
UO.Print("ViewRange: " + current);
```

```csharp
UO.FindDistance(7);
UO.ViewRange(22);
UO.Print("Visibility: " + UO.ViewRange());
UO.Print("Find distance is separate: " + UO.FindDistance());
UO.Wait(2500);
```

<a name="uo-viewrange-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,ViewRange
,ViewRange 22
```

<a name="uo-viewrange-related"></a>
### Órdenes relacionadas

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings)

---

<a name="uo-ignoredistancecheck"></a>
## UO.IgnoreDistanceCheck

[Українська](UO-Topic-gameplay-settings#uo-ignoredistancecheck) · [English](EN-UO-Topic-gameplay-settings#uo-ignoredistancecheck) · [Русский](RU-UO-Topic-gameplay-settings#uo-ignoredistancecheck) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-ignoredistancecheck) · [Français](FR-UO-Topic-gameplay-settings#uo-ignoredistancecheck) · [Italiano](IT-UO-Topic-gameplay-settings#uo-ignoredistancecheck) · [Español](ES-UO-Topic-gameplay-settings#uo-ignoredistancecheck) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-ignoredistancecheck) · [日本語](JA-UO-Topic-gameplay-settings#uo-ignoredistancecheck) · [한국어](KO-UO-Topic-gameplay-settings#uo-ignoredistancecheck)

<a name="uo-ignoredistancecheck-signatures"></a>
### Firmas de C#

```csharp
bool UO.IgnoreDistanceCheck();
void UO.IgnoreDistanceCheck(bool value);
```

<a name="uo-ignoredistancecheck-purpose"></a>
### Finalidad

Leer sin argumentos; cambiar con un argumento — omisión del control local de distancia.

<a name="uo-ignoredistancecheck-parameters"></a>
### Parámetros

| Parámetro | Tipo | Significado |
| --- | --- | --- |
| `value` | `bool` | `true` activa la política indicada; `false` la desactiva. |

Sin parámetros. → getter.

<a name="uo-ignoredistancecheck-returns"></a>
### Valor devuelto

`bool` — El valor actual; leerlo no inicia una acción. El setter no devuelve un valor.

Valor inicial: `false`.

<a name="uo-ignoredistancecheck-ownership"></a>
### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

<a name="uo-ignoredistancecheck-behavior"></a>
### Comportamiento real

El indicador omite los controles locales de distancia correspondientes al recoger/arrastrar y Follow. No carga objetos desconocidos; `DropCheckCoord` y las comprobaciones del servidor siguen activos.

`InjectionRuntimeState.IgnoreDistanceCheck → GameActions.PickUp / NativeFollowController`.

<a name="uo-ignoredistancecheck-examples"></a>
### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
bool current = UO.IgnoreDistanceCheck();
UO.Print("IgnoreDistanceCheck: " + current);
```

```csharp
bool previous = UO.IgnoreDistanceCheck();
UO.IgnoreDistanceCheck(true);
UO.Print("Local distance override: " + UO.IgnoreDistanceCheck());
UO.IgnoreDistanceCheck(previous);
```

<a name="uo-ignoredistancecheck-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,IgnoreDistanceCheck
,IgnoreDistanceCheck true
```

<a name="uo-ignoredistancecheck-related"></a>
### Órdenes relacionadas

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings)

---

<a name="uo-ignorestaminacheck"></a>
## UO.IgnoreStaminaCheck

[Українська](UO-Topic-gameplay-settings#uo-ignorestaminacheck) · [English](EN-UO-Topic-gameplay-settings#uo-ignorestaminacheck) · [Русский](RU-UO-Topic-gameplay-settings#uo-ignorestaminacheck) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-ignorestaminacheck) · [Français](FR-UO-Topic-gameplay-settings#uo-ignorestaminacheck) · [Italiano](IT-UO-Topic-gameplay-settings#uo-ignorestaminacheck) · [Español](ES-UO-Topic-gameplay-settings#uo-ignorestaminacheck) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-ignorestaminacheck) · [日本語](JA-UO-Topic-gameplay-settings#uo-ignorestaminacheck) · [한국어](KO-UO-Topic-gameplay-settings#uo-ignorestaminacheck)

<a name="uo-ignorestaminacheck-signatures"></a>
### Firmas de C#

```csharp
bool UO.IgnoreStaminaCheck();
void UO.IgnoreStaminaCheck(bool value);
```

<a name="uo-ignorestaminacheck-purpose"></a>
### Finalidad

Leer sin argumentos; cambiar con un argumento — omisión del umbral local de resistencia.

<a name="uo-ignorestaminacheck-parameters"></a>
### Parámetros

| Parámetro | Tipo | Significado |
| --- | --- | --- |
| `value` | `bool` | `true` activa la política indicada; `false` la desactiva. |

Sin parámetros. → getter.

<a name="uo-ignorestaminacheck-returns"></a>
### Valor devuelto

`bool` — El valor actual; leerlo no inicia una acción. El setter no devuelve un valor.

Valor inicial: `true`.

<a name="uo-ignorestaminacheck-ownership"></a>
### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

<a name="uo-ignorestaminacheck-behavior"></a>
### Comportamiento real

En esta ejecución true fija `moveCheckStamina=0`, false fija 1. El paso entre personajes usa el umbral separado `moveThroughNPC`, que GUI IgnoreStamina no sustituye. El servidor puede rechazar el movimiento.

`InjectionRuntimeState.MoveCheckStamina → ScriptGameActionContext → PlayerMobile.Walk / Pathfinder`.

<a name="uo-ignorestaminacheck-examples"></a>
### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
bool current = UO.IgnoreStaminaCheck();
UO.Print("IgnoreStaminaCheck: " + current);
```

```csharp
UO.IgnoreStaminaCheck(true);
UO.moveThroughNPC(1000);
UO.Print("Ignore stamina: " + UO.IgnoreStaminaCheck());
UO.Print("NPC threshold: " + UO.moveThroughNPC());
```

<a name="uo-ignorestaminacheck-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,IgnoreStaminaCheck
,IgnoreStaminaCheck false
```

<a name="uo-ignorestaminacheck-related"></a>
### Órdenes relacionadas

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings)

---

<a name="uo-pausescriptsondisconnect"></a>
## UO.PauseScriptsOnDisconnect

[Українська](UO-Topic-gameplay-settings#uo-pausescriptsondisconnect) · [English](EN-UO-Topic-gameplay-settings#uo-pausescriptsondisconnect) · [Русский](RU-UO-Topic-gameplay-settings#uo-pausescriptsondisconnect) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-pausescriptsondisconnect) · [Français](FR-UO-Topic-gameplay-settings#uo-pausescriptsondisconnect) · [Italiano](IT-UO-Topic-gameplay-settings#uo-pausescriptsondisconnect) · [Español](ES-UO-Topic-gameplay-settings#uo-pausescriptsondisconnect) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-pausescriptsondisconnect) · [日本語](JA-UO-Topic-gameplay-settings#uo-pausescriptsondisconnect) · [한국어](KO-UO-Topic-gameplay-settings#uo-pausescriptsondisconnect)

<a name="uo-pausescriptsondisconnect-signatures"></a>
### Firmas de C#

```csharp
bool UO.PauseScriptsOnDisconnect();
void UO.PauseScriptsOnDisconnect(bool value);
```

<a name="uo-pausescriptsondisconnect-purpose"></a>
### Finalidad

Leer sin argumentos; cambiar con un argumento — pausa tras perder la conexión.

<a name="uo-pausescriptsondisconnect-parameters"></a>
### Parámetros

| Parámetro | Tipo | Significado |
| --- | --- | --- |
| `value` | `bool` | `true` activa la política indicada; `false` la desactiva. |

Sin parámetros. → getter.

<a name="uo-pausescriptsondisconnect-returns"></a>
### Valor devuelto

`bool` — El valor actual; leerlo no inicia una acción. El setter no devuelve un valor.

Valor inicial: `false`.

<a name="uo-pausescriptsondisconnect-ownership"></a>
### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

<a name="uo-pausescriptsondisconnect-behavior"></a>
### Comportamiento real

Al perder la conexión, los puntos de control pausan esta ejecución solo con true. El valor inicial false permite órdenes de conexión independientes. El propietario de un Disconnect explícito puede alcanzar su siguiente Connect.

`BadNewbieRunningScript.ExecutionState → ApplyDisconnectPauseState → cooperative checkpoints`.

<a name="uo-pausescriptsondisconnect-examples"></a>
### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
bool current = UO.PauseScriptsOnDisconnect();
UO.Print("PauseScriptsOnDisconnect: " + current);
```

```csharp
UO.PauseScriptsOnDisconnect(false);
UO.Print("This run may issue connection commands while offline.");
UO.Print("Pause policy: " + UO.PauseScriptsOnDisconnect());
```

<a name="uo-pausescriptsondisconnect-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,PauseScriptsOnDisconnect
,PauseScriptsOnDisconnect false
```

<a name="uo-pausescriptsondisconnect-related"></a>
### Órdenes relacionadas

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings)

---

<a name="uo-singleprocedureexecution"></a>
## UO.SingleProcedureExecution

[Українська](UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [English](EN-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [Русский](RU-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [Français](FR-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [Italiano](IT-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [Español](ES-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [日本語](JA-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [한국어](KO-UO-Topic-gameplay-settings#uo-singleprocedureexecution)

<a name="uo-singleprocedureexecution-signatures"></a>
### Firmas de C#

```csharp
bool UO.SingleProcedureExecution();
void UO.SingleProcedureExecution(bool value);
```

<a name="uo-singleprocedureexecution-purpose"></a>
### Finalidad

Leer sin argumentos; cambiar con un argumento — admisión de un solo procedimiento.

<a name="uo-singleprocedureexecution-parameters"></a>
### Parámetros

| Parámetro | Tipo | Significado |
| --- | --- | --- |
| `value` | `bool` | `true` activa la política indicada; `false` la desactiva. |

Sin parámetros. → getter.

<a name="uo-singleprocedureexecution-returns"></a>
### Valor devuelto

`bool` — El valor actual; leerlo no inicia una acción. El setter no devuelve un valor.

Valor inicial: `false`.

<a name="uo-singleprocedureexecution-ownership"></a>
### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

Estas opciones de la API pertenecen al contexto de ejecución del script. Las tres casillas de la interfaz tienen sus propias [reglas de inicio de AutoLoad](ES-AutoLoad-and-Macros#autoload-launch-rules).

<a name="uo-singleprocedureexecution-behavior"></a>
### Comportamiento real

El gestor comprueba nuevas solicitudes de procedimientos. true rechaza la admisión mientras otro procedimiento está activo, pausado o deteniéndose; no termina ejecuciones existentes.

`ProcedureLaunchRequest.ExecutionState → RejectOverlappingProcedure / TryAddRunning`.

<a name="uo-singleprocedureexecution-examples"></a>
### Ejemplos independientes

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
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,SingleProcedureExecution
,SingleProcedureExecution true
```

<a name="uo-singleprocedureexecution-related"></a>
### Órdenes relacionadas

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings)

---

<a name="uo-singleprocedureperfile"></a>
## UO.SingleProcedurePerFile

[Українська](UO-Topic-gameplay-settings#uo-singleprocedureperfile) · [English](EN-UO-Topic-gameplay-settings#uo-singleprocedureperfile) · [Русский](RU-UO-Topic-gameplay-settings#uo-singleprocedureperfile) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-singleprocedureperfile) · [Français](FR-UO-Topic-gameplay-settings#uo-singleprocedureperfile) · [Italiano](IT-UO-Topic-gameplay-settings#uo-singleprocedureperfile) · [Español](ES-UO-Topic-gameplay-settings#uo-singleprocedureperfile) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-singleprocedureperfile) · [日本語](JA-UO-Topic-gameplay-settings#uo-singleprocedureperfile) · [한국어](KO-UO-Topic-gameplay-settings#uo-singleprocedureperfile)

<a name="uo-singleprocedureperfile-signatures"></a>
### Firmas de C#

```csharp
bool UO.SingleProcedurePerFile();
void UO.SingleProcedurePerFile(bool value);
```

<a name="uo-singleprocedureperfile-purpose"></a>
### Finalidad

Leer sin argumentos; cambiar con un argumento — ejecución secuencial de procedimientos de un archivo.

<a name="uo-singleprocedureperfile-parameters"></a>
### Parámetros

| Parámetro | Tipo | Significado |
| --- | --- | --- |
| `value` | `bool` | `true` activa la política indicada; `false` la desactiva. |

Sin parámetros. → getter.

<a name="uo-singleprocedureperfile-returns"></a>
### Valor devuelto

`bool` — El valor actual; leerlo no inicia una acción. El setter no devuelve un valor.

Valor inicial: `false`.

<a name="uo-singleprocedureperfile-ownership"></a>
### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

Estas opciones de la API pertenecen al contexto de ejecución del script. Las tres casillas de la interfaz tienen sus propias [reglas de inicio de AutoLoad](ES-AutoLoad-and-Macros#autoload-launch-rules).

<a name="uo-singleprocedureperfile-behavior"></a>
### Comportamiento real

Los procedimientos gestionados de un archivo usan una cola de admisión cancelable. La espera no bloquea el hilo del juego. Las llamadas directas normales a métodos C# conservan su semántica habitual.

`ClassicUOInjectionApiBridge.AcquireProcedureAsync → CSharpProcedureGate`.

<a name="uo-singleprocedureperfile-examples"></a>
### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
bool current = UO.SingleProcedurePerFile();
UO.Print("SingleProcedurePerFile: " + current);
```

```csharp
UO.SingleProcedurePerFile(true);
bool serialWorkers = UO.SingleProcedurePerFile();
UO.Print("Managed file procedures are serial: " + serialWorkers);
```

<a name="uo-singleprocedureperfile-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,SingleProcedurePerFile
,SingleProcedurePerFile true
```

<a name="uo-singleprocedureperfile-related"></a>
### Órdenes relacionadas

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings)
