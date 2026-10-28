[Українська](Information-and-Shared-Globals) · [Русский](RU-Information-and-Shared-Globals) · [English](EN-Information-and-Shared-Globals) · [Deutsch](DE-Information-and-Shared-Globals) · [Français](FR-Information-and-Shared-Globals) · [Italiano](IT-Information-and-Shared-Globals) · [Español](ES-Information-and-Shared-Globals) · [繁體中文](ZH-TW-Information-and-Shared-Globals) · [日本語](JA-Information-and-Shared-Globals) · [한국어](KO-Information-and-Shared-Globals)

# Info / Hide / Mount / Global

El origen determina la presentación: los comandos del chat gráfico abren una tabla con campos, valores, Ctrl+C y desplazamiento. Los scripts C# reciben texto sin ventanas ni cursor de objetivo, aunque el juego esté abierto. Solo se muestran datos conocidos por el cliente.

Info e InfoTile sin argumentos activan un objetivo en el chat gráfico. En un script Info() lee el último objeto objetivo o el jugador; InfoTile() el suelo bajo el jugador. serial, type y coordenadas permiten seleccionar un elemento concreto. El tercer argumento de InfoTile(x,y,map) es el mapa.

Hide oculta localmente un objeto cargado sin usar Hiding. Resend/Resync cancela esta ocultación y restaura el estado de dibujo anterior, incluso tras varios Hide. Los datos y el indicador Hidden del servidor no cambian.

Mount y Dismount envían una solicitud de uso sin doble clic manual ni ataque en modo combate. int es el serial actual del objeto de la capa Mount, no una señal de éxito. La respuesta del servidor es asíncrona: Mount puede devolver todavía 0 y Dismount el serial anterior a la retirada. Consulte después ObjAtLayer("Mount").

`UO.SetGlobal` y `UO.GetGlobal` comparten un espacio de nombres entre todos los scripts y perfiles de la misma instalación portátil, incluidas las sesiones en línea Manager/Full Client/Client y el IDE sin conexión. Las variables locales, los campos y las constantes C# permanecen en su propio ámbito y ejecución; no se convierten automáticamente en claves compartidas. Los valores almacenados son cadenas; una clave ausente devuelve `"N/A"`. Se distinguen mayúsculas; las formas `region` usan el par `region/name`. El archivo común `Manager/Game Manager/CSharp/globals.json` se relee bajo bloqueo entre procesos y persiste tras reiniciar. Las formas Shared designan explícitamente el mismo almacén. La vista `Globals` actualiza los valores compartidos sin depender del inicio de scripts, también en el IDE sin conexión.

Este ejemplo completo `shared-status.csx` escribe una clave compartida y la vuelve a leer. La variable `status` pertenece a este código C#; la clave `manual.example.status` está disponible para otros scripts y perfiles.

~~~csharp
string status = "ready";
UO.SetGlobal("manual.example.status", status);
UO.Print(UO.GetGlobal("manual.example.status"));
~~~

Configure el prefijo en C# Scripts IDE; # es un ejemplo. Separe parámetros con espacios y use comillas para un solo texto. id significa serial, type significa graphic. xy x y [z] elige el primer objeto cargado en el punto; type solo el primer resultado. El tercer argumento de InfoTile(x,y,map) es el mapa, no Z.

InfoGump() lee la última ventana activa del servidor o del cliente. ID o índice selecciona una ventana; last, LastGump y Last Gump indican la última. InfoGumps devuelve la lista sin los inspectores. Solo los comandos gráficos abren la tabla.

- [UO.Info](ES-API-UO-Info)
- [UO.InfoTile](ES-API-UO-InfoTile)
- [UO.InfoGump](ES-API-UO-InfoGump)
- [UO.InfoGumps](ES-API-UO-InfoGumps)
- [UO.InfoColor](ES-API-UO-InfoColor)
- [UO.InfoFindList](ES-API-UO-InfoFindList)
- [UO.Hide](ES-API-UO-Hide)
- [UO.Mount](ES-API-UO-Mount)
- [UO.Dismount](ES-API-UO-Dismount)
- [UO.SetGlobal](ES-API-UO-SetGlobal)
- [UO.GetGlobal](ES-API-UO-GetGlobal)
- [UO.SetGlobalShared](ES-API-UO-SetGlobalShared)
- [UO.GetGlobalShared](ES-API-UO-GetGlobalShared)
