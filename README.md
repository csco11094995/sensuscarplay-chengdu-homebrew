# SensusCarPlay · Homebrew 源（沃尔沃 SPA Sensus IHU 3.2）

自用的 CarPlay 接收端，界面整套套用 Lysview 外观。**只自己用，不售卖。**

- PackageID：`0x000000E9`（车机里的身份，卸载/升级都按它认）
- 当前版本：`1.0.27-beta`，Manifest `81`（versionCode 81，1,035,723 字节）
- 适用：2019 款沃尔沃 S90 智逸（SPA，IHU 3.2）
- 与 Lysview（`0x000000B9`）互不冲突，可同时安装
- 与 CarPlay Full（`0x000000DB`）是同一层接收端，两者会抢同一个 iPhone，建议二选一

## 用 Homebrew 源安装

在车机 Homebrew → 源地址填本仓库 `spappstore.json` 的 raw 地址。短名仓库（推荐，输入更省事）：

```
https://raw.githubusercontent.com/csco11094995/scp/main/spappstore.json
```

长名仓库同内容镜像（`sensuscarplay-chengdu-homebrew`），二选一即可，别两个都加。

添加后列表里会出现 SensusCarPlay，点安装即可。索引指向 `packages/` 下的相对路径，下载走同仓库的 raw 地址。

## 手动安装

下载本仓库 `packages/0x000000E9-1.0.27-beta.zip`，放到 U 盘（FAT32）任意目录，用 Homebrew 的本地安装功能选择该 zip。

## 这一版包含什么

| 项 | 说明 |
|---|---|
| 界面 | 浅底白卡 + 28 圆角，底部黑药丸四页签：通用 / 驾驶屏 / 诊断 / 车况，全中文 |
| 主题色 | 设置→通用→主题颜色：白 / 黑 / 蓝，改了立刻生效，且**重启后保留**（写 `data\ui.ini`） |
| 数字字体 | 全局 DSEG7 Classic Bold 液晶段码字，随包附带字体与 OFL 授权；注册失败只退系统字体，不会黑屏 |
| 首页四卡 | 剩余续航 / 车况 / 当前油耗 / 轮胎状态，两列栅格 16 px 间距 + 1 px 描边 |
| 车门提醒 | 顶部 iOS 式磨玻璃横幅（76 px 高，不压标题栏与设置入口）。默认橙色告警，区分车门 / 尾门 / 多门；**昼夜跟车机信号 `carSays[37]`（0 白天 / 1 夜间），无信号才退回本地时钟** |
| 车况数据 | 续航、平均/瞬时油耗、平均车速、车门车窗、四轮胎压告警，来自车机 `QtVictoriaIF` 的 `QVICIFCarSignal` |
| 日志导出 | 断开/导出时写 `U盘\SensusCarPlay\`（view.log、odbiornik.txt、bluetooth.txt、names.txt 等） |

## 已知边界

- 车况数值依赖 `QVICIF_CarSignal_Info` 的字段偏移，是按 Lysview 的读法反推的；如果换车/换固件后数值异常，先看设置→诊断页的原始数字。
- 倒车影像结束后恢复速度受原车逻辑限制，本版只做了保守恢复（`command 43`）。
- 车机日夜信号若一直不更新，横幅将停留在进车时的昼夜状态；此时可临时用本地时钟兜底（断开车辆数据即切回时钟）。
- 开机自启（实验功能）默认关闭；开着时它会以常驻服务形式先接手机，和 `0x000000DB` 同时存在时容易互相打架。

## 授权

程序基于 LIVI（Lasse Heitgres），GPL-3.0，附带 `LICENSE*` / `NOTICE.txt`；DSEG7 字体为 OFL 1.1（`qml/fonts/DSEG-LICENSE.txt`）。无担保，刷机风险自担。
