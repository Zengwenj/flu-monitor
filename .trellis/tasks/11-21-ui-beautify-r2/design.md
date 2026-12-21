# A4.5 界面美化升级 · design.md（r2）

> 任务：`.trellis/tasks/11-21-ui-beautify-r2` ｜ 日期：2026-12-21 ｜ 状态：r2（修订 round-1 的 5 项 BLOCKER + ADVISORY A01）
> 依据：用户 m02567/m02570 两轮建议 + 用户 m02591/m02595 拍板 + gap 分析 `research/gap-analysis.md`（8 项 BLOCKER + 10 项歧义，已全部处置）。

## 1. 目标与非目标

### 1.1 用户目标（本轮原话要点）
在 A4「检验单」浅色医疗风基础上继续升级：**界面清晰可读性强、设计重点突出、现代科技元素、配色适配流行病监测主题**（m02567、m02570）。

### 1.2 用户已拍板的决策（m02591、m02595）
| 编号 | 决策 | 选择 |
|---|---|---|
| Q1 | A2 折叠二线卡 | **删除 A2**（默认页无二线卡，不新增） |
| Q2 | C2 三病原趋势 | **方案 i 单图多序列**（解冻 `trend_block`） |
| Q3 | B1 历史同期基线 | **近 3 年同周均值**，≥2 年有效才显示 |
| Q4 | C1 历史图加宽 | **改 viewBox 并更新 G 测试** |
| Q5–Q10 | 其余歧义 | 按 gap-analyst 推荐项采纳（见 §3 各条） |

### 1.3 非目标（明确不做）
- 深色模式、霓虹/玻璃拟态/入场动画/径向进度环（同 A4 §1.4）
- 任何数据/管线变更；不碰 `data/*.csv`、`search_catalog.py`、`compute_index.py`
- 新增默认页卡片（A2 已删）；恢复五页导航；改搜索交互契约
- 修复 B 小技术债、A3 支原体专题（独立任务）

## 2. 范围总览（两批）

**第一批（本任务主体，低风险）**：A1 页眉收拢、A4 分区眉标、B1 历史同期位置、B2 双列等高+metric tiles、C1 历史图加宽+锚点胶囊、D1 口径频率标、D3 搜索按钮主次。

**第二批（解冻+契约改动，单独一轮）**：C2 趋势图方案 i（解冻 `trend_block`）、C3 排行比例条+方向徽章（解冻 `ranking_block`）、B3 较上周徽章（`flu_block` 加字段）、D2 查询上下文条（改 `SEARCH_JS`）、A3 每卡状态点（需先落状态映射表）。

> **本任务 = 第一批**。第二批另开任务（`11-2X-ui-beautify-r3`），因解冻冻结函数+改 JS 契约需独立评审与基线更新。

## 3. 第一批设计（逐条）

### 3.1 A1 页眉收拢
- **结构**：`PAGE_TPL` 页眉改为一行：左=线性 SVG 图标（`currentColor`/`var(--brand)`，不用 check_lit 10 个 tracked hex）+ 标题「FluMonitor · 呼吸道传染病监测」+ 锚周微标「南方片 2026W50」（取 `views["flu_south_view"]["anchor"]`，与 02 卡一致，不写"数据更新至"）；右=搜索框（整段 `{searchbox}` 移入 header，含 `#query-view`）。
- **CSS**：≥900px 时 header 用 flex 两端对齐；`#q-list` 改绝对定位下拉（避免撑高 header）；`q-ver` 移到页脚（`<footer>` 内，不折叠）。
- **按钮**：`#q-go` 用 `#q-go` 选择器改主按钮样式（`var(--brand)` 底、白字、≥4.5:1），保留 `min-height:44px`、`font-size:16px`、`focus-visible` 字面。
- **红线**：`<div id="default-view">\n  <div class="banner">` 字面不动（check_lit:40）；新页眉文本全部 ≥12px、AA。

### 3.2 A4 分区眉标
- 每卡 h2 前加口径眉标（如「全国哨点口径」「省级官方」「月度平原区」），12px、`--ink-3`（5.82:1，AA 下限）、大写字距。
- 只在默认页 6 卡加；查询模板不动（`CARD_TITLES` 共用，走 `_card` 调用处或 CSS `::before`）。
- 标题本身已带口径，眉标补充**频率+地域**维度（如「WEEKLY · SOUTH」「MONTHLY · CHENGDU」），不重复标题文字。
- 「二线卡降对比」改为：二线信息（`.src`、`.q-ver`、页脚）降字号/降位置，不靠降低文字对比度（AA 硬基线）。

### 3.3 B1 相对历史同期位置
- **位置**：02 南方片卡（`flu_body_html`），一句话，如「较近 3 年同周均值低约 34%」。
- **数据**：`views["flu_south_view"]` 是 `build_flu_view()` 返回的 `{weeks, anchor, invalid_week_rows}`，**无 `history_data` 键**。须先调 `history_data(views["flu_south_view"])`（`src/build_site.py:338-372`）得 `{years:[{year, anchor_val,...}]}`，再传给 `flu_body_html`。
- **计算条件**（全部满足才输出百分比）：①当前锚周 `flu["state"]=="ok"` 且锚值有效；②历史有效年数 ≥2（`anchor_val` 非 None、非 conflict，合法 0 值不算缺失）；③历史均值 >0（零基线显示「往年同周基线为零，不可比」，不算百分比）。
- **边界**：当前锚周异常（`anchor_bad`）不输出比较句；历史含 conflict/None 跳过该年；不足 2 年显示「往年同周可比数据不足」。
- **文案红线**：不含「风险/安全/百分位/预测」。
- **传递**：`flu_body_html(flu, history=None)` 新增参数；`render()`/`_build_cards` 对南方片卡传 `history_data(views["flu_south_view"])`；查询模板 `zone_flu_south` 共用 `cards["flu_south"]` 自动生效。

