[Українська](Settings-Enhanced-Map) · [Русский](RU-Settings-Enhanced-Map) · [English](EN-Settings-Enhanced-Map) · [Deutsch](DE-Settings-Enhanced-Map) · [Français](FR-Settings-Enhanced-Map) · [Italiano](IT-Settings-Enhanced-Map) · [Español](ES-Settings-Enhanced-Map) · [繁體中文](ZH-TW-Settings-Enhanced-Map) · [日本語](JA-Settings-Enhanced-Map) · [한국어](KO-Settings-Enhanced-Map)

# EnhancedMap: servidor, participantes y mapa compartido

Los mapas integrados de Manager y Full Client se conectan a un servidor EnhancedMap compatible. Ambos programas comparten los perfiles de servidor, los datos del mapa y la conexión al servidor del mapa.

Cuando Manager es la ventana activa, EnhancedMap envía las coordenadas del personaje del perfil seleccionado. Cuando está activa una ventana de juego de Full Client, EnhancedMap envía las coordenadas del personaje de esa ventana. El cambio de origen mantiene la conexión al servidor del mapa. En Manager puedes seleccionar un personaje conectado aunque su ventana de juego esté cerrada.

## Conexión

1. En Manager, abre la sección de conexión del mapa. En Full Client, haz clic con el botón derecho en el mapa y selecciona **Servidor EnhancedMap**. Los ajustes de conexión, la lista de perfiles y los submenús de Full Client usan el estilo oscuro y translúcido del menú contextual. Añade un perfil de servidor.
2. Introduce nombre del perfil, dirección, puerto y usuario del servidor del mapa, y guarda. El puerto habitual es 8887; utiliza el de tu servidor.
3. Introduce la contraseña y conecta. El administrador del servidor del mapa proporciona las credenciales.
4. Si lo necesitas, activa guardar contraseña, conexión automática y reconexión, con su intervalo.

Puedes abrir los ajustes de EnhancedMap durante la partida. Manager comprueba los datos actuales del perfil de servidor seleccionado al leer su contraseña guardada.

## Participantes, cámara y mensajes

- La lista muestra usuarios de la misma sala. Salud, aguante y maná recibidos se muestran por separado.
- Mostrar en el mapa centra la vista; seguir mueve la cámara según la posición del participante. La acción de movimiento del mapa mueve al personaje.
- Haz clic derecho en el mapa y elige **Ir a ubicación**. El diálogo oscuro y translúcido admite `X,Y`, `X,Y,Z` o coordenadas de sextante. **Mostrar coordenadas** centra el mapa. **Caminar a las coordenadas** y **Correr a las coordenadas** mueven al personaje.
- El chat envía texto a los participantes. Las marcas compartidas contienen coordenadas, mapa y descripción; puedes borrar tus propias marcas.
- Una alerta transmite coordenadas. Panic activa la señal de ayuda en los datos del personaje hasta desactivarla, salir del juego o cambiar de conexión.
- Un usuario puede seguir conectado al servidor del mapa después de salir del juego. La posición restablecida 0,0 no se dibuja.

## Almacenamiento y compatibilidad

Los ajustes se guardan en `Game Manager/Enhanced Map/connections.json`. Las contraseñas de conexión están protegidas para el usuario actual de Windows y se guardan en la misma carpeta portátil. Vuelve a introducirlas en otro ordenador. Los perfiles de servidor son compartidos; el servidor elegido pertenece al perfil de cada personaje.

Se admiten los protocolos binarios EnhancedMap 2 y 3. Un servidor incompatible muestra la causa y una solución. El texto del protocolo usa Latin-1: sustituye los caracteres no admitidos. Importa Definitions, Icon y Maps desde los datos del mapa; las imágenes no válidas tienen su propio diagnóstico.

## Comandos del servidor

El rol mínimo es 1 para administrador de sala y 2 para administrador del servidor. Las contraseñas de adduser, addroom, setpassword y setroompassword se introducen en el campo oculto separado y no figuran en los parámetros de texto de la tabla. El servidor comprueba los permisos.

| Comando | Parámetros de texto | Rol mínimo |
| --- | --- | --- |
| `adduser` | usuario sala nivel | 1 |
| `removeuser` | usuario | 1 |
| `addroom` | sala | 2 |
| `removeroom` | sala | 2 |
| `setpassword` | usuario | 1 |
| `setroom` | usuario sala | 2 |
| `allusersonline` | — | 2 |
| `userinfo` | usuario | 2 |
| `kick` | usuario | 1 |
| `ban` | usuario | 1 |
| `enableuser` | usuario | 1 |
| `allusersinroom` | sala (opcional) | 1 |
| `allusers` | — | 2 |
| `statistics` | — | 2 |
| `setprivileges` | usuario nivel | 2 |
| `setloginsys` | 0 o 1 | 2 |
| `setroompassword` | sala | 2 |
| `getroompassword` | sala | 2 |
| `allrooms` | — | 2 |
| `getport` | — | 2 |
| `setkicktime` | segundos | 2 |
| `setmaxusersconnection` | cantidad | 2 |
| `sendmsg` | mensaje | 2 |

sendmsg depende de la versión del servidor. El servidor también determina reglas de las salas, cuentas y comandos disponibles.

## Coordenadas en C#

Ejemplo .csx breve y completo para un personaje conectado. No requiere declarar Main.

```csharp
var characterX = UO.GetX("self");
var characterY = UO.GetY("self");
UO.Print($"X={characterX}; Y={characterY}");
```

[UO.GetX](ES-UO-Commands-15#entry-api-uo-getx) · [UO.GetY](ES-UO-Commands-15#entry-api-uo-gety) · [C# Scripts IDE](ES-CSharp-IDE)

## Controles del mapa de Manager

Los botones, opciones, conexiones, marcadores, coordenadas y distancias están encima del mapa. El lienzo comienza debajo de los controles. En ventanas estrechas los controles pasan a otras filas; con poca altura la barra permite desplazamiento. Los menús y paneles permanecen dentro de los límites visibles del mapa, tanto en la pestaña de Manager como en una ventana separada.


<!-- ENHANCEDMAP-CONTEXT-ENTRY -->
## Abrir EnhancedMap en el cliente gráfico

En Full_Client, pulse con el botón derecho dentro del mapa y elija **Servidor EnhancedMap** en la parte central del menú contextual. Se abre la ventana existente de conexiones, participantes, chat, marcas y comandos; al elegirlo otra vez se trae esa ventana al frente. Se ha retirado el botón separado sobre el mapa. Los controles superiores del mapa del Manager siguen funcionando como antes.

<!-- OPTIONS-PAGE-HELP -->
En Options, Default restablece la página seleccionada, Apply aplica los cambios manteniendo esa página abierta y Cancel descarta los cambios que aún no se han aplicado. El contenido largo se desplaza dentro de la página y los controles permanecen en sus límites. Tras cambiar el tamaño de la ventana del juego con Options abierto, ciérrelo y vuelva a abrirlo si necesita actualizar la distribución.
<!-- /OPTIONS-PAGE-HELP -->
<!-- /ENHANCEDMAP-CONTEXT-ENTRY -->

## Área del mapa

Haz clic con el botón derecho en el mapa y abre **Área del mapa**. Selecciona 32, 64, 128, 256, 512 o 1024 casillas por lado, o **Mapa completo**. Usa la rueda sobre el mapa para cambiar el zoom. El seguimiento del personaje sigue activo.
