# Assignment3：基于Coding Agent的Python软件开发与质量保障

**分值：25分｜完成方式：个人独立完成｜截止时间：待定**

## 一、作业目标

- 使用uv创建Python项目，管理运行环境与第三方依赖，分析软件包的直接和间接依赖关系。
- 调研开源项目中的`AGENTS.md`/`CLAUDE.md`与Skills，编写项目级Agent指令，使用Coding Agent辅助开发。
- 使用指定的第三方软件包，实现一个简单但完整的Python功能。
- 使用pytest编写自动化测试，通过pytest-cov分析语句覆盖率与分支覆盖率。
- 使用Ruff检查代码质量，通过pre-commit实现Git提交前的自动化检查。
- 使用Git记录项目的阶段性开发过程，提供可核查的代码与实验结果。

## 二、作业要求

### 1. 调研开源项目中的Agent指令与Skills

在GitHub上选择一个具有`AGENTS.md`或`CLAUDE.md`，并配置了至少一个Skill的开源项目，完成以下调研：

1. 提供项目GitHub链接，简要介绍其功能。
2. 阅读`AGENTS.md`或`CLAUDE.md`，总结其中规定的主要内容，例如项目结构、编码规范、开发流程、测试要求等。
3. 列出项目提供的Skills，简要说明其用途。
4. 选择一个Skill，说明其功能、适用场景，以及触发或调用方式。

如果Skill没有明确的自动触发条件，应如实说明其使用方式，不得自行编造。

调研结果写入课程仓库的Markdown报告，不需要放入个人开发仓库。

### 2. 使用uv创建项目并管理依赖

在自己的GitHub账号下创建公开仓库`web-info-extractor`，使用uv初始化Python项目：

```bash
uv init --package web-info-extractor
```

本次作业指定使用以下两个第三方软件包：

| 软件包 | 用途 |
|---|---|
| `requests` | 发送HTTP请求，获取网页HTML |
| `beautifulsoup4` | 解析HTML并提取网页信息 |

要求：

1. 使用uv管理Python环境、运行时依赖和开发依赖。
2. 两个指定软件包必须实际参与功能实现，不得仅添加依赖而不使用。
3. 保留项目的依赖配置与锁定信息，确保其他人可以恢复环境。
4. 使用`uv tree`分析项目依赖关系，并在报告中说明：
   - 项目声明的直接运行时依赖及其解析版本；
   - `requests`自身的直接依赖及进一步引入的间接依赖；
   - `beautifulsoup4`自身的直接依赖及进一步引入的间接依赖；
   - 这些间接依赖为什么不需要全部显式声明在项目依赖配置中。

依赖分析应基于实际解析结果，不能只粘贴命令输出而不作解释。

### 3. 编写Agent指令并使用Coding Agent开发

在开始功能开发之前，创建`AGENTS.md`或`CLAUDE.md`，作为项目级Agent指令文件。

**初始版本**至少应包含：

- 项目目标及主要功能；
- 所使用的开发工具；
- 项目代码组织与基本编码规范；
- 对Coding Agent开发行为的要求。

随后选择一种Coding Agent辅助完成第4节规定的功能开发。

完成测试和代码质量工具配置后，**再次更新Agent指令文件**，补充实际项目结构、测试运行命令、覆盖率要求、Ruff与pre-commit检查命令等内容。

报告须说明使用的Coding Agent、1—2个有代表性的Prompt、Agent完成的工作，以及自己如何检查或修改生成的代码。不需要提交完整的Agent对话记录。

### 4. 实现网页信息提取功能

开发一个简单的Python网页信息提取工具。

**输入：** 一个网页URL。

**输出：**

- 网页标题；
- 页面中有效超链接的绝对URL列表；
- 去重后的超链接数量。

例如，给定网页URL `https://example.com/`，其HTML如下：

```html
<html>
  <head><title>Example Page</title></head>
  <body>
    <a href="/docs">Documentation</a>
    <a href="https://example.com/about">About</a>
    <a href="/docs">Documentation</a>
  </body>
</html>
```

预期结果：

```text
Title: Example Page
Links: 2
- https://example.com/docs
- https://example.com/about
```

**具体要求：**

1. 至少包含一个负责HTML解析的函数，以及一个负责网页获取与信息提取的类，二者均应承担实际功能。
2. 使用`requests`获取网页内容，使用`beautifulsoup4`解析HTML。
3. 提取`<title>`中的文本；缺少标题时返回空字符串。
4. 提取`<a>`标签中的有效`href`，将相对URL转换为绝对URL，仅保留HTTP和HTTPS链接。
5. 按首次出现顺序对链接去重，并返回去重后的链接数量。
6. 能够正确处理没有有效链接的页面，并对HTTP请求失败提供合理的异常处理。
7. HTTP请求应设置超时，避免无限等待。
8. 提供简单的运行方式，能够输入URL并输出提取结果。

