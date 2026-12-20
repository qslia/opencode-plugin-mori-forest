# Mori Forest 命令代码块变色：源码分析记录

## 分析目标

用户反馈：在 OpenCode Desktop 的 Mori Forest 主题下，当 AI 返回的回答里包含命令时，命令代码块会被渲染成纯白色，需要改为墨绿色。

## 参考源码来源

为确认实际渲染路径，临时克隆了以下源码用于只读分析：

- `https://github.com/anomalyco/opencode`
  - 当前安装版本：`v2.6.4`
  - 同时参考了 `dev` 分支的较新 theme resolver
- `https://github.com/anomalyco/rune`
  - 用于确认 Markdown 代码块和 shell 代码块的实际渲染逻辑

临时目录：

- `C:\Users\qslia\AppData\Local\Temp\opencode\opencode-src`
- `C:\Users\qslia\AppData\Local\Temp\opencode\rune-src`

未修改 OpenCode 本体安装文件。

## 关键发现

### 1. 实际生效的是插件主题，而不是 themes/mori-forest.json

查看 `packages/desktop/apps/desktop/src/shell/appearance/custom_themes.rs`：

- Desktop 解析自定义主题时使用的是：

      DesktopThemeFile {
          id,
          name,
          light: ThemeVariant,
          dark: ThemeVariant,
      }

- `ThemeVariant` 只认 `seeds`、`palette`、`overrides`、`v2Overrides` 这些字段。
- `C:\Users\qslia\.config\opencode\themes\mori-forest.json` 使用的是 `base` / `light` / `dark` 的完整 v2 主题格式，不符合 Desktop 的 `DesktopThemeFile` 结构，因此会被忽略。
- 真正生效的是：

      C:\Users\qslia\.config\opencode\plugins\mori-forest\init.js

### 2. 命令/代码块背景使用的是 background-stronger token

查看 `packages/desktop/crates/opencode-ui/src/palette.rs`：

- 代码块背景：

      let code_bg = c("background-stronger");

- 主文字颜色：

      let text = c("text-text-base");

- 缺失 token 时，`resolve_color` 会先回退到默认主题；如果还没有，则深色模式返回白色、浅色模式返回黑色。

查看 `packages/desktop/crates/opencode-ui/src/style.rs` 中的 `markdown_style`：

- 普通代码块背景：

      .code_block(p.code_bg, p.border)

- 未着色代码文字：

      .code_block_text(p.syntax.parameter)

- 纯文本代码块文字：

      .plain_code_text(p.muted)

- Shell 命令代码块：

      .shell_code(p.code_bg, p.border_muted, p.text)

也就是说，AI 回答中的命令代码块背景来自 `background-stronger`；Shell 语言代码块文字来自 `p.text`，即 `text-text-base`。

### 3. 为什么变成纯白色

原 `init.js` 的 `palette` 只包含 `neutral`、`ink`、`primary` 等种子颜色，`overrides` 里虽然定义了很多 `syntax-*`、`markdown-*`、`text-weak` 等 token，但没有定义 `background-stronger`。

查看 `packages/desktop/crates/opencode-plugin-runtime/src/theme.rs`（v2.6.4）：

- `resolve_theme_variant` 会根据 `palette` 写入：

      background-bg-base
      background-bg-deep
      background-bg-layer-01/02/03
      text-text-base
      text-strong
      ...

- 它不会写入 `background-stronger`。
- `overrides` 中的 key 会直接写入对应 token。

因此 `background-stronger` 缺失，最终回退到 OpenCode 默认浅色主题的 `#fcfcfc`，在 UI 中看起来就是纯白色代码块。

较新的 `dev` 分支 `packages/desktop/crates/opencode-plugin-runtime/src/theme/v1.rs` 中，浅色分支默认同样使用：

    put_rgb(tokens, "background-stronger", if dark { s.neutral[1] } else { [0xfc, 0xfc, 0xfc] });

所以即便升级到较新解析逻辑，如果不显式覆盖 `background-stronger`，浅色下仍然会回退到白色。

### 4. Rune Markdown 渲染路径确认

查看 `rune-src/crates/rune-kit-core/src/markdown/render/code.rs`：

- Shell fence 语言列表：

      ["bash", "sh", "shell", "zsh", "fish", "console", "terminal"]

- 纯文本 fence 语言列表：

      ["text", "txt", "plain", "plaintext"]

- 代码块颜色选择逻辑：

      Some(sh) => (sh.fill, sh.border, sh.text),
      None if plain => (s.code_block_fill, s.code_block_border, s.plain_code_text.or(s.code_text).unwrap_or(s.text)),
      None => (s.code_block_fill, s.code_block_border, s.code_text.unwrap_or(s.text)),

这与 `style.rs` 中的 `shell_code` / `code_block` 配置一致。

### 5. 实际界面取色验证

在 OpenCode Desktop 中打开临时 Markdown 预览，使用截图取色确认：

- 修改前代码块背景像素值：`#FCFCFC`
- 修改前命令文字主色：`#0E1E10`
- 预览文件：

      C:\Users\qslia\AppData\Local\Temp\opencode\theme-preview.md

这验证了“白色来自 `background-stronger` 缺失后的默认回退”这一判断。

## 修改方案

> 后续调整：用户反馈最初的 `#449565` 墨绿色背景过深、代码不易辨认；尝试原版 `--bg-island` `#d8e5da` 后又觉得太亮刺眼。最终采用中间明度的豆绿色 `#9bc4a1` 并重新调整语法色，当前最终取值见 `CHANGES.md` 和 `README.md`。

修改文件：

    C:\Users\qslia\.config\opencode\plugins\mori-forest\init.js

在 `moriForest.overrides` 中增加：

- `background-stronger: #449565`
  - 将命令/代码块背景从默认纯白色改为墨绿色。
- `text-text-muted: #0b2416`
  - 加深次级文字与纯文本代码块文字，保证在墨绿色背景上可读。
- 同时调整 `syntax-*` 高亮颜色为深色系，保持与墨绿色背景的对比度：
  - `syntax-comment: #0b2416`
  - `syntax-keyword: #0a1a28`
  - `syntax-string: #071a10`
  - `syntax-primitive: #1e1404`
  - `syntax-variable: #06120b`
  - `syntax-property: #051713`
  - `syntax-type: #241603`
  - `syntax-constant: #1e1404`
  - `syntax-operator: #0a2015`
  - `syntax-punctuation: #0b2416`
  - `syntax-object: #06120b`

## 生效方式

代码块背景色属于插件主题 token，修改 `init.js` 后需要重新打开/重启 OpenCode Desktop（或重新加载主题）才能稳定生效。

## 备注

上述源码只用于分析，没有对 OpenCode 安装目录或源码仓库做修改。当前实际改动仅涉及插件目录下的 `init.js`，以及说明文档。
