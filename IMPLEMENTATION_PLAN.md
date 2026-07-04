# ThemeFoundry 实施方案

## 定位

ThemeFoundry 是跨项目复用的主题数据源仓库。它只负责定义主题 catalog、token contract 和符合 DTCG 风格的主题 token JSON。

解析、校验、代码生成、运行时适配都不放在本仓库中，由消费方项目自行实现。

## 第一版目标

- 提供一个稳定的主题目录 `themes.json`。
- 提供一个自定义契约文件 `contracts/core.contract.json`。
- 提供四套主题的 light/dark token 文件。
- 主题 token 文件尽量对齐 DTCG Design Tokens Format Module。
- 暂不加入项目领域 token，例如 `game.sudoku.*`。
- 暂不提供 Swift、CSS、TypeScript、Asset Catalog 等生成产物。

## 目录结构

```text
ThemeFoundry/
  themes.json
  contracts/
    core.contract.json
  themes/
    deep-sea-milk/
      light.tokens.json
      dark.tokens.json
    cinder-candy/
      light.tokens.json
      dark.tokens.json
    wisteria-matcha/
      light.tokens.json
      dark.tokens.json
    clear-water-navy/
      light.tokens.json
      dark.tokens.json
```

## 文件职责

### themes.json

`themes.json` 是 ThemeFoundry 自己的 catalog，不强行套 DTCG。

它负责声明：

- catalog schema 版本。
- 默认主题。
- contract id 到 contract 文件路径的映射。
- 每个主题的 id、展示名和 mode 文件路径。
- 每个主题实现的 contract 列表。

`themes.json` 是 contract 引用的权威来源。消费方应通过顶层 `contracts` 数组把 contract id 解析到文件路径，再通过每个 theme 条目的 `contracts` 判断该主题需要满足哪些契约。

`defaultTheme` 只声明默认主题 id，不声明默认 mode。light、dark 或跟随系统由消费方项目按自身运行环境决定。

示例：

```json
{
  "schemaVersion": 1,
  "defaultTheme": "deepSeaMilk",
  "contracts": [
    {
      "id": "core",
      "path": "contracts/core.contract.json"
    }
  ],
  "themes": [
    {
      "id": "deepSeaMilk",
      "displayName": "Deep Sea Milk",
      "contracts": ["core"],
      "modes": {
        "light": "themes/deep-sea-milk/light.tokens.json",
        "dark": "themes/deep-sea-milk/dark.tokens.json"
      }
    }
  ]
}
```

### contracts/core.contract.json

`core.contract.json` 是 ThemeFoundry 自定义契约文件，不是 DTCG token 文件。

它只声明 token path、类型和说明，不包含 `$value`。消费方可以用它校验每个主题 mode 是否实现了完整 token 集。

token 描述的单一事实来源是 contract 文件。主题 token 文件不重复写 `$description`，避免 contract 和 token 文件之间发生说明漂移。

示例：

```json
{
  "schemaVersion": 1,
  "id": "core",
  "tokens": [
    {
      "path": "color.background.primary",
      "type": "color",
      "description": "Default app background color."
    },
    {
      "path": "color.text.primary",
      "type": "color",
      "description": "Primary readable text color."
    }
  ]
}
```

第一版 core token 列表：

```text
color.background.primary
color.background.secondary
color.surface.primary
color.surface.elevated
color.text.primary
color.text.secondary
color.accent.primary
color.accent.secondary
color.border.primary
color.border.secondary
color.feedback.destructive
```

### themes/*/*.tokens.json

`*.tokens.json` 是真正的主题值文件，按 DTCG 风格组织。

要求：

- token 必须是树形结构，不能把 key 写成 `color.background.primary`。
- token 节点必须包含 `$value`。
- color group 可以声明 `$type: "color"`，子 token 继承该类型。
- light/dark 是文件维度，不进入 token path。
- theme id 和 mode 放入 `$extensions.themefoundry.theme`。
- theme 实现哪些 contract 由 `themes.json` 声明，token 文件不重复声明。

示例：

```json
{
  "$extensions": {
    "themefoundry.theme": {
      "id": "deepSeaMilk",
      "mode": "light"
    }
  },
  "color": {
    "$type": "color",
    "background": {
      "primary": {
        "$value": {
          "colorSpace": "srgb",
          "components": [0.9608, 0.9373, 0.9176],
          "alpha": 1,
          "hex": "#F5EFEA"
        }
      }
    },
    "text": {
      "primary": {
        "$value": {
          "colorSpace": "srgb",
          "components": [0.0627, 0.1255, 0.2471],
          "alpha": 1,
          "hex": "#10203F"
        }
      }
    }
  }
}
```

