# Assignment4：Python项目打包、Docker容器化与GitHub Actions

**分值：12分｜完成方式：个人独立完成｜截止时间：待定**

## 一、作业目标

- 使用uv构建Python软件包，掌握Wheel和Source Distribution（sdist）的构建与安装验证。
- 使用Dockerfile构建容器镜像，实现Python项目及测试环境的容器化。
- 理解Python软件包与Docker镜像两种软件制品的区别及其适用场景。
- 使用GitHub Actions实现持续集成，自动完成软件测试、代码质量检查和软件制品构建。
- 将软件开发、测试、构建与交付过程结合起来，形成完整的软件工程实践。

## 二、作业要求

本次作业继续使用Assignment3创建的`web-info-extractor`个人GitHub仓库，不需要创建新项目，也不要求增加新的业务功能。

### 1. 构建并验证Python软件包

使用uv将`web-info-extractor`构建为可分发的Python软件包。

**（1）构建软件包**

检查并完善`pyproject.toml`中的项目元数据和构建配置，确保项目能够正确构建。

在项目根目录执行：

```bash
uv build
```

构建结果应包含：

- Wheel（`.whl`）：可安装的Python软件包分发格式。
- Source Distribution（`.tar.gz`）：源代码分发格式。

**（2）验证软件包**

在独立于项目开发环境的新Python虚拟环境中：

1. 安装构建得到的Wheel。
2. 验证能够正确导入软件包。
3. 调用网页信息提取功能，检查结果是否符合预期。

不得直接使用项目原有的`.venv`作为独立安装环境，也不能仅运行项目源码代替Wheel安装验证。

可以使用预先准备的HTML字符串验证解析功能，避免依赖外部网站。

**（3）记录构建结果**

在报告中提供：

- 实际执行的构建命令；
- Wheel和sdist文件名；
- 独立环境中的安装命令；
- 软件包导入、功能调用和运行结果。

不要求发布到PyPI或TestPyPI。

### 2. 使用Dockerfile容器化Python项目

为`web-info-extractor`编写Dockerfile，将Python项目及测试环境构建为Docker镜像。

**（1）编写Dockerfile**

要求：

1. 使用包含Python运行环境的基础镜像。
2. 使用uv管理容器内的Python环境和依赖。
3. 根据`pyproject.toml`和`uv.lock`安装依赖，保证依赖版本可复现。
4. 安装运行自动化测试所需的开发依赖，包括pytest等。
5. 将项目源码和测试代码复制到镜像中。
6. **将容器默认启动命令设置为运行pytest，执行项目全部测试。**
7. 不得直接复制宿主机的`.venv`作为容器运行环境。

默认启动命令应等效于：

```dockerfile
CMD ["uv", "run", "--no-sync", "pytest", "-q"]
```

如果采用其他实现方式，也必须保证直接运行容器时能够自动执行项目全部pytest测试。

同时编写`.dockerignore`，排除虚拟环境、Git元数据、缓存等不需要进入构建上下文的文件，但不得排除项目测试代码。

**（2）构建Docker镜像**

在项目根目录执行：

```bash
docker build -t web-info-extractor:0.1.0 .
```

检查镜像：

```bash
docker images web-info-extractor
```

**（3）运行并验证容器**

执行：

```bash
docker run --rm web-info-extractor:0.1.0
```

容器应自动运行pytest，并输出测试结果。

要求：

- 容器能够正常启动并执行pytest。
- 所有自动化测试均通过。
- 测试不依赖外部网站的可访问性。
- 测试失败时，容器应返回非零退出状态。

本次作业不要求在容器中额外实现命令行应用或Web服务。

**（4）记录构建与运行结果**

在报告中提供：

- Dockerfile主要指令及作用；
- `.dockerignore`配置说明；
- 镜像构建命令和关键结果；
- `docker run`命令及pytest运行结果。

不要求将镜像发布到Docker Hub或GHCR。

### 3. 使用GitHub Actions实现持续集成

