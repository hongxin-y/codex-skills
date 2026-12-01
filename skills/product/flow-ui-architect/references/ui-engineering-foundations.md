# UI Engineering Foundations

## 1. 用五层定位问题

遇到“看起来不对”时按顺序区分：

1. **Layout**：正常流、包含块、格式化上下文、Flex/Grid intrinsic sizing。
2. **Paint**：背景、边框、阴影、伪元素、变换后的视觉足迹。
3. **Stacking / compositing**：stacking context、layer、合成和裁切。
4. **Hit testing**：pointer-events、透明层、伪元素、pointer capture 实际接收事件的位置。
5. **Accessibility tree**：名称、角色、状态、焦点顺序可能与视觉树不同。

提高 `z-index` 只可能解决很小一部分 stacking 问题，不能修复布局、裁切、事件目标或焦点。

## 2. Spacing ownership

- sibling 之间的距离由父级 Stack/Grid/Toolbar/Section 统一拥有。
- 组件只拥有内部 padding 和内部节奏。
- Field 拥有 label → control → help/error 的垂直节奏。
- Group/Segmented/InputGroup 拥有成员拼接、共享边框和圆角。
- 不让相邻组件分别写外部 `margin-left/right` 猜测关系；变体会因此产生双间距和组合爆炸。

每个布局区域记录 `spacing_owner` 和 `sibling_spacing_source`。

## 3. Intrinsic sizing 与收缩

- Flex 子项默认自动最小尺寸可能来自内容；长 URL、nowrap、表格、代码和大图片会撑宽。
- 需要可收缩的主内容通常要验证 `min-inline-size: 0`；纵向 flex 滚动子区通常要验证 `min-block-size: 0`。
- Grid 的 `1fr` 也可能保留自动最小尺寸；需要可收缩时验证 `minmax(0, 1fr)`。
- 不要机械地给所有元素清零最小尺寸；金额、日期、图标按钮、关键标签和可读控件应保留内容契约中的最小尺寸。
- `transform` 不参与正常布局让位；动画或缩放后的视觉位移需要额外检查邻居重叠。

## 4. 视觉足迹与基线

```text
visual footprint ≈ border box + shadow/glow + outline + pseudo-elements + transform displacement
```

布局中的 16px gap 不保证视觉上有 16px 呼吸空间。检查阴影扩散、粗边框、背景相似度、圆角拼接和变换后的邻居。

文字、CJK、emoji、SVG viewBox 和 icon stroke 的 ascent/descent 不同；Button 的 icon+label 应作为一个对齐组处理。数字表格在需要比较时考虑 tabular numerals。使用截图和真实字体验证，不用 `align-items:center` 作为所有基线问题的通用答案。

## 5. Overflow policy

每个容器回答“内容增长后发生什么”，并选择一种策略：`visible-content`、`wrap`、`truncate-one-line`、`clamp-summary`、`scroll-inline`、`scroll-block`、`scroll-both` 或 `clip-decorative`。关键内容不应无说明地截断；装饰可以裁切，交互和焦点不能被裁掉。

## 6. Underfill, collapse 与消除幽灵空白

只管溢出不管欠填（underfill）会让界面出现大片无意义的死白或盒内空肚。每个容器还必须回答“内容很短、条目很少或可选字段为空时发生什么”：

- **禁止盲目等高拉伸（`stretch` 空肚）**：左右并列的主表与详情检查器、正文与目录栏高度天然不等时，短侧容器使用 `align-self: start` 自然包裹内容（或独立滚动视口），不要让 3 行内容的边框卡片被 `align-items: stretch` 或写死的 `min-height` 拉出半屏空白。
- **空节点彻底移出 Flex/Grid `gap` 计算**：父容器拥有 `gap` 时，若内部可选副标题、筛选摘要条、错误提示或徽章为空却仍渲染一个空的包装 `<div>`，父级会多算一次 `gap` 产生“幽灵双倍间距”。无跨行对齐要求的空可选块必须不渲染或 `display: none`。
- **稀疏网格自适应收敛**：当卡片或指标项少于预设列数时（如 4 列网格只有 2 项），合并列轨或改用紧凑内联条带，不留右侧大片空白死区。
- **操作紧邻内容末尾**：短表单或短确认流的主操作紧随最后一项输入，不用 `min-height: 100vh` + `justify-content: space-between` 把提交按钮推到远离视线的屏幕底边。

