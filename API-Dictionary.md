# Dictionary

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Dictionary() создаёт словарь ключ → значение. Методы вызываются у полученного объекта. Числовые и текстовые ключи различаются; "ore" и "Ore" — разные ключи.

## Точный синтаксис

```text
Dictionary() -> Object
Dictionary(source:Any) -> Object
```

## Параметры

- `source` — source: без аргумента создаётся пустая коллекция. List принимает массив или List; Dictionary — другой Dictionary. Копируется внешний контейнер, вложенные объекты и массивы остаются общими ссылками.

## Возвращает

Конструктор возвращает Object:Dictionary. Item, чтение индекса и Get возвращают значение; Count — количество ключей. ContainsKey/Remove возвращают 1=TRUE или 0=FALSE. Add/Set/Clear возвращают Unit; Keys/Values — новые Array. For Each выдаёт записи: Key() возвращает ключ, Value() — значение.

## Поведение

- index / key: позиция List — целое числовое значение от 0; Insert допускает также Count(). Ключ Dictionary — текст или конечное число. Числовые 1 и 1.0 — один ключ, строка "1" — другой.
- value: инициализированное значение Basic, включая массивы и вложенные коллекции. Unit хранить нельзя. Сравниваются числовые значения, текст с учётом регистра либо идентичность ссылок массивов/объектов.
- fallback: Get возвращает это значение при отсутствии ключа, не добавляя его. Все аргументы, включая выражение fallback, вычисляются до вызова метода.
- Add не перезаписывает существующий ключ, а выдаёт ошибку. Set и запись по ключу добавляют или заменяют значение. Item/индекс требуют наличия ключа, Get допускает запасное значение. Remove возвращает 0, если ключа нет; Clear очищает словарь.
- NaN, бесконечность, массивы, объекты и Unit не допускаются как ключи. Порядок ключей не гарантируется. Каждая запись перебора сохраняет собственную пару; сохранённая запись не меняется на следующей итерации.
- Keys/Values возвращают поверхностные копии. Для удаления/замены при переборе используйте Keys(); For Each по самому словарю выдаёт объекты записей.
- Изменение коллекции во время непосредственного For Each, включая Set, вызывает перехватываемую ошибку на следующем шаге. Try/Finally выполняет выход корректно. Неудачное изменение сохраняет прежние данные.
- Псевдонимы и аргументы ByVal используют общую коллекцию. Конструктор копии и снимки копируют только внешний контейнер. Индексированный ByRef и составное присваивание вычисляют контейнер/ключ один раз; замена переменной не перенаправляет запись.
- Это локальные данные скрипта: методы не переносят предметы в игре и не обращаются к сети. Стопка, сохранённая одним элементом, занимает одну позицию списка.

### Внутренние функции: параметры, состояние и фактическая реализация

Разобраны создание Dictionary и последующие явные вызовы методов объекта из примеров. Конструктор создаёт пустой словарь или копирует записи; Add и индексированный GetAt выполняются при отдельных операциях над полученным объектом.

#### 1. BasicDictionary

Dictionary() создаёт словарь ключ → значение. Методы вызываются у полученного объекта. Числовые и текстовые ключи различаются; "ore" и "Ore" — разные ключи. index / key: позиция List — целое числовое значение от 0; Insert допускает также Count(). Ключ Dictionary — текст или конечное число. Числовые 1 и 1.0 — один ключ, строка "1" — другой. value: инициализированное значение Basic, включая массивы и вложенные коллекции. Unit хранить нельзя. Сравниваются числовые значения, текст с учётом регистра либо идентичность ссылок массивов/объектов. fallback: Get возвращает это значение при отсутствии ключа, не добавляя его. Все аргументы, включая выражение fallback, вычисляются до вызова метода. Add не перезаписывает существующий ключ, а выдаёт ошибку. Set и запись по ключу добавляют или заменяют значение. Item/индекс требуют наличия ключа, Get допускает запасное значение. Remove возвращает 0, если ключа нет; Clear очищает словарь. NaN, бесконечность, массивы, объекты и Unit не допускаются как ключи. Порядок ключей не гарантируется. Каждая запись перебора сохраняет собственную пару; сохранённая запись не меняется на следующей итерации. Keys/Values возвращают поверхностные копии. Для удаления/замены при переборе используйте Keys(); For Each по самому словарю выдаёт объекты записей. Изменение коллекции во время непосредственного For Each, включая Set, вызывает перехватываемую ошибку на следующем шаге. Try/Finally выполняет выход корректно. Неудачное изменение сохраняет прежние данные. Псевдонимы и аргументы ByVal используют общую коллекцию. Конструктор копии и снимки копируют только внешний контейнер. Индексированный ByRef и составное присваивание вычисляют контейнер/ключ один раз; замена переменной не перенаправляет запись. Это локальные данные скрипта: методы не переносят предметы в игре и не обращаются к сети. Стопка, сохранённая одним элементом, занимает одну позицию списка.

