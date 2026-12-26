# 自动化测试指南

[返回项目首页](../README.md) · [EditMode](../Assets/LearnHearthstone/Tests/EditMode) · [PlayMode](../Assets/LearnHearthstone/Tests/PlayMode)

## 在 Unity 中运行

打开工程并等脚本编译完成，从菜单进入 **Window → General → Test Runner**。项目的 [Packages/manifest.json](../Packages/manifest.json) 指定了 Unity Test Framework 1.6.0。

| 模式 | 在 Test Runner 中搜索 | 检查内容 |
| --- | --- | --- |
| EditMode | `PlayerChoiceBlockingTests` | 未完成选择时，推进回合或直接战斗会怎样 |
| EditMode | `MatchServiceTests` | 初始金币、商店等级、回合推进和购买规则 |
| PlayMode | `TimewarpedTavernInputTests` | 满手牌购买、点击遮挡、弹窗退出和商店恢复 |

切换到对应标签，选中测试类并运行所选用例。修改交互逻辑后，先复测涉及的用例，再移除筛选条件，分别运行两组测试。两次运行请分别保存结果，记录提交版本、执行模式和测试范围。

## 场景一 · 满手牌时购买，再点击被遮挡的卡牌

[查看 PlayMode 用例](../Assets/LearnHearthstone/Tests/PlayMode/Timewarped/TimewarpedTavernInputTests.cs#L21)

这个场景允许手牌临时扩容。只检查购买成功，可能漏掉多次扣费或点击穿透。

| 操作 | 观察点 |
| --- | --- |
| 完成饰品选择，进入特殊酒馆 | 待选状态清空，酒馆窗口打开 |
| 记录余额和同名卡数量，点击购买 | 商品标记为已购买，余额扣除一次费用，同名卡增加一张，手牌临时扩至 11 张 |
| 把底层卡牌中心转换为屏幕坐标，向该位置发送点击 | 手牌仍为 11 张，窗口仍然打开 |
| 退出特殊酒馆 | 普通商店和卡池的状态摘要分别与进入前一致 |

[购买断言](../Assets/LearnHearthstone/Tests/PlayMode/Timewarped/TimewarpedTavernInputTests.cs#L131-L135) · [坐标点击与状态恢复](../Assets/LearnHearthstone/Tests/PlayMode/Timewarped/TimewarpedTavernInputTests.cs#L137-L155)

## 场景二 · 未完成选择时尝试推进回合

- **界面输入**　[TimewarpedTavernInputTests](../Assets/LearnHearthstone/Tests/PlayMode/Timewarped/TimewarpedTavernInputTests.cs#L187) 在窗口打开时点击下一回合按钮所在位置。回合号应保持不变，按钮应不可交互。退出后重新检查能否推进回合。
- **命令处理**　[PlayerChoiceBlockingTests](../Assets/LearnHearthstone/Tests/EditMode/Match/PlayerChoiceBlockingTests.cs) 在发现卡牌的选择尚未完成时发送推进命令。期望抛出异常，保留原回合号及同一个待选对象。

这两组用例的前置状态不同。定位失败时，先确认具体等待的是哪一种选择，再检查输入命中对象和 [MatchService](../Assets/LearnHearthstone/Runtime/Application/Services/MatchService.cs) 的命令处理结果。

## 如何记录一次复测

保留首次失败的 XML 和日志，用完整测试名找到失败断言。单独复测后，再用相同版本和筛选范围重跑原测试组。若只有整组运行时超时，记录前序用例、编辑器状态和超时阈值，单独通过不能证明整组故障已解决。

| 记录项 | 建议填写 |
| --- | --- |
| 环境 | 提交号、编辑器版本、测试模式、筛选条件 |
| 首次失败 | 完整用例名、预期值、实际值、异常堆栈 |
| 单独复测 | 是否重启编辑器、耗时、结果 |
| 整组回归 | 通过、失败、跳过数量，报告位置 |

[历史稳定性报告](AlphaStabilizationTestReport.md)和[卡池版本问题记录](CardPoolVersionControlBugHuntReport.md)描述各自的测试版本。当前结果以本次运行的报告为准。
