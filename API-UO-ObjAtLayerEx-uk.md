# UO.ObjAtLayerEx

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає предмет/контейнер у заданому шарі у зазначеного завантаженого персонажа.

## Точний синтаксис

```text
UO.ObjAtLayerEx(LayerType:Any, PlayerID:Any) -> Integer
```

## Параметри

- `LayerType` — Числовий номер шару 1..29. Приймається ціле чи числове рядок, наприклад 26 або "0x1A". Строкові імена Rhand/ShopBuyRestock та bare-константи шарів тут не перетворюються на номери. Використовуйте число.
- `PlayerID` — Serial персонажа/mobile, числом, hex-рядком або об'єктним ім'ям, що дозволяється, наприклад "self"/"lasttarget". Graphic/type предмета або ID самого контейнера не підходять.

## Повертає

Integer: serial предмета/контейнера на шарі або 0 при порожньому/невідомому шарі, неприпустимому номері або відсутності завантаженого Mobile. Це не Boolean і номер шару.

## Поведінка

- Читання локальне, без target, покупки, відкриття контейнера та мережного запиту.
- Перевіряється діапазон 1..29. Конвертація невідповідного рядкового параметра може спричинити помилку; довільне ім'я шару не слід передавати замість числа.
- Для власного персонажа з рядковим ім'ям шару доступна окрема UO.ObjAtLayer. Не плутайте layer з world Z, індекс статики або координатою гампа.

### Внутрішні функції: послідовність виконання

Нижче описана реалізація цього двигуна. Імена внутрішніх методів є додатковими командами BASIC.

#### 1. ExecuteClientApiCompatibility

Через локальну Arg дозволяє PlayerID і цифровий LayerType.

Це загальний перетворювач числа/serial, а не ConvertLayer.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. ObjAtLayerEx

На ігровому потоці перевіряє шар 1..29 та шукає Mobile по ID. FindItemByLayer читає слот цього mobile.

Повертає serial із слота, інакше 0.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `ObjAtLayerEx`.

У прикладах показані різні магазинні шари та безпечна обробка відсутнього результату.


## Приклади

### Отримати магазинний контейнер та перерахувати товари

```vb
SUB Main()
    # ShopBuyRestock: vendor layer 26 (0x1A). Сам нічого не купує.
    # lasttarget повинен містити ID обраного продавця NPC.
    VAR vendor = lasttarget
    IF vendor = 0 THEN
        UO.Print("Vendor not selected")
        RETURN
    END IF

    # У ObjAtLayerEx передається номер, не рядок ShopBuyRestock.
    VAR shop = UO.ObjAtLayerEx(26, vendor)
    IF shop = 0 THEN
        UO.Print("ShopBuyRestock container is not loaded")
        RETURN
    END IF
    UO.Print("Shop container ID: " + CStr(shop))

    # Тільки вже завантажений безпосередній вміст. Вкладення не обходяться.
    VAR items = UO.GetContent(shop)
    VAR i = 0
    WHILE i < GetArrayLength(items)
        VAR item = items[i]
        UO.Print(UO.GetName(item) + " | ID: " + CStr(item))
        UO.Print("Graphic: " + CStr(UO.GetType(item)))
        i = i + 1
    WEND
    UO.Print("Loaded entries: " + CStr(GetArrayLength(items)))
END SUB
```

**Пояснення параметрів і виконання:**

- LayerType=26; PlayerID=vendor; shop — контейнер serial. Для GetContent передається shop, а не номер шару.
- Масив індексується із 0 до довжини мінус 1. Кожен елемент - serial. Порожній масив означає відсутність завантажених безпосередніх елементів; покупка не виконується.

### Відібрати товари потрібного graphic та порахувати одиниці

```vb
SUB Main()
    VAR vendor = lasttarget
    IF vendor = 0 THEN
        UO.Print("Vendor not selected")
        RETURN
    END IF
    VAR shop = UO.ObjAtLayerEx(26, vendor)
    IF shop = 0 THEN
        UO.Print("Shop layer is not loaded")
        RETURN
    END IF
    # Демонстраційні тканини graphic. Підставте потрібний graphic/type.
    VAR wantedType = 0x1766
    VAR stacks = 0
    VAR units = 0
    VAR items = UO.GetContent(shop)
    VAR i = 0
    WHILE i < GetArrayLength(items)
        VAR item = items[i]
        IF UO.GetType(item) = wantedType THEN
            stacks = stacks + 1
            # GetQuantity читає кількість одиниць у конкретному стеку.
            units = units + UO.GetQuantity(item)
        END IF
        i = i + 1
    WEND
    UO.Print("Stacks: " + CStr(stacks) + " | Units: " + CStr(units))
END SUB
```

**Пояснення параметрів і виконання:**

- wantedType - graphic, а item - ID окремого предмета. stacks вважає записи/стопки; units складає кількість у них.
- Це читання вже одержаної кількості, а не залишок, гарантований майбутньою покупкою. Ціна тут не призначається.

### Порівняти три магазинні шари через повну процедуру

```vb
SUB Main()
    VAR vendor = lasttarget
    IF vendor = 0 THEN
        UO.Print("Vendor not selected")
        RETURN
    END IF
    # Кожен шар читається окремо. Імена нижче – підписи, номери – параметри API.
    ShowVendorLayer(vendor, 26, "ShopBuyRestock / Rstk")
    ShowVendorLayer(vendor, 27, "ShopBuy / NRstk")
    ShowVendorLayer(vendor, 28, "ShopSell / Sell")
END SUB

SUB ShowVendorLayer(vendor, layerNumber, caption)
    VAR container = UO.ObjAtLayerEx(layerNumber, vendor)
    IF container = 0 THEN
        UO.Print(caption + ": not loaded")
        RETURN
    END IF
    VAR items = UO.GetContent(container)
    UO.Print(caption + " | Container ID: " + CStr(container))
    UO.Print("Loaded entries: " + CStr(GetArrayLength(items)))
END SUB
```

**Пояснення параметрів і виконання:**

- ShowVendorLayer оголошена повністю. vendor - ID NPC, layerNumber - 26/27/28, caption - тільки підпис.
- Контейнери може бути невідомі клієнту. 0 перевіряється до GetContent: явний GetContent(0) означав би запит предметів землі, що не потрібно.

---

[ru](API-UO-ObjAtLayerEx) · [en](API-UO-ObjAtLayerEx-en) · [uk](API-UO-ObjAtLayerEx-uk) · [de](API-UO-ObjAtLayerEx-de) · [fr](API-UO-ObjAtLayerEx-fr) · [it](API-UO-ObjAtLayerEx-it) · [es](API-UO-ObjAtLayerEx-es) · [zh-tw](API-UO-ObjAtLayerEx-zh-tw) · [ja](API-UO-ObjAtLayerEx-ja) · [ko](API-UO-ObjAtLayerEx-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
