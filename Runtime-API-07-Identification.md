[Українська](Runtime-API-07-Identification) · [Русский](RU-Runtime-API-07-Identification) · [English](EN-Runtime-API-07-Identification) · [Deutsch](DE-Runtime-API-07-Identification) · [Français](FR-Runtime-API-07-Identification) · [Italiano](IT-Runtime-API-07-Identification) · [Español](ES-Runtime-API-07-Identification) · [繁體中文](ZH-TW-Runtime-API-07-Identification) · [日本語](JA-Runtime-API-07-Identification) · [한국어](KO-Runtime-API-07-Identification)

# Runtime API — Ідентифікація

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Кожна команда відкриває картку з C#-сигнатурами, параметрами та кількома самостійними прикладами.

<a id="api-uo-charactertitle"></a>
### [UO.CharacterTitle](API-UO-CharacterTitle)

[Персонаж](UO-Topic-character)

Читає зареєстроване значення поточного стану персонажа/клієнта чи runtime. Тип вказаний у сигнатурі; для запису використовуйте відповідний Set-метод, якщо він зареєстрований.

<a id="api-uo-charname"></a>
### [UO.CharName](API-UO-CharName)

[Персонаж](UO-Topic-character)

Повертає назву поточного персонажа.

<a id="api-uo-chartitle"></a>
### [UO.CharTitle](API-UO-CharTitle)

[Персонаж](UO-Topic-character)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-getrace"></a>
### [UO.GetRace](API-UO-GetRace)

[Персонаж](UO-Topic-character)

Читає зареєстроване значення поточного стану персонажа/клієнта чи runtime. Тип вказаний у сигнатурі; для запису використовуйте відповідний Set-метод, якщо він зареєстрований.

<a id="api-uo-getsex"></a>
### [UO.GetSex](API-UO-GetSex)

[Персонаж](UO-Topic-character)

Читає зареєстроване значення поточного стану персонажа/клієнта чи runtime. Тип вказаний у сигнатурі; для запису використовуйте відповідний Set-метод, якщо він зареєстрований.

<a id="api-uo-info"></a>
### [UO.Info](API-UO-Info)

[Діагностика та самоаналіз](UO-Topic-diagnostics-introspection)

Без аргументу включає локальний приціл для вибору завантаженого предмета чи персонажа. Після вибору відкриває вікно C# Object Information та виводить інформацію до журналу. Форма Info(serial) відразу виводить текст про вказаний об'єкт у журнал і не відкриває інспектор. Якщо інтерактивний вибір недоступний, форма без аргументу використовує lasttarget. Для землі та статичних тайлів служить InfoTile.

<a id="api-uo-infocolor"></a>
### [UO.InfoColor](API-UO-InfoColor)

[Діагностика та самоаналіз](UO-Topic-diagnostics-introspection)

Виводить колір об'єкта в журнал у шістнадцятковому вигляді 0xHHHH. Без аргументу використовується lasttarget; возвращаемого значения нет.

<a id="api-uo-race"></a>
### [UO.Race](API-UO-Race)

[Персонаж](UO-Topic-character)

Повертає расу персонажа у вигляді числового значення (з розширеної інформації про статус).

<a id="api-uo-sex"></a>
### [UO.Sex](API-UO-Sex)

[Персонаж](UO-Topic-character)

Повертає значення статі поточного персонажа.
