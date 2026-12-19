# Claude 暖纸 · Web Themes

Claude · 暖纸网页主题的 Firefox WebExtension：包含站点颜色主题、全网阅读字体，以及 **Lumen / Folio** 两套可切换的新标签页与 Firefox 主页样式。

许可证：GPL-3.0-only（见 [LICENSE](LICENSE)）。

## 目录结构

| 路径 | 作用 |
| --- | --- |
| `palette.css` | 共享 `--claude-*` 色板与纸纹（同步自 Theme_Project 的 Firefox 阅读主题） |
| `themes.json` | 扩展元信息 + 主题注册表（名称、简介、版本、URL 匹配正则、令牌模式、默认开关、Stylus 兼容信息） |
| `themes/<id>.css` | 各主题的纯 CSS 源码（`/* @@TOKENS@@ */` 由构建脚本替换为 `--claude-*` 色板变量） |
| `src/manifest.template.json` | MV2 manifest 模板，`build.py` 注入名称/版本/ID |
| `src/shared.js` | 主题匹配、设置归一化、`storage.local` 读写等公共逻辑 |
| `src/content.js` | `document_start` 注入匹配主题的 `<style>`，监听设置变化实时启用/停用 |
| `src/background.js` | 安装/启动时初始化设置 |
| `src/popup.{html,css,js}` | 工具栏弹窗：总开关、各主题开关、当前站点暂停、新标签页样式切换、恢复默认 |
| `src/newtab.html` + `src/newtab-router.js` | 新标签页/主页路由：读取 `lumen.newtabTheme`，分发到 Lumen 或 Folio |
| `src/newtab-lumen.{html,css,js}` | **Lumen** 样式：Nocturne / Gallery 明暗切换、动态星野 Canvas、天体仪轨道盘、Literata 大时钟、玻璃搜索框、常用站点与引语 |
| `src/newtab-folio.{html,css,js}` | **Folio** 样式：暖纸编辑/植物标本版画风格，Day / Lamp 暖光明暗，日历印章、活版硬阴影卡片、植物标本卡与引语 |
| `src/icons/` | 扩展与工具栏图标（像素风暖纸卷轴，48 / 96 PNG） |
| `design/icon.aseprite` | 图标 Aseprite 源文件（24×24 像素画，图层 `paper` / `rods` / `details` / `tassel`，色板 14 色）；`design/icon-preview.png` 为 8× 预览 |
| `build.py` | 生成 `dist/`（含 `generated/themes.js`、主题 CSS、manifest、XPI 包） |
| `SOURCE_BUILD.md` | AMO 源码包构建说明 |
| `dist/` | 构建产物（已 gitignore；运行构建后生成） |

## 构建

```bash
python3 build.py
python3 build.py --check   # 校验 dist 是否与源码同步
```

要求：Python 3.10+，仅使用标准库；无需联网。

产物：

- `dist/manifest.json` 及完整扩展目录
- `dist/claude-paper-webthemes-<version>.xpi`

## 加载与安装

- **开发/临时使用**：Firefox 打开 `about:debugging#/runtime/this-firefox` →「临时载入附加组件」→ 选择 `dist/manifest.json` 或 XPI。重启 Firefox 后临时扩展会消失，需重新载入；临时扩展消失期间新标签页和主页会回退/失效，重新载入后恢复。
- **长期使用**：正式版 Firefox 强制扩展签名，未签名 XPI 不能持久安装（`xpinstall.signatures.required=false` 只在 ESR / Developer Edition / Nightly 生效）。需要走 AMO unlisted（自分发）签名，或换用可关闭签名校验的 Firefox 版本。`stylus/install.py` 也只能写入 Stylus 存储，不能安装未签名扩展。
- 若同时保留 Stylus 里的旧样式，请在 Stylus 中停用同名的 `Claude · 暖纸 — *` 样式，避免双份叠加。

### 永久安装：AMO unlisted 签名（推荐）

`dist/claude-paper-webthemes-<version>.xpi` 本身已经是一个可直接提交的扩展包（manifest 在根目录）。两种方式任选：

