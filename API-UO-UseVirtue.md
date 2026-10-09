# UO.UseVirtue

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Запрашивает применение добродетели.

## Точный синтаксис

```text
UO.UseVirtue(VirtueName:Any) -> Any
```

## Параметры

- `VirtueName` — Имя honor/sacrifice/valor/compassion/honesty/humility/justice/spirituality без учёта регистра, с удалением крайних пробелов, либо decimal-текст ID 1..8.

## Возвращает

Integer Boolean: 1 — допустимый ID 1..8 отправлен через Send_InvokeVirtueRequest; 0 — неизвестное имя/неверный ID. Это не подтверждение эффекта сервера.

## Поведение

- Имена соответствуют ID: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6, Justice=7, Spirituality=8. Numeric parsing этой функции использует int.TryParse, не 0x-конвертацию.
- Сама команда не ставит последующую цель и не проверяет очки/доступность добродетели; это определяет сервер.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. ExecuteClientApiCompatibility

Запрашивает применение добродетели.

Имена соответствуют ID: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6, Justice=7, Spirituality=8. Numeric parsing этой функции использует int.TryParse, не 0x-конвертацию.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. UseVirtue

Имена соответствуют ID: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6, Justice=7, Spirituality=8. Numeric parsing этой функции использует int.TryParse, не 0x-конвертацию.

Integer Boolean: 1 — допустимый ID 1..8 отправлен через Send_InvokeVirtueRequest; 0 — неизвестное имя/неверный ID. Это не подтверждение эффекта сервера.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `UseVirtue`.

Сама команда не ставит последующую цель и не проверяет очки/доступность добродетели; это определяет сервер.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Запрашивает применение добродетели.
#
# Integer Boolean: 1 — допустимый ID 1..8 отправлен через Send_InvokeVirtueRequest; 0 —
# неизвестное имя/неверный ID. Это не подтверждение эффекта сервера.

Sub Main()
    # Запрашивает применение добродетели.

    # Запрашивает применение добродетели.
    UO.Print(UO.UseVirtue("Honor"))
End Sub
```

**Разбор параметров и выполнения:**

- Запрашивает применение добродетели.

### Явный вариант

```vb
# Явный вариант
#
# Запрашивает применение добродетели.
#
# Integer Boolean: 1 — допустимый ID 1..8 отправлен через Send_InvokeVirtueRequest; 0 —
# неизвестное имя/неверный ID. Это не подтверждение эффекта сервера.

Sub Main()
    # Имена соответствуют ID: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6,
    # Justice=7, Spirituality=8. Numeric parsing этой функции использует int.TryParse, не
    # 0x-конвертацию.

    # Имена соответствуют ID: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6, Justice=7, Spirituality=8. Numeric parsing этой функции использует int.TryParse, не 0x-конвертацию.
    UO.Print(UO.UseVirtue("1"))
End Sub
```

**Разбор параметров и выполнения:**

- Имена соответствуют ID: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6, Justice=7, Spirituality=8. Numeric parsing этой функции использует int.TryParse, не 0x-конвертацию.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Запрашивает применение добродетели.
#
# Integer Boolean: 1 — допустимый ID 1..8 отправлен через Send_InvokeVirtueRequest; 0 —
# неизвестное имя/неверный ID. Это не подтверждение эффекта сервера.

Sub Main()
    # Сама команда не ставит последующую цель и не проверяет очки/доступность добродетели; это
    # определяет сервер.

    # Сама команда не ставит последующую цель и не проверяет очки/доступность добродетели; это определяет сервер.
    Dim accepted = UO.UseVirtue("Honor")
    If accepted Then
        UO.Print("Virtue request sent")
    End If
End Sub
```

**Разбор параметров и выполнения:**

- Сама команда не ставит последующую цель и не проверяет очки/доступность добродетели; это определяет сервер.

---

[ru](API-UO-UseVirtue) · [en](API-UO-UseVirtue-en) · [uk](API-UO-UseVirtue-uk) · [de](API-UO-UseVirtue-de) · [fr](API-UO-UseVirtue-fr) · [it](API-UO-UseVirtue-it) · [es](API-UO-UseVirtue-es) · [zh-tw](API-UO-UseVirtue-zh-tw) · [ja](API-UO-UseVirtue-ja) · [ko](API-UO-UseVirtue-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
