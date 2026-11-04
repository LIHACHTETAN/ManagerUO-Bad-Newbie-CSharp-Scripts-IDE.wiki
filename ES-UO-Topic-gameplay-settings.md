[Українська](UO-Topic-gameplay-settings) · [English](EN-UO-Topic-gameplay-settings) · [Русский](RU-UO-Topic-gameplay-settings) · [Deutsch](DE-UO-Topic-gameplay-settings) · [Français](FR-UO-Topic-gameplay-settings) · [Italiano](IT-UO-Topic-gameplay-settings) · [Español](ES-UO-Topic-gameplay-settings) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings) · [日本語](JA-UO-Topic-gameplay-settings) · [한국어](KO-UO-Topic-gameplay-settings)

# Estado de ejecución y ajustes del juego — 1

[Home](ES-Home) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings)

[1](ES-UO-Topic-gameplay-settings) · [2](ES-UO-Topic-gameplay-settings-Part-2) · [3](ES-UO-Topic-gameplay-settings-Part-3)

- [UO.BackNewbieAutoCloseDoorDelayMs](#uobacknewbieautoclosedoordelayms) — retraso del cierre de puertas.
- [UO.BackNewbieAutoCloseDoors](#uobacknewbieautoclosedoors) — cierre de puertas detrás del jugador.
- [UO.BackNewbieAutoNavigateAroundObstacles](#uobacknewbieautonavigatearoundobstacles) — evasión de obstáculos para Step.
- [UO.BackNewbieObstacleLookAhead](#uobacknewbieobstaclelookahead) — comprobación anticipada de la ruta.
- [UO.BackNewbieObstacleScanDistance](#uobacknewbieobstaclescandistance) — presupuesto lateral de desvío.
- [UO.BackNewbieViewRange](#uobacknewbieviewrange) — alcance de visibilidad solicitado.
- [UO.IgnoreDistanceCheck](#uoignoredistancecheck) — omisión del control local de distancia.
- [UO.IgnoreStaminaCheck](#uoignorestaminacheck) — omisión del umbral local de resistencia.
- [UO.YokoPauseScriptsOnDisconnect](#uoyokopausescriptsondisconnect) — pausa tras perder la conexión.
- [UO.YokoSingleProcedureExecution](#uoyokosingleprocedureexecution) — admisión de un solo procedimiento.
- [UO.YokoSingleProcedurePerFile](#uoyokosingleprocedureperfile) — ejecución secuencial de procedimientos de un archivo.

---

<a name="uo-backnewbieautoclosedoordelayms"></a>
## UO.BackNewbieAutoCloseDoorDelayMs

[Українська](UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms) · [English](EN-UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms) · [Русский](RU-UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms) · [Deutsch](DE-UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms) · [Français](FR-UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms) · [Italiano](IT-UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms) · [Español](ES-UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms) · [日本語](JA-UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms) · [한국어](KO-UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms)

<a name="uo-backnewbieautoclosedoordelayms-signatures"></a>
### Firmas de C#

```csharp
int UO.BackNewbieAutoCloseDoorDelayMs();
void UO.BackNewbieAutoCloseDoorDelayMs(int value);
```

<a name="uo-backnewbieautoclosedoordelayms-purpose"></a>
### Finalidad

Leer sin argumentos; cambiar con un argumento — retraso del cierre de puertas.

<a name="uo-backnewbieautoclosedoordelayms-parameters"></a>
### Parámetros

| Parámetro | Tipo | Significado |
| --- | --- | --- |
| `value` | `int` | retraso del cierre de puertas. milisegundos. El valor se limita a 0…5000. |

Sin parámetros. → getter.

<a name="uo-backnewbieautoclosedoordelayms-returns"></a>
### Valor devuelto

`int` — El valor actual; leerlo no inicia una acción. El setter no devuelve un valor.

Valor inicial: `0`.

<a name="uo-backnewbieautoclosedoordelayms-ownership"></a>
### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

<a name="uo-backnewbieautoclosedoordelayms-behavior"></a>
### Comportamiento real

El controlador recuerda una puerta atravesada y los ajustes de su propietario. Cierra solo una puerta observada abierta desde una posición alcanzable. Stop cancela acciones pendientes; el retraso no cambia las reglas del servidor.

`InjectionRuntimeState.AutoCloseDoorDelayMs → PendingAutoCloseDoor owner → PlayerMobile.TryCloseTrackedDoor`.

<a name="uo-backnewbieautoclosedoordelayms-examples"></a>
### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
int current = UO.BackNewbieAutoCloseDoorDelayMs();
UO.Print("BackNewbieAutoCloseDoorDelayMs: " + current);
```

```csharp
UO.BackNewbieAutoCloseDoorDelayMs(7000);
int applied = UO.BackNewbieAutoCloseDoorDelayMs();
UO.Print("Clamped delay: " + applied);
```

<a name="uo-backnewbieautoclosedoordelayms-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,BackNewbieAutoCloseDoorDelayMs
,BackNewbieAutoCloseDoorDelayMs 250
```

<a name="uo-backnewbieautoclosedoordelayms-related"></a>
### Órdenes relacionadas

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings) · [UO.BackNewbieAutoCloseDoors](ES-UO-Topic-gameplay-settings#uobacknewbieautoclosedoors)

---

<a name="uo-backnewbieautoclosedoors"></a>
## UO.BackNewbieAutoCloseDoors

[Українська](UO-Topic-gameplay-settings#uobacknewbieautoclosedoors) · [English](EN-UO-Topic-gameplay-settings#uobacknewbieautoclosedoors) · [Русский](RU-UO-Topic-gameplay-settings#uobacknewbieautoclosedoors) · [Deutsch](DE-UO-Topic-gameplay-settings#uobacknewbieautoclosedoors) · [Français](FR-UO-Topic-gameplay-settings#uobacknewbieautoclosedoors) · [Italiano](IT-UO-Topic-gameplay-settings#uobacknewbieautoclosedoors) · [Español](ES-UO-Topic-gameplay-settings#uobacknewbieautoclosedoors) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uobacknewbieautoclosedoors) · [日本語](JA-UO-Topic-gameplay-settings#uobacknewbieautoclosedoors) · [한국어](KO-UO-Topic-gameplay-settings#uobacknewbieautoclosedoors)

<a name="uo-backnewbieautoclosedoors-signatures"></a>
### Firmas de C#

```csharp
bool UO.BackNewbieAutoCloseDoors();
void UO.BackNewbieAutoCloseDoors(bool value);
```

<a name="uo-backnewbieautoclosedoors-purpose"></a>
### Finalidad

Leer sin argumentos; cambiar con un argumento — cierre de puertas detrás del jugador.

<a name="uo-backnewbieautoclosedoors-parameters"></a>
### Parámetros

| Parámetro | Tipo | Significado |
| --- | --- | --- |
| `value` | `bool` | `true` activa la política indicada; `false` la desactiva. |

Sin parámetros. → getter.

<a name="uo-backnewbieautoclosedoors-returns"></a>
### Valor devuelto

`bool` — El valor actual; leerlo no inicia una acción. El setter no devuelve un valor.

Valor inicial: `false`.

<a name="uo-backnewbieautoclosedoors-ownership"></a>
### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

<a name="uo-backnewbieautoclosedoors-behavior"></a>
### Comportamiento real

El controlador recuerda una puerta atravesada y los ajustes de su propietario. Cierra solo una puerta observada abierta desde una posición alcanzable. Stop cancela acciones pendientes; el retraso no cambia las reglas del servidor.

`PlayerMobile.TrackDoorForAutoClose / UpdateTrackedDoorMovement / TryCloseTrackedDoor`.

<a name="uo-backnewbieautoclosedoors-examples"></a>
### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
bool current = UO.BackNewbieAutoCloseDoors();
UO.Print("BackNewbieAutoCloseDoors: " + current);
```

```csharp
UO.BackNewbieAutoCloseDoors(true);
UO.BackNewbieAutoCloseDoorDelayMs(250);
UO.Print("Doors close behind this script after " + UO.BackNewbieAutoCloseDoorDelayMs() + " ms.");
```

<a name="uo-backnewbieautoclosedoors-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,BackNewbieAutoCloseDoors
,BackNewbieAutoCloseDoors true
```

<a name="uo-backnewbieautoclosedoors-related"></a>
### Órdenes relacionadas

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings) · [UO.BackNewbieAutoCloseDoorDelayMs](ES-UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms)

---

<a name="uo-backnewbieautonavigatearoundobstacles"></a>
## UO.BackNewbieAutoNavigateAroundObstacles

[Українська](UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) · [English](EN-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) · [Русский](RU-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) · [Deutsch](DE-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) · [Français](FR-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) · [Italiano](IT-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) · [Español](ES-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) · [日本語](JA-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) · [한국어](KO-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles)

<a name="uo-backnewbieautonavigatearoundobstacles-signatures"></a>
### Firmas de C#

```csharp
bool UO.BackNewbieAutoNavigateAroundObstacles();
void UO.BackNewbieAutoNavigateAroundObstacles(bool value);
```

<a name="uo-backnewbieautonavigatearoundobstacles-purpose"></a>
### Finalidad

Leer sin argumentos; cambiar con un argumento — evasión de obstáculos para Step.

<a name="uo-backnewbieautonavigatearoundobstacles-parameters"></a>
### Parámetros

| Parámetro | Tipo | Significado |
| --- | --- | --- |
| `value` | `bool` | `true` activa la política indicada; `false` la desactiva. |

Sin parámetros. → getter.

<a name="uo-backnewbieautonavigatearoundobstacles-returns"></a>
### Valor devuelto

`bool` — El valor actual; leerlo no inicia una acción. El setter no devuelve un valor.

Valor inicial: `false`.

<a name="uo-backnewbieautonavigatearoundobstacles-ownership"></a>
### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

<a name="uo-backnewbieautonavigatearoundobstacles-behavior"></a>
### Comportamiento real

Los comandos Step usan el planificador local y limitado de desvíos. La búsqueda avanza en pasos pequeños; un presupuesto 0 desactiva los desvíos. Se comprueba la próxima casilla incluso con anticipación 0. Las rutas MoveTo tienen parámetros explícitos propios.

`ClassicUOInjectionApiBridge.SelectScriptStep → BackNewbieObstaclePlanner.BeginAhead / Advance`.

<a name="uo-backnewbieautonavigatearoundobstacles-examples"></a>
### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
bool current = UO.BackNewbieAutoNavigateAroundObstacles();
UO.Print("BackNewbieAutoNavigateAroundObstacles: " + current);
```

```csharp
UO.BackNewbieAutoNavigateAroundObstacles(true);
UO.BackNewbieObstacleScanDistance(3);
UO.BackNewbieObstacleLookAhead(4);
UO.Print("Step result: " + UO.Step(0, false));
```

<a name="uo-backnewbieautonavigatearoundobstacles-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,BackNewbieAutoNavigateAroundObstacles
,BackNewbieAutoNavigateAroundObstacles true
```

<a name="uo-backnewbieautonavigatearoundobstacles-related"></a>
### Órdenes relacionadas

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings) · [UO.BackNewbieObstacleScanDistance](ES-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance) · [UO.BackNewbieObstacleLookAhead](ES-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead)

---

<a name="uo-backnewbieobstaclelookahead"></a>
## UO.BackNewbieObstacleLookAhead

[Українська](UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead) · [English](EN-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead) · [Русский](RU-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead) · [Deutsch](DE-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead) · [Français](FR-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead) · [Italiano](IT-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead) · [Español](ES-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead) · [日本語](JA-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead) · [한국어](KO-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead)

<a name="uo-backnewbieobstaclelookahead-signatures"></a>
### Firmas de C#

```csharp
int UO.BackNewbieObstacleLookAhead();
void UO.BackNewbieObstacleLookAhead(int value);
```

<a name="uo-backnewbieobstaclelookahead-purpose"></a>
### Finalidad

Leer sin argumentos; cambiar con un argumento — comprobación anticipada de la ruta.

<a name="uo-backnewbieobstaclelookahead-parameters"></a>
### Parámetros

| Parámetro | Tipo | Significado |
| --- | --- | --- |
| `value` | `int` | comprobación anticipada de la ruta. casillas del mundo. El valor se limita a 0…5. |

Sin parámetros. → getter.

<a name="uo-backnewbieobstaclelookahead-returns"></a>
### Valor devuelto

`int` — El valor actual; leerlo no inicia una acción. El setter no devuelve un valor.

Valor inicial: `3`.

<a name="uo-backnewbieobstaclelookahead-ownership"></a>
### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

<a name="uo-backnewbieobstaclelookahead-behavior"></a>
### Comportamiento real

Los comandos Step usan el planificador local y limitado de desvíos. La búsqueda avanza en pasos pequeños; un presupuesto 0 desactiva los desvíos. Se comprueba la próxima casilla incluso con anticipación 0. Las rutas MoveTo tienen parámetros explícitos propios.

`InjectionRuntimeState.ObstacleLookAhead → BackNewbieNavigationRoute.IsClearAhead`.

<a name="uo-backnewbieobstaclelookahead-examples"></a>
### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
int current = UO.BackNewbieObstacleLookAhead();
UO.Print("BackNewbieObstacleLookAhead: " + current);
```

```csharp
UO.BackNewbieAutoNavigateAroundObstacles(true);
UO.BackNewbieObstacleLookAhead(5);
UO.Print("Look-ahead: " + UO.BackNewbieObstacleLookAhead());
UO.Print("Step result: " + UO.Step(2, false));
```

<a name="uo-backnewbieobstaclelookahead-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,BackNewbieObstacleLookAhead
,BackNewbieObstacleLookAhead 5
```

<a name="uo-backnewbieobstaclelookahead-related"></a>
### Órdenes relacionadas

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings) · [UO.BackNewbieAutoNavigateAroundObstacles](ES-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) · [UO.BackNewbieObstacleScanDistance](ES-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance)

---

<a name="uo-backnewbieobstaclescandistance"></a>
## UO.BackNewbieObstacleScanDistance

[Українська](UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance) · [English](EN-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance) · [Русский](RU-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance) · [Deutsch](DE-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance) · [Français](FR-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance) · [Italiano](IT-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance) · [Español](ES-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance) · [日本語](JA-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance) · [한국어](KO-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance)

<a name="uo-backnewbieobstaclescandistance-signatures"></a>
### Firmas de C#

```csharp
int UO.BackNewbieObstacleScanDistance();
void UO.BackNewbieObstacleScanDistance(int value);
```

<a name="uo-backnewbieobstaclescandistance-purpose"></a>
### Finalidad

Leer sin argumentos; cambiar con un argumento — presupuesto lateral de desvío.

<a name="uo-backnewbieobstaclescandistance-parameters"></a>
### Parámetros

| Parámetro | Tipo | Significado |
| --- | --- | --- |
| `value` | `int` | presupuesto lateral de desvío. casillas del mundo. El valor se limita a 0…5. |

Sin parámetros. → getter.

<a name="uo-backnewbieobstaclescandistance-returns"></a>
### Valor devuelto

`int` — El valor actual; leerlo no inicia una acción. El setter no devuelve un valor.

Valor inicial: `2`.

<a name="uo-backnewbieobstaclescandistance-ownership"></a>
### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

<a name="uo-backnewbieobstaclescandistance-behavior"></a>
### Comportamiento real

Los comandos Step usan el planificador local y limitado de desvíos. La búsqueda avanza en pasos pequeños; un presupuesto 0 desactiva los desvíos. Se comprueba la próxima casilla incluso con anticipación 0. Las rutas MoveTo tienen parámetros explícitos propios.

`InjectionRuntimeState.ObstacleScanDistance → bounded Step detour planner`.

<a name="uo-backnewbieobstaclescandistance-examples"></a>
### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
int current = UO.BackNewbieObstacleScanDistance();
UO.Print("BackNewbieObstacleScanDistance: " + current);
```

```csharp
UO.BackNewbieAutoNavigateAroundObstacles(true);
UO.BackNewbieObstacleScanDistance(0);
UO.Print("No detour search: " + UO.BackNewbieObstacleScanDistance());
UO.BackNewbieObstacleScanDistance(3);
UO.Print("Lateral budget: " + UO.BackNewbieObstacleScanDistance());
```

<a name="uo-backnewbieobstaclescandistance-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,BackNewbieObstacleScanDistance
,BackNewbieObstacleScanDistance 3
```

<a name="uo-backnewbieobstaclescandistance-related"></a>
### Órdenes relacionadas

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings) · [UO.BackNewbieAutoNavigateAroundObstacles](ES-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) · [UO.BackNewbieObstacleLookAhead](ES-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead)

---

<a name="uo-backnewbieviewrange"></a>
## UO.BackNewbieViewRange

[Українська](UO-Topic-gameplay-settings#uobacknewbieviewrange) · [English](EN-UO-Topic-gameplay-settings#uobacknewbieviewrange) · [Русский](RU-UO-Topic-gameplay-settings#uobacknewbieviewrange) · [Deutsch](DE-UO-Topic-gameplay-settings#uobacknewbieviewrange) · [Français](FR-UO-Topic-gameplay-settings#uobacknewbieviewrange) · [Italiano](IT-UO-Topic-gameplay-settings#uobacknewbieviewrange) · [Español](ES-UO-Topic-gameplay-settings#uobacknewbieviewrange) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uobacknewbieviewrange) · [日本語](JA-UO-Topic-gameplay-settings#uobacknewbieviewrange) · [한국어](KO-UO-Topic-gameplay-settings#uobacknewbieviewrange)

<a name="uo-backnewbieviewrange-signatures"></a>
### Firmas de C#

```csharp
int UO.BackNewbieViewRange();
void UO.BackNewbieViewRange(int value);
```

<a name="uo-backnewbieviewrange-purpose"></a>
### Finalidad

Leer sin argumentos; cambiar con un argumento — alcance de visibilidad solicitado.

<a name="uo-backnewbieviewrange-parameters"></a>
### Parámetros

| Parámetro | Tipo | Significado |
| --- | --- | --- |
| `value` | `int` | alcance de visibilidad solicitado. casillas del mundo. El valor se limita a 5…24. |

Sin parámetros. → getter.

<a name="uo-backnewbieviewrange-returns"></a>
### Valor devuelto

`int` — El valor actual; leerlo no inicia una acción. El setter no devuelve un valor.

Valor inicial: `18`.

<a name="uo-backnewbieviewrange-ownership"></a>
### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

<a name="uo-backnewbieviewrange-behavior"></a>
### Comportamiento real

El cliente envía una solicitud de alcance `0xC8`: el máximo entre la interfaz, los scripts activos y el alcance explícito del chat. Terminar un propietario libera su solicitud. La respuesta del servidor limita los objetos conservados sin modificar los valores solicitados. `FindDistance` es independiente.

`YokoGameplayContexts.RefreshSessionViewRange → Send_ClientViewRange (0xC8) → World.EffectiveObjectViewRange`.

<a name="uo-backnewbieviewrange-examples"></a>
### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
int current = UO.BackNewbieViewRange();
UO.Print("BackNewbieViewRange: " + current);
```

```csharp
UO.FindDistance(7);
UO.BackNewbieViewRange(22);
UO.Print("Visibility: " + UO.BackNewbieViewRange());
UO.Print("Find distance is separate: " + UO.FindDistance());
UO.Wait(2500);
```

<a name="uo-backnewbieviewrange-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,BackNewbieViewRange
,BackNewbieViewRange 22
```

<a name="uo-backnewbieviewrange-related"></a>
### Órdenes relacionadas

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings)

---

<a name="uo-ignoredistancecheck"></a>
## UO.IgnoreDistanceCheck

[Українська](UO-Topic-gameplay-settings#uoignoredistancecheck) · [English](EN-UO-Topic-gameplay-settings#uoignoredistancecheck) · [Русский](RU-UO-Topic-gameplay-settings#uoignoredistancecheck) · [Deutsch](DE-UO-Topic-gameplay-settings#uoignoredistancecheck) · [Français](FR-UO-Topic-gameplay-settings#uoignoredistancecheck) · [Italiano](IT-UO-Topic-gameplay-settings#uoignoredistancecheck) · [Español](ES-UO-Topic-gameplay-settings#uoignoredistancecheck) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uoignoredistancecheck) · [日本語](JA-UO-Topic-gameplay-settings#uoignoredistancecheck) · [한국어](KO-UO-Topic-gameplay-settings#uoignoredistancecheck)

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

[Українська](UO-Topic-gameplay-settings#uoignorestaminacheck) · [English](EN-UO-Topic-gameplay-settings#uoignorestaminacheck) · [Русский](RU-UO-Topic-gameplay-settings#uoignorestaminacheck) · [Deutsch](DE-UO-Topic-gameplay-settings#uoignorestaminacheck) · [Français](FR-UO-Topic-gameplay-settings#uoignorestaminacheck) · [Italiano](IT-UO-Topic-gameplay-settings#uoignorestaminacheck) · [Español](ES-UO-Topic-gameplay-settings#uoignorestaminacheck) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uoignorestaminacheck) · [日本語](JA-UO-Topic-gameplay-settings#uoignorestaminacheck) · [한국어](KO-UO-Topic-gameplay-settings#uoignorestaminacheck)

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

<a name="uo-yokopausescriptsondisconnect"></a>
## UO.YokoPauseScriptsOnDisconnect

[Українська](UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) · [English](EN-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) · [Русский](RU-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) · [Deutsch](DE-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) · [Français](FR-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) · [Italiano](IT-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) · [Español](ES-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) · [日本語](JA-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) · [한국어](KO-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect)

<a name="uo-yokopausescriptsondisconnect-signatures"></a>
### Firmas de C#

```csharp
bool UO.YokoPauseScriptsOnDisconnect();
void UO.YokoPauseScriptsOnDisconnect(bool value);
```

<a name="uo-yokopausescriptsondisconnect-purpose"></a>
### Finalidad

Leer sin argumentos; cambiar con un argumento — pausa tras perder la conexión.

<a name="uo-yokopausescriptsondisconnect-parameters"></a>
### Parámetros

| Parámetro | Tipo | Significado |
| --- | --- | --- |
| `value` | `bool` | `true` activa la política indicada; `false` la desactiva. |

Sin parámetros. → getter.

<a name="uo-yokopausescriptsondisconnect-returns"></a>
### Valor devuelto

`bool` — El valor actual; leerlo no inicia una acción. El setter no devuelve un valor.

Valor inicial: `false`.

<a name="uo-yokopausescriptsondisconnect-ownership"></a>
### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

<a name="uo-yokopausescriptsondisconnect-behavior"></a>
### Comportamiento real

Al perder la conexión, los puntos de control pausan esta ejecución solo con true. El valor inicial false permite órdenes de conexión independientes. El propietario de un Disconnect explícito puede alcanzar su siguiente Connect.

`YokoRunningScript.ExecutionState → ApplyDisconnectPauseState → cooperative checkpoints`.

<a name="uo-yokopausescriptsondisconnect-examples"></a>
### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
bool current = UO.YokoPauseScriptsOnDisconnect();
UO.Print("YokoPauseScriptsOnDisconnect: " + current);
```

```csharp
UO.YokoPauseScriptsOnDisconnect(false);
UO.Print("This run may issue connection commands while offline.");
UO.Print("Pause policy: " + UO.YokoPauseScriptsOnDisconnect());
```

<a name="uo-yokopausescriptsondisconnect-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,YokoPauseScriptsOnDisconnect
,YokoPauseScriptsOnDisconnect false
```

<a name="uo-yokopausescriptsondisconnect-related"></a>
### Órdenes relacionadas

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings)

---

<a name="uo-yokosingleprocedureexecution"></a>
## UO.YokoSingleProcedureExecution

[Українська](UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) · [English](EN-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) · [Русский](RU-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) · [Deutsch](DE-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) · [Français](FR-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) · [Italiano](IT-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) · [Español](ES-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) · [日本語](JA-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) · [한국어](KO-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution)

<a name="uo-yokosingleprocedureexecution-signatures"></a>
### Firmas de C#

```csharp
bool UO.YokoSingleProcedureExecution();
void UO.YokoSingleProcedureExecution(bool value);
```

<a name="uo-yokosingleprocedureexecution-purpose"></a>
### Finalidad

Leer sin argumentos; cambiar con un argumento — admisión de un solo procedimiento.

<a name="uo-yokosingleprocedureexecution-parameters"></a>
### Parámetros

| Parámetro | Tipo | Significado |
| --- | --- | --- |
| `value` | `bool` | `true` activa la política indicada; `false` la desactiva. |

Sin parámetros. → getter.

<a name="uo-yokosingleprocedureexecution-returns"></a>
### Valor devuelto

`bool` — El valor actual; leerlo no inicia una acción. El setter no devuelve un valor.

Valor inicial: `false`.

<a name="uo-yokosingleprocedureexecution-ownership"></a>
### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

<a name="uo-yokosingleprocedureexecution-behavior"></a>
### Comportamiento real

El gestor comprueba nuevas solicitudes de procedimientos. true rechaza la admisión mientras otro procedimiento está activo, pausado o deteniéndose; no termina ejecuciones existentes.

`ProcedureLaunchRequest.ExecutionState → RejectOverlappingProcedure / TryAddRunning`.

<a name="uo-yokosingleprocedureexecution-examples"></a>
### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
bool current = UO.YokoSingleProcedureExecution();
UO.Print("YokoSingleProcedureExecution: " + current);
```

```csharp
UO.YokoSingleProcedureExecution(true);
int Square(int value) => value * value;
UO.Print("Ordinary C# call: " + Square(7));
UO.Print("Launch policy: " + UO.YokoSingleProcedureExecution());
```

<a name="uo-yokosingleprocedureexecution-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,YokoSingleProcedureExecution
,YokoSingleProcedureExecution true
```

<a name="uo-yokosingleprocedureexecution-related"></a>
### Órdenes relacionadas

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings)

---

<a name="uo-yokosingleprocedureperfile"></a>
## UO.YokoSingleProcedurePerFile

[Українська](UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) · [English](EN-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) · [Русский](RU-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) · [Deutsch](DE-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) · [Français](FR-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) · [Italiano](IT-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) · [Español](ES-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) · [日本語](JA-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) · [한국어](KO-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile)

<a name="uo-yokosingleprocedureperfile-signatures"></a>
### Firmas de C#

```csharp
bool UO.YokoSingleProcedurePerFile();
void UO.YokoSingleProcedurePerFile(bool value);
```

<a name="uo-yokosingleprocedureperfile-purpose"></a>
### Finalidad

Leer sin argumentos; cambiar con un argumento — ejecución secuencial de procedimientos de un archivo.

<a name="uo-yokosingleprocedureperfile-parameters"></a>
### Parámetros

| Parámetro | Tipo | Significado |
| --- | --- | --- |
| `value` | `bool` | `true` activa la política indicada; `false` la desactiva. |

Sin parámetros. → getter.

<a name="uo-yokosingleprocedureperfile-returns"></a>
### Valor devuelto

`bool` — El valor actual; leerlo no inicia una acción. El setter no devuelve un valor.

Valor inicial: `false`.

<a name="uo-yokosingleprocedureperfile-ownership"></a>
### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

<a name="uo-yokosingleprocedureperfile-behavior"></a>
### Comportamiento real

Los procedimientos gestionados de un archivo usan una cola de admisión cancelable. La espera no bloquea el hilo del juego. Las llamadas directas normales a métodos C# conservan su semántica habitual.

`ClassicUOInjectionApiBridge.AcquireProcedureAsync → CSharpProcedureGate`.

<a name="uo-yokosingleprocedureperfile-examples"></a>
### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
bool current = UO.YokoSingleProcedurePerFile();
UO.Print("YokoSingleProcedurePerFile: " + current);
```

```csharp
UO.YokoSingleProcedurePerFile(true);
bool serialWorkers = UO.YokoSingleProcedurePerFile();
UO.Print("Managed file procedures are serial: " + serialWorkers);
```

<a name="uo-yokosingleprocedureperfile-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,YokoSingleProcedurePerFile
,YokoSingleProcedurePerFile true
```

<a name="uo-yokosingleprocedureperfile-related"></a>
### Órdenes relacionadas

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings)
