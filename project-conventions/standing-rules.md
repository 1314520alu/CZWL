# 采集配电板 — 站立约定（三实例共用）

## 工程
- 立创专业版工程 uuid：`6da524679fbc41c685e564b532f739e3`
- 原理图 uuid：`d45d27ef2ca8b379`
- MCU：STM32F427ZGT6
- 输入：18–36 V；PCB 未开始时只改原理图

## 电气硬约束
- `24V_A` 与 `24V_B` 不得短接
- `GND_ISO` 与 `GND_IN` 不得混接
- 隔离 CAN/485 的总线地不得短到 `GND_ISO` / `GND_IN`
- 屏蔽在板内不互短、不接到上述两地

## 改图纪律
- **未得老板明确允许不要保存**（不调用 `eda.sch_Document.save()` / 慎用 `openProject`）
- 优先走线直连，不要用网络标签凑合
- 对照手册改电路，并学习老板画法
- **同一份立创工程不能同时在 Windows 和 Mac 上打开**
- 未点名不要乱动第 3 / 7 / 9 / 11 页等（以当时老板指令为准）
- 离散驱动 U20–U29：TLP2310，续流按 U24（阴极接 DOx、阳极接 GND_IN）；PWM U30–U32 未要求前保持 TLP2361
- 手头有大量 TPS54560 时，输入电压合适优先用该料

## 改完门禁
- 用几何网表核对连通（见 `skills/easyeda-netlist-verify`），不信画布或裸 API success
- 质量门禁见 `skills/lceda-schematic-quality`
