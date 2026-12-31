# Live Component 包格式（`.live`）

```text
Live Component Package Format (.live)
Specification Version 1.0.0
Status: Draft
Date: 2026-12-25
```

## Abstract

本文定义 Live Component 包格式 `.live`。一个 `.live` 包描述一个可独立分发、加载、预览和嵌入的 Live Component：包含清单 `manifest.json`、入口与子组件 JSX、本地依赖、样式、包内静态资源，以及 remote、组件域、工具库和参数声明。运行时按清单编译 JSX 表达式并渲染；子组件在加载完成后由父级以标签直接使用。源码通过内置 `assets` 读取静态资源。

## Status of This Document

本文是 Live Component 包格式 1.0.0 的草案规格。实现 MUST 以本文字段与算法为准。

## 1. 规范性用语

本文中的 MUST、MUST NOT、SHOULD、SHOULD NOT、MAY 按 RFC 2119 解释。

| 用语 | 含义 |
| --- | --- |
| 包 / Package | 一个 `.live` 单元，ZIP 或等价解压树 |
| 清单 / Manifest | 包根目录下的 `manifest.json` |
| 组件定义 / Component Definition | 与入口同构的一组字段，见第 6 节 |
| 根组件 | 清单根上的组件定义 |
| 子组件 | `components` 中的嵌套组件定义 |
| 组件域 / Scope | `scope` 声明的远程模块映射 |
| 入口表达式 | `entry` 文件中的 JSX 表达式，由运行时包成 `render(...)` |
| 静态资源 / Static Asset | 包内不被清单声明、供源码和样式读取的文件，见第 3.5 节 |

## 2. 目标与非目标

### 2.1 目标

1. 用单一 `.live` 包携带组件身份、版本、源码、样式、静态资源与运行依赖。
2. 入口与每个子组件使用同一套定义格式。
3. 远程组件域、本地子组件、本地工具依赖、工具库分别声明。
4. 子组件加载完成后，父级入口 MUST 能以标签直接使用，无需 `import`。
5. 参数用 JSON Schema 声明，并提供默认值。
6. 样式支持 CSS 与 SCSS。
7. 包内可携带 JSON、文本、SVG 与图片，并由各层源码通过 `assets` 读取。

### 2.2 非目标

1. 本文不定义站点 HTTP API、编辑器 UI、宿主存储协议。
2. 本文不把 `.live` 定义为 npm 包或 Module Federation remote。
3. JSX 文件 MUST NOT 使用 ES `import` / `export` 作为包内模块系统。

## 3. 包格式

### 3.1 扩展名与容器

1. 文件扩展名 MUST 为 `.live`。
2. 分发形态 MUST 为 ZIP。ZIP 魔数 MUST 为 `PK`。
3. 媒体类型为 `application/vnd.kne.live+zip`。
4. 编辑器 MAY 以解压目录编辑；保存与分享 MUST 能还原为 ZIP 包。
5. 解压后的根目录 MUST 包含 `manifest.json`。

### 3.2 推荐目录

```text
UserCard.live
├── manifest.json
├── src/
│   ├── index.jsx
│   ├── utils/format.js
│   └── components/Header/
│       ├── index.jsx
│       ├── formatTitle.js
│       ├── Badge.jsx
│       ├── index.scss
│       ├── badge.scss
│       └── _variables.scss
├── src/assets/
│   └── mark.svg
├── src/data/
│   └── items.json
└── styles/
    ├── index.scss
    └── _variables.scss
```

目录仅为推荐。清单声明的路径以清单为准。静态资源不写入清单，路径见第 3.5 节。

### 3.3 路径规则

清单中所有文件路径：

