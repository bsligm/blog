---
title: "多 Agent 共用一套基线的玩法：基线、技能、记忆、MCP 与模型路由"
date: 2026-12-22 18:00:00
tags:
  - AI Native
  - AI Agent
  - MCP
  - 架构
  - 知识管理
categories:
  - 系统运维
  - 基础设施
keywords: 多Agent, AGENTS.md基线, magpie网关, 模型路由组, MCP, 技能池, 记忆库, 无缝切换
description: "一台 Mac 上跑着五个 agent，基线、技能、记忆、MCP 和模型出口各只留一份。换 agent 的时候不用重新交代自己。"
toc: true
---

这台 Mac 上现在常驻五个 agent：Codex、Claude Code、Antigravity、WorkBuddy，外加一个本地工作台。早先还有 Trae 和一套试验性的 harness，后来都退役了。刚用上它们的人第一反应往往是给每个都写一份说明书，写到最后发现五份说明书写着五套规矩，改一条要同步五处，漏一处就出现"这个 agent 不知道那个约定"。

我现在的做法是反过来：基线、技能、记忆、MCP、模型出口，每样只留一份，agent 全部挂上来。切换 agent 的时候不用重新交代自己，它们对"这台机器上有什么、规矩是什么、上次干到哪"的回答基本一致。下面按层拆开展开。

## 基线：一份 AGENTS.md，四种挂法

基线只有一份正文，在 `~/.codex/AGENTS.md`，现在 33KB 出头。规矩是正文自足：所有行为约束写在这份正文里，不放"详见某文件"的外部链接，agent 读到的就是全部。章节包括角色定位、反幻觉、运维高危操作防护、任务产物与存储安全、Git 提交防泄漏、诚实交付这些。

传播靠四种挂法，按各 agent 的能力挑：

- **软链**。DSH Desktop 的 harness 目录里，AGENTS.md 直接软链到 `~/.codex/AGENTS.md`，字节一致。我改基线，它下次会话自动跟随，不存在同步这回事。
- **分发器写回**。magpie 自带一个 Library 机制，把基线正文写进 `~/.claude/CLAUDE.md`，文件头有 `<!-- magpie:begin -->` 标记。Claude Code 没有 AGENTS.md 约定，就让分发器按它的约定落盘。
- **适配器**。Antigravity 的 hook 协议和 Codex 不同构（camelCase 对 snake_case），中间垫一层翻译脚本，门禁逻辑本身共用一份。
- **提示词级**。WorkBuddy 没有硬 hook，约束只能写进它的 MEMORY.md，靠提示词约束。这类 agent 派活时边界要调用方兜住，不能指望它自己拦截。

四种挂法对应四种能力，不是四种风格。能软链就软链，能挂 hook 就挂 hook，实在挂不上的退到提示词，并在派单侧补一道防线。

## 技能：一个公共池，软链复用

技能放在 `~/.agents/skills/`，各 agent 软链进来，不复制。复制的坏处不在磁盘，在版本：三份拷贝各自被改过一轮之后，谁也不是谁。

技能内容就是 SKILL.md 加可选脚本。比如我这个站的发布流程本身就是一个技能：编辑、润色、敏感词扫描、构建、部署、线上字节核验、写知识库，七步写死，谁来执行都一样。新 agent 接入第一天就能用全部技能，不用重新教。

## 记忆：写者地盘加共享目录

记忆最容易乱，因为多个 agent 都爱写。我的规矩是每家只写自己地盘：Codex 的记忆在 `~/.codex/memories/`，WorkBuddy 的在 `~/.workbuddy/`，别人只读。跨 agent 要共享的事实放共享目录，写约定是 flock 追加加幂等 marker 去重，写前先查 marker，避免两个 agent 同时写把对方顶掉。

知识底座分三层：WeKnora 管 RAG 检索，按场景分库（家庭和公司的库分开，客户端显式传场景参数）；WorkBuddy 那边还有一个项目现状卡库，只增不改；共享目录里放跨 agent 的摘要单文件，接手历史先读这三份，不整库加载。记忆库 900KB、轨迹 200MB 这种量级，全量灌给谁都是灾难，按文件读才是对的。

