# remain

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

UseRec のロガー SetRec によって保存された 1 つのアクションをチェックします。

## 正確な構文

```text
remain() -> Integer
```

## パラメーター

引数はありません。

## 戻り値

Integer Boolean: 1 - 保存されたアクション文字列は空ではありません。 0 - レコードがありません。これはキューカウンター、残りの再生数、時間ではありません。 UseRec を呼び出してもレコードは消費されません。remain を呼び出した後は、1 が残ります。

## 動作

- SetRec は前のエントリをクリアし、次にサポートされる legacy コマンドのキャプチャを有効にします。 1 回キャプチャすると、記録は無効になります。アクションの名前と型指定された引数は保持されます。
- remain はレコードの存在のみを読み取ります。ディレクトリには別の名前 UO.Remain がありません。remain() を呼び出してください。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. Remain

UseRec のロガー SetRec によって保存された 1 つのアクションをチェックします。 SetRec は前のエントリをクリアし、次にサポートされる legacy コマンドのキャプチャを有効にします。 1 回キャプチャすると、記録は無効になります。アクションの名前と型指定された引数は保持されます。 remain はレコードの存在のみを読み取ります。ディレクトリには別の名前 UO.Remain がありません。remain() を呼び出してください。

```csharp
public int Remain() => UO.RecordedActionRemain();
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 機能 `Remain`.

外部コマンドの結果: Integer Boolean: 1 - 保存されたアクション行は空ではありません、0 - レコードはありません。これはキューカウンター、残りの再生数、時間ではありません。 UseRec を呼び出してもレコードは消費されません。remain を呼び出した後は、1 が残ります。


## 使用例

### 空室状況を表示

```vb
# 空室状況を表示
#
# UseRec のロガー SetRec によって保存された 1 つのアクションをチェックします。
#
# Integer Boolean: 1 - 保存されたアクション文字列は空ではありません。 0 - レコードがありません。これはキューカウンター、残りの再生数、時間ではありません。
# UseRec を呼び出してもレコードは消費されません。remain を呼び出した後は、1 が残ります。

SUB Main()
    # 引数はありません。この runtime の保存されたアクションがチェックされます。
    # 1 は空ではないレコードを意味し、0 はレコードが存在しないことを意味します。

    # 引数はありません。この runtime の保存されたアクションがチェックされます。
    VAR available = remain()
    UO.Print('Recording available 1/0: ' + STR(available))
END SUB
```

**パラメーターと実行の説明:**

- 引数はありません。この runtime の保存されたアクションがチェックされます。
- 1 は空ではないレコードを意味し、0 はレコードが存在しないことを意味します。

### ローカルオブジェクト名の設定を記録して繰り返す

```vb
# ローカルオブジェクト名の設定を記録して繰り返す
#
# UseRec のロガー SetRec によって保存された 1 つのアクションをチェックします。
#
# Integer Boolean: 1 - 保存されたアクション文字列は空ではありません。 0 - レコードがありません。これはキューカウンター、残りの再生数、時間ではありません。
# UseRec を呼び出してもレコードは消費されません。remain を呼び出した後は、1 が残ります。

SUB Main()
    # SetRec は、最初に古いアクションをクリアします。次の SetDefault は、名前 saved_bag と引数 backpack で保存されます。
    # UseRec は保存された SetDefault を繰り返します。録音は引き続き利用可能です。これはオブジェクトの転送ではありません。

    # SetRec は、最初に古いアクションをクリアします。次の SetDefault は、名前 saved_bag と引数 backpack で保存されます。
    UO.SetRec()
    UO.SetDefault('saved_bag', 'backpack')
    IF remain() = 1 THEN
        UO.UseRec()
    END IF
END SUB
```

**パラメーターと実行の説明:**

- SetRec は、最初に古いアクションをクリアします。次の SetDefault は、名前 saved_bag と引数 backpack で保存されます。
- UseRec は保存された SetDefault を繰り返します。録音は引き続き利用可能です。これはオブジェクトの転送ではありません。

### レコードをリセットしてキャプチャ前にステータスを確認する

```vb
# レコードをリセットしてキャプチャ前にステータスを確認する
#
# UseRec のロガー SetRec によって保存された 1 つのアクションをチェックします。
#
# Integer Boolean: 1 - 保存されたアクション文字列は空ではありません。 0 - レコードがありません。これはキューカウンター、残りの再生数、時間ではありません。
# UseRec を呼び出してもレコードは消費されません。remain を呼び出した後は、1 が残ります。

SUB Main()
    # SetRec の直後、エントリーラインは空です。
    # available は 0 を受信します。レコーダーは、次に互換性のある legacy コマンドが発行されるまでオンのままです。 remain 自体を読み取っても、何も書き込まれません。

    # SetRec の直後、エントリーラインは空です。
    UO.SetRec()
    VAR available = remain()
    UO.Print(STR(available))
END SUB
```

**パラメーターと実行の説明:**

- SetRec の直後、エントリーラインは空です。
- available は 0 を受信します。レコーダーは、次に互換性のある legacy コマンドが発行されるまでオンのままです。 remain 自体を読み取っても、何も書き込まれません。

---

[ru](API-remain) · [en](API-remain-en) · [uk](API-remain-uk) · [de](API-remain-de) · [fr](API-remain-fr) · [it](API-remain-it) · [es](API-remain-es) · [zh-tw](API-remain-zh-tw) · [ja](API-remain-ja) · [ko](API-remain-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