1. MUST 相对包根。
2. MUST 使用 `/` 作为分隔符。
3. MUST NOT 为绝对路径。
4. MUST NOT 包含 `..` 段。
5. MUST NOT 包含 `\`。
6. MUST 指向包内已存在的文件。
7. 路径比较 MUST 按字节精确匹配。

包内每一个文件路径，包括未写入清单的静态资源，MUST 满足第 1–5、7 条。

### 3.4 格式识别

加载器 MUST 按下列顺序识别输入：

1. 输入为对象且含合法清单结构：按已解析包处理。
2. 输入为二进制且以 `PK` 开头：按 ZIP 包处理，读取根上 `manifest.json`。
3. 输入为含 `manifest.json` 的目录树：按解压包处理。

无法识别时 MUST 失败，MUST NOT 渲染入口。

### 3.5 静态资源

静态资源是包内文件，MUST NOT 写入 `manifest.json`。加载器 MUST 保留包内每一个路径合法的文件，MUST NOT 因为文件未出现在清单中而拒绝加载。

包 MAY 包含下列扩展名的静态资源。其他未写入清单的文件，加载器 MAY 保留，但源码与样式不通过第 7.5 节把它们当作本表资源：

| 扩展名 | 媒体类型 | 存储 |
| --- | --- | --- |
| `.json` | `application/json` | UTF-8 文本 |
| `.svg` | `image/svg+xml` | UTF-8 文本 |
| `.txt` | `text/plain` | UTF-8 文本 |
| `.md` | `text/markdown` | UTF-8 文本 |
| `.png` | `image/png` | 原始字节 |
| `.jpg`、`.jpeg` | `image/jpeg` | 原始字节 |
| `.gif` | `image/gif` | 原始字节 |
| `.webp` | `image/webp` | 原始字节 |
| `.avif` | `image/avif` | 原始字节 |
| `.bmp` | `image/bmp` | 原始字节 |
| `.ico` | `image/x-icon` | 原始字节 |

ZIP 包中：

1. `.jsx`、`.js`、`.css`、`.scss`、`manifest.json` 以及上表中的文本资源 MUST 为 UTF-8。
2. 上表中的图片 MUST 按原始字节存放，MUST NOT 改写成文本。
3. 保存与分享时，加载器 MUST 还原这些字节。

`entry`、`dependencies`、`styles`、`styleDependencies` 声明的文件 MUST NOT 使用图片扩展名。

源码与样式通过第 7.5 节的 `assets` 读取静态资源。路径相对包根，规则同第 3.3 节。

## 4. 清单总览

`manifest.json` MUST 为 UTF-8 JSON 对象。

包级字段描述包身份与 remote 注册表。根组件字段描述入口组件，并与每个子组件定义同构。

```json
{
  "specVersion": "1.0.0",
  "name": "UserCard",
  "displayName": "用户卡片",
  "version": "1.0.0",
  "description": "展示用户基础信息",
  "remotes": [],
  "entry": "src/index.jsx",
  "scope": {},
  "libs": [],
  "dependencies": {},
  "components": {},
  "styles": [],
  "styleDependencies": [],
  "props": {
    "schema": { "type": "object", "properties": {} },
    "defaults": {}
  }
}
```

### 4.1 包级字段

| 字段 | 必需 | 类型 | 说明 |
| --- | --- | --- | --- |
| `specVersion` | MUST | string | 本格式版本。1.0.0 实现 MUST 接受 `"1.0.0"` |
| `name` | MUST | string | 组件标识，MUST 匹配 `^[A-Z][A-Za-z0-9]*$` |
| `displayName` | MAY | string | 展示名 |
| `version` | MUST | string | 组件自身 semver |
| `description` | MAY | string | 说明 |
| `remotes` | MAY | array | remote 注册表，缺省 `[]` |

### 4.2 根组件字段

根对象同时携带第 6 节全部组件定义字段。根上的 `entry` 即入口文件。

### 4.3 未知字段

实现 MUST 忽略不认识的字段。实现 MUST NOT 因未知字段拒绝加载，除非该字段被后续 `specVersion` 标为必需。

## 5. remotes

`remotes` 声明本包用到的远程容器及默认 CDN。`scope` 中的 token 通过本表解析。

每一项：

| 字段 | 必需 | 说明 |
| --- | --- | --- |
| `remote` | MUST | 容器名，MUST 与 token 冒号前一段一致 |
| `url` | SHOULD | 默认 CDN 根 |
| `tpl` | MAY | 路径模板，缺省 `{{url}}/{{remote}}/{{version}}` |
| `defaultVersion` | SHOULD | token 未写版本时使用 |
| `configUrl` | MAY | `remote-module-config.json` 地址 |

示例：

```json
{
  "remote": "components-core",
  "url": "https://cdn.leapin-ai.com",
  "tpl": "{{url}}/packages/@kne-components/{{remote}}/{{version}}/build",
  "defaultVersion": "0.7.13"
}
```

解析覆盖顺序，后者优先：

1. 宿主全局 remote 配置
2. 本包 `remotes`
3. 本次渲染传入的 remote 覆盖

合并 MUST 按 `remote` 名进行。实现 MUST NOT 用本包 `remotes` 整表替换宿主其它 remote。

`scope` 中出现的每个 remote 名 MUST 能在合并后的注册表中解析。

## 6. 组件定义

入口与每个子组件 MUST 使用同一套组件定义。

### 6.1 字段

| 字段 | 必需 | 缺省 | 说明 |
| --- | --- | --- | --- |
| `entry` | MUST | — | 本组件 JSX 表达式文件 |
| `scope` | MAY | `{}` | 本组件远程组件域 |
| `libs` | MAY | `[]` | 本组件工具库 |
| `dependencies` | MAY | `{}` | 本组件本地工具依赖 |
| `components` | MAY | `{}` | 本组件的子组件 |
| `styles` | MAY | `[]` | 本组件注入样式 |
| `styleDependencies` | MAY | `[]` | 本组件样式 partial |
| `props` | MAY | 见 6.8 | 本组件参数 |

### 6.2 entry

1. `entry` MUST 指向 `.jsx` 或 `.js` 文件。
2. 文件内容 MUST 是单一 JSX 表达式，即入口形态 A。
3. 文件 MUST NOT 含 `export default`。
4. 文件 MUST NOT 调用 `render`。
5. 运行时 MUST 将表达式包为 `render(<expression>)` 后编译。
6. 表达式求值结果 MUST 为可渲染的 React 节点。

根入口示例：

```jsx
<Antd.Card title={props.title}>
  <Header name={formatName(props.title)} />
