# ClassicUO — Bad Newbie & Yoko Injection Edition

<!-- LOCALIZED-NAVIGATION:START -->
**Навигация:**
- [Руководство](Manual-RU)
- [Установка](Installation)
- [Bad Newbie](Bad-Newbie-Features)
- [Yoko Runtime и IDE](Yoko-Injection-Runtime)
- [AutoLoad и макросы](AutoLoad-and-Macros)
- [API Manual](API-Manual-and-Inspector)
- [Сборка и тестирование](Build-from-Source)
- [Устранение неполадок](Troubleshooting)
- [Языки](Languages)

**Age of Power:**
- [Обзор](Age-of-Power)
- [Команды сервера](Age-of-Power-Console-Commands)
- [Квесты](Age-of-Power-Quests)
- [Крафт](Age-of-Power-Crafting)
- [Ресурсы](Age-of-Power-Resources)
- [Каталог предметов](Item-Guide-Age-of-Power)
<!-- LOCALIZED-NAVIGATION:END -->

![ClassicUO Age of Power — Киев, воин и украинская символика](images/wiki-hero-kyiv-warrior.png)

Добро пожаловать в Wiki неофициальной расширенной сборки **ClassicUO — Bad Newbie & Yoko Injection Edition** для Windows x64.

## Язык Wiki

[EU — English](Manual-EU) · **RU — Русский** · [UA — Українська](Manual-UA) · [FR — Français](Manual-FR) · [DE — Deutsch](Manual-DE) · [IT — Italiano](Manual-IT) · [ES — Español](Manual-ES) · [ZH — 繁體中文](Manual-ZH) · [JA — 日本語](Manual-JA) · [KO — 한국어](Manual-KO)

Сборка объединяет клиент ClassicUO, настройки **Bad Newbie**, встроенный **Yoko Injection Runtime**, отдельное окно **Yoko IDE** на Eclipse Theia и автоматически сформированный **API Manual**. В архив также входит редакция без Yoko Injection.

> Проект не является официальным продуктом Electronic Arts, Broadsword, Ultima Online или команды ClassicUO. Игровые файлы Ultima Online в комплект не входят.

## Что входит в сборку

| Компонент | Назначение |
| --- | --- |
| Full Client | Готовый клиент с Bad Newbie, Yoko Runtime, IDE и API Manual |
| Full Project | Исходный код полной редакции |
| Bad Newbie Only Client | Клиент без Yoko Injection и встроенной IDE |
| Bad Newbie Only Project | Исходники редакции без Yoko |
| Open Font Pack | Необязательный набор шрифтов с открытыми лицензиями |
| Verification | Отчёты автоматической проверки и контрольные суммы |

## Основные возможности

- независимая настройка семейства, размера и цвета практически всех групп текста;
- сохранение исходного игрового hue при смене шрифта;
- карточки при наведении на персонажей, предметы, экипировку, контейнеры и тайлы;
- настраиваемые индикаторы каста для своего персонажа, игроков и NPC/монстров;
- улучшенный Info Bar и отображение доступных серверных характеристик предметов;
- обход препятствий с дополнительным поиском пути до пяти клеток;
- десять языков интерфейса;
- Yoko BASIC Runtime с `SUB Main()` как точкой входа;
- параллельный запуск, пауза, остановка и отладка скриптов;
- выбор AutoLoad-файла отдельно для каждого персонажа;
- макросы **Yoko Auto Load** и **Yoko Example**;
- API Manual, построенный только по реально зарегистрированному Runtime API.

## С чего начать

1. Выберите подходящую [редакцию](Editions-and-Package-Layout).
2. Выполните [установку](Installation).
3. Ознакомьтесь с [Bad Newbie](Bad-Newbie-Features) или [быстрым стартом Yoko](Scripting-Quick-Start).
4. Перед автоматизацией проверьте [правила игрового сервера](Security-and-Server-Rules).

## Полный справочник клиента

| Раздел | Содержание |
| --- | --- |
| [О проекте](About-the-Project) | Назначение сборки, компоненты и границы редакций. |
| [Установка](Installation) | Распаковка, первый запуск, игровые данные и обновление. |
| [Редакции и состав](Editions-and-Package-Layout) | Full и Bad Newbie Only, клиенты, проекты и дополнительные файлы. |
| [Bad Newbie](Bad-Newbie-Features) | Все группы настроек расширенного клиента. |
| [Шрифты и цвета](Typography-and-Fonts) | Папка Fonts, загрузка TTF/OTF, размеры, hue и исходный игровой цвет. |
| [Hover Cards и Info Bar](Hover-Cards-and-Info-Bar) | Названия, ID, свойства предметов, Weapon Damage, рамки и разделители. |
| [Индикаторы каста и движение](Cast-Indicators-and-Movement) | Свой персонаж, другие игроки, NPC/монстры, положение надписи и обход препятствий. |
| [Локализация](Localization) | Доступные языки и правила переключения интерфейса. |
| [Настройки и профили](Settings-and-Profiles) | Глобальные и персонажные параметры, Apply, FPS и сохранение. |
| [FAQ](FAQ) | Короткие ответы по клиенту, данным сервера и автоматизации. |

### Age of Power

- [Обзор Age of Power](Age-of-Power)
- [Консольные команды сервера](Age-of-Power-Console-Commands)
- [Квесты](Age-of-Power-Quests)
- [Крафт](Age-of-Power-Crafting)
- [Ресурсы](Age-of-Power-Resources)

### Yoko Injection и разработка

- [Yoko Injection Runtime](Yoko-Injection-Runtime)
- [Yoko IDE](Yoko-IDE)
- [Быстрый старт Yoko BASIC](Scripting-Quick-Start)
- [AutoLoad и макросы](AutoLoad-and-Macros)
- [API Manual и Inspector](API-Manual-and-Inspector)
- [Полный Runtime API](Runtime-API-Manual)
- [API по алфавиту](Runtime-API-Alphabetical-Index)
- [Архитектура проекта](Project-Architecture)
- [Сборка из исходников](Build-from-Source)
- [Тестирование выпуска](Testing-and-Verification)
- [Устранение неполадок](Troubleshooting)
- [Безопасность и правила сервера](Security-and-Server-Rules)

## Выпуск

Состав и основные изменения описаны на странице [Release Notes](Release-Notes).

<!-- LOCALIZED-NAVIGATION:START -->
**Навигация:**
- [Руководство](Manual-RU)
- [Установка](Installation)
- [Bad Newbie](Bad-Newbie-Features)
- [Yoko Runtime и IDE](Yoko-Injection-Runtime)
- [AutoLoad и макросы](AutoLoad-and-Macros)
- [API Manual](API-Manual-and-Inspector)
- [Сборка и тестирование](Build-from-Source)
- [Устранение неполадок](Troubleshooting)
- [Языки](Languages)

**Age of Power:**
- [Обзор](Age-of-Power)
- [Команды сервера](Age-of-Power-Console-Commands)
- [Квесты](Age-of-Power-Quests)
- [Крафт](Age-of-Power-Crafting)
- [Ресурсы](Age-of-Power-Resources)
- [Каталог предметов](Item-Guide-Age-of-Power)
<!-- LOCALIZED-NAVIGATION:END -->
