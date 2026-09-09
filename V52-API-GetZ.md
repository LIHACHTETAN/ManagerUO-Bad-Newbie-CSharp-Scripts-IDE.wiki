# GetZ

> Рабочая версия V52.0.13. Релиз ещё не выпущен; эти изменения не следует приписывать прежней сборке V51.0.1.

[Все проверенные карточки V52](V52-Runtime-API)

ClassicUO 52.0.13 • Runtime API • `GetZ.md`

## Точный синтаксис / Registered signatures

```text
GetZ() -> Integer
GetZ(ObjID:Any) -> Any
GetZ(id:Integer) -> Integer
GetZ(id:String) -> Integer
GetZ -> Integer (runtime value)
```

Порядок аргументов соответствует строкам выше. `Unit` означает отсутствие возвращаемого значения. `Any` — значение BASIC с преобразованием при вызове. Имена нечувствительны к регистру.

## `UO.GetZ`

ClassicUO 52.0.13 • Runtime API

<!-- yoko-manual: 1 -->

Читает поле Z загруженного объекта или текущего персонажа.

### Точный синтаксис

```text
UO.GetZ() -> Integer
UO.GetZ(ObjID:Any) -> Any
UO.GetZ(id:Integer) -> Integer
UO.GetZ(id:String) -> Integer
```

Выберите одну из зарегистрированных форм. Параметры передаются позиционно. Any означает значение BASIC с преобразованием внутри команды; Unit — отсутствие возвращаемого значения.

### Параметры

- `id / ObjID` — Serial/ID объекта, а не graphic/type. Число, hex-строка, стандартное имя self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse или имя AddObject. Алиас должен быть установлен; существование проверяется Exists. В зарегистрированной форме без аргументов используется self.

### Возвращает

Integer — высота Z. Для неизвестного объекта возвращается 0. Ноль также является допустимой координатой. Высота может быть отрицательной; это не слой экипировки и не индекс статики.

### Поведение

- Читаются последние данные, уже известные клиенту; запрос обновления серверу не отправляется.
- Неизвестный объект и ещё не полученное свойство могут иметь нулевое/пустое значение. Проверяйте Exists и условия конкретного действия.
- Для персонажа или предмета на земле это координата мира. У предмета внутри контейнера X/Y задают положение внутри гампа; команда не переводит их в мировые координаты владельца.
- Читается текущая координата объекта. Ожидающие подтверждения шаги не превращаются этой командой в расчёт маршрута.

### Примеры

#### Пример 1. Прочитать свою координату

```vb
SUB Main()
    VAR position = UO.GetZ()
    UO.Print('Z: ' + STR(position))
END SUB
```

**Разбор параметров и выполнения:**

- Форма без аргумента выбирает self, текущего персонажа.
- position содержит высота Z, а не serial.

#### Пример 2. Сравнить с выбранным персонажем

```vb
SUB Main()
    VAR other = UO.GetSerial('lasttarget')
    IF UO.Exists(other) THEN
        VAR delta = UO.GetZ(other) - UO.GetZ()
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
    VAR before = UO.GetZ('self')
    WAIT(500)
    VAR after = UO.GetZ('self')
    IF before <> after THEN
        UO.Print('Coordinate changed')
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- id="self" — явная форма выбора персонажа. WAIT=500 миллисекунд.
- Сравнение показывает изменение только оси Z. Изменение другой оси или поворот здесь не учитываются.

---

## Варианты использования

Это отдельные сценарии. Подставьте свои serial, пути и координаты; серверные действия зависят от текущего состояния игры.

### Прямой вызов

```vb
VAR result = GetZ()
UO.Print(CStr(result))
```

### Расширенная перегрузка: 1 аргументов

```vb
VAR arg1 = 'self' # id
VAR result = GetZ(arg1)
UO.Print(CStr(result))
```

### Условие по полученному числу

```vb
VAR result = GetZ()
# Пример порога; выберите подходящий смыслу команды.
IF result > 0 THEN
    UO.Print(CStr(result))
END IF
```

### Результат через собственную функцию

```vb
FUNCTION ReadResult()
    VAR result = GetZ()
    RETURN result
END FUNCTION
VAR answer = ReadResult()
UO.Print(CStr(answer))
```

## Реализация для проверки поведения

- `InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass42_0.<RegisterCharacterGetterAliases>b__29`
- `InjectionScript.Runtime.NativeSubrutineDefinition.Call`
