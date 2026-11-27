[Українська](Home) · [Русский](RU-Home) · [English](EN-Home) · [Deutsch](DE-Home) · [Français](FR-Home) · [Italiano](IT-Home) · [Español](ES-Home) · [繁體中文](ZH-TW-Home) · [日本語](JA-Home) · [한국어](KO-Home)

# ClassicUO — Bad Newbie & C# Scripts IDE

[Sesiones de juego y reconexión](ES-Sessions-and-Reconnect) · [Códigos de error y solución de problemas](ES-Errors)


## Empezando

- [Instalación y composición](ES-Installation)
- [Primer guión C#](ES-CSharp-Quick-Start)
- [Editor y sugerencias](ES-CSharp-IDE)
- [C# idioma y biblioteca estándar](ES-CSharp-Language-Manual)
- [AutoLoad y gerente](ES-AutoLoad-and-Macros)
- [Juego API alfabéticamente](ES-Runtime-API-Alphabetical-Index)
- [Ejemplos](ES-Examples-and-Recipes)

## Cliente y mundo de juego

- [Bad Newbie](ES-Bad-Newbie-Features)
- [Perfiles y configuraciones](ES-Settings-and-Profiles)
- [Catálogos y directorios](ES-Reference-Catalogs)
- [Guías de juegos multilingües](ES-Languages)

## Libro de referencia completo de diseños.

[Referencia completa de construcciones C#](ES-CSharp-Complete-Reference): palabras clave, operadores y directivas con ejemplos completos separados.

- [EnhancedMap: servidor, participantes y mapa compartido](ES-Settings-Enhanced-Map)

## Age of Power

- [Guía del servidor](ES-Age-of-Power)


[Info / Hide / Mount / Global](ES-Information-and-Shared-Globals)

[Modos de comandos e IDE sin conexión](ES-Command-Modes-and-Offline-IDE)
<!-- EXECUTION-OWNERSHIP -->

## Estado de ejecución y ajustes del juego

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

La casilla gráfica C# IDE controla el editor, no la ejecución del motor. El permiso explícito del módulo de sesión en Manager es un control separado.

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings)

[Manager: ventanas, registros y mapa](ES-Manager-Workspace-and-Journals)
