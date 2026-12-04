# WeKnora 二开变更记录与升级防护手册

> **适用仓库**：`D:\ai-dev\weknora\WeKnora`（Windows 本地）/ `/root/weknora/WeKnora`（Ubuntu 服务器）
> **上游版本**：腾讯 WeKnora `main`，基线提交 `53ce747b5`
> **二开提交链**：`1f147d6b4`（cube 详情页）→ `498ef0968`（品牌化）→ `cf11ff65e` / `cf57b5ae1`（compose/镜像）→ `b83d23b8c`（favicon）→ `59f446476`（11 镜像私库化）→ `3069b9a1b` / `f0198dbaa`（门禁）→ `cc3a8cb78`（sso.html 固化）→ `b7949e244`（注销清门禁）→ `50f22b460`（compose entrypoint 覆盖）→ `651c7694b`（sso.html 复用登录态）→ `acd339a8a`（隐藏移动菜单与全部智能助理按钮）→ `a88192012`（仅图谱页签 + 新增完整版入口）→ `656c17cc2`（完整版默认图谱）→ `3fb28e89e`（二开手册首次入库）→ `f3497f7b1`（页签提示/logo 优化）→ `69a8c22e4`（两入口布局最终调整）→ `cecf7e0ab`（cube 页隐藏知识库描述行）→ `9d21bb945`（手工知识 content 上限 300 万 + Wiki/图谱搜索框文案），共 20 个
> **文档用途**：后续升级官方版本时，**先读本文档、逐项核对**。官方 `git merge` / `git checkout` 会覆盖二开源码文件，覆盖后二开功能全部失效；服务器上的手工改动（Dockerfile / compose）同样会毁掉镜像。

---

## 0. 结论先行

| 问题 | 答案 |
|---|---|
| 二开动了哪些**仓库源码**？ | 前端 13 处：`router/index.ts`、`platform/index.vue`、`KnowledgeBase.vue`、`views/gate/Gate.vue`（新增）、`stores/auth.ts`（logout 清门禁标记）、`components/DocumentActionMenu.vue`、`components/DocumentListView.vue`、`components/DocumentCardView.vue`、`wiki/WikiBrowser.vue`、`components/doc-content.vue`、`components/manual-knowledge-editor.vue`、`utils/cubePageState.ts`（新增，2026-11-30）、`i18n/locales/zh-CN/knowledge.ts`（2026-12-04 搜索框文案）；后端 1 处：`internal/application/service/knowledge.go`（2026-12-04 content 上限）；配套 `docker-entrypoint.sh`、`public/sso.html`（新增）、`public/cubeai-logo.png`、`docker-compose.yml` |
| 二开动了后端 / 数据库吗？ | 后端动了 **1 处**（2026-12-04，commit `9d21bb945`）：`internal/application/service/knowledge.go` 的 `manualContentMaxLength` 200000 → 3000000（手工 Markdown 知识 content 上限，创建/更新共用）；**数据库零改动**。此前 19 个提交均为零后端改动 |
| 原 knowledge-base 页受影响吗？ | **不受影响**。所有改动按 `isCubePage` computed 条件生效，它只认两个二开路由名：`cubeKnowledgeBaseDetail` / `knowledgeBasesCubeDetail` |
| 升级最危险的动作是什么？ | ① 直接 merge 官方代码后不回恢复二开；② 用服务器上被改坏的 `frontend/Dockerfile` / 脏 `docker-compose.yml` 重建镜像；③ build/push 中途 ^C 导致 tag 丢失、compose 从私库拉坏镜像 |
| 升级后怎么快速确认没丢？ | 跑本文第 5 节的 grep 检查清单，19 条全部有输出才算合格 |

---

## 1. 二开功能总览

### 1.1 新增路由

| 项 | 值 |
|---|---|
| 路径 | `/platform/cube-knowledge-bases/:kbId`（仅图谱入口）＋ `/platform/knowledge-bases-cube/:kbId`（完整版，2026-11-30 新增，commit `a88192012`） |
| 路由 name | `cubeKnowledgeBaseDetail` ＋ `knowledgeBasesCubeDetail` |
| 组件 | 两个路由复用 `KnowledgeBase.vue`（不新建组件） |
| meta | 均为 `{ requiresInit: true, requiresAuth: true }` |
| 默认页签 | 两个入口均为 `graph`（2026-11-30 起完整版也对齐，commit `656c17cc2`） |
| 可覆盖 | `?tab=wiki` / `?tab=documents`（仅完整版；仅图谱入口一律落 graph）；`?tab=gallery` 两入口都回退 `graph` |
| 原路由 | `/platform/knowledge-bases/:kbId` 保持原样，默认 `documents` |

### 1.2 新旧页面行为对照

| 行为 | 原详情页 | Cube 详情页（二开） |
|---|---|---|
| 左侧导航 `<Menu>` | 显示 | **隐藏** |
| 新手引导 `<NewUserGuide>` / 欢迎页 | 显示 | **隐藏** |
| 面包屑（知识库列表 + 切换下拉） | 显示 | **隐藏** |
| 画廊页签 `gallery` | 显示 | **隐藏** |
| 信息 / 设置圆形按钮 `.kb-title-actions` | 显示 | **隐藏** |
| `ContextualGuide` 上下文引导 | 显示 | **隐藏** |
| 页签构成 | 文档/Wiki/图谱/画廊 | **旧入口（cube-knowledge-bases）不渲染任何页签**（整条标题行/logo/页签栏隐藏，图谱内容占满空间）；**完整版（knowledge-bases-cube）保留文档/Wiki/图谱**三页签（按知识库类型） |
| 品牌 logo `.cube-brand-logo` | 无 | **仅完整版显示**（旧入口整行隐藏） |
| 页签悬浮注释 | 显示 | **两入口都禁用**（`t-tooltip :disabled="isCubePage"`） |
| 默认页签 | `documents` | **`graph`**（两入口一致） |
| 行菜单「移动到目录 / 移动到其他知识库」 | 显示 | **隐藏**（列表视图 + 卡片视图，两入口） |
| 智能助理 ✨ 按钮（Wiki 工具栏 / 文档详情抽屉 / 手动编辑器 / 批量工具条） | 显示 | **隐藏**（全站 cube 页可达的 4 处） |
| 知识库描述行 `document-subtitle`（如 `cube-dataset:xxx`） | 显示 | **隐藏**（两入口，`v-if="kbInfo?.description && !isCubePage"`） |
| Wiki/图谱页签搜索框占位文案 | `搜索 Wiki 页面...` | `搜索...`（2026-12-04 改全局 i18n，非 cube 页同样生效） |

> 注意：这里只 **隐藏 UI 入口**，**没有禁用任何能力**。后端 API、画廊数据、信息/设置接口都还在。

### 1.3 为什么这样设计

- 第三方系统通过 SSO 跳转进来时，用户只需要看 Wiki / 图谱，不需要 WeKnora 自身的导航、欢迎、画廊和设置入口。
- 复用同一个 `KnowledgeBase.vue`、靠 `route.name` 条件渲染，避免复制一整份 2900 行的组件造成后续维护分叉。
- 所有条件判断集中在 `isCubePage` / `isCubeKnowledgePage` 两个 computed 上，升级时只要这两个变量和引用它们的 `v-if` 还在，功能就完整。

### 1.4 /gate 门禁（2026-11-20 新增）

| 项 | 行为 |
|---|---|
| 触发范围 | **仅**"无 OIDC 参数"访问 `/login`（直接输地址、站内跳转、注销后跳转） |
| 不拦的路径 | 带 `oidc_result=` / `oidc_error=` 的 OIDC 回跳；`sso.html` 直注入（不经 `/login` 路由）；日常鉴权路由 |
| 密码存放 | compose 环境变量 `CUBE_JBGSN`；容器 entrypoint 算 SHA-256 写 `config.js`，**原始密码不出容器、不入库** |
| 过门禁标记 | `sessionStorage.cubeGateOk=1`，按标签页生效；logout 清除（B 方案，dashboard 注销后需重新输密码） |
| 门禁页外观 | 只有一个密码框 + 回车；浏览器标题/favicon 与 cube 页一致，无其他任何信息展示 |
| 关闭门禁 | compose 里 `CUBE_JBGSN` 留空 → `config.js` 无哈希 → 守卫直接放行（向后兼容） |
| 回归底线 | **SSO 链路全程不过门禁**（5050 → 选知识库 → 直达 cube 图谱页），这是硬约束 |

---

## 2. 源码改动逐项清单（升级核对用）

### 2.1 `frontend/src/router/index.ts`

**改动位置**：官方 `knowledge-bases/:kbId` 路由下方，两条二开路由。

```ts
{
  // Cube 二开：独立知识库详情页（无侧栏/面包屑/画廊/设置，默认图谱 tab，
  // 且整条标题行/logo/页签栏都不渲染，图谱内容占满空间）
  path: "cube-knowledge-bases/:kbId",
  name: "cubeKnowledgeBaseDetail",
  component: () => import("../views/knowledge/KnowledgeBase.vue"),
  meta: { requiresInit: true, requiresAuth: true }
},
{
  // Cube 二开：独立知识库详情页完整版（无侧栏/面包屑/画廊/设置），
  // 保留文档/Wiki/图谱三个页签，默认图谱；其余 cube 逻辑与上一条相同
  path: "knowledge-bases-cube/:kbId",
  name: "knowledgeBasesCubeDetail",
  component: () => import("../views/knowledge/KnowledgeBase.vue"),
  meta: { requiresInit: true, requiresAuth: true }
},
```

**作用**：注册两条二开路由。`name` 是全部二开逻辑的开关，**不能改名、不能丢**。
**丢失后果**：SSO 跳到 `/platform/cube-knowledge-bases/{kb}` 时匹配不到路由，被 Vue 路由守卫踢到 `/login`（这是线上踩过的坑）。

---

### 2.2 `frontend/src/views/platform/index.vue`

**改动 1** — 第 3 行：

```vue
<Menu v-if="!isCubeKnowledgePage"></Menu>
```

**改动 2** — 第 23 行：

```vue
<!-- Cube 独立详情页不弹欢迎/新手引导 -->
<NewUserGuide v-if="!isCubeKnowledgePage" />
```

**改动 3** — 第 28 行（import 增加 `computed`）：

```ts
import { ref, computed, onMounted, onUnmounted, nextTick, provide, watch } from 'vue';
```

**改动 4** — 第 54 行附近：

```ts
// Cube 二开：独立知识库详情页隐藏左侧导航与新手引导（欢迎页）。
// 覆盖两个入口：cube-knowledge-bases（仅图谱页签）与 knowledge-bases-cube（三页签完整版）。
const isCubeKnowledgePage = computed(() =>
  route.name === 'cubeKnowledgeBaseDetail' || route.name === 'knowledgeBasesCubeDetail');
```

