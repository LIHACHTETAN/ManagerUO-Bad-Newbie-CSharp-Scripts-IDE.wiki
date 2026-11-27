[Українська](Manager-Workspace-and-Journals) · [Русский](RU-Manager-Workspace-and-Journals) · [English](EN-Manager-Workspace-and-Journals) · [Deutsch](DE-Manager-Workspace-and-Journals) · [Français](FR-Manager-Workspace-and-Journals) · [Italiano](IT-Manager-Workspace-and-Journals) · [Español](ES-Manager-Workspace-and-Journals) · [繁體中文](ZH-TW-Manager-Workspace-and-Journals) · [日本語](JA-Manager-Workspace-and-Journals) · [한국어](KO-Manager-Workspace-and-Journals)

# Manager: ventanas, registros y mapa

Manager, Full_Client y Client usan la sesión de juego activa del perfil seleccionado. Cerrar la ventana del juego no la termina. Las ventanas, paneles seleccionados, filtros y borradores se guardan en Game Manager. Restaurar un borrador nunca lo envía automáticamente.

El chat del juego contiene mensajes del servidor, habla, gritos, grupo, gremio y alianza, con casillas por categoría. El registro de scripts reúne salida, depuración y errores de ejecución, incluidos UO.Print, UO.AddToSystemJournal y UO.AddToSystemJournalEx. Los diagnósticos del código incompleto durante la edición permanecen en IDE Problems.

Define las últimas líneas por registro, por ejemplo 50 o 100. Las nuevas desplazan las más antiguas. 0 desactiva este recorte; el límite protector es 2000 líneas por personaje. La vista de todos los personajes también muestra las últimas N líneas, conservando separados sus historiales. Los ajustes se conservan al reiniciar; no se envía ningún comando para borrar el diario del juego.

El mapa de Manager muestra solo el último punto de muerte de cada personaje. La siguiente muerte reemplaza el anterior. Cambiar perfiles o capas y reiniciar no restaura los marcadores antiguos.

```csharp
UO.Print("Script started");
UO.AddToSystemJournal("Script journal message");
```

[Home](ES-Home) · [C#](ES-CSharp-Language-Manual) · [UO API](ES-UO-API-by-Topic)

<a name="manager-bad-newbie-defaults"></a>
## Panel Bad Newbie: opciones independientes

El panel Bad Newbie está disponible en la barra lateral y el espacio de trabajo de Manager y puede separarse en otra ventana. El perfil elegido tiene 22 opciones independientes, incluidas ViewRange, AutoCloseDoors e IgnoreStaminaCheck. Se puede editar y guardar sin conexión o con el módulo desactivado.

Son valores del motor para futuras ejecuciones, separados del Profile gráfico del cliente. Los scripts activos conservan sus valores. El estado indica si la aplicación es inmediata o queda guardada para después. Las revisiones y actualizaciones entre ventanas protegen los datos nuevos y los de otros perfiles.

Archivo portátil: `Game Manager/Bad Newbie/<profileGuidN>.json`. Al iniciar, solo un archivo guardado existente sustituye los valores predeterminados; sin él se mantienen los del motor. Consulte las [opciones de ejecución](ES-Script-Gameplay-Settings).

[Sesiones de juego y reconexión](ES-Sessions-and-Reconnect)
