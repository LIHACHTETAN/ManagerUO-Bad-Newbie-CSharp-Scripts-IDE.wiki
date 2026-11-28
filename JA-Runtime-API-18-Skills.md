[Українська](Runtime-API-18-Skills) · [Русский](RU-Runtime-API-18-Skills) · [English](EN-Runtime-API-18-Skills) · [Deutsch](DE-Runtime-API-18-Skills) · [Français](FR-Runtime-API-18-Skills) · [Italiano](IT-Runtime-API-18-Skills) · [Español](ES-Runtime-API-18-Skills) · [繁體中文](ZH-TW-Runtime-API-18-Skills) · [日本語](JA-Runtime-API-18-Skills) · [한국어](KO-Runtime-API-18-Skills)

# ランタイム API - スキル

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

各チームは、C#-署名、パラメーター、およびいくつかの独立した例を含むカードを開きます。

<a id="api-uo-getskillcap"></a>
### [UO.GetSkillCap](JA-UO-Topic-skills#uo-getskillcap)

[スキル](JA-UO-Topic-skills)

サーバーから受信したスキル制限を読み取ります。


<a id="api-uo-getskillcurrentvalue"></a>
### [UO.GetSkillCurrentValue](JA-UO-Topic-skills#uo-getskillcurrentvalue)

[スキル](JA-UO-Topic-skills)

修飾子付きのスキルの実効値を読み取ります。


<a id="api-uo-getskilllockstate"></a>
### [UO.GetSkillLockState](JA-UO-Topic-skills#uo-getskilllockstate)

[スキル](JA-UO-Topic-skills)

ローカルスキルチェンジモードを読み込みます。


<a id="api-uo-getskillvalue"></a>
### [UO.GetSkillValue](JA-UO-Topic-skills#uo-getskillvalue)

[スキル](JA-UO-Topic-skills)

修飾子なしでスキルの基本値を読み取ります。


<a id="api-uo-setskilllockstate"></a>
### [UO.SetSkillLockState](JA-UO-Topic-skills#uo-setskilllockstate)

[スキル](JA-UO-Topic-skills)

スキルモードへの変更を要求します。


<a id="api-uo-skilllockstate"></a>
### [UO.SkillLockState](JA-UO-Topic-skills#uo-skilllockstate)

[スキル](JA-UO-Topic-skills)

スキルモードへの変更を要求します。


<a id="api-uo-skillval"></a>
### [UO.SkillVal](JA-UO-Topic-skills#uo-skillval)

[スキル](JA-UO-Topic-skills)

スキルまたはそのモード/成長のレガシー値を読み取ります。


<a id="api-uo-ticksskill"></a>
### [UO.TicksSkill](JA-UO-Topic-skills#uo-ticksskill)

[スキル](JA-UO-Topic-skills)

保存されたマークTicksSkillを読み取ります。


<a id="api-uo-useskill"></a>
### [UO.UseSkill](JA-UO-Topic-skills#uo-useskill)

[スキル](JA-UO-Topic-skills)

サーバーにスキルを名前で使用するように要求します。パラメーターは 1 つだけです: skillName。 UO.UseSkill("Hiding") は自分の性格を隠そうとします。スキルにターゲットが必要な場合は、ゲームの照準器でターゲットを選択するか、別のコマンド WaitTargetObject で事前に選択します。