**作用**：隐藏左侧导航 + 欢迎引导。
**丢失后果**：Cube 页左侧出现完整菜单，首次登录还会弹新手引导遮罩。

---

### 2.3 `frontend/src/views/knowledge/KnowledgeBase.vue`

**改动 1** — 第 94 行附近，新增开关（2026-11-30 起覆盖两个入口）：

```ts
// Cube 二开：独立详情页。两个入口共享 cube 逻辑（无侧栏/画廊/设置、CubeAI 品牌、
// 隐藏移动菜单与智能助理按钮）：
// - /platform/cube-knowledge-bases/:kbId（旧入口）：整条标题行/logo/页签栏都不渲染，图谱内容占满空间
// - /platform/knowledge-bases-cube/:kbId（完整版）：保留文档/Wiki/图谱三个页签 + logo（与原 cube 布局一致）
const isCubePage = computed(() =>
  route.name === 'cubeKnowledgeBaseDetail' || route.name === 'knowledgeBasesCubeDetail');
const cubeGraphOnly = computed(() => route.name === 'cubeKnowledgeBaseDetail');
```

**改动 2** — 默认页签逻辑（2026-11-30 调整，两入口默认图谱）：

```ts
// Cube 二开：两个入口默认进入图谱 tab（与旧 cube 入口逻辑一致）；显式 ?tab= 仍可覆盖
// （gallery 两个入口都不渲染，回退到图谱避免白屏）；仅图谱入口无论 ?tab= 传什么都落图谱
// （页签只有图谱，避免渲染不存在页签的内容）
const initTabRaw = validTabs.includes(route.query.tab as any)
  ? (route.query.tab as KbTab)
  : (isCubePage.value ? 'graph' : 'documents')
const initTab: KbTab = cubeGraphOnly.value
  ? 'graph'
  : (isCubePage.value && initTabRaw === 'gallery' ? 'graph' : initTabRaw)
const activeKbTab = ref<KbTab>(initTab);
```

**改动 3** — SPA 组件复用保护（两个 watch）：

```ts
// Cube 二开：同一 SPA 内从其他详情页切到 cube 入口时组件会被复用，initTab 不会重算；
// 这里确保进入时落到图谱（完整版保留显式选择的 wiki/graph）
watch(isCubePage, (val) => {
  if (val && activeKbTab.value !== 'wiki' && activeKbTab.value !== 'graph') {
    activeKbTab.value = 'graph'
  }
});
// 仅图谱入口页签只有图谱，进入时强制收敛
watch(cubeGraphOnly, (val) => {
  if (val && activeKbTab.value !== 'graph') {
    activeKbTab.value = 'graph'
  }
});
```

> ⚠️ 这两段容易被当成"多余代码"删掉。删掉后：在原详情页点文档页签 → 再 SPA 内跳 cube 页 → 仍停留在文档页，不是图谱；仅图谱入口还可能渲染出不存在页签的内容（内容区由 `activeKbTab` 直接驱动）。

**改动 3b（页签过滤，2026-11-30 最终版 commit `69a8c22e4`）** — `kbViewTabs` computed 末尾，仅图谱入口整条页签栏不渲染（返回空数组，模板 `v-if="!cubeGraphOnly"` 同步隐藏 `document-title-row`），完整版保留三页签：

```ts
// Cube 二开：仅图谱入口整条页签栏都不渲染（见模板 v-if="!cubeGraphOnly"），
// 这里一并返回空数组保持一致；完整版入口保留文档/Wiki/图谱三个页签（与原 cube 布局一致）。
if (cubeGraphOnly.value) {
  return []
}
return tabs
```

> 历史：曾短暂改为"仅图谱入口只保留图谱页签、完整版隐藏图谱页签"（`a88192012` / `f3497f7b1`），11-30  final 版改为上述——**旧入口全隐藏腾空间、完整版恢复三页签 + logo**。升级核对时以本节为准。

**改动 4** — 第 147–149 行，隐藏画廊页签：

```ts
// Cube 二开：独立详情页不展示"画廊"页签
if (!isCubePage.value) {
  tabs.push({ key: 'gallery', icon: 'image', label: t(`${w}.tabGallery`), tip: t(`${w}.tabGalleryTip`) })
}
```

**改动 5** — 第 2491–2525 行，隐藏面包屑：

```vue
<!-- Cube 二开：隐藏面包屑（知识库列表/切换入口），仅保留 tab 切换 -->
<template v-if="!isCubePage">
  ... 原面包屑全部内容（列表按钮、分隔符、KBSwitcherDropdown、当前库按钮）...
  <t-icon name="chevron-right" class="breadcrumb-separator" />
</template>
<div class="kb-view-tabs" ...>
```

**改动 6** — 第 2531 行，隐藏信息/设置按钮：

```vue
<!-- 标题行右侧的动作锚点：聚拢"信息"和"设置"两个圆形按钮。Cube 详情页隐藏。 -->
<div class="kb-title-actions" v-if="!isCubePage">
```

**改动 7** — 第 2566 行，画廊组件强制不渲染：

```vue
<!-- Image Gallery (4th tab) — Cube 详情页强制不渲染 -->
<ImageGallery v-if="activeKbTab === 'gallery' && kbId && !isCubePage" ... />
```

**改动 8** — 第 2870 行，隐藏上下文引导：

```vue
<ContextualGuide tour="kbDetail" :when="showKbDetailContextualGuide && !isCubePage" />
```

**改动 9** — 第 119–132 行，浏览器页签标题改为 CubeAI（仅 cube 页）：

```ts
// index.html 的 <title> 是静态 "WeKnora"，路由层没有按页面改标题，
// 所以 cube 独立详情页（第三方 SSO 直接打开时唯一的界面）也顶着 WeKnora 品牌。
const BASE_PAGE_TITLE = 'WeKnora';
const CUBE_PAGE_TITLE = 'CubeAI';
watch(isCubePage, (cube) => {
  document.title = cube ? CUBE_PAGE_TITLE : BASE_PAGE_TITLE;
}, { immediate: true });
onUnmounted(() => {
  document.title = BASE_PAGE_TITLE;
});
```

> 作用域刻意限定在 cube 页：`/platform/knowledge-bases/:kbId` 及其它页面仍显示 `WeKnora`。
> 若将来要全站改名，改 `frontend/index.html` 的 `<title>` 一处即可，本段可删。

**改动 10** — 第 124–126 行 + 2505 行 + 3396–3404 行，cube 页品牌 logo：

```ts
// Cube 二开：品牌 logo。放在 public/ 下（构建时原样拷到 dist 根），
// 用 BASE_URL 拼接以兼容子路径部署；仅 cube 详情页渲染，不影响其他页面。
const CUBE_LOGO_URL = `${import.meta.env.BASE_URL}cubeai-logo.png`;
```

```vue
<!-- Cube 二开：仅图谱入口整行标题/logo/页签都不渲染，腾出最大空间显示图谱内容 -->
<div class="document-title-row" v-if="!cubeGraphOnly">
  <!-- Cube 二开：独立详情页品牌 logo，替代已被隐藏的面包屑位置；完整版入口显示 -->
  <img v-if="isCubePage" :src="CUBE_LOGO_URL" class="cube-brand-logo" alt="CubeAI" />
  <h2 class="document-breadcrumb">
    ...
    <!-- Cube 二开：两个 cube 入口都禁用页签悬浮注释，其他页面保持原样 -->
    <t-tooltip v-for="tab in kbViewTabs" :key="tab.key" :content="tab.tip" placement="bottom"
      :disabled="isCubePage">
```

> 2026-11-30 最终版（`f3497f7b1` + `69a8c22e4`）：`document-title-row` 加 `v-if="!cubeGraphOnly"`——仅图谱入口连 logo 带页签整行隐藏；完整版保留 logo + 三页签；两个入口的页签 tooltip 统一 `:disabled="isCubePage"`。

```css
/* Cube 二开：详情页品牌 logo（仅 cube 页渲染）。源图 32×32 透明底，
     显示尺寸小于原生尺寸，避免放大发虚 */
.cube-brand-logo {
  height: 26px;
  width: 26px;
  flex-shrink: 0;
  display: block;
  object-fit: contain;
}
```

**配套资源**：`frontend/public/cubeai-logo.png`（32×32 透明底；源 `C:\Users\sdytz\Desktop\cube-ai.ico`，单帧 32×32 BMP 型 ICO，用 Pillow 转 PNG，避免 `<img>` 直接加载 .ico 时的跨浏览器渲染差异）。

> 为什么放 `public/` 而不是 `src/assets/`：`public/` 下文件原样拷到 `dist/` 根、不改名，才能用 `BASE_URL + 固定文件名` 引用；放 `assets/` 会被 Vite 加 hash 后缀，硬编码即 404。
> ⚠️ 不要动 `index.html` 的 `favicon.ico`——那是全局生效，会让 FastGPT 主站等所有页面页签图标一起变掉。

**改动 11** — `KnowledgeBase.vue` 第 128–148 行，页签图标（favicon）同步切换（2026-11-20 下午补）：

```ts
// Cube 二开：页签图标（favicon）同步切换。index.html 的 favicon 全局写死，
// 这里只在 cube 页把 <link rel=icon> 指向 CubeAI 图标，离开页面即还原。
// URL 带 query 是为了绕过浏览器对旧 favicon 的缓存。
const CUBE_FAVICON_URL = `${CUBE_LOGO_URL}?favicon=1`;
let originalFaviconHref: string | null = null;
const applyCubeFavicon = (cube: boolean) => {
  let link = document.querySelector<HTMLLinkElement>('link[rel~="icon"]');
  if (!link) {
    link = document.createElement('link');
    link.rel = 'icon';
    document.head.appendChild(link);
  }
  if (originalFaviconHref === null) {
    originalFaviconHref = link.getAttribute('href');
  }
  link.setAttribute('href', cube ? CUBE_FAVICON_URL : (originalFaviconHref ?? '/favicon.ico'));
};
```

并挂进改动 9 的同一个 `watch(isCubePage)`（`applyCubeFavicon(cube)`）与 `onUnmounted`（`applyCubeFavicon(false)`）。

**丢失后果（按改动）**：默认落到文档页 / 面包屑回来 / 画廊 tab 回来 / 设置按钮回来 / SPA 切换页签不重算 / 浏览器页签又变回 WeKnora 且图标变回 WeKnora / cube 页左上角 logo 消失（若只丢 `public/` 里的图则显示裂图）。

> 背景：用户最初说"改页签"实际包含标题和图标两层；改动 9 只做了标题，favicon 因全局写死未动，本次用动态切换补齐，作用域仍只在 cube 页。

