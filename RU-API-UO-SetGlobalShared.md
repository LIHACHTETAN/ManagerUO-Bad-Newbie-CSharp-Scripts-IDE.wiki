[Українська](API-UO-SetGlobalShared) · [Русский](RU-API-UO-SetGlobalShared) · [English](EN-API-UO-SetGlobalShared) · [Deutsch](DE-API-UO-SetGlobalShared) · [Français](FR-API-UO-SetGlobalShared) · [Italiano](IT-API-UO-SetGlobalShared) · [Español](ES-API-UO-SetGlobalShared) · [繁體中文](ZH-TW-API-UO-SetGlobalShared) · [日本語](JA-API-UO-SetGlobalShared) · [한국어](KO-API-UO-SetGlobalShared)

# UO.SetGlobalShared

## Сигнатуры C#

```csharp
void UO.SetGlobalShared(object? name, object? value);
```

## Поведение и результат

SetGlobal и GetGlobal используют одно пространство для всех скриптов и профилей, включая разные процессы Full Client и Client. Значения хранятся как строки; отсутствующий ключ возвращает "N/A". Регистр ключа учитывается. Формы с region используют пару region/name. Файл Manager/Game Manager/CSharp/globals.json читается заново под межпроцессной блокировкой; перезапуск сохраняет значения. Shared-формы — явные синонимы этого же хранилища.

## Параметры

- `name` — Имя общего ключа с учётом регистра.
- `value` — Значение, сохраняемое как текст.

Каждый блок — полный отдельный .csx. Замените демонстрационные serial, type и координаты своими. Параметры идут в порядке сигнатуры; именованные параметры C# позволяют явно указать их назначение.

## Команды чата

```text
#setglobalshared team.delay 350
```

## Самостоятельные примеры C#

Каждый блок — полный отдельный .csx. Замените демонстрационные serial, type и координаты своими. Параметры идут в порядке сигнатуры; именованные параметры C# позволяют явно указать их назначение.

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

## Внутренние вызовы

```text
CSharpGameApi.SetGlobalShared
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.State.Globals.SetGlobalShared
```

```text
Globals -> SharedGlobalStore -> named mutex -> atomic JSON replacement
```


[InjectionScript.Runtime.State.SharedGlobalStore.Set](RU-Runtime-Helpers-2#helper-2b04b57be6653635)

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Реализация команды

Фрагмент исходного кода `Globals.cs`.

```csharp INTERNALIMPLEMENTATION
        public static void SetGlobalShared(string name, string value) => Store.Set(name, value);
        public static void SetGlobalShared(string name, int value) => SetGlobalShared(name, value.ToString(CultureInfo.InvariantCulture));
        public static void SetGlobalShared(string name, double value) => SetGlobalShared(name, value.ToString(CultureInfo.InvariantCulture));
```

- **Вызывает или использует** · `Globals.SetGlobalShared` → `SharedGlobalStore.Set`

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
