# UO.GetCliloc

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає готовий текст властивостей об'єкта із OPL. GetTooltip та GetCliloc є синонімами.

## Точний синтаксис

```text
UO.GetCliloc(ObjID:Any) -> Any
```

## Параметри

- `ObjID` — Обов'язковий serial/ID об'єкта, не type і не cliloc. Допускається Integer, десятковий/hex-рядок, self, backpack, lasttarget, finditem або ім'я AddObject. 0 означає відсутність об'єкта.

## Повертає

String — ім'я та текст властивостей, розділені перекладом рядка, або лише непуста частина. Порожній рядок при ObjID=0 або якщо властивості не отримані. Це готовий текст; числові ID cliloc та параметри повертає GetTooltipRec.

## Поведінка

- Якщо запис вже є в OPL, його текст повертається відразу. За відсутності запису надсилається запит властивостей і очікується відповідь до 200 мс із перевіркою кожні 10 мс. Пауза означає гарантоване отримання відповіді.
- Потрібний доступний об'єкт та підтримка властивостей сервером. Порожній результат не є доказом відсутності об'єкта: використовуйте окремо Exists.
- Текст може містити розмітку сервера. Чи не розбирайте числові властивості по позиції рядка; для цього використовуйте GetTooltipRec.
- Первинний довідник:  .

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteClientApiCompatibility

Читає готовий текст властивостей об'єкту OPL. GetTooltip та GetCliloc є синонімами. У цій стадії викликаються `GetTooltip`. Якщо запис вже є в OPL, його текст повертається відразу. За відсутності запису надсилається запит властивостей і очікується відповідь до 200 мс із перевіркою кожні 10 мс. Пауза означає гарантоване отримання відповіді. Потрібний доступний об'єкт та підтримка властивостей сервером. Порожній результат не є доказом відсутності об'єкта: використовуйте окремо Exists. Текст може містити розмітку сервера. Чи не розбирайте числові властивості по позиції рядка; для цього використовуйте GetTooltipRec. Первинний довідник:  .

```csharp
case "getcliloc":
                case "gettooltip":
                    return new InjectionValue(bridge.GetTooltip(Arg(0)));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. GetTooltip

Метод `GetTooltip` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public string GetTooltip(int objectId)
        {
            uint serial = unchecked((uint)objectId);
            if (serial == 0)
                return string.Empty;

            string ReadTooltip() => Invoke(() =>
            {
                if (!_world.OPL.TryGetNameAndData(serial, out string name, out string data))
                    return null;
                if (string.IsNullOrWhiteSpace(name)) return data ?? string.Empty;
                if (string.IsNullOrWhiteSpace(data)) return name;
                return name + Environment.NewLine + data;
            });

            string tooltip = ReadTooltip();
            if (tooltip != null)
                return tooltip;

            Invoke(() => _world.OPL.Contains(serial));
            const int timeoutMs = 200;
            const int pollMs = 10;
            for (int waited = 0; waited < timeoutMs && !_cancellationToken.IsCancellationRequested; waited += pollMs)
            {
                _cancellationToken.WaitHandle.WaitOne(pollMs);
                tooltip = ReadTooltip();
                if (tooltip != null)
                    return tooltip;
            }

            return string.Empty;
        }
        public int[] GetTooltipClilocs(int objectId)
        {
            uint serial = unchecked((uint)objectId);
            if (serial == 0)
                return Array.Empty<int>();

            int[] ReadClilocs() => Invoke(() => _world.OPL.GetClilocs(serial));
            int[] clilocs = ReadClilocs();
            if (clilocs.Length != 0)
                return clilocs;

            Invoke(() => _world.OPL.Contains(serial));
            const int timeoutMs = 120;
            const int pollMs = 10;
            for (int waited = 0; waited < timeoutMs && !_cancellationToken.IsCancellationRequested; waited += pollMs)
            {
                _cancellationToken.WaitHandle.WaitOne(pollMs);
                clilocs = ReadClilocs();
                if (clilocs.Length != 0)
                    return clilocs;
            }

            return Array.Empty<int>();
        }
        public (int ClilocID, string[] Parameters)[] GetTooltipRecords(int objectId)
        {
            uint serial = unchecked((uint)objectId);
            if (serial == 0)
                return Array.Empty<(int, string[])>();

            (int ClilocID, string[] Parameters)[] ReadRecords() => Invoke(() => _world.OPL.GetRecords(serial));
            var records = ReadRecords();
            if (records.Length != 0)
                return records;

            if (Invoke(() => _world.OPL.Contains(serial)))
                return records;
            for (int waited = 0; waited < 120; waited += 10)
            {
                _cancellationToken.ThrowIfCancellationRequested();
                _cancellationToken.WaitHandle.WaitOne(10);
                records = ReadRecords();
                if (records.Length != 0)
                    return records;
            }

            _cancellationToken.ThrowIfCancellationRequested();
            return Array.Empty<(int, string[])>();
        }

        public string GetClilocById(int clilocId, string[] parameters) => Invoke(() =>
            Client.UO.FileManager?.Clilocs?.Translate(clilocId, string.Join("\t", parameters ?? Array.Empty<string>()))
            ?? string.Empty);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetTooltip`.

