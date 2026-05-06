# 🏷️ GTA Label 使用规范

> 适用于 `@greentourasia/assets` 中的标签/表单说明文字样式（`.gta-label` 系列）。
> 通过修饰类实现弱化、错误、禁用与“必填星号”等状态。

---

## 1. 引入样式

在应用入口全局引入：

```ts
import '@greentourasia/assets/style.css';
```

---

## 2. 基本用法

```html
<label class="gta-label" for="email">
  邮箱
</label>
```

- `.gta-label`：内联布局，居中对齐，适合与图标/提示文本组合。
- 字号使用 `--fz-sm`，与整体表单控件尺寸保持一致。

---

## 3. 修饰类（状态）

```html
<label class="gta-label gta-label--muted">附注信息</label>
<label class="gta-label gta-label--error">格式错误</label>
<label class="gta-label gta-label--disabled">已禁用</label>
```

- **muted**：弱化文本（说明、占位提示）。
- **error**：错误状态（与表单验证结果联动）。
- **disabled**：禁用态，降低对比度与不透明度。

---

## 4. 必填标记（推荐写法）

`gta-label--required` 用于**星号自身**（而非整个标签），避免整句都变成错误色：

```html
<label class="gta-label" for="phone">
  手机号 <span class="gta-label--required" aria-hidden="true">*</span>
</label>
```

- 语义上仍以 `required` 属性为准：

```html
<input id="phone" name="phone" required />
```

> 辅助技术会读出“必填”，因此星号可加 `aria-hidden="true"`。

---

## 5. 与图标/说明文本组合

```html
<label class="gta-label" for="password">
  <i class="gta-icon gta-icon-lock" aria-hidden="true"></i>
  密码
  <span class="gta-label--required" aria-hidden="true">*</span>
</label>

<p class="gta-label gta-label--muted" id="pw-help">
  至少 8 位，包含大小写与数字
</p>
<input id="password" aria-describedby="pw-help" />
```

---

## 6. 可访问性建议

- 将 `<label for="id">` 与对应控件的 `id` 关联，或使用 `<label><input /></label>` 包裹。
- 错误信息使用 `aria-describedby` 与输入控件关联：

```html
<input id="email" aria-describedby="email-err"/>
<span id="email-err" class="gta-label gta-label--error">邮箱格式不正确</span>
```

---

## 7. 主题与定制（CSS 变量）

可在主题层面覆盖颜色与字号：

```css
:root {
  --fz-sm: 14px;
  --fw-medium: 500;
  --color-fg: #1f2329;
  --color-fg-muted: #6b7280;
  --color-danger: #ef4444;
}
```

按需在局部覆盖：

```html
<label
  class="gta-label"
  style="--fz-sm:12px; --color-fg:#34495e">
  自定义样式标签
</label>
```

---

## 8. React / Vue 示例

**React**

```tsx
import '@greentourasia/assets/style.css';

export function FieldLabel() {
  return (
    <label className="gta-label" htmlFor="email">
      邮箱 <span className="gta-label--required" aria-hidden="true">*</span>
    </label>
  );
}
```

**Vue**

```vue
<template>
  <label class="gta-label" for="email">
    邮箱 <span class="gta-label--required" aria-hidden="true">*</span>
  </label>
</template>

<script setup lang="ts">
import '@greentourasia/assets/style.css'
</script>
```

---

## 9. 常见问题

- **星号要不要读出来？** 一般不需要，给星号加 `aria-hidden="true"`，让 `required` 属性负责可访问性。
- **整段都红色？** 请把 `gta-label--required` 仅加在星号 `<span>` 上。
- **跟按钮对齐？** `.gta-label` 使用 `inline-flex`，与 `.gta-btn`、输入框行内元素对齐友好。

---

**© Greentourasia Frontend Engineering Team**
_统一的表单标签风格与可访问性建议。_
