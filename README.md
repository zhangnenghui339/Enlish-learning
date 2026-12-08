# English Learning（单词 + 双语阅读 + AI 新闻）

## 仓库定位

**英语学习资料库：单词释义与词源、短语例句、句子语法解析、学习日志，以及用已学词生成 AI 新闻的模板与规则。**

- **可见性：Public（公开）。**
- 核心入口：[单词总表](vocabulary/words.md)、[词条库](vocabulary/entries/)、[句子解析](vocabulary/sentences/)、[学习日志](vocabulary/log/)。
- `news/` 当前为预留目录；新闻生成方式见下文，已有内容以词汇与句子学习为主。

打开本项目 → 在对话里**直接输入单词或句子** → AI 按固定逻辑解析并写入 `vocabulary/`。

## 双语阅读

- [双语文章目录](reading/README.md)
- [The Specialization Turn · Etched（专门化转折，英中对照）](reading/etched-specialization-turn-bilingual.html)：AI 推理、GPU 与专用计算架构。

HTML 文件可下载后用浏览器打开；GitHub 文件页主要展示源码。

## 你怎么用

| 你输入 | 会发生什么 |
|--------|------------|
| `deploy`（单词） | 先给中文义 + 音标，再按五块解析，写入 `vocabulary/entries/deploy.md`，并更新总表 |
| 一整句英文 | 先逐句英中对照；**只把较难的词**写入词库（难词同样要音标） |
| 线上词列表 | 贴到 `vocabulary/inbox.md`，或丢给 AI 说「入库」 |
| 「生成今天的 AI 新闻」 | 用已学词改写，存到 `news/` |

## 单词流程（必做）

对话开头：**中文义 → 音标 → 英文解释 → 原子意思**，再给词根 / 短语 / 句子。

条目五块：

1. 高频常用意思（中文 + 英文解释）
2. 原子意思
3. 词根
4. 常用短语（**含音标**）
5. 常用句子（**整句音标** + 逐词翻译含音标 + 语法拆解）

## 句子规则

- 先一句英 + 一句中（为了读懂句子）  
- **入库只挑难词**，不把所有词写进 `entries/`
- 难词、搭配表、逐词表都要带音标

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
