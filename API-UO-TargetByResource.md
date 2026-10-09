# UO.TargetByResource

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Ищет предмет по graphic, готовит заданную цель и использует найденный предмет.

## Точный синтаксис

```text
UO.TargetByResource(ObjID:Any, Resource:Any) -> Unit
```

## Параметры

- `ObjID` — Serial/ID объекта: Integer, числовая/hex-строка или установленный алиас, например "lasttarget". Это не graphic/type. До действия проверяйте загруженный объект.
- `Resource` — Graphic/type предмета для поиска, разрешается ResolveType; это не номер поля resource из Pascal API.

## Возвращает

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- В этой реализации FindType(ResolveType(Resource), -1, 0, -1, true) ищет предмет. Если found != 0, сначала bridge.WaitTargetObject(ObjID), затем bridge.UseObject(found).
- Ничего не найдено — ничего не ставится и не используется. Команда не отправляет отдельный resource-target-пакет; scope=0 выбирает предметы с RootContainer=Player.Serial, включая содержимое инвентаря/экипировку; recursive=true передаётся bridge, но эта ветка scope0 сама использует RootContainer.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. ExecuteClientApiCompatibility

Ищет предмет по graphic, готовит заданную цель и использует найденный предмет.

В этой реализации FindType(ResolveType(Resource), -1, 0, -1, true) ищет предмет. Если found != 0, сначала bridge.WaitTargetObject(ObjID), затем bridge.UseObject(found).

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. FindType

В этой реализации FindType(ResolveType(Resource), -1, 0, -1, true) ищет предмет. Если found != 0, сначала bridge.WaitTargetObject(ObjID), затем bridge.UseObject(found).

Ничего не найдено — ничего не ставится и не используется. Команда не отправляет отдельный resource-target-пакет; scope=0 выбирает предметы с RootContainer=Player.Serial, включая содержимое инвентаря/экипировку; recursive=true передаётся bridge, но эта ветка scope0 сама использует RootContainer.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `FindType`.

#### 3. WaitTargetObject

Ничего не найдено — ничего не ставится и не используется. Команда не отправляет отдельный resource-target-пакет; scope=0 выбирает предметы с RootContainer=Player.Serial, включая содержимое инвентаря/экипировку; recursive=true передаётся bridge, но эта ветка scope0 сама использует RootContainer.

Ничего не найдено — ничего не ставится и не используется. Команда не отправляет отдельный resource-target-пакет; scope=0 выбирает предметы с RootContainer=Player.Serial, включая содержимое инвентаря/экипировку; recursive=true передаётся bridge, но эта ветка scope0 сама использует RootContainer.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `WaitTargetObject`.

#### 4. UseObject

Ничего не найдено — ничего не ставится и не используется. Команда не отправляет отдельный resource-target-пакет; scope=0 выбирает предметы с RootContainer=Player.Serial, включая содержимое инвентаря/экипировку; recursive=true передаётся bridge, но эта ветка scope0 сама использует RootContainer.

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `UseObject`.

Ничего не найдено — ничего не ставится и не используется. Команда не отправляет отдельный resource-target-пакет; scope=0 выбирает предметы с RootContainer=Player.Serial, включая содержимое инвентаря/экипировку; recursive=true передаётся bridge, но эта ветка scope0 сама использует RootContainer.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Ищет предмет по graphic, готовит заданную цель и использует найденный предмет.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Ищет предмет по graphic, готовит заданную цель и использует найденный предмет.

    # Ищет предмет по graphic, готовит заданную цель и использует найденный предмет.
    UO.TargetByResource("self", "0x0E21")
End Sub
```

**Разбор параметров и выполнения:**

- Ищет предмет по graphic, готовит заданную цель и использует найденный предмет.

### Явный вариант

```vb
# Явный вариант
#
# Ищет предмет по graphic, готовит заданную цель и использует найденный предмет.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # В этой реализации FindType(ResolveType(Resource), -1, 0, -1, true) ищет предмет. Если found !=
    # 0, сначала bridge.WaitTargetObject(ObjID), затем bridge.UseObject(found).

    # В этой реализации FindType(ResolveType(Resource), -1, 0, -1, true) ищет предмет. Если found != 0, сначала bridge.WaitTargetObject(ObjID), затем bridge.UseObject(found).
    If UO.Exists("lasttarget") Then
        UO.TargetByResource("lasttarget", "0x0E21")
    End If
End Sub
```

**Разбор параметров и выполнения:**

- В этой реализации FindType(ResolveType(Resource), -1, 0, -1, true) ищет предмет. Если found != 0, сначала bridge.WaitTargetObject(ObjID), затем bridge.UseObject(found).

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Ищет предмет по graphic, готовит заданную цель и использует найденный предмет.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Ничего не найдено — ничего не ставится и не используется. Команда не отправляет отдельный
    # resource-target-пакет; scope=0 выбирает предметы с RootContainer=Player.Serial, включая
    # содержимое инвентаря/экипировку; recursive=true передаётся bridge, но эта ветка scope0 сама
    # использует RootContainer.

    # Ничего не найдено — ничего не ставится и не используется. Команда не отправляет отдельный resource-target-пакет; scope=0 выбирает предметы с RootContainer=Player.Serial, включая содержимое инвентаря/экипировку; recursive=true передаётся bridge, но эта ветка scope0 сама использует RootContainer.
    UO.TargetByResource("self", "0x0E21")
    UO.Print(UO.Waiting())
    UO.CancelWaitTarget()
End Sub
```

**Разбор параметров и выполнения:**

- Ничего не найдено — ничего не ставится и не используется. Команда не отправляет отдельный resource-target-пакет; scope=0 выбирает предметы с RootContainer=Player.Serial, включая содержимое инвентаря/экипировку; recursive=true передаётся bridge, но эта ветка scope0 сама использует RootContainer.

---

[ru](API-UO-TargetByResource) · [en](API-UO-TargetByResource-en) · [uk](API-UO-TargetByResource-uk) · [de](API-UO-TargetByResource-de) · [fr](API-UO-TargetByResource-fr) · [it](API-UO-TargetByResource-it) · [es](API-UO-TargetByResource-es) · [zh-tw](API-UO-TargetByResource-zh-tw) · [ja](API-UO-TargetByResource-ja) · [ko](API-UO-TargetByResource-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
