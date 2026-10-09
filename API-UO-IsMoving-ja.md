# UO.IsMoving

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

キャラクターの動きを確認します。

## 正確な構文

```text
UO.IsMoving() -> Integer
```

## パラメーター

引数はありません。

## 戻り値

Integer Boolean (1/0): 1 - 自動 Pathfinder がアクティブであるか、キャラクターのキューにまだステップがあります。 0 - 両方が欠落しているか、キャラクターがロードされていません。これは目標や歩数の達成を確認するものではありません。

論理的な結果です。1 = TRUE、0 = FALSE。VAR result = command(...) で保存した後は IF result = TRUE THEN または IF result = 1 THEN、否定時は IF result = FALSE THEN または IF result = 0 THEN と書けます。TRUE/FALSE に引用符は付けません。一度呼び出して保存してください。再呼び出しは動作を繰り返したり、変更後の状態を読んだりする場合があります。

## 動作

- 受信済みのローカルデータを読み込みます。このリクエストは status をオープンせず、サーバーに更新の送信を強制しません。死亡、マップの遷移、またはオブジェクトの削除後、2 つの呼び出しの間で値が変化する可能性があります。
- これらは読み取り関数です。結果を変数に代入すると、スナップショットが保存されます。キャラクターの特性は変わりません。名前では大文字と小文字が区別されません。必要な数の引数を指定して、示されている形式を正確に使用してください。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. IsMoving

キャラクターの動きを確認します。

登録フォーム:
```text
UO.IsMoving() -> Integer
```

受信済みのローカルデータを読み込みます。このリクエストは status をオープンせず、サーバーに更新の送信を強制しません。死亡、マップの遷移、またはオブジェクトの削除後、2 つの呼び出しの間で値が変化する可能性があります。

テストされたフラグメント C#:
```csharp
public int IsMoving() => bridge.IsMoving();
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `IsMoving`.

#### 2. IsMoving

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

これらは読み取り関数です。結果を変数に代入すると、スナップショットが保存されます。キャラクターの特性は変わりません。名前では大文字と小文字が区別されません。必要な数の引数を指定して、示されている形式を正確に使用してください。

テストされたフラグメント C#:
```csharp
public int IsMoving() => Invoke(() => _world.Player != null && (_world.Player.Pathfinder.AutoWalking || _world.Player.Steps.Count > 0) ? 1 : 0);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `IsMoving`.

Integer Boolean (1/0): 1 - 自動 Pathfinder がアクティブであるか、キャラクターのキューにまだステップがあります。 0 - 両方が欠落しているか、キャラクターがロードされていません。これは目標や歩数の達成を確認するものではありません。


## 使用例

### 自分の状態をチェックする

```vb
# 自分の状態をチェックする
#
# キャラクターの動きを確認します。
#
# Integer Boolean (1/0): 1 - 自動 Pathfinder がアクティブであるか、キューにまだキャラクターが存在します。
# ステップ。 0 - 両方が欠落しているか、キャラクターがロードされていません。これは目標達成を確認するものではなく、
# ステップ数。

SUB Main()
    # 空の括弧は self となります。 active - 番号 1 または 0;メッセージテキストは処理の例として機能します
    # 枝。
    # 1 - 自動 Pathfinder がアクティブであるか、キャラクターのキューにまだステップがあります。 0 - 両方
    # が見つからないか、キャラクターがロードされていません。これは目標の達成や数量を確認するものではありません
    # ステップ。

    VAR active = UO.IsMoving()
    IF active THEN
        UO.Print('State is active')
    ELSE
        UO.Print('State is inactive or unavailable')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 空の括弧は self となります。 active - 番号 1 または 0;メッセージ本文は分岐処理の一例です。
- 1 - 自動 Pathfinder がアクティブであるか、キャラクターのキューにまだステップがあります。 0 - 両方が欠落しているか、キャラクターがロードされていません。これは目標や歩数の達成を確認するものではありません。

### キャラクターの入手可能状況に基づいて確認してください

```vb
# キャラクターの入手可能状況に基づいて確認してください
#
# キャラクターの動きを確認します。
#
# Integer Boolean (1/0): 1 - 自動 Pathfinder がアクティブであるか、キューにまだキャラクターが存在します。
# ステップ。 0 - 両方が欠落しているか、キャラクターがロードされていません。これは目標達成を確認するものではなく、
# ステップ数。

SUB Main()
    # このコマンドにはオブジェクト引数がありません。Exists(self) の後でも、コマンド自体の読み取りのみが行われます。
    # 状態。
    # Exists(self) は、要求されたフラグとは別にプレーヤーのワークロードをチェックします。チェック間
    # 世界は変わることができます。

    IF UO.Exists('self') THEN
        VAR state = UO.IsMoving()
        UO.Print('State 1/0: ' + STR(state))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- このコマンドにはオブジェクト引数がありません。Exists(self) の後でも、コマンド自体の状態のみが読み取られます。
- Exists(self) は、要求されたフラグとは別にプレーヤーのワークロードをチェックします。世界はチェックの間に変わる可能性があります。

### 無限に待つことなく状態の変化に気づくことができます

```vb
# 無限に待つことなく状態の変化に気づくことができます
#
# キャラクターの動きを確認します。
#
# Integer Boolean (1/0): 1 - 自動 Pathfinder がアクティブであるか、キューにまだキャラクターが存在します。
# ステップ。 0 - 両方が欠落しているか、キャラクターがロードされていません。これは目標達成を確認するものではなく、
# ステップ数。

SUB Main()
    # 引数なしの 2 つの呼び出しは self となります。 WAIT(500) - 0.5 秒間一時停止します。
    # 2 つのフラグのスナップショットが比較されます。ショット間のトランジションはスキップされる場合があります。これはサブスクリプションではありません
    # すべてのサーバー イベントに適用されます。

    VAR before = UO.IsMoving()
    WAIT(500)
    VAR after = UO.IsMoving()
    IF before <> after THEN
        UO.Print('State changed from ' + STR(before) + ' to ' + STR(after))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 引数なしの 2 つの呼び出しは self となります。 WAIT(500) - 0.5 秒間一時停止します。
- 2 つのフラグのスナップショットが比較されます。ショット間のトランジションはスキップされる場合があります。すべてのサーバー イベントをサブスクリプションするわけではありません。

---

[ru](API-UO-IsMoving) · [en](API-UO-IsMoving-en) · [uk](API-UO-IsMoving-uk) · [de](API-UO-IsMoving-de) · [fr](API-UO-IsMoving-fr) · [it](API-UO-IsMoving-it) · [es](API-UO-IsMoving-es) · [zh-tw](API-UO-IsMoving-zh-tw) · [ja](API-UO-IsMoving-ja) · [ko](API-UO-IsMoving-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
