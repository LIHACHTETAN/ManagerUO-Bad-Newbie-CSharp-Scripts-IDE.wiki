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

## Conjuntos de scripts guardados

Los archivos guardados siguen visibles en la lista principal de Manager antes de conectar y después de reiniciarlo. La etiqueta de conjunto guardado indica que el archivo está almacenado pero no cargado en la sesión actual; no es un estado de ejecución. Los archivos cargados muestran su estado real sin filas duplicadas.

Tras conectar, el botón de carga añade el conjunto guardado a la sesión actual sin ejecutar automáticamente sus procedimientos. Se conservan el orden de los archivos y las opciones de inicio automático. El inicio automático se aplica al iniciar una nueva sesión de juego, no al abrir o reiniciar Manager.

Descargar un archivo de la sesión no lo elimina del conjunto guardado. Para excluirlo de cargas futuras, elimínalo en el editor del conjunto y guarda el cambio.
