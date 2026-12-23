# A4.5 界面美化升级 · implement.md（r2）

> 任务：`.trellis/tasks/11-21-ui-beautify-r2` ｜ 日期：2026-12-21 ｜ 状态：r2 修订（回应 plan-critic round 1 的 5 项 BLOCKER）
> 依据：`design.md` r2 + gap 分析 `research/gap-analysis.md`。
> **生产代码只改 `src/build_site.py`**；验证脚本 `check_history_compat.py` 允许同步更新 G.test_01 期望值（见 §1.6）；不碰 `data/*.csv`、`search_catalog.py`、`compute_index.py`、冻结函数。

## 0. 前置
- 跑 `python -X utf8 src\build_site.py --local` 生成 `site/index.html` 基线，截图存 `.tmp_a4/shots/base-*.png`（对照组）。
- 记录 `check_search_query.py` 基线失败集（应=Q6 三项）。
- **验证入口统一**：使用 `.tmp_a4/reg/11-12-regional-monitor/validation/` 下已修复路径的 `check_search_query.py` 与 `check_history_compat.py`（非归档版，归档版有预期失败项）；分别跑 Reg/G 分组，不把旧 E 组预期失败混入本轮。

## 1. 实施步骤（按 design §6 顺序）

### 1.1 A1 页眉收拢
- `PAGE_TPL`：页眉 `<header>` 改 flex 结构；插入线性 SVG 图标（`currentColor`，不用 check_lit 10 个 tracked hex）；标题旁加 `<span class="hdr-anchor">南方片 {anchor}</span>`（anchor 从 `views["flu_south_view"]["anchor"]` 取，需在 `render()` 传入 PAGE_TPL 的新占位符或 f-string）。
- `{searchbox}` 整段移入 `<header>` 右侧；`#q-list` CSS 改 `position:absolute` 下拉。
- `q-ver` 从 searchbox 移到 `<footer>`（改 `_search_scaffold` 或 PAGE_TPL footer 段）。
- `CSS_THEME`：header 媒体查询 ≥900px flex；`#q-go` 主按钮样式。
- **验证**：`<div id="default-view">\n  <div class="banner">` 字面仍在；check_lit 通过；360/900/1280 无溢出。

### 1.2 A4 分区眉标
- `_card()` 增 `kicker: str = ""` 参数，输出 `<span class="kicker">{kicker}</span>` 于 `<h2>` 前；**仅默认页 6 卡传值**，12 个查询模板调用不传。
- 映射：sc=「MONTHLY · CHENGDU」、flu_south=「WEEKLY · SOUTH」、hist_south=「HISTORICAL · SOUTH」、rank=「WEEKLY · NATIONAL」、trend=「TREND · 3 PATHOGENS」、child=「WEEKLY · PEDIATRIC」。
- CSS `.kicker` 12px/`--ink-3`/大写字距。
- `.card::before` 序号 `counter` **保留不动**（装饰性、`<720` 已隐藏）；kicker 作为正文元素与序号并存。

### 1.3 D1 口径频率标 = 与 A4 kicker 合并（消除 design/implement 矛盾）
- **不再单独做 D1**：A4 的 `.kicker` 已含频率+地域（如「WEEKLY · SOUTH」），即 D1 的"口径频率标"。
- **查询模板不加 kicker**：`_slot_templates` 的 12 个 `_card()` 调用不传 `kicker` 参数，模板无新增标记。
- **验收**：默认页 6 卡各有 kicker；查询模板 12 卡无 kicker；`.card::before` 序号行为不变。
- **移除**：不再使用 `data-freq` 属性通道（会破坏 Q10 `  <div class="card">` 字面切块）。

### 1.4 B2 双列等高 + tiles
- `CSS_THEME`：`:1057` `align-items:start`→`stretch`。
- **卡内纵向布局**：`.card` 加 `display:flex;flex-direction:column`（在 `CSS_THEME` 覆盖，不改 PAGE_TPL 基础样式）；`.src` 加 `margin-top:auto` 沉底。
- **历史卡多 `.src`**：`history_block` 有多个 `.src.hist-note`（:623,645-651），仅**最后一个** `.src` 沉底——CSS 用 `.card > .src:last-of-type` 或给最后一个加 `.src-end` 类；中间 `.src.hist-note` 保持正常间距。
- `flu_body_html`：`.kv` 块改 3 格 tiles 布局（保留 `class="kv"`，内部 `<b>` 字面不动）；CSS `.kv` 改 grid 3 列。
- **验证**：Q10 五条字面过；`:has(.kv)` 仍命中；900/1280 两卡等高且末尾 `.src` 距卡底恒定；历史卡中间说明段间距正常。

