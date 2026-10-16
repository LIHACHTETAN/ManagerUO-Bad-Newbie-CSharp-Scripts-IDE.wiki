[Українська](API-UO-SetGlobal) · [Русский](RU-API-UO-SetGlobal) · [English](EN-API-UO-SetGlobal) · [Deutsch](DE-API-UO-SetGlobal) · [Français](FR-API-UO-SetGlobal) · [Italiano](IT-API-UO-SetGlobal) · [Español](ES-API-UO-SetGlobal) · [繁體中文](ZH-TW-API-UO-SetGlobal) · [日本語](JA-API-UO-SetGlobal) · [한국어](KO-API-UO-SetGlobal)

# UO.SetGlobal

## Сигнатуры C#

```csharp
void UO.SetGlobal(object? name, object? value);
void UO.SetGlobal(object? globalRegion, object? varName, object? varValue);
```

## Поведение и результат

SetGlobal и GetGlobal используют одно пространство для всех скриптов и профилей, включая разные процессы Full Client и Client. Значения хранятся как строки; отсутствующий ключ возвращает "N/A". Регистр ключа учитывается. Формы с region используют пару region/name. Файл Manager/Game Manager/CSharp/globals.json читается заново под межпроцессной блокировкой; перезапуск сохраняет значения. Shared-формы — явные синонимы этого же хранилища.

## Параметры

- `globalRegion` — Пространство имён; объединяется с именем ключа.
- `name` — Имя общего ключа с учётом регистра.
- `value` — Значение, сохраняемое как текст.
- `varName` — Имя общего ключа с учётом регистра.
- `varValue` — Значение, сохраняемое как текст.

Каждый блок — полный отдельный .csx. Замените демонстрационные serial, type и координаты своими. Параметры идут в порядке сигнатуры; именованные параметры C# позволяют явно указать их назначение.

## Команды чата

```text
#setglobal team.target 0x40001234
#set global team.message Привіт усім
```

## Самостоятельные примеры C#

Каждый блок — полный отдельный .csx. Замените демонстрационные serial, type и координаты своими. Параметры идут в порядке сигнатуры; именованные параметры C# позволяют явно указать их назначение.

### 1

```csharp
UO.SetGlobal("team.target", 0x40001234);
UO.Print(UO.GetGlobal("team.target"));
```

### 2

```csharp
UO.SetGlobal("team.message", "Привіт");
UO.Print(UO.GetGlobal("team.message"));
```

### 3

```csharp
UO.SetGlobal("team", "delay", "350");
UO.Print(Convert.ToString(UO.GetGlobal("team", "delay")));
```

### 4

```csharp
new CommandSample().Execute(UO);

sealed class CommandSample
{
    public void Execute(global::ClassicUO.CSharp.CSharpGameApi api)
    {
        api.SetGlobal("team.target", 0x40001234);
        api.Print(api.GetGlobal("team.target"));
    }
}
```

## Внутренние вызовы

```text
CSharpGameApi.SetGlobal
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.RegisterClientApiCompatibility
  -> InjectionScript.Runtime.State.Globals.SetGlobal
```

```text
Globals -> SharedGlobalStore -> named mutex -> atomic JSON replacement
```


[InjectionScript.Runtime.State.SharedGlobalStore.Set](RU-Runtime-Helpers-2#helper-2b04b57be6653635)
