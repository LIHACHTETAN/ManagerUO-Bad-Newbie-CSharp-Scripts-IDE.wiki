# UO.ClientProfilePath

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Повертає поточний каталог профілю клієнта.

## Точний синтаксис

```text
UO.ClientProfilePath() -> String
```

## Параметри

Параметрів немає.

## Повертає

String - шлях до каталогу. Це не Boolean, не масив та не ID. Порожній шлях означає, що значення недоступне; не використовуйте його як поточну робочу папку за промовчанням.

## Поведінка

- Читається ProfileManager.ProfilePath; якщо профіль ще не вибрано, повертається порожній рядок. Сам виклик не створює профіль і не переносить налаштування.
- Команда лише читає шлях, нічого не відкриває, не створює та не зберігає. Кінцевий роздільник не слід припускати; приклад helper додає його за необхідності.
- Ім'я є ігровим/клієнтським API та пишеться з UO. ClientPath повертає каталог клієнта, ClientProfilePath - каталог активного профілю.

### Внутрішні функції: послідовність виконання

Нижче описана реалізація цього двигуна. Імена внутрішніх методів є додатковими командами BASIC.

#### 1. ExecuteClientApiCompatibility

Вибирає гілку ClientProfilePath та читає bridge.CurrentProfilePath.

Обертає шлях у InjectionValue зі значенням String; мережного запиту немає.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

Читається ProfileManager.ProfilePath; якщо профіль ще не вибрано, повертається порожній рядок. Сам виклик не створює профіль і не переносить налаштування.


## Приклади

### Прочитати шлях

```vb
# Прочитати шлях
#
# Повертає поточний каталог профілю клієнта.
#
# String - шлях до каталогу. Це не Boolean, не масив та не ID. Порожній шлях означає, що
# значення недоступне; не використовуйте його як поточну робочу папку за промовчанням.

SUB Main()
    # Аргументів немає. folder - рядок; порожнє значення обробляється окремо.

    # Аргументів немає. folder - рядок; порожнє значення обробляється окремо.
    VAR folder = UO.ClientProfilePath()
    IF folder = "" THEN
        UO.Print("Folder is not available")
        RETURN
    END IF
    UO.Print(folder)
END SUB
```

**Пояснення параметрів і виконання:**

- Аргументів немає. folder - рядок; порожнє значення обробляється окремо.

### Порівняти папку клієнта з папкою профілю

```vb
# Порівняти папку клієнта з папкою профілю
#
# Повертає поточний каталог профілю клієнта.
#
# String - шлях до каталогу. Це не Boolean, не масив та не ID. Порожній шлях означає, що
# значення недоступне; не використовуйте його як поточну робочу папку за промовчанням.

SUB Main()
    # Ці папки мають різне призначення. Скрипт виводить обидва рядки, не змінюючи конфігурацію чи
    # профіль.

    # Ці папки мають різне призначення. Скрипт виводить обидва рядки, не змінюючи конфігурацію чи профіль.
    VAR client = UO.ClientPath()
    VAR profile = UO.ClientProfilePath()
    UO.Print("Client: " + client)
    IF profile = "" THEN
        UO.Print("No current profile")
    ELSE
        UO.Print("Profile: " + profile)
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Ці папки мають різне призначення. Скрипт виводить обидва рядки, не змінюючи конфігурацію чи профіль.

### Повна функція побудови шляху до файлу

```vb
# Повна функція побудови шляху до файлу
#
# Повертає поточний каталог профілю клієнта.
#
# String - шлях до каталогу. Це не Boolean, не масив та не ID. Порожній шлях означає, що
# значення недоступне; не використовуйте його як поточну робочу папку за промовчанням.

SUB Main()
    # ChildPath показана повністю: folder - отриманий каталог, leaf - ім'я файлу. Це з'єднання
    # рядків заданого імені, не універсальний нормалізатор шляхів.
    # Файл не створюється та не читається; спочатку можна перевірити отриманий рядок.

    VAR folder = UO.ClientProfilePath()
    VAR filePath = ChildPath(folder, "sample.json")
    IF filePath <> "" THEN
        UO.Print("Example path: " + filePath)
    END IF
END SUB

FUNCTION ChildPath(folder, leaf)
    # Тільки ім'я власного файлу, наприклад, sample.json.
    IF folder = "" THEN
        RETURN ""
    END IF
    VAR last = Right(folder, 1)
    IF last = "/" OR last = "\" THEN
        RETURN folder + leaf
    END IF
    RETURN folder + "/" + leaf
END FUNCTION
```

**Пояснення параметрів і виконання:**

- ChildPath показана повністю: folder - отриманий каталог, leaf - ім'я файлу. Це з'єднання рядків заданого імені, не універсальний нормалізатор шляхів.
- Файл не створюється та не читається; спочатку можна перевірити отриманий рядок.

---

[ru](API-UO-ClientProfilePath) · [en](API-UO-ClientProfilePath-en) · [uk](API-UO-ClientProfilePath-uk) · [de](API-UO-ClientProfilePath-de) · [fr](API-UO-ClientProfilePath-fr) · [it](API-UO-ClientProfilePath-it) · [es](API-UO-ClientProfilePath-es) · [zh-tw](API-UO-ClientProfilePath-zh-tw) · [ja](API-UO-ClientProfilePath-ja) · [ko](API-UO-ClientProfilePath-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