在个人GitHub仓库中创建GitHub Actions Workflow，实现自动化质量检查与构建。

**（1）配置触发条件**

Workflow至少支持：

- Push：向仓库推送代码时触发。
- Pull Request：向默认分支提交PR时触发。

使用GitHub托管的Runner，不要求自行部署Runner。

**（2）自动执行测试与质量检查**

Workflow应完成以下任务：

1. 检出GitHub仓库代码。
2. 配置Python和uv运行环境。
3. 根据锁文件恢复项目依赖。
4. 使用pytest执行自动化测试。
5. 使用Ruff执行Lint和Format检查。

应复用Assignment3已有的测试和Ruff配置，不得通过删除测试、关闭质量检查等方式使Workflow通过。

**（3）自动构建Python软件包**

Workflow应执行：

```bash
uv build
```

确保成功生成Wheel和sdist。

使用GitHub Actions Artifact保存构建结果，以便从对应Workflow运行记录中获取软件包。

**（4）自动构建Docker镜像**

Workflow应执行Docker镜像构建，例如：

```bash
docker build -t web-info-extractor:ci .
```

确保能够在GitHub Actions环境中成功构建Docker镜像。

不要求将镜像上传至远程仓库，也不强制要求在Workflow中运行Docker容器。

**（5）验证Workflow**

完成配置后，至少：

1. 向个人仓库Push一次实际修改，触发Workflow。
2. 检查自动化测试与Ruff检查是否通过。
3. 确认Wheel、sdist和Docker镜像构建成功。
4. 确认Workflow运行记录中存在Python软件包Artifact。

报告中提供：

- Workflow配置文件链接；
- 至少一次成功的Workflow运行链接；
- 主要任务的执行结果；
- 软件包Artifact名称。

如果曾遇到Workflow失败，简要说明问题及解决方法。

**Workflow必须在GitHub Actions中实际成功运行，不能仅提交YAML配置文件。**

## 三、证据与命令记录

报告须包含以下信息，优先提供GitHub链接，终端输出使用Markdown代码块。

| 环节           | 应提交的证据                               |
| -------------- | ------------------------------------------ |
| 个人项目       | Assignment3的GitHub仓库URL                 |
| Python打包     | 构建命令、Wheel和sdist文件名、构建结果     |
| 软件包验证     | 独立环境安装命令、导入及功能调用结果       |
| Dockerfile     | 文件链接、主要指令及设计说明               |
| Docker镜像     | 构建命令、镜像信息、容器中pytest的运行结果 |
| GitHub Actions | Workflow配置文件链接、触发条件及任务说明   |
| CI运行         | 成功的Workflow运行链接、测试及构建结果     |
| 构建产物       | GitHub Actions Artifact名称                |
| 软件制品比较   | Python软件包与Docker镜像的区别及适用场景   |

命令必须来自实际操作，可以包含失败后的修正过程。

不要求提交截图或完整终端日志，报告中的关键输出应足以说明操作结果。

教师将以仓库代码、配置和实际运行结果作为主要验证依据。

## 四、提交方式

继续使用Assignment3的个人GitHub仓库：

```text
web-info-extractor
```

在该仓库中完成软件包构建配置、Dockerfile及GitHub Actions Workflow。

Markdown报告提交至教师课程仓库：

```text
OSSDT-26/assignments4/<学号后6位>.md
```

在自己Fork的课程仓库中创建新的提交分支，通过PR向教师`OSSDT-26`仓库的默认分支提交报告。

PR标题建议为：

```text
Assignment4：<学号后6位>——软件构建与自动化
```

提交要求：

- 个人项目仓库保持公开。
- 课程提交PR仅新增或更新自己的报告文件。
- 不得将个人项目源码、Wheel或Docker镜像复制到课程仓库。
- 构建产物不要求提交到Git版本库。
- 报告中所有GitHub链接须可访问。
- 不得提交Token、密码、API密钥等敏感信息。
- 课程提交PR由教师处理，不以教师在截止前完成合并作为按时提交的条件。

