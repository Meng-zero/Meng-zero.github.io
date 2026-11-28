---
title: skill-and-npc
date: 2026-11-24 18:01:15
categories:
    - ai-agent
tags:
    - ai-agent-learning
describe: 第十二节
---

上一节把工具拆完了。这一节看两件事：怎么把“做一件事的方法”打包成 Skill，以及这套东西为什么越看越像游戏里的 NPC。

# Skill

## 扩展性
1. 零代码热插拔：加个md文档即可，不改代码、不重新部署
2. 谁都能写：只用写md定义skill
3. 天然可分发：能力 = 一个纯文本文件，复制即用
4. Skill Hub：可分发让skill有了生态，类似github

## 与Tool Call
Skill不会执行任何东西，只负责按什么标准做，Tool（bash）则是真正执行，skill会告诉模型用什么做，怎么做
skill目录除了SKILL.md，还能捆绑脚本，不过依旧是bash执行
skill只把标准打包好，执行永远经过tool
Skill机制本身正是两个Tool实现的--list_skills / load_skill

{% asset_img 1.webp "技能书其实只是一份 markdown" %}

## SKILL.md标准
每个skill是一个目录，目录里放一份SKILL.md：YAML frontmatter（元数据） + Markdown正文（完整文本）

```text
skills/
└── pdf-fill/
    ├── SKILL.md          # 必需：元数据 + 操作手册
    ├── scripts/
    │   └── fill.py       # 可选：捆绑脚本
    └── assets/
        └── template.pdf  # 可选：模板、样例
```

frontmatter 只写必要的几项：

```yaml
---
name: pdf-fill
description: 填写 PDF 表单。当用户要求填写、导出 PDF 表单时使用
---
```

`name` 是唯一标识，`description` 是触发条件。模型看不到正文，只能靠这一句话判断“现在该不该用它”，所以描述要写“什么时候用”，而不是“这是什么”。

## 渐进式披露
三档加载，后一档只在前一档不够用时发生：
1. 启动时：只把 name + description 放进 system prompt，几十个 token
2. 选中后：load_skill 返回 SKILL.md 正文，模型才知道具体步骤
3. 执行时：需要脚本才去 read scripts，需要模板才去读 assets

这样一百个 skill 也不会撑爆上下文，正文也可以写得很长。代价是模型可能漏选、选错，或者根本想不起来还有这个 skill。

## list_skills / load_skill
整个机制用两个普通 Tool 就能实现：

```python
@registry.tool("列出所有可用 skill 的名称与描述")
def list_skills() -> str:
    return "\n".join(f"{s.name}: {s.description}" for s in SKILLS)

@registry.tool("加载指定 skill 的完整说明")
def load_skill(name: str) -> str:
    path = SKILL_DIR / name / "SKILL.md"
    if not path.exists():
        return f"skill 不存在：{name}"
    return path.read_text(encoding="utf-8")
```

load_skill 返回的是文本，不是可执行对象。skill 加载完，模型仍然要自己去调 bash、read、write。

这条边界很重要：**能做什么由 Tool 决定，skill 只能建议“怎么做”**。

## Skill 的几个坑
1. 描述写不好 = 等于没有这个 skill，模型不知道何时触发
2. 正文太长 = 加载一次吃掉半个上下文，后半段还容易被忽略
3. skill 之间冲突 = 两份说明给出相反步骤，模型只能随机选
4. 来源不可信 = SKILL.md 本质是 prompt，恶意 skill 可以诱导模型越权，安装前得看内容
5. 版本漂移 = 脚本更新了说明没更新，模型会按旧步骤操作

# NPC

Skill 写多了会发现，它很像游戏里的技能书：同一套引擎，给不同的角色装上不同的技能，就成了不同的 NPC。

## Agent 就是个 NPC
- 模型 = 引擎
- persona / system prompt = 人设
- Skill = 技能书
- Tool = 动作：攻击、对话、开箱子
- Memory = 存档

换一份人设，换一套 skill，同一个模型就成了另一个角色。所谓“做一个自己的 Agent”，很多时候做的就是这个 NPC 的外壳。

{% asset_img 2.webp "同一个引擎，不同的角色" %}

## 游戏 NPC 与 Agent 的对应
| 游戏里 | Agent 里 |
| --- | --- |
| 对话树 | 固定 workflow / prompt |
| 状态机 | 显式状态 + 路由 |
| 行为树 | Plan-and-Execute |
| 技能冷却、蓝耗 | 限流、预算、权限 |
| 好感度 | 用户偏好、长期记忆 |
| NPC 不知道玩家没接的任务 | 上下文里没有的信息，模型也不知道 |

这张表最有用的是最后一行：**NPC 的盲区来自它拿不到的世界状态，Agent 的幻觉也常常来自上下文缺口**。与其反复叮嘱“不要瞎编”，不如把该给的信息给到。

## 为什么值得用 NPC 来想 Agent
1. 人格和能力分开：人设不写进 skill，skill 也不改人设
2. 能力可插拔：加新技能不用重训模型，加一份 SKILL.md 就行
3. 边界清晰：NPC 只能做技能表里的事，Agent 也只能调注册过的 Tool
4. 可组合：一个 NPC 带多个 skill，一个 Agent 也能按任务加载多个 skill
5. 可分发：技能书能交易，skill 能进 Hub

## 一个 NPC 的目录
```text
npcs/
└── alice/
    ├── persona.md        # 我是谁、怎么说话、什么不做
    ├── skills/           # 挂载的 skill
    │   ├── pdf-fill/
    │   └── web-search/
    └── memory/           # 长期记忆、用户偏好
```

persona.md 管“是谁”，skills/ 管“会什么”，memory/ 管“记得什么”。三样东西各自演进，互不污染，这个 Agent 才不会越改越乱。

## 别把 NPC 做成许愿池
技能越多，越需要一个能选对技能的调度者。常见做法是让主模型只做路由，把具体任务交给带对应 skill 的子 Agent：
- 主 Agent 看 name + description，决定派谁去
- 子 Agent 加载完整 SKILL.md，在干净上下文里干活
- 结果回到主 Agent，只保留结论，不保留过程

这其实就是“一个世界里有很多 NPC，玩家只和当前相关的那个说话”。

# 最后
Skill 决定一个 Agent 会什么，NPC 决定它是谁。

工具、skill、人设、记忆，四样东西拼起来，才勉强像一个角色。而角色好不好玩，最后还是看写它的人有没有想清楚：它该会什么，不该会什么。

{% asset_img 3.webp "技能再多，也别忘了谁在操作" %}

到这里也基本上结束了这个阶段，后面还会继续补充，目前小编只学了这么多

> 配图来自网络，版权归原作者所有，仅作配图；如有侵权请联系删除。
