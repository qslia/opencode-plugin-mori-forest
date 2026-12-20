# Mori Forest 主题修改说明

## 修改文件

- `C:\Users\qslia\.config\opencode\plugins\mori-forest\init.js`

## 问题原因

OpenCode Desktop 中，AI 回答里的命令/代码块背景使用了 `background-stronger` 这个主题 token。
原来的 Mori Forest 主题没有在 `overrides` 中定义它，因此回退到了 OpenCode 默认浅色主题的
`#fcfcfc`，导致命令/代码块看起来是纯白色。

## 修改内容

在 `moriForest.overrides` 中新增了代码块背景色，并同步调整了代码高亮及次级文字颜色，保证在墨绿色背景上的可读性：

| Token | 修改后颜色 | 说明 |
| --- | --- | --- |
| `background-stronger` | `#449565` | 命令/代码块背景改为墨绿色 |
| `text-text-muted` | `#0b2416` | 次级文字/无语言代码块文字加深 |
| `syntax-comment` | `#0b2416` | 注释 |
| `syntax-keyword` | `#0a1a28` | 关键字 |
| `syntax-string` | `#071a10` | 字符串 |
| `syntax-primitive` | `#1e1404` | 函数/原始类型 |
| `syntax-variable` | `#06120b` | 变量 |
| `syntax-property` | `#051713` | 属性 |
| `syntax-type` | `#241603` | 类型 |
| `syntax-constant` | `#1e1404` | 常量 |
| `syntax-operator` | `#0a2015` | 运算符 |
| `syntax-punctuation` | `#0b2416` | 标点 |
| `syntax-object` | `#06120b` | 对象 |

## Light / Dark 统一

后续将当前 light mode 解析后的完整 124 个主题 token 固定写入 `init.js` 的 `overrides`，并让
`light` 和 `dark` 共用同一份 token 表。这样无论 OpenCode Desktop 处于 light mode 还是 dark
mode，Mori Forest 的配色都完全一致，不再随 `dark` 参数生成不同颜色。

## 为什么这样 light 和 dark 会一致

OpenCode Desktop 加载插件主题时，会对同一个 `ThemeVariant` 分别调用两次解析：

    resolve_theme_variant(variant, dark = false)  // light mode
    resolve_theme_variant(variant, dark = true)   // dark mode

在解析 `palette` 时，`dark` 参数会参与颜色计算。例如 v2.6.4 的插件主题解析器会生成不同的值：

    surface_step = if dark { "#ffffff" } else { "#000000" }
    background-bg-deep    = mix(neutral, "#000000", if dark { 0.25 } else { 0.04 })
    background-bg-layer-01 = mix(neutral, surface_step, if dark { 0.04 } else { 0.03 })
    background-bg-layer-02 = mix(neutral, surface_step, if dark { 0.08 } else { 0.06 })
    background-bg-layer-03 = mix(neutral, surface_step, if dark { 0.12 } else { 0.10 })

所以即使 `light` 和 `dark` 指向同一个带 `palette` 的对象，解析后的结果仍然不同。此外，插件没有显式提供的 token 会由 Desktop 用默认主题补齐；light mode 补默认浅色主题，dark mode 补默认深色主题，也会产生差异。

现在改成只用固定的 `overrides`，不再提供会按 `dark` 参数计算的 `palette`，并且：

- 把当前 light mode 下最终生效的 82 个基础语义 token 固定为浅色值；
- 把插件主题自身使用的 58 个左右 token（背景、文字、语法高亮、markdown、状态色等）一并固定；
- 合并后一共 124 个固定 token，`light` 和 `dark` 引用的是同一个 `moriForest` 对象。

Desktop 的 `themes.rs` 在合并主题时会用插件的 token 覆盖基础主题的 token。由于这 124 个 token 已覆盖 light/dark 之间所有会变化的基础语义颜色，dark mode 原本的深色默认值也会被同一个浅色值覆盖。剩余的 147 个基础调色板颜色本身在所有模式下共享、不随模式变化。因此最终 light 和 dark 得到的完整 token 表完全相同。

已验证：解析器分别以 `dark = false` 和 `dark = true` 解析时，都输出 124 个 token，且两边的 key/value 完全相等。

## 生效方式

修改的是 OpenCode Desktop 插件主题，重新打开/重启 OpenCode Desktop（或重新加载主题）后生效。
