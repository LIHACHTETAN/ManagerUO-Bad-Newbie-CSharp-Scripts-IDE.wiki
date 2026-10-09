# UO.GetStaticArt

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Obtiene una imagen de un Graphic de los archivos de gráficos instalados Ultima Online y la devuelve a la memoria en formato BMP. Útil para comprobar los recursos del juego, los tamaños de los iconos, leer el color de los píxeles y comparar versiones coloreadas de un elemento. El comando en sí no abre una ventana, no guarda un archivo ni busca elementos en el mundo.

## Sintaxis exacta

```text
UO.GetStaticArt(ObjType:Any, Hue:Any) -> Any
```

## Parámetros

- `ObjType` — Obligatorio Graphic/type de la sección static art: entero 0..65535, cadena con el mismo número o nombre almacenado AddType. Por ejemplo, 0x0EED es el arte de una pila de oro. Este no es el serial del elemento, ni la coordenada map/tile, ni el número de animación del cuerpo. Para obtener el arte de un elemento cargado, pase UO.GetType(item), donde item es su serial. Cuando el valor numérico type está fuera de rango, se obtiene una matriz vacía; un nombre de cadena desconocido provoca un error de conversión.
- `Hue` — Valor de color entero obligatorio: 0: colores originales del arte; un valor positivo es hue de los archivos del cliente. Se aceptan cadenas numéricas, incluido el resultado UO.GetColor(item). El valor está limitado al rango 0..65535: negativo se convierte en 0, demasiado grande, en 65535. Aquí -1 NO significa ningún color. El arte de la bandera PartialHue utiliza coloración parcial; para otros, completo. El resultado de un hue particular depende de la tabla de colores cargada.

## Devuelve

Array es una matriz unidimensional Integer, cada elemento 0..255 representa un byte del archivo BMP completo, comenzando con el encabezado. Indexación con 0. No es Boolean, ni ID, ni una ruta, ni un objeto Bitmap, ni una matriz de colores RGB. Una matriz vacía significa que el número type no es válido, falta el arte o los archivos necesarios del juego no están cargados. Consulte GetArrayLength antes de leer el título; una matriz vacía no es igual al número 0.

## Comportamiento

- Se requieren exactamente dos argumentos. La lectura se realiza desde los recursos locales del cliente, sin solicitud al servidor. No se requiere la existencia de un objeto en el mundo. Para mobile, un número de GetType significa body; aquí el mismo número aborda una sección de recursos diferente y no proporciona una imagen de la animación del personaje.
- Formato de resultado: 24-bit BMP sin comprimir. Bytes [0]=66 y [1]=77 - BM; [2..5] - tamaño de todo el archivo; [10..13] - el comienzo de los píxeles, ahora 54; [14..17] - tamaño del encabezado DIB, ahora 40; [18..21] - ancho; [22..25] - altura positiva; [26..27] - Avión 1; [28..29] - Bit 24. Los números multibyte se escriben little-endian.
- Cada píxel ocupa tres bytes en el orden B, G, R. Las líneas van de abajo hacia arriba y se rellenan con cero bytes hasta un múltiplo de 4. Longitud de la cadena = Int((width * 3 + 3) / 4) * 4. Para las coordenadas x, y desde la esquina superior izquierda, desplazamiento = 54 + (height - 1 - y) * stride + x * 3. Verifique los límites y el tamaño de la matriz antes de acceder.
- La transparencia del arte original no se conserva: BMP no contiene alpha aquí. El fondo transparente se vuelve negro y es imposible distinguirlo del píxel negro original por el resultado. La captura de pantalla, la escala de la ventana del juego, la luz, el rango de visibilidad y las coordenadas del objeto no están involucrados.
- Para cada llamada, se genera una matriz de imágenes. Si necesita arte muchas veces, guarde el resultado en una variable y procéselo nuevamente. No llame a cargar/colorear para cada píxel dentro del bucle. Los mismos parámetros y archivos sin cambios dan el mismo resultado; No se requieren hue diferentes para cambiar cada píxel, especialmente con PartialHue.
- Un .bmp real requiere una salida binaria de bytes exactos sin codificación de texto. Un File.WriteLine o JsonSave normal no crea un BMP. Los ejemplos siguientes procesan la matriz en la memoria y no prometen la presencia del inexistente File.WriteBytes.

### Funciones internas: secuencia de ejecución

La implementación de este motor se describe a continuación. Los nombres de los métodos internos no son comandos BASIC adicionales.

#### 1. ExecuteClientApiCompatibility

Convierte de ObjType a ResolveType, Hue mediante conversión numérica. Llama a bridge.GetStaticArt.

Cada resultado de byte se convierte en un Integer dentro de un BASIC Array.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. GetStaticArt

En la transmisión del juego, verifica type y la carga de recursos. Agrega el desplazamiento de partición static art y luego lee ArtInfo.

Si no hay píxeles, devuelve un int[] vacío. Los valores positivos width/height se utilizan para el encabezado BMP.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetStaticArt`.

#### 3. GetStaticArt

Encabezados de formularios para bytes 54; limita hue, tiene en cuenta PartialHue. Pasa por las líneas en orden inverso y escribe BGR con alineación.

Devuelve el 24-bit BMP completo como int[]; La transparencia de píxeles no se transfiere al formato de salida.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetStaticArt`.

Esta es una conversión local de un recurso a una matriz de bytes. Ni mostrar la ventana ni guardar en el disco son parte del comando.


