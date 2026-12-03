# Cuándo usar los comandos UO

[Коли використовувати команди UO](API-When-to-Use) · [When to use UO commands](EN-API-When-to-Use) · [Когда использовать команды UO](RU-API-When-to-Use) · [Wann UO-Befehle sinnvoll sind](DE-API-When-to-Use) · [Quand utiliser les commandes UO](FR-API-When-to-Use) · [Quando usare i comandi UO](IT-API-When-to-Use) · [Cuándo usar los comandos UO](ES-API-When-to-Use) · [何時使用 UO 命令](ZH-TW-API-When-to-Use) · [UO コマンドの使いどころ](JA-API-When-to-Use) · [UO 명령을 쓰는 경우](KO-API-When-to-Use)

[A–Z](ES-Runtime-API-Alphabetical-Index)

## Personajes y objetos

| Comando | Situación |
| --- | --- |
| [UO.GetHP](ES-UO-Topic-character-Part-2#uo-gethp) · [UO.GetMaxHP](ES-UO-Topic-character-Part-2#uo-getmaxhp) | Compara la salud actual y máxima con tu umbral antes de curarte o retirarte. |
| [UO.FindType](ES-UO-Topic-search-Part-2#uo-findtype) · [UO.GetFoundItems](ES-UO-Topic-search-Part-2#uo-getfounditems) | Usa FindType para localizar un tipo de objeto conocido. Llama a GetFoundItems inmediatamente si necesitas todas las coincidencias de la búsqueda. |
| [UO.GetWorldItems](ES-UO-Topic-search-Part-2#uo-getworlditems) | Para obtener una lista filtrada de objetos cargados, usa GetWorldItems una vez y reutiliza el resultado. |

## Movimiento y objetivos

| Comando | Situación |
| --- | --- |
| [UO.MoveXY](ES-UO-Topic-movement#uo-movexy) · [UO.MoveXYZ](ES-UO-Topic-movement#uo-movexyz) | Usa MoveXY para un destino X/Y. Si necesitas un piso o una altura concretos, usa MoveXYZ. |
| [UO.GetPathArray3D](ES-UO-Topic-movement#uo-getpatharray3d) | Calcula la ruta sin mover al personaje para comparar los pasos o saber si se puede alcanzar un destino. |
| [UO.Follow](ES-UO-Topic-movement#uo-follow) · [UO.FollowState](ES-API-UO-FollowState) · [UO.MoverStop](ES-UO-Topic-movement#uo-moverstop) | Follow te mueve mientras se ejecuta otro código. Consulta su estado con FollowState y detenlo con MoverStop. Comprueba por separado la llegada. |
| [UO.moveHiddenObstacleRadius](ES-API-UO-moveHiddenObstacleRadius) | Fija el radio antes de moverte si el desvío de un paso rechazado por el servidor necesita más espacio. Las paredes y puertas normales siguen las reglas habituales. |
| [UO.WaitTargetObject](ES-UO-Topic-targeting#uo-waittargetobject) · [UO.CancelTarget](ES-UO-Topic-targeting#uo-canceltarget) | Prepara un objeto conocido como objetivo de la próxima acción con WaitTargetObject. Limpia con CancelTarget el cursor que quede al finalizar o abandonar la acción. |

## Mensajes, ventanas y sesiones

| Comando | Situación |
| --- | --- |
| [UO.Print](ES-UO-Topic-client-ui#uo-print) · [UO.CharPrint](ES-UO-Topic-client-ui#uo-charprint) · [UO.UOSay](ES-UO-Topic-speech-chat#uo-uosay) | Usa `Print` para mostrar el estado del script abajo a la izquierda de la ventana del juego y en el diario. `CharPrint` muestra texto encima de un objeto visible. `UOSay` envía una frase al servidor de juego. |
| [UO.WaitJournalLine](ES-UO-Topic-journal-Part-2#uo-waitjournalline) · [UO.WaitJournalLineSystem](ES-UO-Topic-journal-Part-2#uo-waitjournallinesystem) | Si una acción debe producir una línea en el diario, guarda la hora de inicio antes de ejecutarla y usa `WaitJournalLine`. Elige `WaitJournalLineSystem` para buscar en las líneas del sistema. Un plazo positivo en milisegundos limita la espera y 0 espera indefinidamente. |
| [UO.Info](ES-UO-Topic-diagnostics-introspection#uo-info) · [UO.InfoColor](ES-UO-Topic-diagnostics-introspection#uo-infocolor) · [UO.InfoTile](ES-UO-Topic-diagnostics-introspection#uo-infotile) | Usa `Info` para los datos de un objeto, `InfoColor` para su tono e `InfoTile` para una casilla del mapa. Una llamada sin argumentos en el cliente gráfico abre la selección de objetivo. En un script, pasa el número de serie o las coordenadas conocidas y utiliza el texto devuelto. |
| [UO.WaitForTarget](ES-UO-Topic-targeting#uo-waitfortarget) · [UO.CancelTarget](ES-UO-Topic-targeting#uo-canceltarget) · [UO.CancelWaitTarget](ES-UO-Topic-targeting#uo-cancelwaittarget) | Tras una acción que solicita un cursor de objetivo, espéralo con `WaitForTarget` y un límite en milisegundos. Comprueba el resultado antes de seleccionar. Si queda el cursor abierto, `CancelTarget` lo cierra y vacía la cola. `CancelWaitTarget` solo vacía la cola. |
| [UO.WaitMenu](ES-UO-Topic-menus-context-menus#uo-waitmenu) · [UO.CancelMenu](ES-UO-Topic-menus-context-menus#uo-cancelmenu) | Para elegir una opción en un menú clásico, registra el título y el texto de la opción con `WaitMenu` antes de abrirlo. Así preparas una respuesta automática. Usa `CancelMenu` para quitar el manejo pendiente cuando ya no lo necesites. |
| [UO.GetGumpsCount](ES-UO-Topic-gumps#uo-getgumpscount) · [UO.GetGumpInfo](ES-UO-Topic-gumps#uo-getgumpinfo) · [UO.NumGumpButton](ES-UO-Topic-gumps#uo-numgumpbutton) | Cuando se abra un gump, consulta el número de ventanas con `GetGumpsCount` e identifica la correcta con `GetGumpInfo`. Pasa su índice actual y el ID del botón a `NumGumpButton`. Busca de nuevo el índice si cambian las ventanas abiertas. |
| [UO.Connect](ES-UO-Topic-client-connection#uo-connect) · [UO.Connected](ES-UO-Topic-client-connection#uo-connected) · [UO.Disconnect](ES-UO-Topic-client-connection#uo-disconnect) | Llama a `Connect` para solicitar el inicio de sesión manual. Comprueba `Connected` antes de actuar en el mundo, porque la conexión se establece después de la solicitud. `Disconnect` cierra la conexión del juego y la reconexión automática puede volver a abrirla. |
| [UO.SetARStatus](ES-UO-Topic-character-Part-4#uo-setarstatus) · [UO.SetPauseScriptOnDisconnectStatus](ES-UO-Topic-scripts-runtime#uo-setpausescriptondisconnectstatus) | Usa `SetARStatus(1)` para permitir la reconexión automática. Si los scripts deben quedar en pausa durante el corte, configura también `SetPauseScriptOnDisconnectStatus(1)`. La pausa y la reconexión tienen ajustes distintos. |
| [UO.StartScript](ES-UO-Topic-scripts-runtime#uo-startscript) · [UO.GetScriptsList](ES-UO-Topic-scripts-runtime#uo-getscriptslist) · [UO.GetScriptState](ES-UO-Topic-scripts-runtime#uo-getscriptstate) | Usa `StartScript` para iniciar un archivo guardado mediante su ruta. `0xFFFF` indica un fallo de inicio. Si se ejecuta correctamente, se devuelve el número de scripts. Obtén los índices actuales para `GetScriptState` con `GetScriptsList`. |
| [UO.SetGlobalShared](ES-API-UO-SetGlobalShared) · [UO.GetGlobalShared](ES-API-UO-GetGlobalShared) | Para compartir un estado breve entre perfiles con el mismo almacén, escríbelo con `SetGlobalShared` y léelo con `GetGlobalShared`. Una clave inexistente devuelve `N/A`. Escribe cuando cambie el valor para evitar escrituras repetidas en el archivo. |
