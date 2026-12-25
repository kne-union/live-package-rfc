# Live Component Package Format (`.live`)

```text
Live Component Package Format (.live)
Specification Version 1.0.0
Status: Draft
Date: 2026-12-25
```

## Abstract

This document defines the Live Component package format `.live`. A `.live` package describes a Live Component that can be distributed, loaded, previewed, and embedded on its own. It contains the manifest `manifest.json`, entry and child-component JSX, local dependencies, styles, in-package static assets, and declarations for remotes, component scope, libraries, and props. The runtime compiles JSX expressions from the manifest and renders them. After a child component is loaded, its parent uses it directly as a tag. Source reads static assets through the builtin `assets`.

## Status of This Document

This document is the draft specification for Live Component package format 1.0.0. Implementations MUST follow the fields and algorithms defined here.

## 1. Normative Language

The key words MUST, MUST NOT, SHOULD, SHOULD NOT, and MAY in this document are to be interpreted as described in RFC 2119.

| Term | Meaning |
| --- | --- |
| Package | A `.live` unit, either a ZIP archive or an equivalent unpacked tree |
| Manifest | `manifest.json` at the package root |
| Component Definition | The field set isomorphic to the entry, see Section 6 |
| Root Component | The component definition on the manifest root |
| Child Component | A nested component definition under `components` |
| Scope | The remote module map declared in `scope` |
| Entry Expression | The JSX expression in an `entry` file, wrapped by the runtime as `render(...)` |
| Static Asset | A package file that is not declared in the manifest and is read by source and styles, see Section 3.5 |

## 2. Goals and Non-Goals

### 2.1 Goals

1. Carry component identity, version, source, styles, static assets, and runtime dependencies in a single `.live` package.
2. Use the same definition format for the entry and every child component.
3. Declare remote scope, local child components, local utilities, and libraries separately.
4. After a child component is loaded, the parent entry MUST be able to use it as a tag, without `import`.
5. Declare props with JSON Schema and default values.
6. Support CSS and SCSS styles.
7. Carry JSON, text, SVG, and images in the package, and let every source layer read them through `assets`.

### 2.2 Non-Goals

1. This document does not define site HTTP APIs, editor UI, or host storage protocols.
2. This document does not define `.live` as an npm package or a Module Federation remote.
3. JSX files MUST NOT use ES `import` / `export` as the in-package module system.

## 3. Package Format

### 3.1 Extension and Container

1. The file extension MUST be `.live`.
2. The distribution form MUST be ZIP. The ZIP magic MUST be `PK`.
3. The media type is `application/vnd.kne.live+zip`.
4. Editors MAY edit an unpacked directory. Save and share MUST be able to restore a ZIP package.
5. The unpacked root directory MUST contain `manifest.json`.

### 3.2 Recommended Layout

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

The layout is recommended only. Paths declared in the manifest are those in the manifest. Static assets are not written into the manifest; their paths follow Section 3.5.

### 3.3 Path Rules

Every file path in the manifest:

