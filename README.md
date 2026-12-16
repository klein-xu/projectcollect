# Project Collect

收集并分类值得关注的开源项目。每个条目格式为：**项目名 —（链接）** + 一句话介绍。

> 欢迎通过 Issue / PR 推荐新项目，或修正失效链接与不准确的描述。

## 目录

- [AI 与大模型](#ai-与大模型)
- [开发工具与效率](#开发工具与效率)
- [前端开发](#前端开发)
- [后端与框架](#后端与框架)
- [数据库与存储](#数据库与存储)
- [DevOps 与云原生](#devops-与云原生)
- [设计与创意](#设计与创意)
- [数据分析与可视化](#数据分析与可视化)
- [安全与隐私](#安全与隐私)
- [学习资源](#学习资源)

## AI 与大模型

- [Ollama](https://github.com/ollama/ollama) 一条命令在本地跑起 Llama、Qwen 等开源大模型。
- [vLLM](https://github.com/vllm-project/vllm) 高性能大模型推理引擎，吞吐量高、显存利用率好。
- [llama.cpp](https://github.com/ggml-org/llama.cpp) 纯 C/C++ 实现的大模型推理，让消费级设备也能跑模型。
- [LangChain](https://github.com/langchain-ai/langchain) 构建大模型应用的开源框架，提供链式编排与工具集成。
- [Dify](https://github.com/langgenius/dify) 可视化编排 LLM 应用与 Agent 的工作台，支持 RAG 与工作流。
- [n8n](https://github.com/n8n-io/n8n) 可自托管的工作流自动化工具，节点丰富并原生支持 AI 能力。
- [stable-diffusion-webui](https://github.com/AUTOMATIC1111/stable-diffusion-webui) 功能全面的 Stable Diffusion 文生图 Web 界面。
- [Whisper](https://github.com/openai/whisper) OpenAI 开源的多语言语音识别模型，准确率高、泛化强。
- [ComfyUI](https://github.com/comfyanonymous/ComfyUI) 基于节点图的 Diffusion 图像生成工作流界面。
- [LlamaIndex](https://github.com/run-llama/llama_index) 面向大模型的数据框架，专为 RAG 检索增强场景设计。
- [Open WebUI](https://github.com/open-webui/open-webui) 可离线运行的 ChatGPT 风格大模型对话前端。
- [RAGFlow](https://github.com/infiniflow/ragflow) 基于深度文档理解的 RAG 引擎，擅长处理复杂格式文档。

## 开发工具与效率

- [neovim](https://github.com/neovim/neovim) 现代化重构的 Vim 编辑器，扩展性与脚本能力更强。
- [VS Code](https://github.com/microsoft/vscode) 跨平台开源代码编辑器，插件生态极其丰富。
- [ripgrep](https://github.com/BurntSushi/ripgrep) 极速递归文本搜索工具，速度远超 grep。
- [fzf](https://github.com/junegunn/fzf) 通用命令行模糊查找器，可接入一切列表场景。
- [tldr](https://github.com/tldr-pages/tldr) 社区维护的命令行工具简明示例手册。
- [bat](https://github.com/sharkdp/bat) 带语法高亮与 Git 信息的 cat 增强版。
- [Windows Terminal](https://github.com/microsoft/terminal) 现代终端模拟器，支持多标签与 GPU 渲染。
- [oh-my-zsh](https://github.com/ohmyzsh/ohmyzsh) 管理 Zsh 配置的框架，插件与主题丰富。
- [starship](https://github.com/starship/starship) 轻量、快速且可高度定制的跨 Shell 提示符。
- [Git](https://github.com/git/git) 分布式版本控制系统，现代软件开发的基础设施。
- [just](https://github.com/casey/just) 类似 Make 的命令运行器，作为项目任务脚本更友好。
- [vim-plug](https://github.com/junegunn/vim-plug) 轻量级 Vim 插件管理器，配置简单、加载快。
- [Carbon](https://github.com/carbon-app/carbon) 把代码片段生成漂亮图片用于分享。

## 前端开发

- [React](https://github.com/facebook/react) 用于构建用户界面的声明式 JavaScript 库。
- [Vue](https://github.com/vuejs/core) 渐进式、易上手的 JavaScript 前端框架。
- [Svelte](https://github.com/sveltejs/svelte) 编译期框架，运行时体积极小、性能出色。
- [Vite](https://github.com/vitejs/vite) 基于原生 ESM 的新一代前端构建工具，开发启动极快。
- [Next.js](https://github.com/vercel/next.js) 基于 React 的全栈框架，支持 SSR、SSG 与路由约定。
- [Nuxt](https://github.com/nuxt/nuxt) 基于 Vue 的全栈框架，开箱支持服务端渲染与自动导入。
- [Tailwind CSS](https://github.com/tailwindlabs/tailwindcss) 原子化 CSS 框架，直接用工具类编写样式。
- [TypeScript](https://github.com/microsoft/TypeScript) 为 JavaScript 增加静态类型系统的语言超集。
- [shadcn/ui](https://github.com/shadcn-ui/ui) 可复制进项目的 React 组件集合，样式完全可改。
- [Astro](https://github.com/withastro/astro) 内容优先的站点框架，默认零 JS 并按需水合。
- [Pinia](https://github.com/vuejs/pinia) Vue 官方推荐的轻量状态管理库。
- [TanStack Query](https://github.com/TanStack/query) 强大的异步数据请求与缓存管理库。
- [Vitest](https://github.com/vitest-dev/vitest) 由 Vite 驱动的极速单元测试框架。
- [Playwright](https://github.com/microsoft/playwright) 跨浏览器端到端测试与自动化工具。
- [pnpm](https://github.com/pnpm/pnpm) 快速、节省磁盘空间的 Node.js 包管理器。
- [Bun](https://github.com/oven-sh/bun) 一体化 JS 运行时，集成打包器、测试与包管理。

## 后端与框架

- [Django](https://github.com/django/django) 功能完备的 Python Web 框架，自带 ORM 与后台管理。
- [FastAPI](https://github.com/fastapi/fastapi) 高性能 Python API 框架，类型驱动并自动生成文档。
- [Flask](https://github.com/pallets/flask) 轻量灵活的 Python 微框架，扩展自由组合。
- [Spring Boot](https://github.com/spring-projects/spring-boot) 快速构建生产级 Java 应用的基础框架。
- [Gin](https://github.com/gin-gonic/gin) 高性能的 Go Web 框架，API 简洁、中间件丰富。
- [Go](https://github.com/golang/go) 简洁高效、内置并发的编程语言与运行时。
- [Rust](https://github.com/rust-lang/rust) 兼具内存安全与高性能的系统级编程语言。
- [Node.js](https://github.com/nodejs/node) 让 JavaScript 运行在服务端的跨平台运行时。
- [Deno](https://github.com/denoland/deno) 默认安全、原生支持 TypeScript 的现代 JS 运行时。
- [Laravel](https://github.com/laravel/framework) 优雅的 PHP Web 框架，生态与工具链成熟。
- [Rails](https://github.com/rails/rails) 约定优于配置的 Ruby Web 开发框架。
- [Supabase](https://github.com/supabase/supabase) 开源 Firebase 替代方案，提供数据库、鉴权与存储。
- [Echo](https://github.com/labstack/echo) 轻量高性能的 Go Web 框架，API 设计简洁。

## 数据库与存储

- [PostgreSQL](https://github.com/postgres/postgres) 功能强大的开源关系型数据库，扩展性极佳。
- [Redis](https://github.com/redis/redis) 高性能内存键值数据库，常用于缓存与消息队列。
- [SQLite](https://github.com/sqlite/sqlite) 嵌入式关系型数据库，零配置、单文件存储。
- [MongoDB](https://github.com/mongodb/mongo) 面向文档的 NoSQL 数据库，模式灵活。
- [ClickHouse](https://github.com/ClickHouse/ClickHouse) 列式存储的分析型数据库，查询性能极高。
- [DuckDB](https://github.com/duckdb/duckdb) 嵌入式分析型数据库，单机也能做 OLAP。
- [TiKV](https://github.com/tikv/tikv) 分布式事务型键值数据库，为 TiDB 提供底层存储。
- [Milvus](https://github.com/milvus-io/milvus) 专为向量检索设计的开源向量数据库。
- [Meilisearch](https://github.com/meilisearch/meilisearch) 开箱即用的全文与向量搜索引擎，API 友好。
- [MinIO](https://github.com/minio/minio) 高性能 S3 兼容对象存储，适合私有化部署。

## DevOps 与云原生

- [Docker](https://github.com/moby/moby) 基于容器的应用打包与分发引擎。
- [Kubernetes](https://github.com/kubernetes/kubernetes) 容器编排事实标准，用于声明式部署与扩缩容。
- [Terraform](https://github.com/hashicorp/terraform) 声明式基础设施即代码工具，多云通用。
- [Ansible](https://github.com/ansible/ansible) 无 Agent 的自动化配置管理与部署工具。
- [Prometheus](https://github.com/prometheus/prometheus) 云原生监控与告警系统，指标采集能力强。
- [Grafana](https://github.com/grafana/grafana) 可视化监控仪表盘，支持多样数据源。
- [Traefik](https://github.com/traefik/traefik) 自动感知容器的现代反向代理与负载均衡。
- [Jenkins](https://github.com/jenkinsci/jenkins) 老牌可扩展 CI/CD 自动化服务器。
- [Helm](https://github.com/helm/helm) Kubernetes 应用包管理器，模板化管理部署。
- [Argo CD](https://github.com/argoproj/argo-cd) 基于 GitOps 的 Kubernetes 持续交付工具。
- [Gitea](https://github.com/go-gitea/gitea) 轻量自托管的 Git 代码托管与协作平台。
- [act](https://github.com/nektos/act) 在本地运行 GitHub Actions 工作流的命令行工具。

## 设计与创意

- [Penpot](https://github.com/penpot/penpot) 开源的设计与原型协作平台，兼容 SVG 标准。
- [Excalidraw](https://github.com/excalidraw/excalidraw) 手绘风格的在线白板，画架构图与草图很方便。
- [tldraw](https://github.com/tldraw/tldraw) 可嵌入的协作白板 SDK，交互体验流畅。
- [Blender](https://github.com/blender/blender) 全流程开源三维创作套件，覆盖建模到渲染。
- [sculta](https://github.com/wrong-nebula/sculta) 纯 Rust 的轻量 3D 建模引擎，为 AI Agent 提供 B-rep 建模与 MCP 服务。
- [GIMP](https://github.com/GNOME/gimp) 开源位图图像编辑软件，插件扩展丰富。
- [Inkscape](https://github.com/inkscape/inkscape) 专业级开源矢量图形编辑工具。
- [Mermaid](https://github.com/mermaid-js/mermaid) 用文本语法绘制流程图与时序图并渲染成 SVG。
- [D2](https://github.com/terrastruct/d2) 现代文本转图表语言，适合画架构图。

## 数据分析与可视化

- [Pandas](https://github.com/pandas-dev/pandas) Python 数据分析的事实标准，提供 DataFrame 抽象。
- [Polars](https://github.com/pola-rs/polars) 基于 Rust 的极速 DataFrame 库，支持惰性执行与流式处理。
- [Jupyter](https://github.com/jupyter/notebook) 交互式笔记本环境，数据科学家的常用工作台。
- [Apache Superset](https://github.com/apache/superset) 功能强大的开源 BI 与数据探索平台。
- [Metabase](https://github.com/metabase/metabase) 上手简单的开源 BI 工具，非技术人员也能用。
- [Apache Spark](https://github.com/apache/spark) 分布式大数据计算引擎，支持批处理与流处理。
- [Apache Flink](https://github.com/apache/flink) 低延迟、高吞吐的分布式流处理框架。
- [ECharts](https://github.com/apache/echarts) 百度开源的强大声明式可视化图表库。
- [D3.js](https://github.com/d3/d3) 基于数据驱动文档的底层可视化工具库。
- [Matplotlib](https://github.com/matplotlib/matplotlib) Python 最常用的绘图与可视化库。

## 安全与隐私

- [Wireshark](https://github.com/wireshark/wireshark) 网络协议分析神器，抓包与流量排查必备。
- [nmap](https://github.com/nmap/nmap) 网络探测与端口扫描工具，安全评估基础工具。
- [Trivy](https://github.com/aquasecurity/trivy) 扫描容器镜像、依赖与配置漏洞的一体化工具。
- [Vault](https://github.com/hashicorp/vault) 集中管理密钥、证书与敏感凭据的工具。
- [Bitwarden](https://github.com/bitwarden/server) 开源密码管理服务，支持自托管。
- [fail2ban](https://github.com/fail2ban/fail2ban) 通过日志监控自动封禁恶意 IP 的防护工具。
- [Metasploit](https://github.com/rapid7/metasploit-framework) 渗透测试框架，用于漏洞验证与攻防演练。
- [KeePassXC](https://github.com/keepassxreboot/keepassxc) 跨平台本地密码管理器，密码库完全自控。
- [OpenSSF Scorecard](https://github.com/ossf/scorecard) 自动化评估开源项目安全实践水平的工具。

## 学习资源

- [free-programming-books](https://github.com/EbookFoundation/free-programming-books) 汇总全球免费编程书籍与教程的清单。
- [developer-roadmap](https://github.com/kamranahmedse/developer-roadmap) 以路线图形式呈现各方向开发者学习路径。
- [awesome](https://github.com/sindresorhus/awesome) 各类「Awesome 清单」的总索引。
- [CS-Notes](https://github.com/CyC2018/CS-Notes) 整理计算机基础、算法与面试知识的中文笔记。
- [system-design-primer](https://github.com/donnemartin/system-design-primer) 系统设计学习指南，含大量案例与面试题。
- [build-your-own-x](https://github.com/codecrafters-io/build-your-own-x) 通过动手造轮子来掌握技术的教程合集。
- [JavaScript.info](https://github.com/javascript-tutorial/en.javascript.info) 现代 JavaScript 教程，讲解系统且配有练习。
- [rustlings](https://github.com/rust-lang/rustlings) 通过小练习快速上手 Rust 的交互式课程。
- [TheAlgorithms](https://github.com/TheAlgorithms/Python) 用多种语言实现常见算法的学习仓库。
- [Hello-Agents](https://github.com/datawhalechina/hello-agents) 面向初学者的智能体系统原理与实战中文教程。

## 贡献指南

1. 新增项目请在对应分类下按主题相关性追加。
2. 格式统一为：`- [项目名](项目地址) 一句话介绍。`（一句话介绍不超过 40 字，以句号结尾）
3. 优先收录活跃维护、文档完善、有代表性的开源项目。
4. 提交前请确认链接可访问，且项目未在列表中重复出现。
