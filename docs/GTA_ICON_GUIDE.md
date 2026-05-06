# 🧩 GTA Icon 使用说明

> 本文档用于说明 `@greentourasia/assets` 图标系统的使用方法。
> 用户无需直接修改 CSS，只需正确引入样式文件并按规范添加类名。

---

## 一、全局样式导入

在项目入口处引入一次全局样式：

```ts
import '@greentourasia/assets/style.css';
```

---

## 二、基本使用

```html
<i class="gta-icon gta-icon-search" aria-hidden="true"></i>
```

- `gta-icon` 为统一图标基类。
- `gta-icon-search` 对应包内 `src/icons/search.svg`（文件名去掉 `.svg`）。
- 所有图标类名格式为：`gta-icon-<文件名>`，例如：`gta-icon-user-circle` → `user-circle.svg`。

---

## 三、尺寸控制

```html
<i class="gta-icon gta-icon-search" data-size="sm"></i>
<i class="gta-icon gta-icon-search" data-size="md"></i>
<i class="gta-icon gta-icon-search" data-size="lg"></i>

<!-- 自定义尺寸 -->
<i class="gta-icon gta-icon-search" data-size="custom" style="--gta-icon-size: 24px"></i>
```

> 预设尺寸来自 CSS 变量：`--icon-wrap-sm/md/lg`。

---

## 四、颜色控制

默认继承文字颜色（`currentColor`）：

```html
<span style="color:#1677ff">
  <i class="gta-icon gta-icon-search"></i>
</span>
```

语义化颜色类：

```html
<i class="gta-icon gta-icon-search gta-icon--brand"></i>
<i class="gta-icon gta-icon-search gta-icon--danger"></i>
<i class="gta-icon gta-icon-search gta-icon--warning"></i>
<i class="gta-icon gta-icon-search gta-icon--success"></i>
<i class="gta-icon gta-icon-search gta-icon--info"></i>
```

> 若需显示图标原本颜色（非单色蒙版），使用 `gta-icon--color`：

```html
<i class="gta-icon gta-icon-google gta-icon--color"></i>
```

---

## 五、旋转与翻转

```html
<i class="gta-icon gta-icon-compass" data-rotate="90"></i>
<i class="gta-icon gta-icon-compass" data-rotate="180"></i>
<i class="gta-icon gta-icon-compass" data-flip="x"></i>
<i class="gta-icon gta-icon-compass" data-flip="y"></i>
<i class="gta-icon gta-icon-compass gta-icon--spin"></i>
```

---

## 六、可访问性（推荐）

装饰性图标：

```html
<i class="gta-icon gta-icon-mail" aria-hidden="true"></i>
```

语义图标：

```html
<i class="gta-icon gta-icon-mail" role="img" aria-label="Email"></i>
```

---

## 七、React 与 Vue 示例

**React：**

```tsx
import '@greentourasia/assets/style.css';

export function Example() {
  return <i className="gta-icon gta-icon-search" data-size="md" />;
}
```

**Vue：**

```vue
<template>
  <i class="gta-icon gta-icon-search" data-size="md"></i>
</template>

<script setup lang="ts">
import '@greentourasia/assets/style.css'
</script>
```

---

## 八、命名规范与扩展

- 图标文件命名：`src/icons/<name>.svg`
- 类名命名：`.gta-icon-<name>`
- 新增图标时只需放入对应目录，发布新版本后即可使用。

---

## 九、批量导入与图标管理

> 从 v1.0.3 起，`@greentourasia/assets` 提供统一的 JSON 文件，可用于**批量加载、渲染或管理图标**。

### 引入方式

```ts
import iconGroups from '@greentourasia/assets/json/icon-groups.json';
```

- 该文件包含所有图标的分组、类名与中文描述。
- 用于构建图标选择器、预览页或自动生成配置项。

### 数据结构

```json
[
  {
    "key": "common-tools",
    "title": "通用图标",
    "items": [
      { "class": "gta-icon-library", "name": "素材图库" },
      { "class": "gta-icon-image", "name": "插入图片" }
    ]
  },
  {
    "key": "menu-manage",
    "title": "菜单图标",
    "items": [
      { "class": "gta-icon-user", "name": "用户管理" }
    ]
  }
]
```

### 示例（动态渲染）

**React：**

```tsx
import iconGroups from '@greentourasia/assets/json/icon-groups.json';
import '@greentourasia/assets/style/icon.css';

export function IconGallery() {
  return (
    <div className="icon-gallery">
      {iconGroups.map(group => (
        <section key={group.key}>
          <h3>{group.title}</h3>
          <ul>
            {group.items.map(icon => (
              <li key={icon.class}>
                <i className={`gta-icon ${icon.class}`} aria-hidden="true" />
                <span>{icon.name}</span>
              </li>
            ))}
          </ul>
        </section>
      ))}
    </div>
  );
}
```

**Vue：**

```vue
<template>
  <div class="icon-gallery">
    <section v-for="group in iconGroups" :key="group.key">
      <h3>{{ group.title }}</h3>
      <ul>
        <li v-for="icon in group.items" :key="icon.class">
          <i :class="['gta-icon', icon.class]" aria-hidden="true"></i>
          <span>{{ icon.name }}</span>
        </li>
      </ul>
    </section>
  </div>
</template>

<script setup lang="ts">
import iconGroups from '@greentourasia/assets/json/icon-groups.json'
import '@greentourasia/assets/style/icon.css'
</script>
```

> 所有图标元数据均来自 `src/json/icon-groups.json`，由内部构建脚本自动维护。
> 若新增或删除图标，请同步更新该 JSON 并重新发布版本。

---

**© Greentourasia Frontend Engineering Team**
_适用于公司所有内部项目的统一图标规范。_
