[Українська](Session-Workflow) · [Русский](RU-Session-Workflow) · [English](EN-Session-Workflow) · [Deutsch](DE-Session-Workflow) · [Français](FR-Session-Workflow) · [Italiano](IT-Session-Workflow) · [Español](ES-Session-Workflow) · [繁體中文](ZH-TW-Session-Workflow) · [日本語](JA-Session-Workflow) · [한국어](KO-Session-Workflow)

# Trabajar con una sesión de Manager

V70.0.2 Rev 10

En Manager puedes iniciar el script seleccionado antes de conectarte. Las acciones en el mundo necesitan conexión. `UO.Connect()` inicia una conexión asíncrona con los ajustes guardados del perfil. Comprueba `UO.Connected()` antes de actuar.

La ventana del juego tiene su propio proceso. Al cerrarla o si deja de responder, la conexión y los scripts permanecen en la sesión. La nueva ventana recibe el estado actual del mundo y de los contenedores. Puede ser necesario volver a abrir los diálogos del servidor.

Si se pierde la conexión, `UO.SetPauseScriptOnDisconnectStatus(1)` pausa la ejecución actual en un punto controlado y permite reanudarla al reconectar. Terminar la sesión en Manager también detiene sus scripts.

El catálogo de perfiles, los ajustes y las listas de scripts suelen guardarse en `Game Manager` junto al programa. La configuración gráfica y los perfiles administrados se guardan en `Data/Client` y `Data/Profiles`. Guarda una copia de tus propios scripts por separado.

<!-- MANAGER-WORKFLOW-REV10 -->

## Instancias de ManagerUO y duración de la sesión

Cada instancia abierta de ManagerUO tiene su propio SessionHost para los perfiles que ejecuta. Las instancias que usan la misma carpeta de datos comparten el catálogo y los ajustes guardados. Las conexiones, los mundos de juego y los scripts en ejecución pertenecen a la instancia que los inició. Al cerrar la ventana de juego, la sesión sigue activa. Al detener un perfil, se cierra su sesión y se detienen sus scripts.

## Conectar el grupo y volver a conectar

Conectar todo el grupo incluye los perfiles ocultos por el filtro. ManagerUO omite los perfiles activos, conecta los demás y muestra un resumen. Si falla un perfil, las otras solicitudes siguen en curso.

Activa la reconexión automática por perfil. El retardo va de 1 a 3600 segundos. El servidor puede imponer una espera mayor. Una desconexión o un error temporal permite volver a intentarlo. Corrige los errores de cuenta o protocolo antes de volver a conectar. Desconectar cancela cualquier intento pendiente.

La conexión y la pausa del script se controlan por separado. `UO.SetPauseScriptOnDisconnectStatus(1)` pone en pausa la ejecución actual en un punto de control hasta que vuelva la conexión. Si la pausa está desactivada, el trabajo sin conexión puede continuar. Comprueba `UO.Connected()` antes de actuar en el mundo del juego.

[Ajustes y perfiles](ES-Settings-and-Profiles) · [Diagnóstico del IDE](ES-Troubleshooting)

[Errors](ES-Errors) · [API](ES-Runtime-API-Manual)
