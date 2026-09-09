# GetName

> Рабочая версия V52.0.13. Релиз ещё не выпущен; эти изменения не следует приписывать прежней сборке V51.0.1.

[Все проверенные карточки V52](V52-Runtime-API)

ClassicUO 52.0.13 • Runtime API • `GetName.md`

## Точный синтаксис / Registered signatures

```text
GetName() -> String
GetName(ObjID:Any) -> Any
GetName(id:Integer) -> String
GetName(id:String) -> String
GetName -> String (runtime value)
```

Порядок аргументов соответствует строкам выше. `Unit` означает отсутствие возвращаемого значения. `Any` — значение BASIC с преобразованием при вызове. Имена нечувствительны к регистру.

## `UO.GetName`

ClassicUO 52.0.13 • Runtime API

<!-- yoko-manual: 1 -->

Читает известное клиенту имя предмета или персонажа.

### Точный синтаксис

```text
UO.GetName() -> String
UO.GetName(ObjID:Any) -> Any
UO.GetName(id:Integer) -> String
UO.GetName(id:String) -> String
```

Выберите одну из зарегистрированных форм. Параметры передаются позиционно. Any означает значение BASIC с преобразованием внутри команды; Unit — отсутствие возвращаемого значения.

### Параметры

- `id / ObjID` — Serial/ID объекта, а не graphic/type. Число, hex-строка, стандартное имя self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse или имя AddObject. Алиас должен быть установлен; существование проверяется Exists. В зарегистрированной форме без аргументов используется self.

### Возвращает

String — имя объекта. Неизвестный объект или ещё не полученное имя дают пустую строку "". Это не serial, не type и не полный список свойств из tooltip.

### Поведение

- Читаются последние данные, уже известные клиенту; запрос обновления серверу не отправляется.
- Неизвестный объект и ещё не полученное свойство могут иметь нулевое/пустое значение. Проверяйте Exists и условия конкретного действия.

### Примеры

#### Пример 1. Вывести имя персонажа

```vb
SUB Main()
    VAR name = UO.GetName()
    UO.Print(name)
END SUB
```

**Разбор параметров и выполнения:**

- Без аргумента используется self.
- Результат — текст имени, его можно выводить напрямую.

#### Пример 2. Обработать неизвестное имя цели

```vb
SUB Main()
    VAR name = UO.GetName('lasttarget')
    IF name = '' THEN
        UO.Print('Name is not available')
    ELSE
        UO.Print('Target: ' + name)
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- lasttarget — алиас объекта. GetName не открывает новый target.
- Пустое имя не доказывает отсутствие объекта: сначала могла прийти информация о serial без имени.

#### Пример 3. Сравнить имя без учёта регистра

```vb
SUB Main()
    VAR name = UO.GetName('lastobject')
    IF LCASE(name) = 'gold' THEN
        UO.Print('Known name matches')
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- LCASE переводит строку в нижний регистр для сравнения.
- Имя задаёт сервер и оно может быть локализовано. Для отбора по графическому типу используйте FindType/GetGraphic.

---

## Варианты использования

Это отдельные сценарии. Подставьте свои serial, пути и координаты; серверные действия зависят от текущего состояния игры.

### Прямой вызов

```vb
VAR result = GetName()
UO.Print(CStr(result))
```

### Расширенная перегрузка: 1 аргументов

```vb
VAR arg1 = self # id
VAR result = GetName(arg1)
UO.Print(CStr(result))
```

### Обработка пустого текста

```vb
VAR result = GetName()
IF len(result) > 0 THEN
    UO.Print(result)
ELSE
    UO.Print('Empty')
END IF
```

### Поиск текста в результате

```vb
VAR result = GetName()
IF contains(LCase(result), 'example') THEN
    UO.Print('Match')
END IF
```

## Реализация для проверки поведения

- `InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass42_0.<RegisterCharacterGetterAliases>b__39`
- `InjectionScript.Runtime.NativeSubrutineDefinition.Call`