1. MUST be relative to the package root.
2. MUST use `/` as the separator.
3. MUST NOT be an absolute path.
4. MUST NOT contain a `..` segment.
5. MUST NOT contain `\`.
6. MUST point to a file that exists in the package.
7. Path comparison MUST be byte-exact.

Every file path in the package, including static assets that are not written in the manifest, MUST satisfy items 1–5 and 7.

### 3.4 Format Detection

A loader MUST identify input in this order:

1. If the input is an object with a valid manifest structure, treat it as an already parsed package.
2. If the input is binary and starts with `PK`, treat it as a ZIP package and read `manifest.json` at the root.
3. If the input is a directory tree that contains `manifest.json`, treat it as an unpacked package.

If the input cannot be identified, the loader MUST fail and MUST NOT render the entry.

### 3.5 Static Assets

A static asset is a package file and MUST NOT be written into `manifest.json`. A loader MUST keep every file whose path is valid, and MUST NOT reject a package because a file is absent from the manifest.

A package MAY include static assets with these extensions. A loader MAY keep other files that are not written in the manifest, but source and styles do not treat those files as assets of this table through Section 7.5:

| Extension | Media type | Storage |
| --- | --- | --- |
| `.json` | `application/json` | UTF-8 text |
| `.svg` | `image/svg+xml` | UTF-8 text |
| `.txt` | `text/plain` | UTF-8 text |
| `.md` | `text/markdown` | UTF-8 text |
| `.png` | `image/png` | raw bytes |
| `.jpg`, `.jpeg` | `image/jpeg` | raw bytes |
| `.gif` | `image/gif` | raw bytes |
| `.webp` | `image/webp` | raw bytes |
| `.avif` | `image/avif` | raw bytes |
| `.bmp` | `image/bmp` | raw bytes |
| `.ico` | `image/x-icon` | raw bytes |

In a ZIP package:

1. `.jsx`, `.js`, `.css`, `.scss`, `manifest.json`, and the text assets in the table MUST be UTF-8.
2. Images in the table MUST be stored as raw bytes and MUST NOT be rewritten as text.
3. On save and share, a loader MUST restore those bytes.

Files declared by `entry`, `dependencies`, `styles`, and `styleDependencies` MUST NOT use an image extension.

Source and styles read static assets through `assets` in Section 7.5. Paths are relative to the package root and follow Section 3.3.

## 4. Manifest Overview

`manifest.json` MUST be a UTF-8 JSON object.

Package-level fields describe package identity and the remote registry. Root component fields describe the entry component and are isomorphic to every child component definition.

```json
{
  "specVersion": "1.0.0",
  "name": "UserCard",
  "displayName": "User Card",
  "version": "1.0.0",
  "description": "Display basic user information",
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

### 4.1 Package-Level Fields

| Field | Required | Type | Description |
| --- | --- | --- | --- |
| `specVersion` | MUST | string | Format version. A 1.0.0 implementation MUST accept `"1.0.0"` |
| `name` | MUST | string | Component identifier. MUST match `^[A-Z][A-Za-z0-9]*$` |
| `displayName` | MAY | string | Display name |
| `version` | MUST | string | Component semver |
| `description` | MAY | string | Description |
| `remotes` | MAY | array | Remote registry. Default `[]` |

### 4.2 Root Component Fields

The root object also carries every component-definition field in Section 6. The root `entry` is the entry file.

### 4.3 Unknown Fields

Implementations MUST ignore unknown fields. Implementations MUST NOT reject a package because of unknown fields, unless a later `specVersion` marks the field as required.

## 5. remotes

`remotes` declares the remote containers used by this package and their default CDN. Tokens in `scope` are resolved through this table.

Each item:

| Field | Required | Description |
| --- | --- | --- |
| `remote` | MUST | Container name. MUST match the segment before the colon in a token |
| `url` | SHOULD | Default CDN root |
| `tpl` | MAY | Path template. Default `{{url}}/{{remote}}/{{version}}` |
| `defaultVersion` | SHOULD | Used when a token does not include a version |
| `configUrl` | MAY | URL of `remote-module-config.json` |

Example:

```json
{
  "remote": "components-core",
  "url": "https://cdn.leapin-ai.com",
  "tpl": "{{url}}/packages/@kne-components/{{remote}}/{{version}}/build",
  "defaultVersion": "0.7.13"
}
```

Override order, later wins:

1. Host global remote configuration
2. Package `remotes`
3. Remote overrides passed for this render

Merging MUST be by `remote` name. An implementation MUST NOT replace the host remote table as a whole with package `remotes`.

Every remote name that appears in `scope` MUST resolve in the merged registry.

## 6. Component Definition

The entry and every child component MUST use the same component definition.

### 6.1 Fields

| Field | Required | Default | Description |
| --- | --- | --- | --- |
| `entry` | MUST | — | JSX expression file of this component |
| `scope` | MAY | `{}` | Remote scope of this component |
| `libs` | MAY | `[]` | Libraries of this component |
| `dependencies` | MAY | `{}` | Local utility dependencies of this component |
| `components` | MAY | `{}` | Child components of this component |
| `styles` | MAY | `[]` | Styles injected by this component |
| `styleDependencies` | MAY | `[]` | Style partials of this component |
| `props` | MAY | See 6.8 | Props of this component |

### 6.2 entry

1. `entry` MUST point to a `.jsx` or `.js` file.
2. File content MUST be a single JSX expression, that is, entry form A.
3. The file MUST NOT contain `export default`.
4. The file MUST NOT call `render`.
5. The runtime MUST wrap the expression as `render(<expression>)` before compilation.
6. The expression result MUST be a renderable React node.

Root entry example:

```jsx
<Antd.Card title={props.title}>
  <Header name={formatName(props.title)} />
</Antd.Card>
```

### 6.3 scope

`scope` MUST be an object. Keys are injection names. Values MUST be remote tokens.

1. Keys MUST match `^[A-Za-z_$][\w$]*$`. When used as tags, keys SHOULD be PascalCase.
2. Values MUST match a remote-loader token: `remote:Module` or `remote:Module@Export`.
3. Values MUST NOT be file paths.
4. The runtime MUST always inject `PureGlobal`, corresponding to `components-core:Global@PureGlobal`. The manifest need not declare `PureGlobal`.
5. JSX of this component MUST be able to use keys of this layer's `scope` directly, for example `<FormInfo />`.

```json
{
  "FormInfo": "components-core:FormInfo"
}
```

### 6.4 libs

`libs` MUST be an array. Each item:

| Field | Required | Description |
| --- | --- | --- |
| `name` | MUST | Injection identifier |
| `alias` | MAY | Additional injection names |
| `version` | MAY | Expected version |
| `url` | MAY | Script URL used when the host does not provide an instance |
| `global` | MAY | Global name on `window`. Default equals `name` |

```json
[
  { "name": "lodash", "alias": ["_"], "version": "4.17.23" },
  { "name": "dayjs", "version": "1.11.19" }
]
```

Resolution order, later wins:

1. Runtime global libs preset
2. libs passed for this render
3. If this item declares `url` and the previous two steps still have no instance, load from `url`

If this component declares a lib and no instance exists after the three steps, loading MUST fail and report that `name`.

`React` and `Antd` are runtime builtins and MUST NOT be written in `libs`.

JSX of this component may use only `name` and `alias` from this layer's `libs`.

### 6.5 dependencies

`dependencies` MUST be an object. Keys are injection names. Values are in-package paths.

```json
{
  "formatName": "src/utils/format.js"
}
```

1. Used for local utilities that are not JSX tags.
2. File content MUST be a single expression. The result is an injectable value, usually a function.
3. The path MUST exist.
4. JSX of this component calls the injection name directly, for example `formatName(props.title)`.
5. A dependency file MUST NOT call `render`.

### 6.6 components

`components` MUST be an object. Keys are child-component tag names. Values MUST be complete component definitions.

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

1. Keys MUST match `^[A-Z][A-Za-z0-9]*$`.
2. Values MUST be component-definition objects, MUST NOT be path strings.
3. A child definition is isomorphic to the entry and MUST be allowed to nest `components` further.
4. A child `entry` is still expression form A.
5. The free variable `props` inside a child component MUST bind that child's own props, MUST NOT bind root-component props.
6. After loading, the parent MUST be able to write `<Header />` directly.
7. The runtime MUST compile a child definition into a React component and inject it into the parent.

Tag props passed by the parent merge with that child's `props.defaults` as specified in 6.8.

### 6.7 styles and styleDependencies

`styles` is the injection list. Order is insertion order. Each item's extension MUST be `.css` or `.scss`.

`styleDependencies` are SCSS partials that are only referenced. Each item's extension MUST be `.scss`. These files MUST NOT be injected on their own.

```json
{
  "styles": ["styles/index.scss", "styles/extra.css"],
  "styleDependencies": ["styles/_variables.scss"]
}
```

Rules:

1. `styles` and `styleDependencies` MUST be disjoint.
2. `.css` MUST NOT appear in `styleDependencies`.
3. `.css` is injected after `url(...)` rewriting, see item 13.
4. `.scss` MUST be compiled to CSS with Dart Sass, then injected after `url(...)` rewriting.
5. SCSS references MUST resolve only to files in this package, and the resolved result MUST belong to **this component's** `styles ∪ styleDependencies`.
6. `@use`, `@forward`, and `@import` are allowed.
7. `@use`, `@forward`, and `@import` MUST NOT use paths outside the package, `node_modules`, a `~` prefix, or URLs.
8. JSX MUST NOT `import` style files. Styles enter only from this component's declaration.
9. Every Live instance MUST have a root node `data-live-root="{name}@{version}"`.
10. Selectors SHOULD be limited to that root node.
11. Unmounting an instance MUST remove styles injected by that instance.
12. Style compilation failure MUST abort rendering of that component and report the file path.
13. `url(...)` in styles is handled as follows. Strip `?` and `#` and anything after them, then resolve the relative path from the directory of the current style file:
    a. If the value is empty, or starts with `data:`, `http:`, `https:`, `blob:`, `//`, or `#`, it MUST be left unchanged.
    b. If the resolved path is an existing file in the package, it MUST be rewritten to the return value of `assets.url` for that path.
    c. Otherwise it MUST be left unchanged.
    Rewriting MUST run both before and after SCSS compilation: style sources and partials are rewritten before compilation, and the generated CSS is rewritten again. Files in `styleDependencies` follow the same rule.

The runtime does not hash CSS Modules. Class names are agreed between component authors and style files.

### 6.8 props

```json
{
  "schema": {
    "type": "object",
    "additionalProperties": false,
    "properties": {
      "title": { "type": "string", "title": "Title", "default": "Profile" },
      "onSubmit": { "title": "Submit callback", "x-live-type": "function" }
    }
  },
  "defaults": {
    "title": "Profile"
  }
}
```

1. Default `schema` is `{ "type": "object", "properties": {} }`.
2. `schema.type` MUST be `"object"`.
3. Default `defaults` is `{}`.
4. Props merge order, later wins:
   a. `schema.properties.*.default`
   b. `props.defaults`
   c. props passed by the caller
5. `x-live-type: "function"` marks a function prop. If it is not passed, the runtime MUST inject `() => null`.
6. Function props MUST NOT rely on JSON defaults to reconstruct a function body.
7. The merge result MUST be the free variable `props` in that component's expression.
8. If `defaults` is provided, implementations SHOULD validate it against `schema`. Validation failure MUST reject loading.

## 7. Live Component JSX Specification

### 7.1 Language

1. Source is JSX.
2. Compilation MUST use the Babel presets `es2015` and `react`.
3. A file MUST be a single expression.
4. ES module `import` / `export` MUST NOT be used.
5. Modules MUST NOT be loaded from npm, a CDN, or an absolute path.

### 7.2 Free Variables

When compiling a component definition, the runtime MUST inject only names visible to that layer:

| Identifier | Source |
| --- | --- |
| `React` | Host React |
| `Antd` | Host antd |
| `props` | Merged props of this component |
| `render` | Used only when the runtime wraps the entry; source MUST NOT call it |
| `PureGlobal` | Builtin remote module |
| `assets` | Static assets of this package, see Section 7.5. Every layer receives the same object |
| This layer's `libs[].name` and `alias` | Libraries of this layer |
| This layer's `scope` keys | Remote modules of this layer |
| This layer's `dependencies` keys | Utilities of this layer |
| This layer's `components` keys | Child-component tags of this layer |

### 7.3 Layer Isolation

1. Each layer may use only the `scope`, `libs`, `dependencies`, and `components` declared on that layer.
2. A child component MUST NOT automatically inherit those declarations from its parent.
3. The root entry MUST NOT use a grandchild tag that is not declared on the root.
4. Different layers MAY use the same injection name, because injection tables are isolated per layer.
5. Within one layer, `scope` keys, `libs` names and aliases, `dependencies` keys, `components` keys, and builtin names MUST be unique.

Builtin names: `React`, `Antd`, `props`, `render`, `PureGlobal`, `assets`.

### 7.4 Child Component Files

A child `entry` follows the same JSX specification as the root entry. Its expression runs when the tag is rendered, and `props` is the merged props of that tag.

The evaluation result of a dependency-file expression is written to that layer's `dependencies` injection name. A dependency expression MUST be able to use `assets`.

### 7.5 assets

The runtime MUST inject the same `assets` object into every layer's entry and dependency expressions. `assets` MUST provide:

| Method | Result |
| --- | --- |
| `assets.url(path)` | A URL the host renderer can use directly. The media type comes from Section 3.5 |
| `assets.text(path)` | The string obtained by decoding the file bytes as UTF-8 |
| `assets.json(path)` | The result of `JSON.parse(assets.text(path))` |

Rules:

1. `path` MUST be relative to the package root and MUST satisfy items 1–5 and 7 of Section 3.3.
2. If the file for `path` does not exist, all three methods MUST fail.
3. `assets.json` MUST fail when the text is not valid JSON.
4. `assets.url` for a text asset MUST use that file's UTF-8 bytes. `assets.url` for an image asset MUST use the file's raw bytes.
5. A browser implementation MAY use a `data:` URL as the return value of `assets.url`.
6. `assets` MUST NOT read paths outside the package or the host filesystem.
7. A failed call MUST fail rendering of the current component.

## 8. Load Algorithm

For any component definition `C`, the loader MUST run the following steps. For the root component, `C` is the manifest root.

1. Validate `C` (the clauses in Section 9 that apply to a component definition).
2. Resolve `C.scope` with package-level `remotes` and the override rules, then load remote modules.
3. Evaluate every file in `C.dependencies` to obtain utilities of this layer.
4. Recursively run this algorithm for every child definition in `C.components` to obtain child-component functions.
5. Compile and inject `C.styles`, and rewrite in-package `url(...)` according to Section 6.7. This step MAY run in parallel with steps 2–4, but MUST finish before step 8.
6. Resolve library instances from `C.libs`.
7. Merge `C.props` with caller props.
8. Compile the `C.entry` expression, inject the free variables in Section 7.2, including `assets`, and execute.

For the root component, `render` in step 8 outputs to the host container.
For a child component, step 8 runs on every tag render and returns a React node.

Within one package, the same remote token and the same lib `name` SHOULD be loaded only once. Declarations on each layer still decide whether that layer may use them.

If any step fails, rendering of that component MUST stop and a readable error MUST be produced. Child failure MUST cause parent rendering to fail.

The recommended nesting-depth limit is 8. Exceeding it MUST fail.

A component-definition cycle MUST fail. A cycle is detected when the same `entry` path appears again on a nesting path.

## 9. Validation

Before loading, an implementation MUST at least complete:

### 9.1 Package Level

1. `manifest.json` parses as an object.
2. `specVersion`, `name`, and `version` are valid.
3. Every `remotes` item contains `remote`, and `remote` is unique in the array.
4. Every path declared in the manifest exists in the package and satisfies Section 3.3.
5. Every file path in the package satisfies items 1–5 and 7 of Section 3.3. A static asset that is not written in the manifest MUST NOT be treated as a failure for that reason.

### 9.2 Every Component Definition

1. `entry` exists.
2. Every `scope` value is a valid remote token, and the remote name can be resolved.
3. `libs[].name` and `alias` are valid identifiers.
4. `dependencies` paths exist.
5. Every `components` value is a component definition, and keys are valid.
6. Injection names of this layer are unique and do not collide with builtins.
7. `styles` / `styleDependencies` extension and disjointness rules hold.
8. SCSS references all fall in this layer's style allowlist.
9. `props.schema.type` is `object`.
10. An `entry` path MUST NOT equal another `entry` already used by this layer or an ancestor, which would form a cycle.

Validation failure MUST NOT render.

## 10. Runtime Injection and Rendering

### 10.1 Root Component

The host provides a container node. After the loader finishes Section 8, it renders the root expression result into that container.

The caller may pass:

- Runtime `props`, which override root defaults
- Runtime `libs`, which participate in the merge in Section 6.4
- Remote overrides, which participate in the merge in Section 5

### 10.2 Child Component Tags

Parent JSX:

```jsx
<Header name={formatName(props.title)} />
```

The runtime MUST:

1. Find `components.Header` on this layer
2. Merge `Header.props` defaults with tag props
3. Execute `Header.entry` with Header's own scope / libs / dependencies / components / styles
4. Use the result as the output of that tag

### 10.3 Source Location

If source location is enabled, implementations SHOULD inject `data-live-line`, `data-live-column`, and `data-live-file` on JSX nodes. `data-live-file` MUST be an in-package path.

## 11. Complete Example

`manifest.json`:

```json
{
  "specVersion": "1.0.0",
  "name": "UserCard",
  "displayName": "User Card",
  "version": "1.0.0",
  "description": "Display basic user information",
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
        "title": { "type": "string", "title": "Title", "default": "Profile" }
      }
    },
    "defaults": { "title": "Profile" }
  }
}
```

`src/index.jsx`:

```jsx
<Antd.Card title={props.title}>
  <Header name={formatName(props.title)} />
</Antd.Card>
```

`src/utils/format.js`:

```jsx
name => String(name || '').trim()
```

`src/components/Header/index.jsx`:

```jsx
<div className="user-card-header">
  <Badge text={formatTitle(props.name)} />
  <Antd.Typography.Text type="secondary">
    {dayjs().format('YYYY-MM-DD')}
  </Antd.Typography.Text>
</div>
```

`src/components/Header/Badge.jsx`:

```jsx
<span className="user-card-badge">{props.text}</span>
```

`src/components/Header/index.scss`:

```scss
@use './variables' as v;

.user-card-header {
  color: v.$text;
}
```

Static assets are not written into the manifest. The entry can read them like this:

```jsx
<img src={assets.url('src/assets/mark.svg')} alt="" />
```

`assets.json('src/data/items.json')` returns the parsed value of that JSON file. A style `url('./mark.svg')` is rewritten at preview time to a displayable URL for the same asset.

## 12. Security Considerations

1. Paths MUST follow Section 3.3 to prevent escaping the package root.
2. JSX executes against a controlled injection table. Implementations MUST NOT inject undeclared host objects into expressions.
3. If `libs[].url` is enabled, the host SHOULD restrict allowed origins.
4. Remote `url` / `configUrl` SHOULD likewise be constrained by host origin policy.
5. SCSS compilation MUST use an in-package importer and MUST NOT read arbitrary paths on the host filesystem.
6. Injected styles MUST be removed when the instance unmounts.
7. A `.live` package contains executable JSX. The host MUST load packages only from trusted sources.
8. `assets` MUST read only files in this package. The host SHOULD use SVG or other executable content returned by `assets.url` only in image or style contexts.

## 13. Versioning

1. `specVersion` identifies the package format.
2. `version` identifies the published version of the component.
3. A 1.0.0 implementation SHOULD reject a higher `specVersion` unless the implementation declares support for that version.
4. Different `version` values of the same `name` are different releases.

## 14. Manifest JSON Schema (Summary)

The machine-readable schema is [schema/live-package-1.0.0.json](./schema/live-package-1.0.0.json).

Constraints that JSON Schema cannot express (duplicate names within a layer, path existence, SCSS reference closure, nesting cycles, static asset files) MUST be completed by the validation in Section 9 and by Section 3.5. The root object contains both package-level fields and component-definition fields. Static assets are not manifest fields.

## 15. Implementation Conformance

An implementation conforms to this specification if and only if:

1. It can recognize a ZIP `.live` package and an unpacked directory package.
2. It loads and validates according to Sections 8 and 9.
3. Both the entry and child components accept only expression form A.
4. Child components are injected with layer isolation, and the parent can use this layer's `components` as tags.
5. It supports CSS and SCSS styles.
6. Props merge according to JSON Schema and default values.
7. `scope` accepts only remote tokens.
8. `libs` are declared and resolved according to Section 6.4.
9. It keeps in-package static assets and injects the `assets` object in Section 7.5 into every layer.
10. It rewrites relative `url(...)` values that point at package files, according to Section 6.7.
