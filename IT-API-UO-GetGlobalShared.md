[Українська](API-UO-GetGlobalShared) · [Русский](RU-API-UO-GetGlobalShared) · [English](EN-API-UO-GetGlobalShared) · [Deutsch](DE-API-UO-GetGlobalShared) · [Français](FR-API-UO-GetGlobalShared) · [Italiano](IT-API-UO-GetGlobalShared) · [Español](ES-API-UO-GetGlobalShared) · [繁體中文](ZH-TW-API-UO-GetGlobalShared) · [日本語](JA-API-UO-GetGlobalShared) · [한국어](KO-API-UO-GetGlobalShared)

# UO.GetGlobalShared

## Firme C#

```csharp
string UO.GetGlobalShared(object? name);
```

## Comportamento e risultato

SetGlobal e GetGlobal condividono valori tra tutti gli script, profili e processi Full Client/Client. I valori sono stringhe; una chiave assente dà "N/A". Le maiuscole contano; le forme region usano region/name. Manager/Game Manager/CSharp/globals.json persiste e viene riletto con blocco fra processi. Le forme Shared usano lo stesso archivio.

## Parametri

- `name` — Nome della chiave condivisa, sensibile alle maiuscole.

Ogni blocco è un .csx completo. Sostituire serial, tipi e coordinate di esempio. Ordine e argomenti C# nominati seguono la firma.

## Comandi chat

```text
#getglobalshared team.delay
```

## Esempi C# completi

Ogni blocco è un .csx completo. Sostituire serial, tipi e coordinate di esempio. Ordine e argomenti C# nominati seguono la firma.

### 1

```csharp
UO.Print(UO.GetGlobalShared("team.target"));
```

### 2

```csharp
UO.SetGlobal("team.message", "Привіт");
string value = UO.GetGlobalShared("team.message");
UO.Print(value);
```

### 3

```csharp
foreach (string key in new[] { "team.target", "team.delay" })
    UO.Print(UO.GetGlobalShared(key));
```

### 4

```csharp
new CommandSample().Execute(UO);

sealed class CommandSample
{
    public void Execute(global::ClassicUO.CSharp.CSharpGameApi api)
    {
        api.Print(api.GetGlobalShared("team.target"));
    }
}
```

## Chiamate interne

```text
CSharpGameApi.GetGlobalShared
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.State.Globals.GetGlobalShared
```

```text
Globals -> SharedGlobalStore -> named mutex -> atomic JSON replacement
```


[InjectionScript.Runtime.State.SharedGlobalStore.Get](IT-Runtime-Helpers-3#helper-3cf9192f0044e883)

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Implementazione del comando

Estratto del codice sorgente `Globals.cs`.

```csharp INTERNALIMPLEMENTATION
        public static string GetGlobalShared(string name) => Store.Get(name);
```

- **Chiama o usa** · `Globals.GetGlobalShared` → `SharedGlobalStore.Get`

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
