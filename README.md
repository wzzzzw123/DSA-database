# DSA database

**[下载官方月包（80 个 Parquet ZIP 文件）](https://github.com/wzzzzw123/DSA-database/releases/tag/monthly-aggregates-2026-12-04)**

打开 Release 后，在 **Assets** 中选择对应月份的 ZIP。

**2026-12-04 下载核查**确认 80 个汇总月包全部通过官方校验值和 GitHub 附件校验，实际覆盖 2023-09-25 至 2026-12-02。官方日包目录已更新到 2026-12-03。Simple 与 Complete 在 10 个日期的计数存在差异，详细条数与核查边界见[下载核查报告](data/audit/README.md)。仓库目前保存的逐条 Full 明细文件数量为 0。

本项目记录欧盟委员会《数字服务法》（DSA）透明度数据库的公开历史归档。记录单位是一条在线平台提交的**内容审核理由说明**（Statement of Reasons，SoR）。一条说明可以关联多种限制措施。数据涵盖处置动作、平台填写的法律或服务条款依据、违规类别、内容属性、适用地区、线索来源和自动化使用情况。[欧盟委员会数据说明](https://transparency.dsa.ec.europa.eu/page/documentation)

## 官方汇总月包

本快照收录欧盟委员会提供的 Simple 和 Complete Parquet 月包。[月包清单](monthly-aggregate-manifest.json)列出 **2023 年 9 月至 2026 年 12 月**的 40 个月份。记录按天汇总、按月打包，首尾月份可能是部分月份。

| 版本 | 月包数 | 压缩体积 | 统计维度 |
|---|---:|---:|---|
| Simple | 40 | 约 21.7 MB | 平台、提交日期、违规类别、处置措施、内容类型、自动化程度和线索来源等 |
| Complete | 40 | 约 3.14 GB | 上述维度，以及适用地区、语言、内容创建日期、措施生效日期、限制时长等 |

每行的 `count` 是指定维度组合对应的审核理由说明数量。按月研究时，可以按平台、月份和研究所需的其他维度加总 `count`。这两类月包保存汇总计数，38 个逐条明细字段见下文。清单中的字节数为目录核对时的服务器响应值，月包更新后大小可能变化。[官方汇总数据说明](https://dsa.pages.code.europa.eu/transparency-database/dsa-tdb/data_sources.html#aggregated-data)

## Windows 和 macOS 使用 Parquet 月包

文件格式的正确拼写是 **Parquet**，扩展名为 `.parquet`。月包 ZIP 解压后可能包含多层文件夹和多份 Parquet 分片，一份月包的数据分散在这些分片中。下面的示例递归读取文件夹内所有分片，用 DuckDB 查看字段、预览数据，并生成可用 Excel 打开的月度统计 CSV。[DuckDB Parquet 文档](https://duckdb.org/docs/stable/data/parquet/overview)

### 1. 下载并解压数据

1. 从上方 Release 的 Assets 下载一个月份的 Simple 或 Complete ZIP。在桌面新建 `DSA-parquet` 文件夹，并在里面新建 `data` 子文件夹。
2. Windows 在 ZIP 上点击右键，选择“全部解压缩”，将解压内容放入 `DSA-parquet/data`。macOS 双击 ZIP 后，将解压得到的文件夹移入 `DSA-parquet/data`。保留原来的子文件夹结构。
3. 首次使用可选体积较小的 `aggregated-simple-2023-09-01-parquet.zip`。确认 `data` 内有 `.parquet` 文件。

同一研究中选择一种版本。Simple 和 Complete 都包含同一批申报的汇总，放在一起加总会重复计算。读取多个月份时，将同一版本、互不重叠月份的解压内容放入 `data`，并保留各月目录。只保留每个月包的一份解压副本。

### 2. 安装 Python 与 DuckDB

先从 Python 官网安装 Python 3.11 或更新版本。以下命令创建独立环境，并直接使用其中的 Python 安装 DuckDB。[Python 下载](https://www.python.org/downloads/) · [Python 虚拟环境说明](https://docs.python.org/3/library/venv.html) · [DuckDB Python 文档](https://duckdb.org/docs/stable/clients/python/overview)

**Windows（PowerShell）**

在文件资源管理器中打开 `DSA-parquet` 文件夹，在地址栏输入 `powershell` 并回车，然后依次运行。

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install duckdb
```

如果系统提示找不到 `py`，可以先运行 `python --version`。确认显示 Python 3.11 或更新版本后，将第一条命令改为 `python -m venv .venv`。

**macOS（终端 Terminal）**

打开“终端”，进入桌面上创建的文件夹，再依次运行。如果文件夹放在其他位置，将第一行替换为它的实际路径，含空格的路径加双引号。

```bash
cd ~/Desktop/DSA-parquet
python3 -m venv .venv
.venv/bin/python -m pip install duckdb
```

### 3. 查看字段并导出月度统计

将下列代码保存为 `DSA-parquet` 文件夹里的 `read_parquet.py`。Windows 可以用记事本另存为 UTF-8，文件类型选“所有文件”。macOS 可用文本编辑，先选择“格式 → 制作纯文本”。文件名的结尾应为 `.py`。

```python
from pathlib import Path
import duckdb

data_dir = Path(__file__).resolve().parent / "data"
files = sorted(
    str(path) for path in data_dir.rglob("*.parquet") if path.is_file()
)
if not files:
    raise SystemExit(f"未找到 Parquet 文件，请先将月包解压到 {data_dir}")

connection = duckdb.connect()
connection.read_parquet(files, union_by_name=True).create_view("sors")

print("读取的 Parquet 分片数量", len(files))
print("字段名称与类型")
connection.sql("DESCRIBE sors").show(max_rows=200)

print("前 10 行示例")
connection.sql("""
    SELECT platform_name, created_at, category, count
    FROM sors
    LIMIT 10
""").show()

monthly = connection.sql("""
    SELECT
        platform_name,
        strftime(CAST(created_at AS TIMESTAMP), '%Y-%m') AS month,
        SUM(count) AS sor_count
    FROM sors
    GROUP BY platform_name, month
    ORDER BY platform_name, month
""")
monthly.show()
output = data_dir.parent / "platform_monthly.csv"
monthly.write_csv(str(output), header=True)
print("统计结果已保存", output)
connection.close()
```

在第 2 步使用的 PowerShell 或终端中运行对应命令。

| 系统 | 运行命令 |
|---|---|
| Windows PowerShell | `.\.venv\Scripts\python.exe read_parquet.py` |
| macOS Terminal | `.venv/bin/python read_parquet.py` |

运行后会显示字段、前 10 行和平台月度统计，并在 `DSA-parquet` 文件夹生成 `platform_monthly.csv`。这个 CSV 可以直接用 Excel 打开，列为 `platform_name`（平台）、`month`（月份）、`sor_count`（申报量）。[DuckDB Parquet 读取说明](https://duckdb.org/docs/stable/data/parquet/overview)

每一行 Parquet 汇总记录的权重是 `count`。研究申报量时使用 `SUM(count)`。`COUNT(*)` 得到的是汇总行数。`created_at` 在月包中已按天取整，月份来自该字段。首尾月份可以只有部分日期，具体范围见本页下载核查说明。

月包属于汇总数据，Full CSV 字段表介绍的是逐条明细。可用列以程序显示的 `DESCRIBE sors` 结果为准。修改示例中的 SQL 即可按现有字段筛选平台、日期或类别，再汇总导出。

### 4. 常见问题

| 情况 | 处理方法 |
|---|---|
| `No module named duckdb` | 用第 2 步同一个虚拟环境中的 Python 重新运行安装命令，并用第 3 步的对应命令运行脚本。 |
| 提示未找到 Parquet 文件 | 确认 ZIP 已解压，且 `.parquet` 文件位于脚本旁边的 `data` 或其子文件夹内。 |
| 程序显示某列不存在 | 先查看字段列表，再将 SQL 中的列名改为当前文件实际提供的列名。 |
| 多月结果重复 | 检查是否混入了 Simple 与 Complete、同一月包的重复副本或已合并过的数据。 |
| Complete 月包读取较慢或内存不足 | 先处理一个月，查询中选择需要的列并加筛选条件，再逐月生成统计结果。 |

## 历史明细归档索引

- **索引范围**为 2023-09-25 至 2026-12-03，按归档提交日计算，首尾均包含。目录核对日期为 2026-12-04（北京时间）。最新 50 日已重新读取，历史部分沿用此前核对结果。
- [归档清单](archive-manifest.json)有 **1,166 个连续日期**，对应官方目录约 **443.00 亿条** SoR。官网标示的 ZIP 大小按二进制单位换算后合计约 **2.593 TB**。条数为目录所列提交记录数。
- 历史明细索引对应所有平台的 **Full CSV** 每日压缩归档。每个日期只列官方全平台数据一份。官方另外提供单平台文件、Light CSV、全平台 Full Parquet 和汇总文件。[官方下载入口](https://transparency.dsa.ec.europa.eu/explore-data/download)
- 归档清单逐日提供日期、官网列出的条数、估算压缩大小、官方下载地址和官方 SHA-1 文件地址。**清单表示源站覆盖，仓库的二进制存储状态以实际上传的 Releases 附件为准。**
- 欧盟委员会公开保留每日归档和汇总文件五年。Research API 的审核记录查询窗口为滚动最近六个月。官方下载入口可以直接获取较早的归档。[数据保留政策](https://transparency.dsa.ec.europa.eu/page/data-retention-policy) · [Research API](https://transparency.dsa.ec.europa.eu/page/research-api)

## Full CSV 字段

以下为 2026-12-02 公开 Full CSV 样本的 38 列，按表头顺序排列。2025-06-30 的历史样本包含其余 37 列。2025-07-01 提交格式更新，部分主类别和细分关键词的编码在更新前后不同。[官方字段清单](https://dsa.pages.code.europa.eu/transparency-database/dsa-tdb/dsa_tdb.types.html#dsa_tdb.types.all_columns) · [编码变更对照](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog)

| 字段 | 含义 |
|---|---|
| `uuid` | 理由说明在数据库中的唯一标识 |
| `decision_visibility` | 可见性措施，例如移除、禁用访问、降权、标注或年龄限制 |
| `decision_visibility_other` | 其他可见性措施的补充说明 |
| `end_date_visibility_restriction` | 可见性限制的结束日期 |
| `decision_monetary` | 变现或款项支付方面的限制措施 |
| `decision_monetary_other` | 其他变现限制的补充说明 |
| `end_date_monetary_restriction` | 变现限制的结束日期 |
| `decision_provision` | 服务提供方面的部分或全部暂停、终止等决定 |
| `end_date_service_restriction` | 服务限制的结束日期 |
| `decision_account` | 暂停或终止账号等处置 |
| `end_date_account_restriction` | 账号限制的结束日期 |
| `account_type` | 所涉账号类型，例如商业或个人 |
| `decision_ground` | 处置依据类别，例如涉嫌违法或违反平台条款 |
| `decision_ground_reference_url` | 所引用的法律依据或平台条款链接 |
| `illegal_content_legal_ground` | 判定内容涉嫌违法所依据的法律 |
| `illegal_content_explanation` | 说明为何认为内容违法的文本 |
| `incompatible_content_ground` | 判定内容违反规定所依据的平台条款 |
| `incompatible_content_explanation` | 说明为何认为内容违反平台条款的文本 |
| `incompatible_content_illegal` | 平台是否也将违反条款的内容认定为违法 |
| `category` | 主类别 |
| `category_addition` | 其他适用类别 |
| `category_specification` | 进一步描述类别的细分关键词 |
| `category_specification_other` | 预设词表之外的补充说明 |
| `content_type` | 所涉内容类型，例如文本、视频、图像或商品 |
| `content_type_other` | 其他内容类型的补充说明 |
| `content_language` | 所涉内容的语言 |
| `content_date` | 平台填报的内容创建日期 |
| `content_id_ean` | 商品 EAN-13 标识，如适用 |
| `territorial_scope` | 处置适用的国家或地区 |
| `application_date` | 处置措施生效日期 |
| `decision_facts` | 处置所依据的事实和情况，由平台填写 |
| `source_type` | 线索来源类型，例如平台主动发现、可信举报者或其他通知 |
| `source_identity` | 平台填报的线索提供者或举报来源说明 |
| `automated_detection` | 是否使用自动化手段发现内容 |
| `automated_decision` | 决定的自动化程度，例如全自动、部分自动或非自动 |
| `platform_name` | 提交平台的公开名称 |
| `platform_uid` | 归档中的平台唯一标识 |
| `created_at` | 理由说明在 DSA 数据库创建时的时间戳 |

## 来源与引用

European Commission-DG CONNECT, *Digital Services Act transparency database*, Directorate-General for Communications Networks, Content and Technology, 2023. [DOI](https://doi.org/10.2906/134353607485211) · [欧盟委员会数据许可](https://transparency.dsa.ec.europa.eu/page/data-license)