建议将HTML解析与HTTP请求分离，便于独立测试。

**核心业务代码建议控制在100行左右，原则上不超过150行**，不计测试、配置文件、注释及空行。不要求开发GUI、Web服务或复杂CLI框架。

### 5. 编写自动化测试并分析覆盖率

使用pytest编写有实际意义的测试，至少覆盖：

- 正常网页的标题和链接提取；
- 缺少标题的页面；
- 没有有效链接的页面；
- 相对链接、重复链接；
- HTTP请求失败的情况。

测试中应使用Fake、Stub、Mock或pytest提供的相关机制模拟HTTP请求和响应，**自动化测试不得依赖真实网站的可访问性**。

使用pytest-cov测量覆盖率，例如：

```bash
uv run pytest --cov=web_info_extractor --cov-branch --cov-report=term-missing
```

**覆盖率要求：**

1. 自行编写的业务代码语句覆盖率达到**100%**。
2. 分支覆盖率达到**至少50%**，且业务代码中应包含实际有意义的条件分支。
3. 在报告中分别列出语句覆盖率和分支覆盖率。
4. 列出未覆盖的分支、对应代码位置及未覆盖原因。
5. 不得通过`# pragma: no cover`、不合理的覆盖排除配置等方式人为提高覆盖率。

测试应具有真实意义，断言必须检查功能结果或预期行为，不得只为达到覆盖率数值而编写无效测试。

### 6. 配置Ruff与pre-commit

在`pyproject.toml`中配置Ruff，至少包含以下设置：

```toml
[tool.ruff]
line-length = 88

[tool.ruff.lint]
select = ["E4", "E7", "E9", "F"]
```

使用Ruff完成静态代码检查与格式检查：

```bash
uv run ruff check .
uv run ruff format --check .
```

配置pre-commit，使其在Git提交前自动执行Ruff Lint和Format检查。

要求安装Git Hook，并能够通过：

```bash
uv run pre-commit install
uv run pre-commit run --all-files
```

在报告中记录实际执行的命令与关键输出。教师将根据提交的配置重新执行检查，不以报告中粘贴的成功信息作为唯一依据。

### 7. 按照六个阶段完成Git提交

项目开发应按照以下阶段逐步进行，每个阶段至少保留一次有实际内容的Commit：

| 阶段 | 开发任务 | 建议Commit Message |
|---|---|---|
| 1 | 使用uv初始化项目 | `chore: initialize project` |
| 2 | 编写初始Agent指令文件 | `docs: add agent instructions` |
| 3 | 添加指定依赖，使用Coding Agent完成主要功能 | `feat: implement web extractor` |
| 4 | 编写自动化测试并分析覆盖率 | `test: add automated tests` |
| 5 | 配置Ruff与pre-commit | `chore: configure quality checks` |
| 6 | 更新Agent指令文件，完善开发和质量规范 | `docs: update agent instructions` |

要求：

- 六个阶段应按照上述顺序推进，Git历史能够反映项目的演进。
- 每个阶段完成之后提交一次，允许每个阶段有多次Commit，不要求恰好六次。
- Commit说明应准确概括修改内容，不得为了凑数量制造无意义提交。
- 不得在完成全部开发后人为伪造或补造阶段性历史。
- 应在第五阶段安装并验证pre-commit，在最后阶段提交前确保检查能够正常运行。

## 三、证据与命令记录

报告应提供可供教师核查的链接、命令及关键结果。

| 环节 | 应提交的证据 |
|---|---|
| 个人仓库 | GitHub仓库URL、项目功能及运行方法 |
| 开源项目调研 | 调研仓库链接、Agent指令文件、Skills及选定Skill分析 |
| 依赖管理 | 实际依赖版本、`uv tree`输出及直接/间接依赖分析 |
| Coding Agent | 使用的Agent、代表性Prompt、开发过程与人工检查说明 |
| Agent指令 | 初始与最终版本的Commit链接及主要变化 |
| 功能开发 | 主要功能对应的代码位置、调用方式和运行结果 |
| 自动化测试 | pytest命令、测试结果、语句与分支覆盖率、未覆盖分支分析 |
| 质量检查 | Ruff与pre-commit配置、运行命令及关键输出 |
| Git过程 | 六个开发里程碑的Commit链接和修改内容 |

命令应来自实际操作，可以包含失败后的修正过程。**终端输出统一使用Markdown代码块，不要求截图。**

仓库代码、配置和Git历史是主要验证依据，报告中的终端输出用于辅助说明。不得提交Token、密码或其他敏感信息。

## 四、提交方式

项目代码保留在**个人GitHub仓库**中，只将Markdown报告提交至教师课程仓库：

```text
OSSDT-26/assignments3/<学号后6位>.md
```

个人仓库使用名称：

```text
web-info-extractor
```

在自己Fork的课程仓库中创建新的提交分支，通过PR向教师`OSSDT-26`仓库的默认分支提交报告。PR标题建议为：

