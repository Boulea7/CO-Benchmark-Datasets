# CO-Benchmark-Datasets

[简体中文](README.md) · [繁體中文](README.zh-TW.md) · English · [日本語](README.ja.md) · [Русский](README.ru.md)

Compare reinforcement learning and other combinatorial optimization methods using 255 individually loadable `.txt.xz` files. Start with `dolphins` to check vertex indexing before scaling up.

| Task | Objective | Directories and file counts |
| --- | --- | --- |
| [Graph partitioning](processed/graph_partitioning/README.md) | Minimize cut edges while balancing partitions | tiny 1 · small 2 · large 19 · xlarge 4 |
| [Graph coloring](processed/graph_coloring/README.md) | Use as few colors as possible with adjacent vertices colored differently | tiny 73 · small 6 |
| [Number partitioning](processed/number_partitioning/README.md) | Minimize the largest group sum | small 150 |

Counts reflect files tracked by Git. Some may encode the same instance. `xlarge` also contains 77 parts of `nlpkkt240`. Reconstruct the complete file before loading it.

## Load your first graph

Run from the repository root with Python 3.8+. The unified loader uses the standard library and needs Bash, `xz` and `tar` for the bundled archives. Use simple, trusted paths because the loader inserts `.xz` paths into a shell command.

```sh
python3 scripts/unified_loader.py processed/graph_partitioning/compressed/tiny/dolphins.txt.xz --verbose
```

The CLI prints the graph name, vertex and edge counts, and the first five edges. This Python example checks endpoint bounds and reads the other two formats.

```python
from scripts.unified_loader import load_graph_txt, load_instance, load_npp_txt

graph = load_graph_txt("processed/graph_partitioning/compressed/tiny/dolphins.txt.xz")
assert graph.m > 0 and all(0 <= u < v < graph.n for u, v, w in graph.edges)

coloring = load_instance("processed/graph_coloring/compressed/tiny/DSJC125.1.col.txt.xz")
numbers = load_npp_txt("processed/number_partitioning/compressed/small/n025d12e00.txt.xz")
print(coloring.n, coloring.m, numbers.n, numbers.values[:5])
```

## Interpret the results

- Graph data starts with `n m`, followed by one `u v [w]` per line. Weights default to 1. The loader converts one-based vertices to zero-based indices, drops loops and merges duplicate undirected edges, keeping the last weight. The returned `m` counts the remaining edges.
- Number files start with a count `n`, followed by whitespace-separated integers. The loader takes at most that many values. Compare the returned `n` with the original count to detect short reads.
- `load_instance` checks `# Problem` or the first data line. The loader reads the full text into memory. Process large graphs one at a time.

[`processed/`](processed/README.md) · [`scripts/`](scripts/README.md) · [`example_usage.py`](scripts/example_usage.py) · [`unified_loader.py`](scripts/unified_loader.py)

---

[Sources, papers and acknowledgments](REFERENCES.md) · [Contributing](CONTRIBUTING.md) · [Issues](https://github.com/Boulea7/CO-Benchmark-Datasets/issues) · [v1.0.1](VERSION)

The project uses the [MIT license](LICENSE). Check each original provider’s terms and citation requirements before reusing third-party data.
