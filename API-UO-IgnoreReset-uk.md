# UO.IgnoreReset

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Очищає звичайний список ігнорованих serial.

## Точний синтаксис

```text
UO.IgnoreReset() -> Unit
```

## Параметри

Параметрів немає.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- Bridge.IgnoreReset викликає State.IgnoredSerials.Clear. Видаляє всі serial з цього фільтра, включаючи додані іншим пошуком у спільній bridge-сесії.
- Не очищає іменовані AddIgnoreList, не видаляє об'єкти та не скидає результати FindType.
- У звичайному клієнтському host ці дані стану походять з GetPersistentState менеджера та спільні для скриптів/чату/макросів одного світу/профілю, а не належать одному скрипту. Інший процес або явно окремий InjectionRuntimeState має інший стан. Завантаження/очищення профілю може його замінити; збережені serial потребують перевірки у завантаженому світі.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. IgnoreReset

Очищає звичайний список ігнорованих serial.

Bridge.IgnoreReset викликає State.IgnoredSerials.Clear. Видаляє всі serial з цього фільтра, включаючи додані іншим пошуком у спільній bridge-сесії.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `IgnoreReset`.

#### 2. IgnoreReset

Bridge.IgnoreReset викликає State.IgnoredSerials.Clear. Видаляє всі serial з цього фільтра, включаючи додані іншим пошуком у спільній bridge-сесії.

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `IgnoreReset`.

Не очищає іменовані AddIgnoreList, не видаляє об'єкти та не скидає результати FindType.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Очищає звичайний список ігнорованих serial.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Очищає звичайний список ігнорованих serial.

    # Очищає звичайний список ігнорованих serial.
    UO.IgnoreReset()
End Sub
```

**Пояснення параметрів і виконання:**

- Очищає звичайний список ігнорованих serial.

### Явний варіант

```vb
# Явний варіант
#
# Очищає звичайний список ігнорованих serial.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Bridge.IgnoreReset викликає State.IgnoredSerials.Clear. Видаляє всі serial з цього фільтра,
    # включаючи додані іншим пошуком у загальній bridge-сесії.

    # Bridge.IgnoreReset викликає State.IgnoredSerials.Clear. Видаляє всі serial з цього фільтра, включаючи додані іншим пошуком у спільній bridge-сесії.
    UO.Print(UO.GetIgnoreList())
    UO.IgnoreReset()
End Sub
```

**Пояснення параметрів і виконання:**

- Bridge.IgnoreReset викликає State.IgnoredSerials.Clear. Видаляє всі serial з цього фільтра, включаючи додані іншим пошуком у спільній bridge-сесії.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Очищає звичайний список ігнорованих serial.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Не очищає іменовані AddIgnoreList, не видаляє об'єкти та не скидає результати FindType.

    # Не очищає іменовані AddIgnoreList, не видаляє об'єкти та не скидає результати FindType.
    UO.Ignore("lasttarget")
    UO.IgnoreReset()
    UO.Print(UO.GetIgnoreList())
End Sub
```

**Пояснення параметрів і виконання:**

- Не очищає іменовані AddIgnoreList, не видаляє об'єкти та не скидає результати FindType.

---

[ru](API-UO-IgnoreReset) · [en](API-UO-IgnoreReset-en) · [uk](API-UO-IgnoreReset-uk) · [de](API-UO-IgnoreReset-de) · [fr](API-UO-IgnoreReset-fr) · [it](API-UO-IgnoreReset-it) · [es](API-UO-IgnoreReset-es) · [zh-tw](API-UO-IgnoreReset-zh-tw) · [ja](API-UO-IgnoreReset-ja) · [ko](API-UO-IgnoreReset-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
