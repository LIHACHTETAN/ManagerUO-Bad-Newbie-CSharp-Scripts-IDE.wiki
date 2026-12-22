[Українська](API-UO-GetGlobalShared) · [Русский](RU-API-UO-GetGlobalShared) · [English](EN-API-UO-GetGlobalShared) · [Deutsch](DE-API-UO-GetGlobalShared) · [Français](FR-API-UO-GetGlobalShared) · [Italiano](IT-API-UO-GetGlobalShared) · [Español](ES-API-UO-GetGlobalShared) · [繁體中文](ZH-TW-API-UO-GetGlobalShared) · [日本語](JA-API-UO-GetGlobalShared) · [한국어](KO-API-UO-GetGlobalShared)

# UO.GetGlobalShared

## Сигнатуры C#

```csharp
string UO.GetGlobalShared(object? name);
```

## Поведение и результат

SetGlobal и GetGlobal используют одно пространство для всех скриптов и профилей, включая разные процессы Full Client и Client. Значения хранятся как строки; отсутствующий ключ возвращает "N/A". Регистр ключа учитывается. Формы с region используют пару region/name. Файл Manager/Game Manager/CSharp/globals.json читается заново под межпроцессной блокировкой; перезапуск сохраняет значения. Shared-формы — явные синонимы этого же хранилища.

## Параметры

- `name` — Имя общего ключа с учётом регистра.

Каждый блок — полный отдельный .csx. Замените демонстрационные serial, type и координаты своими. Параметры идут в порядке сигнатуры; именованные параметры C# позволяют явно указать их назначение.

## Команды чата

```text
#getglobalshared team.delay
```

## Самостоятельные примеры C#

Каждый блок — полный отдельный .csx. Замените демонстрационные serial, type и координаты своими. Параметры идут в порядке сигнатуры; именованные параметры C# позволяют явно указать их назначение.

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

## Внутренние вызовы

```text
CSharpGameApi.GetGlobalShared
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.State.Globals.GetGlobalShared
```

```text
Globals -> SharedGlobalStore -> named mutex -> atomic JSON replacement
```


[InjectionScript.Runtime.State.SharedGlobalStore.Get](RU-Runtime-Helpers-3#helper-3cf9192f0044e883)

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Реализация команды

Фрагмент исходного кода `Globals.cs`.

```csharp INTERNALIMPLEMENTATION
        public static string GetGlobalShared(string name) => Store.Get(name);
```

- **Вызывает или использует** · `Globals.GetGlobalShared` → `SharedGlobalStore.Get`

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