</Antd.Card>
```

### 6.3 scope

`scope` MUST 为对象。键为注入名，值 MUST 为 remote token。

1. 键 MUST 匹配 `^[A-Za-z_$][\w$]*$`。作为标签使用时 SHOULD 为大驼峰。
2. 值 MUST 匹配 remote-loader token：`remote:Module` 或 `remote:Module@Export`。
3. 值 MUST NOT 为文件路径。
4. 运行时 MUST 始终注入 `PureGlobal`，对应 `components-core:Global@PureGlobal`。清单不必声明 `PureGlobal`。
5. 本组件 JSX MUST 能直接使用本层 `scope` 键，例如 `<FormInfo />`。

```json
{
  "FormInfo": "components-core:FormInfo"
}
```

### 6.4 libs

`libs` MUST 为数组。每项：

| 字段 | 必需 | 说明 |
| --- | --- | --- |
| `name` | MUST | 注入标识符 |
| `alias` | MAY | 额外注入名数组 |
| `version` | MAY | 期望版本 |
| `url` | MAY | 宿主未提供实例时的脚本地址 |
| `global` | MAY | 脚本在 `window` 上的全局名，缺省等于 `name` |

```json
[
  { "name": "lodash", "alias": ["_"], "version": "4.17.23" },
  { "name": "dayjs", "version": "1.11.19" }
]
```

解析顺序，后者覆盖前者：

1. 运行时全局 libs 预设
2. 本次渲染传入的 libs
3. 本项声明了 `url` 且前两步仍无实例时，按 `url` 加载

本组件声明了某 lib，三步之后仍无实例，MUST 失败并报告该 `name`。

`React` 与 `Antd` 为运行时内置，MUST NOT 写入 `libs`。

本组件 JSX 只能使用本层 `libs` 的 `name` 与 `alias`。

### 6.5 dependencies

`dependencies` MUST 为对象。键为注入名，值为包内路径。

```json
{
  "formatName": "src/utils/format.js"
}
```

1. 用于不能作为 JSX 标签的本地工具。
2. 文件内容 MUST 为单一表达式，求值结果为可注入值，通常为函数。
3. 路径 MUST 存在。
4. 本组件 JSX 直接按注入名调用，例如 `formatName(props.title)`。
5. 依赖文件 MUST NOT 调用 `render`。

### 6.6 components

`components` MUST 为对象。键为子组件标签名，值 MUST 为完整组件定义。

```json
{
  "Header": {
    "entry": "src/components/Header/index.jsx",
    "scope": {},
    "libs": [],
    "dependencies": {},
    "components": {},
    "styles": [],
    "styleDependencies": [],
    "props": {
      "schema": { "type": "object", "properties": {} },
      "defaults": {}
    }
  }
}
```

1. 键 MUST 匹配 `^[A-Z][A-Za-z0-9]*$`。
2. 值 MUST 为组件定义对象，MUST NOT 为路径字符串。
3. 子组件定义与入口同构，MUST 可继续嵌套 `components`。
4. 子组件 `entry` 仍为表达式形态 A。
5. 子组件内自由变量 `props` MUST 绑定该子组件自己的参数，MUST NOT 绑定根组件参数。
6. 父级加载完成后 MUST 能直接写 `<Header />`。
7. 运行时 MUST 把子组件定义编译为 React 组件后注入父级。

父级传入的标签 props 与该子组件 `props.defaults` 合并，规则见 6.8。

### 6.7 styles 与 styleDependencies

`styles` 为注入列表，顺序即插入顺序。每项扩展名 MUST 为 `.css` 或 `.scss`。

`styleDependencies` 为仅被引用的 SCSS partial。每项扩展名 MUST 为 `.scss`。这些文件 MUST NOT 单独注入。

```json
{
  "styles": ["styles/index.scss", "styles/extra.css"],
  "styleDependencies": ["styles/_variables.scss"]
}
```

规则：

1. `styles` 与 `styleDependencies` MUST 无交集。
2. `.css` MUST NOT 出现在 `styleDependencies`。
3. `.css` 在改写 `url(...)` 后注入，见本条第 13 项。
4. `.scss` MUST 用 Dart Sass 编译为 CSS，再改写 `url(...)` 后注入。
5. SCSS 引用 MUST 只解析本包文件，且解析结果 MUST 属于**本组件**的 `styles ∪ styleDependencies`。
6. 允许 `@use`、`@forward`、`@import`。
7. `@use`、`@forward`、`@import` MUST NOT 引用包外路径、`node_modules`、`~` 前缀或 URL。
8. JSX MUST NOT `import` 样式文件。样式只从本组件清单进入。
9. 每个 Live 实例 MUST 有根节点 `data-live-root="{name}@{version}"`。
10. 选择器 SHOULD 限制在该根节点下。
11. 实例卸载 MUST 移除该实例注入的样式。
12. 样式编译失败 MUST 中止该组件渲染，并报告文件路径。
13. 样式中的 `url(...)` 按下列规则处理。先去掉 `?` 与 `#` 及其后内容，再按当前样式文件所在目录解析相对路径：
    a. 值为空，或以 `data:`、`http:`、`https:`、`blob:`、`//`、`#` 开头：MUST 保持原文。
    b. 解析结果是包内已存在的文件：MUST 改写为 `assets.url` 对该路径的返回值。
    c. 其他情况：MUST 保持原文。
    改写 MUST 在 SCSS 编译前后都执行：编译前处理样式源码与 partial，编译后再处理生成的 CSS。`styleDependencies` 中的文件同样适用。