### 3.4 B2 双列等高 + metric tiles
- **等高**：`#default-view` 改 `align-items:stretch`（:1057）；`.card` 在 `CSS_THEME` 覆盖加 `display:flex;flex-direction:column`（不改 PAGE_TPL 基础样式）；`.src` 加 `margin-top:auto` 沉底。
- **末尾来源段**：历史卡有多个 `.src.hist-note`（:623,645-651），仅**最后一个** `.src` 沉底——用 `.card > .src:last-of-type` 或给末尾加 `.src-end`；中间 `.src.hist-note` 保持正常间距。
- **tiles**：02 卡 `.kv` 块改 3 格 metric tiles（Goldstein / ILI% / 阳性率），**保留 `class="kv"`** 与三个 `<b>` 字面+空格（Q10 字面保全）。
- **验收基线**：`probe_gaps.py` 的"底部空白恒 19px"判据作废，改为"末尾 `.src` 底边到卡底距离恒定"（900/1280 两档）。

### 3.5 C1 历史图加宽 + 锚点胶囊（用户 Q4：改 viewBox）
- **viewBox**：`history_svg` W 280→520（H 按比例或微调），同步更新 `check_history_compat.py` G.test_01 期望值。**实施时先跑 G 测试确认当前期望串，再改源码与测试**（两处须同步）。
- **锚点胶囊**：本周锚点加竖虚线+胶囊标签「2026W50 · 229.43」（复用 :522 右对齐逻辑避让「第W周」文字）。
- **线宽**：历史年 1.6→2.0px（基于现状 `_HIST_STYLES`，非提案失实的 1.2px）。
- **说明文字**：保留 D17 必需句（「不是预测」「相对强度」「非风险等级/感染概率/百分位」）可见，只合并重复轴说明；可折叠的用 `<details>`。
- **渲染字号判据**：新增"font-size × 渲染宽/viewBox 宽 ≥10px"（360/1280 两档），补 probe_style 盲区。

### 3.6 D1 分区眉标（口径频率）
- **实现通道**：`_card()` 增 `kicker: str = ""` 参数，输出 `<span class="kicker">{kicker}</span>` 于 `<h2>` 前；**仅默认页 6 卡传值**，12 个查询模板调用不传（保持模板无新增标记）。
- **映射**：sc=「MONTHLY · CHENGDU」、flu_south=「WEEKLY · SOUTH」、hist_south=「HISTORICAL · SOUTH」、rank=「WEEKLY · NATIONAL」、trend=「TREND · 3 PATHOGENS」、child=「WEEKLY · PEDIATRIC」。
- **`.card::before` 处理**：保留 `::before` 序号（装饰性、已 `<720` 隐藏），kicker 放 h2 前作为正文一部分——避免 `:has()` 互斥复杂度，且序号移除会影响 `#default-view,#query-view{counter-reset:card}` 的既有语义。两者并存，序号仍装饰。
- 12px、`--ink-3`（5.82:1 AA）；`.kicker` 大写字距。
- **验收**：默认页 6 卡各有 kicker；查询模板 12 卡无 kicker、无 `::before` 序号变化（若保留序号则两者并存，序号仍装饰）。

### 3.7 D3 搜索按钮主次
- `#q-go` 主按钮（同 3.1）；「清空」「回成都」次按钮（描边/ghost）。
- `q-status` 就绪文案瘦身（保留「说明内联脚本未完成初始化」降级文案，Q11 断言）；`个单位`、`未找到匹配的省市`、`请从列表中选择` 字面保留。

## 4. 冻结函数与基线更新

| 函数/测试 | 本任务改动 | 基线更新 |
|---|---|---|
| `history_svg` | viewBox W 280→520、线宽、胶囊 | `check_history_compat.py` G.test_01 期望值更新 |
| `flu_body_html` | B1 历史同期句、B2 tiles | 无冻结冲突（非冻结函数），Q10 字面保全 |
| `_sc_body` | A4 眉标（若走此函数） | 非冻结，无冲突 |
| `PAGE_TPL`/`CSS_THEME` | A1/A4/D1/D3 | check_lit 字面、Q5 断言保全 |
| 冻结函数 | **零改动**（trend_block/ranking_block 等第二批再解冻） | Reg 基线不动 |

## 5. 验收（V1–V10 沿用 A4 框架）

- V1 构建退出 0；V3 失败集合=Q6 三项基线；V5 全断点 over=[]；V6 非 SVG 0 处 <12px、AA=0；V7 fill 版通过。
- V8 默认页总卡数=6（A2 删除，不增卡）；首屏可见卡数与总卡数分别命名（ADVISORY A45-PLAN-A01）。
- V10 oracle 复核。
- 新增：C1 渲染字号判据、B1 基线年数断言（含零基线/当前异常边界）、D1 仅默认页 kicker 断言（模板无 kicker）、B2 probe_gaps 新口径（末尾 .src 距卡底恒定）。

## 6. 实施顺序

A1 页眉 → A4 眉标 → D1 频率标（依赖页眉/卡片定稿）→ B2 tiles+等高 → B1 历史同期 → C1 历史图 → D3 按钮 → 统一 V1–V10。