### 1.5 B1 历史同期位置（修正取数 + 零基线边界）
- **取数**：`views["flu_south_view"]` 是 `build_flu_view()` 返回的 `{weeks, anchor, invalid_week_rows}`，**无 `history_data` 键**。须先调用 `history_data(views["flu_south_view"])` 得到 `{years:[{year, anchor_val,...}]}`，再传给 `flu_body_html`。
- `flu_body_html(flu, history=None)` 新增参数；`render()`/`_build_cards` 中对南方片卡：`flu_body_html(views["flu_south"], history_data(views["flu_south_view"]))`。
- **计算条件**（全部满足才输出百分比）：
  1. 当前锚周 `flu["state"]=="ok"` 且 `anchor_val` 有效（非 None）；
  2. 历史有效年数 ≥2（`anchor_val` 非 None 且非 conflict）；
  3. 历史均值 >0（零基线不计算百分比，显示「往年同周基线为零，不可比」）。
- **边界**：历史含 conflict/None 跳过该年；当前锚周异常（`anchor_bad`）不输出比较句；合法零值不判为缺失。
- 句子：「较近 N 年（YYYY–YYYY）同周均值低/高约 X%」。
- 查询模板 `zone_flu_south` 同步传（`cards["flu_south"]` 已含 B1 句，因 `_build_cards` 统一生成）。
- **验证**：正常三年/仅两年/少于两年/历史 conflict/两年零基线/当前零值/当前锚周异常——均不崩溃、不伪造比较。

### 1.6 C1 历史图加宽（viewBox + 测试同步）
- `history_svg`：`W=280`→`520`（H 按宽高比调整，建议 192→220 保持比例或微调）；线宽历史年 1.6→2.0；加锚点胶囊（竖虚线+`{y}W{w} · {val}`）。
- **测试同步**：先跑 `.tmp_a4/reg/.../check_history_compat.py` G 分组确认当前失败/通过基线；改 `history_svg` 后同步改 `.tmp_a4/reg/.../check_history_compat.py` 的 `G.test_01_axis_domain_fixed` 期望值 `viewBox="0 0 280 192"`→新值；再跑 G 分组确认通过。
- **修改白名单**：`src/build_site.py` + `.tmp_a4/reg/11-12-regional-monitor/validation/check_history_compat.py`（仅 G.test_01 期望值）；归档版 `check_history_compat.py` 不动（有预期失败项）。
- 说明文字折叠：`<details>` 包非必需句，必需句（不是预测/相对强度/非风险等级/感染概率/百分位）保持可见。
- **验证**：渲染字号判据（新增 probe 或手动算：font-size × 渲染宽/viewBox 宽 ≥10px，360/1280）；G 测试更新后过；Q10「不是预测」等字面在。

### 1.7 D3 搜索按钮
- `#q-go` 主按钮（同 1.1 CSS）；「清空」「回成都」次按钮样式（描边/ghost）。
- `q-status` 就绪文案精简（JS `init()` 末尾 :1715）；降级文案「说明内联脚本未完成初始化」不动（Q11 断言）。

## 2. 验证（每步后跑）
- 构建：`python -X utf8 src\build_site.py --local` 退出 0。
- 套件：`.tmp_a4/reg/11-12-regional-monitor/validation/check_search_query.py`（基线 Q6 三项不变）、同目录 `check_history_compat.py`（Reg 基线不变 + G.test_01 已更新）、`check_lit.py`、`check_view_toggle.py`。
- 探针：`probe_style.py`（360/1280 AA+字号）、`probe_narrow.py`（320/360/414 无溢出）、新增渲染字号判据。
- 截图：`.tmp_a4/shots/` 前后对比。

## 3. 红线复查（交付前逐条）
- [ ] D14 无综合分；D15 无伪造分病原数值；D17 箭头仅较上周、指数标相对强度
- [ ] 纯内联零外部依赖；file:// 可开；无 fetch/外部 JS/CSS
- [ ] Q10 字面（`  <div class="card">`、`.big`、`ILI% <b>` 空格）全保
- [ ] 冻结函数零改动；CSS_THEME 无 4 禁串；无 innerHTML
- [ ] AA 对比度 0 违规；非 SVG 文本 0 处 <12px
- [ ] 默认页仍 6 卡（A2 删除）；查询模板无 kicker
- [ ] 生产代码仅 `src/build_site.py`；验证脚本仅 `check_history_compat.py` G.test_01
