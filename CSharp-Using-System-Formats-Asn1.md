[Українська](CSharp-Using-System-Formats-Asn1) · [Русский](RU-CSharp-Using-System-Formats-Asn1) · [English](EN-CSharp-Using-System-Formats-Asn1) · [Deutsch](DE-CSharp-Using-System-Formats-Asn1) · [Français](FR-CSharp-Using-System-Formats-Asn1) · [Italiano](IT-CSharp-Using-System-Formats-Asn1) · [Español](ES-CSharp-Using-System-Formats-Asn1) · [繁體中文](ZH-TW-CSharp-Using-System-Formats-Asn1) · [日本語](JA-CSharp-Using-System-Formats-Asn1) · [한국어](KO-CSharp-Using-System-Formats-Asn1)

# `using System.Formats.Asn1;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Двійкове читання й запис ASN.1 у форматах BER, CER і DER.

Основний тип `AsnReader`.

## Коли використовувати

Читання поля DER цілого типу з локального тестового буфера або сертифіката.

## Підключення в рушії

- Явна директива `using System.Formats.Asn1;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Formats.Asn1.dll`

## Мінімальний приклад · .cs

```csharp
using System.Formats.Asn1;

System.Console.WriteLine(typeof(AsnReader).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using System.Formats.Asn1;

var reader = new AsnReader(new byte[] { 0x02, 0x01, 0x2A }, AsnEncodingRules.DER);
Console.WriteLine(reader.ReadInteger());
```

## Дивіться також

- [Microsoft Learn · System.Formats.Asn1](https://learn.microsoft.com/dotnet/api/system.formats.asn1?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.formats.asn1?view=net-10.0`