```text
Assignment3：<学号后6位>——Python开发与质量保障
```

提交前检查变更范围，仅新增或更新自己的报告。不要将个人项目的代码复制到课程仓库，也不要修改作业说明或他人文件。

个人项目仓库和其中的提交历史用于展示开发结果；课程仓库中的PR仅用于提交作业报告。课程提交PR由教师处理，不以教师在截止前完成合并作为按时提交的条件。

**个人项目仓库及报告中提供的证据链接须是公开的。**

本次练习仓库与个人课程项目仓库分开。后续作业将继续使用本次创建的`web-info-extractor`项目完成打包、Docker容器化和GitHub Actions实践。

## 五、报告模板

````markdown
# Assignment3：基于Coding Agent的Python开发与质量保障

- 个人标识：
- 个人项目仓库URL：
- 使用的Coding Agent：
- 完成日期：YYYY-MM-DD

## 1. 开源项目Agent指令与Skill调研

- 调研项目URL：
- AGENTS.md/CLAUDE.md文件链接：
- Agent指令的主要内容：
- 项目提供的Skills及用途：
- 选定Skill的名称与文件链接：
- 该Skill的功能、适用场景及触发/调用方式：

## 2. 项目创建与依赖分析

- uv初始化与依赖安装命令：
- requests、beautifulsoup4的解析版本：

### 2.1 依赖关系

粘贴关键`uv tree`输出，并说明：
- 两个指定软件包各自的直接依赖；
- 它们进一步引入的间接依赖；
- 直接依赖和间接依赖的区别。

## 3. Coding Agent辅助开发

- 初始Agent指令文件及Commit链接：
- 代表性Prompt及其用途：
- Agent完成的主要工作：
- 人工检查或修改的内容：
- 最终Agent指令文件及Commit链接：
- 两个版本的主要变化：

## 4. 功能实现与运行

- 主要函数和类的名称及职责：
- requests和beautifulsoup4的使用方式：
- 项目运行命令：
- 一组实际输入及输出结果：

## 5. 自动化测试与覆盖率

- 测试命令和运行结果：
- 主要测试场景与断言：
- 语句覆盖率及计算依据：
- 分支覆盖率及计算依据：
- 未覆盖分支的位置与原因：

## 6. Ruff与pre-commit

- Ruff配置说明：
- pre-commit配置说明：
- 实际执行的命令：
- 关键终端输出与检查结果：

## 7. Git开发过程

| 阶段 | Commit链接 | 主要修改 |
|---|---|---|
| 1. 项目初始化 | | |
| 2. 初始Agent指令 | | |
| 3. 依赖与功能开发 | | |
| 4. 自动化测试 | | |
| 5. 质量检查配置 | | |
| 6. Agent指令更新 | | |

如有额外提交，可补充说明。
````

## 六、评分标准

| 评分项 | 评价依据 | 分值 |
|---|---|---:|
| 开源项目调研 | Agent指令文件分析；Skills调研及一个Skill的功能、适用场景和触发方式 | 3 |
| 项目与依赖管理 | uv初始化、指定依赖的正确管理与使用、直接和间接依赖分析 | 4 |
| Agent辅助开发 | 初始与最终Agent指令、代表性Prompt、开发过程和人工检查 | 4 |
| 功能实现 | 网页获取、标题与链接提取、链接规范化与去重、异常处理、功能可运行 | 5 |
| 自动化测试 | 有意义的测试、语句覆盖率100%、分支覆盖率≥50%、未覆盖分支分析 | 6 |
| 代码质量与Git | Ruff与pre-commit配置及执行、六阶段有效Git提交 | 3 |
| **合计** | | **25** |

评分采用自动化检查与人工评阅相结合的方式。自动化检查主要验证功能行为、测试运行、覆盖率及配置有效性；人工评阅主要考查调研质量、Agent使用过程、测试有效性和代码设计。

## 七、提交前检查

- [ ] 已创建公开的`web-info-extractor`个人GitHub仓库，并使用uv初始化项目。
- [ ] 已调研包含Agent指令文件及Skills的开源项目，完成一个Skill的详细分析。
- [ ] 已正确使用`requests`和`beautifulsoup4`，完成直接/间接依赖分析。
- [ ] 已编写初始Agent指令，使用Coding Agent开发功能，并在最后更新指令。
- [ ] 已实现网页标题、链接提取、相对URL处理、去重和基本异常处理。
- [ ] 已编写有效的pytest测试，不依赖真实网站；语句覆盖率100%、分支覆盖率至少50%，并分析未覆盖分支。
- [ ] Ruff检查和格式检查均通过，pre-commit能够正常运行。
- [ ] Git历史中包含六个有效开发里程碑，提供对应Commit链接。
- [ ] Markdown报告包含实际命令、关键输出及必要的分析说明，无须截图。
- [ ] 课程提交PR仅包含自己的`assignments3/<学号后6位>.md`。
