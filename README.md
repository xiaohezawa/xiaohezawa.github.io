# 个人主页

纯静态单页。`index.html` 里 CSS 和 JS 全部内联，不引任何 CDN，断网也能打开。页面内容一律从 `content.json` 读，改文字、加仓库、加平台账号都不用碰代码。

## 目录

```
index.html          页面本体（样式 + 渲染逻辑，无注释）
content.json        全部内容
icons/              平台图标 png（GitHub / Bilibili / QQ / 邮箱）
组件语法说明.md      组件怎么拼，以及旧版样式怎么用新组件表达
README.md           这个文件
```

## 本地看

```bash
python3 -m http.server 8000
```

然后开 <http://127.0.0.1:8000/>。

不要双击用 `file://` 打开：浏览器会拦掉对 `content.json` 的请求，页面会显示一块「读取 content.json 失败」的提示条和一份示例内容，不会白屏，但那不是你的真实内容。

## 改内容

全在 `content.json`：

- `meta.title` / `meta.description`：浏览器标题和描述。
- `name`、`tagline`、`now`：昵称、简介、一句话状态。`now` 留空就不显示那个小胶囊。
- `repos[]`：`{title, desc, url, tags?}`，仓库卡片，`tags` 是字符串数组。
- `accounts[]`：`{platform, handle?, url, icon?}`，平台账号。**想加几个平台就加几项**，不用改页面。
- `footer`、`updated`：页脚文字和更新时间。

`accounts` 里的 `icon` 写相对文件名，比如 `"github.png"`，对应 `icons/github.png`。

```json
"accounts": [
  { "platform": "GitHub", "handle": "@xiaohezawa", "url": "https://github.com/xiaohezawa", "icon": "github.png" },
  { "platform": "Bilibili", "handle": "UID 3546875737147592", "url": "https://space.bilibili.com/3546875737147592", "icon": "bilibili.png" },
  { "platform": "邮箱", "url": "mailto:jwpypy@qq.com", "icon": "qq.png" },
  { "platform": "Steam", "url": "https://steamcommunity.com/id/xxx" }
]
```

最后那一项故意没写 `icon`：没图标时用平台名首字母（`S`）顶上，不会出现破图。

字段少了、数组空了，对应板块整块不渲染，也不会留一个空标题。

## 加图标

1. 把 png 丢进 `icons/`，建议正方形、64×64 或 128×128，透明底。
2. 在 `content.json` 的对应账号里写 `"icon": "文件名.png"`。
3. 文件名只用小写字母、数字、连字符，别带空格和中文。

## 开 Pages

仓库 Settings → Pages → Source 选 `Deploy from a branch`，分支 `main`、目录 `/ (root)`，保存。等一两分钟访问 `https://<用户名>.github.io/`。

根目录的 `CNAME`（如果绑了域名）和 `.nojekyll` 要留着，删了会影响到域名和静态文件识别。之后每次 `git push` 上去，GitHub 大约要 1 分钟构建，中间可能要 10 分钟才全量刷新到 CDN 节点，刚推完看不到改动是正常的。

## 兼容性

深色为默认，系统切浅色会自动走浅色配色。字体用系统字体栈，图标是 png 或文字（不用 emoji）。移动端优先，390 / 768 / 1280 / 1920 四档都验过。`prefers-reduced-motion` 下动效全部关闭。