# Academic Writing Throughline | 论文主线

**A reader-centered writing skill for cognitive neuroscience and psychology: from question to evidence to conclusion.**

以北京大学易莉老师《[学术写作原来是这样：语言、逻辑和结构的全面提升](https://ebooks.cmpbook.com/detail?id=26499)》的写作理念为核心，面向认知神经科学与心理学研究（包括计算认知科学、神经网络建模及认知相关 AI）的学术论文、学位论文、研究报告和科研申请的 Agent Skill。以该书关于读者、精准表达、论证逻辑和全文结构的写作方法为特色，把写作原则转化为可执行的编辑诊断。本项目独立开发，并非原著的官方配套工具。

Inspired by Yi Li (易莉)'s *Thinking Straight About Academic Writing: Language, Logic, and Organization*, this skill supports academic drafting, editing, restructuring, and review in cognitive neuroscience and psychology, including computational cognitive science, neural network modeling, and cognitively motivated AI. It translates reader-centered writing, precision, logical reasoning, and manuscript organization into practical editorial diagnostics, with clear separation between publishable prose and author notes. This is an independent project, not an official companion to the book.

> 特色：让读者把精力用于理解科学问题，而不是猜测作者的意思。 | Help readers focus on the science, not deciphering the prose.

## Install the skill | 安装 Skill

This repository follows the [Agent Skills specification](https://agentskills.io/specification). The skill requires no scripts, API keys, or additional runtime; install the entire directory, including both prompt files.

For supported tools, using the Skills CLI:

```bash
npx skills add yuling-wu/academic-writing-throughline --skill academic-writing-throughline
```

Or install manually:

```bash
# Codex (user scope)
git clone https://github.com/yuling-wu/academic-writing-throughline.git ~/.agents/skills/academic-writing-throughline

# Claude Code (user scope)
git clone https://github.com/yuling-wu/academic-writing-throughline.git ~/.claude/skills/academic-writing-throughline
```

Use `$academic-writing-throughline` in Codex or `/academic-writing-throughline` in Claude Code to explicitly invoke the skill. Other compatible agents can discover [SKILL.md](SKILL.md) according to their own installation conventions.

## Get the prompt | 获取 Prompt

- [简体中文全文](PROMPT.zh-CN.md)
- [English version](PROMPT.en.md)

## How to use | 使用方式

If you use ordinary chat or prefer to work without installing a skill, copy either prompt into your AI assistant or project instructions, then provide the discipline, intended venue, text or research materials, and desired task. The prompt works for drafting, local polishing, structural revision, and review. It is not a substitute for domain expertise or source verification.

不安装 Skill 时，也可以直接复制任一版本至 AI 助手或项目指令中，再提供目标读者、期刊或文体、原文及本轮任务。

### Example | 示例

```text
Task: Revise a cognitive neuroscience Results section for clarity and claim–evidence alignment.
Target venue: [venue]
Materials: [manuscript, relevant figures and verified results]
Scope: Preserve the scientific claims, numbers, notation and citations.
Return the revised prose and necessary author notes.
```

## What makes it different | 核心方法

**Throughline / 论证主线** — Ask what each passage enables a reader to conclude and whether the evidence supports it. Read topic sentences and figure titles to recover the argument before polishing individual sentences.

**Precision / 精准比较** — Identify the comparator, metric, direction, conditions, and quantitative evidence. Resolve ambiguous terms against the source; never guess a missing scientific fact.

**Inference / 逻辑检验** — Validate the premise behind each consequential inference. Distinguish competing explanations where warranted and make the actual purpose of successive experiments clear.

### Example | 改写示例

*Illustrative invented result / 以下结果仅用于演示：* Neural activity from a recorded population predicts the upcoming choice above chance on held-out trials; no perturbation or behavioral mediation analysis was performed.

**Before:** This neural population drives choice formation.

**Revised:** The upcoming choice could be decoded from the population's activity above chance on held-out trials.

**Author note:** Decoding shows that information about the upcoming choice is available to the decoder; it does not by itself establish that this population causally drives choice.

**原文：** 这一神经群体驱动了选择的形成。

**改写：** 在留出的试次上，从该神经群体的活动中解码即将作出的选择，其表现高于随机水平。

**作者批注：** 解码结果表明神经活动包含可用于预测选择的信息，但不能单独证明该神经群体对选择形成具有因果作用。

## Disciplinary focus | 学科特色

- **Cognitive constructs and tasks / 心理构念与任务：** distinguish theoretical constructs from task manipulations and measured outcomes.
- **Behavior and brain / 行为与神经：** distinguish behavioral evidence, neural correlates, decoding and causal interventions; avoid assigning cognitive functions on neural activity alone.
- **Computational models / 计算建模：** separate task performance, representational similarity, and model-internal mechanisms from claims about biological cognition.
- **Research integrity / 研究规范：** report independent units, nested observations, effects and uncertainty; distinguish confirmatory analyses from exploration.

## Design principles | 设计原则

- Reader-centered organization, reverse outlining, and coherent paragraphs.
- Traceable claims, consistent quantitative reporting, and calibrated uncertainty.
- Natural disciplinary prose, not mechanical templates or AI-detection evasion.
- Separate publication-ready prose from editorial notes, without hiding limitations.
- Human authors retain responsibility for verification, disclosure, and publication.

## References & further reading | 参考资料

- 易莉，《学术写作原来是这样：语言、逻辑和结构的全面提升》（ISBN 978-7-111-66929-6；尤其参照第 3–4、6–10 章）： [公开章节选读](https://openmindclub.blog.caixin.com/archives/240458) · [心理学论文写作课程](https://www.chinesemooc.org/web/course_detail.php?courseid=5054)
- George D. Gopen and Judith A. Swan (1990), [The Science of Scientific Writing](https://www.cs.tufts.edu/comp/150FP/archive/george-gopen/sci.html).
- Kristin Sainani, [Writing in the Sciences](https://www.coursera.org/learn/sciwrite).
- Brett Mensh and Konrad Kording (2017), [Ten simple rules for structuring papers](https://doi.org/10.1371/journal.pcbi.1005619).
- George M. Whitesides (2004), [Whitesides' Group: Writing a Paper](https://doi.org/10.1002/adma.200400767).
- [APA Journal Article Reporting Standards (JARS)](https://apastyle.apa.org/jars), [ARRIVE 2.0](https://arriveguidelines.org/arrive-guidelines), and [OHBM COBIDAS MRI reporting guidance](https://www.nature.com/articles/nn.4500) — discipline-specific reporting resources, as applicable.
- [Research-Paper-Writing-Skills](https://github.com/Master-cai/Research-Paper-Writing-Skills), adapted from Peng Sida's public research notes.
- [Scientific Agent Skills](https://github.com/K-Dense-AI/scientific-agent-skills).
- [sciwrite](https://github.com/labarba/sciwrite).
- [academic-writing-skill](https://github.com/felixschrimpff/academic-writing-skill).
- [academic-research-skills](https://github.com/Imbad0202/academic-research-skills).

## Contributions

Suggestions for improved clarity, scientific accuracy, or discipline-specific adaptations are welcome.
