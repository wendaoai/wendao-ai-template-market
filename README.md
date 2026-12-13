# 狐文（Huwen / Content Workbench）

**微信公众号 AI 写作、逐节去 AI 味、智能排版与小红书图文桌面工作台**

*Local-first desktop workbench for AI writing, WeChat Official Account editing, and Xiaohongshu content on macOS and Windows.*

[![最新版本](https://img.shields.io/github/v/release/wendaoai/wendao-content-workbench?label=%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC&style=flat-square&color=167D8D)](https://github.com/wendaoai/wendao-content-workbench/releases/latest) [![下载量](https://img.shields.io/github/downloads/wendaoai/wendao-content-workbench/total?label=%E4%B8%8B%E8%BD%BD%E9%87%8F&style=flat-square&color=07C160)](https://github.com/wendaoai/wendao-content-workbench/releases) [![收藏](https://img.shields.io/github/stars/wendaoai/wendao-content-workbench?label=%E6%94%B6%E8%97%8F&style=flat-square&color=D99428)](https://github.com/wendaoai/wendao-content-workbench/stargazers)

[![微信公众号 AI 写作](https://img.shields.io/badge/%E5%BE%AE%E4%BF%A1%E5%85%AC%E4%BC%97%E5%8F%B7-AI%20%E5%86%99%E4%BD%9C-07C160?style=flat-square)](https://www.asfop.top/features/ai-writing/) [![去 AI 味逐节改写](https://img.shields.io/badge/%E5%8E%BB%20AI%20%E5%91%B3-%E9%80%90%E8%8A%82%E6%94%B9%E5%86%99-8B5CF6?style=flat-square)](https://www.asfop.top/features/article-rewrite/) [![腾讯朱雀 AI 检测](https://img.shields.io/badge/%E8%85%BE%E8%AE%AF%E6%9C%B1%E9%9B%80-AI%20%E6%A3%80%E6%B5%8B-2563EB?style=flat-square)](https://www.asfop.top/features/ai-detection/) [![公众号智能排版](https://img.shields.io/badge/%E5%85%AC%E4%BC%97%E5%8F%B7-%E6%99%BA%E8%83%BD%E6%8E%92%E7%89%88-C8553D?style=flat-square)](https://www.asfop.top/features/wechat-layout/) [![AI 自动配图](https://img.shields.io/badge/AI-%E8%87%AA%E5%8A%A8%E9%85%8D%E5%9B%BE-D97706?style=flat-square)](https://www.asfop.top/features/image-studio/) [![小红书图文笔记](https://img.shields.io/badge/%E5%B0%8F%E7%BA%A2%E4%B9%A6-%E5%9B%BE%E6%96%87%E7%AC%94%E8%AE%B0-FF2442?style=flat-square)](https://www.asfop.top/features/xiaohongshu/) [![多账号运营管理](https://img.shields.io/badge/%E5%A4%9A%E8%B4%A6%E5%8F%B7-%E8%BF%90%E8%90%A5%E7%AE%A1%E7%90%86-0F766E?style=flat-square)](https://www.asfop.top/features/account-operations/) [![定时文章创作](https://img.shields.io/badge/%E5%AE%9A%E6%97%B6-%E6%96%87%E7%AB%A0%E5%88%9B%E4%BD%9C-475569?style=flat-square)](https://www.asfop.top/features/scheduled-writing/)

[![GoFrame v2](https://img.shields.io/badge/GoFrame-v2-00ADD8?style=flat-square&logo=go&logoColor=white)](https://goframe.org/) [![Wails v2](https://img.shields.io/badge/Wails-v2-DF0000?style=flat-square)](https://wails.io/) [![React 19](https://img.shields.io/badge/React-19-149ECA?style=flat-square&logo=react&logoColor=white)](https://react.dev/) [![SQLite](https://img.shields.io/badge/SQLite-%E6%9C%AC%E5%9C%B0%E5%AD%98%E5%82%A8-003B57?style=flat-square&logo=sqlite&logoColor=white)](https://www.sqlite.org/)

[官网下载](https://www.asfop.top/#download) · [GitCode 下载](https://gitcode.com/wendao-ai/wendao-ai-updates/releases) · [GitHub 下载](https://github.com/wendaoai/wendao-content-workbench/releases/latest) · [Gitee 仓库](https://gitee.com/wendaoai/wendao-content-workbench) · [全部功能](https://www.asfop.top/features/) · [使用反馈](https://github.com/wendaoai/wendao-content-workbench/issues)

狐文是一款面向自媒体创作者的本地桌面创作工坊，支持微信公众号写作与排版、小红书图文、多页海报、图片生成、图层动效和影音制作。从主题与资料开始写文章，再把内容制作成可编辑图文或带字幕、配音的视频，在同一个工作台继续加工。

小助手可以搜索资料、创建草稿、改稿、生图和制作视频。创作工具还包括可视化工作流、角色与音色管理、剪辑字幕、3D 导演台、资源市场，以及多账号运营与收入查看。稿件、工程和创作记录在本机管理，AI 服务按需要配置。

![狐文 v0.0.236 创作首页，展示平台与账号选择、写作技能和实时热榜](https://www.asfop.top/assets/screens/v236-zh-home.webp)

首页和正文编辑截图来自 v0.0.236，其余标有 v204 的图片来自 v0.0.204。新版官网可以按步骤查看热点发现、起稿、技能选择、排版、画布和账号管理。

[中文创作流程](https://www.asfop.top/#workflow) · [Workflow in English](https://www.asfop.top/en/#workflow)

## 按你的创作任务开始

| 创作任务 | 可用功能 |
| --- | --- |
| 今天写什么 | 用热点雷达和营销日历整理选题。 |
| 把初稿改到可以发布 | 写稿后逐节处理 AI 腔，按需查看腾讯朱雀 AI 检测或独立审稿结果。 |
| 检查并推送公众号草稿 | 查看违禁词检查与智能排版预览。连接公众号后，推送至草稿箱。 |
| 同一个题目做成多种内容 | 用原稿制作小红书图文、知识卡片、多页可编辑海报或视频内容。 |
| 长期维护多个公众号 | 管理账号定位与稿件，安排定时创作，在公众号后台确认发布。 |

## 下载与开始使用

公开安装包已在 [GitCode Releases](https://gitcode.com/wendao-ai/wendao-ai-updates/releases) 和 [GitHub Releases](https://github.com/wendaoai/wendao-content-workbench/releases/latest) 提供。也可查看 [Gitee Releases](https://gitee.com/wendaoai/wendao-content-workbench/releases)。前往[官网下载页](https://www.asfop.top/#download)，按系统和芯片选择对应安装包；具体平台与格式以当前附件为准。

安装后，在设置中配置 AI 服务，也可以按应用提供的体验额度开始创作。模型、图片、语音、音乐、视频、联网搜索和外部检测等服务的额度与费用，按实际配置及服务商规则计算。

## 配置自己的 AI 服务

| 模型服务 | 开始前准备 |
| --- | --- |
| DeepSeek | 在官方控制台或所用兼容服务获取地址、模型 ID 和 API Key。 |
| OpenAI、Claude、Gemini | 按供应商支持的接口或兼容接入方式填写模型连接，并在设置里测试。 |

稿件、工程与创作记录可保存在本机。模型生成、联网搜索和第三方检测按所用服务连接外部接口。不同模型的能力与费用取决于实际配置。

[查看 AI 服务设置](https://www.asfop.top/features/model-settings/) · [使用帮助](https://ccnczqdy0ar6.feishu.cn/wiki/KcBAwnmFJiugFtkgIqlcccr3nPg)

## 平台热点、订阅资讯与 AI 选题

浏览平台热点、热点雷达和营销日历，结合账号定位整理选题，把临时灵感留下来。选定主题后进入写作，让热点发现和文章创作接在一起。

订阅资讯支持 RSS/Atom 来源管理、采集、链接去重与多来源整理，阅读后可讨论或加入选题。账号分析用于研究公众号和已有内容。各平台在线采集能力以应用当前入口为准。

[了解选题与热点功能](https://www.asfop.top/features/topic-planning/)

![选题工作台：整理选题、查看策划并进入创作](https://cdn.jsdelivr.net/gh/wendaoai/wendao-content-workbench@f4bf23153860d7dfd22528133a1b0c27a15654c3/assets/screens/v204-topic-library.webp)

## 公众号 AI 写作与联网搜索：从主题和资料开始起稿

输入主题，加入参考正文、链接、图片或知识资料，生成文章初稿。需要查找网上资料时开启联网搜索，也可以在文章助手中手动补充搜索，保留结果与来源，继续修改正文。

写作模板和技能用于指定场景与表达方法，文章生成后可以继续对话修改、扩写、精简和调整结构。

[了解 AI 文章写作](https://www.asfop.top/features/ai-writing/) · [创作模板与写作技能](https://www.asfop.top/features/creation-templates/)

![狐文 v0.0.236 正文编辑与实时排版预览](https://www.asfop.top/assets/screens/v236-zh-editor.webp)

## 小助手：查资料、写稿、生图与制作视频

在独立对话中梳理选题、搜索公开网页、阅读文章，查找工作台资料并创建真实草稿。选择写作技能后，可以继续改稿，也可以用对话中的图片与素材生成新图，打开图层编辑器修改封面文字。

小助手支持按文章、主题或图片创建原生动效工程与 MP4，也能调用已配置的云端视频服务。对话保留关联资料、任务和作品入口，刷新后可继续查看和处理。

## 专业写作赛道与短视频口播文案

按需选择专业文本赛道与文案场景，确定写作方向、结构、语气和输出格式。场景覆盖视频解说、短视频口播、电商营销、社交笔记、私域运营等用途，也能单独生成标题、摘要、大纲，或执行改写、润色与内容复盘。

专业资源还提供生图赛道、卡片与长图、系列案例，按需要安装和复用。

[创作模板与写作技能](https://www.asfop.top/features/creation-templates/) · [系列内容创作](https://www.asfop.top/features/series-writing/)

## 去 AI 味与文章润色：逐节改写，查看修改差异

围绕文章上下文逐节处理表达，减少套话、重复和机械句式。改完后查看各节修改与版本差异，再决定采用哪些内容；也可以选择需要修改的范围继续处理。

[了解去 AI 味与逐节改写](https://www.asfop.top/features/article-rewrite/)

## 腾讯朱雀 AI 检测与文章质量评分

在文章工作区按需运行朱雀 AI 内容检测，查看人工、疑似 AI 和 AI 分类及对应段落。也可以打开独立检测工作区，粘贴文字或导入 TXT、Markdown，保存检测记录。

文章质量评分另行提供维度依据、原文引文和编辑建议。评分用于判断怎么改稿，朱雀用于查看 AI 分类，两种结果分别呈现。去 AI 味与检测均不承诺固定人工率。

[朱雀 AI 内容检测](https://www.asfop.top/features/ai-detection/) · [文章质量评分](https://www.asfop.top/features/quality-review/)

## 违禁词检测与修订

公众号文章和小红书文案均可运行本地违禁词检测，定位问题，逐处预览替换、删除或手动修改，采用后可以撤销。支持维护个人词库，并按配置选择句无忧或 Chinaz 第三方复检。

词面检查用于提示需要处理的内容，最终发布按平台审核流程完成。

[内容规则与违禁词检查](https://www.asfop.top/features/content-checks/)

## 微信公众号智能排版：模板预览、图文编辑与草稿交接

在文章工作区编辑 Markdown、插入图片、应用公众号排版模板，预览标题、章节和正文样式。完成后复制图文、导出带图 HTML，或交接到公众号草稿流程。

草稿推送需要相应账号权限，最终公开发布由作者在目标平台确认。

[公众号智能排版](https://www.asfop.top/features/wechat-layout/) · [公众号草稿与发布交接](https://www.asfop.top/features/publishing/)

![公众号排版效果：月白朱红模板与数字章节，右侧提供导出入口](https://cdn.jsdelivr.net/gh/wendaoai/wendao-content-workbench@f4bf23153860d7dfd22528133a1b0c27a15654c3/assets/screens/v204-vermilion-layout.webp)

## AI 自动配图与图片工作台

为文章准备 AI 配图，结合提示词和参考图生成图片，在图片工作台管理生成任务、历史结果与重试。图片可以继续用于正文、产品营销图和画布作品。

[了解 AI 图片工作台](https://www.asfop.top/features/image-studio/)

![图片素材库：分类查看配图与已有图片资源](https://cdn.jsdelivr.net/gh/wendaoai/wendao-content-workbench@f4bf23153860d7dfd22528133a1b0c27a15654c3/assets/screens/v204-image-gallery.webp)

图片创作还覆盖 [AI 表情包制作](https://www.asfop.top/features/stickers/)与[壁纸生成](https://www.asfop.top/features/wallpaper/)，可以结合参考素材生成、调整并导出。

## 小红书图文笔记与多页可编辑海报

把已有文章整理为小红书笔记，准备标题、正文、封面和多页配图。海报支持多个画板，文字、图片与图层可以继续编辑，再导出整组作品。

也可以用卡片工坊制作知识卡片和观点摘录。小红书相关功能覆盖内容制作与导出，最终发布按平台流程完成。

[小红书图文笔记](https://www.asfop.top/features/xiaohongshu/) · [多页可编辑海报](https://www.asfop.top/features/multi-page-posters/) · [图文卡片工坊](https://www.asfop.top/features/card-maker/)

![小红书成品预览：同时查看笔记文案、封面与多页配图](https://cdn.jsdelivr.net/gh/wendaoai/wendao-content-workbench@f4bf23153860d7dfd22528133a1b0c27a15654c3/assets/screens/v204-xhs-preview.webp)

![多页海报成品组：在创作画布管理、预览与编辑整组作品](https://cdn.jsdelivr.net/gh/wendaoai/wendao-content-workbench@f4bf23153860d7dfd22528133a1b0c27a15654c3/assets/screens/v204-poster-group.webp)

## 统一图层编辑器：从整页设计到逐项修改

卡片工坊、海报与图文设计共用多页图层编辑能力。支持原文直接排版、全文 AI 设计、长文转小红书和相册编排，生成后继续修改文字、图片、图表、表格、二维码与页面布局。

使用页面与图层管理、参考线、吸附、格式刷和撤销重做整理作品，保留原图和版本，再按用途导出 PNG、JPG、PDF、长图或九宫格。

## 产品营销套图与 AI 视频分镜

导入产品资料和视觉素材，在创作画布连接策划、镜头、图片与成品。制作产品介绍、种草图文与营销套图，也可以组织视频分镜，接入支持视频生成的模型继续制作。

[产品营销套图](https://www.asfop.top/features/product-images/) · [可视化创作画布](https://www.asfop.top/features/canvas/)

![可视化创作画布：从内容策划连接到图片与成品](https://cdn.jsdelivr.net/gh/wendaoai/wendao-content-workbench@f4bf23153860d7dfd22528133a1b0c27a15654c3/assets/screens/v204-canvas-plan.webp)

## 图层动效与文章一键生成视频

把文章转成分镜、画面文字、字幕与可选配音、背景音乐，生成可继续编辑的动效工程。支持钢笔手绘讲解、模块拼贴宣传、数字城市光场、人文纪录片和角色歌词 MV 等模板方向，也可以保存个人视觉风格供后续文章复用。

在图层动效工作区调整场景、文字、图片、关键帧、音轨与字幕，导入 Lottie JSON 或 dotLottie 动画，保存自己的动效预设。工程可保存、恢复与导入导出，成片通过后台任务导出 MP4。

## 影音工作室：剧本、分镜、剪辑与字幕

在同一项目中组织文字、图片、语音、音乐和视频，连接剧本、镜头、素材与时间线。支持参考图生图、视频生成、媒体处理、AI 超分，以及持久素材库和本机 Eagle 素材检索与导入。

剪辑工作台支持片段编排、音轨与字幕编辑、关键词高亮和 SRT 字幕重分段。可以让文本模型提出局部剪辑方案，预览后采用，再导出成片；任务中心保留进度、取消、失败重试和原任务恢复入口。

## 固定角色、系统音色与声音克隆

为项目保存角色参考和画风，生成图片与镜头时复用相应设定。配音可选择服务提供的系统音色，或接入支持的声音克隆服务，上传自己的授权样本后创建音色，再按角色与台词生成配音。

音频支持试听、下载与加入作品，生成记录保留模型、音色、台词及任务关联。具体音色、克隆、表演指令和费用由所选服务提供，使用样本前需取得相应授权。

## 可视化工作流、Agent 与专家批改

在图片画布与影音工作室连接生成、处理和素材节点，把已完成的步骤或选中子图保存为固定版本工作流模板。支持结构化分镜、角色输入，以及图片、音视频处理结果的继续采用。

原生 Agent 可准备制作计划、辅助剪辑与专家批改，先查看方案，再确认相应调用与采用结果。HTTP、CLI 和 MCP 提供相关能力入口，调用范围以实际授权为准，任务回执支持中断后的查询与恢复。

## 3D 导演台与图解系列

在 3D 导演台组织场景、模型、灯光、机位、姿态与关键帧，预演镜头并通过后台任务渲染视频。支持骨骼映射、姿态调整、撤销重做和工程保存，渲染任务可查看进度与恢复。

图解系列用于制作可编辑的对比、流程、清单与数值图表，安排配音、字幕和横竖布局，批量渲染后继续管理成片与源工程。

## 多账号管理、定时创作与公众号收入查看

按账号管理选题、系列和文章，保留各自的创作定位。为重复写作任务设置定时计划，到时生成文章，回到内容库继续编辑和排版。

公众号运营还提供收入趋势、日报设置与文章收益指南。定时创作需要应用与服务保持可用；收入查看依赖授权数据。

[多账号运营与收入查看](https://www.asfop.top/features/account-operations/) · [定时创作计划](https://www.asfop.top/features/scheduled-writing/)

## 本地知识库、内容管理与离线导出

全部作品目录汇总文章、图文设计、画布、HTML、图片、视频与平台文案，支持搜索、筛选、媒体预览和返回原编辑器。产品资料、图片和知识文档可继续用于后续创作，文章保留系列与版本。

文章支持 Markdown、带图 HTML 和压缩 HTML 导出；影音作品可导出包含编辑结构、配方与素材的作品包，迁入后继续编辑。下载中心统一查看进度、历史与保存位置。

稿件保存在本地，调用 AI、搜索、检测和发布服务时会按任务与配置提交所需内容。

[产品资产与知识库](https://www.asfop.top/features/assets-knowledge/) · [内容库与版本管理](https://www.asfop.top/features/content-library/) · [离线导出与下载中心](https://www.asfop.top/features/export-download/)

## 资源市场、资源包与本地工具

资源市场提供提示词、写作技能与风格、排版和图片模板、字体、视觉素材，以及音乐、音效、Lottie 动画和视频素材。按需预览与安装，也可到资源包页面下载独立 ZIP，保存到其他设备导入；各类资源遵循各自授权。

应用默认使用系统字体，额外字体通过市场下载或本地导入。已用于作品的素材随作品保存，便于继续编辑和导出。智能压缩支持本地批量图片压缩，并提供 ZIP、RAR、7z 解压入口。

## 问题反馈

如果狐文对你的工作有帮助，欢迎在 [GitHub](https://github.com/wendaoai/wendao-content-workbench) 点个 Star。

欢迎在 [Issues](https://github.com/wendaoai/wendao-content-workbench/issues) 反馈问题和建议。请附上系统、应用版本与复现步骤，不要上传 API Key、账号凭据或私人稿件。

狐文为闭源桌面软件，本仓库用于产品介绍、公开资料和版本发布，不提供业务源码。文字、图片与品牌素材保留全部权利。

Copyright (c) 2026 Content Workbench. All rights reserved.

---

<!-- resource-repository-details -->

## 本仓库：狐文模板资源市场

维护 HTML 排版模板、Markdown 模板和图片模板。支持预览、按需安装与离线包导入；不同模板的适配和客户端要求以资源条目及下方说明为准。

### 科技长文背景模板 2.2.0

新增 10 套，HTML 目录共 64 套。在模板市场搜索“高科技”即可找到这一组。页首背景均由狐文图片服务使用 `gpt-image-2.5-flare` 生成，以 WebP 内嵌。更换稿件时，模板保留页首背景，文章里的图片按原顺序排版。

| 完整预览 | 阅读场景 |
| --- | --- |
| [轨道破晓](documents/orbital-dawn.html) | 航天报道，地球晨光渐入深蓝底，金色章序标记阅读位置 |
| [白瓷智造](documents/ceramic-motion.html) | 工业设计，机械手切入右上角，橙色圆点呼应玻璃球 |
| [深海声呐](documents/sonar-atlas.html) | 海洋科考，海沟地形接入青绿底，页边保留测深刻度 |
| [磁浮快线](documents/maglev-express.html) | 城市交通，复古列车插画配朱红斜签和票面虚线 |
| [棱镜光场](documents/prism-lab.html) | 光学实验，弧形光谱下方用细彩线衬托居中章题 |
| [芯片铜版](documents/silicon-etch.html) | 硬件拆解，芯片分层图配铜版图框和罗马章序 |
| [光纤脉冲](documents/fiber-pulse.html) | 网络通信，蓝色光束接入暗色网格，章题左右交替 |
| [叶脉感知](documents/botanic-sensor.html) | 自然观察，柔性传感器与叶片渐入浅绿色纸面 |
| [声学切片](documents/acoustic-form.html) | 声音艺术，椭圆取景框下保留宽幅引语 |
| [日照矩阵](documents/solar-array.html) | 工程观察，俯视镜场接入暖白底，章号排在题目右侧 |

### 公众号长文排版 2.1.0

新增 10 套 HTML 模板，目录共 54 套。通过正文留白、字级和适量装饰区分阅读节奏。独立预览使用市场现有示例照片，套用时使用文章自己的文字和配图。

| 模板 | 版式与用途 |
| --- | --- |
| [冰裂青瓷](documents/glaze-register.html) | 圆窗配图与居中章题，适合器物和茶事 |
| [白盒光廊](documents/gallery-lightbox.html) | 薄边展框与偏轴文字，适合建筑和摄影 |
| [琥珀夜谈](documents/vermouth-journal.html) | 酒红引语与错位问答，适合人物访谈 |
| [开心果索引](documents/pistachio-index.html) | 微绿章序与清单，适合知识手册 |
| [栗红专栏](documents/saffron-feature.html) | 栗红章题与右侧配图，适合文化特写 |
| [潮汐玻璃](documents/glass-coast.html) | 青蓝底、贴边照片与右齐章题，适合游记 |
| [漆黑漾金](documents/lacquer-index.html) | 暖黑底与黄铜章序，适合展览和电影长文 |
| [桑蚕绢信](documents/mulberry-letter.html) | 淡藕折角信笺，适合书信与回忆随笔 |
| [灰紫评阅](documents/citron-review.html) | 灰紫章题与对照表，适合长篇评测 |
| [银盐纪事](documents/silver-typeset.html) | 浅灰照片衬板与错位章题，适合摄影纪实 |

### HTML 模板颜色兼容更新 1.3.12

175 套 HTML 模板统一更新为 1.3.12：在原始正文快照和可复用组件中补充颜色保护，修正紫韵图文标题越界、学院蓝笺引用及三套模板的三级/四级标题缺省颜色。同步目录摘要、独立 HTML 和画廊缓存；紫韵图文预览按实际 HTML 重新生成。模板 ID、原始来源署名、图片与 GIF 保留，Markdown 和图片模板资源未改动。

在模板中心刷新后更新模板，并对已有文章重新套用；历史文章快照不会自动改变。复制或推送草稿时还需要客户端正确保留并补齐颜色保护。本次不包含客户端安装包，也不覆盖已有的离线包 v1.1.0。

浏览器检查覆盖源快照及安装、套用、保存刷新、复制和草稿输出。暗色检查使用颜色保护模型；图片/渐变仍需人工复核，未执行微信原生客户端验收，不能保证所有微信版本效果一致。详见 [验收摘要](audit/html-template-colors-2026-11-05.json)。

### 获取本类资源

在狐文资源中心选择对应分类，可单项安装，也可通过“离线资源包”下载并安装、保存 ZIP 或导入本地 ZIP。资源包与上方应用安装包分别提供；每个 ZIP 都能单独导入，继续导入其他分包会保留已经导入的资源。

离线包 v1.1.0：279 项资源，2 个独立 ZIP，每包严格小于90,000,000字节。镜像仓库的 Git 文件同步与 Release 附件同步分别进行，下表只列已确认的下载来源；最新清单见[统一离线索引](https://gitcode.com/wendao-ai/wendao-ai-prompt-market/blob/master/data/offline-packs.json)。

| 独立包 | 资源数 | GitCode | Gitee |
| --- | ---: | --- | --- |
| 排版模板 | 199 | [下载 ZIP](https://gitcode.com/wendao-ai/wendao-ai-template-market/releases/download/offline-v1.1.0/wendao-templates-layouts-1.1.0.zip) | [下载 ZIP](https://gitee.com/wendaoai/wendao-ai-template-market/releases/download/offline-v1.1.0/wendao-templates-layouts-1.1.0.zip) |
| 图片模板 | 80 | [下载 ZIP](https://gitcode.com/wendao-ai/wendao-ai-template-market/releases/download/offline-v1.1.0/wendao-templates-images-1.1.0.zip) | [下载 ZIP](https://gitee.com/wendaoai/wendao-ai-template-market/releases/download/offline-v1.1.0/wendao-templates-images-1.1.0.zip) |

### 仓库说明与维护

### 模板目录与历史更新 1.3.10

[打开完整画廊](gallery.html)：175 套独立 HTML，支持统一名称、旧名、稳定 ID 和 slug 检索。

原174套中，夜粉叠卡与素粉叠卡确认重复，保留素粉叠卡；最终173套。此前51项退休映射与新增1项去重结果均保留，累计52项。中文名称4—8字，名称及英文语义slug全量唯一。

- [173套命名表](naming-map.json)。
- `documents/<slug>.html`：173份独立HTML，保留章节、图片、装饰和原设计。
- `assets/templates/<slug>.json`：173份可安装资源及来源署名。
- `previews/templates/<slug>.jpg`：173张真实前端完整正文预览。
- `data/retired-html-templates.json`：52项退休替换映射。
- `sample-images/`：1张离线共享示例照片（1536×1024、180112字节）。

1.3.3修复连续多段开场只有第一段进入导语容器的问题，并定点修复5套模板的内边距或文字对比度。新增三段开场普通稿、长导语压力稿，逐套在1440px与1024px真实前端渲染，保存692份原尺寸全文截图；校验预览、套用、保存刷新及独立HTML导出。人工复核用户问题与异常标记，不能据此声称人工逐张通读全部长图，也不能推断任意文章均无问题。

目录、资源、文件摘要、预览摘要与画廊缓存标识同步更新为1.3.3。内嵌GIF与原设计保留；MD24套维持原有独立目录；图片模板更新见下文1.3.8。

本次市场资源更新不包含桌面安装包。多段导语排版器与旧下载名称显示修复需要含本次代码的客户端；历史已保存HTML快照需在更新后的客户端重新套用模板。未执行Wails原生窗口验收，无章节文章仅有Go回归测试，未另建前端截图矩阵。

### HTML模板共享示例图 1.3.4

173套HTML模板现在共用1张1536×1024通用阅读静物图，用于展示排版效果。JPEG保留原分辨率，180112字节；相较生成PNG减少91.71%。保留每套原有图框、圆角、图文位置、章节和GIF，真实文章继续使用文章自己的图片。旧5张示例照片已移除。

普通稿、长导语稿×1440px、1024px共692项真实前端复验及原尺寸全文截图已完成，重新生成173份独立HTML和173张完整预览，并同步摘要与画廊缓存标识。自动检查全文内容、图片数量/加载/比例、保存刷新与导出，人工查看成图与异常标记截图；不能据此声称人工逐张通读全部长图。173个唯一ID和52项退休映射、15份GIF保持不变；MD与图片提示词资源未修改。

验收摘要见 `audit/html-template-shared-image-2026-10-24.json`。本次为市场资源更新，不包含桌面安装包。

### 尾部空白纠正 1.3.5

纠正1.3.4将紫韵图文、绛紫横线尾部空白误判为保留设计的放行。前者移除80px旧装饰补偿外距；后者移除重复嵌套白底外壳及叠加尾距，保留必要内边距、渐变和章节设计。两套资源/HTML/预览升级1.3.5，其余171套资源保持1.3.4原字节。目录和画廊版本、摘要与缓存标识同步。四套旧留白豁免模板32份前后全文截图，另8份纯文字结尾与8份对照复拍；仅为本轮范围的新证据，不声称173套重新渲染。微信客户端重新粘贴未验收，历史快照需更新模板后重套。见 `audit/html-template-footer-correction-2026-10-24.json`。

### 图片模板更新 1.3.8

图片目录升级至1.1.0，共80套：原有24套封面保留原ID、元数据、模板包与预览字节；其余32套替换为重新生成的提示词和图片，新增24套独立ID封面。56张新图均通过狐文配置的图片服务调用gpt-image-2生成，使用全新提示词，未输入旧图作为参考。HTML与Markdown目录及资源保持不变。

80份模板包和预览摘要、大小、内嵌图一致性通过；已通过真实模板服务导入临时数据库、重复安装与离线恢复检查。本次更新为市场资源发布，不包含桌面安装包。

### 奶油中古家居模板 1.3.9

新增「奶油中古」（资源版本1.0.0），HTML目录共175套。参考用户提供的法式中古家居文章，重构暖米白底、居中导语、左侧椭圆自动编号、右齐章节及全宽图片；使用统一示例稿与共享示例照片，不包含原文文案、房屋照片、品牌、二维码或联系方式。原文SVG轮播与横滑相册适配为静态顺序图片，纹理背景改为米白底。原有174项HTML资源及MD、图片目录保持原字节。

需要支持章节编号槽位的新版狐文；旧客户端不能应用本资源。已在真实前端、Go后端及临时SQLite数据库验证模板预览、下载安装、取消应用、套用、保存刷新与继续编辑，桌面CSS视口1440×1000及1024×768。本次为模板市场资源发布，不包含桌面安装包。

### 奶油中古预览纠正 1.3.10

将「奶油中古」升级至1.0.1，重新生成完整640px宽预览，修正截图坐标未换算浏览器缩放、导致左侧正文和椭圆编号被裁切的问题。已检查长图与实际预览弹窗，章节编号、段首、列表圆点及表格首列完整显示。预览摘要和版本同步更新，避免继续命中旧图。模板JSON及独立HTML字节不变，其他174套HTML资源、MD及图片目录不变。本次仅发布模板资源预览修正，不包含客户端更新。


### 公众号背景模板 2.0.2

新增深蓝科技、青绿山水和暖白生活。页首图片接续同色正文底，套用后保留文章文字和配图。页首图由狐文图片服务生成。

[深蓝科技预览](documents/deep-blue.html) · [青绿山水预览](documents/river-ink.html) · [暖白生活预览](documents/morning-light.html)

### 三个平台镜像与目录缓存

「荣耀时刻」使用 `cw-imported-style-v4`。按正文图片出现顺序套用封面、错位插图和两组 SVG 动效。使用支持该格式的狐文客户端。走中转推送时，中转服务也需支持相同的 SVG 标签和关键帧属性。示例配图和正文可在 [完整预览](documents/honor-moments.html) 查看。

GitCode `wendao-ai/wendao-ai-template-market` 是唯一写入源，原生 Push 镜像同步到 GitHub、Gitee 的 `wendaoai/wendao-ai-template-market`。
修改资源后运行现有校验与 `node scripts/sync-index.mjs`，确保 `data/manifest.json` 中的分类版本、SHA-256 与数量对应实际目录字节。
客户端按需读取分类，并校验目录与资源内容；切换镜像不改变模板 ID 或已安装版本。

### 产品与资源授权范围

上方产品介绍中的闭源与品牌权利声明针对狐文应用及其原创产品资料。本仓库中的第三方字体、图片、提示词和模板遵循各自的授权；以资源条目、许可证与署名文件为准，产品介绍不会改变这些资源已有的许可证。

### 完整视频工程

资源包的「模板」分别提供「视频动效模板」和「完整视频工程」，后者包含以下工程；在狐文「图层动效 → 从模板开始 → 完整工程」下载后新建独立副本。

| 完整工程 | 时长 | 场景 |
| --- | ---: | ---: |
| 模块拼贴宣传 | 102秒 | 8 |
| 数字城市光场 | 73.63秒 | 7 |
| 人文纪录片 | 44秒 | 4 |
| 薄荷兔歌词MV | 87.67秒 | 24 |
| 狐文内容工作流 | 45秒 | 7 |
| 科技工业企业宣传（正本智能示例） | 75秒 | 8 |
| 狐文宣纸手卷 | 74秒 | 2 |
| 原创企业 MG · 让创意流动 | 30秒 | 5 |
| 同算时代 AI智控节能 | 210秒 | 18 |
| 墨言金线显影 | 5秒 | 1 |
| 绯扇金华 · 人像金线显影 | 5秒 | 1 |
| 狐文 · 黑红快剪介绍片 | 60秒 | 16 |

每份 `.motion.json` 包含完整场景、图层或源码组件、动画编排、字幕与所需媒体，可在支持对应能力的客户端继续编辑和导出。
无字体文件；使用系统字体。示例中的品牌、数据、账号和旁白应按自己的作品替换。
模块拼贴的 Origami 配乐需保留 CC BY 4.0 署名，详情见 THIRD_PARTY_NOTICES.md。

分发副本将原有 WAV 音轨编码为 192 kbps MP3，减少下载量；原始工程不变，截图保持原始像素和格式，场景、图层、字幕和关键帧保留。完整工程入口需要本次客户端代码；既有基础动效目录保持原字节，旧客户端按需下载不受影响。

原创企业 MG 使用狐文自制矢量素材、关节关键帧与配乐；参考视频只用于动作语言分析，未打包其画面、音频或其他素材。

同算时代 AI智控节能工程保留原稿整图关系、20张案例照片、13张证书、管路动画与镜头运动，内嵌18段旁白和配乐音轨。主要动画封装为18个源码组件，需使用支持源码组件的新版客户端；整图中的文字和图像继续按原图组织，未拆成独立原生图层。旧版客户端显示的基础画面不能代表完整动画。该资源已进入在线目录，既有离线包 v1.1.0 未追加此工程。

### 图片金线显影

新增「图片金线显影」可编辑模板及「墨言金线显影」「绯扇金华 · 人像金线显影」两个完整工程，均为 1080×1920、30fps、5 秒。1.1.0 默认使用「原图描金」：图片全程清晰显示，独立透明动画层逐笔绘出金色边框、原创花饰及末段柔光；不压暗照片、不用遮罩逐块填色。原图完整显示并保持比例。旧版「轮廓显影」仍可在客户端设置中选择。

终帧通过狐文图片服务真实生成：墨言版使用 gpt-image-2.5-flare，人物版使用 gpt-image-2.5-sunburst 并输入用户提供的照片。工程包含生成图、透明轮廓和按帧执行的源码，预览图取自原生渲染视频。人物照片及人物形象权利归原权利人，原始照片不随本资源分发。

在支持源码组件的狐文中下载后，可通过「工程操作 → 图片金线显影」选择原图描金或轮廓显影，替换图片、金线颜色和光晕强度；时长通过时间轴修改。「新建作品 → 图片金线显影」可直接从自己的图片创建工程。工程素材随文件内嵌，无需 Python 或外部图片链接。此更新进入在线资源目录，既有离线包不随 Git 推送自动变化。
