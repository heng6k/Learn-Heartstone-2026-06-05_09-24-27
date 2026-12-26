# LearnHearthstone · 酒馆模拟器

用 Unity 和 C# 开发的单人对战训练工具。可以调整卡池、配置对手、尝试不同的购买和站位决策，再通过战斗日志查看结果。

[本地运行](#本地运行) · [自动化测试指南](Docs/Testing.md) · [对局逻辑](Assets/LearnHearthstone/Runtime/Application/Services/MatchService.cs) · [项目范围](PROJECT_SCOPE.md)

## 一个场景，两层验证

玩家还在弹窗里选择卡牌时，如果点击弹窗下方的按钮，会不会提前进入下一回合？

| 层次 | 验证方式 | 代码 |
| --- | --- | --- |
| 交互层 · PlayMode | 在弹窗打开时向下一回合按钮所在位置发送点击，检查按钮状态、回合数和弹窗状态。关闭弹窗后再检查阻塞原因。 | [点击与退出](Assets/LearnHearthstone/Tests/PlayMode/Timewarped/TimewarpedTavernInputTests.cs#L187) |
| 规则层 · EditMode | 构造尚未完成的选择，直接发送推进回合的命令。检查异常、当前回合和等待选择的数据是否符合预期。 | [待选状态保护](Assets/LearnHearthstone/Tests/EditMode/Match/PlayerChoiceBlockingTests.cs) |

两个测试分别覆盖输入事件和业务规则。还可以查看[满手牌购买与弹窗遮挡](Assets/LearnHearthstone/Tests/PlayMode/Timewarped/TimewarpedTavernInputTests.cs#L109-L155)，了解如何检查购买数量、资源扣减和退出后的商店状态。

## 本地运行

### 浏览器预览

仓库附带一份 [WebGL 构建](WebDeploy)。在仓库根目录运行以下命令，需要 Python 3。

```sh
python Tools/WebGL/serve_webgl.py WebDeploy --port 8000
```

打开 <http://127.0.0.1:8000/>。本地服务器会为 Brotli 压缩资源设置响应头。按 `Ctrl+C` 停止服务。预览使用仓库中的构建快照，改动 C# 后请在 Unity 中运行或重新构建。

### Unity 编辑器

1. 在 Unity Hub 中打开仓库根目录，使用 [Unity 6000.4.10f1](ProjectSettings/ProjectVersion.txt)，等待依赖解析和资源导入完成。
2. 打开 [SampleScene](Assets/Scenes/SampleScene.unity)，点击 Play。
3. 进入单人训练，选择卡池，完成一次购买、调整站位并推进回合。可对照[示例场景](Release/v0.1.0-alpha/SCENARIOS_示例场景.md)查看操作流程。

## 代码导航

| 目录 | 内容 |
| --- | --- |
| [Domain](Assets/LearnHearthstone/Runtime/Domain) | 对局状态、规则和领域对象 |
| [Application](Assets/LearnHearthstone/Runtime/Application) | 命令处理和对局流程 |
| [Presentation](Assets/LearnHearthstone/Runtime/Presentation) | 界面展示和交互 |
| [Tests](Assets/LearnHearthstone/Tests) | EditMode 规则测试与 PlayMode 交互测试 |
| [Tools/WebGL](Tools/WebGL) | 本地预览服务器 |

## 范围与反馈

这是非官方的单人训练项目。双人模式不在项目范围内，部分英雄、伙伴和复杂效果仍有简化，个别图片可能缺失。历史版本说明见[已知问题](Release/v0.1.0-alpha/KNOWN_ISSUES_已知问题.md)和[稳定性测试记录](Docs/AlphaStabilizationTestReport.md)。

反馈问题时请注明版本、卡池、初始局面、操作顺序、预期和实际结果。附上可复现的最短步骤和相关日志，分享前请移除个人信息。
