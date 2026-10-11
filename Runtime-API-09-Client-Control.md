[Українська](Runtime-API-09-Client-Control) · [Русский](RU-Runtime-API-09-Client-Control) · [English](EN-Runtime-API-09-Client-Control) · [Deutsch](DE-Runtime-API-09-Client-Control) · [Français](FR-Runtime-API-09-Client-Control) · [Italiano](IT-Runtime-API-09-Client-Control) · [Español](ES-Runtime-API-09-Client-Control) · [繁體中文](ZH-TW-Runtime-API-09-Client-Control) · [日本語](JA-Runtime-API-09-Client-Control) · [한국어](KO-Runtime-API-09-Client-Control)

# Runtime API — Керування клієнтом

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Кожна команда відкриває картку з C#-сигнатурами, параметрами та кількома самостійними прикладами.

<a id="api-uo-click"></a>
### [UO.Click](UO-Topic-mouse-keyboard#uo-click)

[Миша та клавіатура](UO-Topic-mouse-keyboard)

Робить одинарне клацання (не плутати із застосуванням прицілу) на об'єкт, що зазвичай викликає ім'я об'єкта.

<a id="api-uo-clickonobject"></a>
### [UO.ClickOnObject](UO-Topic-items#uo-clickonobject)

[Предмети](UO-Topic-items)

Відправляє одиночний клік об'єктом із зазначеним ObjID .

<a id="api-uo-clienthide"></a>
### [UO.ClientHide](UO-Topic-client-ui#uo-clienthide)

[Client UI](UO-Topic-client-ui)

Викликає локальне приховування зазначеного serial через клієнтський bridge. Повертає 1 після виклику, тому цей результат не доводить, що об'єкт існував чи був прихований. Для інтерактивного вибору використовуйте Hide().

<a id="api-uo-hide"></a>
### [UO.Hide](UO-Topic-client-ui#uo-hide)

[Client UI](UO-Topic-client-ui)

Без аргументу включає приціл для локального приховування предмета чи персонажа. Hide(serial) приховує зазначений завантажений об'єкт за клієнта. Себе приховати не можна. Серверний об'єкт не видаляється, навичка Hiding не застосовується; серверні оновлення можуть знову зробити об'єкт видимим.

<a id="api-uo-lclick"></a>
### [UO.LClick](UO-Topic-mouse-keyboard#uo-lclick)

[Миша та клавіатура](UO-Topic-mouse-keyboard)

Переміщує покажчик до x,y і емулює ліве/праве одиночне/подвійне клацання згідно імені команди. Координати відносяться до вікна клієнта, а не клітин ігрового світу.

<a id="api-uo-ldblclick"></a>
### [UO.LDblClick](UO-Topic-mouse-keyboard#uo-ldblclick)

[Миша та клавіатура](UO-Topic-mouse-keyboard)

Переміщує покажчик до x,y і емулює ліве/праве одиночне/подвійне клацання згідно імені команди. Координати відносяться до вікна клієнта, а не клітин ігрового світу.

<a id="api-uo-rclick"></a>
### [UO.RClick](UO-Topic-mouse-keyboard#uo-rclick)

[Миша та клавіатура](UO-Topic-mouse-keyboard)

Переміщує покажчик до x,y і емулює ліве/праве одиночне/подвійне клацання згідно імені команди. Координати відносяться до вікна клієнта, а не клітин ігрового світу.

<a id="api-uo-rdblclick"></a>
### [UO.RDblClick](UO-Topic-mouse-keyboard#uo-rdblclick)

[Миша та клавіатура](UO-Topic-mouse-keyboard)

Переміщує покажчик до x,y і емулює ліве/праве одиночне/подвійне клацання згідно імені команди. Координати відносяться до вікна клієнта, а не клітин ігрового світу.