**改动 12** — `/gate` 门禁页（2026-11-20 17:30，4 个文件；同日两次修正，最终形态见下）：

1. `frontend/src/views/gate/Gate.vue`（新增）：门禁页。**只有一个密码输入框 + 回车提交**，无任何品牌/文字展示；浏览器标题 = `CubeAI`、favicon = `cubeai-logo.png`（与改动 9/11 同一机制，离开页面还原）。密码 SHA-256 比对通过 → `sessionStorage.cubeGateOk=1`（按标签页生效，关标签页失效）→ 跳 `/login`（保留 query/hash，SSO 的 oidc_result 不丢）。失败显示"密码错误"。内置纯 JS SHA-256 兜底（http 内网访问无 crypto.subtle），已用标准向量 `test → 9f86d081...` 验证。
2. `frontend/src/router/index.ts`（commit `3069b9a1b`，修正 `f0198dbaa`）：注册 `/gate` 路由 + `beforeEach` 守卫。**最终逻辑**：① 守卫最顶部先 `hasPendingOIDCCallback()`——URL hash 带 `oidc_result=` / `oidc_error=` 的回跳**直接放行**（SSO 链路完全不过门禁）；② 之后才拦"无 OIDC 参数"的 `/login` 访问（直接输地址、站内跳转）：`CUBE_GATE_SHA256` 已配置且 `sessionStorage.cubeGateOk !== '1'` 时重定向 `/gate`（query/hash 原样带过去再带回来）；已过门禁则放行；访问 `/gate` 且已过门禁时回 `/login`。初版曾拦掉 SSO 回跳，已修正——**守卫块必须保持在 OIDC 放行之后**。
3. `frontend/docker-entrypoint.sh`：容器启动时把环境变量 `CUBE_JBGSN` 算成 SHA-256 写进 `config.js` 的 `CUBE_GATE_SHA256` 字段（**原始密码不出容器**）。为空时门禁关闭（/login 直通，向后兼容）。
4. `docker-compose.yml`：frontend 服务 environment 增加 `- CUBE_JBGSN=<密码>`（仓库当前是占位值 `cubeai-gate-2026`，**部署前改成实际值**，改完 `docker compose up -d frontend` 重建生效）。

**改动 13** — sso.html 固化进仓库（2026-11-20 晚，commit `cc3a8cb78`）：

`frontend/public/sso.html`（新增）。此前 sso.html 只在服务器上手工 `docker cp` 进容器，**容器一重建就丢**，导致 5050 SSO 断链落回 /login。固化后随 `COPY . .` 进构建上下文、Vite 原样拷到 `dist/` 根，**镜像自带，重建不再丢**；`docker cp` 降级为应急兜底手段。验收：`curl -s http://172.22.1.39/sso.html | grep -c cube-knowledge-bases` 必须 ≥1。

**改动 14** — 注销后重过门禁（B 方案，2026-11-20 晚，commit `b7949e244`）：

`frontend/src/stores/auth.ts` `logout()` 清理段追加 `sessionStorage.removeItem('cubeGateOk')`（第 493 行附近）。效果：注销 → 自动跳 `/login` → 被守卫拦回 `/gate`，需重新输密码。`sso.html` 直注入 localStorage 的流程**不经 logout()**，完全不受影响。

**改动 15** — compose 显式覆盖 frontend entrypoint（2026-11-20 晚，commit `50f22b460`）：

`docker-compose.yml` frontend 服务增加 `entrypoint: ["/docker-entrypoint.sh"]`。动机：服务器 Dockerfile 曾被手改成 `ENTRYPOINT [" /docker-entrypoint.sh"]`（引号后带前导空格）并烧进镜像层，容器反复起不来；compose 覆盖后与镜像内 ENTRYPOINT 彻底解耦，永绝此坑。该脚本由 Dockerfile `COPY` 进镜像 `/docker-entrypoint.sh`，必然存在。

**改动 16** — sso.html 复用已有登录态（2026-11-20 晚，commit `651c7694b`，并发/多标签体验优化）：

`frontend/public/sso.html` 增加"① 复用分支"：打开跳板页时若 localStorage 已有 token 且 `/api/v1/auth/me` 校验通过，**直接跳转 cube 页、不写新 token**；旧 token 过期/被撤销/网络异常一律回退到"写新 token"原流程。带 `tenantId` 参数时不复用（避免旧 token 租户不一致）。

动机与背景（源码事实，勿再重复排查）：
- `Login` **不撤销旧会话**（`user.go` 的 `Login` 每次只新增 token 对）⇒ 多个第三方用户各点各的、互不踢下线。
- 唯一会"群体踢人"的 `Logout` = `RevokeTokensByUserID`（撤销该账号全部会话），但 cube 页左侧菜单隐藏、无注销入口，此路不通。
- access token 24h、refresh token 7 天且刷新即轮换（滑动窗口）；前端 `utils/authRefresh.ts` 在 axios 与 SSE 双通道做 401 自动静默续期 ⇒ 只要 7 天内有任何交互就永不下线。
- 优化前的问题：每次点击都写一套新 token，同浏览器多标签各自 token 不同，旧标签的刷新会被判 `AuthSessionChangedError`；复用分支让所有标签共用同一 token，行为最稳定。

丢失后果：回退为每次点击写新 token（功能不坏，但多标签/频繁点击场景下体验回到旧状）。

**改动 17** — cube 页隐藏行菜单「移动到目录 / 移动到其他知识库」（2026-11-30，commit `acd339a8a`）：

1. `components/DocumentActionMenu.vue`：新增可选 prop `hideMoveActions?: boolean`；「移动到目录」「移动到其他知识库」两个菜单项的 `v-if` 追加 `&& !hideMoveActions`。
2. `components/DocumentListView.vue` / `components/DocumentCardView.vue`：新增同名可选 prop 并透传给 `DocumentActionMenu`（覆盖列表视图 + 卡片视图）。
3. `KnowledgeBase.vue`：`<DocumentListView>` / `<DocumentCardView>` 两个使用点传入 `:hide-move-actions="isCubePage"`。

**改动 18** — cube 页隐藏全部智能助理 ✨ 按钮（2026-11-30，commit `acd339a8a`）：

全库 `AssistantActionsButton`（✨）共 6 处使用点，cube 页可达的 4 处全部隐藏：

| 位置 | 隐藏方式 |
|---|---|
| `wiki/WikiBrowser.vue` 阅读工具栏 | prop `hideAssistantActions?: boolean`，`KnowledgeBase.vue` 传 `:hide-assistant-actions="isCubePage"` |
| `KnowledgeBase.vue` 批量工具条「处理所选」 | `v-if="selectedIds.size && !isCubePage"` |
| `components/doc-content.vue` 文档详情抽屉 | 模块状态 `cubePageActive` |
| `components/manual-knowledge-editor.vue` 手动编辑器工具栏 | 模块状态 `cubePageActive` |

不隐藏的 2 处：`chat/components/botmsg.vue`（聊天页）、`automation/AutomationDetail.vue`（自动化页）——均不可从 cube 页到达。

**新增文件 `frontend/src/utils/cubePageState.ts`**：导出模块级响应式状态 `cubePageActive = ref(false)`。由 `KnowledgeBase.vue` 既有的 `watch(isCubePage, ..., { immediate: true })` 同步赋值、`onUnmounted` 复位 false。

> ⚠️ **为什么不用 provide/inject**：`manual-knowledge-editor` 由 `App.vue` 全局挂载（RouterView 的兄弟节点），不在 `KnowledgeBase` 子树内，inject 收不到 provide。首版曾用 provide/inject，已改为模块状态方案。**不要"重构"回 provide/inject。**

丢失后果（按改动）：改动 17 丢 → cube 页行菜单重新出现"移动到目录/移动到..."；改动 18 丢 → cube 页各处 ✨ 智能助理按钮复现（其中手动编辑器是全局组件，漏掉最隐蔽）。

**改动 19** — 页签收敛：仅图谱入口 + 新增完整版入口（2026-11-30，commit `a88192012` + `656c17cc2`）：

- 路由层新增 `knowledge-bases-cube/:kbId`（见 2.1）；`platform/index.vue` 的 `isCubeKnowledgePage` 覆盖两个入口。
- `KnowledgeBase.vue`：`isCubePage` 扩展为两个路由名（品牌/隐藏逻辑自动共享），新增 `cubeGraphOnly` 仅标识旧入口；默认页签与复用 watch 见改动 2/3。页签过滤的最终形态见改动 20（11-30 final）。

丢失后果：仅图谱入口重新出现标题行/页签；或完整版入口 404（路由丢）。

**改动 20** — 两入口布局最终调整（2026-11-30，commit `f3497f7b1` + `69a8c22e4`；覆盖改动 19 的中间形态）：

| 项 | 仅图谱入口 `cube-knowledge-bases` | 完整版 `knowledge-bases-cube` |
|---|---|---|
| 标题行 `document-title-row`（含 logo + 页签栏） | **整行不渲染**（`v-if="!cubeGraphOnly"`，图谱内容占满空间） | 渲染 |
| 品牌 logo | 不显示 | **显示**（`v-if="isCubePage"`） |
| 页签 | 无（`kbViewTabs` 返回 `[]`） | 文档/Wiki/图谱三页签（按 KB 类型） |
| 默认内容 | 图谱 | 图谱 |
| 页签悬浮注释 | 禁用 | 禁用（`:disabled="isCubePage"`） |

- `shownKbTab` 已恢复原生兜底（不在页签列表就落 `documents`），因为完整版三页签齐全、仅图谱入口无页签栏，不再需要中间形态的特殊兜底。
- 历史：`a88192012` 时旧入口只留图谱页签、`f3497f7b1` 时完整版隐藏图谱页签——这两个中间形态均已废弃，以本表为准。

丢失后果：仅图谱入口又冒出 logo/页签挤占图谱空间；或完整版 logo/图谱页签消失、悬浮注释重新出现。

**改动 21** — cube 页隐藏知识库描述行（2026-11-30，commit `cecf7e0ab`）：

`KnowledgeBase.vue` 第 2606 行，`document-subtitle` 加 `!isCubePage` 条件：

```vue
<!-- Cube 二开：cube 独立详情页隐藏知识库描述行（如 cube-dataset:xxx），空间全部留给图谱 -->
<p v-if="kbInfo?.description && !isCubePage" class="document-subtitle">{{ kbInfo.description }}</p>
```

作用：两个 cube 入口都不渲染那行灰色描述文字（内容通常为 `cube-dataset:<id>`，截取自截图），顶部空间全部留给图谱。普通知识库详情页 `!isCubePage` 为真，描述照常显示。

