[Українська](API-UO-PartyMembersList) · [Русский](RU-API-UO-PartyMembersList) · [English](EN-API-UO-PartyMembersList) · [Deutsch](DE-API-UO-PartyMembersList) · [Français](FR-API-UO-PartyMembersList) · [Italiano](IT-API-UO-PartyMembersList) · [Español](ES-API-UO-PartyMembersList) · [繁體中文](ZH-TW-API-UO-PartyMembersList) · [日本語](JA-API-UO-PartyMembersList) · [한국어](KO-API-UO-PartyMembersList)

# UO.PartyMembersList

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
dynamic UO.PartyMembersList();
```

Bridge filtra las entradas Party.Members que no están vacías y las almacena serial en orden de lista.

## Parámetros

No hay parámetros.

## Valor devuelto

Matriz de miembros int serial de Party.Members local. Se excluyen las entradas vacías/Serial=0. La matriz puede estar vacía.

## Comportamiento

- Bridge filtra las entradas Party.Members que no están vacías y las almacena serial en orden de lista. La llamada no actualiza el grupo desde el servidor y no invita a miembros.
- Lee el estado local actual. No hay paquete, objetivo o actualización automática; las lecturas individuales pueden ver diferentes estados.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Bridge filtra las entradas Party.Members que no están vacías y las almacena serial en orden de lista.

```csharp
var members = UO.PartyMembersList();
UO.Print(UO.GetArrayLength(members));
```

### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Bridge filtra las entradas Party.Members que no están vacías y las almacena serial en orden de lista. La llamada no actualiza el grupo desde el servidor y no invita a miembros.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var members = UO.PartyMembersList();
    if (Truth(UO.GetArrayLength(members) > 0))
    {
        UO.Print(Hex(members[0]));
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Lee el estado local actual. No hay paquete, objetivo o actualización automática; las lecturas individuales pueden ver diferentes estados.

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
        var before = UO.PartyMembersList();
        UO.Wait(500);
        var after = UO.PartyMembersList();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```
