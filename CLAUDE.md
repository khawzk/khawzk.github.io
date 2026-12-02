# 作品集网站维护指南

## 定位
- 我是 Mark Khaw,GenAI solution architect,常驻吉隆坡
- 目标读者:新加坡 AI Solution Architect、FDE、应用 AI 岗的招聘方和用人经理
- 网站要在 30 秒内传达三件事:我是谁、我在 GenAI 做出过商业结果、我能动手做东西
- 核心主张:I turn model capability into numbers a customer can sign off on

## 硬规则(任何改动都不能违反)
- 不使用阿里云或任何前雇主、现雇主的 logo、品牌和内部名称
  (例如 "Telesales MYS"),项目一律用中性名称
  - 例外:经历、证书、做过的平台里写雇主和证书的真实名称(纯文字,如 "Alibaba Cloud")是事实,可以写
- 不公开在职公司的客户名称、具体消耗金额和内部业务数字,只用模糊说法
- 案例内容必须与事实一致:越南客户案例写 "cloned to a second region",
  两套环境、两朵云,不写具体是哪个地区。网站和 cv.pdf 都不出现 Hong Kong、Taiwan
- 任何要求输入 API key 的 demo,必须注明是个人项目(Personal project)、
  与所调用模型的提供方无关,以及 "Key stays in your browser"。
  不要用 "vendor" 这个说法;ModelStudio 现在的写法
  "Personal project, not affiliated with Alibaba Cloud. Your key stays in your browser…" 符合要求
- 不在页面代码里放任何 API key 或密钥
- 不确定的事实不要自己编,先问我

## 项目结构

纯静态站,没有 npm、没有打包步骤。GitHub Pages 自带的 Jekyll 负责构建(见"部署")。

| 路径 | 作用 |
| --- | --- |
| `index.html` | 首页。全部 CSS 和 JS 都内联在这一个文件里 |
| `cv.pdf` | "Download CV" 下载的简历(公开版,不含电话号码和内部数字) |
| `blog/index.html` | 笔记列表页 `/blog/`,带 All / English / 中文 筛选 |
| `_posts/` | 笔记文章,Markdown,文件名 `YYYY-MM-DD-英文短名.md`(中文版加 `-zh`) |
| `_layouts/default.html` | 笔记页面的外壳:导航、页脚、meta |
| `_layouts/post.html` | 单篇笔记:日期、标签、正文、"Read in English / 阅读中文版" 切换 |
| `_data/i18n.yml` | 笔记页面的中英界面文字和日期格式 |
| `assets/blog.css` | 笔记页面样式,颜色和字体变量与 `index.html` 相同 |
| `_config.yml` | Jekyll 配置:文章网址 `/blog/:year/:month/:title/`、RSS 插件、文章默认值 |
| `fx/index.html` | f(x) GPU 选卡页面 `/fx/`(仍是旧的紺地金泥配色,尚未改成首页的新风格):20 张卡的命名、显存×带宽地图、选卡计算器、评分和总表。纯静态,没有 front matter,不经过 Jekyll 模板;中英双语,右上角切换,默认跟随浏览器语言,`#zh` / `#en` 可指定 |
| `README.md` | 写笔记和本地预览的说明(构建时排除,不会发布) |

### 首页 `index.html` 各区块(从上到下)

