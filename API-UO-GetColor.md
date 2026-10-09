# UO.GetColor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Читает hue объекта и форматирует его как шестнадцатеричную строку.

## Точный синтаксис

```text
UO.GetColor() -> String
UO.GetColor(id:Any) -> String
```

## Параметры

- `id` — Serial/ID объекта, а не graphic/type. Число, hex-строка, стандартное имя self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse или имя AddObject. Алиас должен быть установлен; существование проверяется Exists. В зарегистрированной форме без аргументов используется self.

## Возвращает

String вида "0x0481" — код hue/цвета, четыре hex-цифры после 0x. Для отсутствующего объекта возвращается "0x0000"; этот же код бывает у неокрашенного предмета. Цвет не является graphic/type или уникальным serial.

## Поведение

- Читаются последние данные, уже известные клиенту; запрос обновления серверу не отправляется.
- Неизвестный объект и ещё не полученное свойство могут иметь нулевое/пустое значение. Проверяйте Exists и условия конкретного действия.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. GetColor

Читает hue объекта и форматирует его как шестнадцатеричную строку. Читаются последние данные, уже известные клиенту; запрос обновления серверу не отправляется. Неизвестный объект и ещё не полученное свойство могут иметь нулевое/пустое значение. Проверяйте Exists и условия конкретного действия.

```csharp
public string GetColor() => GetColor(new InjectionValue(bridge.Self));
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `GetColor`.

#### 2. GetColor

Метод `GetColor` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде. В этой стадии вызываются `GetColor`.

```csharp
public string GetColor(InjectionValue id) => NumberConversions.ToHex((short)bridge.GetColor(GetObject(id)));
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `GetColor`.

#### 3. GetColor

Метод `GetColor` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public int GetColor(int id) => WithEntity(id, e => e.Hue);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetColor`.

Итог внешней команды: String вида "0x0481" — код hue/цвета, четыре hex-цифры после 0x. Для отсутствующего объекта возвращается "0x0000"; этот же код бывает у неокрашенного предмета. Цвет не является graphic/type или уникальным serial.


## Примеры

### Узнать цвет последнего предмета

```vb
# Узнать цвет последнего предмета
#
# Читает hue объекта и форматирует его как шестнадцатеричную строку.
#
# String вида "0x0481" — код hue/цвета, четыре hex-цифры после 0x. Для отсутствующего объекта
# возвращается "0x0000"; этот же код бывает у неокрашенного предмета. Цвет не является
# graphic/type или уникальным serial.

SUB Main()
    # id=lastobject — последний использованный объект.
    # Результат уже является hex-строкой и не требует Int2Hex.

    # id=lastobject — последний использованный объект.
    VAR hue = UO.GetColor('lastobject')
    UO.Print(hue)
END SUB
```

**Разбор параметров и выполнения:**

- id=lastobject — последний использованный объект.
- Результат уже является hex-строкой и не требует Int2Hex.

### Искать предмет того же цвета

```vb
# Искать предмет того же цвета
#
# Читает hue объекта и форматирует его как шестнадцатеричную строку.
#
# String вида "0x0481" — код hue/цвета, четыре hex-цифры после 0x. Для отсутствующего объекта
# возвращается "0x0000"; этот же код бывает у неокрашенного предмета. Цвет не является
# graphic/type или уникальным serial.

SUB Main()
    # type и hue — разные признаки образца; FindType принимает оба hex-представления.
    # match — найденный serial или пустая строка. Цвет не заменяет type.

    # type и hue — разные признаки образца; FindType принимает оба hex-представления.
    VAR sample = UO.GetSerial('lastobject')
    IF UO.Exists(sample) THEN
        VAR type = UO.GetGraphic(sample)
        VAR hue = UO.GetColor(sample)
        VAR match = UO.FindType(type, hue, 'backpack')
        UO.Print(match)
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- type и hue — разные признаки образца; FindType принимает оба hex-представления.
- match — найденный serial или пустая строка. Цвет не заменяет type.

### Перевести hue в целое для сравнения

```vb
# Перевести hue в целое для сравнения
#
# Читает hue объекта и форматирует его как шестнадцатеричную строку.
#
# String вида "0x0481" — код hue/цвета, четыре hex-цифры после 0x. Для отсутствующего объекта
# возвращается "0x0000"; этот же код бывает у неокрашенного предмета. Цвет не является
# graphic/type или уникальным serial.

SUB Main()
    # GetColor читает self; Hex2Int преобразует hex-текст в Integer.
    # Нулевой hue сам по себе не сообщает, присутствует ли персонаж в мире.

    # GetColor читает self; Hex2Int преобразует hex-текст в Integer.
    VAR hue = UO.Hex2Int(UO.GetColor('self'))
    IF hue = 0 THEN
        UO.Print('Hue is zero')
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- GetColor читает self; Hex2Int преобразует hex-текст в Integer.
- Нулевой hue сам по себе не сообщает, присутствует ли персонаж в мире.

---

[ru](API-UO-GetColor) · [en](API-UO-GetColor-en) · [uk](API-UO-GetColor-uk) · [de](API-UO-GetColor-de) · [fr](API-UO-GetColor-fr) · [it](API-UO-GetColor-it) · [es](API-UO-GetColor-es) · [zh-tw](API-UO-GetColor-zh-tw) · [ja](API-UO-GetColor-ja) · [ko](API-UO-GetColor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
