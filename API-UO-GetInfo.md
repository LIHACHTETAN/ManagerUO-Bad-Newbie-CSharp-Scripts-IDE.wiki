# UO.GetInfo

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Возвращает имя персонажа только для точного селектора character.

## Точный синтаксис

```text
UO.GetInfo(arg:String) -> String
```

## Параметры

- `arg` — String. Точное регистрозависимое значение character вызывает GetName("self"); любое другое значение не распознаётся.

## Возвращает

String — имя своего персонажа для character; строковый литерал UNKNOWN для всех остальных аргументов. При отсутствии персонажа имя может быть пустым.

## Поведение

- Сравнение StringComparison.Ordinal регистрозависимо. Поддерживается только селектор character. Команда не отправляет сетевых запросов: она читает имя из локальной модели персонажа. Окно FillInfoWindow управляется отдельно.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. GetInfo

Возвращает имя персонажа только для точного селектора character. Сравнение StringComparison.Ordinal регистрозависимо. Поддерживается только селектор character. Команда не отправляет сетевых запросов: она читает имя из локальной модели персонажа. Окно FillInfoWindow управляется отдельно.

```csharp
private string GetInfo(string arg)
        {
            if (arg.Equals("character", StringComparison.Ordinal))
                return GetName("self");

            return "UNKNOWN";
        }
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `GetInfo`.

Итог внешней команды: String — имя своего персонажа для character; строковый литерал UNKNOWN для всех остальных аргументов. При отсутствии персонажа имя может быть пустым.


## Примеры

### Имя персонажа

```vb
# Имя персонажа
#
# Возвращает имя персонажа только для точного селектора character.
#
# String — имя своего персонажа для character; строковый литерал UNKNOWN для всех остальных
# аргументов. При отсутствии персонажа имя может быть пустым.

SUB Main()
    # Точный литерал character читает self.

    # Точный литерал character читает self.
    VAR name = UO.GetInfo('character')
    UO.Print(name)
END SUB
```

**Разбор параметров и выполнения:**

- Точный литерал character читает self.

### Другой регистр

```vb
# Другой регистр
#
# Возвращает имя персонажа только для точного селектора character.
#
# String — имя своего персонажа для character; строковый литерал UNKNOWN для всех остальных
# аргументов. При отсутствии персонажа имя может быть пустым.

SUB Main()
    # Character не совпадает и возвращает UNKNOWN.

    # Character не совпадает и возвращает UNKNOWN.
    VAR value = UO.GetInfo('Character')
    UO.Print(value)
END SUB
```

**Разбор параметров и выполнения:**

- Character не совпадает и возвращает UNKNOWN.

### Неизвестный селектор

```vb
# Неизвестный селектор
#
# Возвращает имя персонажа только для точного селектора character.
#
# String — имя своего персонажа для character; строковый литерал UNKNOWN для всех остальных
# аргументов. При отсутствии персонажа имя может быть пустым.

SUB Main()
    # profile не поддерживается этой реализацией.

    # profile не поддерживается этой реализацией.
    VAR value = UO.GetInfo('profile')
    UO.Print(value)
END SUB
```

**Разбор параметров и выполнения:**

- profile не поддерживается этой реализацией.

---

[ru](API-UO-GetInfo) · [en](API-UO-GetInfo-en) · [uk](API-UO-GetInfo-uk) · [de](API-UO-GetInfo-de) · [fr](API-UO-GetInfo-fr) · [it](API-UO-GetInfo-it) · [es](API-UO-GetInfo-es) · [zh-tw](API-UO-GetInfo-zh-tw) · [ja](API-UO-GetInfo-ja) · [ko](API-UO-GetInfo-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
