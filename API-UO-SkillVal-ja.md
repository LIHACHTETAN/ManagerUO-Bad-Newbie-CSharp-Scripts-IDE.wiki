# UO.SkillVal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

legacyのスキル値またはそのモード/増加量を読み取ります。

## 正確な構文

```text
UO.SkillVal(skill:Any, variant:Any) -> Integer
UO.SkillVal(skillName:String) -> Integer
```

## パラメーター

- `variant` — オプションのInteger：0 - 有効値（デフォルト）、1 - 基本値、2 - runtime、3 - ブロッキングモードでのこのスキルの最初の読み取りからの基本値の増加。
- `skillName` — runtime の skillNameToSkillId 辞書にある名前です。例は "Mining"。大文字小文字は無視しますが、空白の削除や _ の置換はしません。この legacy 関数で数値文字列は添字ではありません。不明な名前はメッセージと 0 になります。
- `skill` — runtime の skillNameToSkillId 辞書にある名前です。例は "Mining"。大文字小文字は無視しますが、空白の削除や _ の置換はしません。この legacy 関数で数値文字列は添字ではありません。不明な名前はメッセージと 0 になります。

## 戻り値

Integer。形式 0/1/2 は技能点の 10 分の 1（951 = 95.1）、形式 3 はロック状態 0/1/2、プレイヤーや技能がなければ -1 です。不明な名前・形式は 0。base が runtime の保存済み baseline を下回ると形式 2 は負になります。プレイヤー不在で base=0 の場合も含みます。Boolean ではありません。

## 動作

- variant を選択する前に、SkillBaseVal が取得され、スキルが初めて読み取られる場合は、baseline が保存されます。したがって、variant=0/1/3と読んでも、将来の成長の開始点はvariant=2になります。
- 無効な variant ではメッセージが表示され、0 が返されますが、baseline がすでに作成されている可能性があります。 GetSkillValue/GetSkillCurrentValueの値はDecimalメガネで測定されており、スケールが異なります。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. SkillVal

legacyのスキル値またはそのモード/増加量を読み取ります。

variant を選択する前に、SkillBaseVal が取得され、スキルが初めて読み取られる場合は、baseline が保存されます。したがって、variant=0/1/3と読んでも、将来の成長の開始点はvariant=2になります。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `SkillVal`.

#### 2. ConvertSkillName

variant を選択する前に、SkillBaseVal が取得され、スキルが初めて読み取られる場合は、baseline が保存されます。したがって、variant=0/1/3と読んでも、将来の成長の開始点はvariant=2になります。

無効な variant ではメッセージが表示され、0 が返されますが、baseline がすでに作成されている可能性があります。 GetSkillValue/GetSkillCurrentValueの値はDecimalメガネで測定されており、スケールが異なります。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ConvertSkillName`.

#### 3. SkillVal

無効な variant ではメッセージが表示され、0 が返されますが、baseline がすでに作成されている可能性があります。 GetSkillValue/GetSkillCurrentValueの値はDecimalメガネで測定されており、スケールが異なります。

Integer。形式 0/1/2 は技能点の 10 分の 1（951 = 95.1）、形式 3 はロック状態 0/1/2、プレイヤーや技能がなければ -1 です。不明な名前・形式は 0。base が runtime の保存済み baseline を下回ると形式 2 は負になります。プレイヤー不在で base=0 の場合も含みます。Boolean ではありません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `SkillVal`.

#### 4. SkillBaseVal

無効な variant ではメッセージが表示され、0 が返されますが、baseline がすでに作成されている可能性があります。 GetSkillValue/GetSkillCurrentValueの値はDecimalメガネで測定されており、スケールが異なります。

Integer。形式 0/1/2 は技能点の 10 分の 1（951 = 95.1）、形式 3 はロック状態 0/1/2、プレイヤーや技能がなければ -1 です。不明な名前・形式は 0。base が runtime の保存済み baseline を下回ると形式 2 は負になります。プレイヤー不在で base=0 の場合も含みます。Boolean ではありません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `SkillBaseVal`.

#### 5. SkillLockVal

runtime の skillNameToSkillId 辞書にある名前です。例は "Mining"。大文字小文字は無視しますが、空白の削除や _ の置換はしません。この legacy 関数で数値文字列は添字ではありません。不明な名前はメッセージと 0 になります。

Integer。形式 0/1/2 は技能点の 10 分の 1（951 = 95.1）、形式 3 はロック状態 0/1/2、プレイヤーや技能がなければ -1 です。不明な名前・形式は 0。base が runtime の保存済み baseline を下回ると形式 2 は負になります。プレイヤー不在で base=0 の場合も含みます。Boolean ではありません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `SkillLockVal`.

Integer。形式 0/1/2 は技能点の 10 分の 1（951 = 95.1）、形式 3 はロック状態 0/1/2、プレイヤーや技能がなければ -1 です。不明な名前・形式は 0。base が runtime の保存済み baseline を下回ると形式 2 は負になります。プレイヤー不在で base=0 の場合も含みます。Boolean ではありません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# legacyのスキル値またはそのモード/増加量を読み取ります。
#
# Integer: オプション 0/1/2 - スキル ポイントの 10 分の 1 (951 は 95.1 を意味します);オプション 3 - 0/1/2
# (成長/減少/遮断)。不明なスキル/オプションは 0 を与えるため、Boolean ではありません。

Sub Main()
    # legacyのスキル値またはそのモード/増加量を読み取ります。

    # legacyのスキル値またはそのモード/増加量を読み取ります。
    UO.Print(UO.SkillVal("Mining"))
    UO.Print(UO.SkillVal("Mining", 1))
End Sub
```

