[Українська](Runtime-API-09-Client-Control) · [Русский](RU-Runtime-API-09-Client-Control) · [English](EN-Runtime-API-09-Client-Control) · [Deutsch](DE-Runtime-API-09-Client-Control) · [Français](FR-Runtime-API-09-Client-Control) · [Italiano](IT-Runtime-API-09-Client-Control) · [Español](ES-Runtime-API-09-Client-Control) · [繁體中文](ZH-TW-Runtime-API-09-Client-Control) · [日本語](JA-Runtime-API-09-Client-Control) · [한국어](KO-Runtime-API-09-Client-Control)

# Tiempo de ejecución API - Gestión de clientes

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Cada equipo abre una tarjeta con firmas C#, parámetros y varios ejemplos independientes.

<a id="api-uo-click"></a>
### [UO.Click](ES-API-UO-Click)

[Ratón y teclado](ES-UO-Topic-mouse-keyboard)

Hace un solo clic (que no debe confundirse con el uso de una mira) en un objeto, lo que generalmente muestra el nombre del objeto.

<a id="api-uo-clickonobject"></a>
### [UO.ClickOnObject](ES-API-UO-ClickOnObject)

[Objetos](ES-UO-Topic-items)

Envía un solo clic en un objeto con el ObjID especificado.

<a id="api-uo-clienthide"></a>
### [UO.ClientHide](ES-API-UO-ClientHide)

[Client UI](ES-UO-Topic-client-ui)

Hace que el serial especificado se oculte localmente a través del puente del cliente. Devuelve 1 después de la llamada, por lo que este resultado no prueba que el objeto existiera o estuviera oculto. Para selección interactiva, use Hide().

<a id="api-uo-hide"></a>
### [UO.Hide](ES-API-UO-Hide)

[Client UI](ES-UO-Topic-client-ui)

Sin argumento, habilita una mira para ocultar localmente un elemento o personaje. Hide(serial) oculta el objeto cargado especificado en el lado del cliente. No puedes esconderte. El objeto del servidor no se elimina, la habilidad Ocultar no se aplica; Las actualizaciones del servidor pueden hacer que el objeto vuelva a ser visible.

<a id="api-uo-lclick"></a>
### [UO.LClick](ES-API-UO-LClick)

[Ratón y teclado](ES-UO-Topic-mouse-keyboard)

Mueve el puntero a x,y y emula un clic simple/doble izquierdo/derecho según el nombre del comando. Las coordenadas se refieren a la ventana del cliente, no a las celdas del mundo del juego.

<a id="api-uo-ldblclick"></a>
### [UO.LDblClick](ES-API-UO-LDblClick)

[Ratón y teclado](ES-UO-Topic-mouse-keyboard)

Mueve el puntero a x,y y emula un clic simple/doble izquierdo/derecho según el nombre del comando. Las coordenadas se refieren a la ventana del cliente, no a las celdas del mundo del juego.

<a id="api-uo-rclick"></a>
### [UO.RClick](ES-API-UO-RClick)

[Ratón y teclado](ES-UO-Topic-mouse-keyboard)

Mueve el puntero a x,y y emula un clic simple/doble izquierdo/derecho según el nombre del comando. Las coordenadas se refieren a la ventana del cliente, no a las celdas del mundo del juego.

<a id="api-uo-rdblclick"></a>
### [UO.RDblClick](ES-API-UO-RDblClick)

[Ratón y teclado](ES-UO-Topic-mouse-keyboard)

Mueve el puntero a x,y y emula un clic simple/doble izquierdo/derecho según el nombre del comando. Las coordenadas se refieren a la ventana del cliente, no a las celdas del mundo del juego.
