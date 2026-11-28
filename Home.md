[Українська](Home) · [English](EN-Home) · [Русский](RU-Home) · [Deutsch](DE-Home) · [Français](FR-Home) · [Italiano](IT-Home) · [Español](ES-Home) · [繁體中文](ZH-TW-Home) · [日本語](JA-Home) · [한국어](KO-Home)

# ClassicUO — BadNewbie & C# Scripts IDE

[V65.0.3 Rev9](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/releases/tag/v65.0.3-rev9) · Повна довідка API доступна в папці API Manual архівів Manager і Full Client.

[Ігрова сесія та повторне підключення](Sessions-and-Reconnect) · [Номери помилок і способи усунення](Errors)


## Manager UO

Manager UO керує ігровими профілями та сеансами. У профілі задаються сервер, персонаж і шлях до Full Client. У Manager можна підключати профілі, переглядати мапу й журнал, запускати та зупиняти скрипти й відкривати ігрове вікно вибраного профілю.

[Профілі та налаштування](Settings-and-Profiles) · [Робочі панелі, мапа й журнал](Manager-Workspace-and-Journals) · [AutoLoad і макроси](AutoLoad-and-Macros)

## Full Client

Full Client — графічний клієнт Ultima Online на базі ClassicUO з BadNewbie. У ньому є ігрові вікна, мапа, Options, гарячі клавіші й автоматизація. Якщо Full Client відкрито з Manager, закриття графічного вікна зберігає сеанс і запущені скрипти. Full Client також працює окремо.

[BadNewbie та ігровий інтерфейс](Bad-Newbie-Features) · [Установлення й запуск](Installation)

## C# Scripts IDE

У C# Scripts IDE можна створювати, редагувати, перевіряти й запускати C#-скрипти. IDE доступна з Manager та Full Client. AutoLoad налаштовується для вибраного профілю.

[Робота в C# Scripts IDE](CSharp-IDE)

## З чого почати

1. [Встановіть і запустіть потрібну програму](Installation).
2. [Створіть перший скрипт C#](CSharp-Quick-Start).
3. [Навчіться створювати, відкривати та запускати файли в IDE](CSharp-IDE).

## Написання скриптів

- [Посібник C#](CSharp-Language-Manual) — типи, умови, цикли, функції, класи та інші можливості мови з прикладами.
- [Структура програми](CSharp-Structure) — чим відрізняються `.csx`, `.cs` і `.csproj` та де починається виконання.
- [Повний довідник C#](CSharp-Complete-Reference) — ключові слова, оператори й директиви.
- [Команди UO за групами](UO-API-by-Topic) — персонаж, предмети, сумка, журнал, вибір цілі, бій та інші ігрові дії.
- [Команди UO за абеткою](Runtime-API-Alphabetical-Index) — швидкий пошук команди за назвою.
- [Практичні приклади](Examples-and-Recipes) — готові скрипти та пояснення.
- [Автозапуск і макроси](AutoLoad-and-Macros) — запуск збережених скриптів для профілю.

## Клієнт і гра

- [Можливості BadNewbie](Bad-Newbie-Features)
- [Профілі та налаштування](Settings-and-Profiles)
- [Ігрові каталоги](Reference-Catalogs)

## Мова довідника

За замовчуванням Wiki відкривається українською. Виберіть мову вгорі сторінки; переходи всередині її розділів ведуть на сторінки цією мовою. Назви C# і команд UO та код прикладів не перекладаються.

[Усі доступні мови](Languages)

- [EnhancedMap: сервер, учасники та спільна карта](Settings-Enhanced-Map)

## Age of Power

- [Довідник шарду Age of Power](Age-of-Power)


[Info / Hide / Mount / Global](Information-and-Shared-Globals)

[Режими команд та офлайн IDE](Command-Modes-and-Offline-IDE)
<!-- EXECUTION-OWNERSHIP -->

## Стан виконання та ігрові налаштування

Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області.

Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

Галочка C# IDE у GUI керує редактором, а не виконанням рушія. Явний дозвіл модуля сесії в Manager є окремим керуванням.

[Стан виконання та ігрові налаштування](Script-Gameplay-Settings)

[Manager: вікна, журнали та карта](Manager-Workspace-and-Journals)

[Помилки Manager, клієнта та скриптів](Errors)
Робота із сеансом Manager
