# UO.CancelMove

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

MoveOff を介したスクリプトによるさらなる移動の許可を無効にします。

## 正確な構文

```text
UO.CancelMove() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit - 戻り値はありません。

## 動作

- MoveOff を呼び出し、runtime/manager を MoveEnabled=false 状態にします。再度移動可能にするには、MoveOnが必要です。このコマンドは、すでに送信されたステップをロールバックしません。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteLegacyManualAlias

MoveOff を介したスクリプトによるさらなる移動の許可を無効にします。 MoveOff を呼び出し、runtime/マネージャーを MoveEnabled=false 状態にします。再び移動可能にするには、MoveOnが必要です。このコマンドは、すでに送信されたステップをロールバックしません。

```csharp
case "cancelmove": MoveOff(); break;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteLegacyManualAlias`.

#### 2. MoveOff

`MoveOff` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`EnableMove` が呼び出されます。

```csharp
public void MoveOff() => bridge.EnableMove(false);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `MoveOff`.

#### 3. EnableMove

`EnableMove` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。 `MoveEnabled` のステータスが読み取られるか変更されます。

```csharp
public void EnableMove(bool enabled) => State.MoveEnabled = enabled;
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `EnableMove`.

外部コマンドの結果: Unit - 戻り値なし。


## 使用例

### 動きを拒否する

```vb
# 動きを拒否する
#
# MoveOff を介したスクリプトによるさらなる移動の許可を無効にします。
#
# Unit - 戻り値はありません。

SUB Main()
    # 次のモーション コマンドは、オフになっている解像度を考慮します。

    # 次のモーション コマンドは、オフになっている解像度を考慮します。
    UO.CancelMove()
END SUB
```

**パラメーターと実行の説明:**

- 次のモーション コマンドは、オフになっている解像度を考慮します。

### 再び移動を許可する

```vb
# 再び移動を許可する
#
# MoveOff を介したスクリプトによるさらなる移動の許可を無効にします。
#
# Unit - 戻り値はありません。

SUB Main()
    # MoveOn は明らかに解像度を回復します。

    # MoveOn は明らかに解像度を回復します。
    UO.CancelMove()
    UO.MoveOn()
END SUB
```

**パラメーターと実行の説明:**

- MoveOn は明らかに解像度を回復します。

### 接続がない場合の保護停止

```vb
# 接続がない場合の保護停止
#
# MoveOff を介したスクリプトによるさらなる移動の許可を無効にします。
#
# Unit - 戻り値はありません。

SUB Main()
    # 接続の切断は、後続のステップを禁止する条件として使用されます。

    # 接続の切断は、後続のステップを禁止する条件として使用されます。
    IF NOT UO.Connected THEN
        UO.CancelMove()
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 接続の切断は、後続のステップを禁止する条件として使用されます。

---

[ru](API-UO-CancelMove) · [en](API-UO-CancelMove-en) · [uk](API-UO-CancelMove-uk) · [de](API-UO-CancelMove-de) · [fr](API-UO-CancelMove-fr) · [it](API-UO-CancelMove-it) · [es](API-UO-CancelMove-es) · [zh-tw](API-UO-CancelMove-zh-tw) · [ja](API-UO-CancelMove-ja) · [ko](API-UO-CancelMove-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
