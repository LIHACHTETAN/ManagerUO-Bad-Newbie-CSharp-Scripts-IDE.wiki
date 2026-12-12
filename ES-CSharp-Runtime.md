[Українська](CSharp-Runtime) · [Русский](RU-CSharp-Runtime) · [English](EN-CSharp-Runtime) · [Deutsch](DE-CSharp-Runtime) · [Français](FR-CSharp-Runtime) · [Italiano](IT-CSharp-Runtime) · [Español](ES-CSharp-Runtime) · [繁體中文](ZH-TW-CSharp-Runtime) · [日本語](JA-CSharp-Runtime) · [한국어](KO-CSharp-Runtime)

# C#-motor de script

El código fuente compila Roslyn. El script compilado ejecuta el habitual .NET 10/CoreCLR.

<!-- CSharp-CACHE-START -->
Un campo estático pertenece a su tipo y se comparte entre sus instancias durante una ejecución. Cada inicio de `.csx`, `.cs` o `.csproj` aísla los tipos definidos por el usuario y sus campos estáticos; la caché del código compilado no conserva esos campos entre inicios. Los datos estáticos de las bibliotecas .NET y del host compartidas siguen siendo comunes: no guarde ahí datos de un personaje concreto.
<!-- CSharp-CACHE-END -->

Los puntos de deshacer se agregan a bucles y sentencias controladas. `finally` saves resource release. Una llamada de bloqueo de terceros que no admite cancelación no se puede cancelar automáticamente. Para esperas largas, use `WaitAsync` y para operaciones asincrónicas nativas, pase `Cancellation`.

Los scripts compilados dinámicamente tienen las capacidades del código .NET normal. Los permisos de archivos y juegos API están determinados por el proceso local y la sesión seleccionada.

La solicitud de cancelación es cooperativa. `Task.Delay` sin transferencia `Cancellation`, la espera de tareas de terceros y llamadas a la biblioteca sin cancelar el soporte puede continuar después de presionar `Stop`. Una vez realizada una solicitud de cancelación, se prohíben otras actividades de juego relacionadas con esa ejecución; esto no obliga a que ningún código .NET finalice inmediatamente.
<!-- EXECUTION-OWNERSHIP -->

## Estado de ejecución y ajustes del juego

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

La casilla gráfica C# IDE controla el editor, no la ejecución del motor. El permiso explícito del módulo de sesión en Manager es un control separado.

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings)

<!-- MANAGER-WORKFLOW-REV10 -->

## Ampliación automática de la pila

En Windows x64, el hilo dedicado al script reserva inicialmente 32 MiB de pila. Las páginas de memoria se asignan conforme se usan. Si un punto de control detecta poca pila, el motor puede reiniciar la ejecución vigente con 64 MiB y luego con 128 MiB. El script empieza desde el principio, por lo que se pueden repetir acciones externas ya realizadas.

`Stop`, una desconexión o un cambio de sesión cancela el reinicio pendiente. Al alcanzar 128 MiB, revisa la profundidad de la recursión y las reservas grandes en la pila. El mecanismo actúa antes del desbordamiento en los puntos de control del hilo dedicado.
