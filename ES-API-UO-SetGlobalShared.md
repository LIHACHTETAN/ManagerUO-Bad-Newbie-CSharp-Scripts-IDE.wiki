[Українська](API-UO-SetGlobalShared) · [Русский](RU-API-UO-SetGlobalShared) · [English](EN-API-UO-SetGlobalShared) · [Deutsch](DE-API-UO-SetGlobalShared) · [Français](FR-API-UO-SetGlobalShared) · [Italiano](IT-API-UO-SetGlobalShared) · [Español](ES-API-UO-SetGlobalShared) · [繁體中文](ZH-TW-API-UO-SetGlobalShared) · [日本語](JA-API-UO-SetGlobalShared) · [한국어](KO-API-UO-SetGlobalShared)

# UO.SetGlobalShared

## Firmas C#

```csharp
void UO.SetGlobalShared(object? name, object? value);
```

## Comportamiento y resultado

SetGlobal y GetGlobal comparten valores entre todos los scripts, perfiles y procesos Full Client/Client. Los valores son cadenas; una clave ausente devuelve "N/A". Se distingue mayúsculas; las formas region usan region/name. Manager/Game Manager/CSharp/globals.json persiste y se relee bajo bloqueo entre procesos. Las formas Shared usan el mismo almacén.

## Parámetros

- `name` — Nombre de clave compartida que distingue mayúsculas.
- `value` — Valor guardado como texto.

Cada bloque es un .csx completo. Sustituya serials, tipos y coordenadas de ejemplo. El orden y los argumentos C# con nombre siguen la firma.

## Comandos del chat

```text
#setglobalshared team.delay 350
```

## Ejemplos C# completos

Cada bloque es un .csx completo. Sustituya serials, tipos y coordenadas de ejemplo. El orden y los argumentos C# con nombre siguen la firma.

### 1

```csharp
UO.SetGlobalShared("team.target", 0x40001234);
UO.Print(UO.GetGlobal("team.target"));
```

### 2

```csharp
UO.SetGlobal("team.message", "Привіт");
UO.Print(UO.GetGlobalShared("team.message"));
```

### 3

```csharp
string key = "team.delay";
UO.SetGlobalShared(key, 350);
UO.Print(UO.GetGlobalShared(key));
```

### 4

```csharp
new CommandSample().Execute(UO);

sealed class CommandSample
{
    public void Execute(global::ClassicUO.CSharp.CSharpGameApi api)
    {
        api.SetGlobalShared("team.target", 0x40001234);
        api.Print(api.GetGlobal("team.target"));
    }
}
```

## Llamadas internas

```text
CSharpGameApi.SetGlobalShared
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.State.Globals.SetGlobalShared
```

```text
Globals -> SharedGlobalStore -> named mutex -> atomic JSON replacement
```


[InjectionScript.Runtime.State.SharedGlobalStore.Set](ES-Runtime-Helpers-2#helper-2b04b57be6653635)

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Implementación del comando

Extracto del código fuente `Globals.cs`.

```csharp INTERNALIMPLEMENTATION
        public static void SetGlobalShared(string name, string value) => Store.Set(name, value);
        public static void SetGlobalShared(string name, int value) => SetGlobalShared(name, value.ToString(CultureInfo.InvariantCulture));
        public static void SetGlobalShared(string name, double value) => SetGlobalShared(name, value.ToString(CultureInfo.InvariantCulture));
```

- **Llama o utiliza** · `Globals.SetGlobalShared` → `SharedGlobalStore.Set`

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