1. **导航**:白色圆形 `MK` 标志 + `/ genai·sa`(不再放大号名字)+ Work / Builds / Path / Notes / Contact 胶囊按钮 + 白色实心 "CV ↓" 按钮(手机上只留 CV)。页面顶端有一条青→黄绿→橙渐变的滚动进度条
2. **首屏 `.hero`**:胶囊状态行 + 一句主张(`numbers` 用灰蓝色 `--em` 强调,不用斜体)+ 公式框(effective cost)+ 两个胶囊按钮(View work、Try f(x))。右边是 2D canvas 画的发光 ASCII 字符 GPU(`2 = t * +` 拼成芯片、HBM 和针脚;打开时字符慢慢聚合,之后轻微闪烁、随鼠标轻微偏移;离开画面时暂停),旁边有 HUD 数字。开启 reduced motion 时直接画出静态芯片。不再用 three.js
3. **平台和地区 `.trust`**:做过的平台(纯文字,不放 logo);客户地区为马来西亚、印尼、越南、泰国、日本、韩国,只写名字,不用国旗
4. **数字条 `.stats`**:4 个金色大数字
5. **Field work `#work`**:2 个客户案例卡片,每张卡顶部一个金色大数字
6. **Things I build `#builds`**:
   - 最上面是 f(x) 的大卡片 `.feature`,链接到 `/fx/`,右边是计算示例(70B、20 人、90.4 GB)
   - 下面是作品卡片网格 `.bgrid`(已发布,`<a class="b">`),编号 01–05 连续:ModelStudio、AI model gateway、RAG、WhatZkEat、North Blue Studio(`.b.wide` 占两格)
   - 再下面是进行中的 `.wipgrid`(`<div class="b wip">`,虚线框,不放链接),编号接着 06、07
   - f(x) 大卡片不编号
   - 2026-12 起不再有首屏轮播;SGJobRadar 已从首页隐藏,仓库和它自己的 Pages 网址仍在
7. **The path so far `#log`**:
   - 时间线图 `.tl`:工作和学历两条轨道,颜色代表方向(数据灰 `var(--mute)` → 云绿 `var(--ok)` → GenAI 金 `var(--gold)`)。位置是按 2019-01 到 2026-12 共 96 个月算的百分比,写死在 HTML 里
   - 时间线标签写职位(Data scientist、Systems analyst、Cloud SA、GenAI SA、BSc / MSc),不写公司名
   - 下面是经历文字列表 `.logrow`:职位在前,公司/学校用小号灰字 `.co` 跟在后面;证书卡片 `.cert` 右上角的缩写来自 `data-k`
   - 注意:"Now" 竖线目前固定在 2026 年 11 月,坐标轴只到 2026 年。进入 2027 年前要把范围和所有百分比一起重算
8. **Notes `#notes`**:自动列出最新 3 篇笔记。这是首页唯一用到 Jekyll 模板(Liquid)的地方,所以 `index.html` 开头有一段空的 front matter(`layout: null`)
   - 因此在 `index.html` 的 CSS/JS 里不要写 `{{` 或 `{%`,否则会被 Jekyll 当成模板处理
9. **页脚 `#contact`**:大号邮箱、LinkedIn、GitHub、CV

### 笔记(博客)

- 文章 front matter:`title`、`lang`(`en` 或 `zh`,默认 `en`)、`description`、`tags`,可选 `ref`
- 中英两版填同一个 `ref`,文章页会自动出现互相跳转的按钮
- RSS 在 `/blog/feed.xml`(jekyll-feed 插件生成)

### 相关子项目(各自是独立仓库,和本站共用 khawzk.github.io 域名)

