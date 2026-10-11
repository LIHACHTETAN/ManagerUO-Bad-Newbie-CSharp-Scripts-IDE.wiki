[Українська](Runtime-API-39-Time-and-Waiting) · [Русский](RU-Runtime-API-39-Time-and-Waiting) · [English](EN-Runtime-API-39-Time-and-Waiting) · [Deutsch](DE-Runtime-API-39-Time-and-Waiting) · [Français](FR-Runtime-API-39-Time-and-Waiting) · [Italiano](IT-Runtime-API-39-Time-and-Waiting) · [Español](ES-Runtime-API-39-Time-and-Waiting) · [繁體中文](ZH-TW-Runtime-API-39-Time-and-Waiting) · [日本語](JA-Runtime-API-39-Time-and-Waiting) · [한국어](KO-Runtime-API-39-Time-and-Waiting)

# Tiempo de ejecución API - Tiempo y espera

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Cada equipo abre una tarjeta con firmas C#, parámetros y varios ejemplos independientes.

<a id="api-uo-addrecall"></a>
### [UO.AddRecall](ES-API-UO-AddRecall)

[Magia](ES-UO-Topic-magic)

El comando se utiliza para agregar un cargo de recuperación al runbook de objetos estándar.

<a id="api-uo-callsub"></a>
### [UO.CallSub](ES-API-UO-CallSub)

[Scripts y tiempo de ejecución](ES-UO-Topic-scripts-runtime)

Pasa el nombre del procedimiento al administrador de scripts para ejecutarlo. El procedimiento debe ser accesible para el cliente; La existencia se puede verificar mediante SubExists. No acepta cuerpo del programa en lugar de nombre.

<a id="api-uo-connectedtime"></a>
### [UO.ConnectedTime](ES-API-UO-ConnectedTime)

[Cliente y conexión](ES-UO-Topic-client-connection)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-date"></a>
### [UO.Date](ES-API-UO-Date)

[Scripts y tiempo de ejecución](ES-UO-Topic-scripts-runtime)

Devuelve un número de la forma YYMMDD, donde DD es el día, MM es el mes, YY es el año (los próximos años son solo un dígito de dos)

<a id="api-uo-disconnectedtime"></a>
### [UO.DisconnectedTime](ES-API-UO-DisconnectedTime)

[Cliente y conexión](ES-UO-Topic-client-connection)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-exec"></a>
### [UO.Exec](ES-API-UO-Exec)

[Scripts y tiempo de ejecución](ES-UO-Topic-scripts-runtime)

En el archivo de script cargado, ejecuta la función de nombre.

<a id="api-uo-getping"></a>
### [UO.GetPing](ES-API-UO-GetPing)

[Cliente y conexión](ES-UO-Topic-client-connection)

Sin argumento, devuelve el ServerPing almacenado de las estadísticas de conexión. Un formulario con un tiempo de espera inicia una prueba de ping en la conexión del cliente y espera una respuesta hasta el tiempo especificado en milisegundos. No lo confunda con la función separada ICMP Hacer ping a un nodo arbitrario.

<a id="api-uo-getrunmounttimer"></a>
### [UO.GetRunMountTimer](ES-API-UO-GetRunMountTimer)

[Movimiento](ES-UO-Topic-movement)

Devuelve el retraso (en milisegundos) entre pasos cuando se corre montado (en un caballo, etc.).

<a id="api-uo-getrununmounttimer"></a>
### [UO.GetRunUnMountTimer](ES-API-UO-GetRunUnMountTimer)

[Movimiento](ES-UO-Topic-movement)

Devuelve el retraso (en milisegundos) entre pasos cuando se corre a pie (sin montura), utilizado por las funciones Move* y Step*.

<a id="api-uo-getscriptname"></a>
### [UO.GetScriptName](ES-API-UO-GetScriptName)

