[Українська](CSharp-IDE) · [Русский](RU-CSharp-IDE) · [English](EN-CSharp-IDE) · [Deutsch](DE-CSharp-IDE) · [Français](FR-CSharp-IDE) · [Italiano](IT-CSharp-IDE) · [Español](ES-CSharp-IDE) · [繁體中文](ZH-TW-CSharp-IDE) · [日本語](JA-CSharp-IDE) · [한국어](KO-CSharp-IDE)

# C# Scripts IDE

El editor Monaco se ejecuta en el shell Eclipse Theia. Roslyn proporciona verificación de compilación, sugerencias de reemplazo de fragmentos actuales, información de tipo de desplazamiento, salto a definición, estructura de archivos y firmas de sobrecarga.

## Crear, abrir y guardar

| Formato | Cómo utilizar |
| --- | --- |
| `.csx` | C#-escenario de la sesión de juego actual. `UO`, `Args`, `Cancellation`, `WaitAsync` y `Checkpoint` están disponibles. |
| `.cs` | Un típico programa C# completo con espacios de nombres y clases: `ICSharpScript`, `Main` u operadores de nivel superior. |
| `.csproj` | Proyecto SDK con `NuGet`, `ProjectReference` y compilación/ejecución normal. |
| `.sln`, `.slnx` | Archivos de texto del espacio de trabajo: abrir y guardar. No son scripts independientes para ejecutar. |
| `.dll` | Un ensamblado administrado con punto de entrada de script puede ejecutarse como artefacto. Una biblioteca sin entrada se referencia con Reference/HintPath o #r. Tras Compile, transfiere también .dll.csharp.json y las dependencias. |
| `.cse` | Script protegido: Run funciona sin contraseña; la protección y la recuperación del código mediante Decrypt requieren contraseña. |
| Otros formatos de texto | Cree, abra y guarde con la extensión original, sin verse obligado a cambiarle el nombre a `.csx`. |
| Formatos binarios | Disponible visualización o aplicación asociada. No decodifique ni almacene datos binarios como texto C#. |

## Trabajando con el guión

- Cree un archivo del formato seleccionado o abra uno existente.
- `Validate` muestra errores de compilación.
- `Run` ejecuta un script o proyecto compatible en la sesión actual.
- `Pause`/`Resume` controla la ejecución actual; `Stop` solicita la cancelación.
- La información sobre herramientas después de `UO.` muestra los métodos del juego, después de la variable, los miembros de su tipo C#. Al pasar el cursor, se ve información sobre el tipo y la firma; Ir a la definición abre la ubicación del código correspondiente.

## Depuración por líneas de código fuente

Para `.csx` y `.cs` normal, deténgase en la primera línea ejecutable, archivo y línea actuales, puntos de interrupción, `Pause`/`Continue`, vaya a la siguiente línea (`Step`) y cancele (`Stop`) están disponibles.

La pausa y la detención actúan en los puntos de control del código fuente. Una llamada bloqueante a una biblioteca externa necesita su propio soporte de cancelación. `Step` avanza a la siguiente línea fuente instrumentada; `StepInto`/`StepOut` arbitrarios requieren un depurador administrado.

## Instantáneas de variables de la ejecución seleccionada

`Locals`, los campos y las constantes del código fuente C# muestran instantáneas registradas por el código instrumentado en sus puntos de control. Seleccione la ejecución real y su marco fuente: sus valores pertenecen únicamente a esa ejecución, aunque otros scripts se ejecuten en paralelo. La instantánea permanece estable durante la pausa; al finalizar se conservan los últimos valores capturados.

La vista previa utiliza datos copiados y no invoca getters del usuario, enumeradores, `ToString` ni expresiones arbitrarias. Son marcos fuente, no una pila CLR completa. Los valores de puntero, `ref`, ref-like y no capturados se indican como no disponibles. `Watch` lee únicamente un identificador capturado en el ámbito C# seleccionado; no evalúa expresiones como `count + 1` ni llamadas a métodos.

Ejemplo completo `inspection.csx`: inicie Debug y coloque un punto de interrupción en `UO.Print`. Examine `count`, `state` y `limit`; escriba en `Watch` un nombre capturado, como `count`.

~~~csharp
const int limit = 3;
int count = 2;
string state = "ready";
UO.Print(state + ": " + count + "/" + limit);
~~~

## Errores del intento de inicio actual

Un script cargado conserva sus errores después de terminar y editarse hasta su próximo intento de inicio. Un nuevo intento borra únicamente los errores anteriores de su archivo propietario y muestra los del intento actual; una ejecución correcta deja su lista vacía. En un proyecto, el `.csproj` iniciado es el propietario de los diagnósticos, aunque el error esté en otro archivo fuente. Descargarlo borra los errores de ese propietario; los de otros scripts se conservan. Se descartan las respuestas tardías de una ejecución o validación anterior. Los documentos que nunca se han iniciado mantienen la validación habitual del editor.

