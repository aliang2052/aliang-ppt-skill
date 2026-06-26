# 模板契约 — 新模板照此制作，面板与自检自动兼容

> 本文件是 aliang-ppt-skill 模板体系的技术规范。
> 现有 8 套模板全部遵守本契约；**新增第 9、10…套时照此制作即可即插即用**：
> 调色面板、密度控制、渲染自检都不需要任何改动。

---

## 1. 文件骨架（固定结构）

每套模板 = `templates/` 下一个自包含 HTML，结构固定：

```html
<!--
═══ aliang-ppt 模板 NN · 名称 ═══
气质: 一句话说清像什么
适用: 什么内容该选它
锁死配色(禁改): 全部 hex 列出
字体: 中文字体 + 拉丁字体
八件套: 8 个版式的 class 名逐一列出
契约: --accent / --paper / --ink / --d 等
使用: 复制整份文件 → 替换示意内容 → deck-stage.js 拷到同目录 → 注入面板
(可选)⚠ 本模板特有的坑
-->
<!DOCTYPE html>
<html lang="zh">
<head>
  <!-- Google Fonts 链接 -->
  <style>/* 全部样式内联，锁死 */</style>
</head>
<body>
<deck-stage width="1920" height="1080">
  <section class="XX cover"   data-label="封面">…</section>
  <section class="XX toc"     data-label="目录">…</section>
  <section class="XX section" data-label="章节">…</section>
  <section class="XX content" data-label="内容">…</section>
  <section class="XX data"    data-label="数据">…</section>
  <section class="XX quote"   data-label="引用">…</section>
  <section class="XX chart"   data-label="图表">…</section>
  <section class="XX closing" data-label="尾页">…</section>
</deck-stage>
<script src="deck-stage.js"></script>
</body>
</html>
```

- `XX` 是该模板的唯一前缀类（如 `kn` / `dt` / `st-a`），所有样式以它为命名空间
- 幻灯片必须是 `deck-stage` 的**直接子 `<section>`**，不要在 section 上写 position/inset/宽高（deck-stage 自己管）
- 1920×1080 设计尺寸，deck-stage 自动缩放适配任何视口

## 2. CSS 变量契约（核心，违反 = 面板失效）

每张幻灯片根元素（即每个 `<section class="XX …">`）必须定义，组件一律 `var()` 引用、不写死颜色：

| 变量 | 含义 | 必须 |
|------|------|------|
| `--accent` | 主色 / 强调色 | ✅ |
| `--paper` | 背景色 | ✅ |
| `--ink` | 主文字 | ✅ |
| `--muted` | 次级文字 | ✅ |
| `--faint` | 弱化文字 / 失效态 | 建议 |
| `--hair` | 分隔线 | 建议 |
| `--surface` | 卡片底 / 浅色块 | 建议 |

附加规则：
- 模板可以有**额外的风格签名变量**（如手账的 `--mint/--sky/--yellow`、暗色科技的 `--accent2`），
  它们不随面板联动是**预期行为**，在头部注释里注明即可
- 强调色块上的反白元素（CTA 按钮等）背景必须用 `var(--accent)`，保证任意背景下可见
- 深底模板（05 暗色科技这类）`--paper` 就是那个深色——面板按明暗自动适配文字

## 3. 密度规则

页面留白用 `--d` 倍率（面板写 1.15 / 1 / 0.8）：

```css
.XX .frame{ padding:calc(96px*var(--d,1)) calc(120px*var(--d,1)); }
```

- 所有 `.frame` 的 padding 必须是这个 calc 形式（缺省回退 1）
- 章节级大间距可选用同样写法参与缩放；组件内小间距不需要

## 4. 八件套版式（每套必须齐）

| 版式 | data-label | 内容职责 | 密度上限（超限拆页） |
|------|-----------|---------|---------------------|
| cover | 封面 | 主标题≤16字 + 副题一句 + 作者/日期 | — |
| toc | 目录 | 3-6 条，编号+章名(≤10字) | 6 条 |
| section | 章节 | 大编号 + 章名，编号与目录严格一致 | — |
| content | 内容 | 标题 + 3 要点（每点标题≤6字 + 描述≤40字）| 3-4 点 |
| data | 数据 | 巨数 1 个 或 指标 2-4 个（注释≤15字/个）| 4 个 |
| quote | 引用 | 引文≤50字 + 出处一行 | — |
| chart | 图表 | 对比条形组 ≤3 组，纯 CSS 画 | 3 组 |
| closing | 尾页 | 金句/行动号召 + 联系方式，禁止只写"谢谢" | — |

- 同类页可在生成时复制多份（如 3 个章节 = 复制 section 三次换内容）
- 生成时不是 8 页全用——按大纲取用，缺的版式类型用最接近的改

## 5. 示意内容规范

- 模板自带的示意内容（咖啡课）是 **few-shot 教材**：演示每个版式里文案的长度、密度、语气
- 生成真实 deck 时**必须全部替换**，一个字都不许残留
- 图片位用 `.ph` 占位样式（含"图片占位"字样），不放真图

## 6. 硬性禁忌（全部踩过坑）

1. **section 上禁写 `position`** —— 会脱离 deck-stage 的定位管理（旧版翻页空白 bug 的根因）
2. **大字多行层叠 `line-height` ≥ 0.98** —— 低于 0.9 实色行和描边行会糊成一团
3. **背景装饰层选择器要足够具体**（如 `.XX .frame>.grid`），防止被通用规则改掉 `position:absolute` 后挤占布局
4. **大号中文句号慎用** —— 部分字体栈渲染异常，标题结尾优先不加标点或显式指定中文字体
5. **不写死颜色** —— 任何颜色都走变量；发现"调主色某元素不变"就是这里违规

## 7. 新模板验收清单

- [ ] 头部配方注释完整（气质/适用/锁死配色/字体/八件套类名/契约/使用）
- [ ] 八件套 8 个 `<section>` 齐全，data-label 正确
- [ ] 契约变量齐全，无写死颜色（搜 `#` 检查 hex 是否都在 `--` 定义行里）
- [ ] `.frame` padding 全部 calc(--d) 形式
- [ ] Puppeteer 自检通过：8 页无溢出、无空页（脚本见 SKILL.md 阶段 4）
- [ ] 注入 tweaks-panel 后：改主色全页联动 / 改深色背景文字自动翻白 / 改密度留白缩放
