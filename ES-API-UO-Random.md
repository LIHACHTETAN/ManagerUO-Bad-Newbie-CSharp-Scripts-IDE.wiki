[Українська](API-UO-Random) · [Русский](RU-API-UO-Random) · [English](EN-API-UO-Random) · [Deutsch](DE-API-UO-Random) · [Français](FR-API-UO-Random) · [Italiano](IT-API-UO-Random) · [Español](ES-API-UO-Random) · [繁體中文](ZH-TW-API-UO-Random) · [日本語](JA-API-UO-Random) · [한국어](KO-API-UO-Random)

# UO.Random

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.Random(object? arg0);
int UO.Random(object? arg0, object? arg1);
```

Devuelve un número entero aleatorio. El nuevo formulario UO.Random(min, max) selecciona el número DESDE el mínimo HASTA el máximo inclusive. Se conserva la forma anterior UO.Random(max): selecciona desde 0 hasta max−1. El resultado puede almacenarse en una variable y usarse como retraso, coordenada, índice o condición.

## Parámetros

- `min`: el primer argumento de la forma de dos argumentos SOLAMENTE incluye el límite inferior, un número entero de −2147483648 a 2147483647. Puede ser negativo, cero o positivo. No debe ser más que máx. En la forma de un argumento no hay mínimo y el número pasado significa máximo.
- `max`: en forma de dos argumentos, el segundo argumento, incluido el límite superior int de −2147483648 a 2147483647. En la forma anterior de un argumento, un argumento único, límite superior EXCLUIDO, un número entero de 0 a 2147483647; Random(0) devuelve 0. No se permite un máximo negativo en forma de un argumento.

## Valor devuelto

int es un entero pseudoaleatorio. Con dos argumentos min ≤ resultado ≤ max; Ambas fronteras pueden caer. Con un argumento positivo 0 ≤ resultado < máx. Es aceptable repetir un número previamente sorteado: el equipo no selecciona números sin repeticiones.

## Comportamiento

- Se admiten exactamente dos formularios: UO.Random(max) y UO.Random(min, max). Una llamada sin argumentos no se registra. Para un rango "desde y hasta", utilice dos argumentos.
- Random(5, 5) siempre devuelve 5. Random(10, 1) informa un error de rango: los límites no se intercambian silenciosamente. Random(-10, -1) es correcto porque −10 es menor que −1.
- Ambos límites son números enteros int; para fracciones decimales, puede seleccionar unidades enteras de la escala deseada y luego dividir. Por ejemplo, Random(0, 100) / 100.0 proporciona valores discretos de 0 a 1 en incrementos de 0,01.
- El rango completo Random(-2147483648, 2147483647) es válido. La implementación no agrega 1 al máximo en int y, por lo tanto, no se desborda en el límite superior. Para rangos amplios, se descartan valores adicionales para que el resto de la división no sesgue la selección.
- La llamada calcula el número localmente, no envía paquetes y no se detiene. Para una pausa aleatoria, pase el resultado a UO.Wait. Su script debe mantener la latencia mínima requerida por el servidor.
- Guarde el resultado en var si necesita el mismo número varias veces. Dos llamadas independientes a Random pueden devolver valores diferentes. El comando no verifica si la casilla seleccionada es válida para movimiento o transferencia: esto lo verifica el comando de juego correspondiente.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Número aleatorio de 1 a 6 - guión directo

**Parámetros y flujo de ejecución:**

- min baja = 1, max sube = 6. Hay exactamente seis valores posibles: 1, 2, 3, 4, 5 y 6.
- El rollo almacena un número recibido. Print muestra exactamente esto; Convertir.ToString convierte int en una cadena. Ejecutarlo nuevamente puede dar el mismo número.

```csharp
var lower = 1;
var upper = 6;
var roll = UO.Random(lower, upper);
UO.Print("Roll: " + Convert.ToString(roll));
```

### 2. Pausa aleatoria entre 350 y 700 milisegundos - función de script

**Parámetros y flujo de ejecución:**

- min=350 y max=700 definen los límites de retardo habilitados. El resultado, como 350, 512 o 700, se escribe en retraso.
- UO.Wait recibe un argumento de retraso en milisegundos. La pausa ocurre en UO.Wait; Random solo calcula el número.
- Elija el límite inferior según las acciones y requisitos de su servidor. El retraso aleatorio no sustituye a la espera de que el servidor responda si la siguiente acción necesita esa respuesta.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var delay = UO.Random(350, 700);
    UO.Print("Waiting " + Convert.ToString(delay) + " ms");
    UO.Wait(delay);
    UO.Print("Wait finished");
    return null;
}
```

