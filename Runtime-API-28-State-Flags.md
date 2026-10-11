[Українська](Runtime-API-28-State-Flags) · [Русский](RU-Runtime-API-28-State-Flags) · [English](EN-Runtime-API-28-State-Flags) · [Deutsch](DE-Runtime-API-28-State-Flags) · [Français](FR-Runtime-API-28-State-Flags) · [Italiano](IT-Runtime-API-28-State-Flags) · [Español](ES-Runtime-API-28-State-Flags) · [繁體中文](ZH-TW-Runtime-API-28-State-Flags) · [日本語](JA-Runtime-API-28-State-Flags) · [한국어](KO-Runtime-API-28-State-Flags)

# Runtime API — Прапори стану

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Кожна команда відкриває картку з C#-сигнатурами, параметрами та кількома самостійними прикладами.

<a id="api-uo-alive"></a>
### [UO.Alive](API-UO-Alive)

[Персонаж](UO-Topic-character)

Читає зареєстроване значення поточного стану персонажа/клієнта чи runtime. Тип вказаний у сигнатурі; для запису використовуйте відповідний Set-метод, якщо він зареєстрований.

<a id="api-uo-dead"></a>
### [UO.Dead](API-UO-Dead)

[Персонаж](UO-Topic-character)

Повертає true , якщо персонаж мертвий, false в іншому випадку.

<a id="api-uo-getalive"></a>
### [UO.GetAlive](API-UO-GetAlive)

[Персонаж](UO-Topic-character)

Читає зареєстроване значення поточного стану персонажа/клієнта чи runtime. Тип вказаний у сигнатурі; для запису використовуйте відповідний Set-метод, якщо він зареєстрований.

<a id="api-uo-getdead"></a>
### [UO.GetDead](API-UO-GetDead)

[Персонаж](UO-Topic-character)

Читає зареєстроване значення поточного стану персонажа/клієнта чи runtime. Тип вказаний у сигнатурі; для запису використовуйте відповідний Set-метод, якщо він зареєстрований.

<a id="api-uo-gethidden"></a>
### [UO.GetHidden](API-UO-GetHidden)

[Персонаж](UO-Topic-character)

Читає зареєстроване значення поточного стану персонажа/клієнта чи runtime. Тип вказаний у сигнатурі; для запису використовуйте відповідний Set-метод, якщо він зареєстрований.

<a id="api-uo-getpoisoned"></a>
### [UO.GetPoisoned](API-UO-GetPoisoned)

[Персонаж](UO-Topic-character)

Читає зареєстроване значення поточного стану персонажа/клієнта чи runtime. Тип вказаний у сигнатурі; для запису використовуйте відповідний Set-метод, якщо він зареєстрований.

<a id="api-uo-hidden"></a>
### [UO.Hidden](API-UO-Hidden)

[Персонаж](UO-Topic-character)

мобільний прихований, використовуйте IsHidden.

<a id="api-uo-isalive"></a>
### [UO.IsAlive](API-UO-IsAlive)

[Персонаж](UO-Topic-character)

Читає зареєстроване значення поточного стану персонажа/клієнта чи runtime. Тип вказаний у сигнатурі; для запису використовуйте відповідний Set-метод, якщо він зареєстрований.

<a id="api-uo-isdead"></a>
### [UO.IsDead](API-UO-IsDead)

[Персонаж](UO-Topic-character)

мобільний не працює, інакше false.

<a id="api-uo-ishidden"></a>
### [UO.IsHidden](API-UO-IsHidden)

[Персонаж](UO-Topic-character)

мобільний прихований (невидимий), false інакше.

<a id="api-uo-ispoisoned"></a>
### [UO.IsPoisoned](API-UO-IsPoisoned)

[Персонаж](UO-Topic-character)

мобільний отруєний, інакше false.

<a id="api-uo-poison"></a>
### [UO.Poison](API-UO-Poison)

[Персонаж](UO-Topic-character)

Застосовує вміння Отруєння до пляшки з отрутою та предмета.

<a id="api-uo-poisoned"></a>
### [UO.Poisoned](API-UO-Poisoned)

[Персонаж](UO-Topic-character)

Повертає true , якщо власний персонаж у цей момент отруєний, інакше false .

<a id="api-uo-ticksdead"></a>
### [UO.TicksDead](API-UO-TicksDead)

[Персонаж](UO-Topic-character)

При першому читанні в стані смерті зберігає UO.Timer та повертає цю мітку. Це десяті частки секунди, не тривалість з смерті; відсутність зафіксованої смерті дає 0.
