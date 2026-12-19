# 参与贡献

先在 [数据目录](processed/README.md) 确认问题类型。图划分、图着色和数值划分分别对应 [parse_gp.py](scripts/parse_gp.py)、[parse_gc.py](scripts/parse_gc.py) 和 [parse_npp.py](scripts/parse_npp.py)。读取逻辑在 [unified_loader.py](scripts/unified_loader.py)。

## 验证改动

无需编译。按 [快速开始](README.md) 准备 Python 和解压工具，在仓库根目录执行以下检查。

```sh
python3 scripts/unified_loader.py processed/graph_partitioning/compressed/tiny/dolphins.txt.xz
python3 scripts/unified_loader.py processed/graph_coloring/compressed/tiny/DSJC125.1.col.txt.xz
python3 scripts/unified_loader.py processed/number_partitioning/compressed/small/n025d12e00.txt.xz
git diff --check
```

- 新增数据时也对新文件运行加载器。对照原始声明检查顶点数、去重前后的边数、权重或整数个数。检查日志中的警告，说明差异。
- 修改图加载逻辑时，用包含自环、反向重复边和不同权重的小图验证结果。修改数值加载逻辑时，覆盖跨行输入和数量不足的情况。
- 更新统计时用 `git ls-files 'processed/*/compressed/*/*.txt.xz'` 核对已跟踪路径，分片单列。同步五份 README 的示例、数量和链接。

## 提交 PR

说明改动动机、影响的路径、验证命令和实际结果。涉及数据时附原始来源、再分发条件、转换方式和规模归类依据。若文件来自已有实例，注明与现有版本的区别，方便复现实验。
