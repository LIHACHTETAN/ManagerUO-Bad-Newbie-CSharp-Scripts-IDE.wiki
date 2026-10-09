# UO.InParty

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

クライアントの Party ステータスに基づいて、現在のグループの存在を確認します。

## 正確な構文

```text
UO.InParty() -> Integer
```

## パラメーター

引数はありません。

## 戻り値

Integer 1 — Party では、ゼロ以外のリーダー serial が知られています。 Integer 0 - リーダーはいません。これは参加者数やリスト内の自分のキャラクターのインデックスではありません。

論理的な結果です。1 = TRUE、0 = FALSE。VAR result = command(...) で保存した後は IF result = TRUE THEN または IF result = 1 THEN、否定時は IF result = FALSE THEN または IF result = 0 THEN と書けます。TRUE/FALSE に引用符は付けません。一度呼び出して保存してください。再呼び出しは動作を繰り返したり、変更後の状態を読んだりする場合があります。

## 動作

- ローカル クライアント モデルが読み取られます。サーバーへのリクエストはなく、待機や移動もありません。
- 結果は読書の瞬間を指します。 WAIT または別のアクションの後、オブジェクトとそのフラグが変更される場合があります。
- このクライアントは、空ではないリスト行の数だけでなく、Party.Leader もチェックします。招待が受け入れられると、サーバーの更新後にステータスが変わります。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

クライアントの Party ステータスに基づいて、現在のグループの存在を確認します。

登録フォーム:
```text
UO.InParty() -> Integer
```

ローカル クライアント モデルが読み取られます。サーバーへのリクエストはなく、待機や移動もありません。

テストされたフラグメント C#:
```csharp
case "inparty": return new InjectionValue(bridge.InParty());
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. InParty

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

結果は読書の瞬間を指します。 WAIT または別のアクションの後、オブジェクトとそのフラグが変更される場合があります。

テストされたフラグメント C#:
```csharp
public int InParty() => Invoke(() => _world.Party.Leader != 0 ? 1 : 0);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `InParty`.

Integer 1 — Party では、ゼロ以外のリーダー serial が知られています。 Integer 0 - リーダーはいません。これは参加者数やリスト内の自分のキャラクターのインデックスではありません。


## 使用例

### グループの可用性に基づいてスクリプトを分岐します

```vb
# グループの可用性に基づいてスクリプトを分岐します
#
# クライアントの Party ステータスに基づいて、現在のグループの存在を確認します。
#
# Integer 1 — Party では、ゼロ以外のリーダー serial が知られています。 Integer 0 - リーダーはいません。これは数字ではありません
# 参加者ではなく、リスト内の自分のキャラクターのインデックスではありません。

SUB Main()
    # 議論はありません。現在のキャラクターのグループがチェックされます。
    # チームはグループを作成せず、招待を受け入れません。

    IF UO.InParty() THEN
        UO.Print('Party is active')
    ELSE
        UO.Print('No active party')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 議論はありません。現在のキャラクターのグループがチェックされます。
- チームはグループを作成せず、招待を受け入れません。

### 状態を一度保存する

```vb
# 状態を一度保存する
#
# クライアントの Party ステータスに基づいて、現在のグループの存在を確認します。
#
# Integer 1 — Party では、ゼロ以外のリーダー serial が知られています。 Integer 0 - リーダーはいません。これは数字ではありません
# 参加者ではなく、リスト内の自分のキャラクターのインデックスではありません。

SUB Main()
    # inParty — 参加者の数ではなく、数値 Boolean。
    # 変数を再利用しても、変更されたグループは再読み込みされません。

    VAR inParty = UO.InParty()
    UO.Print('Party 1/0: ' + STR(inParty))
END SUB
```

**パラメーターと実行の説明:**

- inParty — 参加者の数ではなく、数値 Boolean。
- 変数を再利用しても、変更されたグループは再読み込みされません。

### 更新を待つのは数回のチェックだけです

```vb
# 更新を待つのは数回のチェックだけです
#
# クライアントの Party ステータスに基づいて、現在のグループの存在を確認します。
#
# Integer 1 — Party では、ゼロ以外のリーダー serial が知られています。 Integer 0 - リーダーはいません。これは数字ではありません
# 参加者ではなく、リスト内の自分のキャラクターのインデックスではありません。

SUB Main()
    # 10 は 200 ミリ秒以上停止しません。サイクルは、コマンドの実行を加えた約 2 秒に制限されます。
    # 待機しても、招待状は送信されず、グループへのメンバーシップも保証されません。

    VAR attempts = 0
    WHILE UO.InParty() = 0 AND attempts < 10
        WAIT(200)
        attempts = attempts + 1
    WEND
    IF UO.InParty() THEN
        UO.Print('Party state received')
    ELSE
        UO.Print('Party still absent')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 10 は 200 ミリ秒以上停止しません。サイクルは、コマンドの実行を加えた約 2 秒に制限されます。
- 待機しても、招待状は送信されず、グループへのメンバーシップも保証されません。

---

[ru](API-UO-InParty) · [en](API-UO-InParty-en) · [uk](API-UO-InParty-uk) · [de](API-UO-InParty-de) · [fr](API-UO-InParty-fr) · [it](API-UO-InParty-it) · [es](API-UO-InParty-es) · [zh-tw](API-UO-InParty-zh-tw) · [ja](API-UO-InParty-ja) · [ko](API-UO-InParty-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
