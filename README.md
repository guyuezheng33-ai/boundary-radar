# 边界雷达 BoundaryRadar（V2.1）

> 一句话定位：判断一家公司跨界机器人是**真砸钱还是只喊口号**——年报原句带页码可直达巨潮 PDF，交叉验证资本开支与分部收入，分析师复核后一键导出原生 Excel / PPT 底稿。

- 作者：胡朝铮 ｜ 赛道：商汤小浣熊「百业千企 AI 实战季」· OPC 技能挑战赛（赛道一，单人参赛）
- **在线工作台（打开即用）**：https://guyuezheng33-ai.github.io/boundary-radar/
- 本地离线单文件（同源）：直接双击仓库 `index.html` 即可离线查询 2,046 张完整卡片与使用复核台

## 一、材料直接下载

| 材料 | 下载链接 |
|---|---|
| 16 页路演 PPT（明亮科技风） | https://guyuezheng33-ai.github.io/boundary-radar/materials/roadshow-v21.pptx |
| 6 页工具实机附录 PPT | https://guyuezheng33-ai.github.io/boundary-radar/materials/appendix-tools-v21.pptx |
| 完整研究与方法说明（writeup） | https://guyuezheng33-ai.github.io/boundary-radar/materials/writeup.md |
| 全流程检验报告（含第二十二节总门禁） | https://guyuezheng33-ai.github.io/boundary-radar/materials/test-report.md |
| 便携 Skill 完整包（1.73 MB，含引擎与数据） | https://guyuezheng33-ai.github.io/boundary-radar/prebuilt/boundary-radar-skill.zip |

## 二、八大工作台标签页与核心功能

1. **边界卡片**：3 秒出判断卡（状态、首次软表态年份、首个硬动作年份与间隔）；时点回放；逐句展开「为什么这么判」；原句补齐完整句并带 PDF.js 定位原页。
2. **人工复核台（首卡联动）**：5 组理由点选「认可为新边界 / 主业延伸 / 排除」；有效状态与 Snapshot SHA-256 实时重算；刷新不丢；导出 3 表复核 Excel；跟踪池与 ICS 到期日历。
3. **钱和收入**：五年营收/资本开支/在建工程/研发（CSV 对账通过）+ 机器人分部收入精确到万元与原表链接。
4. **公告催化**：1,565 条 2026 年最新公告事件、覆盖 259 家公司，五类事件筛选（如拓普 2026-12-05 公告收入占比 0.05%）。
5. **挑标的**：大白话筛选条件拆成可删除标签、多列排序、复制表格到剪贴板、相似公司推荐。
6. **产业链**：498 家五环节泳道图，拓普归属执行器/驱动总成并挂钩 50 亿基地项目。
7. **效果验证**：310 句人工盲判金标准、点时回测指标、4,688 句双通道一致率对比。
8. **跨主题 / 工具整合**：固态电池第二主题实跑；小浣熊实测大图、官方 `session.jsonl` 下载与三种接入口。
9. **全市场 / PDF 上传（顶部按钮）**：全 A 5,583 家代码/简称/拼音首字母检索；现场拖入陌生年报 PDF 在浏览器本地解析（不上传服务器）并导出 Excel。

## 三、核心实测数字

| 维度 | 实测值 |
|---|---|
| 310 句盲判六分类准确率 | **75.45%** vs 词规则 **50.73%**（错误率降低 50.17%） |
| 真动作 L1 召回率 | **74.85%** vs 词规则 **18.48%** |
| 4,688 句双通道逐标签一致率 | **82.76%**（κ=0.752；17.24% 分歧句进人工重点复核） |
| 前瞻两年落地率（t0 首提只表态 vs 同年未提及） | **29.3%**（41/140）vs **11.0%**（266/2,418），OR 3.35，五年分层全正；其中 **36 家次年已落地** |
| 点时回测超额沪深300（365d 软首提） | **+20.26%**（95% CI [11.92%, 26.75%]），用于尽调优先级排序，不构成投资建议 |
| 语料解析规模与速度 | 2,046 家 / 11,324 份年报 / 245.35 万页，解析段 **45.4 分钟** |
| 跨主题（固态电池） | 同源代码 SHA-256 一致，32 家实跑 31 检出信号、15 家进入投入期 |

## 四、小浣熊真实使用过程（官方轨迹可下载核验）

在小浣熊桌面端 **Local Agent** 中完整下发「跨界机器人真伪核验投研任务」，一次跑通未中断：

- **17 轮模型推理、24 次工具调用与 24 次结果返回配对**，模型 ID `sn-qwen4-max`。
- 小浣熊自写 Python（沙箱 Python 3.12，`User-Agent: Python-urllib/3.12`）调用边界雷达 HTTP 接口（服务端记录 10 条请求），自写脚本执行 **35 项断言全部通过**。
- 小浣熊亲自调用导出工具生成 6 表 Excel 与 5 页 PPT，并回读核对 SHA-256 一致；从发出任务到三文件落盘仅 **2 分 30 秒**。Run ID：`BR-20261228-173823-D0F859`。

公开核验文件：

- 官方会话轨迹 `session.jsonl`（1.45 MB）：https://guyuezheng33-ai.github.io/boundary-radar/evidence/raccoon_session.jsonl
- API 访问日志：https://guyuezheng33-ai.github.io/boundary-radar/evidence/raccoon_api_access.jsonl
- 小浣熊核验小结：https://guyuezheng33-ai.github.io/boundary-radar/evidence/raccoon_summary.md
- 小浣熊亲手导出的底稿：https://guyuezheng33-ai.github.io/boundary-radar/prebuilt/raccoon-output.xlsx

## 五、三种工具接入方式

- **便携 Skill 包**：下载 `prebuilt/boundary-radar-skill.zip` 解压，自带 `SKILL.md` 与全部引擎数据，已在干净目录独立解压实测通过。
- **stdio MCP**：协议 `2024-11-05`，`engine/mcp_server.py` 提供 8 个工具，全部通过真实子进程测试。
- **本地 HTTP API**：`engine/http_server.py` 监听 `8788` 端口，支持 card / financials / catalysts / screen / export 等接口并记录审计日志。
