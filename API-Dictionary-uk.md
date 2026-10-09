# Dictionary

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Dictionary() створює словник ключ → значення. Викликайте методи отриманого об’єкта. Числові й текстові ключі різні; "ore" та "Ore" — різні ключі.

## Точний синтаксис

```text
Dictionary() -> Object
Dictionary(source:Any) -> Object
```

## Параметри

- `source` — source: без аргументу створюється порожня колекція. List приймає масив чи List, Dictionary — інший Dictionary. Копіюється зовнішній контейнер, вкладені об’єкти й масиви лишаються спільними посиланнями.

## Повертає

Конструктор повертає Object:Dictionary. Item/індекс/Get повертають значення; Count — кількість ключів. ContainsKey/Remove повертають 1=TRUE чи 0=FALSE. Add/Set/Clear повертають Unit; Keys/Values — нові Array. For Each видає записи: Key() повертає ключ, Value() — значення.

## Поведінка

- index / key: позиція List — ціле число від 0; Insert також дозволяє Count(). Ключ Dictionary — текст чи скінченне число. Числові 1 та 1.0 є одним ключем, рядок "1" — іншим.
- value: ініціалізоване значення Basic, зокрема масив або вкладена колекція. Unit зберігати не можна. Порівнюються числа, текст з урахуванням регістру або тотожність посилань.
- fallback: Get повертає запасне значення за відсутності ключа, не додаючи його. Усі аргументи, зокрема вираз fallback, обчислюються до виклику методу.
- Add відхиляє наявний ключ без перезапису. Set/індекс створює або замінює значення. Item/індекс потребує наявного ключа; Get має запасне значення. Remove повертає 0, коли ключа немає; Clear очищає словник.
- NaN, нескінченність, масиви, об’єкти та Unit не можуть бути ключами. Порядок ключів не гарантується. Кожен запис перебору зберігає власну пару й не змінюється на наступній ітерації.
- Keys/Values повертають поверхневі копії. Для видалення/заміни під час перебору використовуйте Keys(); For Each самого словника видає об’єкти записів.
- Зміна колекції під час прямого For Each, включно з Set, викликає перехоплювану помилку на наступному кроці. Try/Finally коректно виконує вихід. Невдала зміна зберігає старі дані.
- Псевдоніми й аргументи ByVal мають спільну колекцію. Конструктор копії та знімки копіюють лише зовнішній контейнер. Індексований ByRef і складене присвоєння обчислюють контейнер/ключ один раз; заміна змінної не змінює місце запису.
- Це локальні дані скрипту: методи не пересувають ігрові предмети й не звертаються до мережі. Стос, збережений одним елементом, займає одну позицію списку.

### Внутрішні функції: параметри, стан та фактична реалізація

Розібрано створення Dictionary та наступні явні виклики методів об'єкта з прикладів. Конструктор створює порожній словник чи копіює записи; Add та індексований GetAt виконуються при окремих операціях над отриманим об'єктом.

#### 1. BasicDictionary

Dictionary() створює словник ключ → значення. Методи викликаються в отриманого об'єкта. Числові та текстові ключі різняться; "ore" та "Ore" – різні ключі. index / key: позиція List - ціле числове значення від 0; Insert допускає також Count(). Ключ Dictionary - текст або кінцеве число. Числові 1 та 1.0 – один ключ, рядок "1" – інший. value: ініціалізоване значення Basic, включаючи масиви та вкладені колекції. Unit не можна зберігати. Порівнюються числові значення, текст з урахуванням регістру чи ідентичність посилань масивів/об'єктів. fallback: Get повертає це значення за відсутності ключа, не додаючи його. Усі аргументи, включаючи вираз fallback, обчислюються до виклику методу. Add не перезаписує існуючий ключ, а видає помилку. Set і запис ключа додають або замінюють значення. Item/індекс вимагають наявності ключа, Get допускає запасне значення. Remove повертає 0, якщо ключа немає; Clear очищує словник. NaN, нескінченність, масиви, об'єкти та Unit не допускаються як ключі. Порядок ключів не гарантується. Кожен запис перебору зберігає свою пару; збережений запис не змінюється на наступній ітерації. Keys/Values повертають поверхневі копії. Для видалення/заміни під час перебору використовуйте Keys(); For Each за словником видає об'єкти записів. Зміна колекції під час безпосереднього For Each, включаючи Set, викликає помилку, що перехоплюється, на наступному кроці. Try/Finally виконує вихід коректно. Невдала зміна зберігає попередні дані. Псевдоніми та аргументи ByVal використовують спільну колекцію. Конструктор копії та знімки копіюють лише зовнішній контейнер. Індексований ByRef та складове привласнення обчислюють контейнер/ключ один раз; заміна змінної не перенаправляє запис. Це локальні дані скрипту: методи не переносять предмети у грі та не звертаються до мережі. Стопка, збережена одним елементом, займає одну позицію списку.

```csharp
private static InjectionObject BasicDictionary() => new DictionaryObject();
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; функція `BasicDictionary`.

#### 2. BasicDictionary

Метод `BasicDictionary` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
private static InjectionObject BasicDictionary(InjectionValue source) => new DictionaryObject(source);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; функція `BasicDictionary`.

#### 3. DictionaryObject

Метод `DictionaryObject` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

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

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/DictionaryObject.cs`; функція `DictionaryObject`.

