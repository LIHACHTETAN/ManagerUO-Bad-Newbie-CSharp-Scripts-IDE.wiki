[Українська](Runtime-API-39-Time-and-Waiting) · [Русский](RU-Runtime-API-39-Time-and-Waiting) · [English](EN-Runtime-API-39-Time-and-Waiting) · [Deutsch](DE-Runtime-API-39-Time-and-Waiting) · [Français](FR-Runtime-API-39-Time-and-Waiting) · [Italiano](IT-Runtime-API-39-Time-and-Waiting) · [Español](ES-Runtime-API-39-Time-and-Waiting) · [繁體中文](ZH-TW-Runtime-API-39-Time-and-Waiting) · [日本語](JA-Runtime-API-39-Time-and-Waiting) · [한국어](KO-Runtime-API-39-Time-and-Waiting)

# Tiempo de ejecución API - Tiempo y espera

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Cada equipo abre una tarjeta con firmas C#, parámetros y varios ejemplos independientes.

<a id="api-uo-addrecall"></a>
### [UO.AddRecall](ES-UO-Topic-magic#uo-addrecall)

[Magia](ES-UO-Topic-magic)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-callsub"></a>
### [UO.CallSub](ES-UO-Topic-scripts-runtime#uo-callsub)

[Scripts y tiempo de ejecución](ES-UO-Topic-scripts-runtime)

Lanza el delegado C# previamente registrado en la ejecución actual mediante RegisterRoutine(nombre, controlador). La llamada devuelve el control antes de que complete el ayudante; Una tarea registrada no se puede imponer a sí misma.


<a id="api-uo-connectedtime"></a>
### [UO.ConnectedTime](ES-UO-Topic-client-connection#uo-connectedtime)

[Cliente y conexión](ES-UO-Topic-client-connection)

Devuelve el sello del calendario de la última entrada exitosa del personaje al mundo. Le ayuda a comprender si la conexión ha cambiado mientras espera o hace una pausa antes de continuar con la misma tarea.


<a id="api-uo-date"></a>
### [UO.Date](ES-UO-Topic-scripts-runtime#uo-date)

[Scripts y tiempo de ejecución](ES-UO-Topic-scripts-runtime)

Lee la fecha del calendario local de la computadora con el número YYMMDD. Útil para nombrar una serie diaria de actividades o detectar cambios de fecha.


<a id="api-uo-disconnectedtime"></a>
### [UO.DisconnectedTime](ES-UO-Topic-client-connection#uo-disconnectedtime)

[Cliente y conexión](ES-UO-Topic-client-connection)

Devuelve el sello del calendario de la última vez que se perdió la conexión del juego. Es necesario para diagnosticar una interrupción y estimar la duración de una conexión completa, y no para determinar el número de intentos de inicio de sesión.


<a id="api-uo-exec"></a>
### [UO.Exec](ES-UO-Topic-scripts-runtime#uo-exec)

[Scripts y tiempo de ejecución](ES-UO-Topic-scripts-runtime)

Ejecuta un comando de juego de texto o ejecuta un delegado C# registrado o un archivo C# cargado.


<a id="api-uo-getping"></a>
### [UO.GetPing](ES-UO-Topic-client-connection#uo-getping)

[Cliente y conexión](ES-UO-Topic-client-connection)

Lee el retraso de respuesta del servidor del juego. Sin argumento, utiliza la última dimensión; con un tiempo de espera solicita una nueva respuesta.


<a id="api-uo-getrunmounttimer"></a>
### [UO.GetRunMountTimer](ES-UO-Topic-movement#uo-getrunmounttimer)

[Movimiento](ES-UO-Topic-movement)

Muestra el intervalo configurado de un paso de carrera de un caballo en milisegundos. Útil para comprobar el modo, estimar el tiempo y guardar la configuración antes de reducir la velocidad temporalmente.


<a id="api-uo-getrununmounttimer"></a>
### [UO.GetRunUnMountTimer](ES-UO-Topic-movement#uo-getrununmounttimer)

[Movimiento](ES-UO-Topic-movement)

Muestra el intervalo configurado de un paso de caminata en milisegundos. Útil para comprobar el modo, estimar el tiempo y guardar la configuración antes de reducir la velocidad temporalmente.


<a id="api-uo-getscriptname"></a>
### [UO.GetScriptName](ES-UO-Topic-scripts-runtime#uo-getscriptname)

[Scripts y tiempo de ejecución](ES-UO-Topic-scripts-runtime)

Lee el nombre para mostrar de la ejecución activa.


<a id="api-uo-getscriptscount"></a>
### [UO.GetScriptsCount](ES-UO-Topic-scripts-runtime#uo-getscriptscount)

[Scripts y tiempo de ejecución](ES-UO-Topic-scripts-runtime)

Cuenta las ejecuciones activas en este cliente.


<a id="api-uo-getscriptslist"></a>
### [UO.GetScriptsList](ES-UO-Topic-scripts-runtime#uo-getscriptslist)

[Scripts y tiempo de ejecución](ES-UO-Topic-scripts-runtime)

Devuelve los índices de script numéricos actuales.


<a id="api-uo-getscriptstate"></a>
### [UO.GetScriptState](ES-UO-Topic-scripts-runtime#uo-getscriptstate)

[Scripts y tiempo de ejecución](ES-UO-Topic-scripts-runtime)

Lee el estado de ejecución por índice.


<a id="api-uo-hide"></a>
### [UO.Hide](ES-UO-Topic-client-ui#uo-hide)

