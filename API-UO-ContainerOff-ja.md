# UO.ContainerOff

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

指定された受信コンテナ runtime をリセットします。

## 正確な構文

```text
UO.ContainerOff() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit - 戻り値はありません。

## 動作

- UnsetReceivingContainer を呼び出し、State.ReceivingContainer=0 を書き込みます。明示的な割り当てのない次の Grab 操作では、バックパックが利用可能な場合はバックパックを使用します。アイテムは移動せず、コンテナ ウィンドウも閉じません。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. UnsetReceivingContainer

指定された受信コンテナ runtime をリセットします。この段階で、`UnsetReceivingContainer` が呼び出されます。 UnsetReceivingContainer を呼び出し、State.ReceivingContainer=0 を書き込みます。明示的な割り当てのない次の Grab 操作では、バックパックが利用可能な場合はバックパックを使用します。アイテムは移動せず、コンテナ ウィンドウも閉じません。

```csharp
public void UnsetReceivingContainer() => bridge.UnsetReceivingContainer();
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `UnsetReceivingContainer`.

#### 2. UnsetReceivingContainer

`UnsetReceivingContainer` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。 `ReceivingContainer` のステータスが読み取られるか変更されます。

```csharp
public void UnsetReceivingContainer() => State.ReceivingContainer = 0;
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `UnsetReceivingContainer`.

外部コマンドの結果: Unit - 戻り値なし。


## 使用例

### 割り当てをリセットする

```vb
# 割り当てをリセットする
#
# 指定された受信コンテナ runtime をリセットします。
#
# Unit - 戻り値はありません。

SUB Main()
    # 状態 ReceivingContainer は 0 になります。

    # 状態 ReceivingContainer は 0 になります。
    UO.ContainerOff()
END SUB
```

**パラメーターと実行の説明:**

- 状態 ReceivingContainer は 0 になります。

### 割り当て後にリセットする

```vb
# 割り当て後にリセットする
#
# 指定された受信コンテナ runtime をリセットします。
#
# Unit - 戻り値はありません。

SUB Main()
    # 割り当てはクリアされます。このアクションによってコンテンツは移動されません。

    # 割り当てはクリアされます。このアクションによってコンテンツは移動されません。
    UO.SetReceivingContainer('backpack')
    UO.ContainerOff()
END SUB
```

**パラメーターと実行の説明:**

- 割り当てはクリアされます。このアクションによってコンテンツは移動されません。

### リセット

```vb
# リセット
#
# 指定された受信コンテナ runtime をリセットします。
#
# Unit - 戻り値はありません。

SUB Main()
    # ヌル状態では、繰り返しリセットできます。

    # ヌル状態では、繰り返しリセットできます。
    UO.ContainerOff()
    UO.ContainerOff()
END SUB
```

**パラメーターと実行の説明:**

- ヌル状態では、繰り返しリセットできます。

---

[ru](API-UO-ContainerOff) · [en](API-UO-ContainerOff-en) · [uk](API-UO-ContainerOff-uk) · [de](API-UO-ContainerOff-de) · [fr](API-UO-ContainerOff-fr) · [it](API-UO-ContainerOff-it) · [es](API-UO-ContainerOff-es) · [zh-tw](API-UO-ContainerOff-zh-tw) · [ja](API-UO-ContainerOff-ja) · [ko](API-UO-ContainerOff-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
