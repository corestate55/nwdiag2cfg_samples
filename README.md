# nwdiag2cfg_samples

ネットワーク構成図（drawio の「物理・論理合成図」）から NW 機器のコンフィグを作るトライアルの、入力・中間成果物・出力をまとめたリポジトリです。
同じ図を「AI（Claude）が読んで書き起こす」「AI（ChatGPT）がナレッジ文書に従って変換する」「ツール [nwdiag2cfg](https://github.com/corestate55/nwdiag2cfg) で AI を介さずに変換する」の3通りで処理し、結果を比べられるようにしています。

## 流れ

```mermaid
flowchart LR
  A["1_claude_input<br/>構成図 diagrams.drawio.svg"] --> B["2_claude_output-chatgpt_input<br/>Claude の書き起こし<br/>変換ナレッジ・抽出ツール・指摘の作例"]
  B --> C["3_chatgpt_output<br/>ChatGPT がナレッジに従って生成"]
  B -- "ナレッジの規則をコード化" --> T(["nwdiag2cfg<br/>（別リポジトリ）"])
  A --> T
  T --> D["4_nwdiag2cfg_output<br/>nwdiag2cfg の出力"]
```

1. Claude が構成図を読み、全 NW 機器のコンフィグを根拠付きで書き起こしました（基準となるトライアル）。
2. その経験から、図の表現規約・変換規則・チェック項目を「図からコンフィグ変換ナレッジ」にまとめました。
3. ChatGPT にナレッジと図を渡して変換させ、ナレッジだけで同等の結果が出るかを確かめました。
4. ナレッジの規則をそのままコードにした CLI ツール nwdiag2cfg を作り、AI を介さずに同じ図を変換しました。

## ディレクトリ

| ディレクトリ | 内容 |
|---|---|
| `1_claude_input/` | 入力の構成図 `diagrams.drawio.svg`。対象タブは「物理・論理合成図_4C」（カラー版）。補助として「論理構成図_4C」も使う |
| `2_claude_output-chatgpt_input/` | Claude の成果物で、ChatGPT への入力にもしたもの |
| ├ `図からコンフィグ書き起こし_トライアル.md` | Claude による書き起こし（結線表・セグメント表・全機器のコンフィグと根拠） |
| ├ `図からコンフィグ変換ナレッジ.md` | 変換ナレッジ v1.3（表現規約、変換規則、機種の判定と Cisco 記法へのフォールバック、チェック ID 体系 N/A/V/P/L/M/X/D、指摘一覧の書式） |
| ├ `tools/drawio_nwdiag_extract.py` | drawio から機器・結線・VLAN 所属・警告を抜き出す補助ツール |
| └ `example_BPDF/` | 指摘一覧の書式の作例（19 件） |
| `3_chatgpt_output/` | ChatGPT がナレッジ v1.3 と図から生成したコンフィグ 18 台（`configs/`）、変換レポート、指摘一覧（25 件）、TBD 一覧。ナレッジ v1.0・v1.1・v1.2 で生成した出力は git の履歴にある |
| `4_nwdiag2cfg_output/` | nwdiag2cfg 0.3.0（ナレッジ v1.3 準拠）の出力（`diagrams/` 以下）。コンフィグ 18 台、`configs.md`、`review.md` / `review.csv`（ERROR 5・WARN 37・INFO 14 件）。0.1.0（v1.1 準拠）・0.2.0（v1.2.1 準拠）の出力は git の履歴にある |
| `docs/` | ChatGPT の出力の評価と、それを受けたナレッジの改善案（v1.0・v1.1 との比較、v1.2・v1.3 の評価） |

## ナレッジの版と出力の履歴

ナレッジを更新したら、`2_…/図からコンフィグ変換ナレッジ.md` と、そのナレッジで作り直した `3_chatgpt_output/`・`4_nwdiag2cfg_output/` を上書きしてコミットします。
版ごとの違いは `git log -p -- 3_chatgpt_output` のように git の履歴で確かめてください。

| ナレッジ | ChatGPT の出力（`3_`） | nwdiag2cfg の出力（`4_`） | 備考 |
|---|---|---|---|
| v1.0 | あり | — | ナレッジ v1.0 本体は残っていない |
| v1.1 | あり | 0.1.0 | |
| v1.2 | あり | — | ナレッジは v1.2.1 から 1.2.1 の追記を除いて復元したもの |
| v1.2.1 | — | 0.2.0 | |
| v1.3 | あり | 0.3.0 | 現在の版 |

## nwdiag2cfg との関係

[nwdiag2cfg](https://github.com/corestate55/nwdiag2cfg) は、`2_…/図からコンフィグ変換ナレッジ.md` の規則を Python で実装した CLI です（0.1.0 は v1.1、0.2.0 は v1.2.1、0.3.0 は v1.3 に準拠）。
AI に同じナレッジを読ませて変換させたときと同じ形の出力（コンフィグ、変換レポート、指摘一覧）を、決まった手順で再現します。
このリポジトリは、nwdiag2cfg の作るものが「AI がナレッジに従って作るもの」と比べてどうかを確かめるための材料置き場です。

`4_nwdiag2cfg_output/` は次のコマンドで作りました。

```bash
git clone https://github.com/corestate55/nwdiag2cfg
nwdiag2cfg/bin/nwdiag2cfg -f 4_nwdiag2cfg_output/diagrams.drawio.svg \
  -t 物理・論理合成図_4C --aux-tab 論理構成図_4C -o 4_nwdiag2cfg_output/diagrams
```

既定値ファイル（`-p`）は指定していないので、設計判断はすべてナレッジ v1.3 の既定値です（LACP active、VRRPv3、01号機の優先度 110、設計原則 G-1〜G-4 など）。

### 3通りの結果を見比べるときの注意

- **大阪コアの Po1**: 図の Po1 には EXT（VLAN2）の所属線がありませんが、これは図の描き漏れです。大阪のコアも EXT で VRRP を組んでおり、Po1 に VLAN2 が無いと VRRP の通知は FW・RT 経由でしか届きません。ナレッジ v1.2 以降では、こうした描き漏れを設計原則（6.6：L2 スイッチングはコアが担う、拠点間で方針をそろえる）に照らして補います。
  - 書き起こし（`2_…/`）と nwdiag2cfg 0.3.0（`4_…/`）は `2,9-11,300-399` で、nwdiag2cfg は補った行に `! WARN R-005 図の描き漏れを補完: …` を付けています。
  - ChatGPT（`3_…/`、ナレッジ v1.3）も `2,9-11,300-399` で、補った行に `! WARN R-024 図の描き漏れを補完` を付けています。
  - ナレッジ v1.1 で生成した ChatGPT の出力と nwdiag2cfg 0.1.0 は、図のとおり `9-11,300-399` にしていました（git の履歴にある）。
- **フロアSW 向けの trunk**: 図の注記は「フロアごとに1VLAN」ですが、この設計ではコア→フロアSW の trunk に OFFICE の範囲全体（VLAN300-399）を通します。使わない VLAN も流れますが、設定のシンプルさと管理の容易さを優先しています（ナレッジ v1.3 の 6.6 G-4）。
  - ChatGPT（ナレッジ v1.3）と nwdiag2cfg 0.3.0 は、どちらも `9,300-399` です。フロアの VLAN を `<TBD>` にしているのは、端末ポート・AP ポートの access だけです。
  - 書き起こし（`2_…/`）、ナレッジ v1.1〜v1.2 で生成した ChatGPT の出力、nwdiag2cfg 0.2.0 は、フロアSW 向けの trunk を `9,<TBD:…>` にしていました（git の履歴にある）。
- **名前が重複している機器**: 図では Rack2 のアクセス SW が `tk1-sr1acc01/02`、フロア SW が2台とも `tk1-fnacc01` になっています。ChatGPT は推測で `tk1-sr2acc01/02`・`tk1-fnacc02` と名前を付け直しました。nwdiag2cfg は図の名前を残して `-dup2` を付け（例: `tk1-sr1acc01-dup2`）、N-01 の指摘を出します。
- **作例 `example_BPDF/`**: 同じ図の指摘なので、この図を AI に変換させるときに作例を一緒に読ませると、独立した評価になりません。書式の参考として使ってください。
- **既定値の違い**: ChatGPT と nwdiag2cfg の差の多くは、LAG モード・VRRP の書式・優先度などの既定値の選び方によるものです。どちらの出力にも、変換レポートに「既定値を使った項目」が載っています。

## 構成図データについて

`diagrams.drawio.svg` は、書籍『ネットワーク図の描き方入門』のサポートページ
（[ネットワーク図の描き方入門 | 日経BOOKプラス](https://bookplus.nikkei.com/atcl/catalog/25/11/21/02321/)）にある
「ネットワーク構成図、アイコンデータのダウンロード」からダウンロードできるデータです。
このリポジトリの各ディレクトリにある `diagrams.drawio.svg` は MIT License の対象外です。利用条件は配布元の定めに従ってください。

## ライセンス

[LICENSE](LICENSE)（MIT License）。ただし `diagrams.drawio.svg` は除きます（「構成図データについて」を参照）。
