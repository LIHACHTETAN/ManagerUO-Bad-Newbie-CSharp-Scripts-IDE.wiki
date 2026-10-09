# File

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Створює об'єкт для рядкового читання цілих чисел та запису локального файлу. Сам виклик File ще не відкриває файл.

## Точний синтаксис

```text
File(fileName:Any) -> Any
```

## Параметри

- `fileName` — Шлях до файлу рядком. Абсолютний шлях вибирає точне місце; відносний дозволяється від робочого каталогу процесу клієнта. Батьківська папка має існувати.

## Повертає

Object з методами Open(), Create(), Close(), WriteLn(value), ReadNumber(). Це об'єкт скрипта, не serial, не текст вмісту та не Integer-дескриптор. Помилки шляху/доступу виникають під час відкриття або запису.

## Поведінка

- Open() відкриває існуючий файл для початку читання. Create() створює файл для запису або повністю обнулює колишній вміст; це не append. Повторне Open/Create спочатку закриває колишній режим.
- WriteLn(value) пише рядкове подання значення та переклад рядка, потім скидає буфер. Метод повертає Unit. Без режиму Create викликає помилку, а не мовчки втрачає запис.
- ReadNumber() читає наступний рядок та повертає Integer. Нечисловий рядок, порожній рядок, переповнення чи кінець файлу дають 0. Окремої ознаки EOF цей метод немає; використовуйте певну кількість записів.
- Open/Create/Close повертають Unit. Close звільняє файл; повторний Close безпечний. Явно закривайте файл після завершення роботи. Відкриття скрипта в редакторі IDE виконують окремі кнопки File/Open, а не об'єкт.

### Внутрішні функції: параметри, стан та фактична реалізація

Розібрано створення File та наступні операції прикладів. File(path) створює закритий дескриптор. Open, Create та Close є окремими викликами методів цього об'єкта.

#### 1. File

Створює об'єкт для рядкового читання цілих чисел та запису локального файлу. Сам виклик File ще не відкриває файл. Open() відкриває існуючий файл для початку читання. Create() створює файл для запису або повністю обнулює колишній вміст; це не append. Повторне Open/Create спочатку закриває колишній режим. WriteLn(value) пише рядкове подання значення та переклад рядка, потім скидає буфер. Метод повертає Unit. Без режиму Create викликає помилку, а не мовчки втрачає запис. ReadNumber() читає наступний рядок та повертає Integer. Нечисловий рядок, порожній рядок, переповнення чи кінець файлу дають 0. Окремої ознаки EOF цей метод немає; використовуйте певну кількість записів. Open/Create/Close повертають Unit. Close звільняє файл; повторний Close безпечний. Явно закривайте файл після завершення роботи. Відкривання скрипта в редакторі IDE виконує окремі кнопки File/Open, а не цей об'єкт.

```csharp
public InjectionValue File(InjectionValue fileName) => new InjectionValue(FileObject.Create((string)fileName));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; функція `File`.

#### 2. Create

Метод `Create` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
internal static FileObject Create(string fileName)
            => new FileObject(fileName);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/FileObject.cs`; функція `Create`.

#### 3. Create

Метод `Create` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public void Create()
        {
            Close();
            stream = File.Create(fileName);
            writer = new StreamWriter(stream);
        }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/FileObject.cs`; функція `Create`.

#### 4. Open

Метод `Open` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public void Open()
        {
            Close();
            stream = File.OpenRead(fileName);
            reader = new StreamReader(stream);
        }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/FileObject.cs`; функція `Open`.

#### 5. Close

Метод `Close` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public void Close()
        {
            try
            {
                // Dispose the wrappers before the underlying stream: a writer
                // still needs its stream to flush when changing access mode.
                writer?.Dispose();
                reader?.Dispose();
            }
            finally
            {
                stream?.Dispose();
                stream = null;
                reader = null;
                writer = null;
            }
        }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/FileObject.cs`; функція `Close`.

Підсумок зовнішньої команди: Object з методами Open(), Create(), Close(), WriteLn(value), ReadNumber(). Це об'єкт скрипта, не serial, не текст вмісту та не Integer-дескриптор. Помилки шляху/доступу виникають під час відкриття або запису.


## Приклади

### Створити файл із двома числовими рядками

```vb
# Створити файл із двома числовими рядками
#
# Створює об'єкт для рядкового читання цілих чисел та запису локального файлу. Сам виклик File
# ще не відкриває файл.
#
# Object з методами Open(), Create(), Close(), WriteLn(value), ReadNumber(). Це об'єкт скрипта,
# не serial, не текст вмісту та не Integer-дескриптор. Помилки шляху/доступу виникають під час
# відкриття або запису.

