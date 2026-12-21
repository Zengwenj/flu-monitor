# A4.5 界面美化升级 · 前置缺口分析

> review_kind=gap；mode=advisory；object=A4.5 界面美化升级合并提案（A1–D3，主会话两轮建议合并稿）
> 分析者：gap-analyst（只读）；本文件由主会话代存（子代理会话无写工具）。

## 1. 已确认目标

- 在 2026-11-17 已上线的 A4「检验单」浅色医疗风基础上继续做界面升级（A4.5），仍只改 `src/build_site.py` 一个源文件，不碰 `data/*.csv`。
- 硬约束（逐条对照用）：D14/D15/D17/D19、诚实性红线、纯内联零外部依赖、搜索交互契约、冻结函数边界（A4 design §4）、Q10 字面切块、WCAG AA、无深色模式/霓虹/玻璃拟态/入场动画/径向进度环、`CSS_THEME` 原始字符串经 `{css}` 注入（GAP-A4-01）。
- 已有可复用基线：`check_search_query.py`（Q1–Q13，基线失败=Q6 三项，handoff §5 小项①）、`check_history_compat.py`（Reg/G/T 等）、`check_lit.py`、`check_view_toggle.py`、`probe_style.py`（fill 版 + selftest）、`probe_narrow.py`，均在 `.tmp_a4/` 与 `validation/tools/`。

---

## 2. 已核实的阻断项（BLOCKER）

### GAP-A45-01 A2「折叠二线卡」的前提与当前默认页事实不符
- **证据**：默认视图只渲染 6 张卡：`src/build_site.py:1945-1948`（`for k in ("sc","flu_south","hist_south","rank","trend","child")`）；当前产物 `site/index.html:246-280` 的 6 个 `<h2>` 同为这 6 张。北方片、黑龙江×2、重庆入口只存在于 12 个查询模板（`_slot_templates` `src/build_site.py:1814-1857`，`site/index.html:285-354`），**从未出现在成都默认首页**。
- **影响**：A2 写的「把北方片流感、黑龙江×2、重庆入口等对成都二线的卡收进 `<details>`」在默认页没有可折叠对象。照字面实施只有两条路：要么变成"新增 4+ 张卡到默认页再折叠"（内容/首屏契约扩张、与模板内容重复、默认页从 6 卡变 10+ 卡），要么 A2 整条作废。另外折叠若真做：`#default-view > .card:has(...)` 只匹配直接子元素（`src/build_site.py:1060-1066`），卡被 `<details>` 包住后全部失去栅格 span 与 `grid-column:1/-1`，需新增 `details` 规则；`#default-view > *{margin-bottom:0}`（:1059）也会让 details 内卡贴死。
- **最小修正**：A2 改为二选一并交用户：①**删除 A2**（默认页无二线卡）；②若用户确实想在默认页看北方片/黑龙江/重庆，则明确为"新增折叠参考区"（新范围，需单列验收：默认页新增卡数、首屏高度不增加、模板与默认页不重复计数值的断言）。不得以"收拢现有卡"表述进入设计稿。

### GAP-A45-02 C2/C3（以及 B3 的一部分）需要解冻冻结函数，提案未声明
- **证据**：冻结清单 `check_history_compat.py:105-106`：`_adjacent_week / svg_sparkline / trend_block / ranking_block / child_block / sichuan_block`，`test_01_source_identical` 逐字节比对源码、`test_02_outputs_identical_real_data` 比对输出（:108-119）。
  - C3 排行比例条 + 方向徽章：必须改 `ranking_block`（`src/build_site.py:733-742`）才能加 DOM；纯 CSS 无法按数值生成条宽。
  - C2 方案 i：必须改 `trend_block`（:722-730）改调 `svg_multi_trend`。
  - C2 方案 ii「保持 3 条 + 共图例 + 底线」：图例/底线是新 DOM/SVG 元素，同样必须改 `trend_block`；「扩宽」可纯 CSS 覆盖（但 `svg_sparkline` 内联 `style="…max-width:300px"` 在 :711，外部 CSS 需 `!important` 或改函数）。
