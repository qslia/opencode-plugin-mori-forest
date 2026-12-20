# Mori Forest 主题修改说明

## 修改文件

- `init.js`（同时同步到已安装插件：`C:\Users\qslia\.config\opencode\plugins\mori-forest\init.js`）
- `README.md`、`CHANGES.md`：同步颜色说明

## 问题原因

OpenCode Desktop 中，AI 回答里的命令/代码块背景使用了 `background-stronger` 这个主题 token。
原来的 Mori Forest 主题没有在 `overrides` 中定义它，因此回退到了 OpenCode 默认浅色主题的
`#fcfcfc`，导致命令/代码块看起来是纯白色。

## 修改内容

代码块背景最终改为中等明度的豆绿色 `#9bc4a1`：比之前的 `#449565` 明显提亮、不发黑，又比过亮的 `#d8e5da` 暗一档，接近 Mori Forest 页面底色 `#a9d2ae` 的灰绿体系，不会刺眼。同步调整代码高亮颜色，保证在中等亮度背景上的可读性。

| Token | 修改后颜色 | 说明 |
| --- | --- | --- |
| `background-stronger` | `#9bc4a1` | 命令/代码块背景，中等明度豆绿 |
| `text-base` | `#344c38` | 无语法着色代码文字（对比度 4.8:1） |
| `text-text-base` | `#0e1e10` | 主文字 / Shell 命令文字（对比度 8.9:1） |
| `text-text-muted` | `#0b2416` | 次级文字 / 纯文本代码块文字（对比度 8.5:1） |
| `syntax-comment` | `#354b3e` | 注释，灰绿低饱和 |
| `syntax-keyword` | `#1d4b68` | 关键字，雾蓝 |
| `syntax-string` | `#1e5036` | 字符串，豆绿 |
| `syntax-primitive` | `#15514d` | 函数 / 原始类型，青绿 |
| `syntax-variable` | `#1f3027` | 变量，深墨绿 |
| `syntax-property` | `#703a1c` | 属性，暖棕 |
| `syntax-type` | `#574310` | 类型，橄榄 |
| `syntax-constant` | `#6b2f5c` | 常量，灰紫 |
| `syntax-operator` | `#37483c` | 运算符，灰绿 |
| `syntax-punctuation` | `#37483c` | 标点，灰绿 |
| `syntax-object` | `#1f3027` | 对象，深墨绿 |
| `syntax-regexp` | `#374650` | 正则，蓝灰 |
| `syntax-info` | `#6a2f7a` | 信息提示，灰紫 |
| `syntax-diff-add` | `#1a5231` | Diff 新增，深豆绿 |
| `syntax-diff-delete` | `#82281d` | Diff 删除，砖红 |

上述代码高亮颜色在 `#9bc4a1` 背景上的对比度均达到 4.5:1 以上，整体保持 Mori Forest 的低饱和灰绿调性，避免纯白/过亮背景的眩光，也避免深墨绿背景的压抑感。

之前使用的 `#449565` 背景配合 `text-base`（`#3e5741`）时，未着色代码文字对比度只有约 2.17:1，各语法色也偏近黑色；改成 `#d8e5da` 后虽然对比度足够，但亮度太高、刺眼；最终取中间值 `#9bc4a1` 并重新压暗语法色与次级文字，让文字清楚且长时间阅读更舒适。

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
