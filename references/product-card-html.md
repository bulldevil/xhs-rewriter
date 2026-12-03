# 产品卡 HTML 生成方法（product-card-html）

把 `products/<slug>.md` 渲染成一张「产品卡 HTML」，版式与配色以
《产品卡_桃花晕染9款发夹.html》为母版。

- **机器实现**：`scripts/build_product_html.py`（`--all` 全量 / `<slug>` 单张 / `--list` 列出 / `--index` 只同步索引页）
- **本文件**：人读的字段映射 + 主题规则，两者必须保持一致。
- **产物位置**：html 与 md 放在一起（`products/` 目录），每张卡 `<slug>.md` 旁就是 `<slug>.html`。

## 一、何时用

用户要「产品卡 HTML / 产品卡网页 / 把产品卡做成图 / 产品卡预览」时，直接跑脚本：

```bash
python scripts/build_product_html.py --all       # 全量（含 index.html）
python scripts/build_product_html.py <slug>      # 单张
python scripts/build_product_html.py --index     # 只同步 index.html
```

产出到 `products/<slug>.html`（与 md 同目录并排）+ `products/index.html`（索引页）。

## 二、字段映射（MD → HTML 区块）

| HTML 区块 | 数据来源 | 规则 |
|---|---|---|
| `<title>` | `name` | `产品卡 · {name}` |
| `.tagline` 角标 | `category` | `新品 · {category 第一段}` |
| `.head h1` 主标题 | `name` | 原文 |
| `.head .sub` 副行 | `一句话定位` | 取第一个 `，。：；` 前的内容；无则用 `selling_points` 前 4 条 × 连接 |
| `.status` 状态 pill | `created` / `updated` / `price` / `category` | `状态：新建/更新`（created==updated 为新建）、`price`、`category` |
| **产品核心价值** | `selling_points` | 每条一个 tag；含价格/容量/功能等词的标绿（`.tag.g`） |
| **人群关键词**（第一行） | `audience` | 按 `、，` 切分，去掉「喜欢」前缀与「的人/人群」后缀 |
| **人群关键词**（第二行·绿） | `目标人群 → 审美关键词` | 按 `/、，` 切分 |
| **场景关键词**（第一行） | `使用场景` 的「季节/日常」 | 按 `、，` 切分 |
| **场景关键词**（第二行·绿） | `使用场景` 其余类目（穿搭/发型/特殊/风格/功能） | 同上 |
| **情绪价值关键词** | `核心卖点详述 → ④ 情绪价值关键词` | 每 3 条拼一行（` · ` 连接）渲染为 `<li>` |
| **价格价值** `.num` | `price` | 拆 `¥`/数值/「起」「包邮」后缀；`9r`/`10r+` 原样保留 |
| **价格价值** 说明行 | `⑤ 价格价值表达` | 前 3 条用 ` · ` 连接 |
| **系列定位** `.kv` | `selling_points` + `seo_keywords` | 组合 = ` × ` 连接；关键词 = `｜` 连接 |
| **系列定位** `.kv` 飞书表行 | `feishu_url` | 非空时渲染「飞书表 → 打开表格」链接；空则整行不渲染 |
| `.foot .tags` | `tags` | 空格连接（即固定 Tag 块） |
| `index.html` 每卡入口 | 各卡 `feishu_url` | 非空时附「飞书表格」链接 |
| `.foot .link` | 固定结尾落格 | 统一 `— 👇👇👇 点击商品 👇👇👇 —` |
| `.note` | 生成器 | `由 xhs-rewriter 产品库自动生成 · 产品卡 {slug} · 主题 {theme}` |

## 三、主题（theme）与自动配色

主题决定整套配色（只换 CSS 变量值，版式/字号/间距完全一致）。

**配色来源优先级**（`resolve_theme`）：

1. **`theme` 字段（手动覆盖）**：写预设名（如 `theme: brown`）或直接写色值 `theme: "#8e44ad"`（自动派生整套配色）。
2. **颜色描述自动推断**：卡片里出现最早的颜色词 → 对应主题；没有具体颜色再按氛围词兜底。
3. **默认 `pink`**。

**颜色词表**（脚本内 `COLOR_WORDS` / `TONE_WORDS`，命中即选最早出现者）：

| 主题 key | 触发词（节选） | 主色 |
|---|---|---|
| `pink` | 桃花 / 桃粉 / 粉雾 / 粉嫩 / 樱花 / 蜜桃 / 莓果 / 粉色 | 粉雾 #f6a8c0 |
| `brown` | 深棕 / 复古棕 / 琥珀 / 咖啡 / 焦糖 / 棕色 | 琥珀棕 #c9a06a |
| `cream` | 暖米 / 米白 / 米色 / 奶油 / 奶白 / 杏色 | 陶土 #e0a66b |
| `warm` | 暖橘 / 暖橙 / 落日 / 枫叶 / 橘色 / 橙色 | 暖橘 #f2b880 |
| `blue` | 天蓝 / 雾蓝 / 靛蓝 / 蓝色 | 雾蓝 #7fb2d9 |
| `purple` | 薰衣草 / 香芋 / 紫色 | 香芋紫 #b49ad1 |
| `red` | 酒红 / 车厘子 / 莓红 / 红色 | 莓红 #d9888a |
| `yellow` | 柠檬 / 鹅黄 / 黄色 | 鹅黄 #e0c05f |
| `green` | 抹茶 / 薄荷 / 青碧 / 绿色 | 抹茶绿 #8fbfa8 |
| 氛围兜底 | 温柔/治愈/温暖 → warm；清新/清透/清爽 → cream；复古 → brown | — |

**新增配色方案**：未知颜色不会自动生成主题，默认会回落到 `pink`。需要支持新颜色时，
在 `COLOR_WORDS` 加「颜色词 → 主题 key」，再在 `THEMES` 加一整套配色（或复用
`derive_theme("#色值")` 自动派生），然后重跑 `--all`。

## 四、纪律

1. **HTML 一律由脚本生成**，禁止手写整页 HTML（与 CSV 纪律一致）。
2. **事实只来自产品卡**：脚本只读 frontmatter + 正文既定区块，卡片没有的不编造。
3. 新增/修改产品卡后，重新跑 `<slug> --index` 或 `--all` 刷新对应 HTML 和索引页。
4. `theme` 是可选的手动覆盖字段：缺省时按卡片颜色描述自动配色；改了颜色描述记得刷新对应卡。
5. 遇到卡片描述里有新颜色（词表未覆盖）时，按上节「新增配色方案」补词表 + 配色；如果暂不需要新主题，可接受回落默认色。
