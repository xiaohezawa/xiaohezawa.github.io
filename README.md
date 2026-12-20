# 个人主页

纯静态单页，访问地址 <https://xiaohezawa.github.io/>。`index.html` 的 CSS 与 JS 全部内联，不引任何 CDN，断网也能打开；页面内容一律从 `content.json` 读取，改文字、加仓库、加账号、加服务器都不用碰代码。

## 目录

```
index.html           页面本体（样式 + 渲染逻辑）
content.json         全部内容：meta / theme / sources / composites / blocks
icons/               图标 png（GitHub / Bilibili / QQ / 邮箱 / 五台服务器）
avatar/              头像 avatar.png，另有 bg-sample.png 作测试用
background/          整页背景图 bg.jpg，原图 bg-original.jpg（页面不引用）
组件语法说明.md       字段、组件、数据源、可选字段收缩的完整写法
```

## 本地预览

```bash
python3 -m http.server 8000
```

然后打开 <http://127.0.0.1:8000/>。天气、服务器在线、MC 新 issue 这些实时块需要联网；用 `file://` 直接双击打开会被浏览器拦掉对 `content.json` 的请求，页面会退回内置占位内容。

## 改内容

`content.json` 分五块，细节见 `组件语法说明.md`：

- `meta`：浏览器标题 `title`、描述 `description`、头像 `avatar`。
- `theme`：深色预设 `dark`、点缀色 `#7fa8a0`、圆角与间距尺度；系统切浅色时自动走浅色兜底。
- `sources`：实时数据源（时钟、天气、五台 MC 服务器、MC 新 issue）。
- `composites`：可复用模板（`clockCard` / `weatherCard` / `serverCard` / `issueCard`）。
- `blocks`：页面正文。宽屏左右两栏，左栏吸顶（头像昵称、简介、时钟、天气、找到我），右栏是「状态」「仓库」「这个页面」「技术栈」「找到我」。

常见改动：

| 想改什么 | 改哪里 |
| --- | --- |
| 昵称 / 状态胶囊 | `blocks[0].children[0]` 里的 `text(style:title)` 和 `chip` |
| 简介 | 左栏 `text(style:muted)` 的 `content` |
| 头像 | `meta.avatar` 填 `"avatar/me.png"`，图片放进 `avatar/` |
| 仓库卡片 | 右栏「仓库」分组的 `group(surface:card, href)`，改标题、简介、`href`、`chip` |
| 找到我 / 平台账号 | 左栏与文末各一份，用 `wideOnly` / `wideHidden` 控制显示，改 `href`、`text(strong)`、`text(micro)`、`icon(src)` |
| 页脚日期 | 右栏最后一个 `text(...)` |
| 上海天气 | `sources.weather` 的 `url` 坐标与 `map` |
| MC 新 issue | `sources.mojira`，POST 查 `project = MC AND created >= -1d` 的数量 |

字段缺失或数组为空时对应板块整块不渲染，不会留空标题；某一行里某个值取不到，这一小段连分隔符、单位一起消失。

## 服务器卡

右栏「状态」分组是五张同一模板 `serverCard` 的卡：

1. `mc` — `x.mc9.city`
2. `mc_hypixel` — Hypixel，`mc.hypixel.net`
3. `mc_arona` — AronaServer，`arona.top`
4. `mc_wynn` — Wynncraft，`play.wynncraft.com`
5. `mc_3c3u` — 3C3U，`3c3u.org`

全部走 `https://api.mcsrvstat.us/3/<host>`，只显示在不在线，不测延迟。标题行是 `昵称 · 地址`，地址取自该源的 `map.host`；人数取接口的 `players.online` / `players.max`，缺哪个就不显示哪个。

新增一台：复制一份 `sources.mc_*`，改 `url`、`map.name`、`map.host`、`map.icon`，再按 `组件语法说明.md` §5.1 加一行 `use`。

> `map.host` 要填 MC 服务器的连接地址（`mc.hypixel.net` 这种），不要填 frp 面板域名。`x.mc9.city` 的接口返回里 `hostname` 是 `frp-web.com`，那是中转域名，页面显示的是配置里的 `host`。

## 图标与头像

- 平台图标：png 放进 `icons/`，在对应字段写 `icons/xxx.png`（账号行是 `src`，服务器是 `map.icon`）。留空或删掉就显示首字，不会破图。
- 头像：图片放进 `avatar/`，`meta.avatar` 写 `avatar/me.png`；`""`、`null`、缺字段都退回昵称首字母圆形。
- 建议正方形、64×64 或 128×128、透明底；文件名只用小写字母、数字、连字符。

## 背景图与毛玻璃

在 `content.json` 开头、`formatVersion` 下面加一行：

```json
{
  "formatVersion": 2,
  "background": "background/bg.jpg",
  "meta": { }
}
```

设了 `background` 后，图片 `cover` 铺满视口并轻微模糊，头部与所有卡片自动变成毛玻璃（半透明 + 背景模糊 + 细描边）。留空 `""` 或删掉这一行就是纯深色底。

细节都在 `theme` 里，不写用默认值：

| 字段 | 默认 | 作用 |
| --- | --- | --- |
| `glass` | 有背景图时自动开 | 卡片毛玻璃开关；`false` 变成「有背景图、卡片实心」 |
| `blur` | 18 | 卡片玻璃的模糊半径（px） |
| `bgBlur` | 18 | 背景图本身的模糊半径（px）；填 `0` 不做实时模糊，本仓库的 `bg.jpg` 已预先模糊好，所以是 0 |
| `veil` | 0.5 | 背景图上暗色遮罩浓度（0–1），背景图很亮就调高 |

路径写错或图挂了不会报错，页面静默退回纯深色底。换背景把自己的图丢进 `background/` 再改这一行即可。

## 部署

仓库 Settings → Pages → Source 选 `Deploy from a branch`，分支 `main`、目录 `/ (root)`。根目录的 `CNAME`（自定义域名）和 `.nojekyll` 不要删。之后每次 `git push`，GitHub 约 1 分钟构建，CDN 全量刷新可能要 10 分钟，刚推完看不到改动是正常的。

兼容性：深色为默认，系统切浅色时自动走浅色配色；字体用系统字体栈，图标用 png 或文字；移动端优先。