Підсумок зовнішньої команди: String – ім'я та текст властивостей, розділені перекладом рядка, або лише непуста частина. Порожній рядок при ObjID=0 або якщо властивості не отримані. Це готовий текст; числові ID cliloc та параметри повертає GetTooltipRec.


## Приклади

### Властивості предмета в рюкзаку

```vb
# Властивості предмета в рюкзаку
#
# Читає готовий текст властивостей об'єкта із OPL. GetTooltip та GetCliloc є синонімами.
#
# String — ім'я та текст властивостей, розділені перекладом рядка, або лише непуста частина.
# Порожній рядок при ObjID=0 або якщо властивості не отримані. Це готовий текст; числові ID
# cliloc та параметри повертає GetTooltipRec.

SUB Main()
    # FindType: золото 0x0EED, будь-який hue=-1, прямий вміст backpack. ObjID = item - знайдений
    # serial.
    # Результат getter – текст, а не кількість золота. Для кількості використовуйте FindCount(item).

    # FindType: золото 0x0EED, будь-який hue=-1, прямий вміст backpack. ObjID = item - знайдений serial.
    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        UO.Print(UO.GetCliloc(item))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- FindType: золото 0x0EED, будь-який hue=-1, прямий вміст backpack. ObjID = item - знайдений serial.
- Результат getter – текст, а не кількість золота. Для кількості використовуйте FindCount(item).

### Обробити відсутність відповіді

```vb
# Обробити відсутність відповіді
#
# Читає готовий текст властивостей об'єкта із OPL. GetTooltip та GetCliloc є синонімами.
#
# String — ім'я та текст властивостей, розділені перекладом рядка, або лише непуста частина.
# Порожній рядок при ObjID=0 або якщо властивості не отримані. Це готовий текст; числові ID
# cliloc та параметри повертає GetTooltipRec.

SUB Main()
    # ObjID=lasttarget повинен вказувати на потрібний об'єкт.
    # Порожній рядок обробляється окремо; автоматично повторювати запит у нескінченному циклі не
    # потрібно.

    # ObjID=lasttarget повинен вказувати на потрібний об'єкт.
    VAR text = UO.GetCliloc('lasttarget')
    IF text = '' THEN
        UO.Print('No properties received')
    ELSE
        UO.Print(text)
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- ObjID=lasttarget повинен вказувати на потрібний об'єкт.
- Порожній рядок обробляється окремо; автоматично повторювати запит у нескінченному циклі не потрібно.

### Зберегти текст до наступної дії

```vb
# Зберегти текст до наступної дії
#
# Читає готовий текст властивостей об'єкта із OPL. GetTooltip та GetCliloc є синонімами.
#
# String — ім'я та текст властивостей, розділені перекладом рядка, або лише непуста частина.
# Порожній рядок при ObjID=0 або якщо властивості не отримані. Це готовий текст; числові ID
# cliloc та параметри повертає GetTooltipRec.

SUB Main()
    # id та saved – окремі змінні: унікальний ID об'єкта та знімок його тексту.
    # saved не зміниться автоматично, якщо властивості на сервері пізніше зміняться.

    # id та saved – окремі змінні: унікальний ID об'єкта та знімок його тексту.
    VAR id = UO.GetSerial('lasttarget')
    VAR saved = UO.GetCliloc(id)
    UO.Print('Object: 0x' + Hex(id))
    UO.Print(saved)
END SUB
```

**Пояснення параметрів і виконання:**

- id та saved – окремі змінні: унікальний ID об'єкта та знімок його тексту.
- saved не зміниться автоматично, якщо властивості на сервері пізніше зміняться.

---

[ru](API-UO-GetCliloc) · [en](API-UO-GetCliloc-en) · [uk](API-UO-GetCliloc-uk) · [de](API-UO-GetCliloc-de) · [fr](API-UO-GetCliloc-fr) · [it](API-UO-GetCliloc-it) · [es](API-UO-GetCliloc-es) · [zh-tw](API-UO-GetCliloc-zh-tw) · [ja](API-UO-GetCliloc-ja) · [ko](API-UO-GetCliloc-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
