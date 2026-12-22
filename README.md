# 长上下文推理中的 KV Cache 优化

一场约 15 分钟的部门技术分享，共 17 页。从“模型为什么要回看上文”讲起，跟着一条历史 KV，看它如何被选中、分配热槽、提前搬运，最后被下一层使用。

[在线预览 PDF](KV-Cache.pdf) · [下载 PowerPoint（含逐页备注）](https://github.com/MadRose-P/ppt/raw/refs/heads/main/KV-Cache.pptx) · [下载离线 HTML](https://github.com/MadRose-P/ppt/raw/refs/heads/main/KV-Cache.html) · [逐页讲稿和 13 个问答](讲稿.md)

[下载全部材料（ZIP）](https://github.com/MadRose-P/ppt/archive/refs/heads/main.zip)，解压后即可在 Windows 上打开。

![封面、Echo 设备端元数据、跨层预取和最终方案](preview.jpg)

## 放映与备讲

- **用 PowerPoint 排练**：下载 PPTX，打开“演示者视图”。备注里有每页的起止时间、看图提示和口播稿。文字、图形和表格均可编辑，推荐微软雅黑与 Arial。
- **用浏览器放映**：把 HTML 下载到本地，用 Chrome 或 Edge 打开。按 `F` 切换全屏，方向键或空格翻页，`Home` / `End` 跳到首尾。图片、样式和字体已内嵌。GitHub 文件页只显示源码。
- **快速阅读**：PDF 与另两版页码相同。讲稿末尾的问答不占正片时间。

| 建议时间 | 页码 | 讲什么 |
| --- | --- | --- |
| 00:00–03:15 | 1–5 | 从会议纪要问答讲到推理、注意力、缓存和 256K 容量 |
| 03:15–07:45 | 6–9 | Echo 在 NPU 上查表、分槽，再看 MTP3 如何刷新尾部、让四行查询共用一份缓冲区 |
| 07:45–09:55 | 10–11 | 从组内共享取数计划，讲到第 7 层计算时提前搬入第 8 层的历史 KV |
| 09:55–12:50 | 12–14 | 四层回放、八卡时间线和整网预取开关实验 |
| 12:50–15:00 | 15–17 | 算出位置 130 的物理页和偏移，跟着这条 KV 走完最终方案，再讨论 |

## 数据出处与范围

依据项目 `kv-decode-shallow` 的归档版本 `b5e8c5c`。下列路径相对于原项目根目录。

| 页码 | 原项目记录 | 如何读 |
| --- | --- | --- |
| 5–11 | `integration/README.md`、`integration/echo_sparse_kv.py`、`integration/vllm_hooks.py`、`EIGHT_CARD_HANDOFF.md` | 选择位置由模型完成，Echo 管槽位和缺项。每行 BF16 主 KV 为 1,152 B；288 MiB 和 9 MiB 是单请求单层净载荷推算，不是整卡实测。 |
| 7、10 | `echo_plan.py`、`vendor/echo/csrc/echo/echo_lru_decode_tiles.h` | HTD、DTH、LRU 和空闲槽等元数据跨步驻留在 NPU。组内共享缺失位置和目标槽号，每层的 KV 数据独立。 |
| 8、12 | `profiles/open-swe100-four-layer/mtp/fixed/REPORT.md`、同目录 `summary.csv` | 40K 单卡第 7–10 层。242.05 µs 是 BS16、MTP3 后续步配对节省中位数；不是整网单 token 节省。 |
| 9 | `integration/README.md`、`echo_plan.py`、`integration/echo_sparse_kv.py` | 同一请求在同一主模型层的多行查询共用热槽，各行按自己的槽号清单读取。图中八次访问、两条补入均为示意。 |
| 13 | `profiles/full-200k/mindstudio/load-coverage.csv.gz`、同目录 `LOAD_COVERAGE.md` | 只统计 history。图示取 BS32、rank 6、回放 2、消费层 44。2,688 次历史预取均在下一层检查数据前完成，最少提前 187.96 µs。 |
| 14 | `profiles/open-swe-256k/REPORT.md`、同目录 `decode-evidence.json.gz` | 八卡同版串行与预取对照，每档一轮。45 对请求各 1,024 个输出 ID 一致；两模式均有与 TP8 预填充参考不一致的请求。 |
| 15–16 | `profiles/page-prefetch/REPORT.md`、同目录 `runs.csv`、`owners.csv.gz` | 八卡 256K、16 路、每请求 512 个输出，三轮中位数。组首先选请求 B 的页表行，再按逻辑页号取值。两种查法都只搬缺失的 KV 行。按行查询的 +5.94% 与第 14 页的预取收益来自不同实验，不能叠加。 |

HTML 使用 Noto Sans SC 字体子集，字体版权与 SIL Open Font License 1.1 已随文件内嵌。
