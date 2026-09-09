# GetY

> Рабочая версия V52.0.13. Релиз ещё не выпущен; эти изменения не следует приписывать прежней сборке V51.0.1.

[Все проверенные карточки V52](V52-Runtime-API)

ClassicUO 52.0.13 • Runtime API • `GetY.md`

## Точный синтаксис / Registered signatures

```text
GetY() -> Integer
GetY(ObjID:Any) -> Any
GetY(id:Integer) -> Integer
GetY(id:String) -> Integer
GetY -> Integer (runtime value)
```

Порядок аргументов соответствует строкам выше. `Unit` означает отсутствие возвращаемого значения. `Any` — значение BASIC с преобразованием при вызове. Имена нечувствительны к регистру.

## `UO.GetY`

ClassicUO 52.0.13 • Runtime API

<!-- yoko-manual: 1 -->

Читает поле Y загруженного объекта или текущего персонажа.

### Точный синтаксис

```text
UO.GetY() -> Integer
UO.GetY(ObjID:Any) -> Any
UO.GetY(id:Integer) -> Integer
UO.GetY(id:String) -> Integer
```

Выберите одну из зарегистрированных форм. Параметры передаются позиционно. Any означает значение BASIC с преобразованием внутри команды; Unit — отсутствие возвращаемого значения.

### Параметры

- `id / ObjID` — Serial/ID объекта, а не graphic/type. Число, hex-строка, стандартное имя self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse или имя AddObject. Алиас должен быть установлен; существование проверяется Exists. В зарегистрированной форме без аргументов используется self.

### Возвращает

Integer — координата Y. Для неизвестного объекта возвращается 0. Ноль также является допустимой координатой. Измеряется в клетках для объектов мира; это не экранные пиксели.

### Поведение

- Читаются последние данные, уже известные клиенту; запрос обновления серверу не отправляется.
- Неизвестный объект и ещё не полученное свойство могут иметь нулевое/пустое значение. Проверяйте Exists и условия конкретного действия.
- Для персонажа или предмета на земле это координата мира. У предмета внутри контейнера X/Y задают положение внутри гампа; команда не переводит их в мировые координаты владельца.
- Читается текущая координата объекта. Ожидающие подтверждения шаги не превращаются этой командой в расчёт маршрута.

### Примеры

#### Пример 1. Прочитать свою координату

```vb
SUB Main()
    VAR position = UO.GetY()
    UO.Print('Y: ' + STR(position))
END SUB
```

**Разбор параметров и выполнения:**

- Форма без аргумента выбирает self, текущего персонажа.
- position содержит координата Y, а не serial.

#### Пример 2. Сравнить с выбранным персонажем

```vb
SUB Main()
    VAR other = UO.GetSerial('lasttarget')
    IF UO.Exists(other) THEN
        VAR delta = UO.GetY(other) - UO.GetY()
        UO.Print('Difference: ' + STR(delta))
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- lasttarget должен указывать на загруженного персонажа или предмет на земле.
- delta — разность по одной оси. Она не является длиной маршрута; значение может быть отрицательным.

#### Пример 3. Запомнить точку и сравнить позднее

```vb
SUB Main()
    VAR before = UO.GetY('self')
    WAIT(500)
    VAR after = UO.GetY('self')
    IF before <> after THEN
        UO.Print('Coordinate changed')
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- id="self" — явная форма выбора персонажа. WAIT=500 миллисекунд.
- Сравнение показывает изменение только оси Y. Изменение другой оси или поворот здесь не учитываются.

---

## Варианты использования

Это отдельные сценарии. Подставьте свои serial, пути и координаты; серверные действия зависят от текущего состояния игры.

### Прямой вызов

```vb
VAR result = GetY()
UO.Print(CStr(result))
```

### Расширенная перегрузка: 1 аргументов

```vb
VAR arg1 = 'self' # id
VAR result = GetY(arg1)
UO.Print(CStr(result))
```

### Условие по полученному числу

```vb
VAR result = GetY()
# Пример порога; выберите подходящий смыслу команды.
IF result > 0 THEN
    UO.Print(CStr(result))
END IF
```

### Результат через собственную функцию

```vb
FUNCTION ReadResult()
    VAR result = GetY()
    RETURN result
END FUNCTION
VAR answer = ReadResult()
UO.Print(CStr(answer))
```

## Реализация для проверки поведения

- `InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass42_0.<RegisterCharacterGetterAliases>b__28`
- `InjectionScript.Runtime.NativeSubrutineDefinition.Call`
