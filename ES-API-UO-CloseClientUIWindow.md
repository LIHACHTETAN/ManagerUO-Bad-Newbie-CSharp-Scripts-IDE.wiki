[Українська](API-UO-CloseClientUIWindow) · [Русский](RU-API-UO-CloseClientUIWindow) · [English](EN-API-UO-CloseClientUIWindow) · [Deutsch](DE-API-UO-CloseClientUIWindow) · [Français](FR-API-UO-CloseClientUIWindow) · [Italiano](IT-API-UO-CloseClientUIWindow) · [Español](ES-API-UO-CloseClientUIWindow) · [繁體中文](ZH-TW-API-UO-CloseClientUIWindow) · [日本語](JA-API-UO-CloseClientUIWindow) · [한국어](KO-API-UO-CloseClientUIWindow)

# UO.CloseClientUIWindow

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.CloseClientUIWindow(object? arg0, object? arg1);
```

Cierra la ventana del cliente local del tipo especificado para un objeto específico. Por ejemplo, puedes quitar el muñeco de papel del personaje, su estado o la ventana de la mochila. El comando no cierra el cliente del juego y no responde a los botones de activación del servidor.

## Parámetros

- `UIWindowType` — Código de ventana numérico obligatorio: 0 — muñeco de papel (equipo), 1 — estado del personaje, 2 — perfil, 3 — contenedor. Esta es una lista separada de cuatro códigos, no el cuerpo graphic/type ni el ID server gump. Otros números no encuentran la ventana.
- `ID` — Serie del objeto al que pertenece la ventana: carácter self/serial para los tipos 0..2, contenedor backpack/serial para el tipo 3. Acepta un número, una cadena hexadecimal o un alias de objeto resoluble. Este no es el número de ventana en la lista InfoGumps. Un alias de objeto desconocido se convierte en 0.

## Valor devuelto

void - sin valor. La llamada se escribe en una línea aparte, sin var resultado = y sin if UO.CloseClientUIWindow(...). Si no hay ninguna ventana abierta adecuada, no pasa nada; el comando no devuelve true/false.

## Comportamiento

- Ambos parámetros son obligatorios. Se comparan tanto la clase de ventana como LocalSerial. Llamar con (3, self) no significa mochila: la mochila requiere backpack.
- La omisión afecta a ventanas de este tipo abiertas, aún no destruidas/serial; todas las ventanas coincidentes se cierran en el hilo del juego. Las ventanas restantes permanecen abiertas.
- La interfaz se cierra, los elementos no se eliminan del contenedor y el personaje no desaparece del mundo. Es seguro repetirlo: si la ventana ya está cerrada, no hay coincidencia.
- Para diálogos del lado del servidor, estudie [UO.CloseSimpleGump](ES-API-UO-CloseSimpleGump) y [UO.NumGumpButton](ES-API-UO-NumGumpButton); los códigos 0..3 de este comando no se aplican allí.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Quita tu muñeca de papel - guión directo

**Parámetros y flujo de ejecución:**

- Sólo se cierra la ventana del equipo de tu personaje; su estado, perfil y mochila siguen siendo ventanas separadas.

```csharp
UO.CloseClientUIWindow(0, "self");
```

### 2. Cierre la ventana de la mochila después de trabajar con cosas: función de script

**Parámetros y flujo de ejecución:**

- Si la mochila no fue abierta, la acción no cambiará nada. Este comando no mueve elementos y no devuelve ningún resultado.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Connected()) && Truth(UO.Exists("backpack")))
    {
        UO.CloseClientUIWindow(3, "backpack");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Eliminar el estado y el perfil del personaje seleccionado - clase de escenario

**Parámetros y flujo de ejecución:**

- 1 - estado, 2 - perfil. La identificación es serial del mobile seleccionado. ASC(texto,0) aquí analiza la cadena serial en un número con un 0 de repuesto. El procedimiento de usuario no promete nada sobre la presencia de una ventana; Ambas llamadas tienen Unidad.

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
        var selected = Asc(UO.GetSerial("lasttarget"), 0);
        CloseMobilePanels(selected);
        return null;
    }

    void CloseMobilePanels(dynamic id)
    {
        if (Truth(id == 0) || !(Truth(UO.Exists(id))))
        {
            return;
        }

        UO.CloseClientUIWindow(1, id);
        UO.CloseClientUIWindow(2, id);
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
