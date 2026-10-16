[Українська](Information-and-Shared-Globals) · [Русский](RU-Information-and-Shared-Globals) · [English](EN-Information-and-Shared-Globals) · [Deutsch](DE-Information-and-Shared-Globals) · [Français](FR-Information-and-Shared-Globals) · [Italiano](IT-Information-and-Shared-Globals) · [Español](ES-Information-and-Shared-Globals) · [繁體中文](ZH-TW-Information-and-Shared-Globals) · [日本語](JA-Information-and-Shared-Globals) · [한국어](KO-Information-and-Shared-Globals)

# Info / Hide / Mount / Global

Las consultas Info devuelven datos al script y, con la ventana del juego conectada, abren además una tabla con campos y valores separados, divisores, selección, Ctrl+C y desplazamiento. Sin renderizador no crean controles gráficos. Solo se muestran datos disponibles en el cliente.

Info inspecciona objetos o personajes; InfoTile terreno y estáticos; InfoGump una ventana del servidor; InfoGumps todas las ventanas activas. Sin argumentos Info e InfoTile solicitan un objetivo gráfico. Sin ventana indique serial o coordenadas; el texto sin argumentos es la solicitud de objetivo.

Hide oculta localmente un objeto cargado sin usar la habilidad Hiding. No oculta al propio jugador. Sin parámetros solicita objetivo; serial actúa directamente; type y coordenadas seleccionan un objeto coincidente.

Mount y Dismount envían una solicitud de uso sin doble clic manual ni ataque en modo combate. int es el serial actual del objeto de la capa Mount, no una señal de éxito. La respuesta del servidor es asíncrona: Mount puede devolver todavía 0 y Dismount el serial anterior a la retirada. Consulte después ObjAtLayer("Mount").

SetGlobal y GetGlobal comparten valores entre todos los scripts, perfiles y procesos Full Client/Client. Los valores son cadenas; una clave ausente devuelve "N/A". Se distingue mayúsculas; las formas region usan region/name. Manager/Game Manager/CSharp/globals.json persiste y se relee bajo bloqueo entre procesos. Las formas Shared usan el mismo almacén.

Configure el prefijo en C# Scripts IDE; # es un ejemplo. Separe parámetros con espacios y use comillas para un solo texto. id significa serial, type significa graphic. xy x y [z] elige el primer objeto cargado en el punto; type solo el primer resultado. El tercer argumento de InfoTile(x,y,map) es el mapa, no Z.

InfoGump() e InfoGump last / Info Gump Last Gump leen la última ventana activa del servidor. Un ID selecciona una ventana concreta. El inspector no reemplaza al último gump del servidor. InfoGumps devuelve la lista y la muestra cuando hay renderizador.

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
