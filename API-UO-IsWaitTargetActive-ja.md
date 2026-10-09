# UO.IsWaitTargetActive

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

準備された応答が target キューに残っているかどうかを確認します。

## 正確な構文

```text
UO.IsWaitTargetActive() -> Any
```

## パラメーター

引数はありません。

## 戻り値

Integer 1 - オブジェクト、タイル、または次の光景のキャンセルされていない遅延ターゲットがあります。 0 - キューが空です。開いたカーソルがありません。カーソルには TargetPresent/Targeting を使用します。

論理的な結果です。1 = TRUE、0 = FALSE。VAR result = command(...) で保存した後は IF result = TRUE THEN または IF result = 1 THEN、否定時は IF result = FALSE THEN または IF result = 0 THEN と書けます。TRUE/FALSE に引用符は付けません。一度呼び出して保存してください。再呼び出しは動作を繰り返したり、変更後の状態を読んだりする場合があります。

## 動作

- クライアントのキュー全体が読み取られます。複数のプロシージャが同時に実行されている場合、それぞれの応答が考慮されます。
- ゼロのみは保留中の応答がないことを意味します。サーバー上でスキルや呪文が正常に使用されたことを確認するものではありません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

準備された応答が target キューに残っているかどうかを確認します。

登録フォーム:
```text
UO.IsWaitTargetActive() -> Any
```

クライアントのキュー全体が読み取られます。複数のプロシージャが同時に実行されている場合、それぞれの応答が考慮されます。

テストされたフラグメント C#:
```csharp
case "iswaittargetactive": return new InjectionValue(Waiting());
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. Waiting

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

ゼロのみは保留中の応答がないことを意味します。サーバー上でスキルや呪文が正常に使用されたことを確認するものではありません。

テストされたフラグメント C#:
```csharp
public int Waiting() => bridge.GetWaitTargetQueue().Length > 0 ? 1 : 0;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `Waiting`.

#### 3. GetWaitTargetQueue

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

ゼロのみは保留中の応答がないことを意味します。サーバー上でスキルや呪文が正常に使用されたことを確認するものではありません。

テストされたフラグメント C#:
```csharp
public int[] GetWaitTargetQueue() => _manager.GetPendingTargetSerials();
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetWaitTargetQueue`.

Integer 1 - オブジェクト、タイル、または次の光景のキャンセルされていない遅延ターゲットがあります。 0 - キューが空です。開いたカーソルがありません。カーソルには TargetPresent/Targeting を使用します。


## 使用例

### チェックの準備

```vb
# チェックの準備
#
# 準備された応答が target キューに残っているかどうかを確認します。
#
# Integer 1 - オブジェクト、タイル、または次の光景のキャンセルされていない遅延ターゲットがあります。 0
# — キューは空です。開いたカーソルがありません。カーソル使用用
# TargetPresent/Targeting.

SUB Main()
    # WaitTargetSelf の後、サーバー target の前では、1 が予期されます。
    # CancelWaitTarget はキューを削除します。次のチェックでは 0 が返されます。

    UO.WaitTargetSelf()
    UO.Print(STR(UO.IsWaitTargetActive()))
    UO.CancelWaitTarget()
END SUB
```

**パラメーターと実行の説明:**

- WaitTargetSelf の後、サーバー target の前では、1 が予期されます。
- CancelWaitTarget はキューを削除します。次のチェックでは 0 が返されます。

### 応答が消費されるまで待機するように制限されています

```vb
# 応答が消費されるまで待機するように制限されています
#
# 準備された応答が target キューに残っているかどうかを確認します。
#
# Integer 1 - オブジェクト、タイル、または次の光景のキャンセルされていない遅延ターゲットがあります。 0
# — キューは空です。開いたカーソルがありません。カーソル使用用
# TargetPresent/Targeting.

SUB Main()
    # このチェックにはパラメータがありません。 WAIT=50 ミリ秒、最大 20 の期待値。
    # 答えが残っている場合はキャンセルされます。サーバーアクションの結果のチェックを追加します
    # 別に。

    VAR attempts = 0
    WHILE UO.IsWaitTargetActive() AND attempts < 20
        WAIT(50)
        attempts = attempts + 1
    WEND
    IF UO.IsWaitTargetActive() THEN
        UO.CancelWaitTarget()
    END IF
END SUB
```

**パラメーターと実行の説明:**

- このチェックにはパラメータがありません。 WAIT=50 ミリ秒、最大 20 の期待値。
- 答えが残っている場合はキャンセルされます。サーバーアクションの結果のチェックを個別に追加します。

### バーストとサイトの違いを示す

```vb
# バーストとサイトの違いを示す
#
# 準備された応答が target キューに残っているかどうかを確認します。
#
# Integer 1 - オブジェクト、タイル、または次の光景のキャンセルされていない遅延ターゲットがあります。 0
# — キューは空です。開いたカーソルがありません。カーソル使用用
# TargetPresent/Targeting.

SUB Main()
    # 最初の行は遅延応答を示し、2 行目はサイトの状態を示します。
    # カーソルのないキューとキューのないカーソルが可能です。これらの値は交換可能ではありません。

    UO.Print('Queued: ' + STR(UO.IsWaitTargetActive()))
    UO.Print('Cursor: ' + STR(UO.TargetPresent()))
END SUB
```

**パラメーターと実行の説明:**

- 最初の行は遅延応答を示し、2 行目はサイトの状態を示します。
- カーソルのないキューとキューのないカーソルが可能です。これらの値は交換可能ではありません。

---

[ru](API-UO-IsWaitTargetActive) · [en](API-UO-IsWaitTargetActive-en) · [uk](API-UO-IsWaitTargetActive-uk) · [de](API-UO-IsWaitTargetActive-de) · [fr](API-UO-IsWaitTargetActive-fr) · [it](API-UO-IsWaitTargetActive-it) · [es](API-UO-IsWaitTargetActive-es) · [zh-tw](API-UO-IsWaitTargetActive-zh-tw) · [ja](API-UO-IsWaitTargetActive-ja) · [ko](API-UO-IsWaitTargetActive-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
