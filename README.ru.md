# CO-Benchmark-Datasets

[简体中文](README.md) · [繁體中文](README.zh-TW.md) · [English](README.en.md) · [日本語](README.ja.md) · Русский

В наборе 255 файлов `.txt.xz` для сравнения методов обучения с подкреплением и других алгоритмов комбинаторной оптимизации. Каждый файл можно загрузить отдельно. Начните с `dolphins`, чтобы проверить нумерацию вершин.

| Задача | Цель | Каталоги и число файлов |
| --- | --- | --- |
| [Разбиение графа](processed/graph_partitioning/README.md) | Минимизировать число рёбер между частями при условии баланса | tiny 1 · small 2 · large 19 · xlarge 4 |
| [Раскраска графа](processed/graph_coloring/README.md) | Раскрасить соседние вершины в разные цвета, используя минимум цветов | tiny 73 · small 6 |
| [Разбиение чисел](processed/number_partitioning/README.md) | Минимизировать наибольшую из сумм по группам | small 150 |

В таблице учтены файлы под контролем Git. Их содержимое может повторяться. Кроме того, в `xlarge` есть 77 частей одного файла `nlpkkt240`. Перед загрузкой восстановите исходный файл.

## Загрузка первого графа

Запустите команду из корня репозитория с Python 3.8 или новее. Загрузчик использует стандартную библиотеку Python. Для архивов из набора также нужны Bash, `xz` и `tar`. Путь к файлу `.xz` подставляется в команду оболочки. Используйте только проверенные пути без спецсимволов.

```sh
python3 scripts/unified_loader.py processed/graph_partitioning/compressed/tiny/dolphins.txt.xz --verbose
```

Программа выведет имя графа, число вершин и рёбер и первые пять рёбер. Код на Python проверяет диапазон индексов и загружает примеры для двух других задач.

```python
from scripts.unified_loader import load_graph_txt, load_instance, load_npp_txt

graph = load_graph_txt("processed/graph_partitioning/compressed/tiny/dolphins.txt.xz")
assert graph.m > 0 and all(0 <= u < v < graph.n for u, v, w in graph.edges)

coloring = load_instance("processed/graph_coloring/compressed/tiny/DSJC125.1.col.txt.xz")
numbers = load_npp_txt("processed/number_partitioning/compressed/small/n025d12e00.txt.xz")
print(coloring.n, coloring.m, numbers.n, numbers.values[:5])
```

## Интерпретация результатов

- В первой строке данных графа указаны `n m`, далее по одному ребру `u v [w]` на строку. Вес по умолчанию равен 1. Загрузчик меняет нумерацию вершин с единицы на ноль, удаляет петли и объединяет повторяющиеся неориентированные рёбра, сохраняя последний вес. Поле `m` содержит число оставшихся рёбер.
- В файле с числами сначала указано количество `n`, затем целые числа, разделённые пробельными символами. Загрузчик читает не больше указанного количества. Сравните возвращённое число значений `n` с исходным, чтобы заметить нехватку данных.
- `load_instance` определяет формат по полю `# Problem` или первой строке данных. Загрузчик читает весь текст в память, поэтому крупные графы лучше обрабатывать по одному.

[`processed/`](processed/README.md) · [`scripts/`](scripts/README.md) · [`example_usage.py`](scripts/example_usage.py) · [`unified_loader.py`](scripts/unified_loader.py)

---

[Источники, публикации и благодарности](REFERENCES.md) · [Как внести изменения](CONTRIBUTING.md) · [Issues](https://github.com/Boulea7/CO-Benchmark-Datasets/issues) · [v1.0.1](VERSION)

Проект распространяется по [лицензии MIT](LICENSE). Перед использованием сторонних данных проверьте условия поставщиков и требования к цитированию.
