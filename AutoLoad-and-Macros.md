# AutoLoad и макросы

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

![AutoLoad и макросы Yoko](images/autoload-macros-ukrainian.png)

## Структура каталога

```text
Autoload\
├─ autoload.sc
├─ MyCombat.inj
├─ Crafting.bas
└─ Scripts\
   ├─ Healer.sc
   └─ Hunter.sc
```

В корне `Autoload` должны находиться только AutoLoad-файлы и папка `Scripts`. Поддерживаются `.sc`, `.inj`, `.bas` и `.txt`; имя файла может быть любым.

## Выбор AutoLoad

1. Откройте **Options → Yoko Injection**.
2. Выберите файл в поле AutoLoad.
3. Нажмите **Apply**.

Выбор хранится в профиле отдельно для каждого персонажа. Значение профиля — `YokoAutoloadFile`; значение по умолчанию — `autoload.sc`.

При входе в игровую сцену Runtime загружает выбранный файл и запускает его `SUB Main()`. Другие AutoLoad-файлы автоматически не стартуют.

## Yoko Auto Load

В **Options → Macros → Classic** действие **Yoko Auto Load**:

- читает процедуры выбранного AutoLoad-файла;
- показывает их в списке;
- позволяет назначить процедуру на клавишу или кнопку;
- выполняет выбранную процедуру через общий Yoko Runtime.

Список меняется вместе с AutoLoad текущего персонажа.

## Yoko Example

**Yoko Example** хранит небольшой полноценный скрипт прямо в обычном профиле макросов. Редактор создаёт структуру:

```vb
SUB Main()
    UO.Print('Example macro')
END SUB
```

Как использовать:

1. добавьте действие **Yoko Example** в макрос;
2. откройте редактор примера;
3. напишите код внутри `SUB Main()` и `END SUB`;
4. назначьте клавишу;
5. сохраните профиль;
6. нажмите клавишу — Runtime выполнит этот отдельный скрипт.

Редактор использует читаемую тёмную тему со светлым текстом, видимым caret и выделением.

## Почему макрос не должен замораживать клиент

Запуск вынесен в управляемую очередь Runtime, а работа игрового потока ограничена короткими операциями. Сам скрипт также должен кооперативно уступать управление: в повторяющихся циклах используйте `UO.Wait(...)`.

## Сохранение файлов из IDE

- новый безымянный файл → `Autoload\Scripts`;
- ранее открытый файл → исходный путь;
- AutoLoad-файлы верхнего уровня не создаются IDE автоматически: их выбирает и организует пользователь.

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
