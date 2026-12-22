[Українська](API-UO-GetGlobalShared) · [Русский](RU-API-UO-GetGlobalShared) · [English](EN-API-UO-GetGlobalShared) · [Deutsch](DE-API-UO-GetGlobalShared) · [Français](FR-API-UO-GetGlobalShared) · [Italiano](IT-API-UO-GetGlobalShared) · [Español](ES-API-UO-GetGlobalShared) · [繁體中文](ZH-TW-API-UO-GetGlobalShared) · [日本語](JA-API-UO-GetGlobalShared) · [한국어](KO-API-UO-GetGlobalShared)

# UO.GetGlobalShared

## C#-Signaturen

```csharp
string UO.GetGlobalShared(object? name);
```

## Verhalten und Ergebnis

SetGlobal und GetGlobal teilen Werte zwischen allen Skripten, Profilen und Full-/Client-Prozessen. Werte sind Zeichenfolgen; fehlende Schlüssel ergeben "N/A". Groß-/Kleinschreibung zählt; region-Formen verwenden region/name. Manager/Game Manager/CSharp/globals.json bleibt nach Neustarts erhalten und wird mit Prozesssperre frisch gelesen. Shared-Formen verwenden denselben Speicher.

## Parameter

- `name` — Gemeinsamer Schlüsselname mit Groß-/Kleinschreibung.

Jeder Block ist eine vollständige .csx-Datei. Ersetzen Sie Beispiel-serials, Typen und Koordinaten. Parameterreihenfolge und benannte C#-Argumente folgen der Signatur.

## Chatbefehle

```text
#getglobalshared team.delay
```

## Vollständige C#-Beispiele

Jeder Block ist eine vollständige .csx-Datei. Ersetzen Sie Beispiel-serials, Typen und Koordinaten. Parameterreihenfolge und benannte C#-Argumente folgen der Signatur.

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

## Interne Aufrufe

```text
CSharpGameApi.GetGlobalShared
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.State.Globals.GetGlobalShared
```

```text
Globals -> SharedGlobalStore -> named mutex -> atomic JSON replacement
```


[InjectionScript.Runtime.State.SharedGlobalStore.Get](DE-Runtime-Helpers-3#helper-3cf9192f0044e883)

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Implementierung des Befehls

Ausschnitt aus dem Quellcode `Globals.cs`.

```csharp INTERNALIMPLEMENTATION
        public static string GetGlobalShared(string name) => Store.Get(name);
```

- **Ruft auf oder verwendet** · `Globals.GetGlobalShared` → `SharedGlobalStore.Get`

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
