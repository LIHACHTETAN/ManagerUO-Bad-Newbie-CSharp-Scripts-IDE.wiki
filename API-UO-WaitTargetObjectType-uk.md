# UO.WaitTargetObjectType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Готує дві послідовні цілі: заданий об'єкт та знайдений предмет землі.

## Точний синтаксис

```text
UO.WaitTargetObjectType(id:Any, type:Any) -> Unit
UO.WaitTargetObjectType(id:Any, type:Any, color:Any) -> Unit
```

## Параметри

- `id` — Serial/ID об'єкта: Integer, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.
- `type` — Graphic/type другої речі, Integer/hex/найменований type.
- `color` — необов'язковий hue другого предмета; -1 за замовчуванням будь-хто.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- Дозволяє перший serial через GetObject; другий шукає FindType(type,color,1,-1,false). Якщо обидва позитивні, викликає bridge.WaitTargetObject(first,second). Порядок цілей зберігається.
- Якщо хоч одна мета відсутня/непозитивная — повідомлення і CancelNextTarget, обидві цілі ставляться. Гілка не оновлює TicksTarget і не використовує предмет.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. WaitTargetObjectType

Готує дві послідовні цілі: заданий об'єкт та знайдений предмет землі.

Дозволяє перший serial через GetObject; другий шукає FindType(type,color,1,-1,false). Якщо обидва позитивні, викликає bridge.WaitTargetObject(first,second). Порядок цілей зберігається.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `WaitTargetObjectType`.

#### 2. FindType

Дозволяє перший serial через GetObject; другий шукає FindType(type,color,1,-1,false). Якщо обидва позитивні, викликає bridge.WaitTargetObject(first,second). Порядок цілей зберігається.

Якщо хоч одна мета відсутня/непозитивная — повідомлення і CancelNextTarget, обидві цілі ставляться. Гілка не оновлює TicksTarget і не використовує предмет.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `FindType`.

#### 3. WaitTargetObject

Якщо хоч одна мета відсутня/непозитивная — повідомлення і CancelNextTarget, обидві цілі ставляться. Гілка не оновлює TicksTarget і не використовує предмет.

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `WaitTargetObject`.

Якщо хоч одна мета відсутня/непозитивная — повідомлення і CancelNextTarget, обидві цілі ставляться. Гілка не оновлює TicksTarget і не використовує предмет.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Готує дві послідовні цілі: заданий об'єкт та знайдений предмет землі.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Готує дві послідовні цілі: заданий об'єкт та знайдений предмет землі.

    # Готує дві послідовні цілі: заданий об'єкт та знайдений предмет землі.
    UO.WaitTargetObjectType("self", "0x0E21")
End Sub
```

**Пояснення параметрів і виконання:**

- Готує дві послідовні цілі: заданий об'єкт та знайдений предмет землі.

### Явний варіант

```vb
# Явний варіант
#
# Готує дві послідовні цілі: заданий об'єкт та знайдений предмет землі.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Дозволяє перший serial через GetObject; другий шукає FindType(type,color,1,-1,false). Якщо обидва
    # позитивні, викликає bridge.WaitTargetObject(first,second). Порядок цілей зберігається.

    # Дозволяє перший serial через GetObject; другий шукає FindType(type,color,1,-1,false). Якщо обидва позитивні, викликає bridge.WaitTargetObject(first,second). Порядок цілей зберігається.
    UO.WaitTargetObjectType("lasttarget", "0x0E21", -1)
End Sub
```

**Пояснення параметрів і виконання:**

- Дозволяє перший serial через GetObject; другий шукає FindType(type,color,1,-1,false). Якщо обидва позитивні, викликає bridge.WaitTargetObject(first,second). Порядок цілей зберігається.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Готує дві послідовні цілі: заданий об'єкт та знайдений предмет землі.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Якщо хоч одна мета відсутня/непозитивна — повідомлення і CancelNextTarget, обидві цілі не
    # ставляться. Гілка не оновлює TicksTarget і не використовує предмет.

    # Якщо хоч одна мета відсутня/непозитивная — повідомлення і CancelNextTarget, обидві цілі ставляться. Гілка не оновлює TicksTarget і не використовує предмет.
    UO.WaitTargetObjectType("self", "0x0E21", -1)
    UO.Print(UO.Waiting())
    UO.CancelWaitTarget()
End Sub
```

**Пояснення параметрів і виконання:**

- Якщо хоч одна мета відсутня/непозитивная — повідомлення і CancelNextTarget, обидві цілі ставляться. Гілка не оновлює TicksTarget і не використовує предмет.

---

[ru](API-UO-WaitTargetObjectType) · [en](API-UO-WaitTargetObjectType-en) · [uk](API-UO-WaitTargetObjectType-uk) · [de](API-UO-WaitTargetObjectType-de) · [fr](API-UO-WaitTargetObjectType-fr) · [it](API-UO-WaitTargetObjectType-it) · [es](API-UO-WaitTargetObjectType-es) · [zh-tw](API-UO-WaitTargetObjectType-zh-tw) · [ja](API-UO-WaitTargetObjectType-ja) · [ko](API-UO-WaitTargetObjectType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
