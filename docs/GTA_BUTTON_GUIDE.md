# 🧮 GTA Button 使用规范

> 适用于 `@greentourasia/assets` 内置按钮样式（`.gta-btn` 系列）。
> 通过**类名 + 数据属性 + CSS 变量**组合实现变体与尺寸，避免重复样式逻辑。

---

## 1. 引入样式

在应用入口全局引入：

```ts
import '@greentourasia/assets/style.css';
```

> 注意：`style.css` 会包含 `.gta-btn`、色板变量与 Icon 基础样式。

---

## 2. 基本用法

```html
<button class="gta-btn gta-btn--primary">确定</button>
<button class="gta-btn gta-btn--secondary">次要</button>
<button class="gta-btn gta-btn--text">文本按钮</button>
<button class="gta-btn gta-btn--danger">删除</button>
```

- 所有交互（hover/active/focus/disabled）由统一逻辑处理，**变体仅设置变量**：`--btn-bg` / `--btn-fg` / `--btn-border` 等。

---

## 3. 尺寸

```html
<button class="gta-btn gta-btn--sm">小号</button>
<button class="gta-btn">中号（默认）</button>
<button class="gta-btn gta-btn--lg">大号</button>

<!-- 块级宽度 -->
<button class="gta-btn gta-btn--primary gta-btn--block">提交</button>

<!-- 胶囊圆角 / 正方形 -->
<button class="gta-btn gta-btn--primary gta-btn--pill">开始</button>
<button class="gta-btn gta-btn--primary gta-btn--square" aria-label="更多">…</button>
```

> 对应高度变量：`--control-h-sm / --control-h-md / --control-h-lg`。

---

## 4. 图标按钮

与 Icon 系统搭配：

```html
<button class="gta-btn gta-btn--icon">
  <i class="gta-icon gta-icon-edit" data-size="custom" style="--gta-icon-size:20px"></i>
  <span>编辑</span>
</button>
```

> `gta-btn--icon` 预设了左图标右文案的内边距、边框与背景。
> 仅改变 `--gta-icon-size` 即可微调图标尺寸。

---

## 5. 变体一览

```html
<button class="gta-btn gta-btn--primary">Primary</button>
<button class="gta-btn gta-btn--secondary">Secondary</button>
<button class="gta-btn gta-btn--text">Text</button>
<button class="gta-btn gta-btn--danger">Danger</button>
<button class="gta-btn gta-btn--tag">标签</button>
<button class="gta-btn gta-btn--tag is-active">标签·选中</button>
<!-- 或使用无障碍写法 -->
<button class="gta-btn gta-btn--tag" aria-pressed="true">标签·选中</button>
```

- **Primary**：主行动色，随品牌色变化。
- **Secondary**：灰底次级按钮。
- **Text**：透明背景，悬浮态有浅灰底。
- **Danger**：危险动作（删除、关闭等）。
- **Tag**：用于筛选/标签选择，支持 `is-active` 或 `aria-pressed="true"` 表示选中。

---

## 6. 状态

```html
<!-- 禁用（语义写法优先） -->
<button class="gta-btn gta-btn--primary" disabled>禁用</button>
<button class="gta-btn gta-btn--primary" aria-disabled="true">禁用</button>

<!-- 焦点态演示（键盘 Tab 触发） -->
<a href="#" class="gta-btn gta-btn--secondary">可聚焦元素</a>
```

- 焦点态有可访问性可见轮廓（`focus-visible`）。
- 禁用态屏蔽指针事件，降低不透明度。

---

## 7. 自定义主题（CSS 变量）

可在主题/页面根节点按需覆盖下列变量：

```css
:root {
  /* 尺寸 */
  --control-h-sm: 30px;
  --control-h-md: 36px;
  --control-h-lg: 44px;
  --control-px: 14px;

  /* 字体 */
  --fz-sm: 14px;
  --fz-lg: 16px;

  /* 圆角 */
  --radius-sm: 8px;

  /* 语义色（示例） */
  --color-brand: #1677ff;
  --color-brand-contrast: #fff;
  --color-danger: #ef4444;
  --color-surface: #fff;
  --color-surface-2: #f5f5f5;
  --color-border: #e5e7eb;
  --color-fg: #1f2329;
  --color-fg-muted: #6b7280;
}
```

单个页面/按钮级覆盖（只改变量，不改类名）：

```html
<button
  class="gta-btn"
  style="--btn-bg:#222;--btn-fg:#fff;--btn-border-w:1px;--btn-border:#444"
>
  自定义按钮
</button>
```

---

## 8. 无障碍与语义建议

- 使用 `<button>` 而非 `<div>`，自动获得键盘与 ARIA 行为。
- 仅图标按钮应提供 `aria-label`：

```html
<button class="gta-btn gta-btn--primary gta-btn--square" aria-label="关闭">
  <i class="gta-icon gta-icon-delete" aria-hidden="true"></i>
</button>
```

---

## 9. React / Vue 示例

**React**

```tsx
import '@greentourasia/assets/style.css';

export function Actions() {
  return (
    <div style={{display:'flex', gap:12}}>
      <button className="gta-btn gta-btn--primary">保存</button>
      <button className="gta-btn gta-btn--text">取消</button>
      <button className="gta-btn gta-btn--danger">删除</button>
    </div>
  );
}
```

**Vue**

```vue
<template>
  <div style="display:flex; gap:12px">
    <button class="gta-btn gta-btn--primary">保存</button>
    <button class="gta-btn gta-btn--text">取消</button>
    <button class="gta-btn gta-btn--danger">删除</button>
  </div>
</template>

<script setup lang="ts">
import '@greentourasia/assets/style.css'
</script>
```

---

## 10. 常见问题

- **想只改 hover 颜色？** 覆盖 `--btn-bg-hover`/`--btn-fg-hover` 即可。
- **按钮要 100% 宽？** 加 `gta-btn--block`。
- **带图标按钮？** 使用 `gta-btn--icon` 并配合 `.gta-icon`。
- **标签选中态语义写法？** `aria-pressed="true"`。

---

**© Greentourasia Frontend Engineering Team**
_统一的按钮风格与行为规范，适配所有前端项目。_