本次作业与个人课程项目分开，课程项目仍要求独立开发一个完整的开源软件项目。

## 五、报告模板

````markdown
# Assignment4：Python项目打包、Docker容器化与GitHub Actions

- 个人标识：
- 个人项目仓库URL：
- 完成日期：YYYY-MM-DD

## 1. Python软件包构建

### 1.1 构建配置

简要说明pyproject.toml中的构建配置及必要修改。

### 1.2 构建结果

- 构建命令：
- Wheel文件名：
- sdist文件名：
- 关键终端输出：

### 1.3 独立环境安装与验证

- 独立环境创建命令：
- Wheel安装命令：
- 软件包导入与功能调用方式：
- 实际运行结果：

## 2. Docker容器化

### 2.1 Dockerfile设计

- Dockerfile链接：
- 基础镜像：
- uv与依赖安装方式：
- 项目源码和测试代码复制方式：
- 容器默认启动命令：
- .dockerignore配置说明：

### 2.2 镜像构建与运行

- docker build命令及结果：
- docker images检查结果：
- docker run命令：
- 容器内pytest运行结果：

## 3. GitHub Actions

### 3.1 Workflow配置

- Workflow文件链接：
- 触发事件：
- 使用的Runner：
- 主要Jobs及其任务：

### 3.2 自动化测试与代码质量检查

- pytest运行结果：
- Ruff Lint运行结果：
- Ruff Format运行结果：

### 3.3 软件制品构建

- Wheel和sdist构建结果：
- Docker镜像构建结果：
- GitHub Actions Artifact名称：

### 3.4 Workflow运行记录

- 成功的Workflow运行链接：
- 各任务执行状态：
- 遇到的问题及解决方式（如有）：

## 4. 主要操作命令

按实际操作顺序，列出关键命令、用途及执行结果。
````

## 六、评分标准

| 评分项           | 评价依据                                                                           |   分值 |
| ---------------- | ---------------------------------------------------------------------------------- | -----: |
| Python打包与验证 | 正确构建Wheel和sdist；在独立环境中安装并成功调用项目功能                           |      3 |
| Docker容器化     | Dockerfile配置合理；镜像成功构建；运行容器自动执行pytest且测试通过                 |      3 |
| GitHub Actions   | 正确配置Push/PR触发；自动执行pytest、Ruff、Wheel和Docker构建；Workflow实际运行成功 |      4 |
| 记录与分析       | 仓库及Workflow链接完整；实际命令和结果清楚；                                       |      2 |
| **合计**         |                                                                                    | **12** |

评分采用自动化检查与人工评阅相结合的方式。

自动化检查主要验证Wheel构建与安装、Docker镜像构建及pytest运行、GitHub Actions配置和执行结果。

人工评阅主要考查Dockerfile与Workflow设计是否合理，以及对两种软件制品的理解。

仅提交配置文件但未完成实际构建或Workflow运行，不能获得对应任务的全部分数。

## 七、提交前检查

- [ ] 已继续使用Assignment3的`web-info-extractor`项目。
- [ ] `uv build`能够成功生成Wheel和sdist。
- [ ] 已在独立Python环境中安装Wheel，并成功调用软件包功能。
- [ ] 已编写Dockerfile和`.dockerignore`。
- [ ] Docker镜像包含项目源码、测试代码及测试所需依赖。
- [ ] 执行`docker run --rm web-info-extractor:0.1.0`能够自动运行pytest，且所有测试通过。
- [ ] GitHub Actions已配置Push和PR触发。
- [ ] Workflow能够自动运行pytest及Ruff Lint和Format检查。
- [ ] Workflow能够自动构建Wheel、sdist和Docker镜像。
- [ ] GitHub Actions至少有一次成功运行，并保存Python软件包Artifact。
- [ ] 报告包含必要的命令、关键输出及可核查的GitHub链接。
- [ ] 课程提交PR仅包含自己的`assignments4/<学号后6位>.md`。