**パラメーターと実行の説明:**

- legacyのスキル値またはそのモード/増加量を読み取ります。

### 明示的なオプション

```vb
# 明示的なオプション
#
# legacyのスキル値またはそのモード/増加量を読み取ります。
#
# Integer: オプション 0/1/2 - スキル ポイントの 10 分の 1 (951 は 95.1 を意味します);オプション 3 - 0/1/2
# (成長/減少/遮断)。不明なスキル/オプションは 0 を与えるため、Boolean ではありません。

Sub Main()
    # variantを選択する前に、SkillBaseValを取得し、スキルを初めて読み取る場合は保存してください。
    # baseline。したがって、variant=0/1/3 を読んでも、将来の成長の出発点が設定されます。
    # variant=2.

    # variant を選択する前に、SkillBaseVal が取得され、スキルが初めて読み取られる場合は、baseline が保存されます。したがって、variant=0/1/3と読んでも、将来の成長の開始点はvariant=2になります。
    Dim baseline = UO.SkillVal("Mining", 2)
    UO.Wait(1000)
    UO.Print(UO.SkillVal("Mining", 2) - baseline)
End Sub
```

**パラメーターと実行の説明:**

- variant を選択する前に、SkillBaseVal が取得され、スキルが初めて読み取られる場合は、baseline が保存されます。したがって、variant=0/1/3と読んでも、将来の成長の開始点はvariant=2になります。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# legacyのスキル値またはそのモード/増加量を読み取ります。
#
# Integer: オプション 0/1/2 - スキル ポイントの 10 分の 1 (951 は 95.1 を意味します);オプション 3 - 0/1/2
# (成長/減少/遮断)。不明なスキル/オプションは 0 を与えるため、Boolean ではありません。

Sub Main()
    # 無効な variant ではメッセージが表示され、0 が返されますが、baseline がすでに作成されている可能性があります。価値観
    # GetSkillValue/GetSkillCurrentValueはDecimalメガネで測定されており、スケールが異なります。

    # 無効な variant ではメッセージが表示され、0 が返されますが、baseline がすでに作成されている可能性があります。 GetSkillValue/GetSkillCurrentValueの値はDecimalメガネで測定されており、スケールが異なります。
    Dim lockMode = UO.SkillVal("Mining", 3)
    If lockMode = 2 Then
        UO.Print("Skill locked")
    End If
End Sub
```

**パラメーターと実行の説明:**

- 無効な variant ではメッセージが表示され、0 が返されますが、baseline がすでに作成されている可能性があります。 GetSkillValue/GetSkillCurrentValueの値はDecimalメガネで測定されており、スケールが異なります。

## Skills / Навыки

[Skills / Навыки](Skill-Catalog)

---

[ru](API-UO-SkillVal) · [en](API-UO-SkillVal-en) · [uk](API-UO-SkillVal-uk) · [de](API-UO-SkillVal-de) · [fr](API-UO-SkillVal-fr) · [it](API-UO-SkillVal-it) · [es](API-UO-SkillVal-es) · [zh-tw](API-UO-SkillVal-zh-tw) · [ja](API-UO-SkillVal-ja) · [ko](API-UO-SkillVal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