丢失后果：cube 页顶部重新出现 `cube-dataset:xxx` 描述行，挤占图谱空间。

**改动 22** — 手工知识 content 上限 200000 → 3000000（2026-12-04，commit `9d21bb945`）：

`internal/application/service/knowledge.go` 第 94 行：

```go
const (
	manualContentMaxLength = 3000000   // 原 200000
	manualFileExtension    = ".md"
	faqImportBatchSize     = 50
)
```

`CreateKnowledgeFromManual`（`knowledge_create.go:784`）与 `UpdateManualKnowledge`（`:1054`）共用此常量校验 `len([]rune(cleanContent))`，两处一并生效；超限返回 400。这是**二开首次动后端**（此前 19 个提交零后端改动）：官方升级若改过此文件需重新应用该行，且必须**重建后端镜像**才生效（只重建前端不生效）。

> `internal/types/knowledge.go:334` 的 `x-agent-max-bytes=800000` 注解**未改**——它只是 MCP/Agent 工具的截断提示，非服务端硬校验。本项目 Agent 只启用 Wiki/图谱、不调用 `knowledge.create_manual` / `update_manual`，用不到。若将来 Agent 要传满 300 万字符，需同步改为 `12000000`。

**改动 23** — Wiki/图谱页签搜索框占位文案（2026-12-04，commit `9d21bb945`）：

`frontend/src/i18n/locales/zh-CN/knowledge.ts` 第 657 行：

```ts
searchPlaceholder: '搜索...',   // 原 '搜索 Wiki 页面...'
```

key 为 `knowledgeEditor.wikiBrowser.searchPlaceholder`，被 `WikiBrowser.vue` 第 37 行（图谱搜索）与第 221 行（Wiki 浏览搜索）引用；`KnowledgeBase.vue:2625` 按 `activeKbTab` 把 `graph` / `wiki` 都交给同一个 `WikiBrowser` 组件，故 **Wiki 页签 + 图谱页签**搜索框一并改。文档页签搜索框用别的 key，未动；其他语言（en-US / zh-TW 等）未动。

> 注意：这是全局 i18n 文案，原知识库详情页 `/platform/knowledge-bases/:kbId` 的 Wiki/图谱页签同样显示新文案（非 cube 专属）。

丢失后果（按改动）：改动 12 丢 → /login 直接可访问（门禁失效）；改动 13 丢 → 容器重建后 5050 SSO 断链；改动 14 丢 → 注销后不再回门禁；改动 15 丢 → 依赖镜像层 ENTRYPOINT，服务器 Dockerfile 再被改坏会复发；改动 16 丢 → 多标签/频繁点击时 token 互相覆盖，体验回退。

---

## 3. 配套部署（升级时必须一起核对）

| 项 | 位置 | 作用 | 升级影响 |
|---|---|---|---|
| `sso.html` | **已固化进仓库** `frontend/public/sso.html`（改动 13，commit `cc3a8cb78`），随镜像进 `/usr/share/nginx/html/sso.html` | 跳板页：写 localStorage → 校验 `/api/v1/auth/me` → 跳 cube 路由 | 镜像自带，重建**不再丢**；若发现丢失（grep 校验为 0）才用 `docker cp` 兜底 |
| Flask 发起端 | `C:\Users\sdytz\Desktop\weknora-sso-flask\`（`app.py` + `templates/index.html`） | 第三方系统侧：登录 → 按名查 kbId → 302 到 `sso.html#...` | 独立于 WeKnora 升级，无需改动 |
| 前端镜像 | `registry.cn-hangzhou.aliyuncs.com/sdytai/wk-ui-frontend-1.4`（latest 隐含） | 承载二开后的前端静态资源 | 官方升级后要重新 build 并 push |
| 品牌 logo | 仓库 `frontend/public/cubeai-logo.png`（源 `C:\Users\sdytz\Desktop\cube-ai.ico`） | cube 页左上角 logo，构建时自动进 dist 根 | 文件在 git 里，升级不会丢；若换成 `assets/` 会被 hash 改名导致 404 |
| `frontend/Dockerfile` | 仓库内第 79 行 | `ENTRYPOINT ["/docker-entrypoint.sh"]` | **本地仓库是正确的**；服务器上曾被改成 `[" /docker-entrypoint.sh"]`（带前导空格），升级时不要用服务器脏文件覆盖 |

### 3.1 SSO 跳转链路（升级后回归测试依据）

```
第三方 / Flask  →  302 /sso.html#token=..&refresh=..&kb=<UUID>&tab=graph
                    ↓（浏览器端，WeKnora 域）
sso.html 写 localStorage（weknora_token / weknora_refresh_token）
          → 请求 /api/v1/auth/me 校验并写 weknora_user / weknora_tenant / weknora_memberships
          → location.href = /platform/cube-knowledge-bases/<kb>?tab=graph
```

### 3.2 sso.html 必须校验的点

```bash
curl -s http://172.22.1.39/sso.html | grep -c cube-knowledge-bases
```

输出必须 ≥`1`。输出 `0` 说明镜像不是最新构建（改动 13 已把 sso.html 固化进 `frontend/public/`，正常构建必带）。

兜底恢复命令（源就是仓库文件）：

```bash
docker cp /root/weknora/WeKnora/frontend/public/sso.html WeKnora-frontend:/usr/share/nginx/html/sso.html
```

### 3.3 Dockerfile ENTRYPOINT 的正确形态

本地仓库（正确）：

```bash
sed -n '79p' frontend/Dockerfile | cat -A
# ENTRYPOINT ["/docker-entrypoint.sh"]$
```

以 `od` 为准（`22` 后必须紧跟 `2f`，中间不能有 `20`）：

```bash
sed -n '79p' frontend/Dockerfile | od -An -tx1
# 期望片段：5b 22 2f 64 6f
# 对应字符：[  "  /  d  o   （od 按字节用空格分隔显示，不代表字符串里有空格）
# 关键判据：22 后必须紧跟 2f；若出现 22 20 2f，就是多了前导空格
```

如果服务器上被改坏，优先 `git checkout -- frontend/Dockerfile`（仓库版是对的）；确需就地用 chr() 修复（避免复制粘贴混入空格）：

```bash
python3 - <<'PY'
from pathlib import Path
p = Path('/root/weknora/WeKnora/frontend/Dockerfile')
s = p.read_text()
s = s.replace(chr(34) + chr(32) + chr(47), chr(34) + chr(47))
p.write_text(s)
PY
```

### 3.4 ENTRYPOINT 的第二道保险（改动 15，2026-11-20 晚）

`docker-compose.yml` frontend 服务已显式声明 `entrypoint: ["/docker-entrypoint.sh"]`（commit `50f22b460`）。
从此**容器入口由 compose 决定，与镜像层 ENTRYPOINT 无关**——即使服务器 Dockerfile 再被改坏、镜像 ENTRYPOINT 再烧进空格，
只要镜像里脚本文件本身存在（`COPY docker-entrypoint.sh` + `RUN chmod +x` 保证），容器照常启动。
上线后容器 Image ID 与本地 tag 一致、`docker run --rm --entrypoint /bin/sh <镜像> -c 'ls -l /docker-entrypoint.sh'` 正常输出，
即视为该保险生效链路完整。

---

## 4. 升级 SOP（按顺序执行）

### 步骤 1：升级前备份二开改动

```bash
cd /root/weknora/WeKnora
mkdir -p /root/weknora/backup
git diff > /root/weknora/backup/pre-upgrade.patch
for c in 1f147d6b4 498ef0968 cf11ff65e cf57b5ae1 b83d23b8c 59f446476 3069b9a1b f0198dbaa cc3a8cb78 b7949e244 50f22b460 651c7694b acd339a8a a88192012 656c17cc2 f3497f7b1 69a8c22e4 cecf7e0ab 9d21bb945; do
  git show $c > /root/weknora/backup/cube-$c.patch
done    # 二开全部 19 个代码提交的完整 patch（3fb28e89e 及文档提交非代码）
# sso.html 已固化进仓库（frontend/public/sso.html），不再需要从容器 backup
```

> 二开提交清单（按时间序）：`1f147d6b4` cube 独立详情页 → `498ef0968` 品牌化（页签标题 + logo）→ `cf11ff65e` compose 生产配置 → `cf57b5ae1` 镜像更名 wk-ui-frontend-1.1（2026-11-20 晚升为 -1.2）→ `b83d23b8c` favicon 动态切换 → `59f446476` compose 11 镜像全量私库化 → `3069b9a1b` /gate 门禁页 → `f0198dbaa` 门禁放行 SSO 回跳 → `cc3a8cb78` sso.html 固化 → `b7949e244` 注销清门禁标记 → `50f22b460` compose 显式 entrypoint → `651c7694b` sso.html 复用登录态 → `acd339a8a` 隐藏移动菜单与全部 ✨ 按钮 → `a88192012` 仅图谱页签 + 新增 knowledge-bases-cube 完整版入口 → `656c17cc2` 完整版默认图谱 → `3fb28e89e` 本文档首次入库 → `f3497f7b1` 页签提示/logo 初调 → `69a8c22e4` 两入口布局最终调整 → `cecf7e0ab` cube 页隐藏知识库描述行（2026-11-30）→ `9d21bb945` 手工知识 content 上限 300 万 + Wiki/图谱搜索框文案（2026-12-04，二开首次动后端）。

### 步骤 2：拉取官方代码（保留本地二开提交）

> ⚠️ 只有**主动升级官方版本**时才走这一步。日常同步/部署用 `git fetch github main && git reset --hard FETCH_HEAD`（fork），**禁止裸 `git pull`**——服务器 main 的 upstream 已指向 `github/main`，裸 pull 不会误拉官方，但本地（Windows）如果 upstream 仍是 `origin/main`（官方），裸 pull 会直接因历史分叉要求 merge，必须先 `git branch --set-upstream-to=github/main main`。

```bash
git fetch origin main            # origin = 腾讯官方 Tencent/WeKnora
git log --oneline -3            # 记录升级前版本
git merge origin/main           # 或 git rebase origin/main
git push github main            # 合并结果推到 fork，服务器才能拉到
```

> ⚠️ 有未提交改动时不要 `git reset --hard` / `git checkout .`，会直接抹掉二开。
> 二开已全部入仓库后，日常与 fork 同步用 `git fetch github main && git reset --hard FETCH_HEAD`（见第 8 节）。

### 步骤 3：核对二开是否被覆盖

