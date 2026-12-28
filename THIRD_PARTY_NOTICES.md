# Third-Party Notices

部分模板名称和设计方向参考了以下开源项目。发布者必须在公开仓库前复核各项目当时版本的许可证、署名和再分发条件。

| 来源标识 | 项目 | 用途 |
| --- | --- | --- |
| `wemd` | WeMD 及其主题设计 | 参考主题命名和排版方向，运行参数由本仓库重新整理 |
| `md` | doocs/md | 参考经典、优雅和简洁主题方向 |
| `neurapress` | NeuraPress | 参考技术、文艺和代码主题方向 |
| `cw` | 文到AI | Wendao AI 自有主题 |

本文件不能用模板 `source` 字段替代正式许可证复核。公开发布前应补充项目 URL、具体许可证版本和必要署名。


## 共享排版示例图片

`honor-moments` 的版式与关键帧参考用户提供的 [秀米图文](https://c.xiumius.cn/board/v6/bxyjk/4A7XU7)。狐文独立实现模板和推送适配，使用市场已有示例图片和新写示例文字。应用到文章时从正文取图。

`rose-paper-essay` 的版式参考公众号「阿珂随笔」的[文章示例](https://mp.weixin.qq.com/s/x4cCKk16S_iAB9JimD2ARg)。狐文独立制作可复用排版，预览采用新写示例文字和市场已有的雨窗示例图。

`sample-images/reading-still-life.jpg` 为2026年10月24日通过Content Workbench已配置图片服务（gpt-image-2）生成的通用排版示例图，无文字、标识或水印。173套HTML资源共同引用同一JPEG；旧5张示例照片不再随当前市场资源分发。模板原有来源署名与许可证说明保留。
# 完整视频工程示例（2026-11-15）

`assets/motion/project-*.motion.json` 为狐文原生可编辑工程。原有模板数据许可继续适用；
示例中的品牌、截图和第三方媒体保留其原有权利，不因工程许可转移商标或媒体所有权。
复用时请替换与自己作品无关的品牌、账号、公司数据、画面与旁白。

- 模块拼贴宣传（`project-creator-collage`）含 Scott Buckley 的《Origami》，CC BY 4.0。
  发布含此音乐的作品时保留：`'Origami' by Scott Buckley - released under CC-BY 4.0. www.scottbuckley.com.au`。
  来源：https://www.scottbuckley.com.au/library/origami/ ；许可：https://creativecommons.org/licenses/by/4.0/ 。
  示例截取前102秒，调整响度并淡入淡出。可自行替换音乐。
- 狐文宣纸手卷（`project-foxwen-handscroll`）的连续纸面、墨线与镜头编排参考用户提供的
  MotionGit「宣纸手卷 · 品牌叙事」公开视觉参考（https://motiongit.com/）。工程为狐文原生重建，
  未复制或解密受保护模板代码、媒体或字体；旁白与原创程序配乐来自本次制作。
- 人文纪录片、数字城市光场、薄荷兔 MV、狐文内容工作流和科技工业宣传保留各作品的
  已生成旁白与媒体。它们是完整示例，不表示其中涉及的第三方产品为本项目背书。


## 同算时代 AI智控节能（2026-11-18）

`assets/motion/project-tongsuan-ai-energy.motion.json` 使用用户提供的同算时代企业资料（31页PDF）及其中的案例照片、证书、公司图文和界面图片。品牌、商标、照片、证书和界面图的权利归相应原权利人；工程示例许可不授予第三方媒体的额外权利，复用时按自己的作品替换。

动画编排使用狐文自制的本地环绕圆点、呼吸圆形、完成勾选图形动画，以及工作台弹簧关键帧、MG飞行轨迹和关键帧求值实现。本地图形动画标注为“狐文原创，随作品自由使用”；工程保存采样SVG、关键帧和源码组件，无远程素材依赖或字体文件。未打包在线图标库或第三方Lottie动画文件。

旁白通过用户已配置的MiniMax speech-2.8-hd生成；配乐和事件音效为本次制作的原创程序电子配乐。未包含配音服务连接配置、密钥或用户的声音模型文件。
