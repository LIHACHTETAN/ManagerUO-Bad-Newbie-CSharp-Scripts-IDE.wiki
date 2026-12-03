# Inicio de AutoLoad y de scripts C# normales

Manager y Full Client ejecutan los scripts C# de cada personaje en su sesión. Estos métodos internos seleccionan AutoLoad, preparan el archivo y procesan los comandos. La aceptación permite iniciar el procesamiento. El resultado llega al terminar.

| Método interno | Propósito | Entradas | Resultado | Llamadas |
| --- | --- | --- | --- | --- |
| `CaptureAutoloadControls` | Recoge el estado de los controles de AutoLoad. | Perfil del personaje y acción de AutoLoad en curso. | Lista de archivos, ruta elegida, estado, mensaje y número de acción. | `GetAutoloadFileNames`, `SelectKnownAutoloadFileName` |
| `TrySetSelectedAutoloadFile` | Elige un archivo AutoLoad existente y guarda el cambio de perfil. | Nombre del archivo y permiso para seleccionar el predeterminado. | Verdadero si se acepta el archivo, incluso si ya estaba seleccionado. | `OnSelectedAutoloadSelectionChanged`, `ProfileManager.SaveCurrentProfile` |
| `RequestSelectedAutoloadAction` | Solicita cargar, recargar o descargar. | Acción, indicador de inicio y función de finalización opcional. | Aceptación de la solicitud. La función recibe el resultado y un mensaje. | `RequestIdeFileRemoval`, `ReadSelectedAutoloadForAction` |
| `ReadSavedLaunchSourceAsync` | Lee el código guardado o reutiliza el texto de una versión verificada. | Ruta completa y token de cancelación. | Texto fuente y marca de versión cuando el sistema de archivos la admite. | `FileContentHash.CaptureStamp` |
| `GetLaunchProcedures` | Encuentra procedimientos, comprueba dependencias y prepara el inicio. | Código, rutas, datos de sesión y nombre de procedimiento opcional. | Procedimientos encontrados y, si es posible, datos de inicio reutilizables. | `CSharpLaunchCatalogue.DependenciesAreCurrent`, `CSharpScriptEngine.PrepareSubmissionLaunchAsync`, `DiscoverProcedures` |
| `ReloadFileCore` | Actualiza los procedimientos de un script normal tras leerlo o editarlo. | Ruta, texto opcional del editor y número de solicitud. | Procedimientos actualizados o error de lectura. | `ReadSavedLaunchSourceAsync`, `GetLaunchProcedures`, `QueueLaunchPreparation` |
| `RunChatCommandCore` | Analiza el comando de chat. `UO.Method(...)` evita la búsqueda en el archivo AutoLoad seleccionado. | Comando y solicitud de inicio opcional. | Indica si el comando se aceptó o procesó. | `ParseChatCommand`, `ExecuteInlineScriptCommand`, `QueueSelectedAutoloadCommand` |
| `BeginSelectedAutoloadPreparation` | Vincula la preparación con la selección AutoLoad actual. | Número de acción, token de sesión y token padre opcional. | Origen de cancelación vinculado a los tokens recibidos. | `CancellationTokenSource.CreateLinkedTokenSource` |

El archivo guardado se vuelve a leer si cambia su identidad o su fecha de modificación. Las dependencias se comprueban por separado. Cambiar de AutoLoad cancela la preparación anterior. Los scripts en curso conservan su código. Descargar o recargar AutoLoad explícitamente detiene los procedimientos del archivo seleccionado.

[Reglas de inicio de AutoLoad](ES-AutoLoad-and-Macros#autoload-launch-rules) · [Ejecución de los comandos del motor](ES-Runtime-Call-Flow)
