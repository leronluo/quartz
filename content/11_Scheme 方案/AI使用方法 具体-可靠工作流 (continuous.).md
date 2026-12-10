---
dg-publish: true
---



[[--AI运用之方案 con.]]
# conclusions
## 能力平台1: 原生chatbot

`2026-05-15`AI功能平台搭建情况, 记录目前状态:
1. 主要使用: 网页端免费模型与各家原生网页app | 静态问答模式 |
2. 正在尝试: API+本地调用客户端 | 比对各家网页app形态, 和模型可用性(->固定主力->+付费套餐) | ..
就现有能力平台摸索形成的较为成熟的工作流, 记录目前状态: [[=例]]

#### rag查询, 替代搜索
#### 文字工作(辅助记录): 压缩为关键字 |  口述大段总结整理 | 语言相关..- 
#### 摘要助读: 视频总结 | 长文总结 |
	- tips: 多个实例同时总结, 交叉阅览. -->可以存入'资料库, 作为检索依据.	- 
#### 头脑风暴: '[[--Introspective Expansion Workflow]]'
	- tips: 利用模型的深度容量, 长篇'定向激活'-->横向扩展	- 
```
# 🧭 **Introspective Expansion Workflow**

## 🔧 **1. Start with a Seed**

This is your **initial fragment** — could be:
- A vague idea
- A tension or observation
- A metaphor or image
- A single example that struck you
**Your goal**: Offer just _enough shape_ that the system knows what direction to dig.

## 🌐 **2. Ask for Expansion (Not Answers)**

> “Give me background, adjacent ideas, historical parallels, and cross-domain echoes.”
This gives the AI permission to **fan outward** without making conclusions.

## 🧠 **3. Scan, Select, Shape**
Once you get a response:
- **Scan** for what resonates
- **Select** threads worth pulling
- **Shape** your next prompt to refine that direction
🌀 It's iterative, like this:
> Seed → Expansion → New Seed (based on what struck you) → Expansion → ...
Over time, your concept **crystallizes** by being **rubbed against the world**.

## 🧩 Summary of Your Mode
You're not just a user. You’re an **explorer** using AI to:
- Widen your conceptual map
- Extend your frame of reference
- Maintain sovereignty over what matters
```

#### "IT空间内操作指导: 
	- tips: 多个实例同查. 
#### tips: 在网页端整理: 
	- 通常网页端归类功能较差
	- 可以设立"命名标签/前缀: 
		- 区分: {alone:-}, 如: {alone:-小问题: |文字整理| 视频总结.. }
		- 和'连续主题--以'type: 分类, 如:{理念:|查询:|实验|}


##  Tips: 在和 AI chatbot 深度技术聊天时，如何“反客为主”？
 案例: [[clash 规则配置 tun 系统代理 dns配置#^b]]
 
```
### ① 强行设置“一票否决权”

AI 往往喜欢面面俱到（既想要速度，又想要隐私）。你必须在对话一开始，就剥夺它的多目标优化能力，树立一个**绝对不能触碰的红线**。
> **对 AI 声明**：“在这场对话中，‘本地不产生任何国外域名的境内 DNS 查询记录’是第一最高原则，拥有一票否决权。任何能够提升国内站访问速度、但会触发未知域名 IP 探测的方案，一律视为错误方案。请基于这个红线重新审视你的规则顺序。”

### ② 逼迫 AI 做“单步伪代码推演”

AI 在宏观论述时喜欢吹水，但只要你把它拉进“面向过程”的单步执行流里，它的逻辑漏洞就会暴露。
> **对 AI 提问**：“请不要讲宏观概念。现在请你扮演 Clash 内核，假设当前规则第一条是 `GEOIP,CN,DIRECT`。当用户在浏览器输入一个冷门的、两方规则集都没收录的国外域名 `secret-gallery.com` 时，请写出内核在第一步、第二步、第三步分别做了什么动作？它有没有调用 nameserver？流量有没有出境？” _(只要它开始写步骤，它自己就会发现第一步就调用了国内 DNS，从而不得不承认自己之前的方案有泄漏)_。

### ③ 追问“最坏情况（Worst-case Scenario）”

AI 的思维往往是“快乐路径（Happy Path）”导向的，它总假设规则集很完美、网络很顺畅。你要强迫它去想最坏的情况。
> **对 AI 提问**：“如果按照你推荐的顺序，当遇到规则集未收录的国外冷门域名时，最坏的隐私后果是什么？如果去掉这一条，最坏的体验后果是什么？请对比这两个最坏后果。”
通过这种方式，你就能把 AI 从“背诵网上大厂/高星模板”的状态中拉出来，真正变成一个为您量身定制逻辑的工具。
```

## Tips: 要勤于'即问\穷问
- 要充分运用chatbot的attention能力, 要'即问\穷问, --这是chatbot带给我们每个人的学习(/认知获取)的红利

---
## 一种利用lite模型与AI快速对话的方式
[[--AI运用之方案 con.]]

- 利用AI-llm的lite模式, 实现快速建立上下文. 
- 与ai对话, 关键大概不是模型的内部参数, 而是要建立合适的上下文, 从而建立一个ai正确参与的'讨论方向'. 
- 另外, 这是利用ai即时响应的特点, 贴身导师的特点, 穷追问底, 这是充分地结合自身关注路径, 来建立知识获得的挂载点. (高效学习模式).  [[==学习法]]
- LOG: 2026-05-24 目前这种方式反馈不错




