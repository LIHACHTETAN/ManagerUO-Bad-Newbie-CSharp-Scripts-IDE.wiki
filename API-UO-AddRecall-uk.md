# UO.AddRecall

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Додає передане значення legacy-список `AddRecall` стану BASIC runtime. У поточній реалізації виклик не використовує книгу та не запускає телепортацію.

## Точний синтаксис

```text
UO.AddRecall(bookSerial:Any) -> Unit
```

## Параметри

- `bookSerial` — значення-ідентифікатор, яке сумісний скрипт зберігає як запис legacy-списку. Runtime серіалізує передане значення у рядок.

## Повертає

`Unit`. Виклик не повертає результату та не підтверджує наявність книги.

## Поведінка

- Значення додається до списку `AddRecall` поточного стану runtime. У ClassicUO цей compatibility-list сам не відправляє ігрові команди і не має документованого публічного getter для читання.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteLegacyManualAlias

Додає передане значення legacy-список `AddRecall` стану BASIC runtime. У поточній реалізації виклик не використовує книгу та не запускає телепортацію. Значення додається до списку `AddRecall` поточного стану runtime. У ClassicUO цей compatibility-list сам не відправляє ігрові команди і не має документованого публічного getter для читання.

```csharp
case "addrecall":
                case "addstep":
                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));
                    break;
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteLegacyManualAlias`.

Підсумок зовнішньої команди `Unit`. Виклик не повертає результату та не підтверджує наявність книги.


## Приклади

### Зберегти значення як дані compatibility, не запускати Recall.

```vb
# Зберегти значення як дані compatibility, не запускати Recall.
#
# Додає передане значення legacy-список `AddRecall` стану BASIC runtime. У поточній реалізації
# виклик не використовує книгу та не запускає телепортацію.
#
# `Unit`. Виклик не повертає результату та не підтверджує наявність книги.

SUB Main()
    # Зберегти значення як дані compatibility, не запускати Recall.

    # Зберегти значення як дані compatibility, не запускати Recall.
    UO.AddRecall('0x40012345')
END SUB
```

**Пояснення параметрів і виконання:**

- Зберегти значення як дані compatibility, не запускати Recall.

### Надіслати ідентифікатор через рядкову змінну.

```vb
# Надіслати ідентифікатор через рядкову змінну.
#
# Додає передане значення legacy-список `AddRecall` стану BASIC runtime. У поточній реалізації
# виклик не використовує книгу та не запускає телепортацію.
#
# `Unit`. Виклик не повертає результату та не підтверджує наявність книги.

SUB Main()
    # Надіслати ідентифікатор через рядкову змінну.

    # Надіслати ідентифікатор через рядкову змінну.
    VAR bookSerial = '0x40012345'
    UO.AddRecall(bookSerial)
END SUB
```

**Пояснення параметрів і виконання:**

- Надіслати ідентифікатор через рядкову змінну.

### Кожен виклик додає окремий запис до AddRecall поточного runtime.

```vb
# Кожен виклик додає окремий запис до AddRecall поточного runtime.
#
# Додає передане значення legacy-список `AddRecall` стану BASIC runtime. У поточній реалізації
# виклик не використовує книгу та не запускає телепортацію.
#
# `Unit`. Виклик не повертає результату та не підтверджує наявність книги.

SUB Main()
    # Кожен виклик додає окремий запис до AddRecall поточного runtime.

    # Кожен виклик додає окремий запис до AddRecall поточного runtime.
    UO.AddRecall('0x40012345')
    UO.AddRecall('0x40012346')
END SUB
```

**Пояснення параметрів і виконання:**

- Кожен виклик додає окремий запис до AddRecall поточного runtime.

---

[ru](API-UO-AddRecall) · [en](API-UO-AddRecall-en) · [uk](API-UO-AddRecall-uk) · [de](API-UO-AddRecall-de) · [fr](API-UO-AddRecall-fr) · [it](API-UO-AddRecall-it) · [es](API-UO-AddRecall-es) · [zh-tw](API-UO-AddRecall-zh-tw) · [ja](API-UO-AddRecall-ja) · [ko](API-UO-AddRecall-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