```bash
git show 1f147d6b4 498ef0968 cf11ff65e cf57b5ae1 b83d23b8c 59f446476 3069b9a1b f0198dbaa cc3a8cb78 b7949e244 50f22b460 651c7694b acd339a8a a88192012 656c17cc2 f3497f7b1 69a8c22e4 cecf7e0ab 9d21bb945 --oneline --stat | head -30
git diff HEAD -- frontend/src/router/index.ts frontend/src/views/platform/index.vue frontend/src/views/knowledge/KnowledgeBase.vue frontend/src/views/knowledge/components/DocumentActionMenu.vue frontend/src/views/knowledge/components/DocumentListView.vue frontend/src/views/knowledge/components/DocumentCardView.vue frontend/src/views/knowledge/wiki/WikiBrowser.vue frontend/src/components/doc-content.vue frontend/src/components/manual-knowledge-editor.vue frontend/src/utils/cubePageState.ts frontend/src/stores/auth.ts frontend/src/i18n/locales/zh-CN/knowledge.ts internal/application/service/knowledge.go frontend/docker-entrypoint.sh frontend/public/sso.html docker-compose.yml
```

- 如果 `git diff` **没有输出** → 二开还在，跳到步骤 5。
- 如果有输出（官方改了这些文件）→ 继续步骤 4。

### 步骤 4：恢复二开

**优先用 cherry-pick（能保留官方新改动，冲突可手动解决）：**

```bash
git cherry-pick 1f147d6b4 498ef0968 cf11ff65e cf57b5ae1 b83d23b8c 59f446476 3069b9a1b f0198dbaa cc3a8cb78 b7949e244 50f22b460 651c7694b acd339a8a a88192012 656c17cc2 f3497f7b1 69a8c22e4 cecf7e0ab 9d21bb945
# 如果提示冲突：解决冲突后 git add 对应文件，再 git cherry-pick --continue
# cf11ff65e / cf57b5ae1 / 59f446476 / 50f22b460 改的是 docker-compose.yml：若官方也改了该文件产生冲突，
# 以官方结构为准、把生产配置逐项（NEO4J_ENABLE / MinIO 跳转 / 镜像名 / CUBE_JBGSN / entrypoint）手工回填
```

**如果 cherry-pick 提示 "empty commit"（说明官方改动已经包含二开逻辑）——不用恢复，直接验证。**

**兜底：官方完全覆盖、cherry-pick 失败时，从二开提交检出整个文件（⚠️ 会丢掉官方对这些文件的新改动，只在确认官方没改这三处时使用）：**

```bash
git checkout 9d21bb945 -- frontend/src/router/index.ts \
  frontend/src/views/knowledge/KnowledgeBase.vue \
  frontend/src/views/knowledge/components/DocumentActionMenu.vue \
  frontend/src/views/knowledge/components/DocumentListView.vue \
  frontend/src/views/knowledge/components/DocumentCardView.vue \
  frontend/src/views/knowledge/wiki/WikiBrowser.vue \
  frontend/src/components/doc-content.vue \
  frontend/src/components/manual-knowledge-editor.vue \
  frontend/src/utils/cubePageState.ts \
  frontend/src/views/platform/index.vue \
  frontend/src/views/gate/Gate.vue \
  frontend/src/stores/auth.ts \
  frontend/docker-entrypoint.sh \
  frontend/public/sso.html \
  frontend/src/i18n/locales/zh-CN/knowledge.ts \
  internal/application/service/knowledge.go
# docker-compose.yml 不要整体 checkout（含生产配置），按第 8 节手工回填
```

### 步骤 5：重建并推送前端镜像（2026-11-20 晚定案流程，四步判据链缺一不可）

> ⚠️ 2026-12-04 起有后端改动（改动 22）：`manualContentMaxLength` 在 Go 后端，光重建前端镜像不生效。后端镜像也需重新 build/push 并重启后端服务，升级后跑第 5 节第 18 条确认。

镜像仓库按版本进**仓库名**（当前 `wk-ui-frontend-1.4`，不带冒号 tag，latest 隐含）；compose 的 `frontend.image` 与之同名，换版本 = 换仓库名后缀并同步改 compose。

```bash
cd /root/weknora/WeKnora
git fetch github main && git reset --hard FETCH_HEAD   # 与 fork 对齐（二开改动已全部入仓库，详见第 8 节）

sed -n '79p' frontend/Dockerfile | od -An -tx1   # 确认 22 2f（ENTRYPOINT 无前导空格）

cd frontend
docker build --platform linux/amd64 --no-cache \
  --build-arg VITE_FRONTEND_COMMIT=$(git rev-parse --short HEAD) \
  -t registry.cn-hangzhou.aliyuncs.com/sdytai/wk-ui-frontend-1.4 \
  .

# ⚠️ 仓库名是 wk-ui-frontend-1.4（版本进仓库名），不是 wk-ui-frontend-1 的 tag；末尾的 . 是构建上下文，不能漏
# ⚠️ build/push 中途不许 Ctrl+C——中断会让 tag 掉成 <none>，之后 compose up 会去私库拉旧镜像

# 判据 ①：镜像内文件系统完整（entrypoint 脚本 + logo + busybox 都在；
# 只查 entrypoint/logo 不够——空壳镜像里这些 COPY 层元数据也在但内容全空，
# 2026-11-30 踩过：docker export 只剩 12 条、/bin/sh 不存在）
docker run --rm --entrypoint /bin/sh registry.cn-hangzhou.aliyuncs.com/sdytai/wk-ui-frontend-1.4:latest \
  -c 'ls -l /bin/sh /bin/busybox /docker-entrypoint.sh /usr/share/nginx/html/cubeai-logo.png && echo IMAGE_OK'

# 判据 ②：ENTRYPOINT 干净，必须输出 ["\/docker-entrypoint.sh"]（引号后紧跟斜杠，无空格）
docker inspect --format '{{json .Config.Entrypoint}}' registry.cn-hangzhou.aliyuncs.com/sdytai/wk-ui-frontend-1.4

# 判据 ③：记下本地镜像 ID（用于 ④ 对照）
docker images --format '{{.ID}}' registry.cn-hangzhou.aliyuncs.com/sdytai/wk-ui-frontend-1.4:latest

# 完整跑完 push（不许中断；全部 Layer already exists = 没有新构建，要警惕）
docker push registry.cn-hangzhou.aliyuncs.com/sdytai/wk-ui-frontend-1.4

cd /root/weknora/WeKnora
docker compose up -d frontend

# 判据 ④：容器实际用的镜像 ID 必须与 ③ 一致（不一致 = compose 拉了私库旧镜像）
docker inspect WeKnora-frontend --format '{{.Image}}'
```

### 步骤 6：校验 sso.html（改动 13 后镜像自带，通常无需手工部署）

```bash
curl -s http://172.22.1.39/sso.html | grep -c cube-knowledge-bases   # 必须 ≥1
# 为 0 时才用 docker cp 兜底（源就是仓库文件 frontend/public/sso.html）：
# docker cp /root/weknora/WeKnora/frontend/public/sso.html WeKnora-frontend:/usr/share/nginx/html/sso.html
```

### 步骤 7：跑第 5 节检查清单，全部通过才算升级完成。

---

## 5. 升级后验证清单（19 条全绿）

```bash
cd /root/weknora/WeKnora

# 1) 路由存在
grep -n "cube-knowledge-bases/:kbId" frontend/src/router/index.ts

# 2) 路由 name 存在（全部二开的开关）
grep -n "cubeKnowledgeBaseDetail" frontend/src/router/index.ts

# 3) 侧栏与欢迎引导条件隐藏
grep -n "isCubeKnowledgePage" frontend/src/views/platform/index.vue

# 4) KnowledgeBase 开关存在
grep -n "const isCubePage" frontend/src/views/knowledge/KnowledgeBase.vue

# 5) 默认 graph + gallery 回退
grep -n "isCubePage.value ? 'graph'" frontend/src/views/knowledge/KnowledgeBase.vue

# 6) SPA 复用保护
grep -n "watch(isCubePage" frontend/src/views/knowledge/KnowledgeBase.vue

# 7) 画廊 / 面包屑 / 设置 / 引导隐藏（应有 5 处输出）
grep -n "if (!isCubePage\|!isCubePage\"" frontend/src/views/knowledge/KnowledgeBase.vue

# 8) 品牌化：页签标题 + logo 常量（4 行 = 2 常量 × 定义/使用）
grep -c "CUBE_PAGE_TITLE\|CUBE_LOGO_URL" frontend/src/views/knowledge/KnowledgeBase.vue   # 4

# 9) logo 资源文件在仓库（1503 字节，32×32）
ls -l frontend/public/cubeai-logo.png

# 10) 镜像里确实打进了新路由 + logo
docker exec WeKnora-frontend sh -c 'grep -rl "cube-knowledge-bases" /usr/share/nginx/html 2>/dev/null | head -3'
docker exec WeKnora-frontend sh -c 'ls -l /usr/share/nginx/html/cubeai-logo.png'

# 11) 门禁路由 + 守卫存在
grep -n 'path: "/gate"' frontend/src/router/index.ts
grep -n "hasPendingOIDCCallback" frontend/src/router/index.ts   # SSO 放行优先，必须在守卫拦截之前
grep -n "CUBE_GATE_SHA256" frontend/docker-entrypoint.sh

# 12) logout 清门禁标记（改动 14）+ sso.html 已固化（改动 13）
grep -n "cubeGateOk" frontend/src/stores/auth.ts
grep -c "cube-knowledge-bases" frontend/public/sso.html

# 13) 移动菜单隐藏（改动 17）：开关 + 两处透传 + 两个使用点（合计应有 8 行）
grep -c "hideMoveActions" frontend/src/views/knowledge/components/DocumentActionMenu.vue \
  frontend/src/views/knowledge/components/DocumentListView.vue \
  frontend/src/views/knowledge/components/DocumentCardView.vue \
  frontend/src/views/knowledge/KnowledgeBase.vue

# 14) ✨ 按钮隐藏（改动 18）：模块状态 + 三个使用点 + WikiBrowser prop
grep -c "cubePageActive" frontend/src/utils/cubePageState.ts \
  frontend/src/components/doc-content.vue \
  frontend/src/components/manual-knowledge-editor.vue \
  frontend/src/views/knowledge/KnowledgeBase.vue
grep -n "hideAssistantActions" frontend/src/views/knowledge/wiki/WikiBrowser.vue

# 15) 仅图谱入口 + 完整版入口路由（改动 19/20）
grep -n "knowledge-bases-cube/:kbId" frontend/src/router/index.ts
grep -n "knowledgeBasesCubeDetail" frontend/src/router/index.ts
grep -c "cubeGraphOnly" frontend/src/views/knowledge/KnowledgeBase.vue   # 当前 6 处（定义/initTab/watch×1/页签过滤/title-row v-if 等）

# 16) 布局最终调整（改动 20）：title-row 隐藏 + tooltip 两入口禁用 + logo 条件
grep -n 'document-title-row" v-if="!cubeGraphOnly"' frontend/src/views/knowledge/KnowledgeBase.vue
grep -n ':disabled="isCubePage"' frontend/src/views/knowledge/KnowledgeBase.vue
grep -n 'img v-if="isCubePage" :src="CUBE_LOGO_URL"' frontend/src/views/knowledge/KnowledgeBase.vue

# 17) 隐藏知识库描述行（改动 21）
grep -n 'class="document-subtitle">{{ kbInfo.description' frontend/src/views/knowledge/KnowledgeBase.vue
```