#### 4. DictionaryObject

Метод `DictionaryObject` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. Гілки помилки викидають StatementFailedException: умови наведені у коді.

```csharp
internal DictionaryObject(InjectionValue source) : this()
        {
            if (!(source.Object is DictionaryObject dictionary))
                throw new StatementFailedException("Dictionary(source) requires a Dictionary.");
            lock (dictionary.gate)
                foreach (var entry in dictionary.items) items.Add(entry.Key, entry.Value);
        }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/DictionaryObject.cs`; функція `DictionaryObject`.

#### 5. Add

Метод `Add` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. Гілки помилки викидають StatementFailedException: умови наведені у коді.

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

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/DictionaryObject.cs`; функція `Add`.

#### 6. GetAt

Метод `GetAt` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. Гілки помилки викидають StatementFailedException: умови наведені у коді.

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

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/DictionaryObject.cs`; функція `GetAt`.

Підсумок зовнішньої команди: Конструктор повертає Object: Dictionary. Item, читання індексу та Get повертають значення; Count – кількість ключів. ContainsKey/Remove повертають 1=TRUE або 0=FALSE. Add/Set/Clear повертають Unit; Keys/Values - нові Array. For Each видає записи: Key() повертає ключ, Value() — значення.


## Приклади

### Тип ключа й запасне значення

```vb
# Тип ключа й запасне значення
#
# Dictionary() створює словник ключ → значення. Викликайте методи отриманого об’єкта. Числові й
# текстові ключі різні; "ore" та "Ore" — різні ключі.
#
# Конструктор повертає Object:Dictionary. Item/індекс/Get повертають значення; Count — кількість
# ключів. ContainsKey/Remove повертають 1=TRUE чи 0=FALSE. Add/Set/Clear повертають Unit;
# Keys/Values — нові Array. For Each видає записи: Key() повертає ключ, Value() — значення.

Option Explicit On
Sub Main()
    # "ore" змінюється з 5 на 8. Числовий ключ 1 зберігає 2, текстовий "1" — 3. Get("wood",7)
    # повертає 7 без додавання ключа. Main повертає 8*100+2*10+3+7, Integer 830.

    Var values = Dictionary()
    values.Add("ore", 5)
    values.Set("ore", 8)
    values[1] = 2
    values["1"] = 3
    Return values.Item("ore")*100 + values[1]*10 + values["1"] + values.Get("wood", 7)
End Sub
```

**Пояснення параметрів і виконання:**

- "ore" змінюється з 5 на 8. Числовий ключ 1 зберігає 2, текстовий "1" — 3. Get("wood",7) повертає 7 без додавання ключа. Main повертає 8*100+2*10+3+7, Integer 830.

### Записи, знімки та видалення

```vb
# Записи, знімки та видалення
#
# Dictionary() створює словник ключ → значення. Викликайте методи отриманого об’єкта. Числові й
# текстові ключі різні; "ore" та "Ore" — різні ключі.
#
# Конструктор повертає Object:Dictionary. Item/індекс/Get повертають значення; Count — кількість
# ключів. ContainsKey/Remove повертають 1=TRUE чи 0=FALSE. Add/Set/Clear повертають Unit;
# Keys/Values — нові Array. For Each видає записи: Key() повертає ключ, Value() — значення.

Option Explicit On
Sub Main()
    # Сума двох значень дорівнює 5. Знімок Keys() дозволяє видаляти під час перебору. copied
    # зберігає ore=2, snapshot — два значення. Після Clear Count()=0. Main повертає 5*100+2*10+2+0,
    # Integer 522.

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

**Пояснення параметрів і виконання:**

- Сума двох значень дорівнює 5. Знімок Keys() дозволяє видаляти під час перебору. copied зберігає ore=2, snapshot — два значення. Після Clear Count()=0. Main повертає 5*100+2*10+2+0, Integer 522.

### Повторний ключ та обробка помилки

```vb
# Повторний ключ та обробка помилки
#
# Dictionary() створює словник ключ → значення. Викликайте методи отриманого об’єкта. Числові й
# текстові ключі різні; "ore" та "Ore" — різні ключі.
#
# Конструктор повертає Object:Dictionary. Item/індекс/Get повертають значення; Count — кількість
# ключів. ContainsKey/Remove повертають 1=TRUE чи 0=FALSE. Add/Set/Clear повертають Unit;
# Keys/Values — нові Array. For Each видає записи: Key() повертає ключ, Value() — значення.

Option Explicit On
Sub Main()
    # Перший Add зберігає ore=4. Другий Add зі значенням 7 викликає помилку; Catch задає caught=1.
    # Початкове ore=4 лишається. Main повертає 4*10+1, Integer 41.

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

**Пояснення параметрів і виконання:**

- Перший Add зберігає ore=4. Другий Add зі значенням 7 викликає помилку; Catch задає caught=1. Початкове ore=4 лишається. Main повертає 4*10+1, Integer 41.

---

[ru](API-Dictionary) · [en](API-Dictionary-en) · [uk](API-Dictionary-uk) · [de](API-Dictionary-de) · [fr](API-Dictionary-fr) · [it](API-Dictionary-it) · [es](API-Dictionary-es) · [zh-tw](API-Dictionary-zh-tw) · [ja](API-Dictionary-ja) · [ko](API-Dictionary-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
