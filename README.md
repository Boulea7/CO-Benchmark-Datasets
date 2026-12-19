# CO-Benchmark-Datasets

简体中文 · [繁體中文](README.zh-TW.md) · [English](README.en.md) · [日本語](README.ja.md) · [Русский](README.ru.md)

这里有 255 个可单独读取的 `.txt.xz` 文件，供强化学习和其他组合优化算法做对照实验。先用 `dolphins` 检查图的索引，再选择实验规模。

| 任务 | 优化目标 | 目录与文件数 |
| --- | --- | --- |
| [图划分](processed/graph_partitioning/README.md) | 平衡各分区，减少跨区边 | tiny 1 · small 2 · large 19 · xlarge 4 |
| [图着色](processed/graph_coloring/README.md) | 相邻顶点异色，用色尽量少 | tiny 73 · small 6 |
| [数值划分](processed/number_partitioning/README.md) | 让各组中最大的总和尽量小 | small 150 |

表中统计 Git 跟踪的文件，内容可能重复。`xlarge` 另有 `nlpkkt240` 的 77 个分片，需先还原完整文件。请勿将分片逐个传给加载器。

## 读取第一个图

在仓库根目录使用 Python 3.8+。统一加载器只依赖 Python 标准库。读取仓库的压缩包还需 Bash、`xz` 和 `tar`。加载器会将 `.xz` 路径拼入 shell 命令，只用可信的简单路径。

```sh
python3 scripts/unified_loader.py processed/graph_partitioning/compressed/tiny/dolphins.txt.xz --verbose
```

终端会显示图名、顶点数、边数和前五条边。下面的 Python 示例还会检查端点范围，并读取另外两类数据。

```python
from scripts.unified_loader import load_graph_txt, load_instance, load_npp_txt

graph = load_graph_txt("processed/graph_partitioning/compressed/tiny/dolphins.txt.xz")
assert graph.m > 0 and all(0 <= u < v < graph.n for u, v, w in graph.edges)

coloring = load_instance("processed/graph_coloring/compressed/tiny/DSJC125.1.col.txt.xz")
numbers = load_npp_txt("processed/number_partitioning/compressed/small/n025d12e00.txt.xz")
print(coloring.n, coloring.m, numbers.n, numbers.values[:5])
```

## 如何解读结果

- 图文件首行数据为 `n m`，之后每行是 `u v [w]`，默认权重为 1。加载器将顶点编号从 1 起改为从 0 起，删除自环，按无向边去重，保留最后一次的权重。`m` 是处理后的边数。
- 数值文件以数量 `n` 开头，后接空白分隔的整数。加载器最多读取指定数量，返回的 `n` 是实际数量。请对照原始首行检查缺失值。
- `load_instance` 根据 `# Problem` 或首行数据判断类型。加载器会将全文读入内存，大图建议逐个处理。

[`processed/`](processed/README.md) · [`scripts/`](scripts/README.md) · [`example_usage.py`](scripts/example_usage.py) · [`unified_loader.py`](scripts/unified_loader.py)

---

[数据来源、相关论文与致谢](REFERENCES.md) · [参与贡献](CONTRIBUTING.md) · [Issues](https://github.com/Boulea7/CO-Benchmark-Datasets/issues) · [v1.0.1](VERSION)

项目采用 [MIT 许可证](LICENSE)。使用第三方数据前，请核对原始来源的使用和引用要求。
