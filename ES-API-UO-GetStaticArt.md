[Українська](API-UO-GetStaticArt) · [Русский](RU-API-UO-GetStaticArt) · [English](EN-API-UO-GetStaticArt) · [Deutsch](DE-API-UO-GetStaticArt) · [Français](FR-API-UO-GetStaticArt) · [Italiano](IT-API-UO-GetStaticArt) · [Español](ES-API-UO-GetStaticArt) · [繁體中文](ZH-TW-API-UO-GetStaticArt) · [日本語](JA-API-UO-GetStaticArt) · [한국어](KO-API-UO-GetStaticArt)

# UO.GetStaticArt

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
dynamic UO.GetStaticArt(object? arg0, object? arg1);
```

Obtiene una única imagen gráfica de los archivos gráficos de Ultima Online instalados y la devuelve a la memoria en formato BMP. Útil para comprobar los recursos del juego, los tamaños de los iconos, leer el color de los píxeles y comparar versiones coloreadas de un elemento. El comando en sí no abre una ventana, no guarda un archivo ni busca elementos en el mundo.

## Parámetros

- `ObjType` — Gráfico obligatorio/type de la sección de arte estático: entero 0..65535, una cadena con ese número o un nombre almacenado AddType. Por ejemplo, 0x0EED es un arte para una pila de oro. Este no es el serial, la coordenada de mapa/mosaico o el número de animación del cuerpo del elemento. Para obtener el arte de un elemento cargado, pase UO.GetType(item), donde el elemento es su serial. Cuando el número type está fuera de rango, el resultado es una matriz vacía; un nombre de cadena desconocido provoca un error de conversión.
- `Hue` — Valor de color entero obligatorio: 0 — colores originales del arte; un valor positivo es hue de los archivos del cliente. Se aceptan cadenas numéricas, incluido el resultado UO.GetColor(item). El valor está limitado al rango 0..65535: negativo se convierte en 0, demasiado grande se convierte en 65535. Aquí -1 NO significa ningún color. El arte de la bandera PartialHue utiliza coloración parcial; para otros, completo. El resultado de un hue particular depende de la tabla de colores cargada.

## Valor devuelto

La matriz es una matriz unidimensional int, cada elemento 0..255 representa un byte del archivo BMP completo, comenzando con el encabezado. Indexación con 0. No es bool, ni ID, ni una ruta, ni un objeto de mapa de bits, ni una matriz de colores RGB. Una matriz vacía significa que el número type no es válido, falta el arte o los archivos necesarios del juego no están cargados. Antes de leer el título, marque ArrayLength; la matriz vacía no es igual al número 0.

## Comportamiento

- Se requieren exactamente dos argumentos. La lectura se realiza desde los recursos locales del cliente, sin solicitud al servidor. No se requiere la existencia de un objeto en el mundo. Para mobile, un número de GetType significa body; aquí el mismo número aborda una sección de recursos diferente y no proporciona una imagen de la animación del personaje.
- Formato de resultado: 24-bit BMP sin comprimir. Bytes [0]=66 y [1]=77 - BM; [2..5] - tamaño de todo el archivo; [10..13] - el comienzo de los píxeles, ahora 54; [14..17] - tamaño del encabezado DIB, ahora 40; [18..21] - ancho; [22..25] - altura positiva; [26..27] - 1 avión; [28..29] - 24 bit. Los números multibyte se escriben en little endian.
- Cada píxel ocupa tres bytes en el orden B, G, R. Las líneas van de abajo hacia arriba y se rellenan con cero bytes hasta un múltiplo de 4. Longitud de la cadena = Int((ancho * 3 + 3) / 4) * 4. Para las coordenadas x,y desde la esquina superior izquierda, desplazamiento = 54 + (altura - 1 - y) * zancada + x * 3. Verifique los límites y el tamaño de la matriz antes de acceder.
- La transparencia del arte original no se conserva: BMP no contiene alfa aquí. El fondo transparente se vuelve negro y es imposible distinguirlo del píxel negro original por el resultado. La captura de pantalla, la escala de la ventana del juego, la luz, el rango de visibilidad y las coordenadas del objeto no están involucrados.
- Para cada llamada, se genera una matriz de imágenes. Si necesita arte muchas veces, guarde el resultado en una variable y procéselo nuevamente. No llame a cargar/colorear para cada píxel dentro del bucle. Los mismos parámetros y archivos sin cambios dan el mismo resultado; No es necesario que hue diferentes cambien cada píxel, especialmente con PartialHue.
- Un .bmp real necesita una salida binaria de los bytes exactos sin codificación de texto. Un archivo normal.WriteLine o JsonSave no crea BMP. Los ejemplos siguientes procesan la matriz en la memoria y no prometen la presencia de un archivo inexistente.WriteBytes.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Verifique el tamaño del ícono antes de procesarlo usted mismo: secuencia de comandos directa

**Parámetros y flujo de ejecución:**

- ObjType=0x0EED selecciona el recurso, Hue=0 deja los colores originales. La matriz se verifica antes de leer las compensaciones 18 y 22. 64 es el límite propio del ejemplo, no un límite de comando.
- ArtSizeField es una función C# definida por el usuario, no un comando UO. Agrega cuatro bytes con pesos 1, 256, 65536, 16777216. El script te ayuda a elegir el tamaño de tu celda; No crea un gump automáticamente.

```csharp
var bmp = UO.GetStaticArt(0x0EED, 0);
if (Truth(ArrayLength(bmp) < 54))
{
    UO.Print("Gold art is unavailable");
    return null;
}
var width = ArtSizeField(bmp, 18);
var height = ArtSizeField(bmp, 22);
if (Truth(width > 64) || Truth(height > 64))
{
    UO.Print("Use a larger cell for this icon");
    return null;
}
UO.Print("Icon fits: " + Convert.ToString(width) + " x " + Convert.ToString(height));

