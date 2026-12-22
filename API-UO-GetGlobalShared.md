[Українська](API-UO-GetGlobalShared) · [Русский](RU-API-UO-GetGlobalShared) · [English](EN-API-UO-GetGlobalShared) · [Deutsch](DE-API-UO-GetGlobalShared) · [Français](FR-API-UO-GetGlobalShared) · [Italiano](IT-API-UO-GetGlobalShared) · [Español](ES-API-UO-GetGlobalShared) · [繁體中文](ZH-TW-API-UO-GetGlobalShared) · [日本語](JA-API-UO-GetGlobalShared) · [한국어](KO-API-UO-GetGlobalShared)

# UO.GetGlobalShared

## Сигнатури C#

```csharp
string UO.GetGlobalShared(object? name);
```

## Поведінка та результат

SetGlobal і GetGlobal мають спільний простір для всіх скриптів і профілів, також між процесами Full Client та Client. Значення зберігаються як рядки; відсутній ключ повертає "N/A". Регістр ключа враховується. Форми з region використовують пару region/name. Файл Manager/Game Manager/CSharp/globals.json читається свіжим під міжпроцесним блокуванням; перезапуск не стирає значення. Shared-форми є явними синонімами того самого сховища.

## Параметри

- `name` — Ім’я спільного ключа, чутливе до регістру.

Кожен блок — повний окремий .csx. Демонстраційні serial, type та координати замініть своїми. Параметри передаються у порядку сигнатури; іменовані параметри C# дозволяють явно вказати їх призначення.

## Команди чату

```text
#getglobalshared team.delay
```

## Самостійні приклади C#

Кожен блок — повний окремий .csx. Демонстраційні serial, type та координати замініть своїми. Параметри передаються у порядку сигнатури; іменовані параметри C# дозволяють явно вказати їх призначення.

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

## Внутрішні виклики

```text
CSharpGameApi.GetGlobalShared
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.State.Globals.GetGlobalShared
```

```text
Globals -> SharedGlobalStore -> named mutex -> atomic JSON replacement
```


[InjectionScript.Runtime.State.SharedGlobalStore.Get](Runtime-Helpers-3#helper-3cf9192f0044e883)

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Реалізація команди

Фрагмент вихідного коду `Globals.cs`.

```csharp INTERNALIMPLEMENTATION
        public static string GetGlobalShared(string name) => Store.Get(name);
```

- **Викликає або використовує** · `Globals.GetGlobalShared` → `SharedGlobalStore.Get`

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
