# 人物蒸馏 · 全品类中文编剧

一个可以在 Codex 中调用的中文 Skill。从访谈、作品和案例里提炼人物如何做决定，也能把这些方法用于写剧本、设计冲突和改稿。

> 试试这句  
> $persona-distill 写一集 60 秒家庭短剧。姥姥第一次拒绝周三接孩子。母女两人，一张餐桌，不靠生病制造眼泪。

[读《周三不行》及另外三个示例](references/scenes.md) · [查看八项审稿方法](references/writing.md) · [查看题材选择](references/genres.md)

## 安装

在 Codex 中发送以下请求。

```text
请用 skill-installer 从 https://github.com/ZHIXIAO-XJY/persona-distill 安装仓库根目录的技能，名称为 persona-distill。
```

也可以手动下载 [ZIP](https://github.com/ZHIXIAO-XJY/persona-distill/archive/refs/heads/main.zip)，把解压后的目录改名为 `persona-distill`，放入 `~/.codex/skills/`。如已设置 `CODEX_HOME`，则放入该目录下的 `skills/`。确认文件位于 `persona-distill/SKILL.md`，已有同名技能时先备份。新开对话输入 `$persona-distill` 调用。

## 三种用法

| 想做什么 | 可直接发送的请求 |
| --- | --- |
| 提炼人物思维 | $persona-distill 根据这两篇访谈提炼导演选角的判断标准，区分原文依据和推测，用第三篇采访验证。 |
| 写原创故事 | $persona-distill 写一部六集悬疑漫剧的大纲。第一集出现的物件要在第六集回收，列出每一集谁知道真相。 |
| 审稿 | $persona-distill 找出这段剧本最容易让人划走的三处，保留人物、场景和结局，给出改后片段。 |

编剧模式按题材组合 [七位创作者的公开案例](references/creators.md)，检查受众心理、题材选择、开场、情绪回报、人物矛盾、伏笔、对白和观众反馈。创作推演不代表相关人士本人意见，模拟审稿不能替代真实观众测试。

人物模式可查本地女娲目录。扩展目录和外部人物资料需要联网。只使用有权处理的材料，提交前请隐去私人信息。

## 来源与许可

本项目新增内容采用 [MIT 许可](LICENSE)。下列资料保留各自的来源和许可。

- [花叔的女娲](https://github.com/alchaincyf/nuwa-skill/tree/855bb9dae7b23c11fc2ccbfe616ec0ca78c06efa) 提供诊断、采集、提炼、模板、验证和特殊情况六份参考文档。见 [原 MIT 许可](references/LICENSE)。
- [Awesome Nuwa](https://github.com/nuwa-skills/awesome-nuwa/tree/ffa49b1f169c830b210d0ecaf773c7e3f75c79f0) 提供 [人物目录快照](references/awesome-nuwa.md)。见 [原 MIT 许可](references/awesome-nuwa-LICENSE)。
- [Awesome Persona Skills](https://github.com/tmstack/awesome-persona-skills) 仅提供在线检索入口。外链项目和采访材料适用各自条款。
