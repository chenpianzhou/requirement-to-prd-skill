# 需求转 PRD · Claude Skill

> 让 AI 写 PRD，但不许它瞎编。
>
> A Claude Code skill that turns a one-line product idea into a structured, review-ready PRD — and refuses to make things up.

把一句话的产品想法、老板的灵感、会议纪要或用户反馈，写成一份在评审会上不会被研发、测试、设计当场问倒的 PRD。

直接让 AI 生成 PRD 的最大问题是：它会脑补。给你一份看着很完整、其实全是臆想的文档，把假设当成共识带进开发。这个 skill 的核心原则就一条——**不许凭空编**。信息不足先问你关键问题，所有推断都标 `[假设]` 让你确认。

## 里面有什么

```
requirement-to-prd/
├── SKILL.md                        # 五步工作流 + 不许瞎编原则 + 红线清单
└── references/
    ├── prd-template.md             # 10 节 PRD 骨架
    └── clarifying-questions.md     # 按 6 维度的澄清问题库
```

**五步工作流**：

1. **判断信息够不够** —— 几乎总是不够，别急着动笔
2. **澄清** —— 一次性问完最关键的 3–6 个问题，不挤牙膏
3. **一句话定位先对齐** —— "让谁，在什么场景，能做什么，获得什么价值"，写不出就停
4. **产出 PRD** —— 按模板，每节有真实内容
5. **自检** —— 异常流、边界、空状态、权限、埋点、非目标、假设标注，逐项过

这些自检项，正是评审会上最容易被问倒的地方。

## 安装

**Claude Code（个人 skill，全局可用）：**

```bash
git clone https://github.com/chenpianzhou/requirement-to-prd-skill.git
cp -r requirement-to-prd-skill/requirement-to-prd ~/.claude/skills/
```

**或者只装到某个项目里：**

```bash
cp -r requirement-to-prd-skill/requirement-to-prd your-project/.claude/skills/
```

重启 Claude Code 或开新会话即生效。

## 用法

直接说：

- "帮我把这个需求写成 PRD"
- "出一份产品需求文档"
- 或者直接丢一段粗糙的想法 / 会议纪要给它

它会先逼你把信息补齐、把定位说清，再动笔。所有它推断出来的内容都会标 `[假设]`，并在文末汇总成"待确认问题"清单——你一眼就知道哪些是事实、哪些还需要拍板。

## 和其他工具的衔接

- 想知道这个需求**该不该做**？先用 [zhangxiaolong-skill](https://github.com/chenpianzhou/zhangxiaolong-skill) 用张小龙的产品观拷问方向。
- PRD 写好要**喂给 AI 去实现**？再用 `prd-to-ai-friendly` 转成带流程图和接口定义的 AI 友好格式。

一条龙：评方向 → 写 PRD → 转 AI 可读 → 开发。

## 声明

用张小龙的话说：我所说的都是错的。这个 skill 生成的 PRD 也只是初稿，最终要靠你和团队拍板。

## License

[MIT](LICENSE)
