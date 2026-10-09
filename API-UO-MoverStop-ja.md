# UO.MoverStop

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

自動ルート Pathfinder を停止します。

## 正確な構文

```text
UO.MoverStop() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit - 戻り値はありません。別の回線で電話してください。これは true/false ではなく、ステップ数でもありません。

## 動作

- ローカル自動移動を削除します。すでに送信されたステップとサーバーの確認は取り消されません。
- これは TerminateAll ではありません。スクリプトの残りの行と他のプロシージャの実行は続行されます。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

自動ルート Pathfinder を停止します。

登録フォーム:
```text
UO.MoverStop() -> Unit
```

ローカル自動移動を削除します。すでに送信されたステップとサーバーの確認は取り消されません。

テストされたフラグメント C#:
```csharp
case "moverstop": bridge.StopMoving(); return InjectionValue.Unit;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. StopMoving

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

これは TerminateAll ではありません。スクリプトの残りの行と他のプロシージャの実行は続行されます。

テストされたフラグメント C#:
```csharp
public void StopMoving() => Invoke(() =>
        {
            _manager.StopFollowing();
            _world.Player?.Pathfinder.StopAutoWalk();
        });
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `StopMoving`.

Unit - 戻り値はありません。別の回線で電話してください。これは true/false ではなく、ステップ数でもありません。


## 使用例

### ルートを削除する

```vb
# ルートを削除する
#
# 自動ルート Pathfinder を停止します。
#
# Unit - 戻り値はありません。別の回線で電話してください。これは true/false ではなく、数字でもありません
# ステップ。

SUB Main()
    # 議論はありません。
    # コマンドは成功コードを返しません。

    UO.MoverStop()
END SUB
```

**パラメーターと実行の説明:**

- 議論はありません。
- コマンドは成功コードを返しません。

### ルートがアクティブな場合のみ停止します

```vb
# ルートがアクティブな場合のみ停止します
#
# 自動ルート Pathfinder を停止します。
#
# Unit - 戻り値はありません。別の回線で電話してください。これは true/false ではなく、数字でもありません
# ステップ。

SUB Main()
    # Move()は自動動作を読み取ります。
    # Print — ローカル スクリプト メッセージ。サーバーの確認ではありません。

    IF UO.Move() THEN
        UO.MoverStop()
        UO.Print('Route stopped')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- Move()は自動動作を読み取ります。
- Print — ローカル スクリプト メッセージ。サーバーの確認ではありません。

### 動きを止めて位置を確認する

```vb
# 動きを止めて位置を確認する
#
# 自動ルート Pathfinder を停止します。
#
# Unit - 戻り値はありません。別の回線で電話してください。これは true/false ではなく、数字でもありません
# ステップ。

SUB Main()
    # WAIT=100 ミリ秒により、クライアントは次のイベントを処理できるようになります。
    # 停止後、座標は個別に読み取られます。遅延はすべてのネットワークの受信を保証するものではありません
    # 確認。

    UO.MoverStop()
    WAIT(100)
    UO.Print(STR(UO.GetX()) + ',' + STR(UO.GetY()))
END SUB
```

**パラメーターと実行の説明:**

- WAIT=100 ミリ秒により、クライアントは次のイベントを処理できるようになります。
- 停止後、座標は個別に読み取られます。この遅延によって、すべてのネットワーク確認応答が受信されることが保証されるわけではありません。

---

[ru](API-UO-MoverStop) · [en](API-UO-MoverStop-en) · [uk](API-UO-MoverStop-uk) · [de](API-UO-MoverStop-de) · [fr](API-UO-MoverStop-fr) · [it](API-UO-MoverStop-it) · [es](API-UO-MoverStop-es) · [zh-tw](API-UO-MoverStop-zh-tw) · [ja](API-UO-MoverStop-ja) · [ko](API-UO-MoverStop-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
