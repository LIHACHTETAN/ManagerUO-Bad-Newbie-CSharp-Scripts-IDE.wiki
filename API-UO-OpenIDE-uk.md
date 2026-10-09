# UO.OpenIDE

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Відкриває графічний редактор Basic IDE.

## Точний синтаксис

```text
UO.OpenIDE() -> Unit
UO.OpenIDE(filePath:Any) -> Unit
```

## Параметри

- `filePath` — Необов'язковий шлях. Порожній/пробіловий – відкрити редактор без вибору файлу; відносний дозволяється від _manager.AutoloadPath, абсолютний зберігається.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- Bridge.OpenIDE готує requested path, потім Invoke викликає YokoScriptEditorGump.Open(_world,requested). Скрипт із файлу не запускається командою OpenIDE.
- Редактор – графічне вікно, не зовнішня програма Launch. Читання/показ файлу залежить від шляху та логіки редактора.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. OpenIDE

Відкриває графічний редактор Basic IDE.

Bridge.OpenIDE готує requested path, потім Invoke викликає YokoScriptEditorGump.Open(_world,requested). Скрипт із файлу не запускається командою OpenIDE.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `OpenIDE`.

#### 2. OpenIDE

Bridge.OpenIDE готує requested path, потім Invoke викликає YokoScriptEditorGump.Open(_world,requested). Скрипт із файлу не запускається командою OpenIDE.

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `OpenIDE`.

Редактор – графічне вікно, не зовнішня програма Launch. Читання/показ файлу залежить від шляху та логіки редактора.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Відкриває графічний редактор Basic IDE.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Відкриває графічний редактор Basic IDE.

    # Відкриває графічний редактор Basic IDE.
    UO.OpenIDE()
End Sub
```

**Пояснення параметрів і виконання:**

- Відкриває графічний редактор Basic IDE.

### Явний варіант

```vb
# Явний варіант
#
# Відкриває графічний редактор Basic IDE.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Bridge.OpenIDE готує requested path, потім Invoke викликає
    # YokoScriptEditorGump.Open(_world,requested). Скрипт із файлу не запускається командою OpenIDE.

    # Bridge.OpenIDE готує requested path, потім Invoke викликає YokoScriptEditorGump.Open(_world,requested). Скрипт із файлу не запускається командою OpenIDE.
    UO.OpenIDE("Example.bas")
End Sub
```

**Пояснення параметрів і виконання:**

- Bridge.OpenIDE готує requested path, потім Invoke викликає YokoScriptEditorGump.Open(_world,requested). Скрипт із файлу не запускається командою OpenIDE.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Відкриває графічний редактор Basic IDE.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Редактор – графічне вікно, не зовнішня програма Launch. Читання/показ файлу залежить від
    # існування шляху та логіки редактора.

    # Редактор – графічне вікно, не зовнішня програма Launch. Читання/показ файлу залежить від шляху та логіки редактора.
    Dim path = "C:\UO Scripts\Example.bas"
    UO.OpenIDE(path)
End Sub
```

**Пояснення параметрів і виконання:**

- Редактор – графічне вікно, не зовнішня програма Launch. Читання/показ файлу залежить від шляху та логіки редактора.

---

[ru](API-UO-OpenIDE) · [en](API-UO-OpenIDE-en) · [uk](API-UO-OpenIDE-uk) · [de](API-UO-OpenIDE-de) · [fr](API-UO-OpenIDE-fr) · [it](API-UO-OpenIDE-it) · [es](API-UO-OpenIDE-es) · [zh-tw](API-UO-OpenIDE-zh-tw) · [ja](API-UO-OpenIDE-ja) · [ko](API-UO-OpenIDE-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