[Scripts y tiempo de ejecución](ES-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getscriptscount"></a>
### [UO.GetScriptsCount](ES-API-UO-GetScriptsCount)

[Scripts y tiempo de ejecución](ES-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getscriptslist"></a>
### [UO.GetScriptsList](ES-API-UO-GetScriptsList)

[Scripts y tiempo de ejecución](ES-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getscriptstate"></a>
### [UO.GetScriptState](ES-API-UO-GetScriptState)

[Scripts y tiempo de ejecución](ES-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-hide"></a>
### [UO.Hide](ES-API-UO-Hide)

[Client UI](ES-UO-Topic-client-ui)

Sin argumento, habilita una mira para ocultar localmente un elemento o personaje. Hide(serial) oculta el objeto cargado especificado en el lado del cliente. No puedes esconderte. El objeto del servidor no se elimina, la habilidad Ocultar no se aplica; Las actualizaciones del servidor pueden hacer que el objeto vuelva a ser visible.

<a id="api-uo-linetime"></a>
### [UO.LineTime](ES-API-UO-LineTime)

[Journal](ES-UO-Topic-journal)

Devuelve la marca de tiempo de la línea de registro encontrada mediante JournalTimestamp; si no se encuentra ninguna cadena: 0. Esta no es la duración de la espera. Las unidades corresponden a las marcas de tiempo de registro de este tiempo de ejecución.

<a id="api-uo-openide"></a>
### [UO.OpenIDE](ES-API-UO-OpenIDE)

[Client UI](ES-UO-Topic-client-ui)

Abre el editor C#. Sin argumento, abre una ventana de editor normal; con ruta: el archivo especificado. La ruta relativa se resuelve desde el directorio de carga automática, la ruta absoluta se usa directamente.

<a id="api-uo-pauseresumescript"></a>
### [UO.PauseResumeScript](ES-API-UO-PauseResumeScript)

[Scripts y tiempo de ejecución](ES-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-setrunmounttimer"></a>
### [UO.SetRunMountTimer](ES-API-UO-SetRunMountTimer)

[Movimiento](ES-UO-Topic-movement)

Sets the ClassicUO player movement completion delay used when **running while mounted**. The value is propagated from C# runtime state into `MovementSpeed.TimeToCompleteMovement`; it is no longer a state-only compatibility variable.

<a id="api-uo-setrununmounttimer"></a>
### [UO.SetRunUnmountTimer](ES-API-UO-SetRunUnmountTimer)

[Movimiento](ES-UO-Topic-movement)

Sets the ClassicUO player movement completion delay used when **running on foot**. The value is propagated from C# runtime state into `MovementSpeed.TimeToCompleteMovement`; it is no longer a state-only compatibility variable.

<a id="api-uo-setscriptname"></a>
### [UO.SetScriptName](ES-API-UO-SetScriptName)

[Scripts y tiempo de ejecución](ES-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-startscript"></a>
### [UO.StartScript](ES-API-UO-StartScript)

[Scripts y tiempo de ejecución](ES-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-stopallscripts"></a>
### [UO.StopAllScripts](ES-API-UO-StopAllScripts)

[Scripts y tiempo de ejecución](ES-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-stopscript"></a>
### [UO.StopScript](ES-API-UO-StopScript)

[Scripts y tiempo de ejecución](ES-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-subexists"></a>
### [UO.SubExists](ES-API-UO-SubExists)

[Scripts y tiempo de ejecución](ES-UO-Topic-scripts-runtime)

Devuelve 1 si el administrador C# encuentra un procedimiento con el nombre de pila, 0 en caso contrario. La presencia de un procedimiento no significa que ya se esté realizando.

<a id="api-uo-terminate"></a>
### [UO.Terminate](ES-API-UO-Terminate)

[Scripts y tiempo de ejecución](ES-UO-Topic-scripts-runtime)

Detiene un procedimiento encontrado por el administrador C# por nombre. Si no está ahí, no hace nada. El comando no cierra Windows ni cierra todo el cliente.

<a id="api-uo-time"></a>
### [UO.Time](ES-API-UO-Time)

[Scripts y tiempo de ejecución](ES-UO-Topic-scripts-runtime)

Devuelve un número de la forma HHMMSS, donde SS es el segundo, MM es el minuto, YY es la hora.

<a id="api-uo-timer"></a>
### [UO.Timer](ES-API-UO-Timer)

[Scripts y tiempo de ejecución](ES-UO-Topic-scripts-runtime)

Devuelve el tiempo transcurrido desde el tiempo de ejecución en décimas de segundo como int. La diferencia 10 corresponde aproximadamente a un segundo. Difiere de Timer() sin UO., que devuelve segundos como double. El valor está limitado al rango int durante períodos de funcionamiento muy prolongados.

<a id="api-uo-updatefigure"></a>
### [UO.UpdateFigure](ES-API-UO-UpdateFigure)

[Client UI](ES-UO-Topic-client-ui)

Replaces the stored geometry/style/text for an existing figure and the next World Map render uses the updated values.

<a id="api-uo-UO.Wait"></a>
### UO.Wait

[Scripts y tiempo de ejecución](ES-UO-Topic-scripts-runtime)

Pausa la ejecución del script durante el tiempo especificado.

<a id="api-uo-waiting"></a>
### [UO.Waiting](ES-API-UO-Waiting)

[Scripts y tiempo de ejecución](ES-UO-Topic-scripts-runtime)

Determina si la trampa en forma de cruz de uno de los comandos UO.Wait*, como WaitTargetObject, o como Cast 'Flame' está configurada
