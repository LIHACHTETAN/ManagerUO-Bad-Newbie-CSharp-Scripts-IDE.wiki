# UO.UnsetReceivingContainer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Очищає збережений контейнер прийому.

## Точний синтаксис

```text
UO.UnsetReceivingContainer() -> Unit
```

## Параметри

Параметрів немає.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- UnsetReceivingContainer надає ReceivingContainer=0. Наступний Grab без певного призначення використовує рюкзак. Предмети не переносяться.
- Змінює або показує лише вказані локальні дані. Серверного підтвердження цієї команди немає.
- У звичайному клієнтському host ці дані стану походять з GetPersistentState менеджера та спільні для скриптів/чату/макросів одного світу/профілю, а не належать одному скрипту. Інший процес або явно окремий InjectionRuntimeState має інший стан. Завантаження/очищення профілю може його замінити; збережені serial потребують перевірки у завантаженому світі.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. UnsetReceivingContainer

Очищає збережений контейнер прийому.

UnsetReceivingContainer надає ReceivingContainer=0. Наступний Grab без певного призначення використовує рюкзак. Предмети не переносяться.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `UnsetReceivingContainer`.

#### 2. UnsetReceivingContainer

UnsetReceivingContainer надає ReceivingContainer=0. Наступний Grab без певного призначення використовує рюкзак. Предмети не переносяться.

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `UnsetReceivingContainer`.

Змінює або показує лише вказані локальні дані. Серверного підтвердження цієї команди немає.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Очищає збережений контейнер прийому.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Очищає збережений контейнер прийому.

    # Очищає збережений контейнер прийому.
    UO.UnsetReceivingContainer()
End Sub
```

**Пояснення параметрів і виконання:**

- Очищає збережений контейнер прийому.

### Явний варіант

```vb
# Явний варіант
#
# Очищає збережений контейнер прийому.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # UnsetReceivingContainer надає ReceivingContainer=0. Наступний Grab без явного
    # призначення використовує рюкзак. Предмети не переносяться.

    # UnsetReceivingContainer надає ReceivingContainer=0. Наступний Grab без певного призначення використовує рюкзак. Предмети не переносяться.
    UO.SetReceivingContainer("backpack")
    UO.UnsetReceivingContainer()
End Sub
```

**Пояснення параметрів і виконання:**

- UnsetReceivingContainer надає ReceivingContainer=0. Наступний Grab без певного призначення використовує рюкзак. Предмети не переносяться.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Очищає збережений контейнер прийому.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Змінює або показує лише вказані локальні дані. Серверного підтвердження у цієї
    # команди немає.

    # Змінює або показує лише вказані локальні дані. Серверного підтвердження цієї команди немає.
    UO.UnsetReceivingContainer()
    UO.Print(UO.Backpack())
End Sub
```

**Пояснення параметрів і виконання:**

- Змінює або показує лише вказані локальні дані. Серверного підтвердження цієї команди немає.

---

[ru](API-UO-UnsetReceivingContainer) · [en](API-UO-UnsetReceivingContainer-en) · [uk](API-UO-UnsetReceivingContainer-uk) · [de](API-UO-UnsetReceivingContainer-de) · [fr](API-UO-UnsetReceivingContainer-fr) · [it](API-UO-UnsetReceivingContainer-it) · [es](API-UO-UnsetReceivingContainer-es) · [zh-tw](API-UO-UnsetReceivingContainer-zh-tw) · [ja](API-UO-UnsetReceivingContainer-ja) · [ko](API-UO-UnsetReceivingContainer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
