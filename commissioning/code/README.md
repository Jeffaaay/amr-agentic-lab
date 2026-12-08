# P2 baseline code — AMR PCB commissioning

这是当前 MCU 控制参数、运动模型和主机回归的源码基准。
论文用的参数搜索、物理检查器和真实制动测量尚未完成。

| 研究入口 | 文件（均相对 `../../code/baseline/amr_pcb/`） | 用途 |
| --- | --- | --- |
| 配置与控制周期 | `Core/Inc/app_config.h`, `wheel_pdo_profile.h` | 25 ms 控制周期、阈值、配置来源 |
| 运动模型 | `Core/Src/motion_control.c`, `drive_target.c` | 几何换算、目标、斜率限制 |
| 控制与观测 | `Core/Src/drive_control.c`, `odom.c`, `drive_diag.c` | PI、速度反馈、诊断 |
| 参数改变的回归 | `tests/host/test_drive_retarget.c`, `test_drive_rpdo.c` | 目标变化与 RPDO 发送行为 |

配置里的加/减速度只是代码输入，不能填写为实测制动减速度。
原有平台模板、600/1000 kg 载荷待验证状态和测量协议继续有效。

## Shared source and checks

The firmware and runners are maintained once in [the root code directory](../../code/README.md). Run its commands from the repository root. The two original code snapshots were identical apart from this research guide.