# 18) 手工知识 content 上限 300 万（改动 22，后端）
grep -n "manualContentMaxLength = 3000000" internal/application/service/knowledge.go

# 19) Wiki/图谱搜索框文案（改动 23）
grep -n "searchPlaceholder: '搜索...'" frontend/src/i18n/locales/zh-CN/knowledge.ts

**期望**：1–7 每条都有输出，第 7 条至少 5 行，第 8 条输出 `4`，第 12 条 grep -c 输出 `≥1`，第 13 条四个文件各 ≥1，第 14 条 `cubePageActive` 四处合计 ≥7 且 WikiBrowser 有输出，第 15 条路由两条都有输出且 `cubeGraphOnly` ≥4，第 16 条三条都有输出，第 17 条有输出且含 `!isCubePage`，第 18、19 条各 1 行。任何一条无输出 = 二开丢失，回到步骤 4。

### 端到端验证

用**无痕窗口**打开：

```
http://127.0.0.1:5050/?kb=你的知识库名称
```

必须直接落到 cube 详情页的图谱页签，且左侧无导航、顶部无面包屑、无设置按钮、无欢迎引导。

**门禁 / SSO 四项（2026-11-20 晚起必测）**：

1. 直接访问 `/login` → 应被拦到 `/gate`，输密码回车 → 进 `/login`；
2. 登录 → 注销 → 应回到 `/gate`（B 方案，改动 14）；
3. 走 SSO（5050 选知识库）→ 直达 cube 图谱页，**全程不碰门禁**（OIDC 回跳放行 + sso.html 直注入，均不过 logout）；
4. 浏览器强刷（Ctrl+F5）确认新 logo 和 favicon 生效。

---

## 6. 已知坑（都踩过，升级时别重复排查）

| 现象 | 根因 | 处理 |
|---|---|---|
| 跳到 `/login` | 前端镜像还是旧代码，没有 cube 路由 | 重新 build + `--no-build --force-recreate`，确认容器内 `main-*.js` 含 `cube-knowledge-bases` |
| 跳到 `/login` | `sso.html` 丢失（改动 13 前只在容器里，重建即丢；现已固化进镜像） | 先确认镜像为最新构建（`docker exec WeKnora-frontend ls -l /usr/share/nginx/html/sso.html`）；没有才按 3.2 `docker cp` 兜底 |
| 容器起不来，报 `" /docker-entrypoint.sh"` | 服务器上 Dockerfile 带前导空格 | 按 3.3 用 `od` 判断 + chr() 修复；**不要相信 `cat -A` 的显示** |
| 修好镜像后远端仍是坏的 | `docker compose up` 触发重新 build 覆盖了 commit 修好的镜像 | 启动用 `up -d --no-build --force-recreate` |
| `docker inspect` 显示带空格但文件是对的 | 用了 `docker compose images -q frontend \| head -1` 查到旧镜像 ID | 用完整镜像名查：`docker inspect ... registry.cn-hangzhou.aliyuncs.com/sdytai/wk-ui-frontend-1.4` |
| `docker compose ps -q frontend` 报 `yaml: line 7` | 在 Flask 目录（`weknora`）而非项目目录（`WeKnora`）执行 | 用容器名 `WeKnora-frontend` 代替，或 `cd /root/weknora/WeKnora` |
| Flask 后 302 成功但仍跳 `/login` | 302 说明后端正常，问题一定在浏览器端（跳板页 / 前端镜像） | 不要改 `WK_BASE`，先查镜像和 sso.html |
| cube 页点文档页签后 SPA 跳转仍停在文档 | `watch(isCubePage)` 被删 | 恢复改动 3 |
| cube 页显示空白 | `?tab=gallery` 但画廊 tab 已隐藏 | 改动 2 的 gallery 回退逻辑不能删 |
| 容器报 `exec "/docker-entrypoint.sh": stat ... no such file`（引号后**无**空格） | 本地 tag 丢失（push/build 中途 ^C 掉成 `<none>`）或 rmi 后未 build 就 `compose up`，compose 从私库拉了坏镜像 | 四步判据链（步骤 5）：① `docker run --rm --entrypoint /bin/sh <镜像> -c 'ls -l /docker-entrypoint.sh'`；② push 完整跑完；③ 记本地镜像 ID；④ up 后 `docker inspect WeKnora-frontend --format '{{.Image}}'` 对照。都不对则 prune + restart docker + `--no-cache` 重建 |
| 裸 `git pull` 拉进官方代码 / 要求配 git 身份 | 服务器仓库有两个 remote：`origin` = 腾讯官方 `Tencent/WeKnora`，`github` = fork `goactiongo/WeKnora`；裸 pull 走 origin | 一次性 `git branch --set-upstream-to=github/main main`，之后 pull 只走 fork；红线第 9 条 |
| Ubuntu pull 报 `unable to auto-detect email address` | 服务器 git 没配身份 | `git config user.name "goactiongo"` + `git config user.email "goactiongo@users.noreply.github.com"`（已配过则忽略） |
| 升级 `git pull` 被 `docker-compose.yml` 阻止 | ① 服务器上有未提交的本地改动；② 文件被打了 **skip-worktree** 标记（11-20 实际踩坑：`pull`/`checkout`/`reset --hard` 全被挡，报 "Entry not uptodate" 或 "pathspec 不匹配"） | 先 `git ls-files -v docker-compose.yml` 查标记（首字母 `S`=skip-worktree），有则 `git update-index --no-skip-worktree docker-compose.yml` 解除；然后 `git fetch github main && git reset --hard FETCH_HEAD`（compose 生产配置已入仓库，见第 8 节，无需本地维护） |
| 新构建镜像"空壳"：`docker run` 报 `stat /bin/sh: no such file`（引号后无空格），`docker export` 根文件系统只剩 dev/etc/proc/sys 十几条 | **镜像加速器污染**：`--pull` 强制重新拉 digest 固定的基础镜像（`nginx:1.30.3-alpine@sha256:0d3b...`）时，第三方加速器（daocloud/1ms.run/rat.dev）返回了空/坏层——镜像元数据（history、层数）正常但内容全空 | **不要改 Dockerfile**（digest 是刻意固定的）。修复：① 去掉 `daemon.json` 的 `registry-mirrors` → `systemctl restart docker` → 直接 `docker pull` 基础镜像验证 `/bin/sh` 在 → `docker builder prune -f` → 带 `--pull --no-cache` 重建；② 若本地缓存的基础层完好，可先试**不带 `--pull`** 的重建（最快） |

---

## 7. 不能做的事（红线）

1. ❌ 不要删除 `isCubePage` / `isCubeKnowledgePage` 这两个 computed，它们是所有隐藏逻辑的唯一开关。
2. ❌ 不要把 cube 路由的 `name` 改成别的名字。
3. ❌ 不要删除 `watch(isCubePage)`（看起来多余，实为 SPA 复用必需）。
4. ❌ 不要在 cube 页恢复 `gallery` 页签（数据链路没接，会白屏）。
5. ❌ 不要用服务器本地的 `frontend/Dockerfile` 覆盖仓库版本（服务器那份曾被改坏）。
6. ❌ 不要在服务器上对 `docker-compose.yml` 做未提交的本地改动，也不要给它打 `skip-worktree`/`assume-unchanged` 标记——生产配置已随仓库统一管理（commit `cf11ff65e` + `cf57b5ae1`），改动 compose 一律走本地改 → commit → push → 服务器 pull。
7. ⚠️ `git reset --hard` 的边界：**有未提交的二开源码改动时禁用**（会抹掉）；但同步 fork 远程时可用 `git fetch github main && git reset --hard FETCH_HEAD`（二开已全部入仓库，远程即最新真相）。
8. ❌ 不要因为"看起来没用"就删掉 `sso.html` —— 它是 SSO 跳转链的唯一落地点，且已固化在 `frontend/public/`（改动 13）。
9. ❌ **不要裸敲 `git pull`**（服务器 origin 指向腾讯官方仓库）——已把 main 的 upstream 改为 `github/main`（fork），pull 前可 `git remote -v` 确认。
10. ❌ build / push 中途不许 Ctrl+C：中断会让镜像 tag 掉成 `<none>`，之后 `compose up` 会从私库拉到旧/坏镜像，ENTRYPOINT "文件不存在" 报错就是这么复发的。
11. ❌ `docker rmi` 之后必须先重新 build 再 `compose up`——rmi 后本地无镜像，compose up 等于从私库 pull，私库内容决定成败。
12. ❌ 不要删除 `cubeGraphOnly` computed 和两个 SPA 复用 watch（改动 3/3b）——仅图谱入口的页签收敛与强制落图谱依赖它们，删掉会渲染出不存在页签的内容。
13. ❌ 不要把 `utils/cubePageState.ts` 的模块状态"重构"回 provide/inject——`manual-knowledge-editor` 由 App.vue 全局挂载，不在 KnowledgeBase 子树内，inject 收不到。
14. ❌ 构建镜像遇到基础镜像拉取异常时，**不要改 Dockerfile 里的 nginx digest** 来"绕过"——那是老内核 seccomp 兼容性刻意固定的；要修的是拉取通道（加速器），见第 6 节末行与第 8 节。

---

## 8. compose 与镜像管理（2026-11-20 新增）

**原则：服务器上不再手工维护任何仓库文件，一切以 fork 仓库为准。**

