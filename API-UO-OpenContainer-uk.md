# UO.OpenContainer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Запитує відкриття контейнера.

## Точний синтаксис

```text
UO.OpenContainer(id:Any) -> Unit
UO.OpenContainer(id:Any, timeout:Any) -> Unit
```

## Параметри

- `id` — Serial/ID об'єкта: Integer, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.
- `timeout` — Необов'язковий Integer, мілісекунди; за замовчуванням 0. Негативне значення не додає очікування.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- Bridge.OpenContainer викликає UseObject(id), потім Wait(timeout), тільки якщо timeout>0. Пауза фіксована; наявність/вміст контейнера не перевіряється.
- Без паузи timeout немає. Не слід вважати закінчення паузи доказом відкриття або повного завантаження вмісту.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. OpenContainer

Запитує відкриття контейнера.

Bridge.OpenContainer викликає UseObject(id), потім Wait(timeout), тільки якщо timeout>0. Пауза фіксована; наявність/вміст контейнера не перевіряється.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `OpenContainer`.

#### 2. OpenContainer

Bridge.OpenContainer викликає UseObject(id), потім Wait(timeout), тільки якщо timeout>0. Пауза фіксована; наявність/вміст контейнера не перевіряється.

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `OpenContainer`.

Без паузи timeout немає. Не слід вважати закінчення паузи доказом відкриття або повного завантаження вмісту.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Запитує відкриття контейнера.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Запитує відкриття контейнера.

    # Запитує відкриття контейнера.
    UO.OpenContainer("lasttarget")
End Sub
```

**Пояснення параметрів і виконання:**

- Запитує відкриття контейнера.

### Явний варіант

```vb
# Явний варіант
#
# Запитує відкриття контейнера.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Bridge.OpenContainer викликає UseObject(id), потім Wait(timeout), тільки якщо timeout>0. Пауза
    # фіксована; наявність/вміст контейнера не перевіряється.

    # Bridge.OpenContainer викликає UseObject(id), потім Wait(timeout), тільки якщо timeout>0. Пауза фіксована; наявність/вміст контейнера не перевіряється.
    If UO.Exists("lasttarget") Then
        UO.OpenContainer("lasttarget", 1000)
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Bridge.OpenContainer викликає UseObject(id), потім Wait(timeout), тільки якщо timeout>0. Пауза фіксована; наявність/вміст контейнера не перевіряється.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Запитує відкриття контейнера.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Без паузи timeout немає. Не слід вважати закінчення паузи доказом відкриття чи повної
    # завантаження вмісту.

    # Без паузи timeout немає. Не слід вважати закінчення паузи доказом відкриття або повного завантаження вмісту.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.OpenContainer(id, 1000)
        UO.Print(UO.GetName(id))
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Без паузи timeout немає. Не слід вважати закінчення паузи доказом відкриття або повного завантаження вмісту.

---

[ru](API-UO-OpenContainer) · [en](API-UO-OpenContainer-en) · [uk](API-UO-OpenContainer-uk) · [de](API-UO-OpenContainer-de) · [fr](API-UO-OpenContainer-fr) · [it](API-UO-OpenContainer-it) · [es](API-UO-OpenContainer-es) · [zh-tw](API-UO-OpenContainer-zh-tw) · [ja](API-UO-OpenContainer-ja) · [ko](API-UO-OpenContainer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
