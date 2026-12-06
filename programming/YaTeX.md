---
aliases:
  - yatex
  - 野鳥
  - Yet Another TeX mode
---
# YaTeX

**YaTeX（野鳥）**は、Emacs で LaTeX 文書を書くための入力支援パッケージ。「Yet Another TeX mode for Emacs」とも呼ばれる。LaTeX のコマンドや環境の補完に加え、組版・プレビューの実行、エラー箇所への移動などを編集画面から行える。HTML 用には同じ操作体系を継ぐ `yahtml` もある。[公式サイト](https://www.yatex.org/)、[公式マニュアル](https://www.yatex.org/info/yatexe.html)

## 作者と派生版

**YaTeX の作者は広瀬雄二（HIROSE Yuuji）**。公式マニュアルに著作者として記され、公式サイトにも作者名がある。[公式マニュアル](https://www.yatex.org/info/yatexe.html)、[公式サイト](https://www.yatex.org/)

YaTeX の操作体系をほかのエディタに移した「鳥」シリーズがある。以下の対応エディタと名称は[YaTeX 公式サイト](https://www.yatex.org/)による。作者名を記したものも同サイトの記載に従う。

| 名称       | 和名          | 対応エディタ                    | 作者（公式サイトに記載のあるもの）        |
| -------- | ----------- | ------------------------- | ------------------------ |
| YaTeX    | 野鳥          | GNU Emacs / Mule / XEmacs | 広瀬雄二（HIROSE Yuuji）       |
| LaiTeX   | 雷鳥          | Vz Editor                 | KATSURAGAWA, Naoki（桂川直己） |
| HackTeX  | 白鳥          | Wz Editor                 | TAKENAKA, Hiroshi        |
| HiTeX    | 飛鳥（ひちょう）    | 秀丸エディタ                    | YASUDA, Haruyuki         |
| KaTeX    | 花鳥（かちょう）    | xyzzy                     | MAEDA, Manabu            |
| pHackTeX | p白鳥（ぱくちょう）  | Wz Editor ver.4           | 公式一覧に記載なし                |
| CaTeX    | 軽鳥／怪鳥（けちょう） | Visual Studio Code        | 公式一覧に記載なし                |

**「HakuTex」について**：YaTeX 公式サイトの派生版一覧にはこの綴りはなく、Wz Editor 向けの**HackTeX（白鳥）**が該当する可能性が高い。ただし「HakuTex」を別の製品名として使っている可能性までは否定できない。[YaTeX 公式サイト](https://www.yatex.org/)、[旧・野鳥メーリングリストの紹介](https://www.jaist.ac.jp/~fujieda/yatex.html)

なお、`yahtml` は YaTeX と同じ操作体系の **HTML 編集用モード**であり、TeX 用の派生版とは用途が異なる。[YaTeX 公式サイト](https://www.yatex.org/)

## 主な機能

- `\begin{…}` と `\end{…}`、見出し・各種 LaTeX コマンドの補完。未知のコマンドを補完候補として学習する機能もある。
- LaTeX の組版、プレビュー、BibTeX など外部プログラムの起動と、組版エラーへのジャンプ。
- 対応する `\begin` / `\end`、`\label` / `\ref`、分割したソースファイル間の移動。
- 選択範囲を環境やコマンドで囲む操作、コメント化・解除、文書階層の閲覧。

出典：[公式マニュアル「Main features」](https://www.yatex.org/info/yatexe.html)。

## 基本操作

標準のプレフィックスキーは `C-c`。以下は公式マニュアルに記載された代表例で、個人の設定によって変わる。

| 操作 | 内容 |
| --- | --- |
| `C-c b` | `\begin{…}` / `\end{…}` 型の環境を補完する |
| `C-c s` | `\section` などの見出しコマンドを補完する |
| `C-c t j` | 組版コマンドを実行する |
| `C-c t p` | プレビューを起動する |
| `C-c '` | 組版時のエラー・警告箇所へ移動する |
| `C-c g` | 対応する要素や関連ファイルへ移動する |

出典：[公式マニュアル「Main features」「Typesetting」](https://www.yatex.org/info/yatexe.html)。

## 導入

YaTeX は**Emacs 側の編集支援**であり、実際の組版には別途 TeX 環境と組版コマンドの設定が必要。公式サイトでは配布アーカイブとパッケージマネージャー経由の導入方法が案内されている。手動導入の例では、Emacs の `load-path` に YaTeX を置いた場所を追加し、`.tex` を `yatex-mode` に関連付ける。[公式サイト](https://www.yatex.org/)、[公式マニュアル「Installation」](https://www.yatex.org/info/yatexe.html)

## バージョン

2026年11月28日に確認した公式サイトの最新**正式リリース**表示は **1.84.1（2026年8月公開）**。告知欄は8月2日、配布欄は8月3日の日付を示す。開発版の `yatex-current` とは区別する。[YaTeX 公式サイト](https://www.yatex.org/)
