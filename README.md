# 个人主页

纯静态单页。`index.html` 里 CSS 和 JS 全部内联，不引任何 CDN，断网也能打开。页面内容一律从 `content.json` 读，改文字、加仓库、加平台账号、加服务器都不用碰代码。

## 目录

```
index.html          页面本体（样式 + 渲染逻辑，无注释）
content.json        全部内容：meta / theme / sources / composites / blocks
icons/              图标 png（GitHub / Bilibili / QQ / 邮箱 / 五台服务器）
avatar/             头像 avatar.png；另有一张 bg-sample.png 测试用
background/         整页背景图（bg.jpg）
组件语法说明.md      字段、组件、数据源、可选字段收缩的完整写法
README.md           这个文件
```

## 本地看

```bash
python3 -m http.server 8000
```

然后开 <http://127.0.0.1:8000/>。实时块（天气、服务器在线、MC 新 issue）需要联网。

不要双击用 `file://` 打开：浏览器会拦掉对 `content.json` 的请求，页面顶部会出现「读取 content.json 失败」提示条并显示一份内置占位内容，不会白屏，但那不是你的真实内容。

## 改内容

`content.json` 分五块，细节见 `组件语法说明.md`：

- `meta`：浏览器标题 `title`、描述 `description`、头像 `avatar`。
- `theme`：深色预设 `dark`、点缀色 `#7fa8a0`、圆角与间距尺度；系统切浅色时自动走浅色兜底。
- `sources`：实时数据源（时钟、天气、5 台 MC 服务器、MC 新 issue）。
- `composites`：可复用模板（`clockCard` / `weatherCard` / `serverCard` / `issueCard`）。
- `blocks`：页面正文。外面是左右两栏，左栏宽屏吸顶（头像昵称、简介、时钟、天气、找到我），右栏是「状态」「仓库」「这个页面」「技术栈」「找到我」几个分组。

常见改动：

| 想改什么 | 改哪里 |
| --- | --- |
| 昵称 / 状态胶囊「活着」 | `blocks[0].children[0]` 里的 `text(style:title)` 和 `chip` |
| 简介 | 左栏那个 `text(style:muted)` 的 `content` |
| 头像 | `meta.avatar` 填 `"avatar/me.png"`，图片放进 `avatar/` |
| 仓库卡片 | 右栏「仓库」分组里的 `group(surface:card, href)`，改标题、简介、`href`、`chip` 标签；不想要就删掉那一项 |
| 找到我 / 平台账号 | 两处「找到我」（左栏和正文末尾各一份，用 `wideOnly` / `wideHidden` 控制显示），改每项的 `href`、`text(strong)`、`text(micro)` 和 `icon(src)` |
| 页脚日期 | 右栏最后一个 `text("2026-12-20")` |
| 上海天气 | `sources.weather` 的 `url` 坐标与 `map`；`composites.weatherCard` 控制显示 |
| MC 新 issue | `sources.mojira`，POST 查 `project = MC AND created >= -1d` 的数量 |

字段少了、数组空了，对应板块整块不渲染，不会留空标题；某一行里某个值取不到，这一小段连分隔符、单位一起消失（见 `组件语法说明.md` §4.1）。

## 服务器卡

右栏「状态」分组里是 5 张同一模板 `serverCard` 的卡，按顺序：

1. `mc` — 常玩的服务器w，查询 `x.mc9.city`
2. `mc_hypixel` — Hypixel，`mc.hypixel.net`
3. `mc_arona` — AronaServer，`arona.top`
4. `mc_wynn` — Wynncraft，`play.wynncraft.com`
5. `mc_3c3u` — 3C3U，`3c3u.org`

全部走 `https://api.mcsrvstat.us/3/<host>`。卡片只显示在不在线：在线「在线」、离线「离线」、请求中「检测中」，**不测、不显示延迟**。标题行是 `昵称 · 地址`，地址取自该源 `map.host`；人数直接取接口的 `players.online` / `players.max`，两个都有显示 `12 / 100 人`，只有 online 显示 `12 人`，都没有就不显示，不拿 0 充数。

想加一台：复制一份 `sources.mc_*`，改 `url`、`map.name`、`map.host`、`map.icon`，再看 `组件语法说明.md` §5.1 加一行 `use`。

> `map.host` 要填 MC 服务器的连接地址（`mc.hypixel.net` 这种），不要填 frp 面板域名。`x.mc9.city` 的接口返回里 `hostname` 是 `frp-web.com`，那是中转域名，页面显示的是你配置的 `host`。

## 加图标与头像

- 平台图标：png 放进 `icons/`，在对应 `icon` 字段写 `icons/xxx.png`（账号行是 `src`，服务器是 `map.icon`）。留空或删掉就显示首字，不出现破图。
- 头像：图片放进 `avatar/`，`meta.avatar` 写 `avatar/me.png`；`""`、`null`、缺字段都是昵称首字母圆形。
- 建议正方形、64×64 或 128×128、透明底；文件名只用小写字母、数字、连字符，别带空格和中文。

## 背景图与毛玻璃

在 `content.json` 开头、`formatVersion` 下面加一行就行：

```json
{
  "formatVersion": 2,
  "background": "background/bg.jpg",
  "meta": { }
}
```

设了 `background` 以后：图片 `cover` 铺满视口并稍微模糊，头部和所有卡片自动变成毛玻璃（半透明 + 背景模糊 + 细描边），背景颜色从卡片里透出来。留空 `""` 或删掉这一行就是现在的纯深色底，观感不变。

细节可调（都在 `theme` 里，不写就用默认值）：

| 字段 | 默认 | 作用 |
| --- | --- | --- |
| `glass` | 有背景图时自动开 | 卡片毛玻璃开关；填 `false` 变成「有背景图、卡片实心」 |
| `blur` | 18 | 卡片玻璃的模糊半径（px） |
| `bgBlur` | 18 | 背景图本身的模糊半径（px）；填 `0` 不做实时模糊（本仓库的 `bg.jpg` 已经预先模糊好，所以是 0） |
| `veil` | 0.5 | 背景图上那层暗色遮罩浓度（0–1），背景图很亮就调高 |

路径写错或者图挂了不会报错，页面静默退回纯深色底。仓库自带的 `background/bg.jpg` 就是现在用的壁纸（已预模糊，原图是同目录的 `bg-original.jpg`，页面不引用），想换就把自己的图丢进 `background/`（或 `avatar/`）再改这一行。

## 开 Pages

仓库 Settings → Pages → Source 选 `Deploy from a branch`，分支 `main`、目录 `/ (root)`，保存，访问 `https://xiaohezawa.github.io/`。

根目录的 `CNAME`（如果绑了域名）和 `.nojekyll` 要留着，删了会影响自定义域名和静态文件识别。之后每次 `git push`，GitHub 大约 1 分钟构建，CDN 全量刷新可能要 10 分钟，刚推完看不到改动是正常的。

## 兼容性

深色为默认，系统切浅色会自动走浅色配色。字体用系统字体栈；图标是 png 或文字（天气图标是 emoji 字形，其余不用 emoji）。移动端优先，390 / 768 / 1280 / 1920 四档验过。`prefers-reduced-motion` 下动效全部关闭。
