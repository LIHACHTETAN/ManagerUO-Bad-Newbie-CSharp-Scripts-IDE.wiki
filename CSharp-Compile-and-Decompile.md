[Українська](CSharp-Compile-and-Decompile) · [Русский](RU-CSharp-Compile-and-Decompile) · [English](EN-CSharp-Compile-and-Decompile) · [Deutsch](DE-CSharp-Compile-and-Decompile) · [Français](FR-CSharp-Compile-and-Decompile) · [Italiano](IT-CSharp-Compile-and-Decompile) · [Español](ES-CSharp-Compile-and-Decompile) · [繁體中文](ZH-TW-CSharp-Compile-and-Decompile) · [日本語](JA-CSharp-Compile-and-Decompile) · [한국어](KO-CSharp-Compile-and-Decompile)

# Компіляція та декомпіляція C#

[Home](Home) · [C# IDE](CSharp-IDE) · [Компіляція та декомпіляція C#](CSharp-Compile-and-Decompile) · [Захищені C# скрипти та пароль](CSharp-Protected-Scripts)

Відкрийте `.csx`, `.cs` або SDK-проєкт `.csproj`, збережіть зміни та натисніть команду компіляції. Виберіть вихідну `.dll`. Компіляція показує помилки з файлом, рядком і стовпцем; натискання на діагностику відкриває потрібне місце. Компіляція не запускає ігрові команди скрипту.

Поряд зі збіркою створюється файл `.dll.csharp.json` з даними запуску та залежностями. Переносьте обидва файли разом. Для виконуваного скрипту виберіть збірку в AutoLoad та запустіть її звичайною командою запуску. Бібліотека без точки входу підключається до іншого скрипту або проєкту.

Команда декомпіляції читає керовану `.NET` збірку `.dll` або `.exe` та відкриває C# код для перегляду і збереження. Для нативного EXE без керованої збірки потрібен відповідний `.dll`. Коментарі, оригінальне форматування та деякі імена після компіляції відновлюються лише приблизно.