El archivo del editor y el conjunto de ejecución automática se administran por separado. Para ejecutar la próxima vez que inicie el perfil de administrador, guarde el script compatible en el conjunto de scripts de este perfil.

[Estructura del programa](ES-CSharp-Structure) · [Manual C#](ES-CSharp-Language-Manual) · [Referencia completa C#](ES-CSharp-Complete-Reference) · [Comandos del juego](ES-UO-API-by-Topic)

<!-- CSharp-ENTRY-START -->
En el código `.cs` o `.csproj` normal, `Main` o las instrucciones de nivel superior tienen prioridad aunque el ensamblado también contenga `ICSharpScript`. Sin un punto de entrada ejecutable, proporcione una sola clase `ICSharpScript` pública y no abstracta con un constructor público sin parámetros. La API del juego se usa mediante un contexto recibido o `CSharpScriptContext.Current`, no mediante una variable global `UO` sin declarar.
<!-- CSharp-ENTRY-END -->

<!-- CSHARP-ARTIFACT-GUIDES -->

- [Compilar y descompilar C#](ES-CSharp-Compile-and-Decompile)
- [Scripts C# protegidos y contraseña](ES-CSharp-Protected-Scripts)


<!-- SHARED_CSHARP_SESSION -->

Client y Full_Client incluyen scripts C# y AutoLoad y comparten una sesión con Manager. Cerrar y volver a abrir la ventana del juego conserva la conexión y los scripts en ejecución. El C# Scripts IDE integrado está disponible en Full_Client. En Client, administra los scripts mediante Manager y Macros; activa o desactiva C# y AutoLoad en Bad Newbie.


[Info / Hide / Mount / Global](ES-Information-and-Shared-Globals)

[Modos de comandos e IDE sin conexión](ES-Command-Modes-and-Offline-IDE)
<!-- MANAGER-NATIVE-API-OBSERVATION -->

En Manager, la pestaña Scripts bajo la tabla de personajes abre la depuración. El panel muestra las llamadas UO nativas ejecutadas, sus argumentos, resultados y errores. Selecciona una fila para ver los argumentos. La observación empieza al abrir el panel sin reiniciar el script. Las operaciones gestionadas directamente por C#, incluido UO.Wait, pueden no aparecer en la lista. La salida del script está disponible por separado.

<!-- CSHARP-ENTRY-SELECTION -->
## Main y el archivo seleccionado

Escribe los comandos directamente en el archivo .csx. Main identifica su ejecución principal en la lista. Un archivo .cs admite instrucciones de nivel superior, static Main o ICSharpScript. Start, Pause y Stop actúan sobre el archivo y la ejecución seleccionados. Pause y Stop se desactivan para un archivo cargado que aún no se ha iniciado.


<!-- CSHARP-COMPILER-SAFETY -->
## El código C# válido tiene prioridad

Las reglas de C# se comprueban sobre el código fuente original del usuario. Los errores reales del compilador conservan el archivo, la línea y la columna originales; el código de inspección generado no debe introducir errores en código válido.

Una constante local solo se captura después de su declaración, cuando su lectura es válida en el ámbito actual. Un valor no disponible se omite y puede aparecer en un punto de control posterior. Las constantes de campo mantienen las reglas habituales de C#.

Si la inspección de variables es incompatible con una construcción, se repite la compilación sin leer valores. Los puntos de control de ejecución se conservan cuando pueden insertarse correctamente. El último recurso usa el C# original sin transformaciones generadas: ese modo no ofrece capturas de variables locales/campos C# ni puntos de control del código fuente para `Pause`/`Step`. El almacenamiento compartido de `UO.SetGlobal`/`UO.GetGlobal` es independiente de la inspección de variables locales.

Este ejemplo `.csx` completo imprime `5`. El depurador no lee la constante local `limit` antes de su declaración.

~~~csharp
int CalculateTotal()
{
    int value = 2;
    const int limit = 3;
    return value + limit;
}

UO.Print(CalculateTotal());
~~~


<!-- CSHARP-RUNNING-AND-PROCEDURES -->
## Archivos grandes e inspección de valores

`.cs` y `.csproj` siguen siendo C# normal y completo. Si las instantáneas repetidas de variables ampliarían demasiado el código generado, solo se omite la captura opcional de valores. Este modo conserva puntos de control, puntos de interrupción y Pause/Step/Stop; no limita longitud, sintaxis ni ejecución. Las variables locales y campos pueden no estar disponibles; no se sustituyen por valores de una ejecución anterior. Los valores UO compartidos mediante `UO.SetGlobal`/`UO.GetGlobal` siguen disponibles de forma independiente.

## Leer un error

Problems, las ayudas del editor y el mensaje ampliado conservan el código y texto originales del error, archivo, línea y columna. Las causas, expectativas justificables y ejemplos usan el idioma elegido. Solo se muestra un token si existe una instantánea de origen correspondiente; la línea actual del editor ya puede ser distinta. El ejemplo ilustra una categoría de error y no garantiza una reparación automática. Los errores nativos conservan su origen: mencionar `CSxxxx` no los convierte en errores del compilador.

## Scripts abiertos explícitamente

Un archivo anidado cargado explícitamente conserva su entrada Main ejecutable después de actualizar el catálogo. La indexación del espacio de trabajo no carga ni ejecuta por sí sola otros documentos. Actualizar el catálogo no es una orden de descarga.

## Dos opciones de procedimientos independientes

Estas opciones de la API pertenecen al contexto de ejecución del script. Las tres casillas de la interfaz tienen sus propias [reglas de inicio de AutoLoad](ES-AutoLoad-and-Macros#autoload-launch-rules).

El gestor comprueba nuevas solicitudes de procedimientos. true rechaza la admisión mientras otro procedimiento está activo, pausado o deteniéndose; no termina ejecuciones existentes.

Los procedimientos gestionados de un archivo usan una cola de admisión cancelable. La espera no bloquea el hilo del juego. Las llamadas directas normales a métodos C# conservan su semántica habitual.

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

La casilla gráfica C# IDE controla el editor, no la ejecución del motor. El permiso explícito del módulo de sesión en Manager es un control separado.

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

~~~csharp
UO.SingleProcedureExecution(false);
UO.SingleProcedurePerFile(true);
{
    using var healing = Callbacks.Register("Healing", async _ => { UO.Print("healing-start"); await WaitAsync(200); UO.Print("healing-end"); });
    using var weapon = Callbacks.Register("Weapon", _ => { UO.Print("weapon"); return System.Threading.Tasks.Task.CompletedTask; });
    UO.Exec("Healing");
    UO.Exec("Weapon");
    while (UO.FunRunning("Healing") != 0 || UO.FunRunning("Weapon") != 0)
        await WaitAsync(10);
}
~~~

## Ejemplos independientes del lenguaje C#

Los proyectos fuente locales Client y Full_Client incluyen 22 programas independientes legibles en `Project_Client/tests/CSharpLanguageSemantics/Scripts` y `Project_Full/tests/CSharpLanguageSemantics/Scripts`. Los resultados esperados están en `language-cases.json`. La matriz tiene 88 casos: fuente o formato compilado serializado, cada uno con observación activada y desactivada. Son ejemplos concretos, no una comprobación de todos los programas posibles ni de toda la API .NET.

<!-- CSHARP-CANCELLATION-CLEANUP -->
## Controladores de cancelación CLR

Las llamadas directas a CancellationToken.Register y UnsafeRegister conservan la limpieza para callbacks de bloque o expresión, grupos de métodos y variables delegate. Los demás flujos normales del script siguen respetando Stop.

Los registros indirectos mediante un delegate registrador, dynamic, reflexión, bibliotecas externas o árboles de expresión no se reescriben automáticamente. Aplique explícitamente ClassicUO.CSharp.CSharpExecutionScope.CancellationCleanup al callback, como en el segundo ejemplo completo. Es una API de limpieza, no una sintaxis distinta.

Después de Stop, los comandos de juego UO siguen bloqueados. La limpieza CLR puede liberar recursos. CancelAsync no espera a que termine un callback async void; su continuación es trabajo CLR independiente.

Registro directo; la cancelación crea cleanup-direct.log junto al programa.

~~~csharp
{
    var log = System.IO.Path.Combine(System.AppContext.BaseDirectory, "cleanup-direct.log");
    using var registration = Cancellation.Register(() =>
    {
        System.IO.File.AppendAllText(log, "cleanup" + System.Environment.NewLine);
    });
    while (true)
        await WaitAsync(100);
}
~~~

Wrapper explícito para una llamada indirecta al registrador; cleanup-indirect.log también se guarda junto al programa.

~~~csharp
{
    var log = System.IO.Path.Combine(System.AppContext.BaseDirectory, "cleanup-indirect.log");
    System.Action cleanup = () => System.IO.File.AppendAllText(log, "cleanup" + System.Environment.NewLine);
    System.Func<System.Action, System.Threading.CancellationTokenRegistration> register = Cancellation.Register;
    using var registration = register(
        global::ClassicUO.CSharp.CSharpExecutionScope.CancellationCleanup(cleanup)!);
    while (true)
        await WaitAsync(100);
}
~~~
<!-- /CSHARP-CANCELLATION-CLEANUP -->

<!-- /CSHARP-RUNNING-AND-PROCEDURES -->
<!-- EXECUTION-OWNERSHIP -->

## Estado de ejecución y ajustes del juego

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

La casilla gráfica C# IDE controla el editor, no la ejecución del motor. El permiso explícito del módulo de sesión en Manager es un control separado.

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings)

[Sesiones de juego y reconexión](ES-Sessions-and-Reconnect) · [Códigos de error y solución de problemas](ES-Errors)