dynamic ArtSizeField(dynamic bytes, dynamic offset)
{
    return bytes[offset] + bytes[offset+1]*256 + bytes[offset+2]*65536 + bytes[offset+3]*16777216;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Calcular RGB de un píxel teniendo en cuenta las líneas invertidas BMP - función de script

**Parámetros y flujo de ejecución:**

- GetStaticArt devuelve BMP; ArtPixelRGB es una función de ejemplo independiente para este formato. x=0,y=0 significa el píxel superior izquierdo de la imagen, no las coordenadas mundiales. Se requiere la altura de reemplazo-1-y debido al orden de las líneas de abajo hacia arriba.
- La función devuelve RGB int 0..16777215 y utiliza -1 solo como indicador de la ausencia de un píxel. El negro 0 es un color válido, no false y no es un error. Por lo tanto, la prueba para si rgb < 0 es independiente de si rgb = 0.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var bmp = UO.GetStaticArt(0x0EED, 0);
    var rgb = ArtPixelRGB(bmp, 0, 0);
    if (Truth(rgb < 0))
    {
        UO.Print("No pixel at this position");
        return null;
    }

    if (Truth(rgb == 0))
    {
        UO.Print("Black pixel: may also be the original transparent background");
    }

    return null;
}

dynamic ArtPixelRGB(dynamic bmp, dynamic x, dynamic y)
{
    if (Truth(ArrayLength(bmp) < 54))
    {
        return -1;
    }

    var width = bmp[18] + bmp[19] * 256 + bmp[20] * 65536 + bmp[21] * 16777216;
    var height = bmp[22] + bmp[23] * 256 + bmp[24] * 65536 + bmp[25] * 16777216;
    if (Truth(x < 0) || Truth(y < 0) || Truth(x >= width) || Truth(y >= height))
    {
        return -1;
    }

    var stride = Math.Floor((width * 3 + 3) / 4) * 4;
    var offset = 54 + (height - 1 - y) * stride + x * 3;
    if (Truth(offset + 2 >= ArrayLength(bmp)))
    {
        return -1;
    }

    return bmp[offset + 2] * 65536 + bmp[offset + 1] * 256 + bmp[offset];
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Compara versiones originales y coloreadas del mismo arte - clase de guión

**Parámetros y flujo de ejecución:**

- 0x1F03 — Túnicas gráficas; 0 y 0x0044 son el hue original y seleccionado. El mismo gráfico da las mismas dimensiones. Si el resultado está vacío, la comparación no comienza.
- cambiado cuenta diferentes bytes de canales de color, no objetos o número de píxeles. Un píxel puede cambiar hasta tres bytes. PartialHue, la tabla de colores y los colores originales pueden dejar parte o la totalidad de la imagen igual; Esto no es evidencia de un error del equipo.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var original = UO.GetStaticArt(0x1F03, 0);
        var colored = UO.GetStaticArt(0x1F03, 0x0044);
        var size = ArrayLength(original);
        if (Truth(size < 54) || Truth(size != ArrayLength(colored)))
        {
            UO.Print("Cannot compare these art resources");
            return null;
        }

        var changed = 0;
        for (int offset = (int)(54); offset <= size - 1; offset += (int)(1))
        {
            if (Truth(original[offset] != colored[offset]))
            {
                changed = changed + 1;
            }
        }

        if (Truth(changed == 0))
        {
            UO.Print("This hue did not change the exported bytes");
        }
        else
        {
            UO.Print("Changed color bytes: " + Convert.ToString(changed));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
