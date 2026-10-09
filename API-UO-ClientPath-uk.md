# UO.ClientPath

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Повертає каталог установки/виконуваних файлів клієнта.

## Точний синтаксис

```text
UO.ClientPath() -> String
```

## Параметри

Параметрів немає.

## Повертає

String - шлях до каталогу. Це не Boolean, не масив та не ID. Порожній шлях означає, що значення недоступне; не використовуйте його як поточну робочу папку за промовчанням.

## Поведінка

- Читається CUOEnviroment.ExecutablePath. Це не маршрут руху, не перелік точок, не папка скрипта і не шлях до даних гри.
- Команда лише читає шлях, нічого не відкриває, не створює та не зберігає. Кінцевий роздільник не слід припускати; приклад helper додає його за необхідності.
- Ім'я є ігровим/клієнтським API та пишеться з UO. ClientPath повертає каталог клієнта, ClientProfilePath - каталог активного профілю.

### Внутрішні функції: послідовність виконання

Нижче описана реалізація цього двигуна. Імена внутрішніх методів є додатковими командами BASIC.

#### 1. ExecuteClientApiCompatibility

Вибирає гілку ClientPath та читає bridge.ClientPath.

Обертає шлях у InjectionValue зі значенням String; мережного запиту немає.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

Читається CUOEnviroment.ExecutablePath. Це не маршрут руху, не перелік точок, не папка скрипта і не шлях до даних гри.


## Приклади

### Прочитати шлях

```vb
# Прочитати шлях
#
# Повертає каталог установки/виконуваних файлів клієнта.
#
# String - шлях до каталогу. Це не Boolean, не масив та не ID. Порожній шлях означає, що
# значення недоступне; не використовуйте його як поточну робочу папку за промовчанням.

SUB Main()
    # Аргументів немає. folder - рядок; порожнє значення обробляється окремо.

    # Аргументів немає. folder - рядок; порожнє значення обробляється окремо.
    VAR folder = UO.ClientPath()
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
# Повертає каталог установки/виконуваних файлів клієнта.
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
# Повертає каталог установки/виконуваних файлів клієнта.
#
# String - шлях до каталогу. Це не Boolean, не масив та не ID. Порожній шлях означає, що
# значення недоступне; не використовуйте його як поточну робочу папку за промовчанням.

SUB Main()
    # ChildPath показана повністю: folder - отриманий каталог, leaf - ім'я файлу. Це з'єднання
    # рядків заданого імені, не універсальний нормалізатор шляхів.
    # Файл не створюється та не читається; спочатку можна перевірити отриманий рядок.

    VAR folder = UO.ClientPath()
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

[ru](API-UO-ClientPath) · [en](API-UO-ClientPath-en) · [uk](API-UO-ClientPath-uk) · [de](API-UO-ClientPath-de) · [fr](API-UO-ClientPath-fr) · [it](API-UO-ClientPath-it) · [es](API-UO-ClientPath-es) · [zh-tw](API-UO-ClientPath-zh-tw) · [ja](API-UO-ClientPath-ja) · [ko](API-UO-ClientPath-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
