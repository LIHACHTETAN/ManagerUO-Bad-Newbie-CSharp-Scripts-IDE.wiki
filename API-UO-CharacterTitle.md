# UO.CharacterTitle

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Читает титул персонажа.

## Точный синтаксис

```text
UO.CharacterTitle() -> String
```

## Параметры

Параметров нет.

## Возвращает

String — известное клиенту титул. Пустая строка означает пустое/неизвестное значение либо отсутствие объекта. Это не serial и не путь профиля. Игровое имя/титул не переводится по языку IDE.

## Поведение

- Читаются уже полученные локальные данные. Запрос не открывает status и не заставляет сервер прислать обновление. После смерти, перехода карты или удаления объекта значения могут измениться между двумя вызовами.
- Это функции чтения: присваивание результата переменной сохраняет снимок. Оно не изменяет характеристику персонажа. Имена нечувствительны к регистру; используйте именно показанную форму с нужным числом аргументов.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. RegisterCharacterGetterAliases

Читает титул персонажа. Читаются уже полученные локальные данные. Запрос не открывает status и не заставляет сервер прислать обновление. После смерти, перехода карты или удаления объекта значения могут измениться между двумя вызовами. Это функции чтения: присваивание результата переменной сохраняет снимок. Оно не изменяет характеристику персонажа. Имена нечувствительны к регистру; используйте именно показанную форму с нужным числом аргументов.

```csharp
void AddInteger(Func<int> getter, params string[] names)
            {
                foreach (string shortName in names)
                {
                    string name = "UO." + shortName;
                    if (!metadata.NativeSubrutineExists(name, 0))
                        metadata.Add(new NativeSubrutineDefinition(name, getter));
                    if (!metadata.IntrinsicVariableExists(name))
                        metadata.AddIntrinsicVariable(new NativeSubrutineDefinition(name, getter));
                }
            }

void AddText(Func<string> getter, params string[] names)
            {
                foreach (string shortName in names)
                {
                    string name = "UO." + shortName;
                    if (!metadata.NativeSubrutineExists(name, 0))
                        metadata.Add(new NativeSubrutineDefinition(name, getter));
                    if (!metadata.IntrinsicVariableExists(name))
                        metadata.AddIntrinsicVariable(new NativeSubrutineDefinition(name, getter));
                }
            }

AddText(() => bridge.CharacterTitle, "CharTitle", "CharacterTitle");
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `RegisterCharacterGetterAliases`.

#### 2. Invoke

Читает титул персонажа. String — известное клиенту титул. Пустая строка означает пустое/неизвестное значение либо отсутствие объекта. Это не serial и не путь профиля. Игровое имя/титул не переводится по языку IDE.

```csharp
public string CharacterTitle => Invoke(() => CurrentPlayer?.Title ?? string.Empty);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Invoke`.

Итог внешней команды: String — известное клиенту титул. Пустая строка означает пустое/неизвестное значение либо отсутствие объекта. Это не serial и не путь профиля. Игровое имя/титул не переводится по языку IDE.


## Примеры

### Показать текст после входа

```vb
# Показать текст после входа
#
# Читает титул персонажа.
#
# String — известное клиенту титул. Пустая строка означает пустое/неизвестное значение либо
# отсутствие объекта. Это не serial и не путь профиля. Игровое имя/титул не переводится по языку
# IDE.

SUB Main()
    # Параметров нет: читается self.
    # Пустая строка обрабатывается явно; это не текст "0".

    # Параметров нет: читается self.
    VAR text = UO.CharacterTitle()
    IF text <> '' THEN
        UO.Print(text)
    ELSE
        UO.Print('Text is unavailable')
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Параметров нет: читается self.
- Пустая строка обрабатывается явно; это не текст "0".

### Добавить текст в сообщение журнала

```vb
# Добавить текст в сообщение журнала
#
# Читает титул персонажа.
#
# String — известное клиенту титул. Пустая строка означает пустое/неизвестное значение либо
# отсутствие объекта. Это не serial и не путь профиля. Игровое имя/титул не переводится по языку
# IDE.

SUB Main()
    # Читается свой персонаж, значение сохраняется строкой.
    # Оператор + соединяет строки; STR для этого результата не нужен.

    # Читается свой персонаж, значение сохраняется строкой.
    VAR text = UO.CharacterTitle()
    UO.Print('Player титул: ' + text)
END SUB
```

**Разбор параметров и выполнения:**

- Читается свой персонаж, значение сохраняется строкой.
- Оператор + соединяет строки; STR для этого результата не нужен.

### Сравнить два снимка

```vb
# Сравнить два снимка
#
# Читает титул персонажа.
#
# String — известное клиенту титул. Пустая строка означает пустое/неизвестное значение либо
# отсутствие объекта. Это не serial и не путь профиля. Игровое имя/титул не переводится по языку
# IDE.

SUB Main()
    # Оба вызова относятся к self; WAIT задаёт паузу 1000 мс.
    # Различие может означать обновление данных либо выход из мира. Пример не меняет имя или титул.

    # Оба вызова относятся к self; WAIT задаёт паузу 1000 мс.
    VAR previous = UO.CharacterTitle()
    WAIT(1000)
    VAR current = UO.CharacterTitle()
    IF previous <> current THEN
        UO.Print('Updated text: ' + current)
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Оба вызова относятся к self; WAIT задаёт паузу 1000 мс.
- Различие может означать обновление данных либо выход из мира. Пример не меняет имя или титул.

---

[ru](API-UO-CharacterTitle) · [en](API-UO-CharacterTitle-en) · [uk](API-UO-CharacterTitle-uk) · [de](API-UO-CharacterTitle-de) · [fr](API-UO-CharacterTitle-fr) · [it](API-UO-CharacterTitle-it) · [es](API-UO-CharacterTitle-es) · [zh-tw](API-UO-CharacterTitle-zh-tw) · [ja](API-UO-CharacterTitle-ja) · [ko](API-UO-CharacterTitle-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