- **影响**：任一项进入实施即触发 Reg 两项失败；A4 design §4 的"零改动"合规矩阵不再成立，必须在计划中写明解冻范围 + 基线快照更新方式（`base(TMP)` 对照源需同步）。不声明就写 design.md 会直接违反冻结矩阵。
- **最小修正**：在 design.md 冻结矩阵中新增"本任务解冻：ranking_block（C3）、trend_block（C2）"并规定基线更新步骤；或把 C2 降级为纯 CSS 扩宽（放弃共图例/底线）、C3 放弃比例条只做方向徽章 CSS 化。方案选择见 §4 问题 Q2。

### GAP-A45-03 C1 改 `history_svg` viewBox 会打断归档回归测试，且「1.2→1.6px」与现状不符
- **证据**：`history_svg` 尺寸常量 `W,H,L,R,T,B = 280,192,…`（`src/build_site.py:489`）；归档测试 `check_history_compat.py:524-529` `G.test_01_axis_domain_fixed` 断言输出含 `viewBox="0 0 280 192"`。线宽表 `_HIST_STYLES`（:398-407）为锚年 2.6、历史年 1.6/1.6/2.0——**不存在 1.2px 的线**。锚周竖虚线+「第{aw}周」文字已存在（:521-526），C1 描述的"加锚点竖虚线"是重复项，新增的只是带数值的胶囊标签。
- **影响**：W 改 520 即 G 测试失败（Reg 不含 G，但作为归档套件基线会被破坏）；不更新测试口径就无法声称"回归一致"。线宽描述失实会让设计稿写错参数。
- **最小修正**：二选一——①保留 `viewBox 0 0 280 192`，只改 `style` 的 `max-width`（视觉放大 2 倍，文字/线宽同步放大，需实测是否过粗）；②改 W/H 并在计划中明确更新 `G.test_01_axis_domain_fixed` 期望值 + 记录在 validation 基线。线宽改为"历史年 1.6→2.0px"之类基于现状的表述，删去"加竖虚线"。

### GAP-A45-04 B3 徽章文案「↑较上周 +X.Xpp」与 Q10 字面断言冲突，且 pp 口径未定义
- **证据**：`check_search_query.py:647-667`：有上周数据时断言卡内含 `"较上周 {arrow}"`（箭头在"较上周"之后）且不得含其他 `"较上周 {other}"`。现状 `mom` 只有方向无幅度（`src/build_site.py:315-321`，基于 **Goldstein 指数** `g_now vs g_prev` 比较）。"pp"是百分点，只适用于 ILI%/阳性率，不适用于 Goldstein 指数（指数点是相对强度，不是 pp）。
- **影响**：写成 `↑较上周 +X.Xpp` 会因不含 `较上周 ↑` 子串而挂 Q10；且若 pp 取 ILI% 变化，可能与 Goldstein 箭头方向相反（一个升一个降），同卡出现矛盾信号，踩 D17「箭头仅表较上周」的语义清晰性。
- **最小修正**：徽章文案必须保留 `较上周 {arrow}` 字面（如 `较上周 ↑ · +1.2pp`），并明确 pp 所指指标（建议：ILI% 与阳性率各自的 pp，各自标名；或干脆只做方向徽章，pp 放到数据表）。`flu_block` 需新增输出键（`prev["vals"]` 已有 ILI/阳性率，:322），并处理上周缺失/异常（:315-319）不出 pp。

### GAP-A45-05 B2 三格 metric tiles 必须保住 Q10 字面与 `:has(.kv)` 签名
- **证据**：`check_search_query.py:640-645` 断言流感卡内含 `<div class="big">{goldstein}<span class="unit">`、`ILI% <b>{south_ili_pct}%</b>`、`流感阳性率 <b>{south_flu_positive_pct}%</b>`、`第<b>{iso_week}</b>周`、`{iso_year}年第`（原文 `src/build_site.py:1211-1215`，注意 `ILI% <b>` 之间有且只有一个空格）。栅格用 `#default-view > .card:has(.kv)` 定位南方片卡（:1062），`.kv` 是该卡唯一内容签名。
- **影响**：把 `.kv` 换成 `.tiles` 类 → 卡片失去 span 5；改 `<b>` 结构或空格 → Q10 失败。
- **最小修正**：tile 外层保留 `class="kv"`（或加子类如 `kv tiles`），三个 `<b>` 字面与空格原样；在验收里列为字面保全项。另：`align-items:stretch`（:1057 改）会推翻 v9-fix-record §2/§10 的"卡内底部空白恒 19px"基线，`probe_gaps.py` 口径需重定（见 §5）。

