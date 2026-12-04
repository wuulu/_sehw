# lean-minilib 閱讀筆記

來源：`C:\Users\yulu9\vscode\_sehw\lean-minilib\lean-minilib`

我讀了 `lean-minilib` 的 README、公理清單（`doc/axioms.md`）、公理稽核腳本（`scripts/AxiomAudit.lean`），以及 `Minilib/Logic.lean`、`Minilib/Real.lean`、`Examples/` 等原始碼。以下是我理解的重點。

## 這是什麼

一個**不依賴 Mathlib、只用 Lean core** 的「小型數學函式庫」，約 1,200 個宣告、13,000 行左右，涵蓋邏輯、數論、代數、實分析、拓撲、機率、複變等領域。招牌定理包含算術基本定理、Cantor 定理、Riemann 積分與微積分基本定理、代數基本定理、Basel 問題 `Σ 1/n² = π²/6`、中央極限定理等。

## Lean 到底「證明」了什麼

Lean 的底層是依賴型別理論，核心想法是 **Curry–Howard 對應**：

- 一個**命題**就是一個**型別**（`Prop` 也是一種型別）。
- 一個**證明**就是該型別的一個**項（term）**。
- 「證明完畢」＝成功建構出型別正確的項，讓 Lean 的 **kernel（可信的小核心）型別檢查通過**。

例如 `Minilib/Logic.lean:83`：

```lean
theorem demorgan_and {p q : Prop} : ¬ (p ∧ q) ↔ ¬ p ∨ ¬ q := ...
```

它的意思是「對**所有**命題 `p, q`，左邊等價右邊」。整個定理是一個 `∀ p q, ...` 的型別；證明就是一個函式，丟任意 `p, q` 進去，它就回傳那個等價的證明。所以**不需要也不可能逐一測試**——一個項就同時涵蓋無窮多種情況。

同理：

- `russell`（`Logic.lean:175`）證明「對任何關係 `r`，不存在滿足自我指涉條件的 `s`」。
- `by_contra`（`Logic.lean:24`）是「若 `¬p` 導致矛盾，則 `p`」的證明建構器。

## 為什麼那樣「就算證明完畢」

關鍵在於「**沒有洞、沒有偷偷假設**」：

1. **沒有 `sorry`／`admit`**：Lean 的 `sorry` 會產生 `sorryAx`，等於承認一個未知公理。這裡 CI 明令禁止（`scripts/AxiomAudit.lean:26-41`）。
2. **公理白名單**：整個庫只有 4 條自家公理——排中律 `em`（`Logic.lean:21`）、`Real`、`instLinearOrderedFieldReal`、`completeness`（`Real.lean:22,25,41`），加上 Lean 標準的 `propext`、`Quot.sound`、`Classical.choice`（`AxiomAudit.lean:15-17`）。稽核腳本會對**每一個**定理／定義／實例用 `collectAxioms` 計算依賴，出現白名單外的公理就讓 CI 失敗。
3. **kernel 檢查 + `lake build` 通過**：型別檢查不是靠人眼，是可重複、可機器重跑的；換一台電腦重編譯，結論一樣。
4. **範例即迴歸測試**：`Examples/` 全部編譯通過，就代表那些具體用法也成立（README:559-562）。

所以「證明完畢」的精確意思是：

> 在 `em`、實數公理、完備性等**明列的公理**之上，該命題對其量化的所有對象都成立，且這個事實已被 kernel 機械驗證、無任何未填的證明洞。

## 一個重要的誠實邊界

這不是「絕對真理」，而是**相對於所接受公理的證明**：

- 它**沒有證明那 4 條公理本身一致**（那需要更強的後設理論）。
- 實分析結論是「相對於公理化實數」成立的，不是從有理數建構出來的（`Real.lean:1-12` 明說直接公理化）。
- 用 `grind` 的定理會額外依賴 `Classical.choice` 等，文件也老實標註（`axioms.md:120-123`）。

換句話說，Lean「證明」的是**條件式定理**：`公理 ⊢ 定理`；而「證明完畢」的判準就是——**那個條件式證書（proof term）真的存在，且被 kernel 與公理稽核雙重確認**。這也是為什麼這個專案把「公理透明」當成核心承諾（README:14-16）：你可以用 `#print axioms` 逐條追蹤每個定理到底假設了什麼。