| 项 | 现状 |
|---|---|
| `docker-compose.yml` | 生产配置已入仓库：commit `cf11ff65e`（NEO4J_ENABLE=true / MinIO 控制台跳转 / MCP 项）+ `cf57b5ae1`（frontend 镜像名） |
| 前端镜像 | `registry.cn-hangzhou.aliyuncs.com/sdytai/wk-ui-frontend-1.4`（版本进**仓库名**，无冒号 tag，latest 隐含） |
| 镜像版本演进 | `wk-ui-frontend` → `wk-ui-frontend-1` → `wk-ui-frontend-1.1` → `wk-ui-frontend-1.2`（sso.html 复用登录态）→ `wk-ui-frontend-1.4`（**当前**，2026-11-30 cube 页面收敛 + 完整版入口后升版）；换版本 = 改仓库名后缀 + 同步改 compose，**不要用冒号 tag 表达版本** |
| 升级后同步方式 | 本地改 → commit → push github → 服务器 `git fetch github main && git reset --hard FETCH_HEAD` → 重建镜像 |
| 2026-11-20 品牌化 | commit `498ef0968`：cube 页页签标题 CubeAI（改动 9）+ 品牌 logo `public/cubeai-logo.png`（改动 10，32×32，源 `cube-ai.ico`） |
| 2026-11-20 晚间提交链 | `b83d23b8c` favicon → `59f446476` compose 11 镜像全量私库化 → `3069b9a1b` 门禁 /gate → `f0198dbaa` 门禁放行 SSO 回跳 → `cc3a8cb78` sso.html 固化 → `b7949e244` 注销清门禁标记（B 方案）→ `50f22b460` compose 显式 entrypoint 覆盖 → `651c7694b` sso.html 复用登录态 |
| 2026-11-30 提交链 | `acd339a8a` 隐藏 cube 页移动菜单项与全部 ✨ 按钮 → `a88192012` 仅图谱页签 + 新增 `/platform/knowledge-bases-cube/:kbId` 完整版入口（三页签）→ `656c17cc2` 完整版默认图谱 → `3fb28e89e` 本文档首次入库 → `f3497f7b1` 页签提示/logo 初调 → `69a8c22e4` 两入口布局最终调整（旧入口全隐藏腾空间、完整版三页签+logo、两入口禁用悬浮提示）→ `cecf7e0ab` cube 页隐藏知识库描述行（cube-dataset:xxx）；配套镜像升版 `wk-ui-frontend-1.4` |
| 2026-12-04 提交链 | `9d21bb945` 手工知识 content 上限 200000 → 3000000（**二开首次动后端**，`internal/application/service/knowledge.go`）+ Wiki/图谱页签搜索框占位文案改为「搜索...」（全局 i18n `zh-CN/knowledge.ts`）；`x-agent-max-bytes` 注解未改（Agent 未用该工具）；需重建**后端**镜像才生效 |
| 2026-11-30 镜像故障 | `docker build --pull` 经第三方加速器拉 digest 固定的 nginx alpine 基础层得到空壳镜像（根文件系统仅 12 条、无 `/bin/sh`）；正解是绕开加速器/清 buildkit 缓存重建，不要改 Dockerfile。判据见步骤 5 判据①与第 6 节 |
| 2026-11-20 晚间 Git 修正 | 服务器 main 的 upstream 已从 `origin/main`（腾讯官方）改为 `github/main`（fork `goactiongo/WeKnora`）；裸 `git pull` 从此只拉 fork。服务器已配 git 身份 |
| 排障教训 | 服务器 compose 曾被打 skip-worktree 标记（`git ls-files -v` 首字母 `S`），导致 pull/checkout/reset 全被挡；解法 `git update-index --no-skip-worktree` |
| 排障教训（晚） | ENTRYPOINT "文件不存在" 的复发机制 = 坏镜像/坏私库内容被复用（tag 丢失或 rmi 后 compose 拉私库）；判据链见步骤 5，已写入 SOP |

---

## 附录 A：完整 patch（git 历史丢失时用于手工恢复）

> ⚠️ 本附录是**基线期（改动 1–8）**的 patch 快照。2026-11-20 晚之后的提交（门禁 / sso / 注销 / entrypoint / 移动菜单与 ✨ 隐藏 / 仅图谱页签与完整版入口）内容较长未内联，
> 恢复方式统一为：步骤 1 备份的 `cube-<commit>.patch`（`git show` 产出）→ `git apply --3way`，或直接 `git cherry-pick`。

```diff
diff --git a/frontend/src/router/index.ts b/frontend/src/router/index.ts
@@ -121,6 +121,13 @@ const router = createRouter({
           component: () => import("../views/knowledge/KnowledgeBase.vue"),
           meta: { requiresInit: true, requiresAuth: true }
         },
+        {
+          // Cube 二开：独立知识库详情页（无侧栏/面包屑/画廊/设置，默认图谱 tab）
+          path: "cube-knowledge-bases/:kbId",
+          name: "cubeKnowledgeBaseDetail",
+          component: () => import("../views/knowledge/KnowledgeBase.vue"),
+          meta: { requiresInit: true, requiresAuth: true }
+        },
         {
           path: "knowledge-search",
           // 旧路径保留为重定向，打开全局命令面板（⌘K），带上可选的 q 参数
diff --git a/frontend/src/views/knowledge/KnowledgeBase.vue b/frontend/src/views/knowledge/KnowledgeBase.vue
@@ -90,6 +90,8 @@ import { useAssistantPageContext } from '@/composables/useAssistantPageContext';
 import type { ParserEngineInfo } from '@/api/system';
 const route = useRoute();
 const { t } = useI18n();
+// Cube 二开：独立详情页（/platform/cube-knowledge-bases/:kbId）
+const isCubePage = computed(() => route.name === 'cubeKnowledgeBaseDetail');
 const kbId = computed(() => (route.params as any).kbId as string || '');
 const kbInfo = ref<any>(null);
 const uploadSourceRef = ref<InstanceType<typeof KbUploadSourceDropdown> | null>(null);
@@ -99,9 +101,21 @@ const isFAQ = computed(() => (kbInfo.value?.type || '') === 'faq');
 const isWiki = computed(() => !!kbInfo.value?.indexing_strategy?.wiki_enabled);
 const validTabs = ['documents', 'wiki', 'graph', 'gallery'] as const
 type KbTab = typeof validTabs[number]
-const initTab = validTabs.includes(route.query.tab as any) ? (route.query.tab as KbTab) : 'documents'
+// Cube 二开：独立详情页默认进入图谱 tab；显式 ?tab= 仍可覆盖（gallery 除外，避免隐藏页签导致白屏）
+const initTabRaw = validTabs.includes(route.query.tab as any)
+  ? (route.query.tab as KbTab)
+  : (isCubePage.value ? 'graph' : 'documents')
+const initTab: KbTab = isCubePage.value && initTabRaw === 'gallery' ? 'graph' : initTabRaw
 const activeKbTab = ref<KbTab>(initTab);
 
+// Cube 二开：同一 SPA 内从原详情页切到 cube 页时组件会被复用，initTab 不会重算；
+// 这里确保进入 cube 页时落到图谱（若已显式选择 wiki/graph 则保留）
+watch(isCubePage, (val) => {
+  if (val && activeKbTab.value !== 'wiki' && activeKbTab.value !== 'graph') {
+    activeKbTab.value = 'graph'
+  }
+});
+
 // Wiki 状态用于面包屑上的索引中指示。父组件自行拉取，避免依赖 WikiBrowser 挂载状态
 // （用户切到"文档" tab 时 WikiBrowser 会卸载，这里仍需持续反映后台索引进度）。
 const wikiStatus = ref<{ pendingTasks: number; isActive: boolean; pendingIssues: number }>({
@@ -129,7 +143,10 @@ const kbViewTabs = computed(() => {
       { key: 'graph', icon: 'relation', label: t(`${w}.tabGraph`), tip: indexing ? wikiIndexingTip.value : t(`${w}.tabGraphTip`), indexing },
     )
   }
-  tabs.push({ key: 'gallery', icon: 'image', label: t(`${w}.tabGallery`), tip: t(`${w}.tabGalleryTip`) })
+  // Cube 二开：独立详情页不展示"画廊"页签
+  if (!isCubePage.value) {
+    tabs.push({ key: 'gallery', icon: 'image', label: t(`${w}.tabGallery`), tip: t(`${w}.tabGalleryTip`) })
+  }
   return tabs
 })
 const shownKbTab = computed<KbTab>(() =>
@@ -2470,31 +2487,34 @@ const handleKBEditorSuccess = (kbIdValue: string) => {
         <div class="document-header-title">
           <div class="document-title-row">
             <h2 class="document-breadcrumb">
-              <button type="button" class="breadcrumb-link" @click="handleNavigateToKbList">
-                {{ $t('menu.knowledgeBase') }}
-              </button>
-              <t-icon name="chevron-right" class="breadcrumb-separator" />
-              <KBSwitcherDropdown v-if="knowledgeList.length" :kb-list="knowledgeList" :current-kb-id="kbId"
-                @select="(id) => handleKnowledgeDropdownSelect({ value: id })">
-                <button type="button" class="breadcrumb-link dropdown" :disabled="!kbId">
+              <!-- Cube 二开：隐藏面包屑（知识库列表/切换入口），仅保留 tab 切换 -->
+              <template v-if="!isCubePage">
+                <button type="button" class="breadcrumb-link" @click="handleNavigateToKbList">
+                  {{ $t('menu.knowledgeBase') }}
+                </button>
+                <t-icon name="chevron-right" class="breadcrumb-separator" />
+                <KBSwitcherDropdown v-if="knowledgeList.length" :kb-list="knowledgeList" :current-kb-id="kbId"
+                  @select="(id) => handleKnowledgeDropdownSelect({ value: id })">
+                  <button type="button" class="breadcrumb-link dropdown" :disabled="!kbId">
+                    <template v-if="!kbInfo">
+                      <t-skeleton animation="gradient" :row-col="[{ width: '120px', height: '20px' }]" />
+                    </template>
+                    <template v-else>
+                      <span>{{ kbInfo.name }}</span>
+                      <t-icon name="chevron-down" />
+                    </template>
+                  </button>
+                </KBSwitcherDropdown>
+                <button v-else type="button" class="breadcrumb-link" :disabled="!kbId" @click="handleNavigateToCurrentKB">
                   <template v-if="!kbInfo">
                     <t-skeleton animation="gradient" :row-col="[{ width: '120px', height: '20px' }]" />
                   </template>
                   <template v-else>
-                    <span>{{ kbInfo.name }}</span>
-                    <t-icon name="chevron-down" />
+                    {{ kbInfo.name }}
                   </template>
                 </button>
-              </KBSwitcherDropdown>
-              <button v-else type="button" class="breadcrumb-link" :disabled="!kbId" @click="handleNavigateToCurrentKB">
-                <template v-if="!kbInfo">
-                  <t-skeleton animation="gradient" :row-col="[{ width: '120px', height: '20px' }]" />
-                </template>
-                <template v-else>
-                  {{ kbInfo.name }}
-                </template>
-              </button>
-              <t-icon name="chevron-right" class="breadcrumb-separator" />
+                <t-icon name="chevron-right" class="breadcrumb-separator" />
+              </template>
               <div class="kb-view-tabs" role="tablist" :aria-label="$t('knowledgeEditor.wikiBrowser.viewTabs')">
                 <t-tooltip v-for="tab in kbViewTabs" :key="tab.key" :content="tab.tip" placement="bottom">
                   <button type="button" role="tab" class="kb-view-tab"
@@ -2507,8 +2527,8 @@ const handleKBEditorSuccess = (kbIdValue: string) => {
                 </t-tooltip>
               </div>
             </h2>
-            <!-- 标题行右侧的动作锚点：聚拢"信息"和"设置"两个圆形按钮。 -->
-            <div class="kb-title-actions">
+            <!-- 标题行右侧的动作锚点：聚拢"信息"和"设置"两个圆形按钮。Cube 详情页隐藏。 -->
+            <div class="kb-title-actions" v-if="!isCubePage">
               <KBInfoPopover v-if="kbInfo && !authStore.isLiteMode" :kb-info="kbInfo"
                 :supported-file-types="[...supportedFileTypes]" />
               <t-tooltip v-if="canManage" :content="$t('knowledgeBase.settings')" placement="top">
@@ -2542,8 +2562,8 @@ const handleKBEditorSuccess = (kbIdValue: string) => {
           @view-graph="onViewWikiInGraph" />
       </div>
 
-      <!-- Image Gallery (4th tab) -->
-      <ImageGallery v-if="activeKbTab === 'gallery' && kbId" :knowledge-base-id="kbId" :can-edit="canEdit" @open-source-doc="openSourceDoc" />
+      <!-- Image Gallery (4th tab) — Cube 详情页强制不渲染 -->
+      <ImageGallery v-if="activeKbTab === 'gallery' && kbId && !isCubePage" :knowledge-base-id="kbId" :can-edit="canEdit" @open-source-doc="openSourceDoc" />
 
       <!-- wiki/graph tabs only exist on wiki KBs; a stale tab (?tab= or one
            carried over from a previous KB) falls back to documents. -->
@@ -2847,7 +2867,7 @@ const handleKBEditorSuccess = (kbIdValue: string) => {
     :kb-id="uiStore.currentKBId || undefined" :initial-type="uiStore.kbEditorType"
     @update:visible="(val) => val ? null : uiStore.closeKBEditor()" @success="handleKBEditorSuccess" />
 
-  <ContextualGuide tour="kbDetail" :when="showKbDetailContextualGuide" />
+  <ContextualGuide tour="kbDetail" :when="showKbDetailContextualGuide && !isCubePage" />
 
   <!-- 批量打标签弹窗 -->
   <BatchTagDialog @tags-changed="onTagCatalogChanged" :visible="batchTagDialogVisible"
diff --git a/frontend/src/views/platform/index.vue b/frontend/src/views/platform/index.vue
@@ -1,6 +1,6 @@
 <template>
     <div class="main" ref="dropzone" :style="{ '--sidebar-width': `${uiStore.sidebarDisplayWidth}px` }">
-        <Menu></Menu>
+        <Menu v-if="!isCubeKnowledgePage"></Menu>
         <div v-if="isRouterAlive" class="platform-route-outlet">
             <RouterView />
         </div>
@@ -19,12 +19,13 @@
         <!-- 知识库文件上传进度浮层：上传队列放在 store 里，切换页面不中断 -->
         <UploadTasksPanel />
         <!-- 带遮罩层的新手引导：首次进入自动开启，可从用户菜单顶部昵称旁帮助按钮重新打开 -->
-        <NewUserGuide />
+        <!-- Cube 独立详情页不弹欢迎/新手引导 -->
+        <NewUserGuide v-if="!isCubeKnowledgePage" />
     </div>
 </template>
 <script setup lang="ts">
 import Menu from '@/components/menu.vue'
-import { ref, onMounted, onUnmounted, nextTick, provide, watch } from 'vue';
+import { ref, computed, onMounted, onUnmounted, nextTick, provide, watch } from 'vue';
 import { useRoute, useRouter } from 'vue-router'
 import UploadMask from '@/components/upload-mask.vue'
 import Settings from '@/views/settings/Settings.vue'
@@ -49,6 +50,9 @@ const uiStore = useUIStore();
 let ismask = ref(false)
 const { t } = useI18n();
 
+// Cube 二开：独立知识库详情页隐藏左侧导航与新手引导（欢迎页）
+const isCubeKnowledgePage = computed(() => route.name === 'cubeKnowledgeBaseDetail');
+
 const isRouterAlive = ref(true)
 const reloadApp = () => {
     isRouterAlive.value = false
```