### 3. Seleccione una de las tres acciones como condición: clase de escenario

**Parámetros y flujo de ejecución:**

- min=1, max=3: la elección es 1, 2 o 3. Cada sucursal corresponde a uno de los números válidos.
- La llamada a Random se ejecuta una vez antes del if. Si lo vuelves a convocar en cada condición, serán elecciones diferentes.
- Reemplace Print con las acciones deseadas en su secuencia de comandos, manteniendo las comprobaciones de condición, rango y respuesta del servidor para esas acciones.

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
        var choice = UO.Random(1, 3);
        if (Truth(choice == 1))
        {
            UO.Print("First action");
        }
        else
        {
            if (Truth(choice == 2))
            {
                UO.Print("Second action");
            }
            else
            {
                UO.Print("Third action");
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 4. Seleccione un lugar para MassMove dentro de la mochila - guión directo

**Parámetros y flujo de ejecución:**

- Primero Random: min=50, max=90, resultado x. Segundo: min=60, max=100, resultado y. Estas son dos coordenadas independientes dentro del contenedor, no coordenadas de pantalla ni coordenadas de mapa.
- En MassMove retraso=350 ms, cantidad=10 elementos enteros, type=0 se determina mediante la primera transferencia manual, destino=backpack, x/y se toman de las variables, z=0.
- Después del comando, arrastre la muestra con el mouse desde el contenedor original. Toda esta inclusión de MassMove utiliza una posición seleccionada. Aleatorizar la posición de cada elemento individual requiere un bucle con MoveItem separado en lugar de una sola llamada a MassMove.
- Selecciona el rango X/Y dentro del área disponible de tu mochila. El servidor puede cambiar la ubicación de los elementos.

```csharp
var x = UO.Random(50, 90);
var y = UO.Random(60, 100);
UO.MassMove(350, 10, 0, "backpack", x, y, 0);
UO.Print("Drag a source item; position: " + Convert.ToString(x) + ", " + Convert.ToString(y));
```

### 5. Desplazamiento negativo relativo a la coordenada original - función de script

**Parámetros y flujo de ejecución:**

- En ambas llamadas min=−2 y max=2: −2, −1, 0, 1, 2 son posibles. GetX/GetY lee las coordenadas del personaje sin argumentos.
- x/y es solo una celda calculada en un cuadrado alrededor del personaje. Este ejemplo no comienza a moverse ni a lanzar objetos.
- Una celda aleatoria puede ser intransitable o estar más allá del borde del mapa. Antes de la acción del juego, utilice comprobaciones apropiadas de coordenadas y rutas.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var offsetX = UO.Random(-2, 2);
    var offsetY = UO.Random(-2, 2);
    var x = UO.GetX() + offsetX;
    var y = UO.GetY() + offsetY;
    UO.Print("Candidate tile: " + Convert.ToString(x) + ", " + Convert.ToString(y));
    return null;
}
```

### 6. Compatibilidad mantenida con Random(max) - clase de escenario

**Parámetros y flujo de ejecución:**

- En Random(count) solo hay max=10: sin límite superior, 0..9 posible. El número 10 no aparece.
- En Random(0, count−1) min=0 y max=9 inclusive: el rango válido es el mismo, pero la llamada realiza una nueva elección independiente.
- El recuento debe ser positivo para la selección del índice. El caso especial compatible Random(0)=0 no significa que la colección vacía tenga un elemento en el índice 0.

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
        var count = 10;
        var index = UO.Random(count);
        var equivalent = UO.Random(0, count - 1);
        UO.Print("Index 0..9: " + Convert.ToString(index));
        UO.Print("Another independent index: " + Convert.ToString(equivalent));
        return null;
    }
}
```

### 7. Límites iguales y rango completo int - guión directo

**Parámetros y flujo de ejecución:**

- min=7 y max=7 dan un único resultado 7.
- min=−100 y max=−50 dan solo números negativos, incluidos ambos límites.
- La última llamada cubre todo el bit 32 firmado int. Su resultado puede ser positivo, negativo o cero.
- Los límites se pasan de más pequeños a más grandes. La llamada errónea a Random(10, 1) se detiene con el mensaje min no debe exceder max; no es necesario utilizarlo para un rango invertido.

```csharp
var fixedValue = UO.Random(7, 7);
var negative = UO.Random(-100, -50);
var signedValue = UO.Random(-2147483648, 2147483647);
UO.Print("Fixed: " + Convert.ToString(fixedValue));
UO.Print("Negative: " + Convert.ToString(negative));
UO.Print("Signed Integer: " + Convert.ToString(signedValue));
```
