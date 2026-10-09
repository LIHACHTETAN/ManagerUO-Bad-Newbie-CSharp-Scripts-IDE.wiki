# UO.InfoColor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Друкує відомий hue об'єкт.

## Точний синтаксис

```text
UO.InfoColor() -> Unit
UO.InfoColor(object:Any) -> Unit
```

## Параметри

- `object` — Необов'язковий serial/аліас. Без аргументу – bridge.LastTarget, не self.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- ExecuteLegacyManualAlias читає bridge.GetColor, форматує 0x із X4 і виводить через SystemMessage. Для значення Integer використовуйте GetColor; результат цієї команди не повертає hue.
- Читається локальний колір; невідомий об'єкт дає значення GetColor за правилами bridge (зазвичай 0). Нульовий hue сам собою не доводить відсутність об'єкта.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteLegacyManualAlias

Друкує відомий hue об'єкт.

ExecuteLegacyManualAlias читає bridge.GetColor, форматує 0x із X4 і виводить через SystemMessage. Для значення Integer використовуйте GetColor; результат цієї команди не повертає hue.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteLegacyManualAlias`.

#### 2. GetColor

ExecuteLegacyManualAlias читає bridge.GetColor, форматує 0x із X4 і виводить через SystemMessage. Для значення Integer використовуйте GetColor; результат цієї команди не повертає hue.

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetColor`.

Читається локальний колір; невідомий об'єкт дає значення GetColor за правилами bridge (зазвичай 0). Нульовий hue сам собою не доводить відсутність об'єкта.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Друкує відомий hue об'єкт.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Друкує відомий hue об'єкт.

    # Друкує відомий hue об'єкт.
    UO.InfoColor()
End Sub
```

**Пояснення параметрів і виконання:**

- Друкує відомий hue об'єкт.

### Явний варіант

```vb
# Явний варіант
#
# Друкує відомий hue об'єкт.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # ExecuteLegacyManualAlias читає bridge.GetColor, форматує 0x з X4 і виводить через
    # SystemMessage. Для значення Integer використовуйте GetColor; результат цієї команди не повертає
    # hue.

    # ExecuteLegacyManualAlias читає bridge.GetColor, форматує 0x із X4 і виводить через SystemMessage. Для значення Integer використовуйте GetColor; результат цієї команди не повертає hue.
    UO.InfoColor("self")
End Sub
```

**Пояснення параметрів і виконання:**

- ExecuteLegacyManualAlias читає bridge.GetColor, форматує 0x із X4 і виводить через SystemMessage. Для значення Integer використовуйте GetColor; результат цієї команди не повертає hue.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Друкує відомий hue об'єкт.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Читається локальний колір; невідомий об'єкт дає значення GetColor за правилами bridge (зазвичай
    # 0). Нульовий hue сам собою не доводить відсутність об'єкта.

    # Читається локальний колір; невідомий об'єкт дає значення GetColor за правилами bridge (зазвичай 0). Нульовий hue сам собою не доводить відсутність об'єкта.
    If UO.Exists("lasttarget") Then
        UO.InfoColor("lasttarget")
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Читається локальний колір; невідомий об'єкт дає значення GetColor за правилами bridge (зазвичай 0). Нульовий hue сам собою не доводить відсутність об'єкта.

---

[ru](API-UO-InfoColor) · [en](API-UO-InfoColor-en) · [uk](API-UO-InfoColor-uk) · [de](API-UO-InfoColor-de) · [fr](API-UO-InfoColor-fr) · [it](API-UO-InfoColor-it) · [es](API-UO-InfoColor-es) · [zh-tw](API-UO-InfoColor-zh-tw) · [ja](API-UO-InfoColor-ja) · [ko](API-UO-InfoColor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
