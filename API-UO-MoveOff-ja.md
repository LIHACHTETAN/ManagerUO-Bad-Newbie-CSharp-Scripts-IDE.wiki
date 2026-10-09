# UO.MoveOff

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

互換性のある PMove キー ステップを無効にします。

## 正確な構文

```text
UO.MoveOff() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit - 戻り値はありません。別の回線で電話してください。これは true/false ではなく、ステップ数でもありません。

## 動作

- runtime 状態の MoveEnabled フラグを変更します。これはユニバーサル文字ロックではありません。NewMoveXY、MoveXYZ、Step およびマウスはこのフラグによって制御されません。
- MoveOff は、すでに実行中の Pathfinder を停止しません。 MoverStop が必要です。
- 通常のクライアント host では、この状態データは manager.GetPersistentState から取得し、同じ世界・プロファイルのスクリプト、チャット、マクロで共有します。単一スクリプト専用ではありません。別プロセスや明示的に独立した InjectionRuntimeState は別状態です。プロファイルの読み込み・消去で置き換わり、保存した serial は現在の世界で確認が必要です。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. MoveOff

互換性のある PMove キー ステップを無効にします。

登録フォーム:
```text
UO.MoveOff() -> Unit
```

runtime 状態の MoveEnabled フラグを変更します。これはユニバーサル文字ロックではありません。NewMoveXY、MoveXYZ、Step およびマウスはこのフラグによって制御されません。

テストされたフラグメント C#:
```csharp
public void MoveOff() => bridge.EnableMove(false);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `MoveOff`.

#### 2. EnableMove

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

MoveOff は、すでに実行中の Pathfinder を停止しません。 MoverStop が必要です。

テストされたフラグメント C#:
```csharp
public void EnableMove(bool enabled) => State.MoveEnabled = enabled;
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `EnableMove`.

Unit - 戻り値はありません。別の回線で電話してください。これは true/false ではなく、ステップ数でもありません。


## 使用例

### 主要なステップの解決策を変更する

```vb
# 主要なステップの解決策を変更する
#
# 互換性のある PMove キー ステップを無効にします。
#
# Unit - 戻り値はありません。別の回線で電話してください。これは true/false ではなく、数字でもありません
# ステップ。

SUB Main()
    # 議論はありません。
    # PMove フラグは変更されますが、戻り値はありません。

    UO.MoveOff()
END SUB
```

**パラメーターと実行の説明:**

- 議論はありません。
- PMove フラグは変更されますが、戻り値はありません。

### 次の PMove を明示的に許可します。

```vb
# 次の PMove を明示的に許可します。
#
# 互換性のある PMove キー ステップを無効にします。
#
# Unit - 戻り値はありません。別の回線で電話してください。これは true/false ではなく、数字でもありません
# ステップ。

SUB Main()
    # MoveOn には、PMove の前の重要な手順が含まれています。 MoveOff は正常に完了した後にシャットダウンします。
    # これらは連続したコマンドです。無効フラグは、すべての手順の緊急停止を意味するものではありません。

    UO.MoveOn()
    UO.PMove(UO.GetX() + 1, UO.GetY())
    UO.MoveOff()
END SUB
```

**パラメーターと実行の説明:**

- MoveOn には、PMove の前の重要な手順が含まれています。 MoveOff は正常に完了した後にシャットダウンします。
- これらは連続したコマンドです。無効フラグは、すべての手順の緊急停止を意味するものではありません。

### ステップをオフにして自動ルートを個別に削除する

```vb
# ステップをオフにして自動ルートを個別に削除する
#
# 互換性のある PMove キー ステップを無効にします。
#
# Unit - 戻り値はありません。別の回線で電話してください。これは true/false ではなく、数字でもありません
# ステップ。

SUB Main()
    # 2 つのチームは異なる動作メカニズムを制御します。
    # Move() は自動ルートを読み取ります。 MoveEnabled のテストとは考えないでください。

    UO.MoveOff()
    UO.MoverStop()
    UO.Print(STR(UO.Move()))
END SUB
```

**パラメーターと実行の説明:**

- 2 つのチームは異なる動作メカニズムを制御します。
- Move() は自動ルートを読み取ります。 MoveEnabled のテストとは考えないでください。

---

[ru](API-UO-MoveOff) · [en](API-UO-MoveOff-en) · [uk](API-UO-MoveOff-uk) · [de](API-UO-MoveOff-de) · [fr](API-UO-MoveOff-fr) · [it](API-UO-MoveOff-it) · [es](API-UO-MoveOff-es) · [zh-tw](API-UO-MoveOff-zh-tw) · [ja](API-UO-MoveOff-ja) · [ko](API-UO-MoveOff-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
