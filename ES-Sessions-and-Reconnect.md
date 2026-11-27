[Українська](Sessions-and-Reconnect) · [Русский](RU-Sessions-and-Reconnect) · [English](EN-Sessions-and-Reconnect) · [Deutsch](DE-Sessions-and-Reconnect) · [Français](FR-Sessions-and-Reconnect) · [Italiano](IT-Sessions-and-Reconnect) · [Español](ES-Sessions-and-Reconnect) · [繁體中文](ZH-TW-Sessions-and-Reconnect) · [日本語](JA-Sessions-and-Reconnect) · [한국어](KO-Sessions-and-Reconnect)

# Sesiones de juego y reconexión

Cambios en V65.0.3.

## Play sin conexión

Selecciona un perfil con C# habilitado y carga el archivo en su lista de scripts. Pulsa **Play** en la fila del archivo. El código inicial puede ejecutarse sin conexión. Para las acciones que requieren un mundo activo, conecta el perfil o llama a `UO.Connect()` desde el script. La conexión es asíncrona. Comprueba `UO.Connected()` antes de actuar en el juego.

## Ventana de juego

**Abrir el cliente de juego** muestra el mundo del personaje conectado en un proceso gráfico independiente. El cierre o bloqueo de la ventana conserva la conexión y los scripts en la sesión. Al volver a abrirla, se muestra el estado actual sin guardar un registro de repetición. Puede que tengas que volver a abrir algún diálogo del servidor.

## Pérdida de conexión

Si está activada la reconexión automática, se aplica la espera del perfil. Se conserva la ejecución del script. Un script que haya activado `UO.SetPauseScriptOnDisconnectStatus(1)` espera la conexión y continúa al recuperarla. La desconexión manual del servidor deja la sesión sin conexión y cancela los reintentos. **Finalizar sesión** detiene la sesión y sus scripts.

## Elegir o crear un personaje

En el acceso manual, elige el personaje en Manager. Si el servidor permite crear personajes, **Crear personaje** muestra las opciones disponibles. Manager espera la confirmación del servidor.

## Números de error

Busca el número de la notificación en la referencia de errores. El ID de diagnóstico identifica el evento concreto en el informe local.

## Dónde se guardan los datos

El catálogo de perfiles, los ajustes y las listas de scripts suelen guardarse en `Game Manager` junto al programa. La configuración gráfica y los perfiles administrados se guardan en `Data/Client` y `Data/Profiles`. Guarda una copia de tus propios scripts por separado.

[Códigos de error y solución de problemas](ES-Errors)
