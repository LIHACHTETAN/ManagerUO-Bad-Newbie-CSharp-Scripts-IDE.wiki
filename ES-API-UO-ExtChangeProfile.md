[Українська](API-UO-ExtChangeProfile) · [Русский](RU-API-UO-ExtChangeProfile) · [English](EN-API-UO-ExtChangeProfile) · [Deutsch](DE-API-UO-ExtChangeProfile) · [Français](FR-API-UO-ExtChangeProfile) · [Italiano](IT-API-UO-ExtChangeProfile) · [Español](ES-API-UO-ExtChangeProfile) · [繁體中文](ZH-TW-API-UO-ExtChangeProfile) · [日本語](JA-API-UO-ExtChangeProfile) · [한국어](KO-API-UO-ExtChangeProfile)

# UO.ExtChangeProfile

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
dynamic UO.ExtChangeProfile(object? arg0);
dynamic UO.ExtChangeProfile(object? arg0, object? arg1);
dynamic UO.ExtChangeProfile(object? arg0, object? arg1, object? arg2);
```

Cambia el perfil seleccionado para la siguiente conexión de autocliente cuando se desconecta la sesión.

## Parámetros

- `ProfileName`: nombre de perfil/personaje guardado resuelto por TryResolveProfileCharacter para el fragmento seleccionado. Un nombre vacío/desconocido da -4.
- `ShardName`: nombre de fragmento opcional. Un valor vacío utiliza CurrentProfile.ServerName, World.ServerName o LastServerName.
- `CharName`: nombre de personaje opcional. Un valor vacío utiliza el nombre del perfil guardado.

## Valor devuelto

int: 0 — la selección está preparada; -2 — la sesión del administrador o la conexión/mundo del juego está activa; -3 — se ejecuta más de un script; -4: el nombre/fragmento del perfil no está permitido.

## Comportamiento

- ChangeProfile pasa fragmento/carácter vacío; ExtChangeProfile permite fragmentos y caracteres explícitos. En la sesión del administrador, debe seleccionar otra sesión en ClassicUO Manager; la sesión en ejecución guarda su perfil.
- Si tiene éxito, guarda y descarga el perfil actual, cambia LastServerName, guarda la configuración y asigna el siguiente carácter. La conexión en sí no se inicia; Connect se llama por separado.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Verificar código de falla - script directo

**Parámetros y flujo de ejecución:**

- Utilice el nombre del perfil guardado real; un código negativo describe una falla.

```csharp
var status = UO.ExtChangeProfile("ExampleProfile");
UO.Print(Convert.ToString(status));
```

### 2. Nombre vacío - función de script

**Parámetros y flujo de ejecución:**

- Un cliente independiente deshabilitado sin ninguna otra infracción devuelve -4 para un nombre vacío.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var status = UO.ExtChangeProfile("");
    UO.Print(Convert.ToString(status));
    return null;
}
```

### 3. Conexión después de una selección exitosa - clase de script

**Parámetros y flujo de ejecución:**

- Connect se llama solo después del código 0; La respuesta del servidor aún no ha sido confirmada.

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
        var status = UO.ExtChangeProfile("ExampleProfile");
        if (Truth(status == 0))
        {
            UO.Connect();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
