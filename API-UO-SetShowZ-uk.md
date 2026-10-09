# UO.SetShowZ

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Змінює локальний прапор showZ runtime.

## Точний синтаксис

```text
UO.SetShowZ(stateValue:Any) -> Unit
```

## Параметри

- `stateValue` — 0 вимикає; будь-яке ненульове ціле включає.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- Надає showZ значення 0 або 1 після NumberConversions.ToInt. Ця функція сама не змінює координати та не надсилає пакет.
- Це compatibility-сховище поточного runtime. У проекті немає споживачів private mulPath/showZ; зміна не перезавантажує assets і не змінює відображення висоти.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. SetShowZ

Змінює локальний прапор showZ runtime.

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `SetShowZ`.

Це compatibility-сховище поточного runtime. У проекті немає споживачів private mulPath/showZ; зміна не перезавантажує assets і не змінює відображення висоти.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Змінює локальний прапор showZ runtime.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Змінює локальний прапор showZ runtime.

    # Змінює локальний прапор showZ runtime.
    UO.SetShowZ(1)
End Sub
```

**Пояснення параметрів і виконання:**

- Змінює локальний прапор showZ runtime.

### Явний варіант

```vb
# Явний варіант
#
# Змінює локальний прапор showZ runtime.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Надає showZ значення 0 або 1 після NumberConversions.ToInt. Ця функція сама не
    # змінює координати та не відправляє пакет.

    # Надає showZ значення 0 або 1 після NumberConversions.ToInt. Ця функція сама не змінює координати та не надсилає пакет.
    UO.SetShowZ(0)
End Sub
```

**Пояснення параметрів і виконання:**

- Надає showZ значення 0 або 1 після NumberConversions.ToInt. Ця функція сама не змінює координати та не надсилає пакет.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Змінює локальний прапор showZ runtime.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Це compatibility-сховище поточного runtime. У проекті немає споживачів private
    # mulPath/showZ; зміна не перезавантажує assets і не змінює відображення висоти.

    # Це compatibility-сховище поточного runtime. У проекті немає споживачів private mulPath/showZ; зміна не перезавантажує assets і не змінює відображення висоти.
    ApplyValue(1)
End Sub

Sub ApplyValue(value)
    # value передається без прихованого пошуку об'єкта
    UO.SetShowZ(value)
End Sub
```

**Пояснення параметрів і виконання:**

- Це compatibility-сховище поточного runtime. У проекті немає споживачів private mulPath/showZ; зміна не перезавантажує assets і не змінює відображення висоти.

---

[ru](API-UO-SetShowZ) · [en](API-UO-SetShowZ-en) · [uk](API-UO-SetShowZ-uk) · [de](API-UO-SetShowZ-de) · [fr](API-UO-SetShowZ-fr) · [it](API-UO-SetShowZ-it) · [es](API-UO-SetShowZ-es) · [zh-tw](API-UO-SetShowZ-zh-tw) · [ja](API-UO-SetShowZ-ja) · [ko](API-UO-SetShowZ-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
