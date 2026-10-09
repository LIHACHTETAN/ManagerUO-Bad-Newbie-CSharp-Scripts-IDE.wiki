# UO.SetMulPath

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Зберігає рядок шляху mulPath до runtime.

## Точний синтаксис

```text
UO.SetMulPath(pathValue:Any) -> Unit
```

## Параметри

- `pathValue` — Текст через ToString; зберігається як переданий.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- Надає mulPath = ToString або порожній рядок. Файл не відкривається, дані картки не перезавантажуються та доступність шляху не перевіряється цією функцією.
- Це compatibility-сховище поточного runtime. У проекті немає споживачів private mulPath/showZ; зміна не перезавантажує assets і не змінює відображення висоти.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. SetMulPath

Зберігає рядок шляху mulPath до runtime.

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `SetMulPath`.

Це compatibility-сховище поточного runtime. У проекті немає споживачів private mulPath/showZ; зміна не перезавантажує assets і не змінює відображення висоти.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Зберігає рядок шляху mulPath до runtime.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Зберігає рядок шляху mulPath до runtime.

    # Зберігає рядок шляху mulPath до runtime.
    UO.SetMulPath("C:\Ultima Online")
End Sub
```

**Пояснення параметрів і виконання:**

- Зберігає рядок шляху mulPath до runtime.

### Явний варіант

```vb
# Явний варіант
#
# Зберігає рядок шляху mulPath до runtime.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Надає mulPath = ToString або порожній рядок. Файл не відкривається, дані картки не
    # перезавантажуються та доступність шляху не перевіряється цією функцією.

    # Надає mulPath = ToString або порожній рядок. Файл не відкривається, дані картки не перезавантажуються та доступність шляху не перевіряється цією функцією.
    UO.SetMulPath("")
End Sub
```

**Пояснення параметрів і виконання:**

- Надає mulPath = ToString або порожній рядок. Файл не відкривається, дані картки не перезавантажуються та доступність шляху не перевіряється цією функцією.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Зберігає рядок шляху mulPath до runtime.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Це compatibility-сховище поточного runtime. У проекті немає споживачів private
    # mulPath/showZ; зміна не перезавантажує assets і не змінює відображення висоти.

    # Це compatibility-сховище поточного runtime. У проекті немає споживачів private mulPath/showZ; зміна не перезавантажує assets і не змінює відображення висоти.
    ApplyValue("C:\Ultima Online")
End Sub

Sub ApplyValue(value)
    # value передається без прихованого пошуку об'єкта
    UO.SetMulPath(value)
End Sub
```

**Пояснення параметрів і виконання:**

- Це compatibility-сховище поточного runtime. У проекті немає споживачів private mulPath/showZ; зміна не перезавантажує assets і не змінює відображення висоти.

---

[ru](API-UO-SetMulPath) · [en](API-UO-SetMulPath-en) · [uk](API-UO-SetMulPath-uk) · [de](API-UO-SetMulPath-de) · [fr](API-UO-SetMulPath-fr) · [it](API-UO-SetMulPath-it) · [es](API-UO-SetMulPath-es) · [zh-tw](API-UO-SetMulPath-zh-tw) · [ja](API-UO-SetMulPath-ja) · [ko](API-UO-SetMulPath-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
