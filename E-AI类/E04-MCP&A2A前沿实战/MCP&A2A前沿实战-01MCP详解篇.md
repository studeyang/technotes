> 来自极客时间《MCP&A2A前沿实战》

# 开篇词｜浪潮拐点——为何MCP与A2A诞生在此时此刻？

AI 时代的时间仿佛被按下了加速键。技术更迭令人目不暇接，每一项技术突破都如同汹涌的海浪，不断冲击并拓展着我们对于 AI 的认知边界，重塑 AI 应用开发能力的边界。

**大模型应用工程化过程的三大难题**

大模型尽管可以作为智能系统的“核心引擎”，但大模型应用工程化挑战如影随形。开发者面临三大难题：

1、模型与外部世界的割裂

大模型是基于概率计算的新范式，这种新范式虽强大，但仍需要与传统的结构化计算范式相结合，也就是通过工具调用来完成精确任务。

而目前传统结构化工具和大模型之间是割裂的，大模型难以直接、动态地接入实时数据、数据库或企业工具。

2、Agent 协作的孤岛效应

AI Agent 的兴起让“做事”的智能体成为可能，但不同框架（如 LangGraph、AutoGen、CrewAI）各自为政，缺乏统一的通信标准，跨平台协作如同“鸡同鸭讲”。

3、复杂场景的工程化瓶颈

从搜索助手到企业知识中台，RAG（检索增强生成）与多 Agent 系统需要处理多源数据、多模态交互和长时任务，现有工具链难以提供统一的解决方案。

就在此时，MCP 和 A2A 应运而生，恰如涓涓细流汇聚成江河，为“模型主控、客户端驱动”的范式提供了标准化、可扩展的协议层。

它们解决了上述痛点，为大模型应用的工程化铺平了道路。

<img src="https://technotes.oss-cn-shenzhen.aliyuncs.com/2026/202611031622579.png" alt="img" style="zoom: 50%;" />

对于这两个新技术，我们可以先看看它们的核心理解，以及解决了什么问题，这样更容易抓住其本质。

**MCP：模型主控，客户端驱动**

Model Context Protocol（MCP） 翻译成中文是模型上下文协议。

传统上，将 AI 系统连接到外部工具需要集成多个 API。每个 API 集成都意味着单独的代码、文档、身份验证方法、错误处理和维护。这些 API 就像一扇扇独立的门，每扇门都有自己的钥匙和规则。

<img src="https://technotes.oss-cn-shenzhen.aliyuncs.com/2026/202611031622356.png" alt="img" style="zoom: 33%;" />

让我们举例子来说。在引入 MCP 之前，如果我要让一个 Agent 同时具备“网络搜索”“数据库查询”“文本翻译”三种能力，通常要写三套适配器：

- 搜索工具：手动拼 HTTP 请求，处理 OAuth 鉴权，解析 HTML 或 JSON，捕获请求超时。
- 数据库查询：配置 JDBC/ODBC 连接，管理连接池，拼装 SQL，逐行读取 ResultSet。
- 翻译服务：对接 Google Translate 或腾讯翻译 API，关注签名算法、流量限速、错误码处理。

每接入一个新工具，都要重复以上流程，代码冗余且难以维护，扩展成本极高。

MCP 则把这些繁琐细节都“藏”到服务器端：

1、服务端只需注册好 Search、QueryDB、Translate 三个工具能力；

2、然后 Agent 发起同一套 JSON-RPC 调用：

```json
{
  "method": "callTool",
  "params": {
    "tool": "Translate",
    "input": "Hello, world!",
    "target_lang": "zh"
  }
}
```

3、MCP 服务器负责底层的 HTTP 请求、鉴权、连接管理和结果解析，最后把翻译结果一并返回给模型。

它是一个客户端 - 服务器的架构，其核心理念是“模型主控、客户端驱动服务器调用”——模型负责推理和决策，客户端则动态提供上下文、工具和资源，而这些工具和资源调用则由外部服务器来提供。

<img src="https://technotes.oss-cn-shenzhen.aliyuncs.com/2026/202611031622726.png" alt="img" style="zoom: 33%;" />

你可以将其想象成一个专门为 AI 应用提供的 USB-C 端口，即插即用。所有繁琐的事情，都推给 MCP 服务器根据协议来提供。

**A2A：Agent 间的“通用语言”**

Agent-to-Agent，翻译过来就是“智能代理之间的协议”。本质上讲，它其实就是让不同的智能代理（Agent）能够无障碍地沟通和协作的标准语言。可以把它理解成大模型 Agent 们用来“聊天”的“通用语言”。

Agent 与 Agent 之间的交互，和人类之间的沟通有点类似。但问题在于，不同的开发者、公司和团队可能会创造出各种各样的 Agent，如果每个 Agent 都有自己的一套沟通方法，那必然是鸡同鸭讲，造成混乱不堪的局面。

于是，A2A 协议应运而生了：它定义了一套清晰、标准的沟通方式，让所有智能代理可以顺畅地交流彼此的需求、能力、决策和状态。

> Agent 们通过 A2A 沟通，就像大家都学会了同一种语言，不管来自哪个“国家”，都能顺畅无阻地交流、互相配合完成任务。

我们还是用一个简单的生活场景来说明 A2A 的运作机制吧。这里假设我们有三个 Agent，分别是旅行规划 Agent（Travel Planner），天气查询 Agent（Weather Checker），酒店预订 Agent（Hotel Booker）。

<img src="https://technotes.oss-cn-shenzhen.aliyuncs.com/2026/202611031622765.jpeg" alt="img" style="zoom: 13%;" />

用户向旅行规划 Agent 发送“规划北京到上海 3 天行程”的请求，旅行 Agent 通过 A2A 协议依次发出两次标准化能力调用：

1、向天气查询 Agent 发送“请告诉我 5 月 20–22 日上海的天气预报”

2、向酒店预订 Agent 发送“帮我查 5 月 20–22 日上海南京路附近的四星酒店，预算每晚 800 元内”

各 Agent 按统一消息格式（能力发现→调用→异步返回）快速响应并返回天气和酒店信息，旅行 Agent 将结果整合并生成最终行程。

**MCP 与 A2A：相似点与不同点**

相同点：

<img src="https://technotes.oss-cn-shenzhen.aliyuncs.com/2026/202611031623795.jpeg" alt="img" style="zoom: 33%;" />

不同点：

<img src="https://technotes.oss-cn-shenzhen.aliyuncs.com/2026/202611031623815.jpeg" alt="img" style="zoom: 50%;" />

简而言之。二者尽管相似，但是彼此并非竞争，而是互补的关系，且刚好形成了一个完整的 AI 时代的通信协议方案。

<img src="https://technotes.oss-cn-shenzhen.aliyuncs.com/2026/202611031623696.jpeg" alt="img" style="zoom: 33%;" />

**课程设计架构**

本课程以 “理论奠基 → 协议拆解 → 实战应用 → 综合实践” 为核心架构，分为四个模块。

课程代码仓库：

- https://github.com/huangjia2019/mcp-in-action
- https://github.com/huangjia2019/a2a-in-action

这门课程涉及到的编程语言和技术栈：

<img src="https://technotes.oss-cn-shenzhen.aliyuncs.com/2026/202611031623631.jpeg" alt="img" style="zoom: 33%;" />

# 协议综述篇 (2讲)

# 01｜开箱即用：MCP是LLM开发范式的增强