运行时不做 CSS Modules 哈希。类名由组件作者与样式文件约定。

### 6.8 props

```json
{
  "schema": {
    "type": "object",
    "additionalProperties": false,
    "properties": {
      "title": { "type": "string", "title": "标题", "default": "个人信息" },
      "onSubmit": { "title": "提交回调", "x-live-type": "function" }
    }
  },
  "defaults": {
    "title": "个人信息"
  }
}
```

1. `schema` 缺省为 `{ "type": "object", "properties": {} }`。
2. `schema.type` MUST 为 `"object"`。
3. `defaults` 缺省为 `{}`。
4. 参数合并顺序，后者覆盖前者：
   a. `schema.properties.*.default`
   b. `props.defaults`
   c. 调用方传入的 props
5. `x-live-type: "function"` 表示函数参数。未传入时运行时 MUST 注入 `() => null`。
6. 函数参数 MUST NOT 依赖 JSON 默认值还原函数体。
7. 合并结果 MUST 作为该组件表达式中的自由变量 `props`。
8. 若提供了 `defaults`，实现 SHOULD 用 `schema` 校验；校验失败 MUST 拒绝加载。

## 7. Live Component JSX 规范

### 7.1 语言

1. 源码为 JSX。
2. 编译 MUST 使用 Babel 预设：`es2015`、`react`。
3. 文件 MUST 为单一表达式。
4. MUST NOT 使用 ES 模块 `import` / `export`。
5. MUST NOT 从 npm、CDN 或绝对路径加载模块。