### GAP-A45-06 A3「每卡统一状态点」缺数据契约，且"本周"无定义
- **证据**：默认 6 卡现有状态素材各不相同——sc：`_sc_body` 输出 `st-ok/st-wait/st-unknown`（:1252-1276）；flu_south：`flu_block` 只有 `line` 文本、`banner`、`anchor_bad`（:280-335），`.tag` 无 `st-*` 类（:1216）；rank：`pathogen_ranking()` 返回 `available/year/week/rows`（`compute_index.py:58-69`），无状态类；child：`child_rank()` 返回 `available/year/week/reason`（:72-93），无状态类；trend：`pathogen_trend()` 只返回点列（:96-101），**没有任何状态字段**；hist_south：由 south 视图派生，无 `.tag`。`run_status.json` 只在云端/显式 `--run-status` 构建时可用（`src/build_site.py:1877-1883`），本地 `--local` 构建拿不到（:86-88 横幅明说"未提供本次运行记录"）。四川模型只有三态，无失败态（A4 design §3 表）。
- **影响**："本周更新/待更新/状态未知"的"本周"若按 `date.today()` ISO 周比较，正常页面也会错标：当前锚周 2026W50（`data/flu_south.csv:207`），而今天 2026-12-21 是 2026W52，按"当周"比较会把最新数据标成"待更新"；且本地/云端构建日不同，同一份数据状态不同。trend 卡没有状态来源，硬造即违反诚实性。
- **最小修正**：在 design 中给每卡一张"状态源 → 状态"映射表，只用已有字段、不引入日期时钟：例如 sc 用 `line` 语义（现状）；flu/hist 用 `anchor_bad`/`banner`/`state`；rank/child 用 `available` + `reason`；trend 若无失败语义就标"未知/不适用"或沿用 ranking 状态（需明确）；"本周更新"改为不含"本周"的相对表述（如"最新已收录 2026W50"）或基于 `run_status` 源状态（仅云端显示，本地不显示——需用户确认是否接受本地无状态点）。状态点必须有可读文本/`aria-label`，不能只靠颜色（WCAG 1.4.1），且不得被 `<720` 的隐藏规则吞掉。

### GAP-A45-07 D1 口径频率标用 `:has()` 定位时签名不唯一，且现位置与 A3 冲突
- **证据**：`.card::before` 现在占右上角（:962，`content:counter(card,decimal-leading-zero)`，`<720` 隐藏 :1052，颜色 `--ink-4 #8C9BA2` 仅限装饰、不满足正文 AA :948）。`:has()` 签名在模板里会撞车：`:has(.childg)` 同时命中 child 卡、`hlj_sent`、`zone_names_south/north`（`src/build_site.py:752,829-857,902-916`）；`:has(.kv)` 同时命中南方片/北方片卡与重庆卡（:933 重庆也有 `.kv`）；`:has(.rank)` 同时命中默认排行与 `national_rank` 模板。A3 的状态点也要求"右上角"。
- **影响**：一条 `:has(.kv)::before{content:"WEEKLY · SOUTH"}` 会把重庆卡也标成南方片周度；D1 与 A3 在同一角落叠加；频率标若用 `--ink-4` 或 <12px 会挂 V6（非 SVG 文本 0 处 <12px、AA=0）；`<720` 整条 `::before` 被隐藏，手机端频率标消失。
- **最小修正**：D1 用 `:has()` 组合限定（如 `#default-view > .card:has(.kv):not(:has(.childg))`、排除 `cq` 用 `:has(.kv)` 且无 `.big`/`未转成数值` 之类稳定特征，需逐个验证互斥），并给 12 个模板卡列出完整映射表（含 `local_nodata`/`prov_nodata`/`cq_links` 的取值或留空）；字号 12px、颜色 ≥`--ink-3`；明确 `<720` 是显示还是隐藏；与 A3 状态点定好左右/上下分工（如状态点+频率标同处一行，或状态点移到 h2 左侧）。

