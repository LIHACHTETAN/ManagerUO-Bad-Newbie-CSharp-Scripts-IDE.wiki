# UO.ReceiveObjectName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Запитує ім'я об'єкта single-click запитом.

## Точний синтаксис

```text
UO.ReceiveObjectName(id:Any) -> Unit
UO.ReceiveObjectName(id:Any, timeout:Any) -> Unit
```

## Параметри

- `id` — Serial/ID об'єкта: Integer, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.
- `timeout` — Необов'язковий Integer, мілісекунди; за замовчуванням 0. Негативне значення не додає очікування.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- Bridge.ReceiveObjectName викликає Click(id), потім чекає до max(0,timeout), поки GetName(id) порожньо; паузи не більше 25 ms. Вже відоме ім'я завершує очікування одразу.
- Без timeout виконується лише Click. Ім'я, що повертається, немає: прочитайте GetName окремо; Закінчення очікування може означати timeout.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ReceiveObjectName

Запитує ім'я об'єкта single-click запитом.

Bridge.ReceiveObjectName викликає Click(id), потім чекає до max(0,timeout), поки GetName(id) порожньо; паузи не більше 25 ms. Вже відоме ім'я завершує очікування одразу.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ReceiveObjectName`.

#### 2. ReceiveObjectName

Bridge.ReceiveObjectName викликає Click(id), потім чекає до max(0,timeout), поки GetName(id) порожньо; паузи не більше 25 ms. Вже відоме ім'я завершує очікування одразу.

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `ReceiveObjectName`.

Без timeout виконується лише Click. Ім'я, що повертається, немає: прочитайте GetName окремо; Закінчення очікування може означати timeout.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Запитує ім'я об'єкта single-click запитом.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Запитує ім'я об'єкта single-click запитом.

    # Запитує ім'я об'єкта single-click запитом.
    UO.ReceiveObjectName("lasttarget")
End Sub
```

**Пояснення параметрів і виконання:**

- Запитує ім'я об'єкта single-click запитом.

### Явний варіант

```vb
# Явний варіант
#
# Запитує ім'я об'єкта single-click запитом.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Bridge.ReceiveObjectName викликає Click(id), потім чекає до max(0,timeout), поки GetName(id)
    # порожньо; паузи не більше 25 ms. Вже відоме ім'я завершує очікування одразу.

    # Bridge.ReceiveObjectName викликає Click(id), потім чекає до max(0,timeout), поки GetName(id) порожньо; паузи не більше 25 ms. Вже відоме ім'я завершує очікування одразу.
    If UO.Exists("lasttarget") Then
        UO.ReceiveObjectName("lasttarget", 1000)
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Bridge.ReceiveObjectName викликає Click(id), потім чекає до max(0,timeout), поки GetName(id) порожньо; паузи не більше 25 ms. Вже відоме ім'я завершує очікування одразу.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Запитує ім'я об'єкта single-click запитом.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Без timeout виконується лише Click. Ім'я, що повертається, немає: прочитайте GetName окремо;
    # Закінчення очікування може означати timeout.

    # Без timeout виконується лише Click. Ім'я, що повертається, немає: прочитайте GetName окремо; Закінчення очікування може означати timeout.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.ReceiveObjectName(id, 1000)
        UO.Print(UO.GetName(id))
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Без timeout виконується лише Click. Ім'я, що повертається, немає: прочитайте GetName окремо; Закінчення очікування може означати timeout.

---

[ru](API-UO-ReceiveObjectName) · [en](API-UO-ReceiveObjectName-en) · [uk](API-UO-ReceiveObjectName-uk) · [de](API-UO-ReceiveObjectName-de) · [fr](API-UO-ReceiveObjectName-fr) · [it](API-UO-ReceiveObjectName-it) · [es](API-UO-ReceiveObjectName-es) · [zh-tw](API-UO-ReceiveObjectName-zh-tw) · [ja](API-UO-ReceiveObjectName-ja) · [ko](API-UO-ReceiveObjectName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
