[Українська](Manager-Workspace-and-Journals) · [Русский](RU-Manager-Workspace-and-Journals) · [English](EN-Manager-Workspace-and-Journals) · [Deutsch](DE-Manager-Workspace-and-Journals) · [Français](FR-Manager-Workspace-and-Journals) · [Italiano](IT-Manager-Workspace-and-Journals) · [Español](ES-Manager-Workspace-and-Journals) · [繁體中文](ZH-TW-Manager-Workspace-and-Journals) · [日本語](JA-Manager-Workspace-and-Journals) · [한국어](KO-Manager-Workspace-and-Journals)

# Manager: ventanas, registros y mapa

Manager y Full_Client comparten una sesión de juego. Cerrar la ventana del juego no la termina. Las ventanas, paneles seleccionados, filtros y borradores se guardan en Game Manager. Restaurar un borrador nunca lo envía automáticamente.

El chat del juego muestra mensajes del servidor, habla, gritos, grupo, gremio, alianza, susurros, gestos, hechizos, chat de GM y chat global. Las casillas controlan qué categorías se ven. El chat global muestra el canal y el remitente.

El registro de scripts reúne salida, depuración y errores de ejecución, incluidos `UO.Print`, `UO.AddToSystemJournal` y `UO.AddToSystemJournalEx`. Muestra la salida de una sesión de scripts activa incluso si el personaje está desconectado. Los diagnósticos del código incompleto se muestran en IDE Problems.

En el campo de mensajes de Manager, `/`, `\` y `|` envían el texto al grupo, al gremio y a la alianza. Por ejemplo, `/2 hola` envía un mensaje privado al segundo miembro del grupo. Para enviar, el personaje seleccionado debe estar en el juego.

Define las últimas líneas por registro, por ejemplo 50 o 100. Las nuevas desplazan las más antiguas. 0 desactiva este recorte; el límite protector es 2000 líneas por personaje. La vista de todos los personajes también muestra las últimas N líneas, conservando separados sus historiales. Los ajustes se conservan al reiniciar; no se envía ningún comando para borrar el diario del juego.

El mapa de Manager muestra solo el último punto de muerte de cada personaje. La siguiente muerte reemplaza el anterior. Cambiar perfiles o capas y reiniciar no restaura los marcadores antiguos.

```csharp
UO.Print("Script started");
UO.AddToSystemJournal("Script journal message");
```

[Home](ES-Home) · [C#](ES-CSharp-Language-Manual) · [UO API](ES-UO-API-by-Topic)

<a name="manager-bad-newbie-defaults"></a>
## Panel BadNewbie: opciones independientes

El panel BadNewbie está disponible en la barra lateral y el espacio de trabajo de Manager y puede separarse en otra ventana. El perfil elegido tiene 22 opciones independientes, incluidas ViewRange, AutoCloseDoors e IgnoreStaminaCheck. Se puede editar y guardar sin conexión o con el módulo desactivado.

Son valores del motor para futuras ejecuciones, separados del Profile gráfico del cliente. Los scripts activos conservan sus valores. El estado indica si la aplicación es inmediata o queda guardada para después. Las revisiones y actualizaciones entre ventanas protegen los datos nuevos y los de otros perfiles.

Archivo portátil: `Game Manager/BadNewbie/<profileGuidN>.json`. Al iniciar, solo un archivo guardado existente sustituye los valores predeterminados; sin él se mantienen los del motor. Consulte las [opciones de ejecución](ES-Script-Gameplay-Settings).
