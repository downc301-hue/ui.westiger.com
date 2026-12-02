[🇰🇷 한국어](README.ko.md) · [🇺🇸 English](README.md) · [🇨🇳 简体中文](README.zh-CN.md)

# Lucian UX/UI Prompt

![Lucian UX/UI Prompt：480 个可交互 UI 元素](.github/cover.png)

收录 480 个可以直接上手体验的交互 UI 元素，你可以把它们作为 AI 提示词或可直接运行的代码带进自己的项目：80 个常用必备元素（Google 与社交登录、Cookie 横幅、定价、FAQ、结账，以及提示词输入框、@提及选择器、智能体步骤等 AI 界面模式）、200 个网站区块与动画、200 个界面部件，从按钮、图表到工作流界面应有尽有。每个元素都支持明暗主题、鼠标/触摸/键盘操作，以及"减少动态效果"设置。零外部依赖。

**在线演示库：[lucianlabs.dev/uxui-prompt](https://lucianlabs.dev/uxui-prompt/)**

## 包含什么

全部 480 个元素集中在一个库中，按 27 个分类归档。元素编号能告诉你它属于哪一类：

| 编号 | 类别 | 示例 |
| --- | --- | --- |
| 401–480 | **必备元素**（新增）：专注单一组件、可直接用于生产 | Google 登录 · 社交登录（Kakao、Naver、Apple、Google） · 邮箱登录 · 注册 · Cookie 横幅与偏好设置 · 条款同意 · 页头 · 页脚 · 首屏 Hero · 定价 · FAQ · Toast 提示 · 确认弹窗 · 日期选择器 · 文件上传 · 商品卡片 · 迷你购物车 · 韩国支付方式 · 优惠券 · 提示词输入框 · @提及选择器 · 思考中文本 · 智能体任务步骤 · 工具执行审批 · 滑动确认 · 签名板 · 表情选择器 · 颜色选择器 · PIN 数字键盘 |
| 201–400 | 网站区块与动效 | 文字动效 · 首屏与背景 · 导航 · 滚动动效 · 区块与内容 · 社会证明 · 电商与定价 · 表单与输入 · App 界面 · 建站工具 · 光标与悬停 · 促销与奖励 · 数据动效 |
| 001–200 | 界面部件与工作界面 | 按钮 · 开关与选择器 · 输入与搜索 · 菜单与标签页 · 卡片与内容 · 登录与注册 · 提示与反馈 · 加载与进度 · 空状态与错误状态 · 小组件与图表 · 布局、日程与设计 · 文档与数据编辑 · 分析与数据 · 工作流与系统 |

在演示库中，**全部**列表先展示 80 个必备元素，然后是网站最常用的部分（Cookie 同意、页头、首屏、行动号召按钮、FAQ、定价、用户评价、页脚），接着是表单和电商部件、App 界面、促销、图表、展示特效和专用工具。排序规则写在 [`src/popular.json`](src/popular.json) 中。你可以用顶部的分类标签筛选，把喜欢的元素收藏到侧边栏的**已保存**里，也可以用底部的搜索框按英文或韩文搜索。

## 使用方法

1. 打开演示库，试玩某个元素。元素滚动进入视野时会自动播放一段演示，你也可以随时接管操作。点击卡片上的放大图标或 **Reels**，可以全屏浏览元素。
2. 点击卡片下方的 **Claude** 或 **Codex** 按钮。按钮会变成 **Copied（已复制）**：提示词中包含该元素的完整可运行代码以及移植说明。
3. 把它粘贴到你的 AI 编程工具（Claude Code、Codex、Cursor 等）中，填好 `[Insertion point]`（若要替换现有内容，还要填 `[Replacement target]`），然后发送。

智能体会先检查你的框架、样式和主题方案，再把元素移植成组件，将 `--ux-*` 颜色令牌映射到你的主题变量，并报告它改了哪些文件、哪些地方无法验证。

如果你想自己移植，点击卡片上的 **Copy code（复制代码）** 即可获得原始 HTML、CSS 和 JS。点击卡片名称可以先阅读提示词和代码；**Download code（下载代码）** 则会保存一个带主题切换按钮的独立 HTML 文件。

卡片上的书签按钮会把元素存到侧边栏的**已保存**中（保存在浏览器本地，无需账号）。太阳/月亮按钮只切换当前卡片的明暗主题。

要直达某个元素，只需在网址后加上编号：`https://lucianlabs.dev/uxui-prompt/#001`。

## 在 AI 编程智能体中使用

安装 [lucian-uxui 技能](https://github.com/Seokwoooo/lucian-uxui)，你的智能体就能自行检索素材库并移植元素：

```sh
npx skills add Seokwoooo/lucian-uxui
```

然后可以这样提问："用 lucian-uxui 技能为我的咖啡订阅服务做一个落地页，优先使用里面的元素。"该技能读取的是 [`api/v1/`](api/v1) 中的静态数据，这些数据由 `src/elements` 生成，同时也可以从 `https://lucianlabs.dev/uxui-prompt/api/v1/` 获取。

## 本地运行

只需要 Node.js，无需安装任何依赖包。

```sh
git clone https://github.com/Seokwoooo/lucian-uxui-prompt.git
cd lucian-uxui-prompt
node src/build.mjs
open prompt-uxui-lab/index.html
```

构建过程会检查每一个元素，并把整个演示库写进一个独立的自包含 HTML 文件。

## 元素文件格式

每个元素对应一个单独文件：`src/elements/NNN-slug.html`。编号 `001`–`200` 是界面部件，`201`–`400` 是网站区块与动效，`401`–`480` 是必备元素。

```html
<!-- @meta {"title":"…","category":"버튼","summary":"…","hint":"…","shape":"square","tags":["button"]} -->
<!-- @demo [["wait",400],["tap",".u001-btn"],["wait",1200]] -->
<!-- @en {"title":"…","summary":"…","hint":"…","map":[["계속하기","Continue"]]} -->
<style>.u001{…} .u001-btn{…}</style>
<div class="ux u001">…</div>
<script>(() => { const root = document.currentScript.previousElementSibling; … })();</script>
```

- `@meta`：标题、分类、说明和提示文案。原文语言为韩语，`category` 必须是 [`src/build.mjs`](src/build.mjs) 中列出的分类之一。可选字段：`shape`（`square` 方形或 `tall` 竖长卡片）、`hue` 与 `hue2`（卡片光晕颜色，缺省时采用分类默认色）、`fluid`（元素宽度跟随容器）。
- `@demo`：自动演示的步骤，支持 `wait`、`tap`、`hold`、`hover`、`leave`、`glide`、`drag`、`key`、`type`、`erase`、`set`、`scroll`、`reset` 和 `js`。
- `@en`：英文标题与说明，以及一份字符串映射表，用于把元素代码中的文案本地化为英文。
- 所有 CSS 选择器都限定在 `.uNNN` 作用域内，`@property` 名称以 `--uNNN-` 开头，脚本通过 `document.currentScript` 找到自己的根节点，因此元素之间不会互相污染。
- 颜色只允许来自 [`src/tokens.css`](src/tokens.css) 中的 `--ux-*` 令牌，该令牌同时定义了浅色和深色两套取值。
- [`src/order.json`](src/order.json) 决定同一集合内的展示顺序，完成度最高的元素排在前面。文件中列出的集合，其每个元素都必须且只能出现一次。

`node src/build.mjs` 会拒绝任何违反上述规则的文件。

## 许可证

[MIT](LICENSE) © 2026 Seokwoooo。你可以在个人和商业项目中自由使用这些元素。从演示库复制的代码开头会有一行注明来源和许可证的注释，请在你的文件中保留它。
