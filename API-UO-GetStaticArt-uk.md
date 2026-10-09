# UO.GetStaticArt

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Отримує зображення одного Graphic із встановлених файлів графіки Ultima Online та повертає його у пам'яті у форматі BMP. Стане в нагоді для перевірки своїх ігрових ресурсів, розмірів іконки, читання кольору пікселя та порівняння пофарбованих варіантів предмета. Команда сама не відкриває вікно, не зберігає файл та не шукає предметів у світі.

## Точний синтаксис

```text
UO.GetStaticArt(ObjType:Any, Hue:Any) -> Any
```

## Параметри

- `ObjType` — Обов'язковий Graphic/type з розділу static art: ціле 0..65535, рядок з таким числом або збережене ім'я AddType. Наприклад, 0x0EED — арт чарки золота. Це не serial предмета, не координата map/tile і не номер анімації тіла. Щоб отримати арт завантаженого предмета, передайте UO.GetType(item), де item – його serial. При числовому type поза діапазоном виходить порожній масив; невідоме рядкове ім'я викликає помилку перетворення.
- `Hue` — Обов'язкове значення забарвлення: 0 — вихідні кольори арту; позитивне значення - hue із файлів клієнта. Числові рядки допустимі, зокрема результат UO.GetColor(item). Значення обмежується діапазоном 0..65535: негативне перетворюється на 0, занадто велике — на 65535. Тут -1 не означає будь-який колір. Для арту з прапором PartialHue використовується часткове фарбування; для інших – повне. Результат конкретного hue залежить від завантаженої таблиці кольорів.

## Повертає

Array — одномірний масив Integer, кожен елемент 0..255 представляє один байт повного файлу BMP, починаючи з заголовка. Індексація із 0. Це не Boolean, не ID, не шлях, не об'єкт Bitmap і не масив кольорів RGB. Порожній масив означає, що цифровий type неприпустимий, арт відсутня або необхідні ігрові файли не завантажені. Перед читанням заголовка перевіряйте GetArrayLength; порожній масив не дорівнює числу 0.

## Поведінка

- Потрібно рівно два аргументи. Читання виконується з локальних ресурсів клієнта без запиту до сервера. Існування предмета у світі не потрібне. Для mobile число GetType означає body; тут те число адресує інший розділ ресурсів і дає зображення анімації персонажа.
- Формат результату: стиснутий 24-bit BMP. Байти [0] = 66 і [1] = 77 - BM; [2..5] — розмір файлу; [10..13] - початок пікселів, зараз 54; [14..17] - розмір DIB-заголовка, зараз 40; [18..21] - ширина; [22..25] - позитивна висота; [26..27] - 1 площина; [28..29] - 24 біта. Багатобайтові числа записані little-endian.
- Кожен піксель займає три байти у порядку B, G, R. Рядки йдуть знизу нагору і доповнюються нульовими байтами до кратності 4. Довжина рядка = Int((width * 3 + 3) / 4) * 4. Для координат x,y від лівого верхнього кута усунення = 54 + (height - 1 - y) * stride + x * 3. Перед доступом перевіряйте межі та розмір масиву.
- Прозорість вихідного арту не зберігається: тут BMP не містить alpha. Прозоре тло стає чорним, і відрізнити його від вихідного чорного пікселя за результатом не можна. Скріншот екрану, масштабування ігрового вікна, світло, дальність видимості та координати предмета не беруть участь.
- На кожен дзвінок формується масив зображення. Якщо арт потрібний багато разів, збережіть результат змінну і обробляйте його повторно. Не викликайте завантаження/фарбування кожного пікселя всередині циклу. Однакові параметри та постійні файли дають однаковий результат; різні hue не повинні змінювати кожен піксель, особливо у PartialHue.
- Для реального .bmp необхідний двійковий висновок точних байтів без текстового кодування. Звичайний File.WriteLine або JsonSave не створює BMP. Приклади нижче обробляють масив у пам'яті та не обіцяють наявність неіснуючого File.WriteBytes.

### Внутрішні функції: послідовність виконання

Нижче описана реалізація цього двигуна. Імена внутрішніх методів є додатковими командами BASIC.

#### 1. ExecuteClientApiCompatibility

Перетворює ObjType через ResolveType, Hue – числовим перетворенням. Викликає bridge.GetStaticArt.

Кожен результат byte перетворюється на Integer всередині BASIC Array.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. GetStaticArt

На ігровому потоці перевіряє type та завантаження ресурсів. Додає зсув розділу static art, потім читає ArtInfo.

За відсутності пікселів повертає порожній int[]. Позитивні width/height використовуються для заголовка BMP.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetStaticArt`.

#### 3. GetStaticArt

Формує заголовки 54 байта; обмежує hue, враховує PartialHue. Обходить рядки у зворотному порядку та пише BGR з вирівнюванням.

Повертає повний 24-bit BMP як int[]; піксельна прозорість у вихідний формат не переноситься.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetStaticArt`.

Це локальне перетворення ресурсу на масив байтів. Ні відображення вікна, ні збереження диска не входять у команду.


## Приклади

### Перевірити розмір іконки перед обробкою

