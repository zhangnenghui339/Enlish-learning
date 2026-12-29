# English Learning（单词 + 双语阅读 + AI 新闻）

## 仓库定位

**英语学习资料库：单词释义与词源、短语例句、句子语法解析、学习日志，以及用已学词生成 AI 新闻的模板与规则。**

- **可见性：Public（公开）。**
- 核心入口：[单词总表](vocabulary/words.md)、[词条库](vocabulary/entries/)、[句子解析](vocabulary/sentences/)、[学习日志](vocabulary/log/)。
- `news/` 当前为预留目录；新闻生成方式见下文，已有内容以词汇与句子学习为主。

打开本项目 → 在对话里**直接输入单词或句子** → AI 按固定逻辑解析并写入 `vocabulary/`。

## 作业提示词

[全部提示词与使用方法](prompts/README.md) · [默写单](prompts/homework/dictation.md) · [复习单](prompts/homework/review.md)

打开对应文件，复制代码框，连同作业发给任意 AI。已连接仓库的 AI 可以直接按提示词名称读取最新版。

## 双语阅读

- [双语文章目录](reading/README.md)
- [The Specialization Turn · Etched（专门化转折，英中对照）](reading/etched-specialization-turn-bilingual.html)：AI 推理、GPU 与专用计算架构。

HTML 文件可下载后用浏览器打开；GitHub 文件页主要展示源码。

## 你怎么用

| 你输入 | 会发生什么 |
|--------|------------|
| `deploy`（单词） | 按四块解析，写入 `vocabulary/entries/deploy.md`，并更新总表 |
| 一整句英文 | 逐词翻译 + 语法拆解；**只把较难的词**写入词库 |
| 线上词列表 | 贴到 `vocabulary/inbox.md`，或丢给 AI 说「入库」 |
| 「生成今天的 AI 新闻」 | 用已学词改写，存到 `news/` |

## 单词四块（必做）

1. 词根  
2. 高频常用意思  
3. 常用短语  
4. 常用句子（逐词翻译 + 语法拆解）

## 句子规则

- 每个词都翻译（为了读懂句子）  
- **入库只挑难词**，不把所有词写进 `entries/`

完整说明：[vocabulary/METHOD.md](vocabulary/METHOD.md)

## 目录

```
vocabulary/
  METHOD.md           ← 解析逻辑（给 AI / 给人看）
  words.md            ← 单词索引
  entries/<word>.md   ← 每个单词完整解析
  sentences/          ← 复杂句子存档（可选）
  inbox.md            ← 线上词粘贴
  log/                ← 按日记录
reading/              ← 双语长文与阅读目录
news/                 ← 每日 AI 新闻
templates/            ← 格式模板
.cursor/rules/        ← 打开项目自动生效的规则
```