## 命名规则

- theme id 使用 lower camel case，例如 `deepSeaMilk`。
- theme 文件夹使用 kebab case，例如 `deep-sea-milk`。
- contract id 使用 lower kebab case，例如 `core`、`game-sudoku`。
- mode 只允许 `light` 和 `dark`。
- token group 和 token name 不使用 `.`。
- token path 由消费方按树形层级拼接，例如 `color.text.primary`。
- token 语义优先，不使用平台或控件实现命名。

## 合规边界

`*.tokens.json` 应保持 DTCG 对齐：

- 使用 `$value`、`$type`、`$extensions`。
- `$description` 在 DTCG 中合法，但 ThemeFoundry v1 不在 token 文件中使用它；描述统一放在 contract 文件中。
- color value 使用 `colorSpace + components + alpha + hex`。
- sRGB components 使用 `0...1` 数值。
- `components` 是权威颜色值，`hex` 是冗余辅助字段。
- sRGB `components` 由 8-bit RGB 通道除以 255 后四舍五入到 4 位小数，例如 `#F5EFEA` 写作 `[0.9608, 0.9373, 0.9176]`。
- `alpha` 使用 `0...1` 数值，最多保留 4 位小数。
- `hex` 只表示 RGB，不表示 alpha。
- `hex` 统一使用带 `#` 前缀的大写 6 位 RGB 格式，例如 `#F5EFEA`。
- `hex` 必须由 `components` 按 8-bit RGB 舍入规则反推得到；如果二者不一致，以 `components` 和 `alpha` 为准。
- v1 中 token 文件不允许包含 theme 声明的 contracts 之外的额外 token。需要新增 token 时，先修改或新增 contract。

`*.contract.json` 是 ThemeFoundry 自定义格式：

- 不使用 `.tokens.json` 后缀。
- 不声明为 DTCG token 文件。
- 不包含 `$value`。
- 多个 contract 可以声明相同 token path，但相同 path 的 `type` 必须一致。消费方校验时按所有 contract token path 的并集处理。

## 实施步骤

1. 创建目录结构。
2. 创建 `contracts/core.contract.json`。
3. 创建 `themes.json`，登记 contract id/path、四个主题、每个主题实现的 contract 和 light/dark 文件路径。
4. 从 Sudoku-Demo 的 ThemeCatalog 迁移四套主题色值。
5. 为每个 light/dark 文件补齐 core contract 的 11 个 token。
6. 按固定舍入规则检查 token path、theme id、mode、hex 和 components 是否一致。
7. 在 README 中说明仓库职责、目录结构和 DTCG 对齐策略。

## 验收标准

- `themes.json` 中的所有路径都能在仓库中找到。
- `themes.json` 顶层 `contracts` 中的每个 id 都唯一。
- 每个 theme 的 `contracts` 只能引用 `themes.json` 顶层已声明的 contract id。
- 每个主题都包含 light 和 dark 两个 mode。
- 每个 mode 都实现该 theme 声明的所有 contract 中的全部 token。
- 每个 mode 都不包含该 theme 声明的 contracts 之外的额外 token。
- 所有 `.tokens.json` 文件都是合法 JSON。
- 所有 color token 都有 `colorSpace`、`components`、`alpha`、`hex`。
- 所有 color token 的 `hex` 都是带 `#` 前缀的大写 6 位 RGB 格式。
- 所有 color token 的 `components` 与 `hex` 按固定舍入规则一致。
- theme 声明的多个 contract 如果包含重复 token path，重复 path 的 `type` 必须一致。
- token 文件不重复 contract 中的 description。
- token key 中不出现 `.`。
- 仓库中不出现生成产物或消费方专用代码。

## 后续扩展

后续如果需要扩展，优先新增 contract，而不是修改现有 token 语义：

```text
contracts/
  core.contract.json
  game-sudoku.contract.json
  reader.contract.json
  editor.contract.json
```

新增领域 contract 时，先在 `themes.json` 顶层 `contracts` 数组中登记 id/path，再在需要支持该领域的 theme 条目中追加对应 contract id。token 文件仍只声明 theme id 和 mode，不声明 contract。
