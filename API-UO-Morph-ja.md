# UO.Morph

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

現在のキャラクターの graphic をローカルに変更します。

## 正確な構文

```text
UO.Morph(type:Integer) -> Unit
UO.Morph(type:String) -> Unit
```

## パラメーター

- `type` — Integer body graphic、または ResolveType によって解決された文字列 type。 0 は、最初の Morph 中に保存された graphic を復元します。ゼロ以外の数値は ushort に減らされます。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- Player なしの Bridge.Morph は何も変わりません。最初の呼び出しでは _originalGraphic を保存し、次に Player.Graphic を割り当てます。 Runtime は、Player が欠落している場合でも、ticksAnim=Timer を更新します。
- これはローカルな外観であり、サーバーの変更や種族/利用可能なスキルの変更ではありません。 ushort の外側の値は、この bridge 関数ではチェックされず、16 ビットにキャストされます。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. Morph

現在のキャラクターの graphic をローカルに変更します。

Player なしの Bridge.Morph は何も変わりません。最初の呼び出しでは _originalGraphic を保存し、次に Player.Graphic を割り当てます。 Runtime は、Player が欠落している場合でも、ticksAnim=Timer を更新します。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `Morph`.

#### 2. Morph

Player なしの Bridge.Morph は何も変わりません。最初の呼び出しでは _originalGraphic を保存し、次に Player.Graphic を割り当てます。 Runtime は、Player が欠落している場合でも、ticksAnim=Timer を更新します。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `Morph`.

これはローカルな外観であり、サーバーの変更や種族/利用可能なスキルの変更ではありません。 ushort の外側の値は、この bridge 関数ではチェックされず、16 ビットにキャストされます。


## 使用例

### 直接電話

```vb
# 直接電話
#
# 現在のキャラクターの graphic をローカルに変更します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 現在のキャラクターの graphic をローカルに変更します。

    # 現在のキャラクターの graphic をローカルに変更します。
    UO.Morph("0x0190")
End Sub
```

**パラメーターと実行の説明:**

- 現在のキャラクターの graphic をローカルに変更します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# 現在のキャラクターの graphic をローカルに変更します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # Player なしの Bridge.Morph は何も変わりません。初めて呼び出されたときは、_originalGraphic が保存され、その後
    # Player.Graphicを割り当てます。 Player が欠落している場合でも、Runtime は ticksAnim=Timer を更新します。

    # Player なしの Bridge.Morph は何も変わりません。最初の呼び出しでは _originalGraphic を保存し、次に Player.Graphic を割り当てます。 Runtime は、Player が欠落している場合でも、ticksAnim=Timer を更新します。
    UO.Morph(0)
End Sub
```

**パラメーターと実行の説明:**

- Player なしの Bridge.Morph は何も変わりません。最初の呼び出しでは _originalGraphic を保存し、次に Player.Graphic を割り当てます。 Runtime は、Player が欠落している場合でも、ticksAnim=Timer を更新します。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# 現在のキャラクターの graphic をローカルに変更します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # これはローカルな外観であり、サーバーの変更や種族/利用可能なスキルの変更ではありません。
    # ushort の外側の値は、この bridge 関数ではチェックされず、16 ビットにキャストされます。

    # これはローカルな外観であり、サーバーの変更や種族/利用可能なスキルの変更ではありません。 ushort の外側の値は、この bridge 関数ではチェックされず、16 ビットにキャストされます。
    UO.Morph("0x0190")
    UO.Wait(500)
    UO.Morph(0)
End Sub
```

**パラメーターと実行の説明:**

- これはローカルな外観であり、サーバーの変更や種族/利用可能なスキルの変更ではありません。 ushort の外側の値は、この bridge 関数ではチェックされず、16 ビットにキャストされます。

---

[ru](API-UO-Morph) · [en](API-UO-Morph-en) · [uk](API-UO-Morph-uk) · [de](API-UO-Morph-de) · [fr](API-UO-Morph-fr) · [it](API-UO-Morph-it) · [es](API-UO-Morph-es) · [zh-tw](API-UO-Morph-zh-tw) · [ja](API-UO-Morph-ja) · [ko](API-UO-Morph-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
