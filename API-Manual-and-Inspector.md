# API Manual и Inspector

<!-- LOCALIZED-NAVIGATION:START -->
**Навигация:**
- [Руководство](Manual-RU)
- [Установка](Installation)
- [Bad Newbie](Bad-Newbie-Features)
- [Yoko Runtime и IDE](Yoko-Injection-Runtime)
- [AutoLoad и макросы](AutoLoad-and-Macros)
- [API Manual](API-Manual-and-Inspector)
- [Полный Runtime API](Runtime-API-Manual)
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

![Runtime API Manual](images/api-manual-ukrainian.png)

Открыть данные, сформированные из текущей регистрации Runtime: [полный Runtime API](Runtime-API-Manual) · [алфавитный указатель](Runtime-API-Alphabetical-Index) · [отчёт аудита](Runtime-API-Audit).

## Единственный источник истины

Manual строится по правилу:

```text
Runtime registration → API Manual
```

Старые справочные записи не считаются доказательством существования команды. Если элемент не зарегистрирован в текущем Runtime, он не должен присутствовать в Manual.

## Что содержит запись API

- точное имя и тип элемента;
- реальную сигнатуру и все зарегистрированные overload;
- обязательные и необязательные параметры;
- значения по умолчанию, если они есть;
- возвращаемое значение или эффект;
- допустимые значения параметров;
- источник данных;
- маршрут вызова до ClassicUO;
- связанные свойства и элементы;
- примеры в синтаксисе Yoko Script.

## Что не входит в Runtime API

Пользовательские `SUB` и `FUNCTION` из AutoLoad или `Autoload\Scripts` не являются Runtime API. Они видны в Outline, переходах и статическом анализе выбранного файла.

## Режимы карточки команды

При выборе команды сначала показывается компактная карточка: точное имя, тип, краткая сигнатура и возвращаемое значение (или эффект).

Кнопка **Расширенная информация** раскрывает полную карточку: все перегрузки, параметры и их обязательность, значения по умолчанию, допустимые значения, ограничения, зависимости, маршрут Runtime, связанные элементы и рабочий пример Yoko Script. Синтаксис и return остаются видимыми и в кратком, и в расширенном режиме.

## API Inspector

Inspector отвечает на вопрос «что означает выбранная команда». Он показывает сигнатуру, параметры, возврат/эффект, пример и технический маршрут. Для выполняемого скрипта фактические locals, globals, watches и frames находятся в панелях отладчика.

Возврат конкретного вызова можно увидеть, если:

1. сохранить результат в переменную;
2. остановиться breakpoint после вызова;
3. посмотреть Variables или Watch;
4. либо вывести результат через `UO.Print`.

## Языки Manual

Manual и общие пояснения поддерживают языки сборки: `EU`, `RU`, `UA`, `FR`, `DE`, `IT`, `ES`, `ZH`, `JA`, `KO`. Названия команд, идентификаторы и синтаксис не переводятся.

## Аудит API

Для финального выпуска автоматическая сверка должна давать:

```text
Missing from Manual: 0
Not registered in Runtime: 0
Invalid signatures: 0
Duplicate entries: 0
Invalid Yoko Script examples: 0
```

Если Manual открывается пустым, см. [устранение неполадок](Troubleshooting#api-manual-пустой).

<!-- LOCALIZED-NAVIGATION:START -->
**Навигация:**
- [Руководство](Manual-RU)
- [Установка](Installation)
- [Bad Newbie](Bad-Newbie-Features)
- [Yoko Runtime и IDE](Yoko-Injection-Runtime)
- [AutoLoad и макросы](AutoLoad-and-Macros)
- [API Manual](API-Manual-and-Inspector)
- [Полный Runtime API](Runtime-API-Manual)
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
