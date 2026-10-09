# UO.UseSkill

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

サーバーにスキルを名前で使用するように要求します。パラメータは 1 つだけです: skillName。 UO.UseSkill("Hiding") は自分の性格を隠そうとしています。スキルにターゲットが必要な場合は、ゲームサイトでターゲットを選択するか、別のコマンド WaitTargetObject で事前に選択してください。

## 正確な構文

```text
UO.UseSkill(skillName:String) -> Integer
```

## パラメーター

- `skillName` — 必須の行は、"Hiding"、"Anatomy"、"Meditation" などのスキルの正確な英語名です。大文字と小文字は重要ではありません。スペースとアンダースコアは自動的に修正されません。スキル番号、serial、self、距離、notoriety、maxZ、ウェイトはここには転送されません。 [全員の名前](Skill-Catalog)。

## 戻り値

Integer: 1/TRUE - クライアントはリクエストを受け入れました。 0/FALSE - 不明な名前またはローカル障害。これはスキルの成功、スキルの成長、またはステルスの兆候ではありません。ステルスするには、Hidden() を読んでください。 IF UO.UseSkill("Hiding") THEN と書くことも、1/TRUE と比較することもできます。引数が欠落しているか、余分な引数があると呼び出しエラーになります。

## 動作

- 単一形式: UO.UseSkill(skillName)。 2 番目以降のパラメータはありません。検索、ターゲット、待機は他のコマンドによって実行されます。
- Hiding および Meditation では、別のオブジェクトを選択する必要はありません。彼らのために WaitTargetObject を用意しないでください。残りのバーストが次の部外者の視界に反応する可能性があります。
- Anatomy はスコープを使用します。 UseSkill("Anatomy")を呼び出し、マウスで文字を選択します。自動応答の場合、最初に WaitTargetObject を実行し、次に UseSkill を実行します。これにより、サーバーの迅速な応答を見逃すことがなくなります。
- UseSkill は、target キューを作成またはクリアしません。応答を準備した場合は、失敗/タイムアウト時に CancelWaitTarget をクリアします。他の目撃シナリオを同時に実行しないでください。
- Poisoning、Provocation、およびその他のマルチステップ スキルには、追加のターゲット/ツールの個別の処理が必要です。事前に選択された 1 つのオブジェクトでは、スキルは完了しません。
- 辞書に載っている名前は、ツールなしでの使用を保証するものではありません。マイニングにはツールが必要です。呪文はCastによって唱えられます。ルールと成功はサーバーによって決定されます。
- 受け入れられたリクエストは TicksSkill を更新します。チームはステルス、効果、スキルの増加、キューの消費などを期待していません。

### 内部関数: 実行シーケンス

このエンジンの実装については以下で説明します。内部メソッド名は追加の BASIC コマンドではありません。

#### 1. ConvertSkillName

内蔵辞書で大文字と小文字を区別しない名前を検索します。

番号をタイトルに変換しません。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ConvertSkillName`.

#### 2. UseSkillCore

名前を解決し、bridge を呼び出し、受け入れ時に TicksSkill を更新します。

文字の検索は行わず、target も変更しません。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `UseSkillCore`.

#### 3. UseSkill

接続を確認し、リクエスト GameActions.UseSkill をゲーム ストリームに渡します。

承認はサーバー上での成功を証明するものではありません。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `UseSkill`.

以下はスタンドアロンのシナリオです。 UseSkill は常に名前のみを受け取ります。


## 使用例

### Hiding で隠す

```vb
SUB Main()
    IF NOT UO.Connected() OrElse UO.Dead() OrElse UO.Hidden() THEN
        RETURN
    END IF
    IF NOT UO.UseSkill("Hiding") THEN
        UO.Print("Hiding request rejected")
        RETURN
    END IF
    # スキルパラメータではなく一時停止の例。
    WAIT(1000)
    IF UO.Hidden() THEN
        UO.Print("Character is hidden")
    ELSE
        UO.Print("Not hidden yet; check the game journal")
    END IF
END SUB
```

**パラメーターと実行の説明:**

- Hiding が唯一の引数です。 WAIT(1000) は応答する時間を与えます。 Hiddenは受信したフラグを読み取ります。 UseSkill から 1 を返しても、脱出したことにはなりません。

### 別途用意したターゲットを使用したAnatomy

```vb
SUB Main()
    # まず、ゲームサイトを使用して希望のキャラクターを選択します。
    VAR mobile = ASC(UO.GetSerial("lasttarget"), 0)
    IF mobile <= 0 OrElse mobile >= 0x40000000 OrElse NOT UO.Exists(mobile) THEN
        RETURN
    END IF
    UO.CancelWaitTarget()
    TRY
        UO.WaitTargetObject(mobile)
        IF UO.UseSkill("Anatomy") THEN
            WAIT(1500)
        END IF
    FINALLY
        UO.CancelWaitTarget()
    END TRY
END SUB
```

**パラメーターと実行の説明:**

- Anatomy は唯一のパラメータ UseSkill です。 mobile は WaitTargetObject を指します。 ASC は、範囲チェックのために hex 文字列 GetSerial を数値に変換します。 1500 - この例では待機するミリ秒。 Finally は残りのキューをクリアします。ゲーム内の結果 Anatomy を参照してください。

### Meditation とマナの監視

```vb
SUB Main()
    IF NOT UO.Connected() OrElse UO.Dead() THEN
        RETURN
    END IF
    VAR before = UO.Mana()
    IF NOT UO.UseSkill("Meditation") THEN
        UO.Print("Meditation request rejected")
        RETURN
    END IF
    # 動きやその他の活動によって瞑想を妨げないでください。
    WAIT(2000)
    IF UO.Mana() > before THEN
        UO.Print("Mana increased")
    ELSE
        UO.Print("No mana increase observed yet")
    END IF
END SUB
```

**パラメーターと実行の説明:**

- Meditation はターゲットなしで呼び出されます。 before には同じマナが格納され、2000 には観測期間が格納されます。マナの成長には他の理由があるかもしれません。これは瞑想の証拠でも、一定の回復率を約束するものでもありません。

## Skills / Навыки

[Skills / Навыки](Skill-Catalog)

---

[ru](API-UO-UseSkill) · [en](API-UO-UseSkill-en) · [uk](API-UO-UseSkill-uk) · [de](API-UO-UseSkill-de) · [fr](API-UO-UseSkill-fr) · [it](API-UO-UseSkill-it) · [es](API-UO-UseSkill-es) · [zh-tw](API-UO-UseSkill-zh-tw) · [ja](API-UO-UseSkill-ja) · [ko](API-UO-UseSkill-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
