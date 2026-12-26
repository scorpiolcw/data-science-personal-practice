# data-science-personal-practice

个人数据科学学习实践仓库：Pandas 数据处理、Matplotlib / Seaborn 可视化、电商数据分析实战与 Python 爬虫练习。

## 目录结构

| 目录 | 内容 |
| --- | --- |
| `pandas-visualization/` | Pandas + Matplotlib + Seaborn 常见可视化练习（Notebook，30 个单元格，含模拟数据集） |
| `pandas-ecommerce/` | 电商用户与订单数据分析实战（Notebook + 原始数据 + 分析结果 xlsx） |
| `python-crawler/` | Python 爬虫练习：软科中国大学排名 Top90、TMDB 高分电影榜单（含抓取结果 01.csv） |

## 内容说明

### pandas-visualization
`pandas+matplotlib+seaborn常见可视化.ipynb`：基于模拟数据集演示 Pandas 常见操作与 Matplotlib / Seaborn 常用图表（折线图、柱状图、散点图、热力图、箱线图等）。

### pandas-ecommerce
`电商实战---pandas阶段个人学习成果检验.ipynb`：以 2021–2024 年电商用户注册数据与订单交易数据为背景，完成数据清洗、用户画像、销售表现、客户价值（RFM 分层）、复购与留存、渠道与支付等分析。

- `ecommerce_users.csv`：用户表（`register_date` 为注册日期）
- `ecommerce_orders.csv`：订单表（`order_date` 为下单日期）
- `pandas数据分析结果.xlsx`：分析结果汇总

### python-crawler
- `爬取中国大学榜单top90数据.py`：抓取软科中国大学排名（2026）前 90 名，字段包括排名、学校名称、英文名、称号、省份、类型、总分、办学层次，运行后生成本目录下的 `data.csv`。
- `爬取电影榜单数据.py`：抓取 TMDB Top Rated 电影列表及详情（电影名、上映年份/日期、类型、评分、宣传语、导演、演员、时长），结果保存为 `01.csv`。
- `01.csv`：电影榜抓取结果示例。

## 快速开始

```bash
pip install pandas numpy matplotlib seaborn openpyxl jupyter requests lxml
jupyter notebook
```

- 可视化：打开 `pandas-visualization/pandas+matplotlib+seaborn常见可视化.ipynb`。
- 电商分析：在 `pandas-ecommerce/` 目录启动 Jupyter（或 `cd pandas-ecommerce` 后运行 `jupyter notebook`），打开 Notebook 按顺序执行；Notebook 以 `./ecommerce_users.csv`、`./ecommerce_orders.csv` 相对路径读取数据。
- 爬虫：`python python-crawler/爬取中国大学榜单top90数据.py`、`python python-crawler/爬取电影榜单数据.py`（需要联网，仅用于个人学习练习）。

## 说明

- 本仓库为个人课程 / 自学练习记录，数据仅用于学习分析。
- `pandas-ecommerce/` 与独立仓库 [pandas-ecommerce-practice](https://github.com/scorpiolcw/pandas-ecommerce-practice) 内容相同；`python-crawler/` 与 [python-crawler-practice](https://github.com/scorpiolcw/python-crawler-practice) 内容相同。
