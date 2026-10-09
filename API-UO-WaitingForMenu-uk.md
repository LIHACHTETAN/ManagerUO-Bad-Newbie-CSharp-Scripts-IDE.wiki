# UO.WaitingForMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Обмежено чекає необхідну кількість появи server menu.

## Точний синтаксис

```text
UO.WaitingForMenu(delay:Any) -> Integer
UO.WaitingForMenu(delay:Any, menuCount:Any) -> Integer
UO.WaitingForMenu(delay:Any, menuCount:Any, blockMenu:Any) -> Integer
UO.WaitingForMenu(delay:Any, menuCount:Any, blockMenu:Any, menuName:Any) -> Integer
UO.WaitingForMenu(delayValue:Any, menuCountValue:Any, blockMenuValue:Any, menuNameValue:Any, skillOrSerial:Any) -> Integer
```

## Параметри

- `delay` — Integer timeout в мілісекундах, негативний стає 0. Навіть за 0 виконується одна перевірка.
- `delayValue` — Integer timeout в мілісекундах, негативний стає 0. Навіть за 0 виконується одна перевірка.
- `menuCount` — Необов'язкова кількість появ, мінімум 1; за замовчуванням 1. Це не кількість пунктів меню.
- `menuCountValue` — Необов'язкова кількість появ, мінімум 1; за замовчуванням 1. Це не кількість пунктів меню.
- `blockMenu` — Необов'язкове ненульове число закриває menu, коли умова досягнута; 0 залишає його.
- `blockMenuValue` — Необов'язкове ненульове число закриває menu, коли умова досягнута; 0 залишає його.
- `menuName` — Необов'язковий точний заголовок з урахуванням регістру; порожній допускає будь-хто.
- `menuNameValue` — Необов'язковий точний заголовок з урахуванням регістру; порожній допускає будь-хто.
- `skillOrSerial` — Необов'язковий останній аргумент: TriggerWaitAction може спочатку використовувати навичку на ім'я або об'єкт по serial. За замовчуванням 0 без дії.

## Повертає

Integer Boolean: 1 - помічені мінімум menuCount різних появ і останнє має необхідний заголовок; 0 - timeout. Існуюче меню може зараховуватися відразу.

## Поведінка

- Після TriggerWaitAction читає GetLastMenuIdentity; нове identity підвищує лічильник. Порожнє identity скидає пам'ять попереднього, тому те саме меню після закриття/перевідкриття може знову зарахуватися.
- Кордон count перевіряється лише за нового identity. При збігу та blockMenu закриває menu. Між перевірками Wait до 25 ms; заголовок перевіряється Ordinal, не substring.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. WaitingForMenu

Обмежено чекає необхідну кількість появи server menu.

Після TriggerWaitAction читає GetLastMenuIdentity; нове identity підвищує лічильник. Порожнє identity скидає пам'ять попереднього, тому те саме меню після закриття/перевідкриття може знову зарахуватися.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `WaitingForMenu`.

#### 2. TriggerWaitAction

Після TriggerWaitAction читає GetLastMenuIdentity; нове identity підвищує лічильник. Порожнє identity скидає пам'ять попереднього, тому те саме меню після закриття/перевідкриття може знову зарахуватися.

Кордон count перевіряється лише за нового identity. При збігу та blockMenu закриває menu. Між перевірками Wait до 25 ms; заголовок перевіряється Ordinal, не substring.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `TriggerWaitAction`.

#### 3. GetLastMenuIdentity

Кордон count перевіряється лише за нового identity. При збігу та blockMenu закриває menu. Між перевірками Wait до 25 ms; заголовок перевіряється Ordinal, не substring.

Кордон count перевіряється лише за нового identity. При збігу та blockMenu закриває menu. Між перевірками Wait до 25 ms; заголовок перевіряється Ordinal, не substring.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetLastMenuIdentity`.

#### 4. GetLastMenuCaption

Кордон count перевіряється лише за нового identity. При збігу та blockMenu закриває menu. Між перевірками Wait до 25 ms; заголовок перевіряється Ordinal, не substring.

Integer Boolean: 1 - помічені мінімум menuCount різних появ і останнє має необхідний заголовок; 0 - timeout. Існуюче меню може зараховуватися відразу.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetLastMenuCaption`.

Кордон count перевіряється лише за нового identity. При збігу та blockMenu закриває menu. Між перевірками Wait до 25 ms; заголовок перевіряється Ordinal, не substring.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Обмежено чекає необхідну кількість появи server menu.
#
# Integer Boolean: 1 - помічені мінімум menuCount різних появ і останнє має потрібний
# заголовок; 0 - timeout. Існуюче меню може зараховуватися відразу.

Sub Main()
    # Обмежено чекає необхідну кількість появи server menu.

    # Обмежено чекає необхідну кількість появи server menu.
    UO.Print(UO.WaitingForMenu(3000))
End Sub
```

**Пояснення параметрів і виконання:**

- Обмежено чекає необхідну кількість появи server menu.

### Явний варіант

```vb
# Явний варіант
#
# Обмежено чекає необхідну кількість появи server menu.
#
# Integer Boolean: 1 - помічені мінімум menuCount різних появ і останнє має потрібний
# заголовок; 0 - timeout. Існуюче меню може зараховуватися відразу.

Sub Main()
    # Після TriggerWaitAction читає GetLastMenuIdentity; нове identity підвищує лічильник. Порожнє
    # identity скидає пам'ять попереднього, тому те саме меню після закриття/перевідкриття може
    # зарахуватись знову.

    # Після TriggerWaitAction читає GetLastMenuIdentity; нове identity підвищує лічильник. Порожнє identity скидає пам'ять попереднього, тому те саме меню після закриття/перевідкриття може знову зарахуватися.
    UO.Print(UO.WaitingForMenu(3000, 1, 1, "Craft"))
End Sub
```

**Пояснення параметрів і виконання:**

- Після TriggerWaitAction читає GetLastMenuIdentity; нове identity підвищує лічильник. Порожнє identity скидає пам'ять попереднього, тому те саме меню після закриття/перевідкриття може знову зарахуватися.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Обмежено чекає необхідну кількість появи server menu.
#
# Integer Boolean: 1 - помічені мінімум menuCount різних появ і останнє має потрібний
# заголовок; 0 - timeout. Існуюче меню може зараховуватися відразу.

Sub Main()
    # Кордон count перевіряється лише за нового identity. При збігу та blockMenu закриває
    # menu. Між перевірками Wait до 25 ms; заголовок перевіряється Ordinal, не substring.

    # Кордон count перевіряється лише за нового identity. При збігу та blockMenu закриває menu. Між перевірками Wait до 25 ms; заголовок перевіряється Ordinal, не substring.
    Dim found = UO.WaitingForMenu(3000, 1, 0, "Craft", "lasttarget")
    If found Then
        UO.Print(UO.GetLastMenuItems())
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Кордон count перевіряється лише за нового identity. При збігу та blockMenu закриває menu. Між перевірками Wait до 25 ms; заголовок перевіряється Ordinal, не substring.

---

[ru](API-UO-WaitingForMenu) · [en](API-UO-WaitingForMenu-en) · [uk](API-UO-WaitingForMenu-uk) · [de](API-UO-WaitingForMenu-de) · [fr](API-UO-WaitingForMenu-fr) · [it](API-UO-WaitingForMenu-it) · [es](API-UO-WaitingForMenu-es) · [zh-tw](API-UO-WaitingForMenu-zh-tw) · [ja](API-UO-WaitingForMenu-ja) · [ko](API-UO-WaitingForMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
