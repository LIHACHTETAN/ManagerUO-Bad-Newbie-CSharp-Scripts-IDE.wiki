[Українська](Settings-and-Profiles) · [Русский](RU-Settings-and-Profiles) · [English](EN-Settings-and-Profiles) · [Deutsch](DE-Settings-and-Profiles) · [Français](FR-Settings-and-Profiles) · [Italiano](IT-Settings-and-Profiles) · [Español](ES-Settings-and-Profiles) · [繁體中文](ZH-TW-Settings-and-Profiles) · [日本語](JA-Settings-and-Profiles) · [한국어](KO-Settings-and-Profiles)

# Configuraciones y perfiles


## Área de ahorro

Algunos parámetros son globales para la instalación y otros se almacenan en el perfil del personaje.

### Perfil del personaje

- archivo AutoLoad seleccionado;
- firmas locales de objetos;
- la mayoría de las configuraciones de la interfaz del juego;
- diseño y parámetros de un carácter específico.

### Configuración global

- límite FPS y parámetros generales de instalación asociados;
- configuraciones que deben guardarse al cambiar de perfil.

## Aplicar

En las páginas de configuración, **Aplicar** debería:

1. leer el estado actual de los campos y casillas de verificación;
2. aplicar configuraciones al cliente activo;
3. escríbalos en el área de perfil correcta;
4. no restablezca las casillas de verificación al abrir la página nuevamente.

## Correcciones importantes

- Las banderas experimentales se guardan después de Aplicar;
- FPS no regresa espontáneamente a 60 después del reinicio;
- deshabilitar el clic en movimiento automático detiene una continuación ya programada;
- deshabilitar las teclas de acceso rápido estándar UO no elimina las asignaciones personalizadas;
- Auto Open Doors utiliza una puerta serial específica y limita las solicitudes repetidas.

## Respaldo

Antes de actualizar, copie el directorio de configuración y sus propios scripts. No publique su perfil sin borrarlo: puede contener el nombre del personaje, la dirección del servidor, rutas y macros personalizadas.

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [API](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes)

<!-- MANAGER-PORTABLE -->
<a name="manager-data"></a>
## Manager: eliminación y datos locales

Seleccione una ficha y Eliminar perfil, o un grupo y Eliminar. La confirmación indica el nombre. Eliminar un grupo elimina también sus perfiles; los archivos de scripts permanecen en el disco.

Detenga primero las sesiones activas. Manager impide eliminar perfiles o grupos con sesiones en ejecución. Cancelar conserva los datos.

La carpeta Game Manager junto a Manager contiene perfiles, ajustes, diseños, datos WebView2 y credenciales nuevas. Credentials guarda contraseñas cifradas con Windows DPAPI. Otro usuario Windows u ordenador requiere introducirlas de nuevo. Las entradas anteriores de Windows Credential Manager siguen disponibles hasta sustituirlas.

[Modos de comandos e IDE sin conexión](ES-Command-Modes-and-Offline-IDE)

## FPS e imágenes sin rastros

La ventana de juego abierta desde Manager utiliza el límite de FPS elegido sin una pausa adicional después de cada fotograma. Ajusta los FPS en las opciones del cliente y pulsa Apply. La reducción de FPS con la ventana inactiva es una opción independiente. El número elegido es un máximo; el rendimiento real depende de la escena, del equipo y del controlador gráfico.

Los búferes de color, profundidad y esténcil del mundo se limpian antes de cada fotograma. Esto evita que queden sombras antiguas y rastros en zonas descubiertas después de mover la cámara. Cerrar la ventana de juego conserva la sesión y los scripts en ejecución.

## Scripts sin conexión y conjunto de inicio guardado

Manager guarda la lista de cada perfil en `Game Manager/ScriptWorkspaces`, incluso si está vacía. Cargar añade el archivo a la lista. Iniciar ejecuta el script preparado. [Trabajar con una sesión de Manager](ES-Session-Workflow)

Guardar conjunto conserva explícitamente la lista, orden y opciones de inicio para la próxima entrada. Cargar o descargar por sí solo no cambia ese conjunto ni borra el archivo. Guardar código no reinicia un script activo; el siguiente inicio o Reload lee el archivo guardado.

## Grupos y sesión compartida

Selecciona un grupo para conectar o desconectar sus perfiles con los botones correspondientes. Un perfil activo no recibe una segunda sesión. Desconectar termina las sesiones del grupo; cerrar solo la ventana del juego mantiene la sesión y los scripts. Manager abre la misma IDE y API Manual también para Client sin IDE integrada. Las secciones se pueden separar, redimensionar y restaurar.

## Mapa, distancia y límite de movimiento

El mapa prepara la imagen completa del mapa mundial actual y muestra el progreso. La primera lectura tarda; después la caché permite mover la vista sin volver a cargar cada zona. La rueda amplía alrededor del puntero. La distancia al destino y el límite están disponibles en el mapa; se han retirado los botones de habilidades.

