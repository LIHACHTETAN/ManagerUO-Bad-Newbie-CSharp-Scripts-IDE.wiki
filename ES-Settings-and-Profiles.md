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
