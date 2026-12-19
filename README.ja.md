# CO-Benchmark-Datasets

[简体中文](README.md) · [繁體中文](README.zh-TW.md) · [English](README.en.md) · 日本語 · [Русский](README.ru.md)

強化学習と他の組合せ最適化手法を比較するためのデータ集です。個別に読み込める `.txt.xz` ファイルが 255 個あります。まず `dolphins` で頂点番号の扱いを確認してから、規模を広げてください。

| 問題 | 目的 | ディレクトリとファイル数 |
| --- | --- | --- |
| [グラフ分割](processed/graph_partitioning/README.md) | 各部分の大きさを均衡させながら、部分間の辺を減らす | tiny 1 · small 2 · large 19 · xlarge 4 |
| [グラフ彩色](processed/graph_coloring/README.md) | 隣接頂点を異なる色で塗り、色数を最小化する | tiny 73 · small 6 |
| [数分割](processed/number_partitioning/README.md) | 各グループの合計値のうち最大のものを最小化する | small 150 |

表は Git が追跡するファイル数です。同じ問題例が含まれる可能性があります。このほかに `xlarge` には `nlpkkt240` を 77 個に分割したファイルがあります。元のファイルに復元してから読み込んでください。

## 最初のグラフを読み込む

リポジトリのルートで Python 3.8 以降を使います。統合ローダーは標準ライブラリを使い、収録アーカイブの展開には Bash、`xz`、`tar` が必要です。`.xz` のパスはシェルコマンドに埋め込まれるため、信頼できる、特殊文字を含まないパスを指定してください。

```sh
python3 scripts/unified_loader.py processed/graph_partitioning/compressed/tiny/dolphins.txt.xz --verbose
```

グラフ名、頂点数、辺数、先頭の 5 辺が表示されます。次の Python コードでは端点の範囲を確認し、残りの 2 種類も読み込みます。

```python
from scripts.unified_loader import load_graph_txt, load_instance, load_npp_txt

graph = load_graph_txt("processed/graph_partitioning/compressed/tiny/dolphins.txt.xz")
assert graph.m > 0 and all(0 <= u < v < graph.n for u, v, w in graph.edges)

coloring = load_instance("processed/graph_coloring/compressed/tiny/DSJC125.1.col.txt.xz")
numbers = load_npp_txt("processed/number_partitioning/compressed/small/n025d12e00.txt.xz")
print(coloring.n, coloring.m, numbers.n, numbers.values[:5])
```

## 結果の読み方

- グラフの先頭データ行は `n m`、以降は 1 行に 1 辺 `u v [w]` を記述します。重みの既定値は 1 です。ローダーは頂点番号を 1 始まりから 0 始まりに変換し、自己ループを除きます。重複する無向辺には最後の重みを採用し、処理後の辺数を `m` として返します。
- 数分割のファイルでは、個数 `n` の後に空白区切りの整数が続きます。読み込む個数の上限は宣言値です。戻り値の `n` は実際の個数なので、宣言値と照合してください。
- `load_instance` は `# Problem` または最初のデータ行で形式を判定します。全文をメモリに読み込むため、大きなグラフは一つずつ処理してください。

[`processed/`](processed/README.md) · [`scripts/`](scripts/README.md) · [`example_usage.py`](scripts/example_usage.py) · [`unified_loader.py`](scripts/unified_loader.py)

---

[データの出典・関連論文・謝辞](REFERENCES.md) · [開発への参加](CONTRIBUTING.md) · [Issues](https://github.com/Boulea7/CO-Benchmark-Datasets/issues) · [v1.0.1](VERSION)

本プロジェクトは [MIT ライセンス](LICENSE) を採用しています。第三者のデータを再利用する際は、配布元の利用条件と引用方法を確認してください。