### GAP-A45-08 D2 上下文条受三重结构契约约束，提案未给实现通道
- **证据**：`renderResult` 清空 `#query-view` 后克隆模板（`src/build_site.py:1539-1567`），JS 禁 `innerHTML`（Q4 :307-311，仅可用 `createElement/textContent/cloneNode`）；脚本段数必须恰为 3（Q4 :313-315；新增一个 `<script type="application/json">` 即失败）；新增模板必须被某条 recipe 引用否则 `_validate_pages` 报孤儿（:2047-2049、Q4 :317-320），而改 recipe 列表会撞 Q2/Q3 的精确列表断言（:119-139）；JS 注释契约"脚本不计算任何数值或口径"（:1339）；`renderResult` 会把焦点给 `queryView.querySelector("h2, h3, h1")`（:1559-1562）——上下文条若用 `h2` 会抢焦点。`#q-home`（"回成都"）已存在（:1754, :1646-1651），D2 的"返回成都"是第二个入口。
- **影响**：不指定通道就无法写 implement.md；走"新模板"或"新 JSON 脚本"直接挂 Q4/`_validate_pages`/Q2/Q3。
- **最小修正**：唯一低风险通道 = 在 `SEARCH_JS` 的 `renderResult` 内用 DOM API 构建上下文条（地区名取 `unit.name`；口径层级用 JS 内的**静态**槽位→标签映射表，不引入新数据；"返回成都"按钮复用 `showDefault("已恢复成都默认")` 逻辑并清空 `qEl.value`）；上下文条用 `role="note"`/`<p>` 不用 `h2`，保持焦点落在首个结果卡标题；验收加 Q4/script==3/check_view_toggle 三断言。

---

## 3. 真实歧义（需用户拍板，不自动算 BLOCKER）

| 编号 | 提案项 | 分叉点 | 推荐 |
|---|---|---|---|
| Q1 | A2 | 删除 A2，还是"新增折叠参考区"？ | **删除 A2**（默认页本就没有二线卡；新增=范围扩张+与模板重复） |
| Q2 | C2 | 方案 i（单图多序列，新 `svg_multi_trend`）还是 ii（保留 3 条，扩宽+共图例+底线）？ | **方案 i**：3 条各自小图在 7 列卡里仍偏窄，共图例+单坐标轴更好比较；代价是解冻 `trend_block` + 重定 hex 基线（见 §5）。若不想解冻 → 只做 CSS 扩宽，放弃图例/底线 |
| Q3 | B1 | 基线口径：近 3 年同周（不含今年）的**均值** / 中位数 / 去年同周？最少需要几年有效值才显示？ | 近 3 年（锚年-1..-3）同周**均值**，且必须 ≥2 年有效才显示，并写出"基于 N 年同周均值（年份列出）"；不足则显示"往年同周可比数据不足"。数据现状：2023W50=474.98、2024W50=47.08、2025W50=520.89，均值 347.65，2026W50=229.43（低约 34%）——离散度极大，中位数 474.98 会给出完全不同的结论，必须让用户知道 |
| Q4 | C1 | 改 viewBox（需更新 G 测试）还是保留 280×192 只放大 CSS？ | 保留 viewBox 只改 CSS `max-width`（免动测试），但需实测线宽/文字是否过粗 |
| Q5 | C1 | "3 段说明文字折叠/精简"到什么程度？ | 保留 D17 必需句（"不是预测"、"相对强度"、"非风险等级/感染概率/百分位"）为可见文字，只合并重复的轴说明；不整段删除 |
| Q6 | C3 | 比例条标尺：0–100% 真实刻度（多数条很短）还是按当期最高项归一（需标"相对最高项"）？ | **0–100% 真实刻度**并印"标尺 0–100%"；归一化容易被读成"占比" |
| Q7 | A3 | 本地构建（无 `run_status`）是否允许不显示"本周更新"类状态点？ | 允许：本地只显示数据自身的状态（正常/异常/未取得），云端才叠加本轮获取状态；或统一改成不含"本周"的文案 |
| Q8 | D1/A3 | 右上角归属：频率标 + 状态点如何排布？`<720` 是否保留频率标？ | 状态点常显（含文字），频率标 ≥720 显示、<720 隐藏（与现序号一致） |
| Q9 | A1 | 页眉"锚周微标"取哪个锚？ | 取南方片锚周（与 02 卡一致）并写"南方片 2026W50"；不要写"数据更新至"这种暗示全部卡片同周的措辞 |
| Q10 | A1 | `q-ver` 移页脚还是折叠？ | 移到页脚（不折叠），保留目录版本可核查性 |