| 子项目 | 网址 | 部署方式 | 本站怎么用 |
| --- | --- | --- | --- |
| [ModelStudio](https://github.com/khawzk/ModelStudio) | `/ModelStudio/` | 推送到 main 时,Actions(`pages.yml`)发布 `docs/` 目录 | Builds 网格第 01 张卡,名为 "Multimodal model console (demo)"。链接指向 GitHub 代码,不指向需要输入 key 的线上页面 |
| [SGJobRadar](https://github.com/khawzk/SGJobRadar) | `/SGJobRadar/dashboard/` | Actions 每周一 01:00 UTC 抓数据并提交,`deploy-pages.yml` 发布整个仓库 | 目前首页不引用(2026-12 隐藏)。要放回来,可参考 git 历史里旧版首页读取 `latest.json` 的脚本 |
| [AISmallRouter](https://github.com/khawzk/AISmallRouter) | 只有仓库,没有 Pages | — | Builds 网格第 02 张卡,链接到仓库 |
| [RAG-LLM](https://github.com/khawzk/RAG-LLM)、[WhatZkEat](https://github.com/khawzk/WhatZkEat) | 只有仓库,没有 Pages | — | Builds 网格第 03、04 张卡,链接到仓库 |
| [northblue](https://github.com/khawzk/northblue) | `/northblue/` | GitHub Pages,`main` 根目录 | Builds 网格第 05 张卡 "North Blue Studio"(ONE PIECE Card Game 非官方粉丝研究站),链接到 `/northblue/` |

改这些仓库的名字,或者关掉它们的 Pages,本站对应的链接就会失效。

## 部署

- **方式:** GitHub Pages 的 "Deploy from a branch",来源是 `main` 分支根目录。本仓库没有自己的 Actions workflow,也没有 CNAME,用默认域名 https://khawzk.github.io/
- **构建:** 每次推送到 `main`,GitHub 自动运行 "pages build and deployment",用 Jekyll 3.10(GitHub Pages 内置版本)构建。通常 1 分钟内上线,结果可以在仓库的 Actions 页面查看
  - 有 front matter 的文件(笔记、`blog/index.html`、`index.html`)会经过 Jekyll 处理;`cv.pdf` 原样发布
- **插件:** 只能用 GitHub Pages 白名单里的插件,目前只用 `jekyll-feed`
- **流程:** 在开发分支上改 → 开 PR → 合并到 `main`(到目前为止都用 squash)→ 自动上线
- **本地预览:**
  ```sh
  gem install jekyll -v 3.10.0 && gem install jekyll-feed kramdown-parser-gfm webrick
  jekyll serve
  ```

## 设计规范(2026-12 起:深蓝 · ASCII 发光,只有深色)
- 配色:深蓝底 #0A1733(卡片 #0F2147 / #152B57,线 #1E3461 / #2A457A),页面左上角有 #1B3A6B 的渐变光、右下角压暗到 #050B24
  - 文字白 #F3F6FF,次要文字 #A9B6D3,灰 #7F93BB;标题里强调的词用灰蓝 #8EA3C9(`--em`),不用斜体
  - 强调色是发光黄绿 #D8F57A(CSS 变量仍叫 `--gold`,方便沿用旧规则):编号、状态点、计算结果、In progress
  - 橙 #FF9D5C(`--shu`)只用在时间线的 "Now";青 #7FD0FF(`--ok`)用于 "Shipped" 状态和时间线里的"云"
  - ASCII 图案的颜色从中心黄绿 → 黄 → 橙 → 青 → 淡蓝渐变
- 字体:英文标题 Inter Tight 细体(300,字距略收紧);正文 IBM Plex Sans;数字、标签、ASCII 图案 IBM Plex Mono
  - 中文正文退回系统中文字体;f(x) 页面的中文标题用 Noto Serif SC
- 风格:深色、胶片颗粒(`body::before`,SVG 噪点)、160px 淡蓝宽网格线、卡片 16px 圆角(`--r`)、按钮和标签全圆角胶囊(`--pill`)、白色实心主按钮、标题前的胶囊编号(01–04)
- 不放日文或汉字装饰(印章、竖排字都已拿掉,2026-12)
- 动效(克制的科技感,2026-12 调低过一次,不要再加浮夸效果):
  - 库:GSAP 3.12.5 + ScrollTrigger,从 cdnjs 载入(`defer`),主脚本在 `DOMContentLoaded` 后执行
  - 首屏 ASCII 芯片慢慢聚合、轻微闪烁、随鼠标轻微偏移;顶部渐变滚动进度条
  - 数字条带 `data-count`:从 0 跳到目标值
  - 卡片(案例、f(x)、作品、证书)进入画面时轻轻上浮一次;不做文字解码、3D 飞入、遮罩展开、滚动散开
  - 所有动画都是"从隐藏到可见",库载入失败时内容照样完整显示;开启 reduced motion 时全部关闭
- 笔记页面(`assets/blog.css`)用同一套颜色和字体。f(x) 页面(`fx/index.html`)目前还是旧的紺地金泥配色,之后单独改
- 必须支持 prefers-reduced-motion,手机版不能横向滚动
- 新作品:放进 Builds 网格;特别重要的可以换掉 `.feature` 大卡片

## 常见任务怎么做
- 新增作品:Builds 网格加一张卡,状态写 Shipped、Prototype 或 In progress
- 更新 CV:替换根目录的 cv.pdf,确认网站上的经历、日期和 CV 一致
- 每次改完:检查所有链接能打开、手机宽度排版正常、没有残留占位符

## 工作方式
- 先说你打算改什么、为什么,我同意后再动手
- 只改我要求的范围,不顺手重构或换设计
- 设计方向已经冻结,除非我明确要求,不要提出视觉改版