### 7.2 自由变量

编译某一组件定义时，运行时 MUST 仅注入该层可见名字：

| 标识 | 来源 |
| --- | --- |
| `React` | 宿主 React |
| `Antd` | 宿主 antd |
| `props` | 本组件合并后的参数 |
| `render` | 仅运行时包装入口时使用；源码不得调用 |
| `PureGlobal` | 内置远程模块 |
| `assets` | 本包静态资源，见第 7.5 节。每一层注入同一个对象 |
| 本层 `libs[].name` 与 `alias` | 本层库 |
| 本层 `scope` 键 | 本层远程模块 |
| 本层 `dependencies` 键 | 本层工具 |
| 本层 `components` 键 | 本层子组件标签 |

错误隔离例外：为捕获用户代码中异步回调抛出的异常，运行时 MAY 额外注入经过安全包装的 `setTimeout`、`setInterval`、`requestAnimationFrame`、`requestIdleCallback`、`queueMicrotask`（仅宿主环境存在时）。这些名字 MUST 指向包装后的回调调度器而非宿主原生对象，且同层清单中若声明了同名 `libs` / `scope` / `dependencies` / `components`，安全包装 MUST 优先，覆盖同层注入。清单校验器不要求声明这些名字，也不得因这些名字报错。

### 7.3 层隔离

1. 每一层只能使用本层声明的 `scope`、`libs`、`dependencies`、`components`。
2. 子组件 MUST NOT 自动继承父级上述声明。
3. 根入口 MUST NOT 使用未在根上声明的孙组件标签。
4. 不同层 MAY 使用相同注入名，因为注入表按层隔离。
5. 同一层内，`scope` 键、`libs` 名与 alias、`dependencies` 键、`components` 键、内置名 MUST 互斥。

内置名：`React`、`Antd`、`props`、`render`、`PureGlobal`、`assets`。

### 7.4 子组件文件

子组件 `entry` 与根入口遵守同一 JSX 规范。其表达式在作为标签渲染时执行，`props` 为该标签合并后的参数。

依赖文件表达式的求值结果写入本层 `dependencies` 注入名。依赖表达式 MUST 能使用 `assets`。

### 7.5 assets

运行时 MUST 向每一层入口和依赖表达式注入同一个 `assets` 对象。`assets` MUST 提供：

| 方法 | 结果 |
| --- | --- |
| `assets.url(path)` | 宿主渲染器可直接使用的 URL，媒体类型取第 3.5 节 |
| `assets.text(path)` | 文件字节按 UTF-8 解码得到的字符串 |
| `assets.json(path)` | `JSON.parse(assets.text(path))` 的结果 |

规则：

1. `path` MUST 为相对包根的路径，并满足第 3.3 节第 1–5、7 条。
2. `path` 对应的文件不存在时，三个方法 MUST 失败。
3. `assets.json` 在文本不是合法 JSON 时 MUST 失败。
4. 文本资源的 `assets.url` MUST 使用该文件的 UTF-8 字节。图片资源的 `assets.url` MUST 使用文件原始字节。
5. 浏览器实现 MAY 用 `data:` URL 作为 `assets.url` 的返回值。
6. `assets` MUST NOT 读取包外路径或宿主文件系统。
7. 调用失败 MUST 使当前组件渲染失败。

## 8. 加载算法

对任意一份组件定义 `C`，加载器 MUST 按下列步骤执行。根组件的 `C` 即清单根。

1. 校验 `C`（第 9 节中适用于组件定义的条款）。
2. 用包级 `remotes` 与覆盖规则解析 `C.scope`，加载远程模块。
3. 求值 `C.dependencies` 中每个文件，得到本层工具。
4. 对 `C.components` 中每个子定义递归执行本算法，得到子组件函数。
5. 编译并注入 `C.styles`，并按第 6.7 节改写包内 `url(...)`。本步 MAY 与步骤 2–4 并行，但 MUST 在步骤 8 之前完成。
6. 按 `C.libs` 解析库实例。
7. 合并 `C.props` 与调用方 props。
8. 编译 `C.entry` 表达式，注入第 7.2 节自由变量（含 `assets`）并执行。