[Client UI](ES-UO-Topic-client-ui)

Sin argumento, habilita una mira para ocultar localmente un elemento o personaje. Hide(serial) oculta el objeto cargado especificado en el lado del cliente. No puedes esconderte. El objeto del servidor no se elimina, la habilidad Ocultar no se aplica; Las actualizaciones del servidor pueden hacer que el objeto vuelva a ser visible.

<a id="api-uo-linetime"></a>
### [UO.LineTime](ES-UO-Topic-journal#uo-linetime)

[Journal](ES-UO-Topic-journal)

Devuelve la marca de tiempo del calendario de la entrada de registro seleccionada.


<a id="api-uo-openide"></a>
### [UO.OpenIDE](ES-UO-Topic-client-ui#uo-openide)

[Client UI](ES-UO-Topic-client-ui)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-pauseresumescript"></a>
### [UO.PauseResumeScript](ES-UO-Topic-scripts-runtime#uo-pauseresumescript)

[Scripts y tiempo de ejecución](ES-UO-Topic-scripts-runtime)

Alterna la pausa manual de una ejecución activa. Úselo para detener temporalmente la minería u otro procedimiento sin perder su progreso actual.


<a id="api-uo-setrunmounttimer"></a>
### [UO.SetRunMountTimer](ES-UO-Topic-movement-Part-2#uo-setrunmounttimer)

[Movimiento](ES-UO-Topic-movement)

Establece el intervalo de pasos para correr a caballo. Úselo para reducir la velocidad intencionalmente o volver a la velocidad estándar. No puedes acelerar el movimiento más allá del tempo estándar con este comando.


<a id="api-uo-setrununmounttimer"></a>
### [UO.SetRunUnmountTimer](ES-UO-Topic-movement-Part-2#uo-setrununmounttimer)

[Movimiento](ES-UO-Topic-movement)

Establece el intervalo de zancada al caminar. Úselo para reducir la velocidad intencionalmente o volver a la velocidad estándar. No puedes acelerar el movimiento más allá del tempo estándar con este comando.


<a id="api-uo-setscriptname"></a>
### [UO.SetScriptName](ES-UO-Topic-scripts-runtime#uo-setscriptname)

[Scripts y tiempo de ejecución](ES-UO-Topic-scripts-runtime)

Cambia el nombre para mostrar de una ejecución activa. Ayuda a distinguir entre tareas en ejecución en la lista y a través de GetScriptName.


<a id="api-uo-startscript"></a>
### [UO.StartScript](ES-UO-Topic-scripts-runtime#uo-startscript)

[Scripts y tiempo de ejecución](ES-UO-Topic-scripts-runtime)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-stopallscripts"></a>
### [UO.StopAllScripts](ES-UO-Topic-scripts-runtime#uo-stopallscripts)

[Scripts y tiempo de ejecución](ES-UO-Topic-scripts-runtime)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-stopscript"></a>
### [UO.StopScript](ES-UO-Topic-scripts-runtime#uo-stopscript)

[Scripts y tiempo de ejecución](ES-UO-Topic-scripts-runtime)

Solicita la cancelación de un lanzamiento activo, incluido uno que está en pausa. Utilícelo cuando sea necesario completar esta ejecución en lugar de continuar más tarde.


<a id="api-uo-subexists"></a>
### [UO.SubExists](ES-UO-Topic-scripts-runtime#uo-subexists)

[Scripts y tiempo de ejecución](ES-UO-Topic-scripts-runtime)

Comprueba si el delegado C# con el nombre especificado está registrado con la ejecución actual. Este es un registro de funciones de devolución de llamada para una sesión determinada, sin buscar automáticamente métodos arbitrarios mediante la reflexión; Las entradas de archivos cargadas explícitamente también son accesibles mediante clave.


<a id="api-uo-terminate"></a>
### [UO.Terminate](ES-UO-Topic-scripts-runtime#uo-terminate)

[Scripts y tiempo de ejecución](ES-UO-Topic-scripts-runtime)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-time"></a>
### [UO.Time](ES-UO-Topic-scripts-runtime#uo-time)

[Scripts y tiempo de ejecución](ES-UO-Topic-scripts-runtime)

Lee la hora local del día de la computadora usando el número HHMMSS. Conveniente para seleccionar el tiempo de funcionamiento permitido, no para medir la duración.


<a id="api-uo-timer"></a>
### [UO.Timer](ES-UO-Topic-scripts-runtime#uo-timer)

[Scripts y tiempo de ejecución](ES-UO-Topic-scripts-runtime)

Lee el tiempo de ejecución del tiempo de ejecución actual en décimas de segundo. Adecuado para sus propios retrasos y marcas de acción.


<a id="api-uo-updatefigure"></a>
### [UO.UpdateFigure](ES-UO-Topic-client-ui#uo-updatefigure)

[Client UI](ES-UO-Topic-client-ui)

Reemplaza la descripción de una figura de mapa local existente.


<a id="api-uo-UO.Wait"></a>
### UO.Wait

[Scripts y tiempo de ejecución](ES-UO-Topic-scripts-runtime)

Pausa la ejecución del script durante el tiempo especificado.

<a id="api-uo-waiting"></a>
### [UO.Waiting](ES-UO-Topic-scripts-runtime#uo-waiting)

[Scripts y tiempo de ejecución](ES-UO-Topic-scripts-runtime)

Comprueba si las respuestas preparadas permanecen en la cola de destino.
