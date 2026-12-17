# 论文选题与实验复盘

[AMR Agentic Lab](../README.md) · [故障恢复](../experiments/F01_READINESS.md) · [调试与标定](../commissioning/README.md) · [Cadenza Pianist](https://github.com/Jeffaaay/cadenza-pianist)

2026-12-17 更新。两条研究线共用一个问题。**同一种异常可能有不同原因，最少需要再观察什么，才能决定下一步改哪里？** 这里记录选题依据、反例和下一轮判据。各平台的实现、数据和结论分别保留。

<a id="amr"></a>
## AMR 研究候选 · 12 月 14 日

| 问题 | 最小对照 | 什么结果会改变决定 |
|---|---|---|
| 日常路线里，何时应更新轮式里程计标定？ | 比较保留原参数、固定比例、按转弯信息量更新，以及检查多段一致性后更新 | 用未参与调参的下一趟评估。若简单方法同样有效，保留简单方法。记录更新后反而变差的比例 |
| 轮速与 IMU 只冲突一秒，还能判断哪一路错了吗？ | 构造首秒读数差相同、来源不同的成对情况，分开测试持续与短暂异常。另测时间偏移能否掩盖异常 | 相同误报率和归因覆盖率下比较漏检与错误归因。缺少独立证据时允许回答“未知” |
| IMU 短时缺测，备用轮速还能信多久？ | 只用缺口开始前的观测，比较固定时长、单时间窗和多个时间尺度的预警 | 同一复核预算下比较提前量、漏检和可用覆盖率。移动切窗起点后复测。事后检出单独计分 |

**下一次复验**　按整趟运行划分开发与评估，保留独立参考。严格区分人工注入和自然发生的异常。若完好的第三路参考已能直接解决归因，优先测试参考退化时的边界。没有独立运行时只作探索。这里没有发布车辆日志或实车性能结论。

<a id="two-probe"></a>
## 已定论文题目 · 12 月 15 日

**机器人弹晚了，该提前发令、挪手，还是重新标定？**

研究双臂接触任务中的两次主动试探与时空联合校准。左右中指先同时试按，再换一种按法。用起音和松键时刻联合估计双腕位置与左右手发令提前量，修正一次后连续弹三拍六音和弦。

**为什么值得试**　左手同样晚 48 ms，统一提前发令后，延迟组最差一拍的六音间隔为 7 ms，琴位偏移组仍达 218 ms。两组首个读数看起来一样，适合的修法却不同。

**目前证据只来自 Cadenza 的同一套仿真。** 预定主比较中，两种按法各一次通过 156/160 组，只按一次 B 通过 134/160 组。同样试两次，重复 B 通过 135/160 组。换按法仍有两组把单 B 能通过的情况改坏。重复 B 使用同一确定性动作和两份测时噪声，尚未验证实物的机械重复性。

**下轮判据**　先检查正常动作本身是否达标，再改变回弹、控制器和乐句。把重新标定、复位、移动与试按都计入总时间，比较首遍通过率和原本能过却被改坏的比例。若直接试弹目标段效果相同且更省时，放弃节约时间的主张。自动判断旧标定何时失效仍待验证。

[方法和对照](https://github.com/Jeffaaay/cadenza-pianist/blob/58c668785e42e8803f6be86304f516adeb97c0a5/experiments/two-probe-calibration/README.md) · [8 个实验教训与反例](https://github.com/Jeffaaay/cadenza-pianist/blob/58c668785e42e8803f6be86304f516adeb97c0a5/experiments/two-probe-calibration/LESSONS.md) · [逐组评分](https://github.com/Jeffaaay/cadenza-pianist/blob/58c668785e42e8803f6be86304f516adeb97c0a5/experiments/two-probe-calibration/scores.csv) · [版本和种子](https://github.com/Jeffaaay/cadenza-pianist/blob/58c668785e42e8803f6be86304f516adeb97c0a5/experiments/two-probe-calibration/record.json) · [复核程序](https://github.com/Jeffaaay/cadenza-pianist/blob/58c668785e42e8803f6be86304f516adeb97c0a5/experiments/two-probe-calibration/audit.py)

## 两个仓库如何分工

- **AMR Agentic Lab** 保留选题决策、AMR 实验协议与评估方法。[仓库合并记录](CONSOLIDATION.md) 说明了故障恢复和调试研究的来源。
- **Cadenza Pianist** 维护人形机器人、OpenArm 与灵巧手的实现和双手仿真证据。上面的链接固定到本轮研究版本。跨平台的启发可以复用，各自的样本数与实验结果分开统计。
