[Українська](API-UO-Launch) · [Русский](RU-API-UO-Launch) · [English](EN-API-UO-Launch) · [Deutsch](DE-API-UO-Launch) · [Français](FR-API-UO-Launch) · [Italiano](IT-API-UO-Launch) · [Español](ES-API-UO-Launch) · [繁體中文](ZH-TW-API-UO-Launch) · [日本語](JA-API-UO-Launch) · [한국어](KO-API-UO-Launch)

# UO.Launch

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.Launch(object? arg0);
int UO.Launch(object? arg0, object? arg1);
int UO.Launch(object? arg0, object? arg1, object? arg2);
int UO.Launch(object? arg0, object? arg1, object? arg2, object? arg3);
```

## Parámetros

- `file` — Ruta/nombre obligatorio del programa o documento; convertido a texto, se eliminan los espacios exteriores. Un valor vacío da 0 y un mensaje de error. Para seleccionar el programa exacto, utilice la ruta completa; No es necesario agregar comillas externas al archivo.
- `workingDirectory` — Carpeta de trabajo opcional del proceso. Si hay una omisión o una línea vacía, se toma la carpeta del script actual. Si el tiempo de ejecución no tiene dicha carpeta, bridge usa la carpeta de trabajo actual del cliente. Esta no siempre es la carpeta del juego o la carpeta del cliente EXE.
- `hidden`: valor booleano opcional, predeterminado false. true desactiva la apertura a través del shell del sistema operativo y solicita el inicio sin una ventana de consola; necesitas un archivo ejecutable. false permite asociaciones de documentos. El programa GUI todavía puede mostrar su ventana.

## Valor devuelto

int: 1 (true) si Process.Start devolvió un objeto de proceso; en caso contrario 0 (false). En C# verifique resultado == 1 o resultado!= 0; int no se puede comparar directamente con true. Esto no es PID, un código de salida ni una confirmación de finalización del trabajo. Si se produce una excepción, se genera un error y se devuelve 0. Al abrir un documento a través de un programa que ya se está ejecutando, el sistema operativo a veces no devuelve un nuevo proceso: 0 en este caso no prueba que el documento no se abrió.

## Comportamiento

- Sólo se permiten sobrecargas de uno a cuatro argumentos, en el orden especificado. Para especificar oculto y dejar la carpeta de trabajo predeterminada, pase una cadena vacía como tercer argumento. Las conversiones de archivo/parámetros/workingDirectory a texto no verifican la existencia del archivo de antemano.
- La carpeta predeterminada está determinada por el script que se está ejecutando actualmente. Con oculto=true la ruta relativa del programa se compara primero con workingDirectory. La búsqueda parcial de nombres de sistema operativo y las asociaciones son específicas del sistema; la ruta completa elimina la ambigüedad. Si la carpeta o el programa de trabajo no está disponible, es posible que el inicio falle.
- El proceso externo se ejecuta de forma independiente. Launch no espera a que se complete, no lee stdout/stderr y no lo finaliza cuando se detiene el script. true para oculto es una solicitud de un método de inicio y no una garantía de la invisibilidad de ninguna ventana. El objeto Proceso se libera después de la solicitud; el programa en ejecución continúa ejecutándose.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Abra un informe de minería listo para usar: guión directo

**Parámetros y flujo de ejecución:**

- Coloque el botín-report.txt existente junto al script. El sistema operativo lo abre con la aplicación asignada al .txt. Main devuelve el resultado de la solicitud Launch, no el contenido del informe ni la confirmación de que se leyó.

```csharp
var started = UO.Launch("loot-report.txt");
return started;
```

### 2. Pasar ruta con espacios al editor - función de script

**Parámetros y flujo de ejecución:**

- La carpeta y el informe deben existir; reemplázalos por los tuyos propios. Chr(34) incluye la ruta completa del informe entre comillas dobles dentro de los argumentos. notepad.exe debe ser accesible para el sistema. false habilita la ventana del editor normal.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var report = "C:\\UO Scripts\\loot report.txt";
    var arguments = Chr(34) + report + Chr(34);
    return UO.Launch("notepad.exe", arguments, "C:\\UO Scripts", false);
    return null;
}

string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
```

### 3. Prepare una lista de registros locales sin una ventana de consola: clase de script

**Parámetros y flujo de ejecución:**

- El ejemplo de Windows ejecuta el cmd.exe integrado. En la carpeta del script, se crea o se sobrescribe log-files.txt con una lista de *.logs. Un tercer argumento vacío guarda la carpeta del script, true oculta la consola. true desde Principal significa solo iniciar: es posible que el archivo aún no esté listo y la ausencia de *.log o un error de utilidad no cambia el resultado ya obtenido Launch.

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
        var started = UO.Launch("cmd.exe", "/d /c dir /b *.log > log-files.txt", "", true);
        if (Truth(started == 0))
        {
            return false;
        }

        return true;
        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
