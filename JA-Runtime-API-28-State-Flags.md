[Українська](Runtime-API-28-State-Flags) · [Русский](RU-Runtime-API-28-State-Flags) · [English](EN-Runtime-API-28-State-Flags) · [Deutsch](DE-Runtime-API-28-State-Flags) · [Français](FR-Runtime-API-28-State-Flags) · [Italiano](IT-Runtime-API-28-State-Flags) · [Español](ES-Runtime-API-28-State-Flags) · [繁體中文](ZH-TW-Runtime-API-28-State-Flags) · [日本語](JA-Runtime-API-28-State-Flags) · [한국어](KO-Runtime-API-28-State-Flags)

# ランタイム API — ステータス フラグ

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

各チームは、C#-署名、パラメーター、およびいくつかの独立した例を含むカードを開きます。

<a id="api-uo-alive"></a>
### [UO.Alive](JA-UO-Topic-character#uo-alive)

[キャラクター](JA-UO-Topic-character)

現在のキャラクター/クライアントの状態またはランタイムの登録値を読み取ります。タイプは署名で指定されます。書き込むには、適切な Set メソッドが登録されている場合はそれを使用します。

<a id="api-uo-dead"></a>
### [UO.Dead](JA-UO-Topic-character#uo-dead)

[キャラクター](JA-UO-Topic-character)

キャラクターが死亡した場合は true を返し、それ以外の場合は false を返します。

<a id="api-uo-getalive"></a>
### [UO.GetAlive](JA-UO-Topic-character#uo-getalive)

[キャラクター](JA-UO-Topic-character)

現在のキャラクター/クライアントの状態またはランタイムの登録値を読み取ります。タイプは署名で指定されます。書き込むには、適切な Set メソッドが登録されている場合はそれを使用します。

<a id="api-uo-getdead"></a>
### [UO.GetDead](JA-UO-Topic-character#uo-getdead)

[キャラクター](JA-UO-Topic-character)

現在のキャラクター/クライアントの状態またはランタイムの登録値を読み取ります。タイプは署名で指定されます。書き込むには、適切な Set メソッドが登録されている場合はそれを使用します。

<a id="api-uo-gethidden"></a>
### [UO.GetHidden](JA-UO-Topic-character-Part-2#uo-gethidden)

[キャラクター](JA-UO-Topic-character)

現在のキャラクター/クライアントの状態またはランタイムの登録値を読み取ります。タイプは署名で指定されます。書き込むには、適切な Set メソッドが登録されている場合はそれを使用します。

<a id="api-uo-getpoisoned"></a>
### [UO.GetPoisoned](JA-UO-Topic-character-Part-2#uo-getpoisoned)

[キャラクター](JA-UO-Topic-character)

現在のキャラクター/クライアントの状態またはランタイムの登録値を読み取ります。タイプは署名で指定されます。書き込むには、適切な Set メソッドが登録されている場合はそれを使用します。

<a id="api-uo-hidden"></a>
### [UO.Hidden](JA-UO-Topic-character-Part-3#uo-hidden)

[キャラクター](JA-UO-Topic-character)

携帯電話は非表示になっています。 IsHidden を使用してください。

<a id="api-uo-isalive"></a>
### [UO.IsAlive](JA-UO-Topic-character-Part-3#uo-isalive)

[キャラクター](JA-UO-Topic-character)

現在のキャラクター/クライアントの状態またはランタイムの登録値を読み取ります。タイプは署名で指定されます。書き込むには、適切な Set メソッドが登録されている場合はそれを使用します。

<a id="api-uo-isdead"></a>
### [UO.IsDead](JA-UO-Topic-character-Part-3#uo-isdead)

[キャラクター](JA-UO-Topic-character)

携帯電話は停止しています。そうでない場合は false です。

<a id="api-uo-ishidden"></a>
### [UO.IsHidden](JA-UO-Topic-character-Part-3#uo-ishidden)

[キャラクター](JA-UO-Topic-character)

モバイルは非表示 (非表示)、それ以外の場合は false です。

<a id="api-uo-ispoisoned"></a>
### [UO.IsPoisoned](JA-UO-Topic-character-Part-3#uo-ispoisoned)

[キャラクター](JA-UO-Topic-character)

携帯電話は汚染されています。そうでない場合は、false です。

<a id="api-uo-poison"></a>
### [UO.Poison](JA-UO-Topic-character-Part-4#uo-poison)

[キャラクター](JA-UO-Topic-character)

毒瓶とオブジェクトにスキル毒を適用します。

<a id="api-uo-poisoned"></a>
### [UO.Poisoned](JA-UO-Topic-character-Part-4#uo-poisoned)

[キャラクター](JA-UO-Topic-character)

自分のキャラクターが現在毒されている場合は true を返し、それ以外の場合は false を返します。

<a id="api-uo-ticksdead"></a>
### [UO.TicksDead](JA-UO-Topic-character-Part-4#uo-ticksdead)

[キャラクター](JA-UO-Topic-character)

デス状態での最初の読み取り時に、UO.Timer を保存し、そのラベルを返します。これらは 10 分の 1 秒であり、死の瞬間からの長さではありません。記録された死亡がない場合、0 が与えられます。
