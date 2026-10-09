# UO.SetEasyUO

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Записує рядкове значення Windows registry EasyUO.

## Точний синтаксис

```text
UO.SetEasyUO(number:Any, value:Any) -> Unit
```

## Параметри

- `number` — Integer номер значення форматується decimal без *-префікса.
- `value` — Текст через ToString; зберігається як переданий.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- На Windows відкриває/створює HKCU\Software\EasyUO з правом запису, SetValue(decimalNumber,value,RegistryValueKind.String). На інших ОС виводить повідомлення та не записує.
- Це зовнішній постійний запис у registry поточного користувача, не scoped global runtime та не ігровий serial. Помилки доступу до registry не приховуються цією функцією.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. SetEasyUO

Записує рядкове значення Windows registry EasyUO.

На Windows відкриває/створює HKCU\Software\EasyUO з правом запису, SetValue(decimalNumber,value,RegistryValueKind.String). На інших ОС виводить повідомлення та не записує.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `SetEasyUO`.

#### 2. SetEasyUO

На Windows відкриває/створює HKCU\Software\EasyUO з правом запису, SetValue(decimalNumber,value,RegistryValueKind.String). На інших ОС виводить повідомлення та не записує.

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `SetEasyUO`.

Це зовнішній постійний запис у registry поточного користувача, не scoped global runtime та не ігровий serial. Помилки доступу до registry не приховуються цією функцією.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Записує рядкове значення Windows registry EasyUO.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Записує рядкове значення Windows registry EasyUO.

    # Записує рядкове значення Windows registry EasyUO.
    UO.SetEasyUO(9001, "manual-example")
End Sub
```

**Пояснення параметрів і виконання:**

- Записує рядкове значення Windows registry EasyUO.

### Явний варіант

```vb
# Явний варіант
#
# Записує рядкове значення Windows registry EasyUO.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # На Windows відкриває/створює HKCU\Software\EasyUO з правом запису,
    # SetValue (decimalNumber, value, RegistryValueKind.String). На інших ОС виводить повідомлення і не
    # записує.

    # На Windows відкриває/створює HKCU\Software\EasyUO з правом запису, SetValue(decimalNumber,value,RegistryValueKind.String). На інших ОС виводить повідомлення та не записує.
    UO.SetEasyUO(9001, "")
End Sub
```

**Пояснення параметрів і виконання:**

- На Windows відкриває/створює HKCU\Software\EasyUO з правом запису, SetValue(decimalNumber,value,RegistryValueKind.String). На інших ОС виводить повідомлення та не записує.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Записує рядкове значення Windows registry EasyUO.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Це зовнішній постійний запис в registry поточного користувача, не scoped global runtime і не
    # ігровий serial. Помилки доступу до registry не приховуються цією функцією.

    # Це зовнішній постійний запис у registry поточного користувача, не scoped global runtime та не ігровий serial. Помилки доступу до registry не приховуються цією функцією.
    UO.SetEasyUO(9001, "manual-example")
    UO.Print(UO.GetEasyUO(9001))
End Sub
```

**Пояснення параметрів і виконання:**

- Це зовнішній постійний запис у registry поточного користувача, не scoped global runtime та не ігровий serial. Помилки доступу до registry не приховуються цією функцією.

---

[ru](API-UO-SetEasyUO) · [en](API-UO-SetEasyUO-en) · [uk](API-UO-SetEasyUO-uk) · [de](API-UO-SetEasyUO-de) · [fr](API-UO-SetEasyUO-fr) · [it](API-UO-SetEasyUO-it) · [es](API-UO-SetEasyUO-es) · [zh-tw](API-UO-SetEasyUO-zh-tw) · [ja](API-UO-SetEasyUO-ja) · [ko](API-UO-SetEasyUO-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
