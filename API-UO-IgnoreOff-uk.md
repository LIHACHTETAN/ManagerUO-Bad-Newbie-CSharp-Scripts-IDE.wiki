# UO.IgnoreOff

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Забирає один serial зі звичайного списку ігнорування.

## Точний синтаксис

```text
UO.IgnoreOff(ObjID:Any) -> Unit
```

## Параметри

- `id` — Serial/ID об'єкта: Integer, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.
- `ObjID` — Serial/ID об'єкта: Integer, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.
- `serialOrName` — Serial/ID об'єкта: Integer, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- Bridge.Unignore видаляє ID із State.IgnoredSerials. Інші serial та іменовані фільтри AddIgnoreList не очищаються; предмети не видаляються зі світу.
- локальна зміна фільтра пошуку; пакети не надсилаються.
- У звичайному клієнтському host ці дані стану походять з GetPersistentState менеджера та спільні для скриптів/чату/макросів одного світу/профілю, а не належать одному скрипту. Інший процес або явно окремий InjectionRuntimeState має інший стан. Завантаження/очищення профілю може його замінити; збережені serial потребують перевірки у завантаженому світі.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

Забирає один serial зі звичайного списку ігнорування.

Bridge.Unignore видаляє ID із State.IgnoredSerials. Інші serial та іменовані фільтри AddIgnoreList не очищаються; предмети не видаляються зі світу.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. Unignore

Bridge.Unignore видаляє ID із State.IgnoredSerials. Інші serial та іменовані фільтри AddIgnoreList не очищаються; предмети не видаляються зі світу.

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `Unignore`.

локальна зміна фільтра пошуку; пакети не надсилаються.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Забирає один serial зі звичайного списку ігнорування.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Забирає один serial зі звичайного списку ігнорування.

    # Забирає один serial зі звичайного списку ігнорування.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.IgnoreOff(id)
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Забирає один serial зі звичайного списку ігнорування.

### Явний варіант

```vb
# Явний варіант
#
# Забирає один serial зі звичайного списку ігнорування.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Bridge.Unignore видаляє ID із State.IgnoredSerials. Інші serial та іменовані фільтри
    # AddIgnoreList не очищаються; предмети не видаляються зі світу.

    # Bridge.Unignore видаляє ID із State.IgnoredSerials. Інші serial та іменовані фільтри AddIgnoreList не очищаються; предмети не видаляються зі світу.
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.IgnoreOff(id)
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Bridge.Unignore видаляє ID із State.IgnoredSerials. Інші serial та іменовані фільтри AddIgnoreList не очищаються; предмети не видаляються зі світу.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Забирає один serial зі звичайного списку ігнорування.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # локальна зміна фільтра пошуку; пакети не надсилаються.

    # локальна зміна фільтра пошуку; пакети не надсилаються.
    ApplyToLoaded(UO.GetSerial("lasttarget"))
End Sub

Sub ApplyToLoaded(id)
    # Exists перевіряє лише локальне завантаження об'єкта
    If UO.Exists(id) Then
        UO.IgnoreOff(id)
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- локальна зміна фільтра пошуку; пакети не надсилаються.

---

[ru](API-UO-IgnoreOff) · [en](API-UO-IgnoreOff-en) · [uk](API-UO-IgnoreOff-uk) · [de](API-UO-IgnoreOff-de) · [fr](API-UO-IgnoreOff-fr) · [it](API-UO-IgnoreOff-it) · [es](API-UO-IgnoreOff-es) · [zh-tw](API-UO-IgnoreOff-zh-tw) · [ja](API-UO-IgnoreOff-ja) · [ko](API-UO-IgnoreOff-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