```csharp
private static InjectionObject BasicDictionary() => new DictionaryObject();
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; функция `BasicDictionary`.

#### 2. BasicDictionary

Метод `BasicDictionary` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
private static InjectionObject BasicDictionary(InjectionValue source) => new DictionaryObject(source);
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; функция `BasicDictionary`.

#### 3. DictionaryObject

Метод `DictionaryObject` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
internal DictionaryObject() : base("Dictionary")
        {
            Register(new NativeSubrutineDefinition("Add", (Action<InjectionValue, InjectionValue>)Add));
            Register(new NativeSubrutineDefinition("Item", (Func<InjectionValue, InjectionValue>)GetAt));
            Register(new NativeSubrutineDefinition("Set", (Action<InjectionValue, InjectionValue>)SetAt));
            Register(new NativeSubrutineDefinition("Get", (Func<InjectionValue, InjectionValue, InjectionValue>)Get));
            Register(new NativeSubrutineDefinition("Count", (Func<int>)Count));
            Register(new NativeSubrutineDefinition("ContainsKey", (Func<InjectionValue, int>)ContainsKey));
            Register(new NativeSubrutineDefinition("Remove", (Func<InjectionValue, int>)Remove));
            Register(new NativeSubrutineDefinition("Clear", (Action)Clear));
            Register(new NativeSubrutineDefinition("Keys", (Func<InjectionValue[]>)Keys));
            Register(new NativeSubrutineDefinition("Values", (Func<InjectionValue[]>)Values));
        }
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/DictionaryObject.cs`; функция `DictionaryObject`.

#### 4. DictionaryObject

Метод `DictionaryObject` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде. Ветви ошибки выбрасывают StatementFailedException: условия приведены в коде.

```csharp
internal DictionaryObject(InjectionValue source) : this()
        {
            if (!(source.Object is DictionaryObject dictionary))
                throw new StatementFailedException("Dictionary(source) requires a Dictionary.");
            lock (dictionary.gate)
                foreach (var entry in dictionary.items) items.Add(entry.Key, entry.Value);
        }
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/DictionaryObject.cs`; функция `DictionaryObject`.

#### 5. Add

Метод `Add` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде. Ветви ошибки выбрасывают StatementFailedException: условия приведены в коде.

```csharp
public void Add(InjectionValue key, InjectionValue value)
        {
            CollectionArguments.Key(key);
            CollectionArguments.Value(value);
            lock (gate)
            {
                if (items.ContainsKey(key)) throw new StatementFailedException($"Dictionary already contains key '{key}'.");
                items.Add(key, value);
                version++;
            }
        }
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/DictionaryObject.cs`; функция `Add`.

#### 6. GetAt

Метод `GetAt` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде. Ветви ошибки выбрасывают StatementFailedException: условия приведены в коде.

```csharp
public InjectionValue GetAt(InjectionValue key)
        {
            CollectionArguments.Key(key);
            lock (gate)
            {
                if (items.TryGetValue(key, out var value)) return value;
                throw new StatementFailedException($"Dictionary key '{key}' was not found.");
            }
        }
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/DictionaryObject.cs`; функция `GetAt`.

Итог внешней команды: Конструктор возвращает Object:Dictionary. Item, чтение индекса и Get возвращают значение; Count — количество ключей. ContainsKey/Remove возвращают 1=TRUE или 0=FALSE. Add/Set/Clear возвращают Unit; Keys/Values — новые Array. For Each выдаёт записи: Key() возвращает ключ, Value() — значение.


## Примеры

### Тип ключа и запасное значение

