[Українська](API-UO-InfoGumps) · [Русский](RU-API-UO-InfoGumps) · [English](EN-API-UO-InfoGumps) · [Deutsch](DE-API-UO-InfoGumps) · [Français](FR-API-UO-InfoGumps) · [Italiano](IT-API-UO-InfoGumps) · [Español](ES-API-UO-InfoGumps) · [繁體中文](ZH-TW-API-UO-InfoGumps) · [日本語](JA-API-UO-InfoGumps) · [한국어](KO-API-UO-InfoGumps)

# UO.InfoGumps

[Код точки входа](RU-Runtime-Entry-Points#entry-uo-infogumps)

## Сигнатуры C#

```csharp
string UO.InfoGumps();
string UO.InfoGumps(object? gump);
```

## Поведение и результат

Режим вызова определяет результат: команда из графического чата или привязанная команда открывает таблицу с полями, значениями, Ctrl+C и прокруткой. Обычный C#-скрипт получает строку данных без окон и прицела, даже при открытом игровом окне. Доступны только известные клиенту данные.

InfoGump() читает последнее активное окно: серверный диалог либо локальное окно клиента. Можно передать ID или индекс; last, LastGump и Last Gump означают последнее окно. InfoGumps возвращает список. Окна самого инспектора исключены. Таблица открывается только для графической команды.

## Параметры

- `gump` — ID серверного окна или его индекс; -1 — последнее активное.

Префикс настраивается в C# Scripts IDE. В примерах # обозначает выбранный префикс. Параметры разделяются пробелами; кавычки сохраняют текст одним параметром. id означает serial, type — graphic. xy x y [z] выбирает первый загруженный объект в точке; type без координат — первый найденный объект этого типа. У InfoTile третий аргумент формы (x,y,map) — карта, а не Z.

## Команды чата

```text
#infogumps
```

## Самостоятельные примеры C#

Каждый блок — полный отдельный .csx. Замените демонстрационные serial, type и координаты своими. Параметры идут в порядке сигнатуры; именованные параметры C# позволяют явно указать их назначение.

### 1

```csharp
UO.Print(UO.InfoGumps());
```

### 2

```csharp
string report = UO.InfoGumps(0x12345678);
UO.Print(report);
```

### 3

```csharp
string ReadAllWindows() => UO.InfoGumps();
UO.Print(ReadAllWindows());
```

### 4

```csharp
new CommandSample().Execute(UO);

sealed class CommandSample
{
    public void Execute(global::ClassicUO.CSharp.CSharpGameApi api)
    {
        api.Print(api.InfoGumps());
    }
}
```

## Внутренние вызовы

```text
CSharpGameApi.InfoGumps
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.InfoGumps
```

```text
ClassicUOInjectionApiBridge -> BadNewbieInfoReport -> BadNewbieInfoGump
```
