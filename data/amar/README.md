# 月均活跃服务接受者数据

下载整理日期为 2026-12-04。数据对应 Papaevangelou 和 Votta（2025）研究及其使用的 2023 年平台报告。来源包括[论文原文](https://policyreview.info/articles/analysis/platform-observability-and-content-governance)、[YouTube H1 报告](https://storage.googleapis.com/transparencyreport/report-downloads/pdf-report-24_2023-1-1_2023-6-30_en_v1.pdf)、[YouTube H2 报告](https://storage.googleapis.com/transparencyreport/report-downloads/pdf-report-24_2023-7-1_2023-12-31_en_v1.pdf)、[TikTok 报告附录 G](https://sf16-va.tiktokcdn.com/obj/eden-va2/fsslreh7uulsn/DSA%20Report%20October%202023/DSA%20draft%20Transparency%20report%20-%2025%20October%202023.pdf#page=23)和[X 2023 年 11 月报告](https://cdn.sanity.io/files/kjy2lb0k/production/e60ed75c2b1ac4325b44d23c5eee65fc12358dd4.html?dl=)。

## 下载内容

- [论文平台数据 CSV](papaevangelou-votta-2025-platform-amar.csv)有 8 行，对应 Facebook、Instagram、LinkedIn、Pinterest、Snapchat、TikTok、X、YouTube。AMAR 与 SoR 数量来自论文表 1，报告期间来自表 3。`sors_per_1000_paper_amar` 按 SoR 数量除以 AMAR 再乘 1,000 计算。
- [分国数据 CSV](platform-reports-2023-country-amar.csv)有 108 行，覆盖 27 个 EU 成员国。YouTube 有 2023 年上半年和下半年两期，TikTok 为 2023-04-01 至 2023-09-30，X 为 2023-09-19 至 2023-10-27。每个期间、平台、国家一行。
- [Excel 工作簿](DSA-AMAR-2023.xlsx)包含上述两张数据表。
- [来源备份 ZIP](https://github.com/wzzzzw123/DSA-database/releases/download/monthly-aggregates-2026-12-04/amar-sources-2023.zip)保存成功下载的公开来源及下载状态清单。

## 字段与使用

平台表的 `paper_sor_start/end` 为论文 SoR 观察区间。`table3_period_start/end` 忠实记录论文表 3 所写期间。`paper_sor_count`、`paper_amar` 为论文报告值，`paper_doi` 保留出处。

分国表的 `reference_start/end` 为平台报告实际对应期间。`reported_total_amar` 保留报告给出的合计，`reported_signed_in`、`reported_signed_out` 保留分别报告的数值，`signed_out_unit` 说明登出部分的单位。空白代表该文件未单独提供该项。`source_url` 保留原报告位置。

AMAR 是一个报告期间的月均指标。这里有 2023 年的指定报告期值，用于后续年份研究时需要继续补充对应报告期的披露。

YouTube 分别报告登录账号和登出会话，两列各自保留，论文平台 AMAR 对应登录账号口径。分国总和受到跨国去重和四舍五入影响。[Google 报告方法说明](https://storage.googleapis.com/transparencyreport/report-downloads/pdf-report-24_2023-1-1_2023-6-30_en_v1.pdf)

X 原报告正文给出 2023-04-20 至 2023-10-20 的全 EU AMAR 为 115.2 million，同时说明因技术问题，分国表仅覆盖 2023-09-19 至 2023-10-27。论文采用的 126,120,951 等于分国表合计，论文表 3 所列期间与平台分国表实际期间存在差异。希腊、克罗地亚、拉脱维亚、罗马尼亚的分项相加与原报告合计各差 1，本文件保留原报告值。[X 原报告](https://cdn.sanity.io/files/kjy2lb0k/production/e60ed75c2b1ac4325b44d23c5eee65fc12358dd4.html?dl=)

TikTok 分国数值按十万人取整。数值从官方 PDF 附录 G 表格提取。PDF 二进制下载遇到源站连接失败，原报告链接保留在每行数据中。这里整理的 CSV 是依据公开表格提取的数据，作者原始复现文件尚未获得。

论文表 6 是按语言划分的人工审核员人数。AMAR 在论文表 1 和表 3 中列示。