> 恢复方式：把上面整块存为 `cube.patch`，在官方新版本上执行 `git apply --3way cube.patch`，冲突时手工解决。

---

## 附录 B：跳板页 sso.html 完整代码

> ⭐ **2026-11-20 起已固化为仓库文件 `frontend/public/sso.html`**：随 Dockerfile `COPY . .` + Vite public 进镜像
> `dist` 根，构建即自带，**不再需要手工 docker cp**。此前它只存在于容器里，前端容器一重建（如 11-20 17:08
> 重建 frontend）就消失 → Flask 302 到 /sso.html 404 → SPA 兜底 → 路由守卫踢到 /login，5050 端 SSO 断链。
> 附录 B 下方的 HTML 即仓库文件内容，升级官方版本后若 sso 逻辑有变，同步改 `frontend/public/sso.html` 即可。

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>单点登录跳转中…</title>
  <style>
    body { font-family: -apple-system, "PingFang SC", "Microsoft YaHei", sans-serif;
           display: flex; align-items: center; justify-content: center;
           height: 100vh; margin: 0; color: #333; background: #f5f7fa; }
    #msg { font-size: 16px; }
  </style>
</head>
<body>
  <p id="msg">正在登录，请稍候…</p>
  <script>
    (async function () {
      const $msg = document.getElementById('msg');
      function fail(text) {
        $msg.textContent = text;
        setTimeout(function () { location.href = '/login'; }, 1800);
      }
      try {
        // 参数放在 hash（# 之后）：不会随 HTTP 请求发给服务器，比 query 安全
        var params = new URLSearchParams(location.hash.slice(1));
        var token = params.get('token');
        var refresh = params.get('refresh');
        var kb = params.get('kb');
        var tab = params.get('tab') || 'graph';
        var tenantId = params.get('tenantId');
        if (!token || !kb) { fail('缺少 token 或知识库参数'); return; }

        function gotoKb() {
          history.replaceState(null, '', '/sso.html');
          if (tab !== 'graph' && tab !== 'wiki') tab = 'graph';
          location.href = '/platform/cube-knowledge-bases/' + encodeURIComponent(kb) + '?tab=' + tab;
        }

        // ① 复用已有登录态（2026-11-20 晚优化，改动 16）：localStorage 已有 token 且
        //    /auth/me 校验通过 → 直接跳转、不写新 token。多标签/多次点击不同知识库不再
        //    互相覆盖 token；任何异常都回退到 ② 的新 token 流程。带 tenantId 时不复用。
        if (!tenantId) {
          var existing = null;
          try { existing = localStorage.getItem('weknora_token'); } catch (e) { existing = null; }
          if (existing) {
            var reuseOk = false;
            try {
              var reuseRes = await fetch('/api/v1/auth/me', {
                headers: { 'Authorization': 'Bearer ' + existing, 'Content-Type': 'application/json' }
              });
              var reuseMe = await reuseRes.json();
              reuseOk = !!(reuseRes.ok && reuseMe && reuseMe.success && reuseMe.data && reuseMe.data.user);
            } catch (e) { reuseOk = false; }
            if (reuseOk) {
              $msg.textContent = '正在打开知识库…';
              gotoKb();
              return;
            }
          }
        }

        // ② 没有可复用登录态：写入新 token 并校验
        localStorage.setItem('weknora_token', token);
        if (refresh) localStorage.setItem('weknora_refresh_token', refresh);
        var meRes = await fetch('/api/v1/auth/me', {
          headers: { 'Authorization': 'Bearer ' + token, 'Content-Type': 'application/json' }
        });
        var me = await meRes.json();
        if (!me.success || !me.data || !me.data.user) { fail('登录态无效，请重新登录'); return; }
        var user = me.data.user;
        var tenant = me.data.tenant;
        var memberships = me.data.memberships || [];
        localStorage.setItem('weknora_user', JSON.stringify(user));
        if (tenant) {
          localStorage.setItem('weknora_tenant', JSON.stringify({
            id: String(tenant.id), name: tenant.name || '',
            owner_id: tenant.owner_id || user.id || '',
            description: tenant.description || '', status: tenant.status || 'active',
            business: tenant.business || '', storage_quota: tenant.storage_quota || 0,
            storage_used: tenant.storage_used || 0,
            created_at: tenant.created_at || new Date().toISOString(),
            updated_at: tenant.updated_at || new Date().toISOString()
          }));
        }
        localStorage.setItem('weknora_memberships', JSON.stringify(memberships));
        $msg.textContent = '登录成功，正在打开知识库…';
        gotoKb();
      } catch (e) {
        fail('登录失败：' + (e && e.message ? e.message : String(e)));
      }
    })();
  </script>
</body>
</html>
```

**部署位置**：`WeKnora-frontend:/usr/share/nginx/html/sso.html`
**本地副本**：`C:\Users\sdytz\Desktop\weknora-sso.html`

---

## 附录 C：关键路径与参数速查

| 项 | 值 |
|---|---|
| 本地仓库 | `D:\ai-dev\weknora\WeKnora` |
| 服务器仓库 | `/root/weknora/WeKnora` |
| Flask 发起端 | `C:\Users\sdytz\Desktop\weknora-sso-flask\`（服务器 `/root/weknora/`） |
| Flask 端口 | `5050` |
| WeKnora 对外地址 | `http://172.22.1.39`（域名 `https://weknora.weigaogroup.com:4433`） |
| 前端容器名 | `WeKnora-frontend` |
| 前端镜像 | `registry.cn-hangzhou.aliyuncs.com/sdytai/wk-ui-frontend-1.4`（latest 隐含） |
| 登录账号 | `24126172@qq.com`（凭据只在 Flask 服务端） |
| 直达链接 | `http://127.0.0.1:5050/?kb=知识库名称&tab=graph` |
| localStorage keys | `weknora_token` / `weknora_refresh_token` / `weknora_user` / `weknora_tenant` / `weknora_memberships` |
| 门禁密码变量 | compose `CUBE_JBGSN`（占位 `cubeai-gate-2026`，**部署前改实际值**）；容器内只落 SHA-256（`config.js` 的 `CUBE_GATE_SHA256`），原始密码不出容器 |
| 门禁 sessionStorage 标记 | `cubeGateOk=1`（按标签页生效；logout 清除，sso.html 直注入不经过 logout） |
| 服务器 git remote | `github` = fork `goactiongo/WeKnora`（日常 pull/push 用这个）；`origin` = 官方 `Tencent/WeKnora`（**不要裸 pull**，upstream 已指向 github/main） |