---

## 4. 隐藏需求（提案没说但必须做）

1. **A1 页眉**
   - `{searchbox}` 是整段 `<section class="search">`，内含 `#q`、`#q-list`、`#q-status`、`q-ver`、`#query-view`、`<noscript>`（`src/build_site.py:1744-1763`）。"桌面端右置搜索"= 移动整段（含结果容器），`#query-view` 会随之上移到页眉下方；`SEARCH_JS` 只按 id 取元素（:1375-1386），移动本身不破 JS，但 `#q-list` 目前是文档流内列表（非绝对定位，:1140），放进横向 header 会撑高或溢出，需 CSS 处理。
   - 新增"线性 SVG 图标"：`check_lit.py:71-83` 对产物所有 `<svg>…</svg>` 片段统计 10 个 hex（`#c0392b/#7f8c8d/#8e44ad/#1f4e79/#999/#6b7280/#e5e7eb/#eef0f2/#4b5563/#f3f4f6`）并与 `before-product.html` 相等。图标若用了其中任一 hex 即失败——用 `currentColor`/`var(--brand)` 或新 hex，并在验收注明。
   - 字面 `'<div id="default-view">\n  <div class="banner">'`（`check_lit.py:40`）靠的是本地构建时 `run_banner` 首行就是 `<div class="banner">`（:87-88 与 PAGE_TPL :1167-1169 相邻）。不得在 `<div id="default-view">` 与 `{run_banner}` 之间插入任何内容。
   - 「查询」改主按钮：`#q-go` 仍是 `.q-btn`（:1752），CSS 用 `#q-go` 选择器即可；保留 `min-height:44px`、`font-size:16px`、`focus-visible` 字面（Q5 :332-335）。
   - 新页眉文本全部计入 V6（非 SVG 文本 0 处 <12px、AA=0）。

2. **A4 分区眉标 / "二线卡降对比"**
   - `CARD_TITLES`（:1290-1303）被默认页与 `_slot_templates`（:1839-1846）共用；眉标若加进 `CARD_TITLES` 会同时进查询模板。只在默认页加则要走 `_card` 调用处或 CSS。
   - 标题本身已带口径（"（月度 · 成都=平原区）""（周度）"），眉标是重复信息——需说明它带来什么新信息，否则是装饰。
   - "降对比"不能靠降低文字对比度：`--ink-3 #56686F` 5.82 已是可读下限，再降即破 AA（A4 实测 0 违规是硬基线）。降级应靠字号/位置/底色/边框，不靠颜色。

3. **B1 相对历史同期位置**
   - 数据来源只能是南方片自身的 `history_data`（`src/build_site.py:338-372`，窗口 = 锚年 + 前 3 年，`range(ay, ay-4, -1)` :344；每年 `anchor_state`/`anchor_val` 可为 None/fail/conflict）。不得用全国 FluNet（D17）。
   - `flu_body_html(flu)` 只收 flu dict（:1186），拿不到 history；需要从 `render`/`_build_cards` 传入南方片历史（`views["flu_south_view"]` 已存在 :1917），且只对南方片卡计算（北方/黑龙江无 history 视图）。
   - `flu_body_html` 同时用于 `zone_flu_south` 模板（:1824, :1839）→ 这句话也会出现在查询"南方片"卡；需确认这是想要的行为（口径一致，应可接受）。
   - 文案禁止"风险/安全/百分位"；必须写清基线年份与年数。

