# UO.Snap

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Guarda una instantánea de la ventana gráfica del cliente.

## Sintaxis exacta

```text
UO.Snap() -> Integer
UO.Snap(file:Any, quality:Any, includeUI:Any) -> Integer
UO.Snap(name:String) -> Integer
UO.Snap(name:String, quality:Integer) -> Integer
```

## Parámetros

- `name` — Nombre de archivo opcional. .jpg/.jpeg selecciona JPEG, otro/ninguno – PNG. Se eliminan los directorios del nombre; Sólo se utiliza el nombre base.
- `file` — Nombre de archivo opcional. .jpg/.jpeg selecciona JPEG, otro/ninguno – PNG. Se eliminan los directorios del nombre; Sólo se utiliza el nombre base.
- `quality` — Integer opcional, 100 predeterminado, limitado a 1..100. Afecta a JPEG; PNG no utiliza lossy quality.
- `includeUI` — Opcional Boolean, predeterminado TRUE. FALSE dibuja mundo/iluminación sin UI.

## Devuelve

Integer Boolean: 1 - archivo de imagen guardado, 0 - error de captura/escritura. Sin una ventana gráfica, RequireGameView arroja un error antes de TakeScreenshot.

## Comportamiento

- TakeScreenshot escribe en ExecutablePath/Data/Client/Screenshots, borra los caracteres de nombre no válidos, selecciona automáticamente un nombre por fecha si está vacío, agrega _2/_3 si hay un archivo existente. No se utiliza una ruta absoluta arbitraria.
- De UI se lee backbuffer; sin UI crea RenderTarget2D y renderiza el mundo. JPEG configura temporalmente FNA_GRAPHICS_JPEG_SAVE_QUALITY con recuperación; PNG SaveAsPng. Los errores dentro de TakeScreenshot se registran y se indican como 0.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. Snap

Guarda una instantánea de la ventana gráfica del cliente.

TakeScreenshot escribe en ExecutablePath/Data/Client/Screenshots, borra los caracteres de nombre no válidos, selecciona automáticamente un nombre por fecha si está vacío, agrega _2/_3 si hay un archivo existente. No se utiliza una ruta absoluta arbitraria.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `Snap`.

#### 2. Snap

TakeScreenshot escribe en ExecutablePath/Data/Client/Screenshots, borra los caracteres de nombre no válidos, selecciona automáticamente un nombre por fecha si está vacío, agrega _2/_3 si hay un archivo existente. No se utiliza una ruta absoluta arbitraria.

De UI se lee backbuffer; sin UI crea RenderTarget2D y renderiza el mundo. JPEG configura temporalmente FNA_GRAPHICS_JPEG_SAVE_QUALITY con recuperación; PNG SaveAsPng. Los errores dentro de TakeScreenshot se registran y se indican como 0.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `Snap`.

#### 3. TakeScreenshot

De UI se lee backbuffer; sin UI crea RenderTarget2D y renderiza el mundo. JPEG configura temporalmente FNA_GRAPHICS_JPEG_SAVE_QUALITY con recuperación; PNG SaveAsPng. Los errores dentro de TakeScreenshot se registran y se indican como 0.

Integer Boolean: 1 - archivo de imagen guardado, 0 - error de captura/escritura. Sin una ventana gráfica, RequireGameView arroja un error antes de TakeScreenshot.

Fuente del proyecto: `src/ClassicUO.Client/GameController.cs`; función `TakeScreenshot`.

De UI se lee backbuffer; sin UI crea RenderTarget2D y renderiza el mundo. JPEG configura temporalmente FNA_GRAPHICS_JPEG_SAVE_QUALITY con recuperación; PNG SaveAsPng. Los errores dentro de TakeScreenshot se registran y se indican como 0.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Guarda una instantánea de la ventana gráfica del cliente.
#
# Integer Boolean: 1 - archivo de imagen guardado, 0 - error de captura/escritura. Sin ventana gráfica
# RequireGameView arroja un error antes de TakeScreenshot.

Sub Main()
    # Guarda una instantánea de la ventana gráfica del cliente.

    # Guarda una instantánea de la ventana gráfica del cliente.
    UO.Print(UO.Snap())
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Guarda una instantánea de la ventana gráfica del cliente.

### Opción explícita

```vb
# Opción explícita
#
# Guarda una instantánea de la ventana gráfica del cliente.
#
# Integer Boolean: 1 - archivo de imagen guardado, 0 - error de captura/escritura. Sin ventana gráfica
# RequireGameView arroja un error antes de TakeScreenshot.

Sub Main()
    # TakeScreenshot escribe en ExecutablePath/Data/Client/Screenshots, borra caracteres no válidos
    # nombre, selecciona automáticamente un nombre por fecha si está vacío, agrega _2/_3 si hay un archivo existente.
    # No se utiliza una ruta absoluta arbitraria.

    # TakeScreenshot escribe en ExecutablePath/Data/Client/Screenshots, borra los caracteres de nombre no válidos, selecciona automáticamente un nombre por fecha si está vacío, agrega _2/_3 si hay un archivo existente. No se utiliza una ruta absoluta arbitraria.
    UO.Print(UO.Snap("manual-example.jpg", 85))
End Sub
```

**Explicación de los parámetros y la ejecución:**

- TakeScreenshot escribe en ExecutablePath/Data/Client/Screenshots, borra los caracteres de nombre no válidos, selecciona automáticamente un nombre por fecha si está vacío, agrega _2/_3 si hay un archivo existente. No se utiliza una ruta absoluta arbitraria.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Guarda una instantánea de la ventana gráfica del cliente.
#
# Integer Boolean: 1 - archivo de imagen guardado, 0 - error de captura/escritura. Sin ventana gráfica
# RequireGameView arroja un error antes de TakeScreenshot.

Sub Main()
    # De UI se lee backbuffer; sin UI crea RenderTarget2D y renderiza el mundo. JPEG se establece temporalmente
    # FNA_GRAPHICS_JPEG_SAVE_QUALITY con restauración; PNG SaveAsPng. Errores dentro de TakeScreenshot
    # inicie sesión y proporcione 0.

    # De UI se lee backbuffer; sin UI crea RenderTarget2D y renderiza el mundo. JPEG configura temporalmente FNA_GRAPHICS_JPEG_SAVE_QUALITY con recuperación; PNG SaveAsPng. Los errores dentro de TakeScreenshot se registran y se indican como 0.
    UO.Print(UO.Snap("manual-world.png", 100, False))
End Sub
```

**Explicación de los parámetros y la ejecución:**

- De UI se lee backbuffer; sin UI crea RenderTarget2D y renderiza el mundo. JPEG configura temporalmente FNA_GRAPHICS_JPEG_SAVE_QUALITY con recuperación; PNG SaveAsPng. Los errores dentro de TakeScreenshot se registran y se indican como 0.

---

[ru](API-UO-Snap) · [en](API-UO-Snap-en) · [uk](API-UO-Snap-uk) · [de](API-UO-Snap-de) · [fr](API-UO-Snap-fr) · [it](API-UO-Snap-it) · [es](API-UO-Snap-es) · [zh-tw](API-UO-Snap-zh-tw) · [ja](API-UO-Snap-ja) · [ko](API-UO-Snap-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