根组件步骤 8 的 `render` 输出到宿主容器。
子组件步骤 8 在每次标签渲染时执行，并返回 React 节点。

同一包内，相同 remote token、相同 lib `name` SHOULD 只加载一次。各层声明仍然分别决定该层能否使用。

任一步失败，MUST 停止该组件渲染，并给出可读错误。子组件失败 MUST 使父级渲染失败。

建议嵌套深度上限为 8。超过 MUST 失败。

组件定义环 MUST 失败。环的判定：嵌套路径上再次出现同一 `entry` 路径。

## 9. 校验

加载前 MUST 至少完成：

### 9.1 包级

1. `manifest.json` 可解析为对象。
2. `specVersion`、`name`、`version` 合法。
3. `remotes` 每项含 `remote`，`remote` 在数组内唯一。
4. 包内清单声明的路径均存在且满足第 3.3 节。
5. 包内每个文件路径满足第 3.3 节第 1–5、7 条。静态资源未写入清单，MUST NOT 因此判为失败。

### 9.2 每个组件定义

1. `entry` 存在。
2. `scope` 每个值为合法 remote token，且 remote 名可解析。
3. `libs[].name` 与 `alias` 为合法标识符。
4. `dependencies` 路径存在。
5. `components` 每个值为组件定义，键合法。
6. 本层注入名互斥，且不撞内置名。
7. `styles` / `styleDependencies` 扩展名与交集规则成立。
8. SCSS 引用均落在本层样式白名单。
9. `props.schema.type` 为 `object`。
10. `entry` 路径 MUST NOT 等于本层或祖先已使用的其它 `entry` 而形成环。

校验失败 MUST NOT 渲染。

## 10. 运行时注入与渲染

### 10.1 根组件

宿主提供容器节点。加载器完成第 8 节后，将根表达式结果渲染到该容器。

调用方可传入：

- 运行时 `props`，覆盖根默认值
- 运行时 `libs`，参与第 6.4 节合并
- remote 覆盖，参与第 5 节合并

### 10.2 子组件标签

父级 JSX：

```jsx
<Header name={formatName(props.title)} />
```

运行时 MUST：

1. 找到本层 `components.Header`
2. 合并 `Header.props` 默认值与标签 props
3. 使用 `Header` 自己的 scope / libs / dependencies / components / styles 执行 `Header.entry`
4. 将结果作为该标签输出

### 10.3 源码定位

若启用源码定位，实现 SHOULD 为 JSX 节点注入 `data-live-line`、`data-live-column`、`data-live-file`。`data-live-file` MUST 为包内路径。

## 11. 完整示例

`manifest.json`：

```json
{
  "specVersion": "1.0.0",
  "name": "UserCard",
  "displayName": "用户卡片",
  "version": "1.0.0",
  "description": "展示用户基础信息",
  "remotes": [
    {
      "remote": "components-core",
      "url": "https://cdn.leapin-ai.com",
      "tpl": "{{url}}/packages/@kne-components/{{remote}}/{{version}}/build",
      "defaultVersion": "0.7.13"
    }
  ],
  "entry": "src/index.jsx",
  "scope": {},
  "libs": [{ "name": "lodash", "alias": ["_"], "version": "4.17.23" }],
  "dependencies": {
    "formatName": "src/utils/format.js"
  },
  "components": {
    "Header": {
      "entry": "src/components/Header/index.jsx",
      "scope": {},
      "libs": [{ "name": "dayjs", "version": "1.11.19" }],
      "dependencies": {
        "formatTitle": "src/components/Header/formatTitle.js"
      },
      "components": {
        "Badge": {
          "entry": "src/components/Header/Badge.jsx",
          "scope": {},
          "libs": [],
          "dependencies": {},
          "components": {},
          "styles": ["src/components/Header/badge.scss"],
          "styleDependencies": [],
          "props": {
            "schema": {
              "type": "object",
              "properties": {
                "text": { "type": "string", "default": "" }
              }
            },
            "defaults": { "text": "" }
          }
        }
      },
      "styles": ["src/components/Header/index.scss"],
      "styleDependencies": ["src/components/Header/_variables.scss"],
      "props": {
        "schema": {
          "type": "object",
          "properties": {
            "name": { "type": "string", "default": "" }
          }
        },
        "defaults": { "name": "" }
      }
    }
  },
  "styles": ["styles/index.scss"],
  "styleDependencies": ["styles/_variables.scss"],
  "props": {
    "schema": {
      "type": "object",
      "additionalProperties": false,
      "properties": {
        "title": { "type": "string", "title": "标题", "default": "个人信息" }
      }
    },
    "defaults": { "title": "个人信息" }
  }
}
```

