[Українська](Runtime-API-18-Skills) · [Русский](RU-Runtime-API-18-Skills) · [English](EN-Runtime-API-18-Skills) · [Deutsch](DE-Runtime-API-18-Skills) · [Français](FR-Runtime-API-18-Skills) · [Italiano](IT-Runtime-API-18-Skills) · [Español](ES-Runtime-API-18-Skills) · [繁體中文](ZH-TW-Runtime-API-18-Skills) · [日本語](JA-Runtime-API-18-Skills) · [한국어](KO-Runtime-API-18-Skills)

# ランタイム API - スキル

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

各チームは、C#-署名、パラメーター、およびいくつかの独立した例を含むカードを開きます。

<a id="api-uo-getskillcap"></a>
### [UO.GetSkillCap](JA-UO-Topic-skills#uo-getskillcap)

[スキル](JA-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getskillcurrentvalue"></a>
### [UO.GetSkillCurrentValue](JA-UO-Topic-skills#uo-getskillcurrentvalue)

[スキル](JA-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getskilllockstate"></a>
### [UO.GetSkillLockState](JA-UO-Topic-skills#uo-getskilllockstate)

[スキル](JA-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getskillvalue"></a>
### [UO.GetSkillValue](JA-UO-Topic-skills#uo-getskillvalue)

[スキル](JA-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-setskilllockstate"></a>
### [UO.SetSkillLockState](JA-UO-Topic-skills#uo-setskilllockstate)

[スキル](JA-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-skilllockstate"></a>
### [UO.SkillLockState](JA-UO-Topic-skills#uo-skilllockstate)

[スキル](JA-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-skillval"></a>
### [UO.SkillVal](JA-UO-Topic-skills#uo-skillval)

[スキル](JA-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-ticksskill"></a>
### [UO.TicksSkill](JA-UO-Topic-skills#uo-ticksskill)

[スキル](JA-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-useskill"></a>
### [UO.UseSkill](JA-UO-Topic-skills#uo-useskill)

[スキル](JA-UO-Topic-skills)

呪文/スキルの使用リクエストを送信します。 1 つの引数を持つ文字列形式は、クライアントがリクエストを受け入れた場合は 1 を返し、名前が不明または拒否された場合は 0 を返します。これは、サーバーに対する効果が成功したかどうかを確認するものではありません。ターゲットを含むフォームは、まずターゲットをキューに入れてから、アクションをディスパッチします。 target=0/-1 のコンパクトフォームは、フィルターを使用して文字を検索します。明示的な serial が直接使用されます。最後のフラグ UO.Wait/waitTarget により、ターゲット キューが消費されるのを最大 1000 ミリ秒まで待機できます。タイムアウトが発生すると、0 が返され、キューがクリアされます。フラグはミリ秒単位の持続時間ではありません。
