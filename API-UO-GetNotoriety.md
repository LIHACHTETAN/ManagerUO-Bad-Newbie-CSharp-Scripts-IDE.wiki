# UO.GetNotoriety

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Читает репутацию персонажа из модели клиента.

## Точный синтаксис

```text
UO.GetNotoriety() -> Integer
UO.GetNotoriety(ObjID:Any) -> Any
UO.GetNotoriety(id:Integer) -> Integer
UO.GetNotoriety(id:String) -> Integer
```

## Параметры

- `id` — Необязательный объект только в указанных однопараметрических формах: serial числом/hex-строкой, "self", "lasttarget" или имя AddObject. Это не graphic/type. Без аргумента читается собственный персонаж. Перед чтением другого объекта проверяйте UO.Exists; неизвестное имя не открывает прицел.
- `ObjID` — Необязательный объект только в указанных однопараметрических формах: serial числом/hex-строкой, "self", "lasttarget" или имя AddObject. Это не graphic/type. Без аргумента читается собственный персонаж. Перед чтением другого объекта проверяйте UO.Exists; неизвестное имя не открывает прицел.

## Возвращает

Integer — 0=unknown, 1=innocent, 2=ally, 3=gray, 4=criminal, 5=enemy, 6=murderer, 7=invulnerable. Это код состояния, а не hue, karma или fame. Неизвестный mobile даёт 0.

## Поведение

- Читаются уже полученные локальные данные. Запрос не открывает status и не заставляет сервер прислать обновление. После смерти, перехода карты или удаления объекта значения могут измениться между двумя вызовами.
- Это функции чтения: присваивание результата переменной сохраняет снимок. Оно не изменяет характеристику персонажа. Имена нечувствительны к регистру; используйте именно показанную форму с нужным числом аргументов.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. RegisterCharacterGetterAliases

Читает репутацию персонажа из модели клиента. Читаются уже полученные локальные данные. Запрос не открывает status и не заставляет сервер прислать обновление. После смерти, перехода карты или удаления объекта значения могут измениться между двумя вызовами. Это функции чтения: присваивание результата переменной сохраняет снимок. Оно не изменяет характеристику персонажа. Имена нечувствительны к регистру; используйте именно показанную форму с нужным числом аргументов.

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

AddInteger(() => bridge.GetNotoriety(bridge.Self), "Notoriety", "GetNotoriety");
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `RegisterCharacterGetterAliases`.

#### 2. GetNotoriety

Метод `GetNotoriety` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public int GetNotoriety(string id) => GetNotoriety(GetObject(id));
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `GetNotoriety`.

#### 3. GetNotoriety

Метод `GetNotoriety` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде. В этой стадии вызываются `GetNotoriety`.

```csharp
public int GetNotoriety(int id) => bridge.GetNotoriety(id);
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `GetNotoriety`.

#### 4. ExecuteClientApiCompatibility

Метод `ExecuteClientApiCompatibility` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде. В этой стадии вызываются `GetNotoriety`.

```csharp
case "getnotoriety": return new InjectionValue(bridge.GetNotoriety(Arg(0)));
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 5. GetNotoriety

Метод `GetNotoriety` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде. В этой стадии вызываются `Get`.

```csharp
public int GetNotoriety(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)m.NotorietyFlag : 0);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetNotoriety`.

Итог внешней команды: Integer — 0=unknown, 1=innocent, 2=ally, 3=gray, 4=criminal, 5=enemy, 6=murderer, 7=invulnerable. Это код состояния, а не hue, karma или fame. Неизвестный mobile даёт 0.


## Примеры

### Вывести текущее значение своего персонажа

```vb
# Вывести текущее значение своего персонажа
#
# Читает репутацию персонажа из модели клиента.
#
# Integer — 0=unknown, 1=innocent, 2=ally, 3=gray, 4=criminal, 5=enemy, 6=murderer,
# 7=invulnerable. Это код состояния, а не hue, karma или fame. Неизвестный mobile даёт 0.

SUB Main()
    # Вызов без аргументов относится к self. Репутацию персонажа сохраняется в value.
    # STR преобразует число для вывода и не меняет смысл результата.

    # Вызов без аргументов относится к self. Репутацию персонажа сохраняется в value.
    VAR value = UO.GetNotoriety()
    UO.Print('GetNotoriety: ' + STR(value))
END SUB
```

**Разбор параметров и выполнения:**

- Вызов без аргументов относится к self. Репутацию персонажа сохраняется в value.
- STR преобразует число для вывода и не меняет смысл результата.

### Использовать значение в прикладной проверке

```vb
# Использовать значение в прикладной проверке
#
# Читает репутацию персонажа из модели клиента.
#
# Integer — 0=unknown, 1=innocent, 2=ally, 3=gray, 4=criminal, 5=enemy, 6=murderer,
# 7=invulnerable. Это код состояния, а не hue, karma или fame. Неизвестный mobile даёт 0.

SUB Main()
    # Значение читается один раз без аргументов. Репутацию персонажа используется в показанном
    # расчёте или условии.
    # Числовые пороги — пример условий скрипта, а не новые пределы клиента. Поле сохраняет серверные
    # единицы и ограничения, описанные выше.

    # Значение читается один раз без аргументов. Репутацию персонажа используется в показанном расчёте или условии.
    VAR value = UO.GetNotoriety()
    IF value = 3 OR value = 4 THEN
        UO.Print('Gray or criminal notoriety')
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Значение читается один раз без аргументов. Репутацию персонажа используется в показанном расчёте или условии.
- Числовые пороги — пример условий скрипта, а не новые пределы клиента. Поле сохраняет серверные единицы и ограничения, описанные выше.

### Прочитать свойство выбранного объекта

```vb
# Прочитать свойство выбранного объекта
#
# Читает репутацию персонажа из модели клиента.
#
# Integer — 0=unknown, 1=innocent, 2=ally, 3=gray, 4=criminal, 5=enemy, 6=murderer,
# 7=invulnerable. Это код состояния, а не hue, karma или fame. Неизвестный mobile даёт 0.

SUB Main()
    # Единственный аргумент выбирает объект lasttarget; его serial должен быть известен клиенту.
    # Graphic/type сюда не передаётся.
    # Данные другого объекта могут быть неизвестны даже при положительном Exists. Для координат
    # предмета в сумке получается позиция контейнера, а не точка мира.

    # Единственный аргумент выбирает объект lasttarget; его serial должен быть известен клиенту. Graphic/type сюда не передаётся.
    IF UO.Exists('lasttarget') THEN
        VAR targetValue = UO.GetNotoriety('lasttarget')
        UO.Print('Selected value: ' + STR(targetValue))
    ELSE
        UO.Print('Target is not loaded')
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Единственный аргумент выбирает объект lasttarget; его serial должен быть известен клиенту. Graphic/type сюда не передаётся.
- Данные другого объекта могут быть неизвестны даже при положительном Exists. Для координат предмета в сумке получается позиция контейнера, а не точка мира.

---

[ru](API-UO-GetNotoriety) · [en](API-UO-GetNotoriety-en) · [uk](API-UO-GetNotoriety-uk) · [de](API-UO-GetNotoriety-de) · [fr](API-UO-GetNotoriety-fr) · [it](API-UO-GetNotoriety-it) · [es](API-UO-GetNotoriety-es) · [zh-tw](API-UO-GetNotoriety-zh-tw) · [ja](API-UO-GetNotoriety-ja) · [ko](API-UO-GetNotoriety-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