这样"如数家珍"就有了物质基础：任何一个 agent 被问"这台机器什么情况"，读的是同一批文件，答案自然一致。

## MCP：网关分发，一份定义多端生效

MCP 服务器不在每个 agent 里各配一份，由 magpie 的 hub 统一定义、按 agent 分发。现在池子里四个：git、huggingface、magpie-artifacts、microsoft-learn。定义里带一个 agents 数组，写明发给谁，magpie 负责把配置落到各家的 settings 里。加一个服务器改一处，所有订阅它的 agent 同时生效。

分发这件事值得单独说，因为各家 MCP 配置的键名、位置、传输方式都不一样。手写五份配置是最容易错的活：键名拼错不报错，服务器静默不加载，过几天才发现某个 agent 一直缺工具。交给网关之后，"哪个 agent 有哪些工具"变成一张表，能审计。

## magpie：模型总闸与路由组

所有 agent 的模型都走 magpie，单一出口 `127.0.0.1:3425`。换模型、加模型、调档位只动 magpie，不手改任何 agent 的配置。agent 侧看到的是一个个中文路由组，比如"日常·DGX 优先·可转公司与 MarsAPI"，组后面才是具体的上游。

上游池子现在挂着这些：家庭 DGX 推理机、公司私有推理、MarsAPI 备用、本地压缩侧车（管上下文压缩和应急推理）、官方订阅、免费池。

### 路由组怎么配

组的创建和修改走 CLI，一条命令一个组：

```bash
magpie group add 日常组 \
  models=home-dgx/qwen4-35b-a3b,qwen3-6-256k/qwen4-35b-a3b,marsapi/DeepSeek-V4.1-Flash-1017 \
  routing=order stays=turn
magpie group set stable-daily context=262144 compact=130000
magpie group stable-daily        # 看单个组的全部字段
magpie groups                   # 列全部组
```

`routing` 可选 smart、order、rotate、usage、pace、weight、fast、cheap、drain 等十几种策略，我全部用的 `order`：按 members 顺序试，第一个超时或报错就落第二个。不用 smart 不是因为 smart 不好，是因为 order 的行为可以口算——链上谁先谁后、挂了落谁，写组的时候就是确定的，排查时不用猜网关为什么换了模型。

成员写法是 `上游/模型`，可以带档位后缀：`home-dgx/qwen4-35b-a3b:low+max` 表示这个成员只暴露 low 和 max 两档，`dgx-fast-guard/dgx-fast-guard:low` 是单档成员。组的 `levels` 字段再收一道，声明这个组对外只开哪些档：快速组只开 `low,max`，家庭开发运维组只开 `xhigh`，公司组开满四档。档位收在组这一层，agent 选了组就不会碰到无效档位。

一个组的完整字段长这样（日常组，线上原样）：

```json
{
  "id": "stable-daily",
  "name": "日常·DGX 优先·可转公司与 MarsAPI",
  "members": [
    "home-dgx/qwen4-35b-a3b",
    "qwen3-6-256k/qwen4-35b-a3b",
    "marsapi/DeepSeek-V4.1-Flash-1017",
    "marsapi/GLM-5.3-Flash-W8A8-cache:high",
    "group/context-recovery",
    "context-summarizer/summary:low"
  ],
  "routing": "order",
  "affinity": "turn",
  "firstToken": 120,
  "patience": -1,
  "rules": [
    { "use": "context-summarizer/summary:low", "useEffort": "low", "compact": true }
  ],
  "context": 262144,
  "compact": 130000,
  "output": 65536,
  "levels": ["none", "low", "high", "xhigh", "max"]
}
```

字段逐个说：

