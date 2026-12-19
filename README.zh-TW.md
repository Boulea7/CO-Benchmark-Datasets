# CO-Benchmark-Datasets

[简体中文](README.md) · 繁體中文 · [English](README.en.md) · [日本語](README.ja.md) · [Русский](README.ru.md)

這裡收錄 255 個可單獨讀取的 `.txt.xz` 檔案，供研究者比較強化學習與其他組合最佳化演算法。建議先用 `dolphins` 確認頂點編號，再選擇實驗規模。

| 問題 | 最佳化目標 | 目錄與檔案數 |
| --- | --- | --- |
| [圖分割](processed/graph_partitioning/README.md) | 兼顧分區平衡，減少跨區的邊 | tiny 1 · small 2 · large 19 · xlarge 4 |
| [圖著色](processed/graph_coloring/README.md) | 相鄰頂點顏色相異，盡量少用顏色 | tiny 73 · small 6 |
| [數值分割](processed/number_partitioning/README.md) | 讓各組總和中的最大值盡量小 | small 150 |

表中統計 Git 追蹤的檔案，內容可能重複。`xlarge` 另有 `nlpkkt240` 的 77 個分割檔，請先還原成完整檔案再載入。

## 讀取第一張圖

在儲存庫根目錄使用 Python 3.8 以上版本。統一載入器只用到 Python 標準函式庫。讀取本專案的壓縮檔還需要 Bash、`xz` 和 `tar`。載入器會將 `.xz` 路徑插入 shell 指令，請只用可信且不含特殊字元的路徑。

```sh
python3 scripts/unified_loader.py processed/graph_partitioning/compressed/tiny/dolphins.txt.xz --verbose
```

終端機會顯示圖名、頂點數、邊數和前五條邊。以下 Python 範例也會檢查端點編號，並讀取另外兩類資料。

```python
from scripts.unified_loader import load_graph_txt, load_instance, load_npp_txt

graph = load_graph_txt("processed/graph_partitioning/compressed/tiny/dolphins.txt.xz")
assert graph.m > 0 and all(0 <= u < v < graph.n for u, v, w in graph.edges)

coloring = load_instance("processed/graph_coloring/compressed/tiny/DSJC125.1.col.txt.xz")
numbers = load_npp_txt("processed/number_partitioning/compressed/small/n025d12e00.txt.xz")
print(coloring.n, coloring.m, numbers.n, numbers.values[:5])
```

## 解讀結果

- 圖檔第一行資料是 `n m`，之後每行是 `u v [w]`，預設權重為 1。載入器將頂點編號從 1 起改為從 0 起，移除自環，合併重複的無向邊，保留最後一次的權重。`m` 是處理後的邊數。
- 數值檔以數量 `n` 開頭，後接以空白字元分隔的整數。載入器最多讀取指定數量，傳回的 `n` 是實際數量。請與原始檔案的宣告值比對。
- `load_instance` 依 `# Problem` 或第一行資料判斷類型。載入器會將整份檔案讀入記憶體，建議逐一處理大型圖。

[`processed/`](processed/README.md) · [`scripts/`](scripts/README.md) · [`example_usage.py`](scripts/example_usage.py) · [`unified_loader.py`](scripts/unified_loader.py)

---

[資料來源、相關論文與致謝](REFERENCES.md) · [參與貢獻](CONTRIBUTING.md) · [Issues](https://github.com/Boulea7/CO-Benchmark-Datasets/issues) · [v1.0.1](VERSION)

本專案採用 [MIT 授權條款](LICENSE)。使用第三方資料前，請確認原始來源的使用與引用規範。