这节课，我们将用一个通过 MCP 协议调用外部工具的实战，来理解 MCP 协议的强大之处。

我们不妨先来回顾一下这两三年来，也就是 MCP 出现之前，我们是如何使用大模型的。

**大模型应用开发的两个范式**

1、从提示工程到 RAG

RAG 这种 LLM 应用开发范式背后的基本思想，就是通过将 LLM 与外部数据源相结合来提高其准确性和相关性。

1. 检索：首先通过向量数据库或其他检索系统，找出与用户查询相关的信息；
2. 增强：将检索到的信息作为上下文提供给大模型；
3. 生成：大模型基于这些额外信息生成回答。

<img src="https://technotes.oss-cn-shenzhen.aliyuncs.com/2026/202611031624007.jpeg" alt="img" style="zoom: 25%;" />

举例来说，我们需要编写 SQL 查询来检索过去 10 天内最畅销的产品。由于 LLM 不知道表模式或列名，因此直接询问 LLM 可能会导致无法使用的 SQL 查询。为了改进这一点，可以通过 RAG 来获取模式和列，以便 LLM 可以更准确地生成查询。

2、从 RAG 到 Agent 和工具调用

RAG 解决的是让 LLM 使用内部知识，同时减少幻觉的问题，但是它并没有增强大模型的行动能力。

于是 Agent 模式应运而生。Agent 本质上是赋予了大模型使用工具并采取行动的开发范式。它的工作流程包括：

1. 规划：大模型理解用户需求，规划解决方案。
2. 工具选择：决定使用哪些工具来完成任务。
3. 工具调用：调用选定的工具并处理返回结果。
4. 反思与调整：评估进展，必要时调整计划。
5. 输出结果：向用户呈现最终结果。

<img src="https://technotes.oss-cn-shenzhen.aliyuncs.com/2026/202611031624363.jpeg" alt="img" style="zoom: 25%;" />

以上所说的 RAG 和 Agent，就是大模型应用开发的目前最常用，也最通用的两个范式。

<img src="https://technotes.oss-cn-shenzhen.aliyuncs.com/2026/202611031624228.png" alt="img" style="zoom: 50%;" />

**MCP 增强了 RAG 和 Agent**

对于 RAG 来说，MCP 通过定义统一的 SessionMessage 协议和工具发现机制，使 RAG 能够无缝接入多源数据检索，只需一次集成即可动态检索并注入上下文，大幅提高了检索增强生成的准确性和可维护性。

同时，MCP 为 Agent 提供了标准化的工具调用接口和结果回传格式，让大模型可以自主选择、分步调度各类工具执行复杂任务，无需手动注册或编码集成。这将显著提升 Agent 应用的开发效率和扩展能力。

# 02｜来而有往：A2A 协议是 Agent 之间的桥梁

在大规模部署自主 AI Agent 的时代，不同供应商和框架下的 Agent 往往各自为政，难以互通协作。在多 Agent 协作的场景下，我们需要一种全新的协议来实现 Agent 之间的无缝对话。这就是 Google 在 2025年4月 发布的 Agent-to-Agent 协议（简称 A2A）。

**A2A 和 MCP 是互补而非互斥关系** 

A2A 与 MCP 各有专长，再加上 LLM，它们共同构成了一个完整的智能代理生态系统。正如下图所示，两者的关系可以这样理解：

- LLM：是 Agent 毫无疑问的“大脑”，负责处理信息，推理，做决策。
- MCP：负责模型与工具/资源的连接，是 Agent 的“手”，让 Agent 能够获取信息和执行操作。
- A2A：负责 Agent 之间的通信，是 Agent 的“嘴”，让 Agent 能够相互交流、协作完成任务。

<img src="https://technotes.oss-cn-shenzhen.aliyuncs.com/2026/202611031625504.png" style="zoom: 67%;" />

“Local Agents”（本地智能体）是在主智能体生态系统内工作的较小的子智能体。

**A2A 的5大核心设计原则**

A2A 协议设计有5个核心设计原则。

<img src="https://technotes.oss-cn-shenzhen.aliyuncs.com/2026/192367eb31ce092fc53e8d1552476d1e.jpg" alt="图片" style="zoom: 33%;" />

第一是拥抱 Agent 能力：Agent 无需共享内部思考、计划或工具，因此 Agent 相互之间成为黑盒，无需向对方暴露任何不想暴露的隐私。

第二是基于现有标准：在 HTTP、Server-Sent Events、JSON-RPC 等成熟技术之上构建，确保与现有 IT 架构无缝集成。

第三是企业级安全：A2A 内置与 OpenAPI 同级别的认证与授权机制，满足企业级安全与合规需求。

第四是长任务支持：除了即时调用，还可管理需人机环节介入、耗时数小时甚至数天的深度研究任务，并实时反馈状态与结果。

第五是多模态无差别：不仅限于文本，还原生支持音频、视频、富表单、嵌入式 iframe 等多种交互形式。

**A2A 协议的角色**

我们接下来来看一下协议中定义的三个关键角色，看看它们如何各司其职、协同配合，共同支撑多 Agent 生态的运行。

如下图所示，A2A 协议定义了三个角色。

1. 用户（User）：最终用户（人类或服务），使用 Agent 系统完成任务。

2. 客户端（Client）：代表用户向远程 Agent 请求行动的实体。

3. 远程Agent（Remote Agent）：作为 A2A 服务器的“黑盒” Agent。

