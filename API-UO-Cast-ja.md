# UO.Cast

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

名前で呪文の使用を要求します。パラメーターは 1 つだけです: spellName、たとえば UO.Cast("Heal")。ターゲットは個別に選択されます。マウスで表示された十字線を使用するか、Cast の前の WaitTargetObject を使用して選択します。リクエストを受け入れても、効果が成功したことは確認されません。

## 正確な構文

```text
UO.Cast(spellName:String) -> Integer
```

## パラメーター

- `spellName` — 必須の行は、呪文の英語名を引用符で囲んで指定します: "Heal"、"Cure"、"Greater Heal"。名前はインターフェイスとともに翻訳されません。この辞書は、組み込みのエイリアスや綴りの単語も認識します。文字列 "29"、target、距離、notoriety、maxZ、待機を含む数値 ID は、Cast のパラメーターではありません。 [すべての名前と学校](Spell-Catalog)。

## 戻り値

Integer: 1/TRUE - クライアントはリクエストを受け入れました。 0/FALSE - 名前が認識されないか、リクエストがローカルで拒否されました。 IF UO.Cast("Heal") THEN と書くことも、1/TRUE と比較することもできます。これらは ID の呪文や治癒/ダメージの証明ではありません。引数が欠落しているか、余分な引数があるとエラーが発生します。このコマンドは、呪文を狙って完了することを期待していません。

## 動作

- 単一形式: UO.Cast(spellName)。 2 番目以降の引数はありません。ターゲットの検索、応答の準備、待機、クリアは別のコマンドで実行されます。
- 手動で選択するには、前の CancelWaitTarget キューをクリアし、Cast を呼び出して、十字線で目的のオブジェクトをクリックします。 Cast 自体はキューをクリアしません。スクリプトによって事前にキューが準備されている可能性があります。
- 自動ターゲットの場合は、最初に WaitTargetObject(serial/alias) を呼び出し、次に Cast(name) を呼び出します。この順序により、サーバーの素早い狙いに対応することができます。範囲のない呪文については、答えを用意しないでください。
- サーバーは、呪文の利用可能性、リソース、有効なターゲット、範囲、効果を決定します。肯定的な結果は、ローカルでのリクエストの受け入れを確認するだけです。
- サーバーに障害が発生した場合、準備されたキューは無人のままになる可能性があります。制限された待機またはローカル障害の後に、CancelWaitTarget を削除します。他のスクリプトを target と並行して実行しないでください。
- 受け入れられたリクエストは TicksSpell を更新します。 Cast は、HP のアニメーション、修復、または変更を待ちません。カタログ ID では内部プロトコルについて説明していますが、引数内の名前は置き換えられません。

### 内部関数: 実行シーケンス

このエンジンの実装については以下で説明します。内部メソッド名は追加の BASIC コマンドではありません。

#### 1. Cast

名前の代わりに数値指定を拒否し、CastCore を呼び出します。

1/0 を返します。パラメータ target が登録されていません。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `Cast`.

#### 2. ConvertSpellName

クライアントブックおよび組み込み辞書全体で名前/エイリアスを解決します。

送信時には内部IDが使用されます。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ConvertSpellName`.

#### 3. CastCore

bridge.Cast を呼び出し、受け入れ時に TicksSpell を更新します。

ターゲットのキューは変更されません。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CastCore`.

#### 4. Cast

ID、接続と切断を確認し、CastSpell をゲーム ストリームに転送します。

リクエストを受け入れても効果は確認されません。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Cast`.

以下の CastAtObject は完全なカスタム関数です。独自のパラメータがあり、UO.Cast は内部で名前を 1 つだけ取得します。


## 使用例

### Cure: マウスでターゲットを選択

```vb
SUB Main()
    # Cure は、Cast の唯一の引数です。起動後、ゲームサイトでキャラクターを選択します。サーバー障害とゲーム内の結果を確認してください。
    UO.CancelWaitTarget()
    IF UO.Cast("Cure") THEN
        UO.Print("Choose the character with the spell cursor")
    ELSE
        UO.Print("Cure request rejected")
    END IF
END SUB
```

**パラメーターと実行の説明:**

- Cure は、Cast の唯一の引数です。起動後、ゲームサイトでキャラクターを選択します。サーバー障害とゲーム内の結果を確認してください。

### Heal: 自分自身の別のターゲット

```vb
SUB Main()
    UO.CancelWaitTarget()
    TRY
        # ターゲットは、キャスト リクエストの前に別のコマンドによって設定されます。
        UO.WaitTargetObject("self")
        IF UO.Cast("Heal") THEN
            WAIT(3000)
        END IF
    FINALLY
        UO.CancelWaitTarget()
    END TRY
END SUB
```

**パラメーターと実行の説明:**

- self — 引数 WaitTargetObject; Heal は、Cast の唯一の引数です。 3000 - この例ではスコープに 3 秒かかりますが、治療の完了を保証するものではありません。 Finally は、失敗しても残りの応答を削除します。

### 選択した味方に対するフル機能

```vb
SUB Main()
    # まず、回復するキャラクターを選択します。
    VAR target = ASC(UO.GetSerial("lasttarget"), 0)
    IF CastAtObject("Greater Heal", target, 4000) THEN
        UO.Print("Request sent; verify healing in the game")
    END IF
END SUB

FUNCTION CastAtObject(spellName, target, cleanupDelayMs)
    IF NOT UO.Connected() OrElse UO.Dead() OrElse target <= 0 OrElse NOT UO.Exists(target) THEN
        RETURN FALSE
    END IF
    VAR accepted = FALSE
    UO.CancelWaitTarget()
    TRY
        UO.WaitTargetObject(target)
        accepted = UO.Cast(spellName)
        IF accepted THEN
            WAIT(cleanupDelayMs)
        END IF
    FINALLY
        UO.CancelWaitTarget()
    END TRY
    RETURN accepted
END FUNCTION
```

**パラメーターと実行の説明:**

- spellName、target、cleanupDelayMs - 関数 CastAtObject のパラメーター。UO.Cast をオーバーロードしません。内部的には、Cast は spellName のみを受け入れます。 ASC は文字列 ID を数値に変換します。 4000 - キュークリアの遅延。 TRUE は、処理の成功ではなく、要求の受け入れを意味します。

## Spells / Заклинания

[Spells / Заклинания](Spell-Catalog)

---

[ru](API-UO-Cast) · [en](API-UO-Cast-en) · [uk](API-UO-Cast-uk) · [de](API-UO-Cast-de) · [fr](API-UO-Cast-fr) · [it](API-UO-Cast-it) · [es](API-UO-Cast-es) · [zh-tw](API-UO-Cast-zh-tw) · [ja](API-UO-Cast-ja) · [ko](API-UO-Cast-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