```vb
# Тип ключа и запасное значение
#
# Dictionary() создаёт словарь ключ → значение. Методы вызываются у полученного объекта.
# Числовые и текстовые ключи различаются; "ore" и "Ore" — разные ключи.
#
# Конструктор возвращает Object:Dictionary. Item, чтение индекса и Get возвращают значение;
# Count — количество ключей. ContainsKey/Remove возвращают 1=TRUE или 0=FALSE. Add/Set/Clear
# возвращают Unit; Keys/Values — новые Array. For Each выдаёт записи: Key() возвращает ключ,
# Value() — значение.

Option Explicit On
Sub Main()
    # "ore" меняется с 5 на 8. Числовой ключ 1 хранит 2, текстовый "1" — 3. Get("wood",7) возвращает
    # 7 без добавления ключа. Main возвращает 8*100+2*10+3+7, Integer 830.

    Var values = Dictionary()
    values.Add("ore", 5)
    values.Set("ore", 8)
    values[1] = 2
    values["1"] = 3
    Return values.Item("ore")*100 + values[1]*10 + values["1"] + values.Get("wood", 7)
End Sub
```

**Разбор параметров и выполнения:**

- "ore" меняется с 5 на 8. Числовой ключ 1 хранит 2, текстовый "1" — 3. Get("wood",7) возвращает 7 без добавления ключа. Main возвращает 8*100+2*10+3+7, Integer 830.

### Записи, снимки и удаление

```vb
# Записи, снимки и удаление
#
# Dictionary() создаёт словарь ключ → значение. Методы вызываются у полученного объекта.
# Числовые и текстовые ключи различаются; "ore" и "Ore" — разные ключи.
#
# Конструктор возвращает Object:Dictionary. Item, чтение индекса и Get возвращают значение;
# Count — количество ключей. ContainsKey/Remove возвращают 1=TRUE или 0=FALSE. Add/Set/Clear
# возвращают Unit; Keys/Values — новые Array. For Each выдаёт записи: Key() возвращает ключ,
# Value() — значение.

Option Explicit On
Sub Main()
    # Значения двух записей дают сумму 5. Снимок Keys() позволяет удалять при переборе. copied
    # сохраняет ore=2, snapshot — два значения. После Clear Count()=0. Main возвращает
    # 5*100+2*10+2+0, Integer 522.

    Var values = Dictionary()
    values.Add("ore", 2)
    values.Add("wood", 3)
    Var copied = Dictionary(values)
    Var snapshot = values.Values()
    Var total = 0
    For Each entry In values
        If values.ContainsKey(entry.Key()) Then
            total += entry.Value()
        End If
    Next
    For Each key In values.Keys()
        values.Remove(key)
    Next
    values.Clear()
    Return total*100 + copied["ore"]*10 + GetArrayLength(snapshot) + values.Count()
End Sub
```

**Разбор параметров и выполнения:**

- Значения двух записей дают сумму 5. Снимок Keys() позволяет удалять при переборе. copied сохраняет ore=2, snapshot — два значения. После Clear Count()=0. Main возвращает 5*100+2*10+2+0, Integer 522.

### Повторный ключ и обработка ошибки

```vb
# Повторный ключ и обработка ошибки
#
# Dictionary() создаёт словарь ключ → значение. Методы вызываются у полученного объекта.
# Числовые и текстовые ключи различаются; "ore" и "Ore" — разные ключи.
#
# Конструктор возвращает Object:Dictionary. Item, чтение индекса и Get возвращают значение;
# Count — количество ключей. ContainsKey/Remove возвращают 1=TRUE или 0=FALSE. Add/Set/Clear
# возвращают Unit; Keys/Values — новые Array. For Each выдаёт записи: Key() возвращает ключ,
# Value() — значение.

Option Explicit On
Sub Main()
    # Первый Add сохраняет ore=4. Второй Add со значением 7 вызывает ошибку; Catch устанавливает
    # caught=1. Исходное ore=4 сохраняется. Main возвращает 4*10+1, Integer 41.

    Var values = Dictionary()
    values.Add("ore", 4)
    Var caught = 0
    Try
        values.Add("ore", 7)
    Catch problem
        caught = 1
    End Try
    Return values["ore"]*10 + caught
End Sub
```

**Разбор параметров и выполнения:**

- Первый Add сохраняет ore=4. Второй Add со значением 7 вызывает ошибку; Catch устанавливает caught=1. Исходное ore=4 сохраняется. Main возвращает 4*10+1, Integer 41.

---

[ru](API-Dictionary) · [en](API-Dictionary-en) · [uk](API-Dictionary-uk) · [de](API-Dictionary-de) · [fr](API-Dictionary-fr) · [it](API-Dictionary-it) · [es](API-Dictionary-es) · [zh-tw](API-Dictionary-zh-tw) · [ja](API-Dictionary-ja) · [ko](API-Dictionary-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