4. **C1 图表**
   - **viewBox 缩放与探针盲区**：`probe_style` 读的是 computed `font-size`（用户单位），不是渲染后像素。若 W=520 而卡片在 360px 下可用宽约 296px，12px 字实际渲染 ≈ 6.8px，探针仍报 ≥10px 通过。必须新增"渲染字号 = font-size × 渲染宽 / viewBox 宽 ≥ 10px"判据（360 与 1280 两档）。
   - 胶囊标签需避让既有「第{aw}周」文字（:525-526，y=12）与锚年端点；左右对齐逻辑已有 `right = xa > L + pw/2`（:522）可复用。
   - 折叠说明文字：`Q10` 断言卡内含"不是预测"、"历年同周对比"、"Goldstein 相对强度指数"（`check_search_query.py:703-707`）；`<details>` 内仍算 DOM 文本可通过，删除则失败。
   - SVG 内新文字颜色会被 CSS 属性选择器重着色（:1020-1021 只命中 `#999/#6b7280/#c0392b/#7f8c8d/#8e44ad`），新文字直接用墨色即可。

5. **C2 趋势**
   - 方案 i 的新函数必须沿用 `_adjacent_week` 断点语义（缺周断线不画 0，:670-678），且 `:has(.trendrow)` 签名（:1065）与 `.trendrow` 样式（:1029-1030、:1072-1075）要么保留要么同步改；`svg text[y="68"]` 只对旧 sparkline 生效（v9-fix-record §8）。
   - 多序列不能只靠颜色区分（WCAG 1.4.1）：需图例文字 + 直接标注或线型/标记差异；图例文字按 HTML 文本计 V6（≥12px、AA）。
   - 改动 SVG 会改变 `check_lit` 的 hex 计数基线（`#c0392b/#7f8c8d/#8e44ad/#999/#6b7280` 等）→ 必须重拍 `before-product.html` 快照并在 validation 记录"基线更新"。
   - 方案 i 后默认页 `.trendrow` 从 3 变 1（`probe_template_trend` 基线变），`check_history_compat` Reg `test_02` 因 `trend_block` 输出变化失败 → 更新基线。

6. **C3 排行**
   - `national_rank` 模板必须仍含百分比数字（`check_search_query.py:994-997` 用 `\d+(?:\.\d+)?\s*%` 做对照断言）；比例条不要把 `%` 从文本里拿掉。
   - `pathogen_ranking()` 的 `arrow` 由 `delta_last_week` 推出（`compute_index.py:50-55, 67-69`），无上周数据时是 `—`；徽章需兼容 `—`。
   - 排行卡在默认页与 `national_rank` 模板共用同一函数（:1845-1846）→ 比例条也会进查询页。

7. **D3 搜索按钮/文案**
   - 就绪文案在 JS `init()` 末尾（:1715）；`#q-status` 静态降级文案含"说明内联脚本未完成初始化"被 Q11 断言（`check_search_query.py:770`），不能改。`个单位` 还被 Q1 断言（:101），由 `noMatchText`（:1596-1598）与 `BASE_STATUS_TAIL`（:1346）保留即可。
   - 三按钮 44px 触控目标不能缩（Q5 `min-height:44px`）；主按钮需 AA。

8. **通用**
   - 新 CSS 一律写进 `CSS_THEME` 原始字符串（单花括号），注释里不能出现 4 个禁串（`_validate_pages` :1991 整页逐字扫，不分注释）。
   - 不得出现 `innerHTML` 等 Q4 禁词（:307-311）。
   - `  <div class="card">` 字面不能变（`_card` :765-766；Q10 `_card_block` 靠它切块 :630-634）；`.big` 结构不动（`check_lit` :59-60）。

---

## 5. 缺失验收（每条提案补可验证标准）