![图片](https://technotes.oss-cn-shenzhen.aliyuncs.com/2026/79a01b084bfda6bdab450f87bd922ac0.png)

**A2A 协议的核心对象**

A2A 协议设计了一套完整的对象体系，包括 Agent Card、Task、Artifact 和 Message。它们用于实现不同 Agent 之间的高效协作，这些核心对象相互配合，共同构成了 A2A 的通信框架。

1、Agent Card（Agent 名片）

每个支持 A2A 的远程 Agent 需要发布一个 JSON 格式的 “Agent Card”，描述该 Agent 的能力和认证机制。Client 可以通过这些信息选择最适合的 Agent 来完成任务。

我们来看看一个典型的 Agent Card 长什么样：

```json
{
  "name": "Google Maps Agent",
  "description": "Plan routes, remember places, and generate directions",
  "url": "https://maps-agent.google.com",
  "provider": {
    "organization": "Google",
    "url": "https://google.com"
  },
  "version": "1.0.0",
  "authentication": {
    "schemes": "OAuth2"
  },
  "defaultInputModes": ["text/plain"],
  "defaultOutputModes": ["text/plain", "application/html"],
  "capabilities": {
    "streaming": true,
    "pushNotifications": false
  },
  "skills": [
    {
      "id": "route-planner",
      "name": "Route planning",
      "description": "Helps plan routing between two locations",
      "tags": ["maps", "routing", "navigation"],
      "examples": [
        "plan my route from Sunnyvale to Mountain View",
        "what's the commute time from Sunnyvale to San Francisco at 9AM"
      ],
      "outputModes": ["application/html", "video/mp4"]
    }
  ]
}

```

2、Task（任务）

Task 是 Client 和 Remote Agent 之间协作的核心概念。一个 Task 代表一个需要完成的任务，包含状态、历史记录和结果。

Task 的具体状态列表如下：

- submitted（已提交）

- working（处理中）

- input-required（需要额外输入）

- completed（已完成）

- canceled（已取消）

- failed（失败）

- unknown（未知）

3、Artifact（成果）

Artifact 是 Remote Agent 生成的任务结果。Artifact 可以有多个部分（parts），可以是文本、图像等。

4、Message（消息）

Message 用于 Client 和 Remote Agent 之间的通信，可以包含指令、状态更新等内容。一个 Message 可以包含多个 parts，用于传递不同类型的内容。

**A2A 协议工作流程**

A2A协议的典型工作流程如下：

1. 能力发现：每个 Agent 通过一个 JSON 格式的 “Agent Card” 公布自己能执行的能力（如检索文档、调度会议等）。
2. 任务管理：Agent 间围绕一个 “task” 对象展开协作。该对象有生命周期、状态更新和最终产物（artifact），支持即时完成与长跑任务两种模式。
3. 消息协作：双方可互发消息，携带上下文、用户指令或中间产物；消息中包含若干 “parts”，每个 part 都指明内容类型，便于双方就 UI 呈现形式（如图片、表单、视频）进行协商。
4. 状态同步：通过 SSE 等机制，Client Agent 与 Remote Agent 保持实时状态同步，确保用户看到最新的进度和结果。

以“招聘候选人搜寻”这个应用场景为例：

- 用户在统一界面下向自己的 Agent 发起“寻找 XX 岗位候选人”请求。

- Client Agent 根据岗位需求调用简历检索 Agent、技能筛选 Agent 等多个 Remote Agent。

- 各 Agent 协同返回候选人名单（artifact），并由 Client Agent 汇总、展示。

- 后续可继续调用“面试安排 Agent”“背景调查 Agent”，形成端到端招聘流程自动化。

<img src="https://technotes.oss-cn-shenzhen.aliyuncs.com/2026/aaecc9ee987f8b1840d5948d733f6434.jpg" alt="图片" style="zoom: 50%;" />

**A2A 的生态与未来**

目前，Google Cloud 已联手 50 多家技术与服务伙伴（包括 Atlassian、Salesforce、MongoDB、Accenture、Deloitte 等），共建 A2A 生态。未来预计将在开源社区中逐步完善规范，并推出生产级实现，推动异构 Agent 在企业级场景中的深度互操作，助力跨系统、跨组织的智能协作大规模落地。

![图片](https://technotes.oss-cn-shenzhen.aliyuncs.com/2026/ecbcca6a677d0c99c07d8098a2352f50.png)

# 快速实战篇 (3讲)

# 03｜协议实战（上）：高德地图 + MiniMax语音开发私域旅游小助手

**私域旅游小助手开发流程**

1. 注册并配置高德地图 MCP 服务：获取城市与景点的推荐接口，实现地点信息检索。

2. 注册并配置 Minimax 语音生成 MCP 服务：将文字转为语音，生成导览音频。

3. 在 Cursor 中完成 MCP 服务的接入与调用配置：包括填写密钥、Model 兼容性设置、Agent 自动运行配置等。

4. 编写 Prompt 驱动 Agent：自动获取西安各类景点介绍，并按类别分条整理。

5. 调用 Minimax 生成语音导览：将生成的景点介绍文本自动转为语音文件。

6. 生成并部署 HTML 页面：利用 Agent 将整理好的文本输出为一个静态网页，并部署到线上。

具体步骤如下。

第一步：使用高德开放平台的地图 MCP 服务

1. 我们需要在 [这里](https://lbs.amap.com/) 登录高德开放平台，创建一个应用，并获取相应的 key。
2. 我们需要在 [这里](https://console.amap.com/dev/id/select) 注册自己为高德开放平台开发者。
3. 获取高德服务密钥。
4. 在 Cursor 中配置高德 MCP。

第二步：使用 MiniMax 大模型的语音服务

1. 注册 Minimax 开放平台。[https://minimaxi.com](https://minimaxi.com) 是 MiniMax 境内的官网
2. 登录 MiniMax 平台后进入 [账户管理](https://platform.minimaxi.com/user-center/basic-information/interface-key)，创建接口密钥。
3. 在 [ModelScope](https://modelscope.cn/mcp/servers/@MiniMax-AI/MiniMax-MCP) 平台部署 Minimax sse。Minimax 官方在 [ModelScope 平台](https://modelscope.cn/mcp/servers/@MiniMax-AI/MiniMax-MCP) 提供了在线部署服务。
4. 在 Cursor 中配置 Minimax MCP

第三步：在 Cursor 中使用 MCP 服务开发自己的应用

1. 选择对 MCP 兼容性好的模型。这里推荐 Agent 执行能力、对 MCP 反馈的整合能力都很强的模型：gemini-2.5-pro-exp-03-25。
2. 允许自动流畅执行 MCP 工具调用

第四步：获取城市景点的介绍

![图片](https://technotes.oss-cn-shenzhen.aliyuncs.com/2026/202610122000916.png)

按照类别整理景点介绍

<img src="https://technotes.oss-cn-shenzhen.aliyuncs.com/2026/202610122001509.png" alt="图片" style="zoom:67%;" />

第五步：调用 Minimax 生成语音导览

<img src="https://technotes.oss-cn-shenzhen.aliyuncs.com/2026/202610122002877.png" alt="图片" style="zoom: 50%;" />

Agent 会识别、嵌入成功调用 MCP 并正确返回的 url，自动修改 markdown 文件。

![图片](https://technotes.oss-cn-shenzhen.aliyuncs.com/2026/202610122002177.png)

第六步：网页制作和部署

新建一个文件，叫 “prompt.md”，然后保存下面的内容。

```markdown
Markdown
   #   页面提示词
   ## 网页风格指南
   你是一位国际顶尖的数字景区导览设计师和前端开发专家，擅长将传统景区介绍与现代网页设计完美融合，创造出令人身临其境的视觉体验。请设计高品质景区介绍手机h5网页，将景区信息以生动优雅的方式呈现，让用户在浏览前就能感受到景区魅力。
   **可选设计风格：
   **1. **文化复古风格**
       适合历史文化类景区，使用仿古纸张纹理背景，搭配书法或篆刻风格的标题。色调以米黄、棕色等复古色系为主，点缀传统中国色。排版可参考古籍设计，正文使用简体宋体增强文化氛围。可加入水墨画元素作为分隔符或装饰。文案语调应庄重有文化底蕴，介绍中可穿插诗词或历史典故。
   2. **现代简约风格**
       采用极简设计理念，主色调限制在2-3种，确保视觉统一性。排版注重网格系统，所有元素严格对齐。字体选用无衬线体，增强现代感。景点信息使用卡片式设计，便于用户快速浏览。图标采用线性设计，保持风格一致性。动效应简洁克制，仅用于增强用户体验的关键环节。整体设计追求"少即是多"的理念，让内容成为主角。
   **必要页面组件：**
   1. **景区名称列表**：
     1. 景区名称
     2. 音频开始按钮：点击音频可以直接播放，播放时可以暂停，暂停的音频还可以继续播放
   2. **景区介绍**：
     1. 默认收缩，点击景区名称可弹出详细介绍
   ## 技术规范
   * 资源引用：
     * Tailwind CSS:   `https://lf3-cdn-tos.bytecdntp.com/cdn/expire-1-M/tailwindcss/2.2.19/tailwind.min.css`
     * Font Awesome:   `https://lf6-cdn-tos.bytecdntp.com/cdn/expire-100-M/font-awesome/6.0.0/css/all.min.css`
     * 中文字体:   `https://fonts.googleapis.com/css2?family=Noto+Serif+SC:wght@400;500;600;700&family=Noto+Sans+SC:wght@300;400;500;700&display=swap`
     * Alpine.js:   `https://unpkg.com/alpinejs@3.10.5/dist/cdn.min.js`
   * 音频处理：
     * 使用HTML5   audio元素实现音频播放
     * 实现自定义播放控制按钮
     * 支持语音解说的暂停/继续功能，切换新音频直接打断正在播放的音频
   ## 输出要求
   * 提供一个完整的HTML文件，包含所有景区介绍内容
   * 代码应当简洁高效，注释充分，易于维护
   * 确保在不同尺寸的移动设备上都能良好展示
   * 所有文字内容使用中文输出
   * 确保文字的可读性，背景与文字有足够对比度
```

最后一步，准备好提示词和刚刚的景点介绍内容文件，交给Agent生成HTML页面。

<img src="https://technotes.oss-cn-shenzhen.aliyuncs.com/2026/202610122004917.png" alt="图片" style="zoom:67%;" />

**网页效果的呈现**

下面，我们把这个页面上传到 youware.com，进行部署和展示。

你可以通过 [这个链接](https://www.youware.com/project/a87n5fcmtr) 来感受一下这个花费2个小时私人定制的旅游助理的效果。

# 04｜协议实战（中）：从0到1，基于MCP快速搭建RAG“医疗健康指北”

> Demo 代码：https://github.com/huangjia2019/mcp-in-action

我将带你开发一套基于 MCP + FAISS 的 RAG 框架，这个 MCP 服务将具备端到端的索引、检索和工具提供能力，是一个非常清晰的原型 RAG 系统。

<img src="https://technotes.oss-cn-shenzhen.aliyuncs.com/2026/202610131556287.png" alt="图片" style="zoom:67%;" />

**整体思路**

在我们这个 MCP 服务提供的 RAG 示例中，嵌入（Embedding）服务和检索（Retrieval）都以工具的形式通过 MCP 协议提供给 Client。

整体设计思路如下图所示。

<img src="https://technotes.oss-cn-shenzhen.aliyuncs.com/2026/202610131600089.png" alt="图片" style="zoom:67%;" />

其中，服务端（rag-server），将用 MCP 定义两个工具——index\_docs 和 retrieve\_docs，用于实现向量检索。

- index\_docs 把新文档的向量添加到索引，并把文本保存在 \_docs 列表里；
- retrieve\_docs 用查询向量在索引里做最近邻搜索，返回对应的文本片段。

客户端（rag-client） 将通过 StdioServerParameters 启动服务器进程（.venv/bin/python server.py），并用 MCP 的 stdio 通道建立双向通信。 

**实战演示**

第一步：在 GitHub 上面 Clone 下来我的代码： [mcp-in-action](https://github.com/huangjia2019/mcp-in-action)。

![图片](https://technotes.oss-cn-shenzhen.aliyuncs.com/2026/7bd45425f1d4375027c4a9de36e193dc.png)

第二步：启动 MCP 服务

```bash
cd 02-mcp-rag/server

# 设置环境变量
vim .env

# 启动 MCP 服务
uv run rag-server.py
```

![图片](https://technotes.oss-cn-shenzhen.aliyuncs.com/2026/f36650057644456eb565a87ffd173d59.png)

第三步：启动 MCP 客户端

现在我们再开一个新终端，通过“cd 02-mcp-rag/client”命令进入 client 目录。运行 `uv run rag-client.py ../server/rag-server.py`，就可以调用 MCP 服务，运行这个极简版的医疗 RAG 系统了！

![图片](https://technotes.oss-cn-shenzhen.aliyuncs.com/2026/2f0331e2e085c8c681a1f70b85564f16.png)

第四步：询问高血压相关问题

Client 把我们的内部资料文档传给 MCP 服务器，并调用服务器端的 MCP 工具来进行嵌入、检索，并把检索结果返回给 Client 生成最后的回答。

![图片](https://technotes.oss-cn-shenzhen.aliyuncs.com/2026/5d2cda2cd51973d7be4809c52089dec9.png)





# 05｜协议实战（下）：通过 A2A，你的智能体不仅能对话还可以协作！

> A2A Demo代码：https://github.com/huangjia2019/a2a-in-action

上节课我们完成了快速搭建MCP RAG服务，这节课我们继续进行协议实战，感受一下A2A的协议用法。

下面我将给你展示一个通过 A2A 协议搭建的智能体平台。

1. 用户发送指令到本地 Agent。用户在浏览器端发出指令后，前端会将该请求传给 Host Agent，由它负责解析用户意图、拆解具体子任务，并且并行触发多个 Remote Agent；
2. 每个 Remote Agent 通过 A2A Client 将子任务封装为标准的 JSON-RPC 请求，发送给远端对应的 A2A Server;
3. A2A Server 调用各自擅长的智能体模块（如 LangGraph Agent 负责外汇兑换、Google ADK Agent 负责报销收据、Crew AI Agent 负责根据文字内容来生成图片等）执行并返回结果；
4. 最后，Host Agent 汇总并格式化各路反馈，一并呈现给用户，实现多智能体的分工协作与能力互补。

![image-20261201222021497](https://technotes.oss-cn-shenzhen.aliyuncs.com/2026/image-20261201222021497.png)

**A2A Demo 的设计实现**

从整体架构上看，一个 A2A 系统由以下主要组件构成：

- Server: 提供 HTTP 接口让其他代理/客户端访问。
- Skill: 代理可执行的具体能力。
- Task Manager: 处理任务流和状态管理。
- Agent Card: 代理的身份标识和能力声明。

而在这些关键组件实现的基础之上，还需要为 Demo 应用创建 UI，并注册服务，还要通过一系列的通信机制让外部 Agent 和 Host Agent（本地Agent）能够相互对话，进行能力的发现。

1、Server

文件 demo/ui/main.py 中通过 FastAPI 启动后端服务，并用 Mesop 框架组织前端页面。

![图片](https://technotes.oss-cn-shenzhen.aliyuncs.com/2026/82893992d51b47c14e872ce6162b49e6.png)

2、Host Agent

系统内部其实是有一个名叫 Host Agent 的简单智能体负责和我们对话。

![图片](https://technotes.oss-cn-shenzhen.aliyuncs.com/2026/b47a5a18907d694656689bb2e8c752d1.png)

3、A2A Server

进入agents/langgraph 目录，然后通过 `uv run .` 命令把这个 Agent 服务跑起来。—— 这是一个专门负责汇率计算的 Agent，能够实时的访问各种国家的货币汇率信息。

接下来，我们可以在应用中添加这个 Currency Agent 了！

![图片](https://technotes.oss-cn-shenzhen.aliyuncs.com/2026/391cae91b753cbe2c9c864d171606ae5.png)

HostAgent 通过 remote\_agent\_connection.py 维护与每个远程 Agent 的连接和能力卡片（AgentCard）—— 这也是 A2A 协议的核心交互机制。

AgentCard 负责定义代理的元数据（名称、描述、URL、版本等），声明支持的输入/输出模态（如文本、图像等）同时列出代理提供的技能清单（skill），其目的是让你的代理能够被发现，并让其他系统知道如何与它交互。这是实现“代理之间互相通信”（Agent-to-Agent）的基础。

```python
agent_card = AgentCard(
    name='Currency Agent',
    description='Helps with exchange rates for currencies',
    url=f'http://{host}:{port}/',
    version='1.0.0',
    defaultInputModes=CurrencyAgent.SUPPORTED_CONTENT_TYPES,
    defaultOutputModes=CurrencyAgent.SUPPORTED_CONTENT_TYPES,
    capabilities=capabilities,
    skills=[skill],
)
```

A2AServer 则是 A2A 的协议服务端实现，其中的 Task Manager 负责任务生命周期管理，状态追踪和更新（WORKING、COMPLETED、ERROR等），处理同步/异步请求（on\_send\_task 和 on\_send\_task\_subscribe），生成适当的响应格式以及错误处理和恢复。

```python
server = A2AServer(
      agent_card=agent_card,
      task_manager=AgentTaskManager(
          agent=CurrencyAgent(),
          notification_sender_auth=notification_sender_auth,
      ),
      host=host,
      port=port,
  )
```

这样，langgraph 目录下的 Agent 就成为了一个标准的 A2A 协议远程 Agent，具备独立服务能力和能力自描述。

4、A2A Client

文件 demo/ui/service/client/client.py 中的 ConversationClient 类封装了与远程 Agent 的 HTTP 通信，所有请求都以 JSON-RPC 格式发送。

重新开始对话，你就能发现，这时候 Host Agent 遇到货币兑换这样的难题就不会再捉襟见肘了。

![图片](https://technotes.oss-cn-shenzhen.aliyuncs.com/2026/3506bd3c3ee61b218f105f67c4567eaa.png)

**总结一下**

在具体实现上：

- 每个 Agent 启动时会生成自己的 AgentCard，内含名称、描述、服务 URL 以及所支持的能力和技能等关键信息；
- 启动后，Agent 通过 A2A Server 将自己的 AgentCard 向注册中心登记；
- Host 端则通过注册/发现机制（如调用 demo/ui/utils/agent\_card.py 中的 get\_agent\_card 接口）远程拉取所有 AgentCard，实现能力路由与展示，从而完成代理之间的能力发现与互操作。

<img src="https://technotes.oss-cn-shenzhen.aliyuncs.com/2026/202610141505259.jpg" style="zoom: 25%;" />

# MCP详解篇 (6讲)

# 06｜底层架构（上）：MCP 协议层（Protocol layer）详解

> mcp Java 版 SDK 版本号：v2.2.0

在传统的大模型应用中，模型本身只能被动地接收输入、产生输出，要让它调用外部工具或访问自定义的上下文，就需要在代码里逐条写好 API 调用、认证、错误处理的逻辑，既繁琐又难以维护。

MCP（Model Context Protocol）的初衷，就是将这些“上下文管理”和“工具调用”能力抽象成一个标准化的通信协议，让大模型应用只需关注“我想用什么资源”，由专门的 MCP 服务端来真正执行调用、管理状态、返回结果。

**MCP 架构中的 Host、Client 和 Server**

在 MCP 架构中， “Host” 指的是最终承载大模型和用户界面的应用，比如桌面端的 Claude 客户端、IDE 插件或自研的聊天机器人后台。

接入层面的 “Client” 正是这个 MCP 客户端，它把上层业务或大模型交互中产生的“请求”（例如“列出可用工具”“执行代码分析”）打包成符合 JSON-RPC 2.0 的消息，再通过底层传输通道发给 Server。

而 MCP “Server” 则是真正提供上下文内容和工具执行能力的进程或服务。它在启动时会注册一系列接口（Resource 列表、工具调用、文件系统访问、外部 API 调用等），并监听来自 Client 的 JSON-RPC 消息。

整个交互流程可以分为三个阶段。

1. 握手初始化：Host 的 MCP Client 向 Server 发起 initialize 请求，双方交换协议版本与能力列表，并用 initialized 通知确认；
2. 正常通信：Client/Server 可双向发起 Request–Response（同步调用）或单向 Notification（异步事件），大模型应用只需按需调用 Client 的接口；
3. 优雅收尾：通信完成后，任意一端可调用 close() 或因底层通道断开而触发连接关闭。

Client 和 Server 之间可以传递下列类型的 MCP 消息类型：

1. Request：期待收到响应。
2. Result：请求成功的响应。
3. Error：请求失败时返回。
4. Notification：单向消息，无需响应。

下面就请你跟随我的思路，一起来探讨协议层的核心实现——`McpSession`、`McpClientSession` 和 `McpServerSession`，看看它们如何携手将 JSON-RPC 2.0 打造成 MCP 的"通信引擎"。

**通过 McpSession 类实现底层协议层 (Protocol layer)**

协议层负责消息的封装、请求/响应关联，以及高级通信模式的实现。承担这一职责的是 `io.modelcontextprotocol.spec.McpSession` 接口及其两个实现类。源码路径：

- `mcp-core/src/main/java/io/modelcontextprotocol/spec/McpSession.java`
- `mcp-core/src/main/java/io/modelcontextprotocol/spec/McpClientSession.java`
- `mcp-core/src/main/java/io/modelcontextprotocol/spec/McpServerSession.java`

McpSession 类的代码如下。

```java
package io.modelcontextprotocol.spec;

import io.modelcontextprotocol.json.TypeRef;
import reactor.core.publisher.Mono;

public interface McpSession {

    /** 发请求并期待 T 类型响应；用 TypeRef 保留泛型信息。 */
    <T> Mono<T> sendRequest(String method, Object requestParams, TypeRef<T> typeRef);

    /** 发送无参通知，fire-and-forget。 */
    default Mono<Void> sendNotification(String method) {
        return sendNotification(method, null);
    }

    /** 发送带参通知。 */
    Mono<Void> sendNotification(String method, Object params);

    /** 优雅关闭：让挂起的 Mono 以错误结束，再释放传输层。 */
    Mono<Void> closeGracefully();

    /** 立即关闭。 */
    void close();
}
```

**McpClientSession 的上层实现**

- 核心属性

```java
public class McpClientSession implements McpSession {

    private final Duration requestTimeout;                 // 会话级超时
    private final McpClientTransport transport;            // 对应 _read_stream / _write_stream

    // 对应 _response_streams：id -> 等待响应的 MonoSink
    private final ConcurrentHashMap<Object, MonoSink<McpSchema.JSONRPCResponse>>
            pendingResponses = new ConcurrentHashMap<>();

    // 对应 _received_request 钩子：按 method 名注册的处理函数
    private final ConcurrentHashMap<String, RequestHandler> requestHandlers = new ConcurrentHashMap<>();
    private final ConcurrentHashMap<String, NotificationHandler> notificationHandlers = new ConcurrentHashMap<>();

    private final String sessionPrefix = UUID.randomUUID().toString().substring(0, 8);
    private final AtomicLong requestCounter = new AtomicLong(0);   // 对应 _request_id

    @FunctionalInterface
    public interface RequestHandler { Mono<Object> handle(Object params); }
    @FunctionalInterface
    public interface NotificationHandler { Mono<Void> handle(Object params); }
}
```

- 发送请求：sendRequest()

这是官方 `McpClientSession.sendRequest` 的简化版：

```java
@Override
public <T> Mono<T> sendRequest(String method, Object requestParams, TypeRef<T> typeRef) {
    // 1. 生成唯一请求 ID
    String requestId = generateRequestId();

    // 2~4. 注册等待中的 sink，构造 JSONRPCRequest 并交给传输层发出
    return Mono.deferContextual(ctx -> Mono.create(sink -> {
        pendingResponses.put(requestId, sink);                          // 2
        var jsonrpcRequest = new McpSchema.JSONRPCRequest(method, requestId, requestParams); // 3
        transport.sendMessage(jsonrpcRequest).contextWrite(ctx)         // 4
                .subscribe(v -> {}, error -> {
                    pendingResponses.remove(requestId);
                    sink.error(error);
                });
    }))
    // 5. 超时（异常由 Reactor 抛 TimeoutException）
    .timeout(requestTimeout)
    // 6. 错误/结果分流 + 用 TypeRef 反序列化
    .handle((jsonRpcResponse, delivered) -> {
        if (jsonRpcResponse.error() != null) {
            delivered.error(new McpError(jsonRpcResponse.error()));     // Error → McpError
        } else if (typeRef.getType().equals(Void.class)) {
            delivered.complete();
        } else {
            delivered.next(transport.unmarshalFrom(jsonRpcResponse.result(), typeRef));
        }
    });
    // 7. 清理：pendingResponses 在 handle(...) 收到响应时已 remove；
    //    发送失败时在上面的 subscribe error 回调里 remove。
}
```

- 发送响应

响应的构造和发送内联在 `handleIncomingRequest` 的反应式链里：

```java
private Mono<McpSchema.JSONRPCResponse> handleIncomingRequest(
        McpSchema.JSONRPCRequest request, McpTransportContext transportContext) {
    return Mono.defer(() -> {
        Mono<Object> resultMono;
        if (McpSchema.METHOD_INITIALIZE.equals(request.method())) {
            // 握手请求：走 initRequestHandler
            var initRequest = transport.unmarshalFrom(request.params(), new TypeRef<>() { });
            state.lazySet(STATE_INITIALIZING);
            init(initRequest.capabilities(), initRequest.clientInfo());
            resultMono = initRequestHandler.handle(initRequest);
        } else {
            // 普通请求：按 method 名查 handler
            var handler = requestHandlers.get(request.method());
            if (handler == null) {
                return Mono.just(McpSchema.JSONRPCResponse.error(request.id(),
                        new McpSchema.JSONRPCResponse.JSONRPCError(
                                McpSchema.ErrorCodes.METHOD_NOT_FOUND, "Method not found: " + request.method(), null)));
            }
            resultMono = exchangeSink.asMono()
                    .flatMap(exchange -> handler.handle(copyExchange(exchange, transportContext), request.params()));
        }
        return resultMono
                .map(result -> McpSchema.JSONRPCResponse.result(request.id(), result))   // 成功 → Result
                .onErrorResume(error -> Mono.just(McpSchema.JSONRPCResponse.error(
                        request.id(), toJsonRpcError(request, error))));                 // 失败 → Error
    });
}
```

随后由调用方 `handle(message)` 用 `.flatMap(transport::sendMessage)` 写回传输层。

- 发送通知：sendNotification()

```java
@Override
public Mono<Void> sendNotification(String method, Object params) {
    var jsonrpcNotification = new McpSchema.JSONRPCNotification(method, params);
    return transport.sendMessage(jsonrpcNotification);   // 无 id，不等待响应
}
```

`McpSchema.JSONRPCNotification(method, params)` 天然没有 id；进度通知关联到某次调用，靠的是通知参数里的 `progressToken`。

- 消息接收循环：`handle(JSONRPCMessage)` 

Java 版没有独立的 `receiveLoop()` 方法，而是在构造时把 `this::handle` 挂到传输层的入站流上：

```java
this.transport.connect(mono -> mono.doOnNext(this::handle))
        .transform(connectHook)
        .subscribe(ignored -> { }, error -> logger.warn("Client failed during connect", error));
```

`handle(...)` 内部按消息类型分流——这段就是 Python `_receive_loop()` 的等价物：

```java
private void handle(McpSchema.JSONRPCMessage message) {
    if (message instanceof McpSchema.JSONRPCResponse response) {
        // 按 id 找到等待者，唤醒它（对应 Python 的写入 _response_streams）
        var sink = pendingResponses.remove(response.id());
        if (sink != null) sink.success(response);
        else logger.warn("Unexpected response for unknown id {}", response.id());

    } else if (message instanceof McpSchema.JSONRPCRequest request) {
        // 收到请求 → 查 handler → 回响应
        handleIncomingRequest(request)
                .onErrorResume(error -> Mono.just(McpSchema.JSONRPCResponse.error(
                        request.id(), toJsonRpcError(request, error))))
                .flatMap(transport::sendMessage)
                .subscribe();

    } else if (message instanceof McpSchema.JSONRPCNotification notification) {
        // 收到通知 → 查 notificationHandlers，无需回包
        handleIncomingNotification(notification).onErrorComplete(...).subscribe();

    } else {
        logger.warn("Received unknown message type: {}", message);
    }
}
```

- 客户端 (ClientSession) 如何“完成”协议设计

`McpClientSession` 是框架内部件，用户不直接实例化。开发者面对的是 `McpClient.sync(transport)` / `McpClient.async(transport)` 构建出的 `McpSyncClient` / `McpAsyncClient`。

初始化流程：Builder 构建客户端 → `client.initialize()` 发 `initialize` 请求 → 收到 `InitializeResult` 后发 `InitializedNotification` → 进入可用状态。这一整套握手在 `McpSyncClient` 内部完成，不需要（也无法）在 `McpClientSession` 里手写。

**服务端 (McpServerSession) 如何“完成”协议设计**

`McpServerSession ` 比客户端多了日志级别过滤和一套三态状态机：

```java
// 官方源码声明的是 implements McpLoggableSession；
// 而 McpLoggableSession extends McpSession，所以它本身就是一个 McpSession。
public class McpServerSession implements McpLoggableSession {
    private static final int STATE_UNINITIALIZED = 0;
    private static final int STATE_INITIALIZING  = 1;
    private static final int STATE_INITIALIZED   = 2;
    private final AtomicInteger state = new AtomicInteger(STATE_UNINITIALIZED);

    private final AtomicReference<McpSchema.ClientCapabilities> clientCapabilities = new AtomicReference<>();
    private final AtomicReference<McpSchema.Implementation> clientInfo = new AtomicReference<>();
    private final Sinks.One<McpAsyncServerExchange> exchangeSink = Sinks.one();

    public void init(McpSchema.ClientCapabilities clientCapabilities,
                     McpSchema.Implementation clientInfo) {
        this.clientCapabilities.lazySet(clientCapabilities);
        this.clientInfo.lazySet(clientInfo);
    }
}
```

在 McpServerSession 中，握手流程是：

1. 收到 `McpSchema.METHOD_INITIALIZE`：状态置 `INITIALIZING`
2. 收到 `McpSchema.METHOD_NOTIFICATION_INITIALIZED`：状态置 `INITIALIZED`

# 07｜底层架构（下）：MCP协议传输层（Transport layer）详解

> 依据源码：`modelcontextprotocol/java-sdk v2.2.1-SNAPSHOT`

这一课，我们将目光从“消息如何被打包” 转向“消息如何被传输”。因为真正的通信管道，是由传输层（Transport layer）来承载这些帧化后的 SessionMessage，将它们在进程或网络之间来回搬运。

**MCP 的传输方式 (Transport layer)**

MCP 支持多种传输方式以适配不同场景：

- Stdio Transport：这是最轻量的 stdio 通道，借助标准输入/输出即可完成同机进程间的双向通信，适合本地进程间的通信。

- HTTP + SSE Transport：基于 HTTP 的单向推流与单向发送组合（SSE + POST），适合浏览器前端与微服务后端的分离部署。服务器端使用 Server-Sent Events 推送消息给客户端。客户端通过 HTTP POST 发送请求。

- Streamable HTTP Transport：HTTP  POST 请求能返回 JSON 或切换到 SSE 流，在同一路径上混合使用 HTTP POST（发送请求）和 SSE（接收流式响应），支持 mcp-session-id 会话管理、断点续传以及 JSON/SSE 混合响应。

- WebSocket Transport：基于 WebSocket 全双工通道，建立后客户端和服务端都可以随时推送 JSON-RPC 消息。适合低延迟、高频率的实时双向交互，以及真正的全双工 WebSocket 通道，为低延迟、高频双向交互提供最佳性能。

<img src="https://technotes.oss-cn-shenzhen.aliyuncs.com/2026/8c7768043ac387f2649b8a34da83a537.jpg" style="zoom: 50%;" />

接下来，我们将一一拆解这些传输实现，看看它们分别如何把 SessionMessage 从一端安全、高效地运抵另一端。

所有实现都落在这几个契约上：

```java
// 所有传输的根接口
public interface McpTransport {
    Mono<Void> closeGracefully();
    Mono<Void> sendMessage(McpSchema.JSONRPCMessage message);
    <T> T unmarshalFrom(Object data, TypeRef<T> typeRef);
    default void close() { ... }
}

// 客户端传输：额外负责"注册入站处理器并连接"
public interface McpClientTransport extends McpTransport {
    Mono<Void> connect(Function<Mono<JSONRPCMessage>, Mono<JSONRPCMessage>> handler);
    default void setExceptionHandler(Consumer<Throwable> handler) { }
}

// 服务端传输：只是一个标记接口，能力由 McpServerTransportProvider 提供
public interface McpServerTransport extends McpTransport { }
```

**标准输入／输出（stdio）**

在操作系统和 C 语言标准库的语境里，stdio（Standard I/O，标准输入／输出）指的是一组预定义的、用于进程与外界交换数据的“流”（stream）接口。每个运行中的进程在启动时都会自动打开三条标准流：

- stdin（标准输入）：文件描述符 0，默认从键盘或上游程序的输出中读取数据。
- stdout（标准输出）：文件描述符 1，默认将程序的正常输出写到终端或下游程序的输入中。
- stderr（标准错误）：文件描述符 2，默认将错误信息写到终端，通常不与 stdout 混用，以便错误可以单独重定向或捕获。

在 C 语言中，这些流由 `<stdio.h>` 头文件提供高层次封装，开发者可以用 `fgets/fputs`、`scanf/printf`、`fprintf(stderr, …)` 读写它们，而不必直接操作底层文件描述符。

从操作系统层面看，可以借助管道（pipe）将一个进程的 stdout 连接到另一个进程的 stdin，无需网络通信就能完成数据交换。例如在 Linux/Unix 下，`producer | consumer` 会把 producer 进程的 stdout 自动重定向到 consumer 的 stdin。

在 MCP 里，利用 stdio 进行本地进程间通信，就是把 Host 的 stdout 通过管道接入工具进程的 stdin，同时把工具进程的 stdout 接到 Host 的 stdin，再用 JSON-RPC 消息格式在这两条流上来回读写。

1、服务端的 stdio 实现

在服务端里，StdioServerTransportProvider 的构造函数绑定了 `InputStream` / `OutputStream`。`McpServer` 构建时会回调 `setSessionFactory(...)`，由 Provider 创建一条 `StdioMcpSessionTransport`，并调用 `initProcessing()` 启动读、写两个调度线程。

进入处理状态后，两个线程分工如下：一个不断从 stdin 读取整行文本、把每行当作 JSON 反序列化成 `McpSchema.JSONRPCMessage`，再送入 `inboundSink`；另一个从 `outboundSink` 取出待下发的消息，序列化成 JSON 并逐行写到 stdout。

```java
public class StdioServerTransportProvider implements McpServerTransportProvider {

    private final McpJsonMapper jsonMapper;
    private final InputStream inputStream;
    private final OutputStream outputStream;
    private McpServerSession session;

    // 默认绑定系统标准输入/输出
    public StdioServerTransportProvider(McpJsonMapper jsonMapper) {
        this(jsonMapper, System.in, System.out);
    }

    @Override
    public void setSessionFactory(McpServerSession.Factory sessionFactory) {
        var transport = new StdioMcpSessionTransport();   // 相当于创建一对 read/write 流
        this.session = sessionFactory.create(transport);
        transport.initProcessing();                        // 启动入站/出站线程
    }

    private class StdioMcpSessionTransport implements McpServerTransport {

        private final Sinks.Many<McpSchema.JSONRPCMessage> inboundSink =
                Sinks.many().unicast().onBackpressureBuffer();
        private final Sinks.Many<McpSchema.JSONRPCMessage> outboundSink =
                Sinks.many().unicast().onBackpressureBuffer();

        private void initProcessing() {
            handleIncomingMessages();     // inboundSink → session.handle(...)
            startInboundProcessing();     // stdin → 反序列化 → inboundSink
            startOutboundProcessing();    // outboundSink → 序列化 → stdout
        }

        private void handleIncomingMessages() {
            inboundSink.asFlux()
                    .flatMap(message -> session.handle(message))
                    .subscribe();
        }

        private void startInboundProcessing() {
            inboundScheduler.schedule(() -> {
                try (var reader = new BufferedReader(
                        new InputStreamReader(inputStream, StandardCharsets.UTF_8))) {
                    String line;
                    while (!isClosing.get() && (line = readLine(reader, inputMaxSize)) != null) {
                        // 一行一个 JSON-RPC 消息
                        var message = McpSchema.deserializeJsonRpcMessage(jsonMapper, line);
                        inboundSink.tryEmitNext(message);
                    }
                } catch (IOException e) {
                    logIfNotClosing("Error reading from stdin", e);
                }
            });
        }

        private void startOutboundProcessing() {
            outboundSink.asFlux()
                    .publishOn(outboundScheduler)
                    .subscribe(message -> {
                        String json = jsonMapper.writeValueAsString(message);
                        // 规范要求：消息以换行分隔，JSON 内部不得含裸换行
                        json = json.replace("\r\n", "\\n")
                                   .replace("\n", "\\n")
                                   .replace("\r", "\\n");
                        synchronized (outputStream) {
                            outputStream.write(json.getBytes(StandardCharsets.UTF_8));
                            outputStream.write('\n');
                            outputStream.flush();
                        }
                    });
        }
    }
}
```

2、客户端的 stdio 实现

在客户端，`StdioClientTransport` 在 `connect(handler)` 时用 `ProcessBuilder` 启动被管理的工具子进程，把命令、参数、环境变量拼好，`stderr` 单独开一条读取线程用于排错。

启动后同样建立两个 `Sinks`：入站从子进程 stdout 读行、反序列化；出站把消息序列化后写入子进程 stdin。`closeGracefully()` 会先完成 Sink、再 `process.destroy()` 并 `process.onExit()`，避免留下孤儿进程。。

```java
public class StdioClientTransport implements McpClientTransport {

    private final ServerParameters params;
    private final McpJsonMapper jsonMapper;
    private final Sinks.Many<McpSchema.JSONRPCMessage> inboundSink =
            Sinks.many().unicast().onBackpressureBuffer();
    private final Sinks.Many<McpSchema.JSONRPCMessage> outboundSink =
            Sinks.many().unicast().onBackpressureBuffer();
    private Process process;

    @Override
    public Mono<Void> connect(Function<Mono<JSONRPCMessage>, Mono<JSONRPCMessage>> handler) {
        return Mono.fromRunnable(() -> {
            handleIncomingMessages(handler);

            // 1. 组装命令并启动子进程
            List<String> command = new ArrayList<>();
            command.add(params.getCommand());
            command.addAll(params.getArgs());

            ProcessBuilder pb = new ProcessBuilder(command);
            pb.environment().putAll(params.getEnv());     // 对应 Python 的 env=...
            this.process = pb.start();

            // 2. 三条线程：stdout 入站、stdin 出站、stderr 日志
            startInboundProcessing();
            startOutboundProcessing();
            startErrorProcessing();
        }).subscribeOn(Schedulers.boundedElastic());
    }

    @Override
    public Mono<Void> sendMessage(McpSchema.JSONRPCMessage message) {
        outboundSink.emitNext(message,
                Sinks.EmitFailureHandler.busyLooping(Duration.ofMillis(100)));
        return Mono.empty();
    }

    private void startInboundProcessing() {
        inboundScheduler.schedule(() -> {
            try (var reader = new BufferedReader(
                    new InputStreamReader(process.getInputStream(), StandardCharsets.UTF_8))) {
                String line;
                while (!isClosing && (line = readLine(reader, inputMaxSize)) != null) {
                    var message = McpSchema.deserializeJsonRpcMessage(jsonMapper, line);
                    inboundSink.tryEmitNext(message);
                }
            }
        });
    }

    private void startOutboundProcessing() {
        outboundSink.asFlux()
                .publishOn(outboundScheduler)
                .subscribe(message -> {
                    String json = jsonMapper.writeValueAsString(message)
                            .replace("\n", "\\n").replace("\r", "\\n");
                    var os = process.getOutputStream();
                    synchronized (os) {
                        os.write(json.getBytes(StandardCharsets.UTF_8));
                        os.write('\n');
                        os.flush();
                    }
                });
    }

    private void startErrorProcessing() {
        errorScheduler.schedule(() -> {
            try (var reader = new BufferedReader(
                    new InputStreamReader(process.getErrorStream()))) {
                String line;
                while (!isClosing && (line = reader.readLine()) != null) {
                    stdErrHandler.accept(line);   // 默认打日志
                }
            }
        });
    }
}
```

实际使用时通过 Builder 配置命令：

```java
ServerParameters params = ServerParameters.builder("npx")
        .args("-y", "@modelcontextprotocol/server-everything")
        .build();

McpTransport transport = new StdioClientTransport(params, McpJsonDefaults.getMapper());
```

这种"读 stdout／写 stdin"的方式，对于同机启动、调试或在容器里一键运行本地插件尤其方便，不需要额外网络配置，也无需担心防火墙或证书问题。只要 Host 和 Server 都对接了这组流，所有 JSON-RPC 2.0 的请求、响应和通知就能在两端往返。

**SSE 传输**

Server-Sent Events（简称 SSE）是一种通过 HTTP 建立单向持久连接，让服务器可以不断地“推送”文本事件到浏览器或客户端的技术。

SSE 使用方式：

```java
public void buildMcpClients() {
    HttpClientSseClientTransport transport = HttpClientSseClientTransport.builder(clientSpec.url())
        .sseEndpoint(endpointPath)
        .customizeRequest(applyHeaders(clientSpec.headers()))
        .build();
    McpSchema.Implementation clientInfo = new McpSchema.Implementation("fc-ops-agent", "FC Ops Agent", "1.0.0");
    McpSchema.ClientCapabilities capabilities = McpSchema.ClientCapabilities.builder().build();
    
    McpSyncClient syncClient = McpClient.sync(transport)
        .requestTimeout(Duration.ofSeconds(readTimeout))  //请求数据超时
        .initializationTimeout(initTimeout)               //初始化超时
        .clientInfo(clientInfo)
        .capabilities(capabilities)
        .build();
    
    McpSchema.InitializeResult result = client.initialize();
    log.info("MCP client '{}' initialized: {}", name, result.serverInfo().name());
    McpSchema.ListToolsResult tools = client.listTools();
    log.info("MCP client '{}' discovered {} tools", name, tools.tools().size());
}

private Consumer<java.net.http.HttpRequest.Builder> applyHeaders(Map<String, String> headers) {
    return rb -> {
        if (headers != null) {
            headers.forEach(rb::header);
        }
    };
}
```

1、SSE 客户端的实现（sse\_client）

在 MCP 的 sse\_client 中，我们用 httpx.AsyncClient 搭配 httpx\_sse.aconnect\_sse 发起一个带有较长读超时（read=sse\_read\_timeout）的 GET 请求。一旦连接成功，就启动两个异步子任务：

- sse\_reader 它通过 event\_source.aiter\_sse() 逐个读取服务器发过来的 SSE 事件。之后每收到一条 “message” 事件，就把事件体反序列化成 JSONRPCMessage 模型，封装为 SessionMessage 放入 read\_stream，供上层 BaseSession 解析和分发。
- post\_writer 等待上层通过 write\_stream 写入要发送给服务端的 SessionMessage。每当拿到一条消息，就把它序列化为 JSON，通过 HTTP POST 发往 endpoint\_url。

如此，客户端就实现了“SSE 读”＋“POST 写”的双通道通信。

2、SSE 服务端的实现（SseServerTransport）

在 MCP 的服务端，我们用 Starlette 框架来暴露两个路由：一个用于 SSE 连接（GET），一个用于接收客户端 POST（写消息）。我们挨个看一下。

connect\_sse：

- 当客户端发起 GET /sse?session\_id=…，我们为它创建一对 AnyIO 内存流 read\_stream、write\_stream，并生成一个新的 session\_id。
- 首先发送一个 “endpoint“ 事件，告诉客户端接下来要往哪个 URL POST 消息。
- 客户端在拿到 “endpoint” 事件后的 POST 请求中，然后不断把 write\_stream\_reader 里的 SessionMessage 发到 /messages/?session\_id=…。

handle\_post\_message：

- 这里我们从查询参数里取出 session\_id，校验后将请求体解析为 JSONRPCMessage，再封装到 SessionMessage，通过对应的 read\_stream\_writer 送入 read\_stream。

SSE传输架构和异步通信流程如下图所示。

![](https://technotes.oss-cn-shenzhen.aliyuncs.com/2026/d6467ce82502a69619b16405d60e4c66.jpg)

> 这里还是没讲清楚，看的云里雾里的。

**StreamableHTTP**

StreamableHTTP 在一个模块里集成了客户端–服务器双向通信。

- 客户端每次要发送 JSON-RPC 请求或通知时，通过 HTTP POST 将消息发到服务器。

- 服务器要向客户端推送消息（包括响应、通知、甚至新的请求），就用 Server-Sent Events 在同一个 URL 上保持长连接，不断下发事件。

**WebSocket 传输**

WebSocket 传输则正好补足了 HTTP + SSE 的单向推送限制，为 MCP 提供了一个真正的双向、全双工的网络通道。

WebSocket 在握手完成后，客户端与服务器之间会建立一条始终打开的 TCP 连接，双方都可以随时向对方发送文本帧——在 MCP 的场景下，这些文本帧承载的就是序列化后的 JSON-RPC 消息。

# 08｜资源发现：为大模型提供服务器端的数据内容



# 09



# 10



# 11