`src/index.jsx`：

```jsx
<Antd.Card title={props.title}>
  <Header name={formatName(props.title)} />
</Antd.Card>
```

`src/utils/format.js`：

```jsx
name => String(name || '').trim()
```

`src/components/Header/index.jsx`：

```jsx
<div className="user-card-header">
  <Badge text={formatTitle(props.name)} />
  <Antd.Typography.Text type="secondary">
    {dayjs().format('YYYY-MM-DD')}
  </Antd.Typography.Text>
</div>
```

`src/components/Header/Badge.jsx`：

```jsx
<span className="user-card-badge">{props.text}</span>
```

`src/components/Header/index.scss`：

```scss
@use './variables' as v;

.user-card-header {
  color: v.$text;
}
```

静态资源不写入清单。入口可以这样读取：

```jsx
<img src={assets.url('src/assets/mark.svg')} alt="" />
```

`assets.json('src/data/items.json')` 返回该 JSON 文件解析后的值。样式中的 `url('./mark.svg')` 在预览时改写为同一资源的可显示地址。

## 12. 安全考虑

1. 路径 MUST 按第 3.3 节约束，防止越出包根。
2. JSX 在受控注入表中执行。实现 MUST NOT 向表达式注入未声明的宿主对象；第 7.2 节列出的安全包装异步调度器属于唯一例外，其回调异常 MUST 转交当前预览实例的错误处理，不得冒泡到宿主页面。
3. `libs[].url` 若启用，宿主 SHOULD 限制允许的源。
4. remote `url` / `configUrl` 同样 SHOULD 受宿主源策略约束。
5. SCSS 编译 MUST 使用包内 importer，MUST NOT 读取宿主文件系统的任意路径。
6. 样式注入 MUST 随实例卸载移除。
7. `.live` 包含可执行 JSX，宿主 MUST 只加载可信来源的包。
8. `assets` MUST 只读取本包文件。`assets.url` 返回的 SVG 或其他可执行内容，宿主 SHOULD 只在图片或样式上下文中使用。

## 13. 版本

1. `specVersion` 标识包格式。
2. `version` 标识该组件发布版本。
3. 1.0.0 实现遇到更高 `specVersion` SHOULD 拒绝加载，除非实现声明兼容该版本。
4. 同一 `name` 的不同 `version` 视为不同发布物。

## 14. 清单 JSON Schema（摘要）

机器可读 Schema 见 [schema/live-package-1.0.0.json](./schema/live-package-1.0.0.json)。

JSON Schema 不能表达的约束（层内重名、路径存在、SCSS 引用闭集、嵌套环、静态资源文件）MUST 由第 9 节校验与第 3.5 节补齐。根对象同时包含包级字段与组件定义字段。静态资源不是清单字段。

## 15. 实现符合性

一个实现可称为符合本规格，当且仅当：

1. 能识别 ZIP `.live` 与解压目录包。
2. 按第 8、9 节加载与校验。
3. 入口与子组件均只接受表达式形态 A。
4. 子组件按层隔离注入，父级能以标签使用本层 `components`。
5. 支持 CSS 与 SCSS 样式。
6. 参数按 JSON Schema 与默认值合并。
7. `scope` 只接受 remote token。
8. `libs` 按第 6.4 节声明与解析。
9. 保留包内静态资源，并向每一层注入第 7.5 节的 `assets`。
10. 按第 6.7 节改写样式中指向包内文件的相对 `url(...)`。