| 项 | 缺失的验收判据 |
|---|---|
| A1 | 页眉在 360/900/1280 无溢出、无与标题重叠；`#q-go` 与主按钮对比度 ≥4.5；`q-ver` 出现位置（页脚）grep 恰 1 次；新 SVG 图标不改变 10 个 tracked hex 计数；`<div id="default-view">\n  <div class="banner">` 字面仍存在；页眉"锚周"与南方片锚周一致（夹具/实时数据断言） |
| A2 | 若删除：无验收；若保留：默认页卡数、details 默认闭合、summary 触控高 ≥44px、`details` 内卡在 ≥900px 的栅格行为（或明确单列）、首屏高度不增、Q10/Q2 通过 |
| A3 | 每张默认卡都有状态元素且状态来自 §GAP-A45-06 映射表；每个状态有可读文本（非仅颜色）；360 下状态点不被隐藏；夹具覆盖正常/待更新/失败或未知；与 `run_status` 缺失（本地）时的表现有断言 |
| A4 | 眉标 12px、AA 通过；`四川官方流感分级` 计数仍为 1；查询模板不受影响（或明确受影响） |
| B1 | 断言句子含基线年数/年份；有效年 <阈值时不出现"高于/低于"；`history_data` 含 conflict/None 时不出错；查询页南方片卡行为一致；不含"风险/百分位"字样 |
| B2 | 1280/900 下同行两卡高度相等；`.src` 为卡内最后一个可见块（或明确"沉底"）；`probe_gaps.py` 新口径（如"src 底边到卡底距离恒定"）替代"底部空白恒 19px"；Q10 五条字面通过；`:has(.kv)` 仍命中南方片卡 |
| B3 | 文案含 `较上周 {arrow}` 字面且无其他 `较上周 {other}`；pp 指标名明确；上周缺失/异常时不出 pp；pp 与箭头方向不一致时有说明或不同时出现 |
| C1 | 渲染字号判据（font-size × 渲染宽/viewBox 宽 ≥10px）在 360/1280 成立；锚点胶囊与「第W周」/端点/曲线无重叠（320–1280）；`不是预测` 等三句仍在卡内；G 测试（viewBox）通过或已记录基线更新；线宽参数与现状对齐 |
| C2 | 方案 i：`svg_multi_trend` 断点语义与 `_adjacent_week` 一致（夹具含缺周/跨年）；图例文字 ≥12px 且 AA；不靠颜色单一区分；`trend_block` 解冻与 Reg 基线更新已记录；hex 计数基线重拍并记录。方案 ii：同样需图例/底线实现通道与基线记录 |
| C3 | 比例条刻度说明文字存在（0–100% 或归一说明）；`—` 方向处理；`national_rank` 模板仍含 `%`（Q13）；`ranking_block` 解冻与 Reg 基线更新记录 |
| D1 | 12 个模板卡的频率标映射逐卡断言（无串标，如重庆卡不得出现 WEEKLY·SOUTH）；频率标 12px、AA；360 与 1280 不与标题重叠；`<720` 行为符合决定；序号 `counter` 移除后无残留 |
| D2 | 脚本段数 ==3；无新模板/新 JSON；无 `innerHTML`；上下文条含地区名 + 层级文案 + 返回成都；点击返回成都后 `#query-view` 清空、`#default-view` 恢复；焦点落在结果卡标题（不是上下文条）；Q2/Q3/Q4/Q10/Q11 全过；check_view_toggle 9/9 |
| D3 | 静态降级文案含"说明内联脚本未完成初始化"；`个单位`、`未找到匹配的省市`、`请从列表中选择` 字面在；三按钮 44px；主按钮 AA；`check_view_toggle` 通过 |
| 通用 | V1 构建退出 0；V3 失败集合仍为 Q6 三项基线（或明确记录新基线）；V5 全断点 over=[]；V6 非 SVG 0 处 <12px、AA=0；V7 fill 版通过；V8 首屏卡数；V10 oracle 复核 |

---

## 6. 依赖边界与串并行

