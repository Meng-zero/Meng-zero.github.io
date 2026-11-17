---
title: context-and-memory
date: 2026-11-16 18:25:47
categories:
    - ai-agent
tags:
    - ai-agent-learning
describe: 第十节
---

这一节是集成了三个小部分的内容，分别是简述、ContextManager、Memory
# 简述
这个就是上下文工程的必要性，是Agent工程的核心命题。
上下文暴涨的问题：
1. 撞窗口：就是一次最多能读的内容
2. 烧钱：每轮都会重新发送整段历史，同个内容反复计费
3. 变笨：之前有说过上下文越长，中间部分被模型关注到的概率越低

{% asset_img 1.png 11.16ds网页遇到的上下文窗口上限 %}

其中messages里不同角色的消息消耗的token也不同：
1. system：最少；不增长；一次性，开篇就固定
2. user/assistant：还行；线性增长；轮数越多越膨胀
3. tool：不定；可能爆炸；Agent头号杀手

那么该怎么做？就是对症下药就行
1. 撞窗口：设定token阈值，触发后主动压缩消息
2. 烧钱：让重复信息只算一次（缓存命中/摘要替代）
3. 变笨：重要事实前置 + 无关历史后移

上下文工程：
1. ContextManager：本轮对话中messages怎么压缩
2. Memory：跨会话的事实怎么持久化 + 检索
3. 工具输出格式：tool消息怎么写得短而有用
4. Skill：领域规范怎么按需加载

# 上下文管理策略

## 截断
最粗暴也最常用的一个：只留头和尾，中间全丢掉。保留*system prompt* + 最近N轮对话，其他历史消息一刀切，不管了
```python
def truncate(messages, keep_last=6):
    sys_msgs = [m for m in messages if m["role"] == "system"]
    recent = messages[-keep_last:]
    return sys_msgs + recent
```
优点就是很简单无成本，缺点就是说着说着就会有遗忘，而且也依旧可能丢掉重要信息
最适合短对话场景——客服问答、一次性脚本生成这类任务

## 摘要
相比截断好点，不直接丢，而是压，把中间的早期对话压缩成一段摘要，再拼上*system* + 最近N轮对话，更像是浓缩记忆
```python
def summary(messages, keep_last=6):
    sys = [m for m in messages if m["role"] == "system"]
    middle = [m for m in messages if m["role"] != "system"][:-keep_last]
    recent = messages[-keep_last:]
    
    summary_text = llm.summarize(middle)  # ← 多花一次 LLM 调用
    return sys + [{"role": "system", "content": f"[早期摘要]\n{summary_text}"}] + recent
```
有点就是信息保留度好多了，也能节省token，缺点就是多了一次LLM调用，并且摘要的质量靠LLM
> TIP
> 两个小trick
> 1. 明确告诉LLM要保留什么，丢掉什么
> 2. 让LLM输出结构化摘要，而非一段话

## 分层
中间的历史每条消息按照“距离当前任务的相关度”归入不同层级，各层独立管理
分成最朴素的方法是关键词匹配，根据每层的关键词来分类
```python
KEY_FACT_KEYWORDS = {"过敏", "预算", "重要", "对了", "一定要", "不要", "注意"}

def extract_key_facts(messages):
    facts = []
    for m in messages:
        if m["role"] == "user" and any(kw in m["content"] for kw in KEY_FACT_KEYWORDS):
            facts.append(m["content"])
    return facts
```
更进阶的方法是：用小模型NER/关系提取，或直接让大模型做“事实抽取”，准确率更高
优点是关键事实任意多轮也能保住，也能灵活调用每层，缺点是实现更难了，而且关键词不一定能覆盖所有关键事实

## GSSC流水线
把上下文构造提升为一条可复用的4阶段流水线——每阶段各司其职，可以独立调优、替换、何如CI
1. Gather：从对话历史、Memory、工具输出、文件系统等所有来源拉去候选信息
2. Select：按当前任务相关度打分，丢弃低相关的
3. Summarize：长内容压缩
4. Compose：按预设结构（system/ fact/ example/ context）拼成最终的messages
优点是能保证每一阶段的决策都是可控、可观测的