`UO.LimitMove(2000)` limita la distancia entre el punto de partida y el destino mediante `max(abs(targetX-startX), abs(targetY-startY))`. La ruta puede ser más larga. `UO.LimitMove(0)` elimina este límite. Desde un script, la llamada ajusta el límite de los movimientos por coordenadas, `Follow` y las consultas de ruta de esa ejecución. Ambos mapas utilizan el límite guardado de la sesión, que se puede cambiar con un comando independiente en el chat. Los límites y plazos indicados en cada llamada siguen vigentes. [UO.LimitMove](ES-API-UO-LimitMove)

## Ping y mensajes de error

Ping indica el método: respuesta del juego, ICMP o TCP. Compara valores del mismo método. Una conexión directa de Manager no se clasifica como proxy; las rutas proxy reales no se eluden. Manager no puede eliminar la latencia del servidor o la red. Los errores indican causa y posible solución en el idioma elegido; los diagnósticos técnicos del compilador siguen disponibles.
<!-- MANAGER-COPY-CONTROLS -->

## Copiar perfiles y grupos

El botón + junto a Grupos crea un grupo. Su menú ⋯ añade perfiles, conecta o desconecta todo el grupo seleccionado y permite renombrarlo, copiarlo o eliminarlo. El menú ⋯ de la ficha del personaje copia o elimina el perfil.

Una copia conserva la conexión, el proxy, los módulos y el conjunto de scripts guardado: rutas, orden e inicio automático. Copiar un grupo incluye todos sus perfiles. Los nuevos identificadores y registros de contraseña son independientes; un puerto local fijo pasa a la selección automática. Las copias permanecen desconectadas. Los archivos de código se comparten mediante las rutas guardadas y no se duplican. Eliminar una copia conserva el original y los archivos de scripts.
<!-- MANAGER-SEVEN-SETTINGS -->

## Ajustes del gestor

Idioma de la interfaz · Tema · Cliente · Servicio local · Editor · Scripts · Atajos de teclado · Copias de seguridad · Paneles · Actualizaciones

La configuración de conexión y del cliente se guarda por separado para cada perfil.

Los mismos C# IDE y API Manual del cliente gráfico. Las ventanas comparten una sesión; el editor y el manual también funcionan sin conexión.

Archivos, orden e inicio automático del perfil seleccionado.

Los atajos del administrador funcionan fuera de campos de entrada y diálogos abiertos. Los del editor se configuran en C# IDE.

| Atajos de teclado | Módulos |
| --- | --- |
| `Ctrl + Shift + M` | Mapa |
| `Ctrl + Shift + I` | C# IDE |
| `Ctrl + Shift + A` | API Manual |
| `Ctrl + Shift + J` | Diario unificado |
| `Ctrl + Shift + P` | Ajustes del perfil |
| `Ctrl + Shift + O` | Ajustes del gestor |

### Copias de seguridad

Para crear una copia, cierra el administrador y todas las sesiones del juego y copia toda la carpeta Game Manager. Para restaurar, cierra los programas y devuelve el contenido de la copia a esta carpeta.

Las contraseñas guardadas están cifradas y solo se restauran con la misma cuenta de Windows. Las claves API y la configuración de IA externa se almacenan por separado.

Antes de la primera copia, vuelve a guardar las contraseñas en el nuevo administrador. Copia por separado los archivos del juego y los scripts fuera de la carpeta de configuración.
<!-- EXECUTION-OWNERSHIP -->

## Estado de ejecución y ajustes del juego

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

La casilla gráfica C# IDE controla el editor, no la ejecución del motor. El permiso explícito del módulo de sesión en Manager es un control separado.

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings)

<!-- MANAGER-WORKFLOW-REV10 -->

## Actualizaciones de ManagerUO

En « Ajustes del gestor → Actualizaciones », activa la búsqueda al iniciar. Activa también la instalación automática para descargar e instalar una actualización disponible. La comprobación inmediata inicia una búsqueda manual. La instalación se ofrece cuando hay un paquete verificable. ManagerUO compara la versión, revisión y fecha de publicación en GitHub.

Guarda los cambios de perfiles antes de la instalación. ManagerUO indica el progreso de descarga y verificación, cierra las sesiones activas y delega la instalación en otro proceso. Una vez aplicado el paquete, ManagerUO se inicia con los perfiles y ajustes guardados. Si la versión carece de un paquete apto para la instalación automática, se muestra como disponible.

## Iniciar el cliente gráfico por separado

Abre `ClassicUO.exe` sin ManagerUO. En la pantalla de inicio de sesión, elige un perfil de ManagerUO de un grupo o usa el modo manual e introduce cuenta y contraseña. Cambiar de perfil puede reiniciar el cliente para cargar su versión y archivos de juego. Si está disponible, el cliente recupera la contraseña guardada del almacén protegido del usuario actual de Windows.

El último perfil abierto en una ventana de juego desde ManagerUO envía la dirección y el puerto reales del servidor, la versión del cliente, la carpeta de archivos de juego, el cifrado y los parámetros de reconexión a `settings.json`. La ventana administrada usa la pasarela local de la sesión. El cliente independiente usa los datos del servidor de juego. Las contraseñas de los perfiles permanecen en el almacén protegido de ManagerUO.

[Sesiones de ManagerUO](ES-Session-Workflow)