SUB Main()
    # fileName - відносний зразковий шлях. Create повністю перезаписує цей файл; Виберіть ім'я, яке
    # не містить потрібних даних.
    # Два WriteLn створюють рядки 50 та 350. Ці методи не повертають кількість записаних рядків.
    # Close завершує роботу.

    # fileName - відносний зразковий шлях. Create повністю перезаписує цей файл; Виберіть ім'я, яке не містить потрібних даних.
    VAR file = File('yoko-counts-example.txt')
    file.Create()
    file.WriteLn(50)
    file.WriteLn(350)
    file.Close()
END SUB
```

**Пояснення параметрів і виконання:**

- fileName - відносний зразковий шлях. Create повністю перезаписує цей файл; Виберіть ім'я, яке не містить потрібних даних.
- Два WriteLn створюють рядки 50 та 350. Ці методи не повертають кількість записаних рядків. Close завершує роботу.

### Прочитати відомі два рядки

```vb
# Прочитати відомі два рядки
#
# Створює об'єкт для рядкового читання цілих чисел та запису локального файлу. Сам виклик File
# ще не відкриває файл.
#
# Object з методами Open(), Create(), Close(), WriteLn(value), ReadNumber(). Це об'єкт скрипта,
# не serial, не текст вмісту та не Integer-дескриптор. Помилки шляху/доступу виникають під час
# відкриття або запису.

SUB Main()
    # Перед запуском файл повинен містити два числові рядки, як у попередньому прикладі.
    # ReadNumber повертає число кожного рядка по черзі. 0 не доводить успіху: він також означає EOF
    # або неправильний рядок.

    # Перед запуском файл повинен містити два числові рядки, як у попередньому прикладі.
    VAR file = File('yoko-counts-example.txt')
    file.Open()
    VAR count = file.ReadNumber()
    VAR delay = file.ReadNumber()
    file.Close()
    UO.Print('Count=' + STR(count) + '; delay=' + STR(delay))
END SUB
```

**Пояснення параметрів і виконання:**

- Перед запуском файл повинен містити два числові рядки, як у попередньому прикладі.
- ReadNumber повертає число кожного рядка по черзі. 0 не доводить успіху: він також означає EOF або неправильний рядок.

### Переключитися із запису на читання тим самим об'єктом

```vb
# Переключитися із запису на читання тим самим об'єктом
#
# Створює об'єкт для рядкового читання цілих чисел та запису локального файлу. Сам виклик File
# ще не відкриває файл.
#
# Object з методами Open(), Create(), Close(), WriteLn(value), ReadNumber(). Це об'єкт скрипта,
# не serial, не текст вмісту та не Integer-дескриптор. Помилки шляху/доступу виникають під час
# відкриття або запису.

SUB Main()
    # Create перезаписує окремий зразковий файл, WriteLn записує 7.
    # Open закриває режим запису та відкриває читання з початку. value отримує 7. Не потрібно
    # створювати другий об'єкт File для того ж шляху.

    # Create перезаписує окремий зразковий файл, WriteLn записує 7.
    VAR file = File('yoko-switch-example.txt')
    file.Create()
    file.WriteLn(7)
    file.Open()
    VAR value = file.ReadNumber()
    file.Close()
    UO.Print(STR(value))
END SUB
```

**Пояснення параметрів і виконання:**

- Create перезаписує окремий зразковий файл, WriteLn записує 7.
- Open закриває режим запису та відкриває читання з початку. value отримує 7. Не потрібно створювати другий об'єкт File для того ж шляху.

---

[ru](API-File) · [en](API-File-en) · [uk](API-File-uk) · [de](API-File-de) · [fr](API-File-fr) · [it](API-File-it) · [es](API-File-es) · [zh-tw](API-File-zh-tw) · [ja](API-File-ja) · [ko](API-File-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
