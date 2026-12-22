# Assignment1：开源项目调研

- 个人标识：2342574
- 项目名称：Ladybird
- 仓库链接：https://github.com/LadybirdBrowser/ladybird
- 调研日期：2026-12-22

## 1. 项目用途与选择原因

### 1.1 项目用途

Ladybird 是一个免费、开源且具有独立浏览器内核的网页浏览器项目，旨在提供一个不受大型商业公司控制、遵循开放 Web 标准的现代浏览器。

目前主流浏览器大多基于 blink、Gecko 和 WebKit 等已有的浏览器内核，而 Ladybird 选择从零开始构建自己的浏览器内核，独立实现网页解析、页面布局、图形渲染以及 JavaScript 执行等核心功能。

该项目由非营利组织 Ladybird Browser Initiative 支持，主要通过社会捐赠和赞助获得开发资金，并承诺不通过默认搜索引擎交易等方式从用户身上获取商业收益。[ladybird.org](https://ladybird.org)

### 1.2 目标用户

该项目的目标用户主要包括：

- 希望使用独立于大型商业公司的开源浏览器的用户。
- 关注互联网开放性、技术多样性以及开源软件发展的用户。
- 对浏览器内核、渲染引擎及 JavaScript 引擎等技术感兴趣的开发者和研究人员。
- 希望测试网站在不同浏览器内核下兼容性的 Web 开发人员。

目前该项目仍处于 Alpha 测试阶段，主要面向愿意尝试新技术并参与问题反馈的早期用户。

### 1.3 选择原因

我认为他们正在做的事情非常酷。

现代浏览器是一个极其复杂的软件系统，涉及计算机网络、编译原理、计算机图形学、操作系统等多个计算机科学领域。在已经存在成熟浏览器内核的情况下，Ladybird 仍然选择从零开始构建一个全新的浏览器内核，这本身就是一项极具挑战性的工作。

此外，在当前浏览器内核逐渐集中的背景下，一个依靠开源社区参与、非营利组织支持而发展的独立浏览器项目，对于维护互联网技术的多样性也具有一定的意义。

我希望通过调研该项目，了解这样一个规模庞大、技术复杂的开源项目是如何组织开发、进行协作以及持续维护的。

## 2. 开源许可证

- **许可证名称：** BSD 2-Clause License（BSD 两条款许可证）
- **许可证标识：** BSD-2-Clause
- **文件链接：** https://github.com/LadybirdBrowser/ladybird/blob/master/LICENSE

BSD 2-Clause License 是一种较为宽松的开源许可证，允许使用者对项目的源代码进行使用、修改、复制和再分发，也允许将其用于商业项目，且不强制要求衍生项目公开源代码。

**需要注意的义务：保留原有的版权声明、许可条件及免责声明。**

具体而言：

1. 以源代码形式重新分发时，必须保留原有的版权声明、许可条件以及免责声明。
2. 以二进制形式重新分发时，必须在随软件提供的文档或其他材料中包含上述内容。


## 3. 维护与活跃情况

### 3.1 版本发布情况

参考链接：[GitHub Releases](https://github.com/LadybirdBrowser/ladybird/releases)

根据项目官方网站及 GitHub 的版本发布记录，近期部分更新情况如下：

| 日期 | 版本或事件 | 主要内容 |
|---|---|---|
| 2026-11-23 | 正式进入 Alpha 阶段 | 向 macOS 和 Linux 用户提供公开测试版本 |
| 2026-11-30 | 11 月开发月报 | 更新 JavaScript 引擎、样式引擎及多线程布局等功能 |
| 2026-12-17 | 2026.51.1（Alpha） | 发布新的测试版本 |
| 2026-12-21 | 2026.51.2（Alpha） | 改进浏览器扩展功能、页面沙箱机制及文件下载功能 |

以上信息来自 GitHub Release 记录。[ladybird.org](https://ladybird.org/posts/alpha)

### 3.2 代码开发与协作情况

参考链接：[GitHub Pull Requests](https://github.com/LadybirdBrowser/ladybird/pulls)

通过观察项目仓库中的 Pull Request（PR，拉取请求），可以发现近期仍有多名开发人员提交代码修改。

| 日期 | PR 编号 | 主要内容 |
|---|---|---|
| 2026-12-20 | [#19341](https://github.com/LadybirdBrowser/ladybird/pull/19341) | 简化 JavaScript 即时编译器中的寻址及标签比较逻辑 |
| 2026-12-20 | [#19339](https://github.com/LadybirdBrowser/ladybird/pull/19339) | 修复事件循环中的线程队列生命周期问题 |
| 2026-12-20 | [#19338](https://github.com/LadybirdBrowser/ladybird/pull/19338) | 改进构建系统对旧版本 GNU Make 的兼容性 |

上述 PR 涉及 JavaScript 引擎、底层基础库以及构建系统等多个模块。[GitHub](https://github.com/LadybirdBrowser/ladybird/pulls)

由此可以看出，该项目目前仍在持续开展核心功能开发、性能优化以及兼容性维护工作。

### 3.3 社区参与及问题处理情况

参考链接：

- [GitHub Issues](https://github.com/LadybirdBrowser/ladybird/issues)
- [2026 年 11 月官方开发月报](https://ladybird.org/newsletter/2026-11-30/)

根据项目于 2026 年 11 月 30 日发布的官方开发月报，在 Alpha 版本发布后的前八天内，项目共收到了以下反馈：

| 反馈类型 | 数量 |
|---|---:|
| 网站兼容性问题 | 2,315 |
| 浏览器崩溃报告 | 1,447 |
| 合计 | 3,762 |

截至该月报发布时，约四分之一的反馈报告所涉及的问题已经得到解决。项目团队还在 Alpha 版本发布后的第一周内进行了四次更新。[ladybird.org](https://ladybird.org/newsletter/2026-11-30/)

此外，2026 年 12 月 21 日，GitHub 仓库中仍然有用户提交关于文件类型识别、浏览器扩展及网站兼容性等方面的问题。[GitHub](https://github.com/LadybirdBrowser/ladybird/issues)

这说明该项目拥有较为活跃的用户群体，同时开发团队也在持续处理用户反馈的问题。

### 3.4 总结

综合版本发布频率、代码开发情况以及社区问题反馈情况，可以认为：

**Ladybird 是一个目前维护状态良好、开发活跃度较高且处于快速发展阶段的开源项目。**

该项目具有持续的代码贡献、较为频繁的版本更新以及活跃的社区反馈，开发团队也在不断完善浏览器的核心功能。

但是，本次调研仍然存在以下局限性：

- 调研主要依据近期的公开数据，无法完全反映项目长期的维护情况。
- PR 的提交并不意味着相关代码已经通过审查并合并。
- 用户反馈数量较多，既能反映社区的参与程度，也说明软件仍然存在一定数量的问题。
- 项目目前仍处于 Alpha 阶段，其稳定性、安全性以及网站兼容性仍有待进一步验证。

因此，尽管该项目具有较高的开发活跃度，但目前仍难以判断其何时能够达到成熟商用浏览器的水平。

## 4. 参考资料与工具使用

### 4.1 主要参考资料

1. [Ladybird 官方网站](https://ladybird.org/)
2. [Ladybird GitHub 项目仓库](https://github.com/LadybirdBrowser/ladybird)
3. [Ladybird 开源许可证](https://github.com/LadybirdBrowser/ladybird/blob/master/LICENSE)
4. [Ladybird 版本发布记录](https://github.com/LadybirdBrowser/ladybird/releases)
5. [Ladybird Pull Requests](https://github.com/LadybirdBrowser/ladybird/pulls)
6. [Ladybird Issues](https://github.com/LadybirdBrowser/ladybird/issues)
7. [Ladybird is now in alpha——Alpha 版本发布公告](https://ladybird.org/posts/alpha/)
8. [This Month in Ladybird——2026 年 11 月开发月报](https://ladybird.org/newsletter/2026-11-30/)

### 4.2 AI 工具使用情况

- **使用工具：** ChatGPT
- **使用用途：** 辅助检索项目公开资料、整理项目维护及活跃情况、解释开源许可证条款，以及补充和润色调研报告。
- **人工核查方式：** 通过访问项目官方网站及 GitHub 仓库，对照 LICENSE 文件核查许可证条款，通过 Releases、Pull Requests、Issues 页面及官方开发月报核对相关数据、日期与开发记录，并检查 AI 生成内容是否与原始资料一致。