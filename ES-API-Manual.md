# API Manual e Inspector — Español

<!-- LOCALIZED-NAVIGATION:START -->
**Navegación:**
- [Guía](Manual-ES)
- [Instalación](ES-Installation)
- [Bad Newbie](ES-Bad-Newbie)
- [Runtime e IDE de Basic](ES-Basic)
- [AutoLoad y macros](ES-AutoLoad)
- [Manual de API](ES-API-Manual)
- [Runtime API completa](Runtime-API-Manual)
- [Compilación y pruebas](ES-Build-and-Testing)
- [Solución de problemas](ES-Troubleshooting)
- [Idiomas](Languages)

**Age of Power:**
- [Descripción](ES-Age-of-Power)
- [Comandos del servidor](ES-Age-of-Power-Console-Commands)
- [Misiones](ES-Age-of-Power-Quests)
- [Fabricación](ES-Age-of-Power-Crafting)
- [Recursos](ES-Age-of-Power-Resources)
- [Catálogo de objetos](ES-Item-Guide-Age-of-Power)
<!-- LOCALIZED-NAVIGATION:END -->

<!-- V51-API-NOTICE:START -->
## API Manual

La referencia actual contiene 1103 símbolos y los 1037 nombres de comandos disponibles, con varios ejemplos por comando. El cliente lee los archivos editables de la carpeta externa `API Manual`; vuelva a abrir el manual en Theia para cargar los cambios. Las fichas detalladas compartidas están en ruso y parcialmente en inglés. Los identificadores no se traducen.

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index) · [Examples](Runtime-API-Usage) · [Audit](Runtime-API-Audit)
<!-- V51-API-NOTICE:END -->

## Runtime es la única fuente

El contenido se genera en esta dirección:

```text
Runtime registration → API Manual
```

Una descripción antigua no demuestra que un comando exista. Solo deben aparecer elementos registrados realmente por Runtime. Si un comando histórico ya no está registrado, se excluye; si hay un elemento registrado que faltaba en documentación antigua, se añade.

## Contenido de una entrada API

Cada entrada incluye, cuando la registración lo proporciona:

- nombre exacto y tipo de elemento;
- firma real y todos los overloads registrados;
- parámetros obligatorios y opcionales;
- valores predeterminados;
- valor de retorno o efecto;
- valores admitidos;
- fuente de datos y ruta hasta la llamada ClassicUO;
- propiedades y elementos relacionados;
- ejemplos válidos con sintaxis Basic Script.

Los nombres de comandos, identificadores y parámetros no se traducen.

## Los procedimientos del usuario no son Runtime API

Las `SUB` y `FUNCTION` propias de AutoLoad o `Autoload\Scripts` no se añaden al catálogo Runtime. Permanecen visibles en Outline, navegación de símbolos y análisis estático del archivo seleccionado.

## Modos de la ficha de comando

Al seleccionar un comando se muestra primero una ficha compacta con nombre exacto, tipo, sintaxis breve y valor devuelto (o efecto).

**Información ampliada** muestra todas las sobrecargas, parámetros, valores predeterminados, restricciones, dependencias, ruta Runtime, elementos relacionados y un ejemplo válido de Basic Script. La sintaxis y el retorno permanecen visibles en ambos modos.

## API Inspector y depurador

Inspector explica el elemento elegido: firma, parámetros, return/efecto, ejemplo y ruta técnica. No es un flujo live con el resultado de todos los comandos.

Para ver el retorno concreto de una llamada:

```vb
SUB Main()
    VAR hp = UO.GetHP()
    UO.Print('HP: ' + CStr(hp))
END SUB
```

También puede guardar el resultado en una variable, detenerse con un breakpoint después de la llamada y consultarlo en **Variables** o **Watch**. locals, globals, stack frames y watches pertenecen a los paneles Debug.

## Navegación e idiomas

El Manual admite `EU`, `RU`, `UA`, `FR`, `DE`, `IT`, `ES`, `ZH`, `JA` y `KO`. Las explicaciones se localizan, pero `UO.*`, firmas, rutas y código permanecen intactos. Ctrl-hover, API Inspector y Manual comparten los mismos Runtime metadata y renderer.

## Auditoría de paridad

La comprobación automática debe producir:

```text
Missing from Manual: 0
Not registered in Runtime: 0
Invalid signatures: 0
Duplicate entries: 0
Invalid Basic Script examples: 0
```

La auditoría evita entradas obsoletas, comandos no registrados, overloads incorrectos y ejemplos con sintaxis no admitida.

## Manual vacío

Compruebe que utiliza la edición completa, que todos los archivos Basic/Theia están junto a `ClassicUO.exe` y que no se copiaron archivos IDE antiguos encima. Una navegación izquierda vacía suele indicar que se abrió el frontend, pero no se cargó el catálogo Runtime. Consulte [Solución de problemas](ES-Troubleshooting).

<!-- LOCALIZED-NAVIGATION:START -->
**Navegación:**
- [Guía](Manual-ES)
- [Instalación](ES-Installation)
- [Bad Newbie](ES-Bad-Newbie)
- [Runtime e IDE de Basic](ES-Basic)
- [AutoLoad y macros](ES-AutoLoad)
- [Manual de API](ES-API-Manual)
- [Runtime API completa](Runtime-API-Manual)
- [Compilación y pruebas](ES-Build-and-Testing)
- [Solución de problemas](ES-Troubleshooting)
- [Idiomas](Languages)

**Age of Power:**
- [Descripción](ES-Age-of-Power)
- [Comandos del servidor](ES-Age-of-Power-Console-Commands)
- [Misiones](ES-Age-of-Power-Quests)
- [Fabricación](ES-Age-of-Power-Crafting)
- [Recursos](ES-Age-of-Power-Resources)
- [Catálogo de objetos](ES-Item-Guide-Age-of-Power)
<!-- LOCALIZED-NAVIGATION:END -->
