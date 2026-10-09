# UO.PartyMembersList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Bridge фільтрує непусті записи Party.Members і зберігає їх serial у порядку списку.

## Точний синтаксис

```text
UO.PartyMembersList() -> Any
```

## Параметри

Параметрів немає.

## Повертає

Array Integer serial учасників з локального Party.Members. Порожні записи/Serial=0 виключаються. Масив може бути порожнім.

## Поведінка

- Bridge фільтрує непусті записи Party.Members і зберігає їх serial у порядку списку. Виклик не оновлює групу з сервера та не запрошує учасників.
- Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

Bridge фільтрує непусті записи Party.Members і зберігає їх serial у порядку списку.

Bridge фільтрує непусті записи Party.Members і зберігає їх serial у порядку списку. Виклик не оновлює групу з сервера та не запрошує учасників.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. PartyMembersList

Bridge фільтрує непусті записи Party.Members і зберігає їх serial у порядку списку. Виклик не оновлює групу з сервера та не запрошує учасників.

Array Integer serial учасників з локального Party.Members. Порожні записи/Serial=0 виключаються. Масив може бути порожнім.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `PartyMembersList`.

Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Bridge фільтрує непусті записи Party.Members і зберігає їх serial у порядку списку.
#
# Array Integer serial учасників з локального Party.Members. Порожні записи/Serial=0
# виключаються. Масив може бути порожнім.

Sub Main()
    # Bridge фільтрує непусті записи Party.Members і зберігає їх serial у порядку списку.

    # Bridge фільтрує непусті записи Party.Members і зберігає їх serial у порядку списку.
    Dim members = UO.PartyMembersList()
    UO.Print(UO.GetArrayLength(members))
End Sub
```

**Пояснення параметрів і виконання:**

- Bridge фільтрує непусті записи Party.Members і зберігає їх serial у порядку списку.

### Явний варіант

```vb
# Явний варіант
#
# Bridge фільтрує непусті записи Party.Members і зберігає їх serial у порядку списку.
#
# Array Integer serial учасників з локального Party.Members. Порожні записи/Serial=0
# виключаються. Масив може бути порожнім.

Sub Main()
    # Bridge фільтрує непусті записи Party.Members і зберігає їх serial у порядку списку. Виклик
    # не оновлює групу з сервера та не запрошує учасників.

    # Bridge фільтрує непусті записи Party.Members і зберігає їх serial у порядку списку. Виклик не оновлює групу з сервера та не запрошує учасників.
    Dim members = UO.PartyMembersList()
    If UO.GetArrayLength(members) > 0 Then
        UO.Print(Hex(members[0]))
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Bridge фільтрує непусті записи Party.Members і зберігає їх serial у порядку списку. Виклик не оновлює групу з сервера та не запрошує учасників.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Bridge фільтрує непусті записи Party.Members і зберігає їх serial у порядку списку.
#
# Array Integer serial учасників з локального Party.Members. Порожні записи/Serial=0
# виключаються. Масив може бути порожнім.

Sub Main()
    # Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі
    # Читання можуть бачити різні стани.

    # Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.
    Dim before = UO.PartyMembersList()
    UO.Wait(500)
    Dim after = UO.PartyMembersList()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**Пояснення параметрів і виконання:**

- Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.

---

[ru](API-UO-PartyMembersList) · [en](API-UO-PartyMembersList-en) · [uk](API-UO-PartyMembersList-uk) · [de](API-UO-PartyMembersList-de) · [fr](API-UO-PartyMembersList-fr) · [it](API-UO-PartyMembersList-it) · [es](API-UO-PartyMembersList-es) · [zh-tw](API-UO-PartyMembersList-zh-tw) · [ja](API-UO-PartyMembersList-ja) · [ko](API-UO-PartyMembersList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