1. **网页上传，无需 API 凭证**：
   - 登录 Mozilla 账号后打开 <https://addons.mozilla.org/developers/>；
   - 选择「Submit a New Add-on」→ 分发方式选 **On your own / Self-distributed（unlisted）**；
   - 上传 `dist/claude-paper-webthemes-<version>.xpi`，按提示完成验证提交；
   - 构建脚本用到代码生成，源码问题选 **Yes**，上传源码包（包含 `README-SOURCE.md` 构建步骤）；
   - 在开发者中心的版本页面下载 AMO 返回的 **signed XPI**；
   - Firefox `about:addons` → 右上角齿轮 →「Install Add-on From File…」选择已签名 XPI。之后重启仍保留。
2. **命令行 `web-ext sign`**：
   - 在 <https://addons.mozilla.org/developers/addon/api/key/> 生成并复制 **JWT issuer** 与 **JWT secret**（secret 只显示一次）；
   - 先 `python3 build.py --no-zip` 生成不含 XPI 的干净 `dist/`，再运行（用环境变量传凭证，不要写进仓库）：
     ```bash
     AMO_JWT_ISSUER='user:...' AMO_JWT_SECRET='...' npx web-ext sign \
       --source-dir dist \
       --artifacts-dir signed \
       --channel unlisted \
       --api-key "$AMO_JWT_ISSUER" --api-secret "$AMO_JWT_SECRET"
     python3 build.py   # 恢复带 XPI 的 dist
     ```
   - 生成的 `signed/*.xpi` 就是已签名包，用「Install Add-on From File…」永久安装。

> 注意每次重新上传/签名都要把 `themes.json` 里的 `extension.version` 递增（版本号不能重复使用）；提交前确保 `dist` 已用最新 `build.py` 生成。

## 功能与设置

- 6 个主题：全局暖纸、Wikipedia、GitHub、Bilibili、Google、全网字体（Literata + LXGW WenKai Medium + Maple Mono NF CN）。
- 新标签页与主页：`chrome_url_overrides.newtab` 接管新标签页，`chrome_settings_overrides.homepage` 将 Firefox 主页设为同一入口；可在弹窗「新标签页 / 主页」里选择 **Lumen（夜空星图）** 或 **Folio（暖纸编辑）**，选择结果同步到 `settings.newtabTheme` 与 localStorage，路由页自动分发。两个页面都支持明暗主题、时钟/日期、常用站点（favicon + 字母回退）、多搜索引擎切换、`/` 或 `Ctrl/Cmd+K` 聚焦搜索与引语轮换。
- 弹窗左侧显示各主题类型（颜色/字体）；当前页面匹配的主题带「本页」标记。
- 开关即时生效（内容脚本监听 `storage.onChanged`，无需刷新页面）；当前站点可单独暂停全部主题；「恢复默认」重置设置。
- 设置存储：`browser.storage.local` 的 `settings` 对象：

```json
{
  "version": 1,
  "enabled": true,
  "themes": { "global": true, "wikipedia": true, "github": true, "bilibili": true, "google": true, "fonts": true },
  "disabledSites": { "example.com": true },
  "newtabTheme": "lumen"
}
```

## 添加新主题

1. 在 `themes/<id>.css` 写纯 CSS；如需色板变量，放一个 `/* @@TOKENS@@ */` 占位符。
2. 在 `themes.json` 的 `themes` 数组添加条目：
   - `id` / `name` / `shortName` / `description` / `version`
   - `defaultEnabled`
   - `match`：完整 URL 正则（`new RegExp(match).test(location.href)`）
   - `tokens`：`global` / `wikipedia` / `github` / `bilibili` / `google` / `null`
   - `stylus`：`{ "kind": "domain" | "regexp", "target": "..." }`（供 Theme_Project 的 Stylus 兼容导出使用）
3. `python3 build.py` 重新打包。

## 与 Theme_Project / Stylus 的关系

本仓库是网页主题、全网字体与 Lumen/Folio 新标签页的唯一源码。`Theme_Project` 中旧的 `stylus/` 只是兼容导出：它通过 `CLAUDE_PAPER_EXTENSION_REPO=/home/akagisan/AAAmySpace/Project/Original/claude-paper-webthemes`（默认同级目录）读取本仓库的主题源码生成 `.user.css` 与备份 JSON。

## License

GNU General Public License v3.0 only（GPL-3.0-only），详见 [LICENSE](LICENSE)。
