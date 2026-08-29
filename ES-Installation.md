# Instalación — Español

<!-- LOCALIZED-NAVIGATION:START -->
**Navegación:**
- [Guía](Manual-ES)
- [Instalación](ES-Installation)
- [Bad Newbie](ES-Bad-Newbie)
- [Runtime e IDE de Yoko](ES-Yoko)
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

## Requisitos

- Windows x64;
- archivo de la compilación extraído en una carpeta con permiso de escritura;
- datos de juego de Ultima Online obtenidos legalmente;
- dirección y puerto del servidor elegido.

El cliente preparado es una aplicación NativeAOT. No requiere instalar .NET SDK para su ejecución normal.

## Elegir la edición

| Carpeta | Contenido |
| --- | --- |
| `client` | Bad Newbie, Yoko Injection Runtime, Yoko IDE, API Manual, AutoLoad y macros Yoko |
| `client-without-yoko` | Bad Newbie sin Yoko Runtime, IDE ni macros Yoko |

Las carpetas de código correspondientes son `project` y `project-without-yoko`. No mezcle archivos de ambas ediciones.

## Instalar el cliente preparado

1. Extraiga todo el archivo en una carpeta nueva.
2. Abra `client` o `client-without-yoko`.
3. Ejecute `ClassicUO.exe` dentro de esa carpeta.
4. En la primera configuración, indique la carpeta de datos de Ultima Online.
5. Configure servidor, puerto y cuenta de la forma habitual.
6. Después del acceso, confirme que se cargaron el personaje y perfil correctos.

No mueva `ClassicUO.exe` sin sus bibliotecas y recursos adyacentes. Tampoco copie ejecutables sueltos encima de una instalación anterior.

## Comprobar la descarga

Si junto al ZIP existe un fichero `.sha256.txt`, compare la suma:

```powershell
Get-FileHash .\ClassicUO-BadNewbie-YokoInjection.zip -Algorithm SHA256
```

El resultado debe coincidir con el valor publicado.

## Primer inicio de la edición completa

1. Abra **Options → Yoko Injection**.
2. Seleccione el AutoLoad del personaje actual.
3. Pulse **Apply**.
4. Abra Yoko IDE.
5. Cree o abra un script.
6. Compruebe que contiene una `SUB Main()` completa.
7. Inícielo con **Run Script** o `F5`.

Un archivo nuevo sin nombre se guarda en `Autoload\Scripts`. Un archivo abierto desde disco se guarda de nuevo en su ruta original.

## Instalar fuentes propias

Copie archivos `.ttf` o `.otf` en `Fonts`, junto al cliente. Si el cliente ya está abierto, use **Reload Fonts folder** y después **Apply**. Las fuentes se cargan solo dentro del cliente y no se instalan globalmente en Windows.

## Actualización segura

Antes de sustituir el cliente, haga una copia de:

- perfiles y ajustes;
- archivos AutoLoad propios;
- `Autoload\Scripts`;
- fuentes propias de `Fonts`.

Extraiga la nueva distribución en una carpeta vacía y copie solamente sus datos. Bibliotecas antiguas de Runtime, IDE o renderizado pueden reintroducir fallos ya corregidos.

## Comprobación rápida

- Aparece la pantalla de acceso y se encuentran los datos del juego.
- **Options → Bad Newbie** se abre y **Apply** conserva los cambios.
- En la edición completa se abren Yoko IDE y API Manual.
- Un script mínimo con `UO.Print(...)` inicia y termina.
- La edición Without Yoko no muestra la página Yoko ni macros Yoko.

[Siguiente: Bad Newbie](ES-Bad-Newbie)

<!-- LOCALIZED-NAVIGATION:START -->
**Navegación:**
- [Guía](Manual-ES)
- [Instalación](ES-Installation)
- [Bad Newbie](ES-Bad-Newbie)
- [Runtime e IDE de Yoko](ES-Yoko)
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
