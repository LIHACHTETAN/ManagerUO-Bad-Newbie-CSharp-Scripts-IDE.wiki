[Українська](Runtime-API-09-Client-Control) · [Русский](RU-Runtime-API-09-Client-Control) · [English](EN-Runtime-API-09-Client-Control) · [Deutsch](DE-Runtime-API-09-Client-Control) · [Français](FR-Runtime-API-09-Client-Control) · [Italiano](IT-Runtime-API-09-Client-Control) · [Español](ES-Runtime-API-09-Client-Control) · [繁體中文](ZH-TW-Runtime-API-09-Client-Control) · [日本語](JA-Runtime-API-09-Client-Control) · [한국어](KO-Runtime-API-09-Client-Control)

# Tiempo de ejecución API - Gestión de clientes

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Cada equipo abre una tarjeta con firmas C#, parámetros y varios ejemplos independientes.

<a id="api-uo-click"></a>
### [UO.Click](ES-UO-Topic-mouse-keyboard#uo-click)

[Ratón y teclado](ES-UO-Topic-mouse-keyboard)

Hace un solo clic (que no debe confundirse con el uso de una mira) en un objeto, lo que generalmente muestra el nombre del objeto.

<a id="api-uo-clickonobject"></a>
### [UO.ClickOnObject](ES-UO-Topic-items#uo-clickonobject)

[Objetos](ES-UO-Topic-items)

Envía un solo clic en un objeto con el ObjID especificado.

<a id="api-uo-clienthide"></a>
### [UO.ClientHide](ES-UO-Topic-client-ui#uo-clienthide)

[Client UI](ES-UO-Topic-client-ui)

Hace que el serial especificado se oculte localmente a través del puente del cliente. Devuelve 1 después de la llamada, por lo que este resultado no prueba que el objeto existiera o estuviera oculto. Para selección interactiva, use Hide().

<a id="api-uo-hide"></a>
### [UO.Hide](ES-UO-Topic-client-ui#uo-hide)

[Client UI](ES-UO-Topic-client-ui)

Sin argumento, habilita una mira para ocultar localmente un elemento o personaje. Hide(serial) oculta el objeto cargado especificado en el lado del cliente. No puedes esconderte. El objeto del servidor no se elimina, la habilidad Ocultar no se aplica; Las actualizaciones del servidor pueden hacer que el objeto vuelva a ser visible.

<a id="api-uo-lclick"></a>
### [UO.LClick](ES-UO-Topic-mouse-keyboard#uo-lclick)

[Ratón y teclado](ES-UO-Topic-mouse-keyboard)

Mueve el puntero a x,y y emula un clic simple/doble izquierdo/derecho según el nombre del comando. Las coordenadas se refieren a la ventana del cliente, no a las celdas del mundo del juego.

<a id="api-uo-ldblclick"></a>
### [UO.LDblClick](ES-UO-Topic-mouse-keyboard#uo-ldblclick)

[Ratón y teclado](ES-UO-Topic-mouse-keyboard)

Mueve el puntero a x,y y emula un clic simple/doble izquierdo/derecho según el nombre del comando. Las coordenadas se refieren a la ventana del cliente, no a las celdas del mundo del juego.

<a id="api-uo-rclick"></a>
### [UO.RClick](ES-UO-Topic-mouse-keyboard#uo-rclick)

[Ratón y teclado](ES-UO-Topic-mouse-keyboard)

Mueve el puntero a x,y y emula un clic simple/doble izquierdo/derecho según el nombre del comando. Las coordenadas se refieren a la ventana del cliente, no a las celdas del mundo del juego.

<a id="api-uo-rdblclick"></a>
### [UO.RDblClick](ES-UO-Topic-mouse-keyboard#uo-rdblclick)

[Ratón y teclado](ES-UO-Topic-mouse-keyboard)

Mueve el puntero a x,y y emula un clic simple/doble izquierdo/derecho según el nombre del comando. Las coordenadas se refieren a la ventana del cliente, no a las celdas del mundo del juego.
