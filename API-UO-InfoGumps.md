[Українська](API-UO-InfoGumps) · [Русский](RU-API-UO-InfoGumps) · [English](EN-API-UO-InfoGumps) · [Deutsch](DE-API-UO-InfoGumps) · [Français](FR-API-UO-InfoGumps) · [Italiano](IT-API-UO-InfoGumps) · [Español](ES-API-UO-InfoGumps) · [繁體中文](ZH-TW-API-UO-InfoGumps) · [日本語](JA-API-UO-InfoGumps) · [한국어](KO-API-UO-InfoGumps)

# UO.InfoGumps

## Сигнатури C#

```csharp
string UO.InfoGumps();
string UO.InfoGumps(object? gump);
```

## Поведінка та результат

Команди Info повертають дані скрипту. За наявності ігрового вікна вони додатково відкривають таблицю: назва поля ліворуч, значення праворуч, роздільники, виділення, Ctrl+C та прокрутка. Без графічного клієнта таблиця не створюється. Показуються всі дані, доступні клієнту; закриті дані сервера отримати неможливо.

InfoGump() та чат InfoGump last / Info Gump Last Gump читають останнє активне серверне вікно. Явний ID вибирає конкретне вікно. Саме інформаційне вікно не замінює останній серверний gump. InfoGumps повертає список і його таблицю, якщо графічне вікно відкрите.

## Параметри

- `gump` — ID серверного вікна або його індекс; -1 — останнє активне.

Префікс налаштовується в C# Scripts IDE. Нижче # — лише приклад префікса. Параметри відокремлюються пробілами; лапки зберігають текст як один параметр. id означає serial, type означає graphic. xy x y [z] вибирає перший завантажений об’єкт у точці; type без координат — перший знайдений відповідний об’єкт. Для InfoTile третій аргумент форми (x,y,map) — номер карти, а не Z.

## Команди чату

```text
#infogumps
```

## Самостійні приклади C#

Кожен блок — повний окремий .csx. Демонстраційні serial, type та координати замініть своїми. Параметри передаються у порядку сигнатури; іменовані параметри C# дозволяють явно вказати їх призначення.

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

## Внутрішні виклики

```text
CSharpGameApi.InfoGumps
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.InfoGumps
```

```text
ClassicUOInjectionApiBridge -> YokoInfoReport -> YokoInfoGump
```
