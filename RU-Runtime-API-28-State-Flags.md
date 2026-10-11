[Українська](Runtime-API-28-State-Flags) · [Русский](RU-Runtime-API-28-State-Flags) · [English](EN-Runtime-API-28-State-Flags) · [Deutsch](DE-Runtime-API-28-State-Flags) · [Français](FR-Runtime-API-28-State-Flags) · [Italiano](IT-Runtime-API-28-State-Flags) · [Español](ES-Runtime-API-28-State-Flags) · [繁體中文](ZH-TW-Runtime-API-28-State-Flags) · [日本語](JA-Runtime-API-28-State-Flags) · [한국어](KO-Runtime-API-28-State-Flags)

# Runtime API — Флаги состояния

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Каждая команда открывает карточку с C#-сигнатурами, параметрами и несколькими самостоятельными примерами.

<a id="api-uo-alive"></a>
### [UO.Alive](RU-UO-Topic-character#uo-alive)

[Персонаж](RU-UO-Topic-character)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-dead"></a>
### [UO.Dead](RU-UO-Topic-character#uo-dead)

[Персонаж](RU-UO-Topic-character)

Возвращает true , если персонаж мёртв, false в противном случае.

<a id="api-uo-getalive"></a>
### [UO.GetAlive](RU-UO-Topic-character#uo-getalive)

[Персонаж](RU-UO-Topic-character)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-getdead"></a>
### [UO.GetDead](RU-UO-Topic-character#uo-getdead)

[Персонаж](RU-UO-Topic-character)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-gethidden"></a>
### [UO.GetHidden](RU-UO-Topic-character-Part-2#uo-gethidden)

[Персонаж](RU-UO-Topic-character)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-getpoisoned"></a>
### [UO.GetPoisoned](RU-UO-Topic-character-Part-2#uo-getpoisoned)

[Персонаж](RU-UO-Topic-character)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-hidden"></a>
### [UO.Hidden](RU-UO-Topic-character-Part-2#uo-hidden)

[Персонаж](RU-UO-Topic-character)

мобайл is hidden, use IsHidden .

<a id="api-uo-isalive"></a>
### [UO.IsAlive](RU-UO-Topic-character-Part-3#uo-isalive)

[Персонаж](RU-UO-Topic-character)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-isdead"></a>
### [UO.IsDead](RU-UO-Topic-character-Part-3#uo-isdead)

[Персонаж](RU-UO-Topic-character)

мобайл is dead, false otherwise.

<a id="api-uo-ishidden"></a>
### [UO.IsHidden](RU-UO-Topic-character-Part-3#uo-ishidden)

[Персонаж](RU-UO-Topic-character)

мобайл is hidden (invisible), false otherwise.

<a id="api-uo-ispoisoned"></a>
### [UO.IsPoisoned](RU-UO-Topic-character-Part-3#uo-ispoisoned)

[Персонаж](RU-UO-Topic-character)

мобайл is poisoned, false otherwise.

<a id="api-uo-poison"></a>
### [UO.Poison](RU-UO-Topic-character-Part-3#uo-poison)

[Персонаж](RU-UO-Topic-character)

Применяет Skill Poisoning к бутылке яда и обьекту.

<a id="api-uo-poisoned"></a>
### [UO.Poisoned](RU-UO-Topic-character-Part-3#uo-poisoned)

[Персонаж](RU-UO-Topic-character)

Возвращает true , если собственный персонаж в данный момент отравлен, иначе false .

<a id="api-uo-ticksdead"></a>
### [UO.TicksDead](RU-UO-Topic-character-Part-4#uo-ticksdead)

[Персонаж](RU-UO-Topic-character)

При первом чтении в состоянии смерти сохраняет UO.Timer и возвращает эту метку. Это десятые доли секунды, не длительность с момента смерти; отсутствие зафиксированной смерти даёт 0.
