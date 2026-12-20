# 个人主页

一个文件的就是整个站：`index.html` 里带着全部 CSS 和 JS，内容全在 `content.json`。没有构建步骤，没有 CDN，没有后端。

```
index.html      页面本体，改样式或逻辑才需要动
content.json    所有文字和链接，日常只改这个
icons/          平台图标（可选）
avatar/         头像（可选，自己新建这个文件夹）
```

## 改内容

打开 `content.json`，改完保存、推上去就是新的页面。

```json
{
  "name": "Xiaohez",
  "tagline": ["第一段简介", "第二段简介"],
  "now": "最近在做什么",
  "avatar": "me.png"
}
```

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `name` | 字符串 | 昵称，同时作为网页标题 |
| `tagline` | 字符串或字符串数组 | 简介；数组里每一项是一段 |
| `now` | 字符串 | 一句话状态，不填就不显示胶囊 |
| `avatar` | 字符串 | 头像文件名，见下面「头像」 |
| `repos` | 数组 | 仓库卡片，每项 `{title, desc, url, tags[]}`，`tags` 可省 |
| `sections` | 数组 | 额外分区，见下面「分区」 |
| `accounts` | 数组 | 平台账号，每项 `{platform, handle, url, icon}`，`handle` 和 `icon` 可省 |
| `minecraft` | 对象 | `{ "server": "地址", "label": "显示名" }`，填了才查服务器状态 |
| `footer` | 字符串 | 页脚一句话，可留空 |
| `updated` | 字符串 | 右下角显示的更新日期 |

`accounts` 的 `icon` 只写文件名，比如 `"github.png"`，程序会去 `icons/` 里找。没填图标就显示平台名首字母，图标文件不存在也自动退回首字母，不会出现破图。

## 头像

新建 `avatar/` 文件夹，把图片放进去（建议 256×256 的正方形，png 或 jpg），然后 `content.json` 里写 `"avatar": "me.png"`。不填或者图片丢了，头像位置会显示昵称首字母的渐变色圆形。

## 分区

`sections` 是一个数组，按顺序从上到下显示。每项至少要有 `type`，`title` 可省。类型不认识、内容为空、或者少了关键字段，那一整块直接不显示，不会留下空标题。

```json
"sections": [
  { "type": "text",  "title": "关于", "body": "第一段\n第二段" },
  { "type": "links", "title": "入口", "items": [
      { "name": "GitHub", "url": "https://github.com/xiaohezawa", "icon": "github.png" },
      { "name": "B站", "url": "https://space.bilibili.com/3546875737147592", "icon": "bilibili.png" }
  ] },
  { "type": "list",  "title": "环境", "items": [
      { "label": "语言", "value": "Java / Python" }
  ] },
  { "type": "cards", "title": "在写的东西", "items": [
      { "title": "个人主页", "desc": "深色单页", "url": "https://github.com/xiaohezawa/xiaohezawa.github.io", "tags": ["HTML"] }
  ] },
  { "type": "stack", "title": "技术栈", "items": [
      { "label": "Java", "value": 70 }
  ] }
]
```

| type | 用途 |
| --- | --- |
| `text` | 纯文本段落，`body` 里的 `\n` 会保留为换行 |
| `links` | 一行一个链接，图标规则和 `accounts` 一样 |
| `list` | 左边标签右边值的键值列表 |
| `cards` | 卡片网格，字段和 `repos` 一致，`url` 可省 |
| `stack` | 进度条，`value` 是 0 到 100 的数字 |

## 页面上那几个小组件

- **时钟**：固定上海时间，时和秒都在走，不依赖系统时区。
- **仓库 star 和最近更新**：只对 `repos` 里 `github.com` 的链接生效，走公开接口，结果在同一标签页里缓存 30 分钟，用完就按缓存显示，不会一直请求。
- **Minecraft 服务器状态**：填了 `minecraft.server` 才会出现，显示在线人数和版本。
- **简介打字机、进度条动画**：系统开了「减少动态效果」时直接显示最终状态，不播放。

请求都是 7 秒超时，失败就静默隐藏对应的那一块，页面上不会留空壳。

## 本地看

```bash
python3 -m http.server 8000
```

然后打开 `http://localhost:8000`。直接用 `file://` 双击打开会读不到 `content.json`，页面顶部会提示原因并显示一份占位内容，不会白屏。

## 部署

仓库 Settings → Pages，Source 选 `Deploy from a branch`，Branch 选 `main`、目录选 `/ (root)`，保存后等一两分钟。

推送之后 CDN 大概还要几分钟才刷到新内容，看到旧页面先等一下，或者换个无痕窗口。
