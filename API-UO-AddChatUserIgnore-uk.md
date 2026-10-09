# UO.AddChatUserIgnore

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Додає ім'я відправника до локального списку фільтрації повідомлень журналу. Фільтр діє у цьому клієнті і не надсилає запит на сервер.

## Точний синтаксис

```text
UO.AddChatUserIgnore(UserName:Any) -> Unit
```

## Параметри

- `UserName` — ім'я відправника журналу. Порожнє або пробілів, що складається, значення ігнорується; пробіли з обох боків видаляються.

## Повертає

`Unit`. Команда не повертає ознаку успішного додавання.

## Поведінка

- Порівняння імені відправника виконується без урахування регістру. Повідомлення від імені, що збіглося, приховуються локальним фільтром журналу; це не блокування гравця на сервері. `UO.ClearChatUserIgnore()` очищає весь локальний перелік імен. Очищення фільтра не відновлює записи, які вже виключені з відображення.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteClientApiCompatibility

Додає ім'я відправника до локального списку фільтрації повідомлень журналу. Фільтр діє у цьому клієнті і не надсилає запит на сервер. У цій стадії викликаються `AddChatUserIgnore`. Порівняння імені відправника виконується без урахування регістру. Повідомлення від імені, що збіглося, приховуються локальним фільтром журналу; це не блокування гравця на сервері. `UO.ClearChatUserIgnore()` очищає весь локальний перелік імен. Очищення фільтра не відновлює записи, які вже виключені з відображення.

```csharp
case "addchatuserignore": bridge.AddChatUserIgnore(Text(0)); return InjectionValue.Unit;
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. AddChatUserIgnore

Метод `AddChatUserIgnore` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public void AddChatUserIgnore(string name) => Invoke(() => JournalManager.AddYokoIgnoredUser(name));
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `AddChatUserIgnore`.

#### 3. AddYokoIgnoredUser

Метод `AddYokoIgnoredUser` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
internal static void AddYokoIgnoredUser(string name)
        {
            if (!string.IsNullOrWhiteSpace(name))
                _yokoIgnoredUsers.Add(name.Trim());
        }
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/JournalManager.cs`; функція `AddYokoIgnoredUser`.

#### 4. ShouldDisplay

Метод `ShouldDisplay` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
internal static bool ShouldDisplay(JournalEntry entry)
        {
            if (entry == null)
                return false;
            if (!string.IsNullOrWhiteSpace(entry.Name) && _yokoIgnoredUsers.Contains(entry.Name.Trim()))
                return false;
            foreach (string ignored in _yokoIgnoredText)
            {
                if ((entry.Text ?? string.Empty).IndexOf(ignored, StringComparison.OrdinalIgnoreCase) >= 0)
                    return false;
            }
            return true;
        }
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/JournalManager.cs`; функція `ShouldDisplay`.

Підсумок зовнішньої команди `Unit`. Команда не повертає ознаку успішного додавання.


## Приклади

### Приховувати нові записи журналу від імені в поточному клієнті.

```vb
# Приховувати нові записи журналу від імені в поточному клієнті.
#
# Додає ім'я відправника до локального списку фільтрації повідомлень журналу. Фільтр діє у цьому
# клієнті і не надсилає запит на сервер.
#
# `Unit`. Команда не повертає ознаку успішного додавання.

SUB Main()
    # Приховувати нові записи журналу від імені в поточному клієнті.

    # Приховувати нові записи журналу від імені в поточному клієнті.
    UO.AddChatUserIgnore('ExampleVendor')
END SUB
```

**Пояснення параметрів і виконання:**

- Приховувати нові записи журналу від імені в поточному клієнті.

### Надіслати ім'я через рядкову змінну.

```vb
# Надіслати ім'я через рядкову змінну.
#
# Додає ім'я відправника до локального списку фільтрації повідомлень журналу. Фільтр діє у цьому
# клієнті і не надсилає запит на сервер.
#
# `Unit`. Команда не повертає ознаку успішного додавання.

SUB Main()
    # Надіслати ім'я через рядкову змінну.

    # Надіслати ім'я через рядкову змінну.
    VAR sender = 'ExampleVendor'
    UO.AddChatUserIgnore(sender)
END SUB
```

**Пояснення параметрів і виконання:**

- Надіслати ім'я через рядкову змінну.

### Додати два імені у локальний фільтр; дзвінок не блокує їх на сервері.

```vb
# Додати два імені у локальний фільтр; дзвінок не блокує їх на сервері.
#
# Додає ім'я відправника до локального списку фільтрації повідомлень журналу. Фільтр діє у цьому
# клієнті і не надсилає запит на сервер.
#
# `Unit`. Команда не повертає ознаку успішного додавання.

SUB Main()
    # Додати два імені у локальний фільтр; дзвінок не блокує їх на сервері.

    # Додати два імені у локальний фільтр; дзвінок не блокує їх на сервері.
    UO.AddChatUserIgnore('ExampleVendor')
    UO.AddChatUserIgnore('ExamplePlayer')
END SUB
```

**Пояснення параметрів і виконання:**

- Додати два імені у локальний фільтр; дзвінок не блокує їх на сервері.

---

[ru](API-UO-AddChatUserIgnore) · [en](API-UO-AddChatUserIgnore-en) · [uk](API-UO-AddChatUserIgnore-uk) · [de](API-UO-AddChatUserIgnore-de) · [fr](API-UO-AddChatUserIgnore-fr) · [it](API-UO-AddChatUserIgnore-it) · [es](API-UO-AddChatUserIgnore-es) · [zh-tw](API-UO-AddChatUserIgnore-zh-tw) · [ja](API-UO-AddChatUserIgnore-ja) · [ko](API-UO-AddChatUserIgnore-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