## 小结
一般也是组合使用，留下关键信息，丢掉无用历史，那么对关键信息和无用历史的判定来说，这应该算是上下文管理做的核心事


# 记忆系统
ContextManager是本次对话怎么压缩，Memory是跨会话怎么记住事实并按需召回

## 记忆类别
记忆分三类：
1. 短期记忆：本次对话的messages列表；对话结束就丢；loop里的列表
2. 长期记忆：持久化的事实库；跨会话存活；Memory
3. 工作记忆：当下任务用到的精挑信息；当前任务用完即弃；ContextManager

## 长期记忆解决的问题
让每一次见面都还记得你的习惯

## 实现：向量检索
最流行的实现方案是：向量数据库 + 余弦相似度
向量数据库：把每条事实编码成向量存起来，支持快速相似检索
余弦相似度：衡量“问题”和“事实”语义上有多近
对比于关键词检索方式，向量检索更加灵活，不会只局限在几个词上，拥有改写、同义、跨语言能力，几乎不会失败，但是需要调用emdedding接口，依赖embedding模型确保向量质量，这就有成本，不过对普通人挺友好的，不用大量的专业术语也能描述
但也不是说不用关键词，关键词的匹配快，没成本，用在术语稳定的领域还是挺友好的
一般来说还是组合使用，关键词检索负责“精确匹配术语”，向量检索负责“语义匹配”，把两份结果合并去重。

## 向量检索的过程
1. 把每条事实“编码”成一个向量
```python
text = "用户对花粉过敏"
vector = embedding_model.embed(text)   # 一个 1536 维的向量
# [0.012, -0.034, 0.567, ..., 0.089]
```
这个是一个空间里的点，这一部分主要就是一些线代的知识，这个1536维其实就是1536个*float*，值得注意的是这个数不是随意选的，而是由*embedding*模型写死：OpenAI *text-embedding-ada-002 / text-embedding-3-small*是1536，*text-embedding-3-large* 是 3072，*BGE-base / M3E-base* 是 768，腾讯混元 *hunyuan-embedding* 是 1024 或 1536（看版本）。

2. 所有事实都存成(text, vector)对
事实来源有二：用户主动说；对话结束提炼
```python
memory = [
    ("用户对花粉过敏", vec_1),
    ("用户每天预算 500 元", vec_2),
    ("用户喜欢博物馆", vec_3),
    ...
]
```
**注**：这只是展示，实际生产环境中：
1) 存储：用向量数据库（FAISS/ Qdrant/ Milvus/ pgvector），支持快速ANN检索
2) 去重：存入前检查相似度，避免重复存储
3) 元数据：每条事实附带*timestamp、source（用户/AI提炼）、confidence*等字段
4) 原子性：每条只存一个事实，而不是一句话的多个事实存在一个向量里

3. 查询时，用余弦相似度召回相关事实
```python
 query = "周末有没有什么健康限制"
q_vec = embedding_model.embed(query)      # ① 查询也编码成向量

# ② 和每条事实算余弦相似度
texts = [text for text, _ in memory]
scores = [cosine(q_vec, v) for _, v in memory]

# ③ 取分数最高的 top-k，完成召回
top_k = sorted(zip(scores, texts), reverse=True)[:3]
# → [(0.78, "用户对花粉过敏"), (0.31, "用户喜欢博物馆"), ...]
```
分数越高，语义越近。这份召回结果后面会塞进*system prompt*，模型就能记住这些事实了

## Embedding模型与余弦相似度
Embedding模型是专门把文本变向量的独立模型，跟chat模型不是一类
```python
from openai import OpenAI

client = OpenAI(base_url=BASE_URL, api_key=API_KEY)

resp = client.embeddings.create(
    model="hunyuan-embedding",   # CNB 上是这个名字
    input="用户对花粉过敏",
)
vec = resp.data[0].embedding     # → [float] 长度 1024 或 1536
```
接口跟chat completion*同一个base_url + 同一个API key*，只是端点是*/embedding*

