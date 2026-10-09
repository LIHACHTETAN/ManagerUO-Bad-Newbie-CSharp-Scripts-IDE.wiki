# UO.GlobalChatLeaveChannel

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Запитує вихід із каналу глобального чату.

## Точний синтаксис

```text
UO.GlobalChatLeaveChannel() -> Unit
```

## Параметри

Параметрів немає.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- GlobalChatLeave відправляє Send_ChatLeaveChannelCommand. Локальна назва каналу зміниться після обробки даних чату.
- У прикладах WAIT задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

Запитує вихід із каналу глобального чату.

GlobalChatLeave відправляє Send_ChatLeaveChannelCommand. Локальна назва каналу зміниться після обробки даних чату.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. GlobalChatLeave

GlobalChatLeave відправляє Send_ChatLeaveChannelCommand. Локальна назва каналу зміниться після обробки даних чату.

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GlobalChatLeave`.

У прикладах WAIT задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Запитує вихід із каналу глобального чату.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Запитує вихід із каналу глобального чату.

    # Запитує вихід із каналу глобального чату.
    UO.GlobalChatLeaveChannel()
End Sub
```

**Пояснення параметрів і виконання:**

- Запитує вихід із каналу глобального чату.

### Явний варіант

```vb
# Явний варіант
#
# Запитує вихід із каналу глобального чату.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # GlobalChatLeave відправляє Send_ChatLeaveChannelCommand. Локальне ім'я каналу зміниться після
    # обробки даних чату.

    # GlobalChatLeave відправляє Send_ChatLeaveChannelCommand. Локальна назва каналу зміниться після обробки даних чату.
    UO.Print(UO.GlobalChatActiveChannel())
    UO.GlobalChatLeaveChannel()
End Sub
```

**Пояснення параметрів і виконання:**

- GlobalChatLeave відправляє Send_ChatLeaveChannelCommand. Локальна назва каналу зміниться після обробки даних чату.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Запитує вихід із каналу глобального чату.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # У прикладах WAIT задає лише паузу скрипта; закінчення паузи не доводить виконання запиту
    # сервером.

    # У прикладах WAIT задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.
    UO.GlobalChatLeaveChannel()
    UO.Wait(500)
    UO.Print(UO.GlobalChatActiveChannel())
End Sub
```

**Пояснення параметрів і виконання:**

- У прикладах WAIT задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.

---

[ru](API-UO-GlobalChatLeaveChannel) · [en](API-UO-GlobalChatLeaveChannel-en) · [uk](API-UO-GlobalChatLeaveChannel-uk) · [de](API-UO-GlobalChatLeaveChannel-de) · [fr](API-UO-GlobalChatLeaveChannel-fr) · [it](API-UO-GlobalChatLeaveChannel-it) · [es](API-UO-GlobalChatLeaveChannel-es) · [zh-tw](API-UO-GlobalChatLeaveChannel-zh-tw) · [ja](API-UO-GlobalChatLeaveChannel-ja) · [ko](API-UO-GlobalChatLeaveChannel-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