## Ejemplos

### Verifique el tamaño del ícono antes de procesarlo usted mismo

```vb
FUNCTION ArtSizeField(bytes, offset)
    # Little-endian DWORD; llame sólo para el encabezado marcado.
    RETURN bytes[offset] + bytes[offset+1]*256 + bytes[offset+2]*65536 + bytes[offset+3]*16777216
END FUNCTION

SUB Main()
    # 0x0EED - Graphic oro; 0-color original.
    VAR bmp = UO.GetStaticArt(0x0EED, 0)
    IF GetArrayLength(bmp) < 54 THEN
        UO.Print("Gold art is unavailable")
        RETURN
    END IF
    VAR width = ArtSizeField(bmp, 18)
    VAR height = ArtSizeField(bmp, 22)
    # Por ejemplo, su cuadrícula está diseñada para acomodar imágenes de hasta 64x64.
    IF width > 64 OR height > 64 THEN
        UO.Print("Use a larger cell for this icon")
        RETURN
    END IF
    UO.Print("Icon fits: " + CStr(width) + " x " + CStr(height))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- ObjType=0x0EED selecciona el recurso, Hue=0 deja los colores originales. La matriz se verifica antes de leer las compensaciones 18 y 22. 64 es el límite del ejemplo, no un límite de comando.
- ArtSizeField es una función de usuario BASIC, no un comando UO. Agrega cuatro bytes con pesos 1, 256, 65536, 16777216. El script te ayuda a elegir el tamaño de tu celda; No crea un gump automáticamente.

### Calcular el píxel RGB teniendo en cuenta las filas invertidas BMP

```vb
FUNCTION ArtPixelRGB(bmp, x, y)
    IF GetArrayLength(bmp) < 54 THEN
        RETURN -1
    END IF
    VAR width = bmp[18] + bmp[19]*256 + bmp[20]*65536 + bmp[21]*16777216
    VAR height = bmp[22] + bmp[23]*256 + bmp[24]*65536 + bmp[25]*16777216
    IF x < 0 OR y < 0 OR x >= width OR y >= height THEN
        RETURN -1
    END IF
    # Int redondea hacia abajo; la línea se rellena con un múltiplo de bytes 4.
    VAR stride = Int((width * 3 + 3) / 4) * 4
    VAR offset = 54 + (height - 1 - y) * stride + x * 3
    IF offset + 2 >= GetArrayLength(bmp) THEN
        RETURN -1
    END IF
    # En BMP el orden es BGR y el resultado de la función es el número 0xRRGGBB.
    RETURN bmp[offset+2]*65536 + bmp[offset+1]*256 + bmp[offset]
END FUNCTION

SUB Main()
    VAR bmp = UO.GetStaticArt(0x0EED, 0)
    VAR rgb = ArtPixelRGB(bmp, 0, 0)
    IF rgb < 0 THEN
        UO.Print("No pixel at this position")
        RETURN
    END IF
    IF rgb = 0 THEN
        UO.Print("Black pixel: may also be the original transparent background")
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- GetStaticArt devuelve BMP; ArtPixelRGB es una función de ejemplo independiente para este formato. x=0,y=0 significa el píxel superior izquierdo de la imagen, no las coordenadas mundiales. Se requiere el reemplazo height-1-y debido al orden de las líneas de abajo hacia arriba.
- La función devuelve RGB Integer 0..16777215 y utiliza -1 solo como indicador de la ausencia de un píxel. El negro 0 es un color válido, no False y no es un error. Por lo tanto, la verificación IF rgb < 0 se separa de IF rgb = 0.

### Compara la versión original y pintada del mismo arte.

```vb
SUB Main()
    # Cargamos dos matrices una vez y no dentro de un bucle.
    VAR original = UO.GetStaticArt(0x1F03, 0)
    VAR colored = UO.GetStaticArt(0x1F03, 0x0044)
    VAR size = GetArrayLength(original)
    IF size < 54 OR size <> GetArrayLength(colored) THEN
        UO.Print("Cannot compare these art resources")
        RETURN
    END IF
    VAR changed = 0
    # Nos saltamos el título; comparar datos de imágenes.
    FOR offset = 54 TO size - 1
        IF original[offset] <> colored[offset] THEN
            changed = changed + 1
        END IF
    NEXT
    IF changed = 0 THEN
        UO.Print("This hue did not change the exported bytes")
    ELSE
        UO.Print("Changed color bytes: " + CStr(changed))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- batas 0x1F03 - Graphic; 0 y 0x0044 - hue original y seleccionado. El mismo Graphic da las mismas dimensiones. Si el resultado está vacío, la comparación no comienza.
- changed cuenta diferentes bytes de canales de color, no objetos ni el número de píxeles. Un píxel puede cambiar hasta tres bytes. PartialHue, la tabla de colores y los colores originales pueden dejar parte o la totalidad de la imagen igual; Esto no es evidencia de un error del equipo.

---

[ru](API-UO-GetStaticArt) · [en](API-UO-GetStaticArt-en) · [uk](API-UO-GetStaticArt-uk) · [de](API-UO-GetStaticArt-de) · [fr](API-UO-GetStaticArt-fr) · [it](API-UO-GetStaticArt-it) · [es](API-UO-GetStaticArt-es) · [zh-tw](API-UO-GetStaticArt-zh-tw) · [ja](API-UO-GetStaticArt-ja) · [ko](API-UO-GetStaticArt-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
