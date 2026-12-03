# xhs-rewriter

小红书商品笔记仿写工作区：围绕**本轮明确指定的产品**，对标默认严格高还原并生成「标题×2 + 正文×2」六列 CSV；跨品类时仍默认严格保留结构、只迁移目标产品信息，用户明确要求时才切换轻创。不维护跨任务的「当前产品」状态。

## 常用入口

```text
新产品：<产品信息>
这次用X：<产品名或别名>
按X仿写：<直接粘贴一条或多条对标笔记>
我改好了，检查这批（附 CSV）
```

可选操作：产品卡 HTML 生成、飞书多维表格回填（目标链接记录在产品卡 `feishu_url`）。详细路由和约束见 [SKILL.md](SKILL.md)，具体规则按需读取 `references/` 下对应文件。

## 输出

```text
对标标题,标题1,标题2,对标正文,正文1,正文2
```

每行对应一条输入笔记；标题1/标题2由脚本检查上限，CSV由 `scripts/validate_csv.py` 生成和校验。产品卡（含飞书表链接）在 `products/`，批次与终检信息在 `output/`。

## 主要参考

- `references/note-pipeline.md`：仿写、构建、校验和交付
- `references/product-schema.md`：产品卡建档、切换、更新和查询
- `references/phase2-check.md`：人工改稿后的终检
- `references/product-card-html.md`：产品卡 HTML 生成
- `scripts/upload_feishu.py`：明确要求上传时的统一入口
