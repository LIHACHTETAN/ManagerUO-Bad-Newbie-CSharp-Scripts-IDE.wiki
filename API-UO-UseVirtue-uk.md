# UO.UseVirtue

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Запитує застосування чесноти.

## Точний синтаксис

```text
UO.UseVirtue(VirtueName:Any) -> Any
```

## Параметри

- `VirtueName` — Ім'я honor/sacrifice/valor/compassion/honesty/humility/justice/spirituality без урахування регістру, з видаленням крайніх прогалин, або decimal-текст ID 1..8.

## Повертає

Integer Boolean: 1 - допустимий ID 1..8 відправлений через Send_InvokeVirtueRequest; 0 – невідоме ім'я/невірний ID. Це не є підтвердженням ефекту сервера.

## Поведінка

- Імена відповідають ID: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6, Justice=7, Spirituality=8. Numeric parsing цієї функції використовує int.TryParse, не 0x конвертацію.
- Сама команда не ставить наступну мету і не перевіряє очки/доступність чесноти; це визначає сервер.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

Запитує застосування чесноти.

Імена відповідають ID: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6, Justice=7, Spirituality=8. Numeric parsing цієї функції використовує int.TryParse, не 0x конвертацію.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. UseVirtue

Імена відповідають ID: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6, Justice=7, Spirituality=8. Numeric parsing цієї функції використовує int.TryParse, не 0x конвертацію.

Integer Boolean: 1 - допустимий ID 1..8 відправлений через Send_InvokeVirtueRequest; 0 – невідоме ім'я/невірний ID. Це не є підтвердженням ефекту сервера.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `UseVirtue`.

Сама команда не ставить наступну мету і не перевіряє очки/доступність чесноти; це визначає сервер.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Запитує застосування чесноти.
#
# Integer Boolean: 1 - допустимий ID 1..8 відправлений через Send_InvokeVirtueRequest; 0 -
# невідоме ім'я/невірний ID. Це не є підтвердженням ефекту сервера.

Sub Main()
    # Запитує застосування чесноти.

    # Запитує застосування чесноти.
    UO.Print(UO.UseVirtue("Honor"))
End Sub
```

**Пояснення параметрів і виконання:**

- Запитує застосування чесноти.

### Явний варіант

```vb
# Явний варіант
#
# Запитує застосування чесноти.
#
# Integer Boolean: 1 - допустимий ID 1..8 відправлений через Send_InvokeVirtueRequest; 0 -
# невідоме ім'я/невірний ID. Це не є підтвердженням ефекту сервера.

Sub Main()
    # Імена відповідають ID: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6,
    # Justice=7, Spirituality=8. Numeric parsing цієї функції використовує int.TryParse, не
    # 0x конвертацію.

    # Імена відповідають ID: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6, Justice=7, Spirituality=8. Numeric parsing цієї функції використовує int.TryParse, не 0x конвертацію.
    UO.Print(UO.UseVirtue("1"))
End Sub
```

**Пояснення параметрів і виконання:**

- Імена відповідають ID: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6, Justice=7, Spirituality=8. Numeric parsing цієї функції використовує int.TryParse, не 0x конвертацію.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Запитує застосування чесноти.
#
# Integer Boolean: 1 - допустимий ID 1..8 відправлений через Send_InvokeVirtueRequest; 0 -
# невідоме ім'я/невірний ID. Це не є підтвердженням ефекту сервера.

Sub Main()
    # Сама команда не ставить наступну мету і не перевіряє очки/доступність чесноти; це
    # визначає сервер.

    # Сама команда не ставить наступну мету і не перевіряє очки/доступність чесноти; це визначає сервер.
    Dim accepted = UO.UseVirtue("Honor")
    If accepted Then
        UO.Print("Virtue request sent")
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Сама команда не ставить наступну мету і не перевіряє очки/доступність чесноти; це визначає сервер.

---

[ru](API-UO-UseVirtue) · [en](API-UO-UseVirtue-en) · [uk](API-UO-UseVirtue-uk) · [de](API-UO-UseVirtue-de) · [fr](API-UO-UseVirtue-fr) · [it](API-UO-UseVirtue-it) · [es](API-UO-UseVirtue-es) · [zh-tw](API-UO-UseVirtue-zh-tw) · [ja](API-UO-UseVirtue-ja) · [ko](API-UO-UseVirtue-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
