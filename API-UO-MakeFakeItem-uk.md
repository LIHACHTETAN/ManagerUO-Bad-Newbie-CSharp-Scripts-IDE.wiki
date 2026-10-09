# UO.MakeFakeItem

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Створює чи змінює лише локальний предмет клієнта.

## Точний синтаксис

```text
UO.MakeFakeItem(type:Any) -> Unit
UO.MakeFakeItem(type:Any, serial:Any) -> Unit
UO.MakeFakeItem(type:Any, serial:Any, count:Any) -> Unit
UO.MakeFakeItem(type:Any, serial:Any, count:Any, color:Any) -> Unit
UO.MakeFakeItem(type:Any, serial:Any, count:Any, color:Any, x:Any) -> Unit
UO.MakeFakeItem(type:Any, serial:Any, count:Any, color:Any, x:Any, y:Any) -> Unit
```

## Параметри

- `type` — Обов'язковий graphic 1..65535; не іменований type через ResolveType: ця legacy-гілка використовує Arg/Integer.
- `serial` — Необов'язковий предмет serial. 0 (за умовчанням) виділяє вільний ID з локального діапазону біля 0x7FFEFFFF; явний item serial може збігтися із вже завантаженим предметом та змінити його локальну модель.
- `count` — Необов'язкова кількість за замовчуванням 1. Непозитивним стає 1; максимум 65535.
- `color` — Необов'язковий hue за замовчуванням 0; обмежується до 0..65535.
- `x` — Необов'язкові світові координати за замовчуванням self; негативні використовують self, потім обмежуються 0..65535. Z завжди поточний Player.Z.
- `y` — Необов'язкові світові координати за замовчуванням self; негативні використовують self, потім обмежуються 0..65535. Z завжди поточний Player.Z.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- CreateFakeItem вимагає Player і припустимий graphic/item serial. GetOrCreateItem повертає локальну модель; якщо вона у контейнері, видаляє зв'язок. Призначає ground container 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false і IsMulti=false.
- Команда Legacy відкидає повернутий serial. Під час 0 виводить повідомлення про помилку. Сервер предмет не створює: дія не дає реального предмета, видобутку чи права перенесення. Для прикладу залишайте serial=0.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteLegacyManualAlias

Створює чи змінює лише локальний предмет клієнта.

CreateFakeItem вимагає Player і припустимий graphic/item serial. GetOrCreateItem повертає локальну модель; якщо вона у контейнері, видаляє зв'язок. Призначає ground container 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false і IsMulti=false.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteLegacyManualAlias`.

#### 2. CreateFakeItem

CreateFakeItem вимагає Player і припустимий graphic/item serial. GetOrCreateItem повертає локальну модель; якщо вона у контейнері, видаляє зв'язок. Призначає ground container 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false і IsMulti=false.

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `CreateFakeItem`.

Команда Legacy відкидає повернутий serial. Під час 0 виводить повідомлення про помилку. Сервер предмет не створює: дія не дає реального предмета, видобутку чи права перенесення. Для прикладу залишайте serial=0.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Створює чи змінює лише локальний предмет клієнта.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Створює чи змінює лише локальний предмет клієнта.

    # Створює чи змінює лише локальний предмет клієнта.
    UO.MakeFakeItem(0x0E21)
End Sub
```

**Пояснення параметрів і виконання:**

- Створює чи змінює лише локальний предмет клієнта.

### Явний варіант

```vb
# Явний варіант
#
# Створює чи змінює лише локальний предмет клієнта.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # CreateFakeItem вимагає Player та допустимий graphic/item serial. GetOrCreateItem повертає
    # локальну модель; якщо вона у контейнері, видаляє зв'язок. Призначає ground container 0xFFFFFFFF,
    # graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false та
    # IsMulti=false.

    # CreateFakeItem вимагає Player і припустимий graphic/item serial. GetOrCreateItem повертає локальну модель; якщо вона у контейнері, видаляє зв'язок. Призначає ground container 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false і IsMulti=false.
    UO.MakeFakeItem(0x0E21, 0, 5, 0)
End Sub
```

**Пояснення параметрів і виконання:**

- CreateFakeItem вимагає Player і припустимий graphic/item serial. GetOrCreateItem повертає локальну модель; якщо вона у контейнері, видаляє зв'язок. Призначає ground container 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false і IsMulti=false.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Створює чи змінює лише локальний предмет клієнта.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Команда Legacy відкидає повернутий serial. Під час 0 виводить повідомлення про помилку. Сервер
    # предмет не створює: дія не дає реального предмета, видобутку чи права перенесення. Для
    # приклад залишайте serial=0.

    # Команда Legacy відкидає повернутий serial. Під час 0 виводить повідомлення про помилку. Сервер предмет не створює: дія не дає реального предмета, видобутку чи права перенесення. Для прикладу залишайте serial=0.
    UO.MakeFakeItem(0x0E21, 0, 1, 0, UO.GetX(), UO.GetY())
End Sub
```

**Пояснення параметрів і виконання:**

- Команда Legacy відкидає повернутий serial. Під час 0 виводить повідомлення про помилку. Сервер предмет не створює: дія не дає реального предмета, видобутку чи права перенесення. Для прикладу залишайте serial=0.

---

[ru](API-UO-MakeFakeItem) · [en](API-UO-MakeFakeItem-en) · [uk](API-UO-MakeFakeItem-uk) · [de](API-UO-MakeFakeItem-de) · [fr](API-UO-MakeFakeItem-fr) · [it](API-UO-MakeFakeItem-it) · [es](API-UO-MakeFakeItem-es) · [zh-tw](API-UO-MakeFakeItem-zh-tw) · [ja](API-UO-MakeFakeItem-ja) · [ko](API-UO-MakeFakeItem-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
