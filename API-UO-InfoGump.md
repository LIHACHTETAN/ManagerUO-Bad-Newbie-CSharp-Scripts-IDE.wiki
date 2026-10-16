[Українська](API-UO-InfoGump) · [Русский](RU-API-UO-InfoGump) · [English](EN-API-UO-InfoGump) · [Deutsch](DE-API-UO-InfoGump) · [Français](FR-API-UO-InfoGump) · [Italiano](IT-API-UO-InfoGump) · [Español](ES-API-UO-InfoGump) · [繁體中文](ZH-TW-API-UO-InfoGump) · [日本語](JA-API-UO-InfoGump) · [한국어](KO-API-UO-InfoGump)

# UO.InfoGump

## Сигнатури C#

```csharp
string UO.InfoGump();
string UO.InfoGump(object? gump);
```

## Поведінка та результат

Команди Info повертають дані скрипту. За наявності ігрового вікна вони додатково відкривають таблицю: назва поля ліворуч, значення праворуч, роздільники, виділення, Ctrl+C та прокрутка. Без графічного клієнта таблиця не створюється. Показуються всі дані, доступні клієнту; закриті дані сервера отримати неможливо.

InfoGump() та чат InfoGump last / Info Gump Last Gump читають останнє активне серверне вікно. Явний ID вибирає конкретне вікно. Саме інформаційне вікно не замінює останній серверний gump. InfoGumps повертає список і його таблицю, якщо графічне вікно відкрите.

## Параметри

- `gump` — ID серверного вікна або його індекс; -1 — останнє активне.

Префікс налаштовується в C# Scripts IDE. Нижче # — лише приклад префікса. Параметри відокремлюються пробілами; лапки зберігають текст як один параметр. id означає serial, type означає graphic. xy x y [z] вибирає перший завантажений об’єкт у точці; type без координат — перший знайдений відповідний об’єкт. Для InfoTile третій аргумент форми (x,y,map) — номер карти, а не Z.

## Команди чату

```text
#infogump
#infogump last
#info gump last gump
#infogump 0x12345678
```

## Самостійні приклади C#

Кожен блок — повний окремий .csx. Демонстраційні serial, type та координати замініть своїми. Параметри передаються у порядку сигнатури; іменовані параметри C# дозволяють явно вказати їх призначення.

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

## Внутрішні виклики

```text
CSharpGameApi.InfoGump
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.InfoGump
```

```text
ClassicUOInjectionApiBridge -> YokoInfoReport -> YokoInfoGump
```