```vb
FUNCTION ArtSizeField(bytes, offset)
    # Little-endian DWORD; Викликаємо тільки для перевіреного заголовка.
    RETURN bytes[offset] + bytes[offset+1]*256 + bytes[offset+2]*65536 + bytes[offset+3]*16777216
END FUNCTION

SUB Main()
    # 0x0EED - Graphic золота; 0 - вихідне забарвлення.
    VAR bmp = UO.GetStaticArt(0x0EED, 0)
    IF GetArrayLength(bmp) < 54 THEN
        UO.Print("Gold art is unavailable")
        RETURN
    END IF
    VAR width = ArtSizeField(bmp, 18)
    VAR height = ArtSizeField(bmp, 22)
    # Наприклад, ваша сітка розрахована на зображення до 64x64.
    IF width > 64 OR height > 64 THEN
        UO.Print("Use a larger cell for this icon")
        RETURN
    END IF
    UO.Print("Icon fits: " + CStr(width) + " x " + CStr(height))
END SUB
```

**Пояснення параметрів і виконання:**

- ObjType=0x0EED вибирає ресурс, Hue=0 залишає вихідні кольори. Масив перевіряється до читання зсувів 18 та 22. 64 - власна межа прикладу, не обмеження команди.
- ArtSizeField — функція користувача BASIC, не команда UO. Складає чотири байти з вагами 1, 256, 65536, 16777216. Скрипт допомагає вибрати розмір свого осередку; автоматично гамп не створює.

### Обчислити RGB пікселя з урахуванням перевернутих рядків BMP

```vb
FUNCTION ArtPixelRGB(bmp, x, y)
    IF GetArrayLength(bmp) < 54 THEN
        RETURN -1
    END IF
    VAR width = bmp[18] + bmp[19]*256 + bmp[20]*65536 + bmp[21]*16777216
    VAR height = bmp[22] + bmp[23]*256 + bmp[24]*65536 + bmp[25]*16777216
    IF x < 0 OR y < 0 OR x >= width OR y >= height THEN
        RETURN -1
    END IF
    # Int округляє вниз; рядок доповнюється до кратності байт 4.
    VAR stride = Int((width * 3 + 3) / 4) * 4
    VAR offset = 54 + (height - 1 - y) * stride + x * 3
    IF offset + 2 >= GetArrayLength(bmp) THEN
        RETURN -1
    END IF
    # У BMP порядок BGR, а результат функції - число 0xRRGGBB.
    RETURN bmp[offset+2]*65536 + bmp[offset+1]*256 + bmp[offset]
END FUNCTION

SUB Main()
    VAR bmp = UO.GetStaticArt(0x0EED, 0)
    VAR rgb = ArtPixelRGB(bmp, 0, 0)
    IF rgb < 0 THEN
        UO.Print("No pixel at this position")
        RETURN
    END IF
    IF rgb = 0 THEN
        UO.Print("Black pixel: may also be the original transparent background")
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- GetStaticArt повертає BMP; ArtPixelRGB — це окрема функція прикладу для цього формату. x=0,y=0 означає лівий верхній піксель зображення, а не координати світу. Заміна height-1-y обов'язкова через порядок рядків знизу вгору.
- Функція повертає RGB Integer 0..16777215, а -1 використовує лише як свою ознаку відсутності пікселя. Чорний 0 – дійсний колір, не False та не помилка. Тому перевірка IF rgb < 0 відокремлена від IF rgb = 0.

### Порівняти вихідну та пофарбовану версію одного арту

```vb
SUB Main()
    # Завантажуємо два масиви один раз, а не всередині циклу.
    VAR original = UO.GetStaticArt(0x1F03, 0)
    VAR colored = UO.GetStaticArt(0x1F03, 0x0044)
    VAR size = GetArrayLength(original)
    IF size < 54 OR size <> GetArrayLength(colored) THEN
        UO.Print("Cannot compare these art resources")
        RETURN
    END IF
    VAR changed = 0
    # Заголовок пропускаємо; порівнюємо дані зображення.
    FOR offset = 54 TO size - 1
        IF original[offset] <> colored[offset] THEN
            changed = changed + 1
        END IF
    NEXT
    IF changed = 0 THEN
        UO.Print("This hue did not change the exported bytes")
    ELSE
        UO.Print("Changed color bytes: " + CStr(changed))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- 0x1F03 - Graphic Роби; 0 та 0x0044 — вихідний та вибраний hue. Одинаковий Graphic дає однакові розміри. За порожнього результату порівняння не починається.
- changed вважає байти кольорових каналів, що відрізняються, а не предмети і не число пікселів. Один піксель може змінити до трьох байтів. PartialHue, таблиця кольорів та вихідні кольори можуть залишити частину або все зображення колишнім; це не є доказом помилки команди.

---

[ru](API-UO-GetStaticArt) · [en](API-UO-GetStaticArt-en) · [uk](API-UO-GetStaticArt-uk) · [de](API-UO-GetStaticArt-de) · [fr](API-UO-GetStaticArt-fr) · [it](API-UO-GetStaticArt-it) · [es](API-UO-GetStaticArt-es) · [zh-tw](API-UO-GetStaticArt-zh-tw) · [ja](API-UO-GetStaticArt-ja) · [ko](API-UO-GetStaticArt-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
