---
title: coding-agent-tools
date: 2026-11-24 13:15:15
categories:
    - ai-agent
tags:
    - ai-agent-learning
describe: 第十一节
---

# Coding Agent的工作模式

写代码的过程可以分为5个阶段：浏览--定位--理解--修改--验证。Coding Agent的工具集就是围绕这五个阶段设计的

## 阶段：人类；对应工具类
浏览：在IDE里展开项目树，了解整体结构；list_dir
定位：用Cmd + P找文件、Cmd + F搜文本；glob\grep
理解：打开关键文件、阅读代码；read
修改：新建文件/修改某一段代码；write\edit
验证：运行测试/执行脚本；bash

{% asset_img 1.png %}

## 一轮工作流的细致过程
```mermaid
flowchart LR
    A["① list_dir()
    输出：文件列表"] --> B1["文件名"] --> C["③ read()"]
    A --> B2["文件 / 目录区分"] --> B3{"下一步？"}
    B3 -- 是文件 --> C
    B3 -- 是目录 --> A

    C --> D["带行号的代码"] --> E["④ edit()
    old_content 定位"]

    E --> F["替换成功 / 失败"] --> G{"下一步？"}
    G -- 成功 --> H["⑤ bash()"]
    G -- 失败 --> E

    H --> I["stdout + exit code"] --> J{"结果？"}
    J -- 通过 --> K["✅ 收工"]
    J -- 失败 --> E
```

每个流程的工具的输出是下一个工具的输入
read的输出代行号，让edit能精准定位；list_dir输出要区分文件目录，明白下一步该read还是递归；bash含exit code，让LLM判断测试是否通过

## LLM不要一次性写整个文件
1. Token浪费
2. 输出不可控，模型每一次有输出上限
3. 缺乏可塑性，不好回溯

# 工具的设计

## 按内容定位，不按行号
行号会有偏移，改了前面，乱了后面
用内容锚定位置
```python
edit("main.py",
     old_content = "...",
     new_content = "...")
```
***唯一性约束***：模型提供足够上下文
old_content必须只在文件中出现一次，所以同一语句需要上下文来锚定

## bash工具：四道安全闸门
bash什么命令都能跑，所以不能随意给agent完全权限
四道闸门：
1. 超时：timeout = 30：LLM可能写出*while True*的语句，没超时直接卡死
2. 输出截断：max_output = 50000：防止输出太大撑爆messages
3. 工作目录限定：cwd = workdir：防止随意乱删文件
4. 危险命令拦截：黑名单regex：re -rf /、sudo、远程脚本下载、fork炸弹
```python
DANGER_PATTERNS = [
    r"\brm\s+-rf\s+/",
    r"\bsudo\b",
    r"\b(curl|wget)\s+.*\|\s*(sh|bash)",
    ...
]
```
可惜黑名单只是下限，只能屏蔽已知记录的命令，防不住绕过的
工业中的思路是：
1. 容器化（Docker / Firejail）， Agent跑在隔离的小盒子里，炸了也只炸自己的
2. 命令白名单：只允许python / git / pytest等明确的命令
3. 文件系统只读挂载（除workdir之外全只读）

## 读类工具随意，写类严肃对待
读类工具设计要点：
1. 路径不存在--友好报错：不报异常，返回“文件不存在：xxx”，让模型看到后自己处理
2. 大文件--自动截断：避免塞满messages
3. 输出带行号：方便LLM在对话中应用具体行

写类工具设计要点：
1. write--默认拒绝覆盖：已有文件必须显示传overwrite = True才能覆盖
2. edit--强制old_content唯一：必须在文件中只匹配一处，逼模型提供足够上下文
3. bash--四道安全闸门

## 工具失败：返回字符串，不抛异常
用*raise*抛错，Agent循环直接崩溃，用字符串能让LLM自己看见错误并修复