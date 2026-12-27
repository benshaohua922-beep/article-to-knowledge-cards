# make-knowledge-cards

用长文复习时，同一个观点常常散落在好几个段落里。这个 Codex Skill 帮你找出重点、合并重复表述，把文章整理成便于逐条复习的 Markdown 知识卡片。

## 主要功能

- **读取文章**：支持直接粘贴正文，或指定本地 `.md`、`.markdown`、`.txt` 文件。
- **筛选和去重**：优先保留理解主旨所需的概念、机制、步骤和结论。每张卡只讲一个知识点，保留必要条件和例外。
- **按内容决定数量**：通常生成 5–8 张。要点超过 8 个时优先选最重要的，不足 5 个时按实际数量输出。没有可提炼的知识点时说明原因。
- **依据原文出卡**：默认使用原文语言。每张卡包含标题、核心知识和简明解释。原文有合适的例子时沿用原例，否则给出一道凭本卡就能回答的自测题。

暂不支持网页抓取、PDF 解析、Anki 导出或图形界面。网页或 PDF 中的文字可以复制后粘贴到对话里。

## 安装方法

需要支持本地 Skill 的 Codex，无需为本项目安装额外依赖。只想在当前项目试用时，可跳到[使用方法](#使用方法)。

要在多个项目中使用，请将整个 [make-knowledge-cards 目录](skills/make-knowledge-cards/) 复制到当前用户的 `~/.agents/skills/` 下。在 macOS 或 Linux 上，从本项目根目录运行以下命令。

```sh
mkdir -p "$HOME/.agents/skills"
cp -R skills/make-knowledge-cards "$HOME/.agents/skills/"
```

在 Codex CLI 或 IDE 扩展中输入 `$`，查找 `make-knowledge-cards`。如果没有出现，请重启 Codex。更多安装位置见 [Codex 官方 Skill 文档](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)。

## 使用方法

**免安装试用**　在本项目根目录打开 Codex，直接指定 [SKILL.md](skills/make-knowledge-cards/SKILL.md)。可以把下方输入示例的正文粘贴到这条请求后。

```text
请按 skills/make-knowledge-cards/SKILL.md 将下面的文章整理成知识卡片。
```

**安装后处理文件**　在 Codex 对话中输入以下请求，把示例路径换成实际文件路径。

```text
请用 $make-knowledge-cards 把 ./notes.md 整理成知识卡片。
```

## 输入输出示例

### 输入

```text
请用 $make-knowledge-cards 整理下面这段读书笔记。

直接引用的句子要加引号，方便回看时分清作者的原话和自己的表述。
换句话说，摘抄原句时别忘了标上引号。
每条摘录还要记下出处，方便以后查找原文。比如，摘录纸质书时可以在旁边写上书名和页码。
```

### 输出

前两句表达同一个要点，合并后共生成两张卡。

```markdown
### 1. 标记直接引用

- **核心知识**：做读书笔记时，直接引用的句子要加引号。
- **简明解释**：回看笔记时，引号能帮你分清作者的原话和自己的表述。
- **自测问题**：给摘抄的原句加引号有什么用？

### 2. 记录摘录出处

- **核心知识**：每条摘录都要注明出处。
- **简明解释**：记录出处方便日后找到原文。
- **例子**：摘录纸质书时，在摘录旁写上书名和页码。
```
