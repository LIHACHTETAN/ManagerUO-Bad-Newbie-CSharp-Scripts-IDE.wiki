# UO.LastTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

最後に保存された tile ターゲットを読み取ります。

## 正確な構文

```text
UO.LastTile() -> String
UO.LastTile(index:Any) -> Integer
```

## パラメーター

- `index` — オプションの Integer 0..3: 0=graphic、1=X、2=Y、3=Z。範囲外 - 0。インデックスがない場合は、レコード全体の行が返されます。

## 戻り値

引数なし String 10 進フィールドありの "graphic X Y Z"。 1 つのフィールドの index ～ Integer を使用します。欠落している/短いエントリにはゼロが埋め込まれます。

## 動作

- NormalizeLastTile は、不足しているフィールドを 4 つまで埋めます。この行には、map/hue/serial が含まれていません。値 0 は、実際の graphic/座標、またはフィールドなしを意味します。
- このコマンドは、保存された tile ターゲットのみを読み取ります。 target は作成されず、新しいセルも選択されません。 WaitTargetTile("lasttile") は、別のレコードの可用性チェックを使用します。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. LastTile

最後に保存された tile ターゲットを読み取ります。

NormalizeLastTile は、不足しているフィールドを 4 つまで埋めます。この行には、map/hue/serial が含まれていません。値 0 は、実際の graphic/座標、またはフィールドなしを意味します。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `LastTile`.

#### 2. NormalizeLastTile

NormalizeLastTile は、不足しているフィールドを 4 つまで埋めます。この行には、map/hue/serial が含まれていません。値 0 は、実際の graphic/座標、またはフィールドなしを意味します。

このコマンドは、保存された tile ターゲットのみを読み取ります。 target は作成されず、新しいセルも選択されません。 WaitTargetTile("lasttile") は、別のレコードの可用性チェックを使用します。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `NormalizeLastTile`.

#### 3. LastTile

このコマンドは、保存された tile ターゲットのみを読み取ります。 target は作成されず、新しいセルも選択されません。 WaitTargetTile("lasttile") は、別のレコードの可用性チェックを使用します。

引数なし String 10 進フィールドありの "graphic X Y Z"。 1 つのフィールドの index ～ Integer を使用します。欠落している/短いエントリにはゼロが埋め込まれます。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `LastTile`.

このコマンドは、保存された tile ターゲットのみを読み取ります。 target は作成されず、新しいセルも選択されません。 WaitTargetTile("lasttile") は、別のレコードの可用性チェックを使用します。


## 使用例

### 直接電話

```vb
# 直接電話
#
# 最後に保存された tile ターゲットを読み取ります。
#
# 引数なし String 10 進フィールドありの "graphic X Y Z"。 1 つのフィールドの index ～ Integer を使用します。
# 欠落している/短いエントリにはゼロが埋め込まれます。

Sub Main()
    # 最後に保存された tile ターゲットを読み取ります。

    # 最後に保存された tile ターゲットを読み取ります。
    UO.Print(UO.LastTile())
End Sub
```

**パラメーターと実行の説明:**

- 最後に保存された tile ターゲットを読み取ります。

### 明示的なオプション

```vb
# 明示的なオプション
#
# 最後に保存された tile ターゲットを読み取ります。
#
# 引数なし String 10 進フィールドありの "graphic X Y Z"。 1 つのフィールドの index ～ Integer を使用します。
# 欠落している/短いエントリにはゼロが埋め込まれます。

Sub Main()
    # NormalizeLastTile は、不足しているフィールドを 4 つまで埋めます。この行には、map/hue/serial が含まれていません。
    # 値 0 は、実際の graphic/座標、またはフィールドなしを意味する場合があります。

    # NormalizeLastTile は、不足しているフィールドを 4 つまで埋めます。この行には、map/hue/serial が含まれていません。値 0 は、実際の graphic/座標、またはフィールドなしを意味します。
    UO.Print(UO.LastTile(1))
    UO.Print(UO.LastTile(2))
    UO.Print(UO.LastTile(3))
End Sub
```

**パラメーターと実行の説明:**

- NormalizeLastTile は、不足しているフィールドを 4 つまで埋めます。この行には、map/hue/serial が含まれていません。値 0 は、実際の graphic/座標、またはフィールドなしを意味します。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# 最後に保存された tile ターゲットを読み取ります。
#
# 引数なし String 10 進フィールドありの "graphic X Y Z"。 1 つのフィールドの index ～ Integer を使用します。
# 欠落している/短いエントリにはゼロが埋め込まれます。

Sub Main()
    # このコマンドは、保存された tile ターゲットのみを読み取ります。 target は作成されず、新しいセルも選択されません。
    # WaitTargetTile("lasttile") は、別のレコードの可用性チェックを使用します。

    # このコマンドは、保存された tile ターゲットのみを読み取ります。 target は作成されず、新しいセルも選択されません。 WaitTargetTile("lasttile") は、別のレコードの可用性チェックを使用します。
    Dim graphic = UO.LastTile(0)
    Dim x = UO.LastTile(1)
    Dim y = UO.LastTile(2)
    Dim z = UO.LastTile(3)
    UO.Print(STR(graphic) & " " & STR(x) & " " & STR(y) & " " & STR(z))
End Sub
```

**パラメーターと実行の説明:**

- このコマンドは、保存された tile ターゲットのみを読み取ります。 target は作成されず、新しいセルも選択されません。 WaitTargetTile("lasttile") は、別のレコードの可用性チェックを使用します。

---

[ru](API-UO-LastTile) · [en](API-UO-LastTile-en) · [uk](API-UO-LastTile-uk) · [de](API-UO-LastTile-de) · [fr](API-UO-LastTile-fr) · [it](API-UO-LastTile-it) · [es](API-UO-LastTile-es) · [zh-tw](API-UO-LastTile-zh-tw) · [ja](API-UO-LastTile-ja) · [ko](API-UO-LastTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
