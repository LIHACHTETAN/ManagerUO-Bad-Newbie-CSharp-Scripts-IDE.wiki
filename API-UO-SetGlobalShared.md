[Українська](API-UO-SetGlobalShared) · [Русский](RU-API-UO-SetGlobalShared) · [English](EN-API-UO-SetGlobalShared) · [Deutsch](DE-API-UO-SetGlobalShared) · [Français](FR-API-UO-SetGlobalShared) · [Italiano](IT-API-UO-SetGlobalShared) · [Español](ES-API-UO-SetGlobalShared) · [繁體中文](ZH-TW-API-UO-SetGlobalShared) · [日本語](JA-API-UO-SetGlobalShared) · [한국어](KO-API-UO-SetGlobalShared)

# UO.SetGlobalShared

## Сигнатури C#

```csharp
void UO.SetGlobalShared(object? name, object? value);
```

## Поведінка та результат

SetGlobal і GetGlobal мають спільний простір для всіх скриптів і профілів, також між процесами Full Client та Client. Значення зберігаються як рядки; відсутній ключ повертає "N/A". Регістр ключа враховується. Форми з region використовують пару region/name. Файл Manager/Game Manager/CSharp/globals.json читається свіжим під міжпроцесним блокуванням; перезапуск не стирає значення. Shared-форми є явними синонімами того самого сховища.

## Параметри

- `name` — Ім’я спільного ключа, чутливе до регістру.
- `value` — Значення, яке зберігається як текст.

Кожен блок — повний окремий .csx. Демонстраційні serial, type та координати замініть своїми. Параметри передаються у порядку сигнатури; іменовані параметри C# дозволяють явно вказати їх призначення.

## Команди чату

```text
#setglobalshared team.delay 350
```

## Самостійні приклади C#

Кожен блок — повний окремий .csx. Демонстраційні serial, type та координати замініть своїми. Параметри передаються у порядку сигнатури; іменовані параметри C# дозволяють явно вказати їх призначення.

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

## Внутрішні виклики

```text
CSharpGameApi.SetGlobalShared
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.State.Globals.SetGlobalShared
```

```text
Globals -> SharedGlobalStore -> named mutex -> atomic JSON replacement
```


[InjectionScript.Runtime.State.SharedGlobalStore.Set](Runtime-Helpers-2#helper-2b04b57be6653635)

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Реалізація команди

Фрагмент вихідного коду `Globals.cs`.

```csharp INTERNALIMPLEMENTATION
        public static void SetGlobalShared(string name, string value) => Store.Set(name, value);
        public static void SetGlobalShared(string name, int value) => SetGlobalShared(name, value.ToString(CultureInfo.InvariantCulture));
        public static void SetGlobalShared(string name, double value) => SetGlobalShared(name, value.ToString(CultureInfo.InvariantCulture));
```

- **Викликає або використовує** · `Globals.SetGlobalShared` → `SharedGlobalStore.Set`

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
