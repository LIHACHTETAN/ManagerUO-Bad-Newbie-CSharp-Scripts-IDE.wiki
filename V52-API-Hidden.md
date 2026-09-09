# Hidden

> Рабочая версия V52.0.13. Релиз ещё не выпущен; эти изменения не следует приписывать прежней сборке V51.0.1.

[Все проверенные карточки V52](V52-Runtime-API)

ClassicUO 52.0.13 • Runtime API • `Hidden.md`

## Точный синтаксис / Registered signatures

```text
Hidden() -> Integer
Hidden(value:Any) -> Integer
Hidden -> Integer (runtime value)
```

Порядок аргументов соответствует строкам выше. `Unit` означает отсутствие возвращаемого значения. `Any` — значение BASIC с преобразованием при вызове. Имена нечувствительны к регистру.

## `UO.Hidden`

ClassicUO 52.0.13 • Runtime API

<!-- yoko-manual: 1 -->

Проверяет серверный флаг скрытности загруженного персонажа.

### Точный синтаксис

```text
UO.Hidden() -> Integer
UO.Hidden(idText:String) -> Integer
```

Выберите одну из зарегистрированных форм. Параметры передаются позиционно. Any означает значение BASIC с преобразованием внутри команды; Unit — отсутствие возвращаемого значения.

### Параметры

- `idText` — Необязательная строка с serial/алиасом персонажа. Без аргумента self. Для числового serial можно использовать строку GetSerial.

### Возвращает

Integer 1 — персонаж имеет флаг IsHidden; 0 — флаг не установлен, объект не является персонажем либо отсутствует. Это не проверка локального скрытия через UO.Hide и не проверка того, видит ли вас другой игрок.

### Поведение

- Читаются последние данные, уже известные клиенту; запрос обновления серверу не отправляется.
- Неизвестный объект и ещё не полученное свойство могут иметь нулевое/пустое значение. Проверяйте Exists и условия конкретного действия.

### Примеры

#### Пример 1. Проверить собственную скрытность

```vb
SUB Main()
    IF UO.Hidden() THEN
        UO.Print('Server hidden flag is set')
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Параметров нет; проверяется текущий персонаж.
- Условие истинно для числового 1.

#### Пример 2. Проверить скрытность выбранного персонажа

```vb
SUB Main()
    VAR target = UO.GetSerial('lasttarget')
    IF UO.Exists(target) THEN
        VAR hidden = UO.Hidden(target)
        UO.Print('Hidden flag: ' + STR(hidden))
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- idText=target — hex-строка serial.
- Exists отделяет отсутствующую цель от персонажа с IsHidden=false.

#### Пример 3. Наблюдать обновление флага с ограничением ожидания

```vb
SUB Main()
    VAR attempts = 0
    WHILE UO.Hidden() = 0 AND attempts < 10
        WAIT(100)
        attempts = attempts + 1
    WEND
    IF UO.Hidden() THEN
        UO.Print('Hidden flag received')
    ELSE
        UO.Print('Still not hidden')
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- WAIT=100 мс, максимум 10 попыток: цикл ограничен примерно одной секундой плюс выполнение команд.
- Скрипт только наблюдает флаг. Чтобы запросить навык, отдельно вызывают UseSkill("Hiding"); Hide() этот навык не выполняет.

---

## Варианты использования

Это отдельные сценарии. Подставьте свои serial, пути и координаты; серверные действия зависят от текущего состояния игры.

### Прямой вызов

```vb
VAR result = Hidden()
UO.Print(CStr(result))
```

### Расширенная перегрузка: 1 аргументов

```vb
VAR arg1 = 1 # value
VAR result = Hidden(arg1)
UO.Print(CStr(result))
```

### Условие по полученному числу

```vb
VAR result = Hidden()
# Пример порога; выберите подходящий смыслу команды.
IF result > 0 THEN
    UO.Print(CStr(result))
END IF
```

### Результат через собственную функцию

```vb
FUNCTION ReadResult()
    VAR result = Hidden()
    RETURN result
END FUNCTION
VAR answer = ReadResult()
UO.Print(CStr(answer))
```

## Реализация для проверки поведения

- `InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass42_1.<RegisterCharacterGetterAliases>b__41`
- `InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass42_1.<RegisterCharacterGetterAliases>b__42`