- **只碰 `src/build_site.py`**；`search_catalog.py` / `data/*` 不应改（改了会撞 Q6 pins 与 Q2/Q3 精确 recipe 断言）。D2 明确走 JS DOM，不新增 recipe 槽位。
- **解冻依赖**：C3 → `ranking_block`；C2（两方案）→ `trend_block`；C1 改 viewBox → 归档 `G.test_01` 期望值。三项各自触发 `check_history_compat.py` Reg 源码/输出相等失败（`base(TMP)` 快照），必须同批更新基线快照并在 validation 留档。
- **基线快照依赖**：C2 改 SVG → `check_lit.py` hex 计数对照 `before-product.html` 失效，需重拍快照（A4 的做法是实施前整页拷贝）。
- **验收基线依赖**：B2 改 `align-items:stretch` → `probe_gaps.py` 的"底部空白恒 19px"基线失效，需换判据。
- **串行建议**：A1（PAGE_TPL/页眉结构）→ D1/A3（卡片角标，依赖页眉/卡片最终布局）→ B2/C1/C2/C3（内容区）→ D2/D3（JS/搜索区）→ 统一跑 V1–V10。A4（眉标）与 A1 无耦合可并行；D3 独立可先做。
- **对搜索套件影响**：D1/A3 若只改 CSS + 现有渲染函数，不触 Q1–Q13；B3 改 `flu_body_html` 文案需过 Q10；B2 改 `flu_body_html` 结构需过 Q10；D2 改 `SEARCH_JS` 需过 Q4/Q11/`check_view_toggle`；C2/C3 改模板需过 Q13（`national_rank` 仍含 `%`）。

---

## 7. 建议的范围切分（两批）

**第一批（低风险、不解冻、不改 JS 契约）**：A1 页眉收拢、D1 口径频率标（含与 A3 的角落分工）、D3 按钮主次 + 就绪文案瘦身、A4 分区眉标（若 Q 明确"无二线卡"后只做口径眉标）、B2 双列等高 + src 沉底 + tiles（保字面）、C1 历史图加宽与锚点胶囊（推荐保留 viewBox，只改 CSS）、B1 相对历史同期一句话（定义敲定后）。
- 理由：全部落在 `CSS_THEME`、`PAGE_TPL` 模板段、未冻结的 `history_svg/flu_body_html/_sc_body`；不触发 Reg 解冻；一次构建即可整体验收；直接兑现"首屏层级 + 双主角等权 + 图表叙事"的主体观感提升。

**第二批（需解冻/改交互契约，单独一轮评审与基线更新）**：C2 三病原趋势（i 或 ii，含 `trend_block` 解冻与 hex 基线重拍）、C3 排行比例条 + 方向徽章（`ranking_block` 解冻）、B3 较上周徽章（`flu_block` 加字段 + Q10 字面约束）、D2 查询结果上下文条（`SEARCH_JS` 改动 + check_view_toggle 回归）、A3 每卡状态点（需先落 §GAP-A45-06 映射表；若映射表能在第一批前敲定，可提前进第一批）。A2 建议删除；若用户坚持"新增折叠参考区"，单独列为第三批。

---

## 8. 结论

- **不是 PASS**：存在 8 项已核实的阻断（GAP-A45-01~08），其中 A2 前提失实、C2/C3 未声明解冻、C1 与归档测试冲突、B3 与 Q10 字面冲突属于必须先在 design.md 里解决的硬矛盾。
- 待用户拍板的 10 个分叉见 §3（均带推荐项），拍板后即可起草 design.md / implement.md；本结论仅为前置缺口分析，不构成计划审核、架构审核或用户批准。

---

## 附：本次分析的证据边界

- 所有阻断项均来自直接读取的源文件与归档测试代码（`src/build_site.py`、`src/compute_index.py`、`src/search_catalog.py`、`check_search_query.py`、`check_history_compat.py`、`check_lit.py`、`check_view_toggle.py`、`site/index.html`、`data/flu_south.csv`），行号可复核。
- 子代理会话为只读工具集，未实际运行构建与探针；渲染字号缩放、`details` 折叠后的栅格表现等需实施期实测确认。
- 报告文件由主会话代存（子代理无写工具）。
