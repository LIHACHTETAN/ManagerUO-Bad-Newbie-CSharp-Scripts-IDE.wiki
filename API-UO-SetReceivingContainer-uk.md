# UO.SetReceivingContainer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Задає контейнер для майбутнього Grab.

## Точний синтаксис

```text
UO.SetReceivingContainer() -> Unit
UO.SetReceivingContainer(id:Integer) -> Unit
UO.SetReceivingContainer(id:String) -> Unit
```

## Параметри

- `id` — Необов'язковий serial/аліас. "my"/"backpack" – поточний рюкзак. Позитивний ID зберігається без перевірки існування; 0/негативний/ні аргументу очищає налаштування.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- Рядок дозволяється GetObject, крім спеціальних my/backpack. Bridge.SetReceivingContainer надає State.ReceivingContainer. Перенесення предмета цим викликом не виконується.
- Після чищення Grab без явного призначення використовує рюкзак. Позитивний ID сам не підтверджує, що контейнер завантажений або доступний серверу.
- У звичайному клієнтському host ці дані стану походять з GetPersistentState менеджера та спільні для скриптів/чату/макросів одного світу/профілю, а не належать одному скрипту. Інший процес або явно окремий InjectionRuntimeState має інший стан. Завантаження/очищення профілю може його замінити; збережені serial потребують перевірки у завантаженому світі.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. SetReceivingContainer

Задає контейнер для майбутнього Grab.

Рядок дозволяється GetObject, крім спеціальних my/backpack. Bridge.SetReceivingContainer надає State.ReceivingContainer. Перенесення предмета цим викликом не виконується.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `SetReceivingContainer`.

#### 2. SetReceivingContainer

Рядок дозволяється GetObject, крім спеціальних my/backpack. Bridge.SetReceivingContainer надає State.ReceivingContainer. Перенесення предмета цим викликом не виконується.

Після чищення Grab без явного призначення використовує рюкзак. Позитивний ID сам не підтверджує, що контейнер завантажений або доступний серверу.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `SetReceivingContainer`.

#### 3. UnsetReceivingContainer

Після чищення Grab без явного призначення використовує рюкзак. Позитивний ID сам не підтверджує, що контейнер завантажений або доступний серверу.

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `UnsetReceivingContainer`.

Після чищення Grab без явного призначення використовує рюкзак. Позитивний ID сам не підтверджує, що контейнер завантажений або доступний серверу.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Задає контейнер для майбутнього Grab.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Задає контейнер для майбутнього Grab.

    # Задає контейнер для майбутнього Grab.
    UO.SetReceivingContainer("backpack")
End Sub
```

**Пояснення параметрів і виконання:**

- Задає контейнер для майбутнього Grab.

### Явний варіант

```vb
# Явний варіант
#
# Задає контейнер для майбутнього Grab.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Рядок дозволяється GetObject, крім спеціальних my/backpack. Bridge.SetReceivingContainer
    # надає State.ReceivingContainer. Перенесення предмета цим викликом не виконується.

    # Рядок дозволяється GetObject, крім спеціальних my/backpack. Bridge.SetReceivingContainer надає State.ReceivingContainer. Перенесення предмета цим викликом не виконується.
    UO.SetReceivingContainer()
End Sub
```

**Пояснення параметрів і виконання:**

- Рядок дозволяється GetObject, крім спеціальних my/backpack. Bridge.SetReceivingContainer надає State.ReceivingContainer. Перенесення предмета цим викликом не виконується.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Задає контейнер для майбутнього Grab.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Після чищення Grab без явного призначення використовує рюкзак. Позитивний ID сам по собі не
    # підтверджує, що контейнер завантажений або доступний для сервера.

    # Після чищення Grab без явного призначення використовує рюкзак. Позитивний ID сам не підтверджує, що контейнер завантажений або доступний серверу.
    Dim bag = UO.GetSerial("lastcontainer")
    If UO.IsContainer(bag) Then
        UO.SetReceivingContainer(bag)
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Після чищення Grab без явного призначення використовує рюкзак. Позитивний ID сам не підтверджує, що контейнер завантажений або доступний серверу.

---

[ru](API-UO-SetReceivingContainer) · [en](API-UO-SetReceivingContainer-en) · [uk](API-UO-SetReceivingContainer-uk) · [de](API-UO-SetReceivingContainer-de) · [fr](API-UO-SetReceivingContainer-fr) · [it](API-UO-SetReceivingContainer-it) · [es](API-UO-SetReceivingContainer-es) · [zh-tw](API-UO-SetReceivingContainer-zh-tw) · [ja](API-UO-SetReceivingContainer-ja) · [ko](API-UO-SetReceivingContainer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
