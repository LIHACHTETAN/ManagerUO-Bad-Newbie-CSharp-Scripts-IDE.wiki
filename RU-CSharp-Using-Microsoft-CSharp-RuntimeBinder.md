[Українська](CSharp-Using-Microsoft-CSharp-RuntimeBinder) · [Русский](RU-CSharp-Using-Microsoft-CSharp-RuntimeBinder) · [English](EN-CSharp-Using-Microsoft-CSharp-RuntimeBinder) · [Deutsch](DE-CSharp-Using-Microsoft-CSharp-RuntimeBinder) · [Français](FR-CSharp-Using-Microsoft-CSharp-RuntimeBinder) · [Italiano](IT-CSharp-Using-Microsoft-CSharp-RuntimeBinder) · [Español](ES-CSharp-Using-Microsoft-CSharp-RuntimeBinder) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-CSharp-RuntimeBinder) · [日本語](JA-CSharp-Using-Microsoft-CSharp-RuntimeBinder) · [한국어](KO-CSharp-Using-Microsoft-CSharp-RuntimeBinder)

# `using Microsoft.CSharp.RuntimeBinder;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Связующее звено C# разрешает операции dynamic и сообщает об ошибках связывания.

Основной тип `RuntimeBinderException`.

## Когда использовать

Обработка обращения к отсутствующему члену у объекта с динамической структурой.

## Подключение в движке

- Явная директива `using Microsoft.CSharp.RuntimeBinder;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `Microsoft.CSharp.dll`

## Короткий пример · .cs

```csharp
using Microsoft.CSharp.RuntimeBinder;

System.Console.WriteLine(typeof(RuntimeBinderException).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using Microsoft.CSharp.RuntimeBinder;

dynamic value = "ore";
try { Console.WriteLine(value.MissingName); }
catch (RuntimeBinderException) { Console.WriteLine("Member unavailable"); }
```

## См. также

- [Microsoft Learn · Microsoft.CSharp.RuntimeBinder](https://learn.microsoft.com/dotnet/api/microsoft.csharp.runtimebinder?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.csharp.runtimebinder?view=net-10.0`