余弦相似度
```python
import numpy as np

def cosine(a, b):
    return float(np.dot(a, b) / (np.linalg.norm(a) * np.linalg.norm(b)))
```
本质上就是两个向量之间的夹角，只不过是高维向量
返回值[-1, 1]，越接近1越相似，一般来说*大于0.5*算挺相关，*大于0.7*算很相关
```text
                 "用户对花粉过敏"
                         ↗  ← 夹角很小，cos ≈ 0.95（语义近）
                      ↗
    query: "周末有  ↗
    健康限制吗"   ●─────────────→  "用户喜欢逛博物馆"
                   \              ↑ 夹角约 90°，cos ≈ 0.05（无关）
                    \
                     ↘
                      ↘  ← 夹角接近 180°，cos ≈ -0.9（相反）
               "用户讨厌一切户外活动"
```
阈值*0.5/ 0.7*是经验值：高维空间里完全无关的文本余弦也很少为0（通常0.0~0.3），同主题（0.5~0.75），近义改写0.85+。换embedding模型阈值会平移，工程上要抽样校准

## 一个最小的Memory类实现
```python
class Memory:
    """最小可用的向量记忆：存入事实 → 按语义召回。"""

    def __init__(self):
        self.entries: list[tuple[str, list[float]]] = []   # [(text, vector)]

    def add(self, text: str) -> None:
        """存入一条事实：文本编码为向量，和原文一起保存（步骤 1+2）。"""
        self.entries.append((text, embed(text)))

    def search(self, query: str, k: int = 3) -> list[tuple[float, str]]:
        """按语义召回 top-k 条相关事实（步骤 3）。"""
        q = embed(query)                                            # ① 查询也编码成向量
        scored = [(cosine(q, v), t) for t, v in self.entries]      # ② 遍历记忆，逐一算余弦相似度
        scored.sort(reverse=True)                                   # ③ 按分数降序（tuple 默认比第一个元素）
        return scored[:k]                                           # ④ 返回 top-k
```

## 将Memory集成到Agent：两个时机
1. 对话前（读）：将Memory召回相关事实，注入*system prompt*，让模型想起历史
```python
def chat(user_input):
    # ① 用当前问题作为查询，召回 top-3 相关事实
    relevant = memory.search(user_input, k=3)

    # ② 阈值过滤：相似度 < 0.5 的不要，避免无关信息污染 prompt
    facts = [t for score, t in relevant if score > 0.5]

    # ③ 把召回的事实拼进 system prompt
    system = f"{base_system_prompt}\n\n[相关长期事实]\n" + "\n".join(facts)

    # ④ 和正常的 chat history 一起发给 LLM
    return llm.chat([{"role": "system", "content": system}, ...])
```
2. 对话后（写）：从本轮对话中提炼值得长期记忆的事实，写回Memory，留给下次用
```python
# ① 设计提炼 prompt：告诉 LLM 哪些该存、哪些不该存
DISTILL_PROMPT = """从下面对话提炼**值得长期记的事实**，每行一条：
- 用户偏好
- 硬约束
- 重要事实
不要把一次性问答存进去。

对话：{transcript}
"""

# ② 调 LLM 提炼事实（LLM 输出每行一条事实的纯文本）
new_facts = llm.chat(...)

# ③ 逐行写入 Memory（内部自动做 embedding + 存储）
for fact in new_facts.splitlines():
    if fact.strip():                # 跳过空行
        memory.add(fact)
```

# *Memory*和*ContextManager*如何协作

个人理解是*Memory*为对话两头的管理者，负责用哪些长期记忆；*ContextManager*是对话过程中的管理者，负责本轮对话的messages怎么压缩

{% asset_img 2.png 二者的工作流程 %}

# 生产环境的需求
1. 向量库
*numpy*逐条计算余弦是O(n)，太慢了；向量库用ANN索引可以O(log n)
2. Embedding缓存
embedding接口有成本和延迟，同一事实反复调用浪费资源
3. 阈值过滤
不相关的事实引入是prompt，干扰模型
4. 时间衰减
用户偏好随时间改变
5. 混合检索
精确术语关键词匹配更加精准，自然语言向量匹配更好
6. 用户分区
多用户不能混合同一个事实