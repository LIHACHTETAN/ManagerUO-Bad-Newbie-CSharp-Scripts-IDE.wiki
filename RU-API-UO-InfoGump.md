[Українська](API-UO-InfoGump) · [Русский](RU-API-UO-InfoGump) · [English](EN-API-UO-InfoGump) · [Deutsch](DE-API-UO-InfoGump) · [Français](FR-API-UO-InfoGump) · [Italiano](IT-API-UO-InfoGump) · [Español](ES-API-UO-InfoGump) · [繁體中文](ZH-TW-API-UO-InfoGump) · [日本語](JA-API-UO-InfoGump) · [한국어](KO-API-UO-InfoGump)

# UO.InfoGump

## Сигнатуры C#

```csharp
string UO.InfoGump();
string UO.InfoGump(object? gump);
```

## Поведение и результат

Команды Info возвращают данные скрипту. При открытом игровом окне они дополнительно показывают таблицу: имя поля слева, значение справа, разделители, выделение, Ctrl+C и прокрутка. Без графического клиента таблица не создаётся. Показываются все сведения, доступные клиенту; скрытые данные сервера недоступны.

InfoGump() и чат InfoGump last / Info Gump Last Gump читают последнее активное серверное окно. Явный ID выбирает конкретное окно. Инспектор не становится последним серверным gump. InfoGumps возвращает список и показывает его таблицу, если игровое окно открыто.

## Параметры

- `gump` — ID серверного окна или его индекс; -1 — последнее активное.

Префикс настраивается в C# Scripts IDE. В примерах # обозначает выбранный префикс. Параметры разделяются пробелами; кавычки сохраняют текст одним параметром. id означает serial, type — graphic. xy x y [z] выбирает первый загруженный объект в точке; type без координат — первый найденный объект этого типа. У InfoTile третий аргумент формы (x,y,map) — карта, а не Z.

## Команды чата

```text
#infogump
#infogump last
#info gump last gump
#infogump 0x12345678
```

## Самостоятельные примеры C#

Каждый блок — полный отдельный .csx. Замените демонстрационные serial, type и координаты своими. Параметры идут в порядке сигнатуры; именованные параметры C# позволяют явно указать их назначение.

### 1

```csharp
string report = UO.InfoGump();
UO.Print(report);
```

### 2

```csharp
UO.Print(UO.InfoGump(0x12345678));
```

### 3

```csharp
string ReadLatestWindow() => UO.InfoGump();
UO.Print(ReadLatestWindow());
```

### 4

```csharp
new CommandSample().Execute(UO);

sealed class CommandSample
{
    public void Execute(global::ClassicUO.CSharp.CSharpGameApi api)
    {
        string report = api.InfoGump();
        api.Print(report);
    }
}
```

## Внутренние вызовы

```text
CSharpGameApi.InfoGump
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.InfoGump
```

```text
ClassicUOInjectionApiBridge -> YokoInfoReport -> YokoInfoGump
```
