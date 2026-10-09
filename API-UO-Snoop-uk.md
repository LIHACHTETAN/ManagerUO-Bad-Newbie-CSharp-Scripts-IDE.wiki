# UO.Snoop

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Використовує контейнер/об'єкт, зазвичай запитуючи його відкриття.

## Точний синтаксис

```text
UO.Snoop() -> Unit
UO.Snoop(container:Any) -> Unit
```

## Параметри

- `container` — Необов'язковий serial/аліас. Типово bridge.LastTarget. Команда не перевіряє IsContainer або приладдя.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- ExecuteLegacyManualAlias викликає bridge.UseObject(Arg(0,bridge.LastTarget)). Це звичайний double-click запит, а не окремий клієнтський алгоритм досвіду Snooping.
- Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteLegacyManualAlias

Використовує контейнер/об'єкт, зазвичай запитуючи його відкриття.

ExecuteLegacyManualAlias викликає bridge.UseObject(Arg(0,bridge.LastTarget)). Це звичайний double-click запит, а не окремий клієнтський алгоритм досвіду Snooping.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteLegacyManualAlias`.

#### 2. UseObject

ExecuteLegacyManualAlias викликає bridge.UseObject(Arg(0,bridge.LastTarget)). Це звичайний double-click запит, а не окремий клієнтський алгоритм досвіду Snooping.

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `UseObject`.

Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Використовує контейнер/об'єкт, зазвичай запитуючи його відкриття.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Використовує контейнер/об'єкт, зазвичай запитуючи його відкриття.

    # Використовує контейнер/об'єкт, зазвичай запитуючи його відкриття.
    UO.Snoop()
End Sub
```

**Пояснення параметрів і виконання:**

- Використовує контейнер/об'єкт, зазвичай запитуючи його відкриття.

### Явний варіант

```vb
# Явний варіант
#
# Використовує контейнер/об'єкт, зазвичай запитуючи його відкриття.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # ExecuteLegacyManualAlias викликає bridge.UseObject(Arg(0,bridge.LastTarget)). Це звичайний
    # double-click запит, а не окремий клієнтський алгоритм навички Snooping.

    # ExecuteLegacyManualAlias викликає bridge.UseObject(Arg(0,bridge.LastTarget)). Це звичайний double-click запит, а не окремий клієнтський алгоритм досвіду Snooping.
    If UO.IsContainer("lasttarget") Then
        UO.Snoop("lasttarget")
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- ExecuteLegacyManualAlias викликає bridge.UseObject(Arg(0,bridge.LastTarget)). Це звичайний double-click запит, а не окремий клієнтський алгоритм досвіду Snooping.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Використовує контейнер/об'єкт, зазвичай запитуючи його відкриття.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування
    # підтвердження немає.

    # Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.Snoop(id)
        UO.Wait(500)
        UO.Print(UO.GetContent(id))
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.

---

[ru](API-UO-Snoop) · [en](API-UO-Snoop-en) · [uk](API-UO-Snoop-uk) · [de](API-UO-Snoop-de) · [fr](API-UO-Snoop-fr) · [it](API-UO-Snoop-it) · [es](API-UO-Snoop-es) · [zh-tw](API-UO-Snoop-zh-tw) · [ja](API-UO-Snoop-ja) · [ko](API-UO-Snoop-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