- **members**：故障转移链，顺序即优先级。成员里可以嵌组，`group/context-recovery` 就出现在成员列表里，恢复链和压缩链当组件用，不用每个组重抄。
- **affinity=turn**：同一轮对话钉在同一个成员上。这是为了前缀缓存：多轮 agent 请求的 system 提示和工具定义重复度极高，换成员等于缓存全废。网关的亲和表按会话记录钉在谁身上、第几轮、写了多少缓存，实测一个批量会话能连续钉住三十多轮。
- **firstToken**：首 token 延迟预算，单位毫秒。快速组给 120，日常组 120，复杂组 240，恢复组 300，家庭开发运维组给到 600。超了预算就判这个成员这一跳失败，落下一个。延迟不是靠人盯的，是写进组里的路由条件。
- **patience**：等待耐心，-1 是不额外等，配合 firstToken 用。
- **context/compact**：组声明的上下文窗口和压缩线。日常组 256K 窗口、130K 压缩线，公司组窗口给到 1M、压缩线 196K。超过压缩线触发 rules 里的压缩规则。
- **rules**：条件路由。上面这条是"压满就走压缩侧车、用 low 档"；快速组里还有一条"输入顶到 160K token 就换守卫成员"，一条"effort 为 off 时换低档成员"——专治上游拒高档位的毛病。where 子句能按请求字段判，规则写在组里，不写在 agent 里。
- **off**：手动停用的成员名单。免费池 24 个成员里 21 个在 off 名单里，只留一个在跑，额度受限的池子默认半休眠。
- **unlists**：组不进模型列表，只给指定 agent 用。

组之外还有两层开关。上游级别有 `magpie provider fallback <id> <provider/model>…`，声明这个上游没额度或挂了就落谁，这是上游自己的兜底，和组内顺序是两回事。展示级别有 `magpie visible`，控制每个 agent 看得见哪些模型，新模型默认不勾就不出现，勾了才上架。

### 组怎么切

现在 17 个组，切法是按场景和预算，不是按模型：日常、快速、批量、视觉、复杂推理、长文、免费池、纯公司、纯家庭各一个组，另有恢复、压缩、守卫这些组件组。agent 选组不选模型，模型换了组不用动；上游换了，改的也是组的成员列表。

模型能力不按名字推断。effort 档位、图片、强制工具调用，逐模型实测过再进组：有的上游拒 high 以上，有的图片已经关了，名字看不出来。新模型接入走一个固定的验收技能跑编排，过了才进池，进池先进 off 名单观察，稳定了再放出来。

上下文爆窗的救济顺序也写进了组：先收敛工具输出，再走压缩侧车，最后才考虑长上下文组。这个顺序是踩过坑定的，长上下文组贵，能不用就不用。

### 决策留痕

每次请求网关都落一条结构化日志：会话、组快照、实际落到的上游、进出 token 数。亲和表和轮次规则表另外记"这个会话钉在谁身上、第几轮、输入多大"。这意味着"为什么这单走了 MarsAPI 没走 DGX"是能查的，不用靠猜。路由组改完，看这两张表就能确认策略真的按写的执行了。

下游全是镜像。WorkBuddy 的 models.json 里 52 个条目，51 个来自 magpie，剩下一个是它自己的直连。在 magpie 加一档，它的列表跟着变，没有第二份真相。

## 对接第三方模型 API 的账本

接外部 API 这件事，麻烦不在接，在接完之后。密钥不进仓库不进日志，只登记位置；每个上游记录实际测过的能力，不抄文档；组内顺序就是预算顺序，免费的垫底，自家的优先，官方的兜底。上游挂了的判断靠真实请求，不靠连接成功和 200。

这套账本跑了一个多月之后，切换的成本变了：新 agent 进来，挂基线、链技能、领 MCP、选个组，半天接入；以前是逐个调试模型、逐个补约定，一周起步。

## 切换为什么无缝

无缝不是感觉，是四件事都只有一份：

1. 基线一份，四种挂法，规矩同源；
2. 技能一个池，软链复用，工具同源；
3. 记忆分地盘写、共享目录读，事实同源；
4. 模型一个出口，组是策略不是配置，出口同源。

在 Codex 里定下的规矩，Claude Code 下一次会话就带着；给 WorkBuddy 派的活，用的技能和 Codex 是同一份；哪个 agent 答"我们家的模型出口在哪"，答案都是 `127.0.0.1:3425`。这时候 agent 之间的差别只剩模型档位和宿主能力，协作上不用再翻译彼此。

还剩的坑也如实记着：提示词级约束的 agent 拦不住越权动作，派单侧要兜底；各 agent 的配置键名还在漂移，网关分发挡掉了一部分，挡不掉的部分靠现场核验命令兜着。这套东西每周都在动，本文写的数字是 2026-12-22 现场核过的，过几周再看，目录和数量都会变，结构不会。
