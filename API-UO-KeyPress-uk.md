# UO.KeyPress

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Синтезує одне або кілька натискань virtual-key.

## Точний синтаксис

```text
UO.KeyPress(key:Integer) -> Unit
UO.KeyPress(key:Integer, count:Integer) -> Unit
UO.KeyPress(key:Integer, count:Integer, delay:Integer) -> Unit
```

## Параметри

- `key` — Integer virtual-key Windows, наводиться до byte. Це не рядок символу та не ID target.
- `count` — Необов'язкова кількість повторів за замовчуванням 1. 0/негативне — жодного натискання та очікування.
- `delay` — Необов'язкова пауза мілісекунд після кожного натискання, включаючи останнє; за замовчуванням 105. Передається bridge.Wait без додаткового обмеження цієї функції.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- Press пересилає всі форми KeyPress. KeyPress виконує цикл count>0: bridge.KeyPress(key), bridge.Wait(delay), count--. Bridge відправляє user32 keybd_event вниз/вгору.
- Потрібен відкритий графічний ClassicUO з фокусом введення; інакше RequireGameInput кидає помилку. Натискання обробляє поточний інтерфейс/макро, результат серверної команди не повертається.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. KeyPress

Синтезує одне або кілька натискань virtual-key.

Press пересилає всі форми KeyPress. KeyPress виконує цикл count>0: bridge.KeyPress(key), bridge.Wait(delay), count--. Bridge відправляє user32 keybd_event вниз/вгору.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `KeyPress`.

#### 2. KeyPress

Press пересилає всі форми KeyPress. KeyPress виконує цикл count>0: bridge.KeyPress(key), bridge.Wait(delay), count--. Bridge відправляє user32 keybd_event вниз/вгору.

Потрібен відкритий графічний ClassicUO з фокусом введення; інакше RequireGameInput кидає помилку. Натискання обробляє поточний інтерфейс/макро, результат серверної команди не повертається.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `KeyPress`.

#### 3. KeyPress

Потрібен відкритий графічний ClassicUO з фокусом введення; інакше RequireGameInput кидає помилку. Натискання обробляє поточний інтерфейс/макро, результат серверної команди не повертається.

Потрібен відкритий графічний ClassicUO з фокусом введення; інакше RequireGameInput кидає помилку. Натискання обробляє поточний інтерфейс/макро, результат серверної команди не повертається.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `KeyPress`.

#### 4. RequireGameInput

Потрібен відкритий графічний ClassicUO з фокусом введення; інакше RequireGameInput кидає помилку. Натискання обробляє поточний інтерфейс/макро, результат серверної команди не повертається.

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `RequireGameInput`.

Потрібен відкритий графічний ClassicUO з фокусом введення; інакше RequireGameInput кидає помилку. Натискання обробляє поточний інтерфейс/макро, результат серверної команди не повертається.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Синтезує одне або кілька натискань virtual-key.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Синтезує одне або кілька натискань virtual-key.

    # Синтезує одне або кілька натискань virtual-key.
    UO.KeyPress(0x70)
End Sub
```

**Пояснення параметрів і виконання:**

- Синтезує одне або кілька натискань virtual-key.

### Явний варіант

```vb
# Явний варіант
#
# Синтезує одне або кілька натискань virtual-key.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Press пересилає всі форми KeyPress. KeyPress виконує цикл count>0: bridge.KeyPress(key),
    # bridge.Wait(delay), count--. Bridge відправляє user32 keybd_event вниз/вгору.

    # Press пересилає всі форми KeyPress. KeyPress виконує цикл count>0: bridge.KeyPress(key), bridge.Wait(delay), count--. Bridge відправляє user32 keybd_event вниз/вгору.
    UO.KeyPress(0x70, 2, 250)
End Sub
```

**Пояснення параметрів і виконання:**

- Press пересилає всі форми KeyPress. KeyPress виконує цикл count>0: bridge.KeyPress(key), bridge.Wait(delay), count--. Bridge відправляє user32 keybd_event вниз/вгору.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Синтезує одне або кілька натискань virtual-key.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Потрібен відкритий графічний ClassicUO з фокусом введення; інакше RequireGameInput кидає
    # помилку. Натискання обробляє поточний інтерфейс/макрос, результат серверної команди не
    # повертається.

    # Потрібен відкритий графічний ClassicUO з фокусом введення; інакше RequireGameInput кидає помилку. Натискання обробляє поточний інтерфейс/макро, результат серверної команди не повертається.
    UO.KeyPress(0x70, 0)
    UO.Print("Zero count sends no key")
End Sub
```

**Пояснення параметрів і виконання:**

- Потрібен відкритий графічний ClassicUO з фокусом введення; інакше RequireGameInput кидає помилку. Натискання обробляє поточний інтерфейс/макро, результат серверної команди не повертається.

---

[ru](API-UO-KeyPress) · [en](API-UO-KeyPress-en) · [uk](API-UO-KeyPress-uk) · [de](API-UO-KeyPress-de) · [fr](API-UO-KeyPress-fr) · [it](API-UO-KeyPress-it) · [es](API-UO-KeyPress-es) · [zh-tw](API-UO-KeyPress-zh-tw) · [ja](API-UO-KeyPress-ja) · [ko](API-UO-KeyPress-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
