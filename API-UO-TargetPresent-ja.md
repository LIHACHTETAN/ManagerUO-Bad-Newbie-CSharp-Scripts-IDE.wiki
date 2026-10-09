# UO.TargetPresent

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

クライアント内のアクティブなターゲット選択カーソルを確認します。

## 正確な構文

```text
UO.TargetPresent() -> Any
```

## パラメーター

引数はありません。

## 戻り値

Integer 1 — TargetManager.IsTargeting がインストールされています。 0 - アクティブなカーソルがありません。ローカルの callback サイトも考慮されます。これは、serial またはキュー状態 WaitTarget ではありません。

論理的な結果です。1 = TRUE、0 = FALSE。VAR result = command(...) で保存した後は IF result = TRUE THEN または IF result = 1 THEN、否定時は IF result = FALSE THEN または IF result = 0 THEN と書けます。TRUE/FALSE に引用符は付けません。一度呼び出して保存してください。再呼び出しは動作を繰り返したり、変更後の状態を読んだりする場合があります。

## 動作

- 状態を 1 回読み取ります。カーソルが表示されるのを待ちません。
- ゲームアクションの後にサーバーの十字線を待つには、WaitForTarget を使用します。ローカル結果の場合は、ClientRequest* - WaitForClientTargetResponse。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

クライアント内のアクティブなターゲット選択カーソルを確認します。

登録フォーム:
```text
UO.TargetPresent() -> Any
```

状態を 1 回読み取ります。カーソルが表示されるのを待ちません。

テストされたフラグメント C#:
```csharp
case "targetpresent": return new InjectionValue(IsTargeting());
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. IsTargeting

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

ゲームアクションの後にサーバーの十字線を待つには、WaitForTarget を使用します。ローカル結果の場合は、ClientRequest* - WaitForClientTargetResponse。

テストされたフラグメント C#:
```csharp
public int IsTargeting() => bridge.IsTargeting();
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `IsTargeting`.

#### 3. IsTargeting

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

ゲームアクションの後にサーバーの十字線を待つには、WaitForTarget を使用します。ローカル結果の場合は、ClientRequest* - WaitForClientTargetResponse。

テストされたフラグメント C#:
```csharp
public int IsTargeting() => Invoke(() => _world.TargetManager.IsTargeting ? 1 : 0);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `IsTargeting`.

Integer 1 — TargetManager.IsTargeting がインストールされています。 0 - アクティブなカーソルがありません。ローカルの callback サイトも考慮されます。これは、serial またはキュー状態 WaitTarget ではありません。


## 使用例

### ステータスを表示

```vb
# ステータスを表示
#
# クライアント内のアクティブなターゲット選択カーソルを確認します。
#
# Integer 1 — TargetManager.IsTargeting がインストールされています。 0 - アクティブなカーソルがありません。それも考慮されます
# 地元のcallbackサイト。これは、serial またはキュー状態 WaitTarget ではありません。

SUB Main()
    # 議論はありません。
    # 1 または 0 を出力します。

    UO.Print(STR(UO.TargetPresent()))
END SUB
```

**パラメーターと実行の説明:**

- 議論はありません。
- 1 または 0 を出力します。

### オープンカーソルをキャンセル

```vb
# オープンカーソルをキャンセル
#
# クライアント内のアクティブなターゲット選択カーソルを確認します。
#
# Integer 1 — TargetManager.IsTargeting がインストールされています。 0 - アクティブなカーソルがありません。それも考慮されます
# 地元のcallbackサイト。これは、serial またはキュー状態 WaitTarget ではありません。

SUB Main()
    # 状態はアクティブ カーソルによってチェックされます。
    # このクライアントの CancelTarget も、準備された応答をクリアします。

    IF UO.TargetPresent() THEN
        UO.CancelTarget()
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 状態はアクティブ カーソルによってチェックされます。
- このクライアントの CancelTarget も、準備された応答をクリアします。

### ゲームアクションをリクエストした後

```vb
# ゲームアクションをリクエストした後
#
# クライアント内のアクティブなターゲット選択カーソルを確認します。
#
# Integer 1 — TargetManager.IsTargeting がインストールされています。 0 - アクティブなカーソルがありません。それも考慮されます
# 地元のcallbackサイト。これは、serial またはキュー状態 WaitTarget ではありません。

SUB Main()
    # UseSkill はスキルをリクエストし、WaitForTarget は 3000 ミリ秒まで待機します。
    # TargetToObject はアクティブ サーバー target にのみ応答します。タイムアウトの場合、ブランチは
    # が走っています。

    UO.UseSkill('Anatomy')
    IF UO.WaitForTarget(3000) THEN
        IF UO.TargetPresent() THEN
            UO.TargetToObject('self')
        END IF
    END IF
END SUB
```

**パラメーターと実行の説明:**

- UseSkill はスキルをリクエストし、WaitForTarget は 3000 ミリ秒まで待機します。
- TargetToObject はアクティブ サーバー target にのみ応答します。タイムアウトが発生した場合、分岐は実行されません。

---

[ru](API-UO-TargetPresent) · [en](API-UO-TargetPresent-en) · [uk](API-UO-TargetPresent-uk) · [de](API-UO-TargetPresent-de) · [fr](API-UO-TargetPresent-fr) · [it](API-UO-TargetPresent-it) · [es](API-UO-TargetPresent-es) · [zh-tw](API-UO-TargetPresent-zh-tw) · [ja](API-UO-TargetPresent-ja) · [ko](API-UO-TargetPresent-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
