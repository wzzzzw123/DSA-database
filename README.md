# DSA database

**[下载官方月包（80 个 Parquet ZIP 文件）](https://github.com/wzzzzw123/DSA-database/releases/tag/monthly-aggregates-2026-12-04)**

打开 Release 后，在 **Assets** 中选择对应月份的 ZIP。

使用说明与字段查询可直接跳转到 [Windows / macOS 使用方法](#windows-和-macos-使用-parquet-月包)、[字段字典与官方原文](#字段字典与官方原文)、[2025 年改版对照](#2025-年-7-月-1-日前后的字段与分类变化)。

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

## 字段字典与官方原文

字段与词表核对日期为 **2026-12-05**。“官网原文”列可直接打开对应字段的完整英文说明，中文列为本仓库整理的解释与格式要求。枚举代码保留原样，英文选项名称按官网列示。这里分别说明逐条 Full CSV、提交 API，以及本仓库实际下载的汇总月包。

官方说明的两个关键短句是 “This is a required field and tells us the basis on which the decision was taken.”（决定依据）和 “Leave blank for indefinite.”（限制结束日期）。逐字段完整上下文见对应链接。[决定依据原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#decision-grounds-%28decision_ground%29) · [结束日期原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#end-date-of-account-restriction-%28end_date_account_restriction%29)

### 逐条 Full CSV 的 38 个字段

以下顺序来自本仓库核查过的 2026-12-02 Full CSV 样本。2025-06-30 样本有 37 列，差别是 `content_id_ean`。该样本差异与 2025-07-01 的官方分类改版分别记录，现有证据不足以把 EAN 列的首次加入日期直接定为 2025-07-01。[Full CSV 下载入口](https://transparency.dsa.ec.europa.eu/explore-data/download) · [官方预处理字段清单](https://dsa.pages.code.europa.eu/transparency-database/dsa-tdb/dsa_tdb.types.html#dsa_tdb.types.all_columns)


| CSV 字段 | 官网原文 | 格式及填写要求 | 中文解释 |
|---|---|---|---|
| `uuid` | [UUID](https://transparency.dsa.ec.europa.eu/page/api-documentation#uuid) | 字符串；数据库生成 | 每份 SoR 在数据库中的 UUID，可用于逐条记录识别。 |
| `decision_visibility` | [Decision visibility (decision_visibility)](https://transparency.dsa.ec.europa.eu/page/api-documentation#decision-visibility-%28decision_visibility%29) | 多选数组；四类限制措施至少填一类 | 内容可见性限制；取值见下文枚举表。同一 SoR 可同时有多个选项。 |
| `decision_visibility_other` | [Decision visibility other (decision_visibility_other)](https://transparency.dsa.ec.europa.eu/page/api-documentation#decision-visibility-other-%28decision_visibility_other%29) | 文本，最多 500 字符；选择 OTHER 时必填 | 其他可见性限制的补充说明。 |
| `end_date_visibility_restriction` | [End date of visibility restriction (end_date_visibility_restriction)](https://transparency.dsa.ec.europa.eu/page/api-documentation#end-date-of-visibility-restriction-%28end_date_visibility_restriction%29) | YYYY-MM-DD；不得早于 application_date | 可见性限制结束日；官网说明空白用于无限期限制。 |
| `decision_monetary` | [Monetary payments suspension, termination or other restriction (decision_monetary)](https://transparency.dsa.ec.europa.eu/page/api-documentation#monetary-payments-suspension%2C-termination-or-other-restriction-%28decision_monetary%29) | 单选；四类限制措施至少填一类 | 暂停、终止款项支付，或其他支付限制。 |
| `decision_monetary_other` | [Decision monetary other (decision_monetary_other)](https://transparency.dsa.ec.europa.eu/page/api-documentation#decision-monetary-other-%28decision_monetary_other%29) | 文本，最多 500 字符；选择 OTHER 时必填 | 其他支付限制的补充说明。 |
| `end_date_monetary_restriction` | [End date of monetary restriction (end_date_monetary_restriction)](https://transparency.dsa.ec.europa.eu/page/api-documentation#end-date-of-monetary-restriction-%28end_date_monetary_restriction%29) | YYYY-MM-DD；不得早于 application_date | 支付限制结束日；无限期可留空。 |
| `decision_provision` | [Decision about the provisioning of the service (decision_provision)](https://transparency.dsa.ec.europa.eu/page/api-documentation#decision-about-the-provisioning-of-the-service-%28decision_provision%29) | 单选；四类限制措施至少填一类 | 部分或全部暂停、终止服务提供。 |
| `end_date_service_restriction` | [End date of service restriction (end_date_service_restriction)](https://transparency.dsa.ec.europa.eu/page/api-documentation#end-date-of-service-restriction-%28end_date_service_restriction%29) | YYYY-MM-DD；不得早于 application_date | 服务限制结束日；无限期可留空。 |
| `decision_account` | [Decision about the account's status (decision_account)](https://transparency.dsa.ec.europa.eu/page/api-documentation#decision-about-the-account%27s-status-%28decision_account%29) | 单选；四类限制措施至少填一类 | 暂停或终止账号。 |
| `end_date_account_restriction` | [End date of account restriction (end_date_account_restriction)](https://transparency.dsa.ec.europa.eu/page/api-documentation#end-date-of-account-restriction-%28end_date_account_restriction%29) | YYYY-MM-DD；不得早于 application_date | 账号限制结束日；无限期可留空。 |
| `account_type` | [Account type (account_type)](https://transparency.dsa.ec.europa.eu/page/api-documentation#account-type-%28account_type%29) | 可选单选 | 受影响账号为商业账号或私人账号。 |
| `decision_ground` | [Decision grounds (decision_ground)](https://transparency.dsa.ec.europa.eu/page/api-documentation#decision-grounds-%28decision_ground%29) | 必填单选 | 平台申报的决定依据，取值为涉嫌违法或与平台条款不相容。 |
| `decision_ground_reference_url` | [Decision ground reference URL (decision_ground_reference_url)](https://transparency.dsa.ec.europa.eu/page/api-documentation#decision-ground-reference-url-%28decision_ground_reference_url%29) | 可选 URL | 所援引的平台条款或法律的链接。 |
| `illegal_content_legal_ground` | [Illegal content legal grounds (illegal_content_legal_ground)](https://transparency.dsa.ec.europa.eu/page/api-documentation#illegal-content-legal-grounds-%28illegal_content_legal_ground%29) | 文本，最多 500 字符；依据为违法时必填 | 所援引的具体法律依据；识别欧盟法或成员国法律需要进一步编码。 |
| `illegal_content_explanation` | [Illegal content explanation (illegal_content_explanation)](https://transparency.dsa.ec.europa.eu/page/api-documentation#illegal-content-explanation-%28illegal_content_explanation%29) | 文本，最多 2,000 字符；依据为违法时必填 | 平台解释为什么认为内容违法。 |
| `incompatible_content_ground` | [Incompatible content grounds (incompatible_content_ground)](https://transparency.dsa.ec.europa.eu/page/api-documentation#incompatible-content-grounds-%28incompatible_content_ground%29) | 文本，最多 500 字符；依据为违反条款时必填 | 所援引的具体合同或平台条款依据。 |
| `incompatible_content_explanation` | [Incompatible content explanation (incompatible_content_explanation)](https://transparency.dsa.ec.europa.eu/page/api-documentation#incompatible-content-explanation-%28incompatible_content_explanation%29) | 文本，最多 2,000 字符；依据为违反条款时必填 | 平台解释为什么认为内容与其条款不相容。 |
| `incompatible_content_illegal` | [Incompatible content illegal (incompatible_content_illegal)](https://transparency.dsa.ec.europa.eu/page/api-documentation#incompatible-content-illegal-%28incompatible_content_illegal%29) | 可选；Yes / No | 在以条款为依据时，平台是否还认为内容违法；空白表示未报告，研究中应保留缺失状态。 |
| `category` | [Category (category)](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-%28category%29) | 必填单选 | 主要内容类别；V1、V2 词表与改版关系见后文。 |
| `category_addition` | [Additional categories (category_addition)](https://transparency.dsa.ec.europa.eu/page/api-documentation#additional-categories-%28category_addition%29) | 可选数组 | 附加类别，可多选；选项与对应版本主类别词表相同。 |
| `category_specification` | [Category specification (category_specification)](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) | 可选数组 | 进一步描述违规事项的细分关键词，可多选；完整新旧词表见后文。 |
| `category_specification_other` | [Other keyword (category_specification_other)](https://transparency.dsa.ec.europa.eu/page/api-documentation#other-keyword-%28category_specification_other%29) | 可选文本，最多 500 字符；对应 KEYWORD_OTHER | 补充词表外事项。官网措辞为可以提供，未将此项表述为与 decision_visibility_other 相同的条件必填。 |
| `content_type` | [Content type (content_type)](https://transparency.dsa.ec.europa.eu/page/api-documentation#content-type-%28content_type%29) | 必填多选数组 | 受处理内容的类型，可同时是图片、文本、视频等。 |
| `content_type_other` | [Content type other (content_type_other)](https://transparency.dsa.ec.europa.eu/page/api-documentation#content-type-other-%28content_type_other%29) | 文本，最多 500 字符；选择 CONTENT_TYPE_OTHER 时必填 | 说明预设内容类型之外的类型。 |
| `content_language` | [Content language (content_language)](https://transparency.dsa.ec.europa.eu/page/api-documentation#content-language-%28content_language%29) | 可选；大写 ISO 639-1 两字母代码 | 内容语言，例如 EN 英语、DE 德语、FR 法语；语言代码与国家代码分开解释。 |
| `content_date` | [Content date (content_date)](https://transparency.dsa.ec.europa.eu/page/api-documentation#content-date-%28content_date%29) | 必填日期 YYYY-MM-DD；不早于 2000-01-01 | 内容上传、发布或开始被平台托管的日期。 |
| `content_id_ean` | [Content identifier (content_id)](https://transparency.dsa.ec.europa.eu/page/api-documentation#content-identifier-%28content_id%29) | 可选商品标识；API 中为 content_id 对象 | CSV 展平后的 EAN-13 商品编号；API 形式为 content_id 中的 EAN-13 键。作为标识符保存，保留可能存在的前导零。 |
| `territorial_scope` | [Territorial scope (territorial_scope)](https://transparency.dsa.ec.europa.eu/page/api-documentation#territorial-scope-%28territorial_scope%29) | 必填数组；30 个 EU/EEA 国家代码可组合 | 限制措施适用的地区；月包中进一步转换成字符串或特殊地区标签。 |
| `application_date` | [Application date (application_date)](https://transparency.dsa.ec.europa.eu/page/api-documentation#application-date-%28application_date%29) | 日期 YYYY-MM-DD；不早于 2020-01-01 | 限制措施开始生效的日期。 |
| `decision_facts` | [Facts and circumstances relied on in taking the decision (decision_facts)](https://transparency.dsa.ec.europa.eu/page/api-documentation#facts-and-circumstances-relied-on-in-taking-the-decision-%28decision_facts%29) | 必填文本，最多 5,000 字符 | 平台据以作出决定的事实和具体情况。 |
| `source_type` | [Information source (source_type)](https://transparency.dsa.ec.europa.eu/page/api-documentation#information-source-%28source_type%29) | 必填单选 | 促成调查或处理的线索来源，包括通知、可信举报者、平台主动发现等。 |
| `source_identity` | [Source identity (source_identity)](https://transparency.dsa.ec.europa.eu/page/api-documentation#source-identity-%28source_identity%29) | 可选文本，最多 500 字符 | 补充线索提供者或通知者信息；source_type 为 SOURCE_VOLUNTARY 时不采用此字段。 |
| `automated_detection` | [Automated detection (automated_detection)](https://transparency.dsa.ec.europa.eu/page/api-documentation#automated-detection-%28automated_detection%29) | 必填；Yes / No | 是否通过自动化手段发现相关内容。 |
| `automated_decision` | [Automated decision (automated_decision)](https://transparency.dsa.ec.europa.eu/page/api-documentation#automated-decision-%28automated_decision%29) | 必填单选 | 决定为全自动、部分自动或非自动；与自动发现分别记录。 |
| `platform_name` | [API response / CSV export](https://transparency.dsa.ec.europa.eu/page/api-documentation#the-response) · [导出代码](https://github.com/digital-services-act/transparency-database/blob/main/app/Exports/StatementExportTrait.php) | 数据库输出的字符串 | 提交这份 SoR 的平台公开名称；跨期研究需核对改名与别名。 |
| `platform_uid` | [Platform unique identifier (puid)](https://transparency.dsa.ec.europa.eu/page/api-documentation#platform-unique-identifier-%28puid%29) | CSV 导出字符串；对应 API 的 puid；最多 500 字符，可用字母、数字、连字符和下划线 | 平台自己为这份 SoR 提供的内部唯一编号，唯一性范围为该平台内；同一平台的不同 SoR 可以有不同编号。 |
| `created_at` | [API response / CSV export](https://transparency.dsa.ec.europa.eu/page/api-documentation#the-response) · [导出代码](https://github.com/digital-services-act/transparency-database/blob/main/app/Exports/StatementExportTrait.php) | 数据库输出的日期时间 | SoR 在数据库创建的时间；月包按天取整，归档提交日与措施生效日应分别使用。 |


`uuid` 是数据库中的 SoR 标识。`platform_uid` 对应平台提供的 SoR 内部编号，API 名称为 `puid`。将 `platform_uid` 当作平台身份编号会错误拆分平台。API 还返回 `id`、`permalink`、`self` 等元数据，本次核查的 CSV 表头包含上表 38 列。[PUID 原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#platform-unique-identifier-%28puid%29) · [官方导出映射](https://github.com/digital-services-act/transparency-database/blob/main/app/Exports/StatementExportTrait.php)

### 固定选项字段的全部取值

以下值用于对应的 V1/V2 字段。`decision_visibility` 和 `content_type` 可多选，`category` 是单个主类别，`category_addition` 和 `category_specification` 可多选。四类限制字段至少提供一类，其他条件必填关系见上表及原文。



#### `decision_visibility`


| 取值代码 | 官网英文选项 | 中文解释 / 原文 |
|---|---|---|
| `DECISION_VISIBILITY_CONTENT_REMOVED` | Removal of content | 移除内容 · [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#decision-visibility-%28decision_visibility%29) |
| `DECISION_VISIBILITY_CONTENT_DISABLED` | Disabling access to content | 禁用内容访问 · [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#decision-visibility-%28decision_visibility%29) |
| `DECISION_VISIBILITY_CONTENT_DEMOTED` | Demotion of content | 降低排序或可见性 · [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#decision-visibility-%28decision_visibility%29) |
| `DECISION_VISIBILITY_CONTENT_AGE_RESTRICTED` | Age restricted content | 年龄限制 · [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#decision-visibility-%28decision_visibility%29) |
| `DECISION_VISIBILITY_CONTENT_INTERACTION_RESTRICTED` | Restricting interaction with content | 限制与内容互动 · [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#decision-visibility-%28decision_visibility%29) |
| `DECISION_VISIBILITY_CONTENT_LABELLED` | Labelled content | 添加标签 · [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#decision-visibility-%28decision_visibility%29) |
| `DECISION_VISIBILITY_OTHER` | Other restriction (please specify) | 其他可见性限制 · [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#decision-visibility-%28decision_visibility%29) |


#### `decision_monetary`


| 取值代码 | 官网英文选项 | 中文解释 / 原文 |
|---|---|---|
| `DECISION_MONETARY_SUSPENSION` | Suspension of monetary payments | 暂停支付 · [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#monetary-payments-suspension%2C-termination-or-other-restriction-%28decision_monetary%29) |
| `DECISION_MONETARY_TERMINATION` | Termination of monetary payments | 终止支付 · [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#monetary-payments-suspension%2C-termination-or-other-restriction-%28decision_monetary%29) |
| `DECISION_MONETARY_OTHER` | Other restriction (please specify) | 其他支付限制 · [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#monetary-payments-suspension%2C-termination-or-other-restriction-%28decision_monetary%29) |


#### `decision_provision`


| 取值代码 | 官网英文选项 | 中文解释 / 原文 |
|---|---|---|
| `DECISION_PROVISION_PARTIAL_SUSPENSION` | Partial suspension of the provision of the service | 部分暂停服务 · [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#decision-about-the-provisioning-of-the-service-%28decision_provision%29) |
| `DECISION_PROVISION_TOTAL_SUSPENSION` | Total suspension of the provision of the service | 全部暂停服务 · [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#decision-about-the-provisioning-of-the-service-%28decision_provision%29) |
| `DECISION_PROVISION_PARTIAL_TERMINATION` | Partial termination of the provision of the service | 部分终止服务 · [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#decision-about-the-provisioning-of-the-service-%28decision_provision%29) |
| `DECISION_PROVISION_TOTAL_TERMINATION` | Total termination of the provision of the service | 全部终止服务 · [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#decision-about-the-provisioning-of-the-service-%28decision_provision%29) |


#### `decision_account`


| 取值代码 | 官网英文选项 | 中文解释 / 原文 |
|---|---|---|
| `DECISION_ACCOUNT_SUSPENDED` | Suspension of the account | 暂停账号 · [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#decision-about-the-account%27s-status-%28decision_account%29) |
| `DECISION_ACCOUNT_TERMINATED` | Termination of the account | 终止账号 · [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#decision-about-the-account%27s-status-%28decision_account%29) |


#### `account_type`


| 取值代码 | 官网英文选项 | 中文解释 / 原文 |
|---|---|---|
| `ACCOUNT_TYPE_BUSINESS` | Business | 商业账号 · [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#account-type-%28account_type%29) |
| `ACCOUNT_TYPE_PRIVATE` | Private | 私人账号 · [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#account-type-%28account_type%29) |


#### `decision_ground`


| 取值代码 | 官网英文选项 | 中文解释 / 原文 |
|---|---|---|
| `DECISION_GROUND_ILLEGAL_CONTENT` | Illegal content | 平台以内容违法为处理依据 · [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#decision-grounds-%28decision_ground%29) |
| `DECISION_GROUND_INCOMPATIBLE_CONTENT` | Content incompatible with terms and conditions | 平台以内容与其条款不相容为依据 · [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#decision-grounds-%28decision_ground%29) |


#### `content_type`


| 取值代码 | 官网英文选项 | 中文解释 / 原文 |
|---|---|---|
| `CONTENT_TYPE_APP` | App | 应用 · [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#content-type-%28content_type%29) |
| `CONTENT_TYPE_AUDIO` | Audio | 音频 · [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#content-type-%28content_type%29) |
| `CONTENT_TYPE_IMAGE` | Image | 图片 · [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#content-type-%28content_type%29) |
| `CONTENT_TYPE_PRODUCT` | Product | 商品 · [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#content-type-%28content_type%29) |
| `CONTENT_TYPE_SYNTHETIC_MEDIA` | Synthetic media | 合成媒体 · [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#content-type-%28content_type%29) |
| `CONTENT_TYPE_TEXT` | Text | 文本 · [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#content-type-%28content_type%29) |
| `CONTENT_TYPE_VIDEO` | Video | 视频 · [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#content-type-%28content_type%29) |
| `CONTENT_TYPE_OTHER` | Other | 其他内容类型 · [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#content-type-%28content_type%29) |


#### `source_type`


| 取值代码 | 官网英文选项 | 中文解释 / 原文 |
|---|---|---|
| `SOURCE_ARTICLE_16` | Notice submitted in accordance with Article 16 DSA | 按 DSA 第 16 条提交通知 · [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#information-source-%28source_type%29) |
| `SOURCE_TRUSTED_FLAGGER` | Notice submitted by a trusted flagger | 可信举报者提交通知 · [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#information-source-%28source_type%29) |
| `SOURCE_TYPE_OTHER_NOTIFICATION` | Other type of notification | 其他类型通知 · [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#information-source-%28source_type%29) |
| `SOURCE_VOLUNTARY` | Own voluntary initiative | 平台主动处理 · [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#information-source-%28source_type%29) |


#### `automated_decision`


| 取值代码 | 官网英文选项 | 中文解释 / 原文 |
|---|---|---|
| `AUTOMATED_DECISION_FULLY` | Fully automated | 全自动决定 · [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#automated-decision-%28automated_decision%29) |
| `AUTOMATED_DECISION_PARTIALLY` | Partially automated | 部分自动决定 · [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#automated-decision-%28automated_decision%29) |
| `AUTOMATED_DECISION_NOT_AUTOMATED` | Not automated | 非自动决定 · [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#automated-decision-%28automated_decision%29) |


`automated_detection` 和 `incompatible_content_illegal` 的 API 值为 `Yes`、`No`。预处理文件可能用布尔值或保留原字符串，导入后应检查实际类型，再统一编码。后一个字段可缺失，空白与 `No` 分开保留。[自动发现](https://transparency.dsa.ec.europa.eu/page/api-documentation#automated-detection-%28automated_detection%29) · [违法与条款重叠](https://transparency.dsa.ec.europa.eu/page/api-documentation#incompatible-content-illegal-%28incompatible_content_illegal%29)

### 国家、地区和语言取值

`territorial_scope` 的 API 值是一个或多个 EU/EEA 国家代码，表示限制适用地区。国家组合本身无法给出平台实际经营国家清单。[地域字段原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#territorial-scope-%28territorial_scope%29)


| 代码 | 国家 | 地域范围 |
|---|---|---|
| `AT` | 奥地利 | EU / EEA |
| `BE` | 比利时 | EU / EEA |
| `BG` | 保加利亚 | EU / EEA |
| `CY` | 塞浦路斯 | EU / EEA |
| `CZ` | 捷克 | EU / EEA |
| `DE` | 德国 | EU / EEA |
| `DK` | 丹麦 | EU / EEA |
| `EE` | 爱沙尼亚 | EU / EEA |
| `ES` | 西班牙 | EU / EEA |
| `FI` | 芬兰 | EU / EEA |
| `FR` | 法国 | EU / EEA |
| `GR` | 希腊 | EU / EEA |
| `HR` | 克罗地亚 | EU / EEA |
| `HU` | 匈牙利 | EU / EEA |
| `IE` | 爱尔兰 | EU / EEA |
| `IS` | 冰岛 | EEA，非 EU |
| `IT` | 意大利 | EU / EEA |
| `LI` | 列支敦士登 | EEA，非 EU |
| `LT` | 立陶宛 | EU / EEA |
| `LU` | 卢森堡 | EU / EEA |
| `LV` | 拉脱维亚 | EU / EEA |
| `MT` | 马耳他 | EU / EEA |
| `NL` | 荷兰 | EU / EEA |
| `NO` | 挪威 | EEA，非 EU |
| `PL` | 波兰 | EU / EEA |
| `PT` | 葡萄牙 | EU / EEA |
| `RO` | 罗马尼亚 | EU / EEA |
| `SE` | 瑞典 | EU / EEA |
| `SI` | 斯洛文尼亚 | EU / EEA |
| `SK` | 斯洛伐克 | EU / EEA |


月包会把地区数组拼为字符串，例如 `AT_FR_ES`，或使用 `EU`、`EEA`、`EEA_no_IS` 等归一化标签。EU 有 27 个成员国，EEA 为 EU 加冰岛、列支敦士登和挪威。官方月包文档对 EEA 的简写说明未完整列出列支敦士登，处理具体文件时应核对原数组、实际标签与对应处理代码。[API 的完整 EU/EEA 数组](https://transparency.dsa.ec.europa.eu/page/api-documentation#territorial-scope-%28territorial_scope%29) · [月包地区归一化说明](https://dsa.pages.code.europa.eu/transparency-database/dsa-tdb/data_sources.html#aggregated-data)

`content_language` 使用大写 ISO 639-1 语言代码。官网举例包括 EN 英语、BG 保加利亚语、HR 克罗地亚语、CS 捷克语、DA 丹麦语、NL 荷兰语、ET 爱沙尼亚语、FI 芬兰语、FR 法语、DE 德语、EL 希腊语、HU 匈牙利语、GA 爱尔兰语、IT 意大利语、LV 拉脱维亚语、LT 立陶宛语、MT 马耳他语、PL 波兰语、PT 葡萄牙语、RO 罗马尼亚语、SK 斯洛伐克语、SL 斯洛文尼亚语、ES 西班牙语、SV 瑞典语。官网将这些列为示例，合法语言范围以 ISO 639-1 和实际提交校验为准。例如国家使用 `GR`、`CZ`、`DK`，语言使用 `EL`、`CS`、`DA`。[语言字段原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#content-language-%28content_language%29)

### 汇总月包的字段与逐条数据如何对应

下面的列清单来自实际下载的 Simple、Complete Parquet 样本，并与官方预处理说明对照。Simple 样本有 **31 列**，Complete 样本有 **107 列**。表中区分 API 原值与预处理增加的归一化列。后续月份和处理版本的列应以实际表头为准。[官方月包说明](https://dsa.pages.code.europa.eu/transparency-database/dsa-tdb/data_sources.html#aggregated-data) · [官方字段类型与归一化规则](https://dsa.pages.code.europa.eu/transparency-database/dsa-tdb/dsa_tdb.types.html)


| 字段或字段族 | Simple | Complete | 含义及官网对应 |
|---|---|---|---|
| `automated_decision`、`automated_detection`、`category`、`decision_account`、`decision_ground`、`decision_monetary`、`decision_provision`、`platform_name`、`created_at`、`source_type`、`count` | 有 | 有 | 平台、日期、主类别、限制、依据、自动化、来源和计数。[月包说明](https://dsa.pages.code.europa.eu/transparency-database/dsa-tdb/data_sources.html#aggregated-data) |
| `CONTENT_TYPE_*`（13 列） | 有 | 有 | 内容数组展开为布尔列，含预处理归一化类型。[预处理内容枚举](https://dsa.pages.code.europa.eu/transparency-database/dsa-tdb/dsa_tdb.types.html#dsa_tdb.types.ContentType) |
| `DECISION_VISIBILITY_*`（7 列） | 有 | 有 | 可见性措施数组展开为布尔列。[措施原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#decision-visibility-%28decision_visibility%29) |
| `account_type`、`territorial_scope`、`incompatible_content_illegal`、`content_language`、`application_date`、`content_date`、`restriction_duration` | — | 有 | 地域、账号类型、内容语言、日期、违法重叠和限制时长。[Complete 说明](https://dsa.pages.code.europa.eu/transparency-database/dsa-tdb/data_sources.html#aggregated-data) |
| `STATEMENT_CATEGORY_*`（14 列，历史词表） | — | 有 | category_addition 数组展开为附加类别标记，主类别另外保留在 category。[类别原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#additional-categories-%28category_addition%29) · [展开映射](https://dsa.pages.code.europa.eu/transparency-database/dsa-tdb/dsa_tdb.types.html#dsa_tdb.types.columns_to_explode) |
| `KEYWORD_*`（55 列，历史词表） | — | 有 | 细分关键词标记。[关键词原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `uuid`、`platform_uid`、法律及条款解释、引用 URL、其他自由文本 | — | — | 逐条 Full/API 字段，汇总分组中没有保留这些逐条文本。[官方字段清单](https://dsa.pages.code.europa.eu/transparency-database/dsa-tdb/dsa_tdb.types.html#dsa_tdb.types.all_columns) |


API 的 `content_type` 有 8 个预设选项。月包另有 `CONTENT_TYPE_LINK`、`CONTENT_TYPE_ACCOUNT`、`CONTENT_TYPE_AD`、`CONTENT_TYPE_STICKER`、`CONTENT_TYPE_HASHTAG`，分别代表链接、账号、广告、贴纸、话题标签，是预处理对其他内容类型的归一化结果。[归一化方法](https://dsa.pages.code.europa.eu/transparency-database/dsa-tdb/data_sources.html#aggregated-data) · [官方预处理枚举](https://dsa.pages.code.europa.eu/transparency-database/dsa-tdb/dsa_tdb.types.html#dsa_tdb.types.ContentType)

月包 `created_at` 按天取整；`count` 是该组对应的 SoR 数量。按多选标签分组的总量可能发生重叠，一个 SoR 可以同时带有多个内容类型、关键词或措施标签。计算全体申报量时按原始分组行加总 `count`，计算各标签数量时明确是否允许重叠。[官方汇总方法](https://dsa.pages.code.europa.eu/transparency-database/dsa-tdb/data_sources.html#aggregated-data)

`restriction_duration` 是预处理生成的天数，起点为 `application_date`，终点按 `end_date_visibility_restriction`、`end_date_account_restriction`、`end_date_service_restriction`、`end_date_monetary_restriction` 顺序取首个非空值，结束日全空时为缺失。官网同页分别使用 average 和 median 描述汇总时长，文字口径存在差异；计算平均或中位时长前需核对所下载版本的配置和 ETL 实现。[时长原文及计算说明](https://dsa.pages.code.europa.eu/transparency-database/dsa-tdb/data_sources.html#aggregated-data)

## 2025 年 7 月 1 日前后的字段与分类变化

2025-07-01 起，SoR 提交格式更新为 V2，以衔接透明度报告实施条例。此前提交的 SoR 继续按 V1 保存。下面按官方 Changelog 的逐项对应关系整理，区分新增、退出、改码和英文说明变化。字段在 Changelog 中未列变更，表示该表未报告此项变化；对未列项的历史填写率、校验和导出布局仍需结合具体样本核实。[官方 Changelog 原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) · [实施条例 (EU) 2024/2835](https://eur-lex.europa.eu/eli/reg_impl/2024/2835/oj)

| 比较对象 | 2025-07-01 前的 V1 / 历史样本 | 2025-07-01 起的 V2 / 当前说明 | 官方出处 |
|---|---|---|---|
| `category` | 14 个主类别 | 16 个主类别，含新增、退出及改码 | [分类原文及对应表](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |
| `category_addition` | 使用 V1 类别词表 | 使用 V2 类别词表；与对应版本主类别共享选项 | [附加类别原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#additional-categories-%28category_addition%29) |
| `category_specification` | 历史月包有 55 个关键词布尔列 | 当前 API 词表去重后 69 个关键词；变更包括新增、退出、改码和说明变化 | [关键词原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) · [对应表](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |
| `category_specification_other` | 补充词表外事项 | 仍用于 KEYWORD_OTHER，后者的英文说明更新 | [补充字段原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#other-keyword-%28category_specification_other%29) |
| 其余决定措施、依据、自动化、来源、语言、地区、日期及标识字段 | 见逐字段字典与历史文件 | Changelog 未逐项列出这些字段的改动；当前格式和填写要求见各字段原文 | [字段定义](https://transparency.dsa.ec.europa.eu/page/api-documentation#statement-attributes) · [Changelog](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |
| Full CSV 表头 | 2025-06-30 样本为 37 列 | 2026-12-02 样本为 38 列，包含 content_id_ean；首次加入日期仍需另查 | [商品标识原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#content-identifier-%28content_id%29) · [导出代码](https://github.com/digital-services-act/transparency-database/blob/main/app/Exports/StatementExportTrait.php) |
| 月包加工布局 | 当前快照含历史词表展开列 | API 词表更新与预处理布局应分别核对，不能据 API 词表直接推定月包增加了同名列 | [月包处理说明](https://dsa.pages.code.europa.eu/transparency-database/dsa-tdb/data_sources.html#aggregated-data) |

### 主类别的 V1/V2 完整词表

下表同时适用于主类别 `category` 和附加类别 `category_addition`。V1 的 14 个代码由历史月包列与官方变更表核对，V2 为官网当前列示的 16 个代码。中文为释义。[V2 类别原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-%28category%29) · [新旧对应表](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog)


| 代码 | 官网英文名称 | 中文释义 | V1 | V2 | 来源 |
|---|---|---|---|---|---|
| `STATEMENT_CATEGORY_ANIMAL_WELFARE` | Animal welfare | 动物福利 | 有 | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-%28category%29) |
| `STATEMENT_CATEGORY_CONSUMER_INFORMATION` | Consumer information infringements | 消费者信息违规 | — | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-%28category%29) |
| `STATEMENT_CATEGORY_CYBER_VIOLENCE` | Cyber violence | 网络暴力 | — | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-%28category%29) |
| `STATEMENT_CATEGORY_CYBER_VIOLENCE_AGAINST_WOMEN` | Cyber violence against women | 针对女性的网络暴力 | — | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-%28category%29) |
| `STATEMENT_CATEGORY_DATA_PROTECTION_AND_PRIVACY_VIOLATIONS` | Data protection and privacy violations | 数据保护与隐私违规 | 有 | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-%28category%29) |
| `STATEMENT_CATEGORY_ILLEGAL_OR_HARMFUL_SPEECH` | Illegal or harmful speech | 违法或有害言论 | 有 | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-%28category%29) |
| `STATEMENT_CATEGORY_INTELLECTUAL_PROPERTY_INFRINGEMENTS` | Intellectual property infringements | 知识产权侵权 | 有 | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-%28category%29) |
| `STATEMENT_CATEGORY_NEGATIVE_EFFECTS_ON_CIVIC_DISCOURSE_OR_ELECTIONS` | Negative effects on civic discourse or elections | 对公共讨论或选举的负面影响 | 有 | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-%28category%29) |
| `STATEMENT_CATEGORY_NON_CONSENSUAL_BEHAVIOUR` | Non-consensual behaviour | 未经同意的行为 | 有 | — | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |
| `STATEMENT_CATEGORY_NOT_SPECIFIED_NOTICE` | Type of alleged illegal content not specified by the notifier | 通知者未说明涉嫌违法内容类型 | — | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-%28category%29) |
| `STATEMENT_CATEGORY_OTHER_VIOLATION_TC` | Other violation of provider’s terms and conditions | 其他违反平台条款行为 | — | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-%28category%29) |
| `STATEMENT_CATEGORY_PORNOGRAPHY_OR_SEXUALIZED_CONTENT` | Pornography or sexualized content | 色情或性化内容 | 有 | — | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |
| `STATEMENT_CATEGORY_PROTECTION_OF_MINORS` | Protection of minors | 未成年人保护 | 有 | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-%28category%29) |
| `STATEMENT_CATEGORY_RISK_FOR_PUBLIC_SECURITY` | Risk for public security | 公共安全风险 | 有 | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-%28category%29) |
| `STATEMENT_CATEGORY_SCAMS_AND_FRAUD` | Scams and/or fraud | 诈骗或欺诈 | 有 | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-%28category%29) |
| `STATEMENT_CATEGORY_SCOPE_OF_PLATFORM_SERVICE` | Scope of platform service | 平台服务范围 | 有 | — | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |
| `STATEMENT_CATEGORY_SELF_HARM` | Self-harm | 自我伤害 | 有 | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-%28category%29) |
| `STATEMENT_CATEGORY_UNSAFE_AND_ILLEGAL_PRODUCTS` | Unsafe and/or illegal products | 不安全或非法商品 | 有 | — | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |
| `STATEMENT_CATEGORY_UNSAFE_AND_PROHIBITED_PRODUCTS` | Unsafe, non-compliant or prohibited products | 不安全、不合规或禁止商品 | — | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-%28category%29) |
| `STATEMENT_CATEGORY_VIOLENCE` | Violence | 暴力 | 有 | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-%28category%29) |


### 主类别逐项变更


| 字段 | V1 原代码及英文说明 | V2 原代码及英文说明 | 变化类型 | 官网原文 |
|---|---|---|---|---|
| `category` | — | STATEMENT_CATEGORY_CONSUMER_INFORMATION (Consumer information infringements) | 新增选项 | [官方对应行](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |
| `category` | — | STATEMENT_CATEGORY_CYBER_VIOLENCE (Cyber violence) | 新增选项 | [官方对应行](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |
| `category` | — | STATEMENT_CATEGORY_CYBER_VIOLENCE_AGAINST_WOMEN (Cyber violence against women) | 新增选项 | [官方对应行](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |
| `category` | STATEMENT_CATEGORY_UNSAFE_AND_ILLEGAL_PRODUCTS (Unsafe and/or illegal products) | STATEMENT_CATEGORY_UNSAFE_AND_PROHIBITED_PRODUCTS (Unsafe, non-compliant or prohibited products) | 代码及说明变化；按官方对应行核对 | [官方对应行](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |
| `category` | STATEMENT_CATEGORY_SCOPE_OF_PLATFORM_SERVICE (Scope of platform service) | STATEMENT_CATEGORY_OTHER_VIOLATION_TC (Other violation of provider’s terms and conditions) | 代码及说明变化；按官方对应行核对 | [官方对应行](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |
| `category` | STATEMENT_CATEGORY_NON_CONSENSUAL_BEHAVIOUR (Non-consensual behaviour) | — | V2 退出选项；官网该行未给出直接后继 | [官方对应行](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |
| `category` | STATEMENT_CATEGORY_PORNOGRAPHY_OR_SEXUALIZED_CONTENT (Pornography or sexualized content) | — | V2 退出选项；官网该行未给出直接后继 | [官方对应行](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |
| `category` | — | STATEMENT_CATEGORY_NOT_SPECIFIED_NOTICE (Type of alleged illegal content not specified by the notifier) | 新增选项 | [官方对应行](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |


### 细分关键词完整词表

本表合并实际历史月包的 55 个 `KEYWORD_*` 列和当前官网去重后的 69 个关键词代码。官网当前列表中的 `KEYWORD_OTHER` 重复出现，表内按代码列一行。V1/V2 标记表示对应词表中是否列示；跨期语义变化还需参照下一张官方对应表。[当前关键词原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) · [历史枚举文档](https://dsa.pages.code.europa.eu/transparency-database/dsa-tdb/dsa_tdb.types.html#dsa_tdb.types.Keyword) · [官方变更表](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog)


| 代码 | 官网英文名称 | 中文释义 | V1 | V2 | 来源 |
|---|---|---|---|---|---|
| `KEYWORD_ADULT_SEXUAL_MATERIAL` | Adult sexual material | 成人性材料 | 有 | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_AGE_SPECIFIC_RESTRICTIONS` | Age-specific restrictions | 年龄限制 | 有 | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_AGE_SPECIFIC_RESTRICTIONS_MINORS` | Age-specific restrictions concerning minors | 针对未成年人的年龄限制 | 有 | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_ANIMAL_HARM` | Animal harm | 伤害动物 | 有 | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_BIOMETRIC_DATA_BREACH` | Biometric data breach | 生物识别数据泄露 | 有 | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_BULLYING_AGAINST_GIRLS` | Cyber bullying and intimidation against girls | 针对女孩的网络欺凌与恐吓 | — | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_CHILD_SEXUAL_ABUSE_MATERIAL` | Child sexual abuse material | 儿童性虐待材料 | 有 | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_CHILD_SEXUAL_ABUSE_MATERIAL_DEEPFAKE` | Child sexual abuse material containing deepfake or similar technology | 含深度伪造技术的儿童性虐待材料 | — | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_CONTENT_PROMOTING_EATING_DISORDERS` | Content promoting eating disorders | 鼓励进食障碍的内容 | 有 | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_COORDINATED_HARM` | Coordinated harm | 协同伤害 | 有 | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_COPYRIGHT_INFRINGEMENT` | Copyright infringements | 版权侵权 | 有 | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_CYBER_BULLYING_INTIMIDATION` | Cyber bullying and intimidation | 网络欺凌与恐吓 | — | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_CYBER_HARASSMENT` | Cyber harassment | 网络骚扰 | — | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_CYBER_HARASSMENT_AGAINST_WOMEN` | Cyber harassment against women | 针对女性的网络骚扰 | — | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_CYBER_INCITEMENT` | Cyber incitement to hatred or violence | 网络煽动仇恨或暴力 | — | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_CYBER_STALKING` | Cyber stalking | 网络跟踪 | — | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_CYBER_STALKING_AGAINST_WOMEN` | Cyber stalking against women | 针对女性的网络跟踪 | — | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_DANGEROUS_TOYS` | Dangerous toys | 危险玩具 | 有 | — | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |
| `KEYWORD_DATA_FALSIFICATION` | Data falsification | 数据伪造 | 有 | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_DEFAMATION` | Defamation | 诽谤 | 有 | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_DESIGN_INFRINGEMENT` | Design infringements | 外观设计侵权 | 有 | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_DISCRIMINATION` | Discrimination | 歧视 | 有 | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_DISINFORMATION` | Disinformation | 虚假信息，V1 单独编码 | 有 | — | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |
| `KEYWORD_FEMALE_GENDERED_DISINFORMATION` | Gendered disinformation | 性别化虚假信息 | — | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_FOREIGN_INFORMATION_MANIPULATION` | Foreign information manipulation and interference | 外国信息操纵和干预，V1 单独编码 | 有 | — | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |
| `KEYWORD_GENDER_BASED_VIOLENCE` | Gender-based violence | 基于性别的暴力 | 有 | — | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |
| `KEYWORD_GEOGRAPHICAL_REQUIREMENTS` | Geographical requirements | 地域要求 | 有 | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_GEOGRAPHIC_INDICATIONS_INFRINGEMENT` | Geographic indications infringements | 地理标志侵权 | 有 | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_GOODS_SERVICES_NOT_PERMITTED` | Goods/services not permitted to be offered on the platform | 平台不允许提供的商品或服务 | 有 | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_GROOMING_SEXUAL_ENTICEMENT_MINORS` | Grooming/sexual enticement of minors | 对未成年人的性诱骗 | 有 | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_HATE_SPEECH` | Illegal incitement to violence and hatred based on protected characteristics (hate speech) | 基于受保护特征的违法暴力与仇恨煽动 | 有 | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_HIDDEN_ADVERTISEMENT` | Hidden advertisement or commercial communication, including by influencers | 隐性广告或商业传播，含网红营销 | — | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_HUMAN_EXPLOITATION` | Human exploitation | 对人的剥削 | 有 | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_HUMAN_TRAFFICKING` | Human trafficking | 人口贩运 | 有 | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_ILLEGAL_ORGANIZATIONS` | Illegal organizations | 非法组织 | 有 | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_IMAGE_BASED_SEXUAL_ABUSE` | Image-based sexual abuse (excluding content depicting minors) | 基于图像的性虐待，不含未成年人 | 有 | — | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |
| `KEYWORD_IMPERSONATION_ACCOUNT_HIJACKING` | Impersonation or account hijacking | 冒充或账号劫持 | 有 | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_INAUTHENTIC_ACCOUNTS` | Inauthentic accounts | 不真实账号 | 有 | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_INAUTHENTIC_LISTINGS` | Inauthentic listings | 不真实商品或服务信息 | 有 | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_INAUTHENTIC_USER_REVIEWS` | Inauthentic user reviews | 不真实用户评价 | 有 | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_INCITEMENT_AGAINST_WOMEN` | Illegal incitement to violence and hatred against women | 针对女性的违法暴力与仇恨煽动 | — | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_INCITEMENT_VIOLENCE_HATRED` | General calls or incitement to violence and/or hatred | 一般性暴力或仇恨号召、煽动 | 有 | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_INSUFFICIENT_INFORMATION_ON_TRADERS` | Insufficient information on traders | 商家信息不足 | — | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_INSUFFICIENT_INFORMATION_TRADERS` | Insufficient Information on Traders | 商家信息不足，V1 编码 | 有 | — | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |
| `KEYWORD_LANGUAGE_REQUIREMENTS` | Language requirements | 语言要求 | 有 | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_MISINFORMATION` | Misinformation | 错误信息，V1 单独编码 | 有 | — | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |
| `KEYWORD_MISINFORMATION_DISINFORMATION` | Misinformation, disinformation, foreign information manipulation and interference | 错误信息、虚假信息及外国信息操纵和干预 | — | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_MISLEADING_INFO_CONSUMER_RIGHTS` | Misleading information about the consumer’s rights | 有关消费者权利的误导信息 | — | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_MISLEADING_INFO_GOODS_SERVICES` | Misleading information about the characteristics of the goods and services | 有关商品或服务特征的误导信息 | — | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_MISSING_PROCESSING_GROUND` | Missing processing ground for data | 缺少数据处理依据 | 有 | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_NONCOMPLIANCE_PRICING` | Non-compliance with pricing regulations | 不符合定价规定 | — | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_NON_CONSENSUAL_IMAGE_SHARING` | Non-consensual (intimate) material sharing, including (image-based) sexual abuse (excluding content depicting minors) | 未经同意分享私密材料或基于图像的性虐待，不含未成年人 | 有 | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_NON_CONSENSUAL_IMAGE_SHARING_AGAINST_WOMEN` | Non-consensual (intimate) material sharing against women, including (image-based) sexual abuse against women (excluding content depicting minors) | 针对女性的未经同意私密材料分享或图像性虐待 | — | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_NON_CONSENSUAL_ITEMS_DEEPFAKE` | Non-consensual items containing deepfake or similar technology using a third party's features | 未经同意的深度伪造内容，V1 编码 | 有 | — | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |
| `KEYWORD_NON_CONSENSUAL_MATERIAL_DEEPFAKE` | Non-consensual sharing of material containing deepfake or similar technology using a third party's features (excluding content depicting minors) | 未经同意分享使用他人特征的深度伪造材料，不含未成年人 | — | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_NON_CONSENSUAL_MATERIAL_DEEPFAKE_AGAINST_WOMEN` | Non-consensual sharing of material containing deepfake or similar technology using a third party's features against women (excluding content depicting minors) | 针对女性的未经同意深度伪造材料分享 | — | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_NUDITY` | Nudity | 裸体 | 有 | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_ONLINE_BULLYING_INTIMIDATION` | Online Bullying/Intimidation | 网络欺凌或恐吓，V1 编码 | 有 | — | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |
| `KEYWORD_OTHER` | Not captured by any other keyword | 其他关键词未涵盖事项 | 有 | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_PATENT_INFRINGEMENT` | Patent infringements | 专利侵权 | 有 | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_PHISHING` | Phishing | 网络钓鱼 | 有 | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_PROHIBITED_PRODUCTS` | Prohibited or restricted products | 禁止或限制商品 | — | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_PYRAMID_SCHEMES` | Pyramid schemes | 金字塔骗局 | 有 | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_REGULATED_GOODS_SERVICES` | Regulated goods and services | 受监管商品或服务 | 有 | — | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |
| `KEYWORD_RIGHT_TO_BE_FORGOTTEN` | Right to be forgotten | 被遗忘权 | 有 | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_RISK_ENVIRONMENTAL_DAMAGE` | Risk for environmental damage | 环境损害风险 | 有 | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_RISK_PUBLIC_HEALTH` | Risk for public health | 公共卫生风险 | 有 | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_SELF_MUTILATION` | Self-mutilation | 自残 | 有 | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_STALKING` | Stalking | 跟踪 | 有 | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_SUICIDE` | Suicide | 自杀 | 有 | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_TERRORIST_CONTENT` | Terrorist content | 恐怖主义内容 | 有 | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_TRADEMARK_INFRINGEMENT` | Trademark infringements | 商标侵权 | 有 | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_TRADE_SECRET_INFRINGEMENT` | Trade secret infringements | 商业秘密侵权 | 有 | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_TRAFFICKING_WOMEN_GIRLS` | Trafficking in women and girls | 贩运妇女和女孩 | — | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_UNLAWFUL_SALE_ANIMALS` | Unlawful sale of animals | 非法出售动物 | 有 | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_UNSAFE_CHALLENGES` | Unsafe challenges | 危险挑战 | 有 | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_UNSAFE_PRODUCTS` | Unsafe or non-compliant products | 不安全或不合规商品 | — | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_VIOLATION_EU_LAW` | Violation of EU law relevant to civic discourse or elections | 违反与公共讨论或选举有关的欧盟法 | — | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |
| `KEYWORD_VIOLATION_NATIONAL_LAW` | Violation of national law relevant to civic discourse or elections | 违反与公共讨论或选举有关的成员国法律 | — | 有 | [官网原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29) |


### 细分关键词逐项变更

以下完整覆盖官网 Changelog 中 `category_specification` 的各行，包括代码保留而英文说明改变的情况。旧版 `DISINFORMATION`、`MISINFORMATION`、`FOREIGN_INFORMATION_MANIPULATION` 与新版合并关键词的关系，需要按各行和当前定义一起解读。旧版字段是多选数组，将三个标签合并时先按每条汇总记录计算“至少一个为真”，再累加 `count`，避免重复计数。[官方新旧对应表](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog)


| 字段 | V1 原代码及英文说明 | V2 原代码及英文说明 | 变化类型 | 官网原文 |
|---|---|---|---|---|
| `category_specification` | — | KEYWORD_BULLYING_AGAINST_GIRLS (Cyber bullying and intimidation against girls) | 新增选项 | [官方对应行](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |
| `category_specification` | — | KEYWORD_CHILD_SEXUAL_ABUSE_MATERIAL_DEEPFAKE (Child sexual abuse material containing deepfake or similar technology) | 新增选项 | [官方对应行](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |
| `category_specification` | KEYWORD_ONLINE_BULLYING_INTIMIDATION (Online Bullying/Intimidation) | KEYWORD_CYBER_BULLYING_INTIMIDATION (Cyber bullying and intimidation) | 代码及说明变化；按官方对应行核对 | [官方对应行](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |
| `category_specification` | — | KEYWORD_CYBER_HARASSMENT (Cyber harassment) | 新增选项 | [官方对应行](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |
| `category_specification` | — | KEYWORD_CYBER_HARASSMENT_AGAINST_WOMEN (Cyber harassment against women) | 新增选项 | [官方对应行](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |
| `category_specification` | — | KEYWORD_CYBER_INCITEMENT (Cyber incitement to hatred or violence) | 新增选项 | [官方对应行](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |
| `category_specification` | — | KEYWORD_CYBER_STALKING (Cyber stalking) | 新增选项 | [官方对应行](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |
| `category_specification` | — | KEYWORD_CYBER_STALKING_AGAINST_WOMEN (Cyber stalking against women) | 新增选项 | [官方对应行](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |
| `category_specification` | — | KEYWORD_FEMALE_GENDERED_DISINFORMATION (Gendered disinformation) | 新增选项 | [官方对应行](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |
| `category_specification` | — | KEYWORD_HIDDEN_ADVERTISEMENT (Hidden advertisement or commercial communication, including by influencers) | 新增选项 | [官方对应行](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |
| `category_specification` | — | KEYWORD_INCITEMENT_AGAINST_WOMEN (Illegal incitement to violence and hatred against women) | 新增选项 | [官方对应行](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |
| `category_specification` | KEYWORD_INSUFFICIENT_INFORMATION_TRADERS (Insufficient Information on Traders) | KEYWORD_INSUFFICIENT_INFORMATION_ON_TRADERS (Insufficient information on traders) | 代码及说明变化；按官方对应行核对 | [官方对应行](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |
| `category_specification` | KEYWORD_DISINFORMATION (Disinformation) | KEYWORD_MISINFORMATION_DISINFORMATION (Misinformation, disinformation, foreign information manipulation and interference) | 代码及说明变化；按官方对应行核对 | [官方对应行](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |
| `category_specification` | — | KEYWORD_MISLEADING_INFO_CONSUMER_RIGHTS (Misleading information about the consumer's rights) | 新增选项 | [官方对应行](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |
| `category_specification` | — | KEYWORD_MISLEADING_INFO_GOODS_SERVICES (Misleading information about the characteristics of the goods and services) | 新增选项 | [官方对应行](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |
| `category_specification` | KEYWORD_NON_CONSENSUAL_IMAGE_SHARING (Non-consensual image sharing) | KEYWORD_NON_CONSENSUAL_IMAGE_SHARING (Non-consensual (intimate) material sharing, including (image-based) sexual abuse (excluding content depicting minors)) | 代码保留，英文说明变化 | [官方对应行](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |
| `category_specification` | — | KEYWORD_NON_CONSENSUAL_IMAGE_SHARING_AGAINST_WOMEN (Non-consensual (intimate) material sharing against women, including (image-based) sexual abuse against women (excluding content depicting minors)) | 新增选项 | [官方对应行](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |
| `category_specification` | KEYWORD_NON_CONSENSUAL_ITEMS_DEEPFAKE (Non-consensual items containing deepfake or similar technology using a third party's features) | KEYWORD_NON_CONSENSUAL_MATERIAL_DEEPFAKE (Non-consensual sharing of material containing deepfake or similar technology using a third party's features (excluding content depicting minors)) | 代码及说明变化；按官方对应行核对 | [官方对应行](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |
| `category_specification` | — | KEYWORD_NON_CONSENSUAL_MATERIAL_DEEPFAKE_AGAINST_WOMEN (Non-consensual sharing of material containing deepfake or similar technology using a third party's features against women (excluding content depicting minors)) | 新增选项 | [官方对应行](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |
| `category_specification` | — | KEYWORD_NONCOMPLIANCE_PRICING (Non-compliance with pricing regulations) | 新增选项 | [官方对应行](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |
| `category_specification` | — | KEYWORD_PROHIBITED_PRODUCTS (Prohibited or restricted products) | 新增选项 | [官方对应行](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |
| `category_specification` | — | KEYWORD_TRAFFICKING_WOMEN_GIRLS (Trafficking in women and girls) | 新增选项 | [官方对应行](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |
| `category_specification` | — | KEYWORD_UNSAFE_PRODUCTS (Unsafe or non-compliant products) | 新增选项 | [官方对应行](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |
| `category_specification` | — | KEYWORD_VIOLATION_EU_LAW (Violation of EU law relevant to civic discourse or elections) | 新增选项 | [官方对应行](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |
| `category_specification` | — | KEYWORD_VIOLATION_NATIONAL_LAW (Violation of national law relevant to civic discourse or elections) | 新增选项 | [官方对应行](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |
| `category_specification` | KEYWORD_OTHER (Other) | KEYWORD_OTHER (Not captured by any other keyword) | 代码保留，英文说明变化 | [官方对应行](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |
| `category_specification` | KEYWORD_HATE_SPEECH (Hate speech) | KEYWORD_HATE_SPEECH (Illegal incitement to violence and hatred based on protected characteristics (hate speech)) | 代码保留，英文说明变化 | [官方对应行](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |
| `category_specification` | KEYWORD_COPYRIGHT_INFRINGEMENT (Copyright infringement) | KEYWORD_COPYRIGHT_INFRINGEMENT (Copyright infringements) | 代码保留，英文说明变化 | [官方对应行](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |
| `category_specification` | KEYWORD_DESIGN_INFRINGEMENT (Design infringement) | KEYWORD_DESIGN_INFRINGEMENT (Design infringements) | 代码保留，英文说明变化 | [官方对应行](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |
| `category_specification` | KEYWORD_PATENT_INFRINGEMENT (Patent infringement) | KEYWORD_PATENT_INFRINGEMENT (Patent infringements) | 代码保留，英文说明变化 | [官方对应行](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |
| `category_specification` | KEYWORD_TRADE_SECRET_INFRINGEMENT (Trade secret infringement) | KEYWORD_TRADE_SECRET_INFRINGEMENT (Trade secret infringements) | 代码保留，英文说明变化 | [官方对应行](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |
| `category_specification` | KEYWORD_TRADEMARK_INFRINGEMENT (Trademark infringement) | KEYWORD_TRADEMARK_INFRINGEMENT (Trademark infringements) | 代码保留，英文说明变化 | [官方对应行](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |
| `category_specification` | KEYWORD_INCITEMENT_VIOLENCE_HATRED (Incitement to violence and/or hatred) | KEYWORD_INCITEMENT_VIOLENCE_HATRED (General calls or incitement to violence and/or hatred) | 代码保留，英文说明变化 | [官方对应行](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |
| `category_specification` | KEYWORD_MISINFORMATION (Misinformation) | — | V2 退出选项；官网该行未给出直接后继 | [官方对应行](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |
| `category_specification` | KEYWORD_FOREIGN_INFORMATION_MANIPULATION (Foreign information manipulation and interference) | — | V2 退出选项；官网该行未给出直接后继 | [官方对应行](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |
| `category_specification` | KEYWORD_REGULATED_GOODS_SERVICES (Regulated goods and services) | — | V2 退出选项；官网该行未给出直接后继 | [官方对应行](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |
| `category_specification` | KEYWORD_DANGEROUS_TOYS (Dangerous toys) | — | V2 退出选项；官网该行未给出直接后继 | [官方对应行](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |
| `category_specification` | KEYWORD_GENDER_BASED_VIOLENCE (Gender-based violence) | — | V2 退出选项；官网该行未给出直接后继 | [官方对应行](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |
| `category_specification` | KEYWORD_IMAGE_BASED_SEXUAL_ABUSE (Image-based sexual abuse (excluding content depicting minors)) | — | V2 退出选项；官网该行未给出直接后继 | [官方对应行](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog) |


### 对跨期研究的具体影响

- 保存原始代码、提交日期和版本标记。按 `created_at` 的提交日期区分 2025-07-01 前后的格式，并核对补报、历史归档和处理版本。[版本日期原文](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog)
- 对于官网直接给出新旧代码对应的类别，可建立带版本的对应表。退出类别、新增类别及范围扩大的关键词，需要另行定义可比较的上层研究类别，并保存映射依据。[官方对应表](https://transparency.dsa.ec.europa.eu/page/api-documentation#changelog)
- 新增类别在 V1 中缺少独立编码，将历史空缺直接记为零会引入人为断点。代码保留但定义变化的标签也需检查含义，例如 `KEYWORD_HATE_SPEECH`。[当前关键词与历史对应](https://transparency.dsa.ec.europa.eu/page/api-documentation#category-specification-%28category_specification%29)
- 本仓库月包快照保留历史 14 个类别布尔列和 55 个关键词布尔列。官网 V2 新代码与月包列布局分别核对，特别检查实际 `category` 取值及新类别的展开情况。对新编码覆盖不足的汇总字段，可进一步使用逐条 Full 数据重建所需统计。[预处理字段枚举](https://dsa.pages.code.europa.eu/transparency-database/dsa-tdb/dsa_tdb.types.html) · [逐条及汇总下载入口](https://transparency.dsa.ec.europa.eu/explore-data/download)
- 官方 Changelog 主要列示类别和关键词选项变化。`content_id_ean` 在 37/38 列样本间的导出差异、内容类型归一化增加的列、以及平均限制时长的加工，属于另外记录的导出与预处理问题。[API 内容标识](https://transparency.dsa.ec.europa.eu/page/api-documentation#content-identifier-%28content_id%29) · [汇总方法](https://dsa.pages.code.europa.eu/transparency-database/dsa-tdb/data_sources.html#aggregated-data)

英文说明与代码来源为 European Commission 的 DSA Transparency Database 官方文档，中文释义、分组和使用提示为本仓库整理。阅读具体字段时可使用每行的原文链接定位完整定义。官方说明、枚举和处理代码可能更新，历史分析应保留使用日期与文件版本。[官网字段总说明](https://transparency.dsa.ec.europa.eu/page/documentation) · [API 原文](https://transparency.dsa.ec.europa.eu/page/api-documentation) · [预处理文档](https://dsa.pages.code.europa.eu/transparency-database/dsa-tdb/data_sources.html)


## 来源与引用

European Commission-DG CONNECT, *Digital Services Act transparency database*, Directorate-General for Communications Networks, Content and Technology, 2023. [DOI](https://doi.org/10.2906/134353607485211) · [欧盟委员会数据许可](https://transparency.dsa.ec.europa.eu/page/data-license)
