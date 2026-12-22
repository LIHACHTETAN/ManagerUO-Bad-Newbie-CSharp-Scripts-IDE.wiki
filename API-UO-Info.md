[Українська](API-UO-Info) · [Русский](RU-API-UO-Info) · [English](EN-API-UO-Info) · [Deutsch](DE-API-UO-Info) · [Français](FR-API-UO-Info) · [Italiano](IT-API-UO-Info) · [Español](ES-API-UO-Info) · [繁體中文](ZH-TW-API-UO-Info) · [日本語](JA-API-UO-Info) · [한국어](KO-API-UO-Info)

# UO.Info

[Код точки входу](Runtime-Entry-Points#entry-uo-info)

## Сигнатури C#

```csharp
string UO.Info();
string UO.Info(object? serial);
string UO.Info(object? type, object? x = null, object? y = null);
string UO.Info(object? type, object? x, object? y, object? z);
```

## Поведінка та результат

Режим виклику визначає результат: команда з графічного чату або прив’язаної команди відкриває таблицю з полями, значеннями, Ctrl+C та прокруткою. Звичайний C#-скрипт отримує рядок даних без вікон і без прицілу, навіть коли ігрове вікно відкрите. Доступні лише дані, відомі клієнту.

У графічному чаті Info та InfoTile без аргументів вмикають приціл. У скрипті Info() читає останню об’єктну ціль або свого персонажа, а InfoTile() — землю під персонажем. Явні serial, type та координати читають заданий об’єкт або тайл. Третій аргумент InfoTile(x,y,map) — номер карти.

## Параметри

- `serial` — Серійний номер об’єкта або збережений псевдонім.
- `type` — Графічний ID предмета; -1 — будь-який тип у вказаній точці.
- `x` — Координата X світу.
- `y` — Координата Y світу.
- `z` — Висота Z; скорочена форма використовує 0.

`UO.Info(type: 0x0EED)` читає найближчий завантажений об’єкт заданого типу без прицілу. Для предмета в контейнері відстань визначається за його кореневим власником; за однакової відстані вибір визначає serial. Ця команда не завантажує невідомі серверні об’єкти. `UO.Info(serial)` як і раніше означає serial, а не type. Для координат передайте разом `x` та `y`; одинока координата повертає пояснення помилки й не вмикає приціл. У чаті форма `#info type 0x0EED` використовує такий самий пошук найближчого об’єкта.

## Команди чату

```text
#info
#UO.Info id 0x40001234
#info type 0x0EED
#info xy 1450 1690
#info type 0x0EED xy 1450 1690 0
```

## Самостійні приклади C#

Кожен блок — повний окремий .csx. Демонстраційні serial, type та координати замініть своїми. Параметри передаються у порядку сигнатури; іменовані параметри C# дозволяють явно вказати їх призначення.

### 1

```csharp
string report = UO.Info(0x40001234);
UO.Print(report);
```

### 2

```csharp
string InspectSelf() => UO.Info("self");
UO.Print(InspectSelf());
```

### 3

```csharp
foreach (int serial in new[] { 0x40001234, 0x40005678 })
{
    string report = UO.Info(serial);
    UO.Print(report);
}
```

### 4

```csharp
new CommandSample().Execute(UO);

sealed class CommandSample
{
    public void Execute(global::ClassicUO.CSharp.CSharpGameApi api)
    {
        string report = api.Info(0x40001234);
        api.Print(report);
    }
}
```

## Внутрішні виклики

```text
CSharpGameApi.Info
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.Info
```

```text
ClassicUOInjectionApiBridge -> BadNewbieInfoReport -> BadNewbieInfoGump
```
<!-- INFO-TYPE-LOOKUP -->

```csharp
ushort goldType = 0x0EED;
string report = UO.Info(type: goldType);
UO.Print(report);
```

```csharp
int playerX = UO.GetX();
int playerY = UO.GetY();
int playerZ = UO.GetZ();
string report = UO.Info(type: 0x0EED, x: playerX, y: playerY, z: playerZ);
UO.Print(report);
```
