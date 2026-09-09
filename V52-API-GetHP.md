# GetHP

> Рабочая версия V52.0.13. Релиз ещё не выпущен; эти изменения не следует приписывать прежней сборке V51.0.1.

[Все проверенные карточки V52](V52-Runtime-API)

ClassicUO 52.0.13 • Runtime API • `GetHP.md`

## Точный синтаксис / Registered signatures

```text
GetHP() -> Integer
GetHP(ObjID:Any) -> Any
GetHP(id:Integer) -> Integer
GetHP(id:String) -> Integer
GetHP -> Integer (runtime value)
```

Порядок аргументов соответствует строкам выше. `Unit` означает отсутствие возвращаемого значения. `Any` — значение BASIC с преобразованием при вызове. Имена нечувствительны к регистру.

## `UO.GetHP`

ClassicUO 52.0.13 • Runtime API

<!-- yoko-manual: 1 -->

Читает текущие хиты из последнего состояния объекта в клиенте.

### Точный синтаксис

```text
UO.GetHP() -> Integer
UO.GetHP(ObjID:Any) -> Any
UO.GetHP(id:Integer) -> Integer
UO.GetHP(id:String) -> Integer
```

Выберите одну из зарегистрированных форм. Параметры передаются позиционно. Any означает значение BASIC с преобразованием внутри команды; Unit — отсутствие возвращаемого значения.

### Параметры

- `id / ObjID` — Serial/ID объекта, а не graphic/type. Число, hex-строка, стандартное имя self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse или имя AddObject. Алиас должен быть установлен; существование проверяется Exists. В зарегистрированной форме без аргументов используется self.

### Возвращает

Integer — текущие хиты. При отсутствии объекта возвращается 0. Для чужого персонажа сервер может передавать нормализованную шкалу вместо настоящего количества HP. Ноль не является самостоятельным доказательством смерти; используйте Dead для соответствующего флага.

### Поведение

- Читаются последние данные, уже известные клиенту; запрос обновления серверу не отправляется.
- Неизвестный объект и ещё не полученное свойство могут иметь нулевое/пустое значение. Проверяйте Exists и условия конкретного действия.

### Примеры

#### Пример 1. Прочитать показатель своего персонажа

```vb
SUB Main()
    VAR hits = UO.GetHP()
    UO.Print(STR(hits))
END SUB
```

**Разбор параметров и выполнения:**

- Без аргумента выбирается self.
- hits содержит текущие хиты, не процент.

#### Пример 2. Посчитать процент только при известном максимуме

```vb
SUB Main()
    VAR hp = UO.GetHP('self')
    VAR maximum = UO.GetMaxHP('self')
    IF maximum > 0 THEN
        VAR percent = 100 * hp / maximum
        UO.Print(STR(percent))
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Обе команды получают один и тот же serial через self.
- Проверка maximum>0 предотвращает деление на ноль. Данные могут обновиться между двумя чтениями.

#### Пример 3. Прочитать шкалу выбранного моба

```vb
SUB Main()
    VAR target = UO.GetSerial('lasttarget')
    IF UO.Exists(target) THEN
        VAR value = UO.GetHP(target)
        UO.Print('Known hits: ' + STR(value))
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- target должен указывать на загруженного персонажа.
- Значение берётся из последнего серверного обновления, запрос статусного окна автоматически не отправляется.

---

## Варианты использования

Это отдельные сценарии. Подставьте свои serial, пути и координаты; серверные действия зависят от текущего состояния игры.

### Прямой вызов

```vb
VAR result = GetHP()
UO.Print(CStr(result))
```

### Расширенная перегрузка: 1 аргументов

```vb
VAR arg1 = self # id
VAR result = GetHP(arg1)
UO.Print(CStr(result))
```

### Условие по полученному числу

```vb
VAR result = GetHP()
# Пример порога; выберите подходящий смыслу команды.
IF result > 0 THEN
    UO.Print(CStr(result))
END IF
```

### Результат через собственную функцию

```vb
FUNCTION ReadResult()
    VAR result = GetHP()
    RETURN result
END FUNCTION
VAR answer = ReadResult()
UO.Print(CStr(answer))
```

## Реализация для проверки поведения

- `InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass42_0.<RegisterCharacterGetterAliases>b__4`
- `InjectionScript.Runtime.NativeSubrutineDefinition.Call`
