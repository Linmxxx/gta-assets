# 🎭 GTA Hover Mask 使用规范

> 适用于在悬浮/聚焦时添加柔和覆盖层（hover/focus 高亮）的通用工具类。
> 通过 CSS 变量可定制颜色、透明度、圆角与过渡时长。

---

## 1. 引入样式

在应用入口全局引入：

```ts
import '@greentourasia/assets/style.css';
```

---

## 2. 基本用法

为需要悬浮高亮的容器添加类名 `.gta-hover-mask`：

```html
<div class="gta-hover-mask">
  <img src="..." alt="cover" />
</div>
```

- 默认在 `:hover` 与 `:focus-visible`（或 `:focus-within`）状态显示半透明遮罩。
- 遮罩不会拦截鼠标事件（`pointer-events: none`）。

---

## 3. 可定制变量

在元素或父级内联/样式表中覆盖以下 CSS 变量：

```css
.gta-hover-mask {
  --u-mask-bg: rgba(0, 0, 0, .04);  /* 遮罩背景（支持渐变） */
  --u-mask-opacity: 1;              /* 显示时透明度 0~1 */
  --u-mask-radius: inherit;         /* 遮罩圆角 */
  --u-mask-timing: .15s ease;       /* 过渡时间与缓动 */
}
```

示例：

```html
<!-- 更深的半透明黑遮罩 + 更慢的缓动 -->
<div
  class="gta-hover-mask"
  style="--u-mask-bg: rgba(0,0,0,.12); --u-mask-timing: .25s ease">
  ...
</div>

<!-- 圆角卡片里继承圆角 -->
<div class="card gta-hover-mask" style="border-radius:12px">
  ...
</div>
```

---

## 4. 典型场景

### 4.1 图片/卡片悬浮高亮
```html
<a class="gta-hover-mask" href="#">
  <img src="..." alt="destination" />
</a>
```

### 4.2 列表项可点区域
```html
<li class="gta-hover-mask" role="button" tabindex="0">
  <div class="row">
    <span>行内容</span>
  </div>
</li>
```

### 4.3 与按钮/图标组合
```html
<button class="gta-btn gta-hover-mask gta-btn--secondary">
  <i class="gta-icon gta-icon-image" aria-hidden="true"></i>
  上传图片
</button>
```

---

## 5. 可访问性

- `.gta-hover-mask:focus-visible::after` 在键盘导航时同样呈现遮罩，提升可见性。
- 若容器内存在可聚焦元素，父容器也会在 `:focus-within` 时显示遮罩。

```html
<div class="gta-hover-mask">
  <button class="gta-btn">操作</button>
</div>
```

---

## 6. 与主题的协作

可结合全局语义色：

```html
<div
  class="gta-hover-mask"
  style="--u-mask-bg: color-mix(in srgb, var(--color-brand) 10%, transparent)">
  ...
</div>
```

或设置浅色/深色主题不同遮罩：

```css
:root { --hover-mask: rgba(0,0,0,.06); }
.dark { --hover-mask: rgba(255,255,255,.06); }

.gta-hover-mask { --u-mask-bg: var(--hover-mask); }
```

---

## 7. React / Vue 示例

**React**

```tsx
import '@greentourasia/assets/style.css';

export function Card({ children }) {
  return (
    <div className="gta-hover-mask" style={{ borderRadius: 12 }}>
      {children}
    </div>
  );
}
```

**Vue**

```vue
<template>
  <div class="gta-hover-mask" style="border-radius:12px">
    <slot />
  </div>
</template>

<script setup lang="ts">
import '@greentourasia/assets/style.css'
</script>
```

---

## 8. 常见问题

- **遮罩挡住点击？** 该实现已设置 `pointer-events: none`，不会拦截。若仍有问题，请检查子元素是否覆盖容器。
- **圆角不生效？** 确保容器设置了 `border-radius` 或变量 `--u-mask-radius`。
- **看不到效果？** 检查是否存在更高层的定位元素遮挡，或全局样式未引入。

---

**© Greentourasia Frontend Engineering Team**
_统一的悬浮/聚焦遮罩交互规范。_
