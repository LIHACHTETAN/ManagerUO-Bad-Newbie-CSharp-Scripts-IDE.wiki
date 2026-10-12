[Українська](CSharp-Compile-and-Decompile) · [Русский](RU-CSharp-Compile-and-Decompile) · [English](EN-CSharp-Compile-and-Decompile) · [Deutsch](DE-CSharp-Compile-and-Decompile) · [Français](FR-CSharp-Compile-and-Decompile) · [Italiano](IT-CSharp-Compile-and-Decompile) · [Español](ES-CSharp-Compile-and-Decompile) · [繁體中文](ZH-TW-CSharp-Compile-and-Decompile) · [日本語](JA-CSharp-Compile-and-Decompile) · [한국어](KO-CSharp-Compile-and-Decompile)

# Компиляция и декомпиляция C#

[Home](RU-Home) · [C# IDE](RU-CSharp-IDE) · [Компиляция и декомпиляция C#](RU-CSharp-Compile-and-Decompile) · [Защищённые C# скрипты и пароль](RU-CSharp-Protected-Scripts)

Откройте `.csx`, `.cs` или SDK-проект `.csproj`, сохраните изменения и выберите компиляцию. Укажите выходной `.dll`. Ошибки показывают файл, строку и столбец; нажмите на диагностику для перехода к коду. Компиляция не запускает игровые команды.

Рядом создаётся `.dll.csharp.json` с данными запуска и зависимостями. Переносите оба файла вместе. Исполняемую сборку можно выбрать в AutoLoad и запустить обычной командой. Библиотека без точки входа подключается к другому скрипту или проекту.

Декомпиляция читает управляемую `.NET` сборку `.dll` или `.exe` и открывает C# код для просмотра и сохранения. Для нативного EXE выберите соответствующий `.dll`. Комментарии, исходное форматирование и некоторые имена восстанавливаются лишь приблизительно.
