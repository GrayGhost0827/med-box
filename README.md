# 药盒 · MedBox

> **给爸妈的用药小管家**：今天吃什么药、吃没吃、还剩多少，一眼看清。

早上七点半，妈妈对着茶几上四五个药瓶发愣：降压药吃过了吗？钙片还剩几片？晚上那顿他汀是不是忘了？子女在电话这头也说不清。药盒把「早 / 中 / 晚 / 睡前」四顿药排成一张清单，点一下「已服」就自动扣库存、算还能吃几天、记进依从率；复诊前还能导出一份含三张表的 Excel 报告带给医生。

![今日用药：时段清单、进度环与低库存提醒](screenshots/01-today.png)

`Android 8.0+` · `离线可用` · `不申请网络权限` · `零第三方依赖` · `APK 约 91 KB` · `v1.0`

---

## 一眼看懂

### 原来有多麻烦

- **记不清吃没吃**：四种药、一天六顿，老人靠脑子记、子女靠电话问；漏了一顿，往往到下一次量血压才发现。
- **不知道还剩多少**：药瓶里还剩几片、够吃到哪天，全凭感觉；等到断药才想起来去药店，血压已经断了档。
- **复诊说不清楚**：医生问「最近按时吃药吗」，只能答「差不多吧」；纸质记录容易丢，手机备忘录又懒得翻。

### 它怎么解决

1. **一张今天的清单** → 早、中、晚、睡前四段，每项就两个动作：「已服」或「跳过」；到点没打卡会标成「已超时」。
2. **点一下自动算账** → 打卡同时扣库存、算「约剩 N 天」；剩余天数低于或等于阈值（默认 3 天）就在首页提醒补货。
3. **记录和报告都自动长出来** → 每次打卡留下记录，近 7 天 / 近 30 天依从率自动汇总；复诊前一键导出含三张表的 Excel 报告。

演示数据里有 4 种药、今天 6 项，并**故意留 1 项超时未服**（截图里是睡前那次），低库存预警落在只剩 3 天的氨氯地平上——打开就能看到真实使用中的样子。

### 界面一览

| 画面 | 说明 |
| --- | --- |
| ![今日](screenshots/01-today.png) | **今日**：5/6 已服，1 项待服 · 1 项已超时；下方是低库存提醒与分时段清单 |
| ![药品](screenshots/02-meds.png) | **药品与计划**：每种药的剂量、时段、剩余量、约剩天数与库存进度条 |
| ![记录](screenshots/03-records.png) | **记录**：近 7 天 93%（已服 39 / 应服 42）、7 天柱状趋势与每日记录 |
| ![添加药品](screenshots/04-add-sheet.png) | **添加药品**：药品信息 + 用药计划在一张表单里，宽屏多列排布 |
| ![就诊报告](screenshots/05-report-sheet.png) | **就诊报告预览**：3 个工作表、行数预览，确认后再导出 xlsx |

### 30 秒上手

1. 安装 APK → 打开 → 点「载入示例数据」先逛一圈（空数据时才写入，不会覆盖你已有的记录）。
2. 在「今日」点一项的「已服」；点错了就点「撤销」，库存会原样回补。
3. 到「药品」点「＋ 添加药品」，填药名、每次剂量、时段、当前库存即可；点卡片可补货、改剂量或删除。
4. 在「设置」里改用药人称呼、四个时段、开/关提醒、切换大字模式，以及备份 / 恢复 / 清空数据。

### 功能清单

- **今日打卡**：四时段清单、已服 / 跳过 / 撤销、超时提示、低库存卡片、进度环与进度条。
- **药品与计划**：一个药一个计划；支持片 / 粒 / 袋 / ml、0.5 片这类小数剂量、起止日期、餐前 / 餐后 / 随餐 / 不限、6 种辨识色。
- **库存与补货**：打卡扣库存、撤销精确回补、库存不足扣到 0 不出负数；剩余天数与低库存预警自动计算。
- **记录与补记**：近 7 天 / 近 30 天依从率、7 天趋势、每日明细；过去的日子可以补记已服或标记跳过。
- **就诊报告**：导出一份三工作表 xlsx（用药清单 / 服药记录 / 依从率），也能复制纯文字清单发微信。
- **提醒**：本地通知，按四个时段提醒；不联网、无推送、不需要精确闹钟权限。
- **适老设计**：大字模式 1.2×、宽屏两栏 / 手机单列、空状态有引导、删除与覆盖都有二次确认。
- **数据与隐私**：所有数据只存在本机；支持 JSON 备份 / 恢复与 Excel 导出。

### 下载安装

- 下载 [`releases/MedBox-v1.0.apk`](releases/MedBox-v1.0.apk)（90,666 字节，约 91 KB，Android 8.0+）
- 发布签名：release 证书 `CN=GrayGhost Portfolio`（RSA 4096，SHA-256 `0805ae3e75bdb62452253a5537e5527425fed13a42b0b770a80ba95f996e863c`）；校验方式与证书详情见 [`docs/测试报告.md`](docs/测试报告.md)。
- 镜像：[AtomGit · GrayGhost/med-box](https://atomgit.com/GrayGhost/med-box)（GitHub 为主仓库，内容同步更新）。
- 文件管理器点开安装；首次需允许「安装未知应用」；新版本直接覆盖安装，数据保留；**卸载会清空本地数据**，请先在「设置 → 导出备份」保存 JSON。
- 完整使用说明见 [`docs/使用说明.md`](docs/使用说明.md)。
- 本仓库是作品集项目：包含可安装 APK、截图与技术文档，**不包含完整源码**（关键实现以代码片段形式放在 [`docs/技术实现.md`](docs/技术实现.md)）。

---

## 技术实现

> 这一层写给工程师 / 面试官：为什么这样设计、数据怎么存、核心算法、怎么验证。

### 技术选型与约束

| 决策 | 选择 | 理由 |
| --- | --- | --- |
| 语言 / UI | 纯 Java 8 + 原生 View（无 AndroidX / Material） | 依赖为零，APK 小、启动快；界面全部用代码搭，宽窄屏同一套组件切换排布 |
| 依赖 | 零第三方依赖，APK 90,666 字节 | 不引网络库 / 图片库 / JSON 库；JSON 用系统 `org.json`，xlsx 手写 OOXML |
| 存储 | 本机 JSON（`files/medbox.json`），原子写 + `.bak` 回退 | 无数据库、无账号；单文件易备份、易校验 |
| 权限 | 仅 `POST_NOTIFICATIONS`；无 INTERNET / 存储 / 精确闹钟 | 离线隐私是卖点；导出走 SAF，不申请存储权限 |
| 时间与金额式精度 | `java.time`；数量用千分之一整数（`int`） | minSdk 26 原生支持；避免 `0.1 + 0.2` 的浮点误差 |
| 构建 | aapt2 → javac → d8 → apksigner（脚本可复现） | 不依赖 Gradle，构建产物只有几十 KB |
| 测试 | 纯 JVM 单测 39 个（`core` 零 Android 依赖）+ 真机截图 | 算法边界全部可离线复现；真机验证界面与流程 |

### 架构

```
┌──────────────────────────── MainActivity（纯代码 View）────────────────────────────┐
│ 今日 tab        药品 tab        记录 tab        设置 tab                            │
│ Hero/时段清单   药品卡/编辑表单  依从率/趋势/明细  称呼/时段/提醒/大字/备份/关于     │
└───────────────┬───────────────────────────────┬─────────────────────────────────────┘
                │ 读取/动作/重排提醒              │ SAF 导出/恢复
                ▼                               ▼
        Store（JSON ↔ AppData）          kit：JsonFile / Saf / Notify / Xlsx / Sheet / Ui
                │
                ▼
        core（纯 Java，可 JVM 直测）
        Qty · MedActions · MedRules · Reminders · ReportBuilder · DemoData · Slot
```

- `core/`：领域模型与全部规则——千分之一计量、打卡 / 跳过 / 撤销、依从率、剩余天数、提醒计划、报告行、示例种子。
- `data/Store`：`files/medbox.json` 的宽容读取（坏条目跳过、字段缺失取默认、数值 clamp）、原子写入、备份解析校验。
- `MainActivity`：四个 tab、弹层与所有交互；`Ui.wide(this)`（≥760dp）切两栏。
- `kit/`：可复用工具箱（Ui / Sheet / RingView / JsonFile / Saf / Notify / Xlsx），本 App 未修改共享接口。

### 数据模型

`files/medbox.json`（`version: 1`）——下面是 2026-12-24 由示例数据生成的真实片段；日期与打卡时间随运行当天变化：

```json
{
  "version": 1,
  "profile": "妈妈",
  "slotTimes": {"morning": "08:00", "noon": "12:30", "evening": "18:30", "bed": "21:30"},
  "reminderOn": true,
  "meds": [
    {"id": "m1", "name": "二甲双胍", "spec": "0.5g × 20片", "unit": "片", "stockMilli": 12000, "lowDays": 3, "color": "#2A9D8F", "note": "随餐或餐后吃，别空腹", "planId": "p1"}
  ],
  "plans": [
    {"id": "p1", "medId": "m1", "doseMilli": 1000, "slots": ["morning", "evening"], "meal": "餐后", "startDate": "2026-12-18", "endDate": ""}
  ],
  "intakes": [
    {"id": "i1", "planId": "p1", "date": "2026-12-18", "slot": "morning", "status": "taken", "at": 1766016120000, "doseMilli": 1000, "deltaMilli": 0}
  ]
}
```

- **`stockMilli` / `doseMilli` / `deltaMilli`**：千分之一单位（1 片 = 1000，0.5 片 = 500，10ml = 10000）；展示统一走 `Qty.fmt`。
- **`intakes` 唯一键 `planId|date|slot`**：服务层读取时去重；状态只有 `taken` / `skipped`，`missed` 与 `pending` 是算出来的，不落盘。
- **`doseMilli` 快照**：记录打卡当时的计划剂量；之后改剂量，历史记录与撤销仍按快照 / `deltaMilli` 处理。
- **`startDate` / `endDate` 空串** = 长期；`endDate` 含端点，超过结束日不再计入应服与预警。

### 核心算法

**库存幂等扣减与精确撤销**：`markTaken` 以 `min(库存, 剂量)` 为实际扣减 `deltaMilli`，绝不扣成负数；同一 `planId|date|slot` 重复标记直接返回「已记录」，不重复扣；`taken → skipped` 或撤销时只回补该条记录的 `deltaMilli`。这样即使库存不足时只扣到 0，撤销也不会凭空多出药。

**依从率口径**：`应服 = 已到点的计划项`。过去日期全部算已到；今天只算 `slotTime <= now`；未来不算；恰好到点算已到。`taken` 计入已服；`skipped` 和 `missed` 都计入应服、都不计入已服；应服为 0 显示「—」。近 7 天 / 近 30 天都是含今天往前数 N 天。示例数据下 7 天为 39 / 42 = 93%（跳过 1、漏服 2，其中 1 次是今天故意保留的超时项）。

**剩余天数**：`dailyDose = doseMilli × 有效时段数`；`remainingDays = stockMilli / dailyDose`（向下取整）；剂量或时段无效返回 -1。`remainingDays <= lowDays` 且计划今天仍在生效才预警——已结束或未开始的计划不提示补货。库存 3 片、每日 2 片 → 显示约剩 1 天。

**提醒调度**：只排今天和明天，共 8 个固定 id（`20000 + dayOffset*10 + slotIndex`，即 20000–20003、20010–20013）。每次重排先取消全部旧 id，再为每个时段收集该天生效且尚未打卡的药；今天已过点的时段不排，已全部打卡的时段不排，正文形如「二甲双胍 1片、钙片 2片」。在 `onCreate`、打卡 / 撤销、保存或删除药品、改时段、开关提醒后重排。**用非精确 AlarmManager**：不申请 `SCHEDULE_EXACT_ALARM`，省电模式下可能延迟几分钟，页面下方始终提示「以今日清单为准」。

### 工程细节

- **数据不丢**：`JsonFile` 写临时文件 + fsync + rename，保留 `.bak`；主文件损坏时回退。`Store.fromJson` 对坏条目、重复 id、非法日期 / 时段 / 状态一律跳过或 clamp，绝不让脏数据把 App 弄崩。
- **备份与恢复**：备份 = 同一份 JSON；恢复前完整解析并校验（空文件 / 非 JSON / 非药盒备份 / 版本过新分别报错），确认弹层写明将覆盖多少种药、多少条记录后才替换；恢复前不改动当前数据。
- **xlsx 报告**：手写 OOXML 的三张表——用药清单（8 列）、服药记录（近 30 天逐次，6 列）、依从率（近 30 天每天一行）；冻结首行、绿色表头、列宽与中文内容；`openpyxl 3.1.5` 实测可打开（见测试报告）。
- **SAF 导出**：报告与备份都走系统文件选择器，`onActivityResult` 里处理成功 / 取消 / 失败；不申请存储权限。
- **大字模式**：`Ui.setFontScale(1.2f)` + `recreate()`；`onSaveInstanceState` 保存当前 tab 与「显示更早」状态，重载后停在原页。
- **宽屏 / 窄屏**：≥760dp 两栏（今日时段 2×2、药品卡两列、记录统计与趋势并排、设置双列）；窄屏单列堆叠；内容区最大 1080dp 居中。
- **删除级联**：删药时先确认，再同时移除该药、计划与全部打卡记录，并返回删除条数提示用户。
- **演示入口**：见下节；`demo=true` 只在药品为空时种子，不覆盖真实数据。

### 测试

- JVM 单元测试 **39 个全部通过**（`39 passed, 0 failed`）：Qty 解析/格式化、剩余天数与低库存边界、打卡幂等与撤销、库存不足扣到 0、skipped 与 taken 互转、应服口径（含恰好在点）、7/30 天窗口、示例种子时间感知、提醒 id 与计划、删除级联、表单校验、报告行与 xlsx 结构。
- 构建验证：`com.dsh.medbox` v1.0，minSdk 26 / targetSdk 34；APK 90,666 字节；权限仅 `POST_NOTIFICATIONS`，无 INTERNET；签名校验通过。
- XLSX 校验：真实示例数据生成 6,221 字节报告，`openpyxl` 读出 3 个工作表（4 / 42 / 30 行数据）、冻结 A2、中文表头与内容正确。
- 真机验证：Yan's Pad 2880×1800 横屏拍出 5 张截图，覆盖今日、药品、记录、添加弹层、报告弹层；细节与未覆盖项见 [`docs/测试报告.md`](docs/测试报告.md)。

### 代码片段

> 完整源码未公开；下面摘自 `app/src/com/dsh/medbox/core/MedActions.java` 第 44–78 行（`markTaken` 方法体，方法签名在第 38 行），与仓库内实际代码一致。

```java
        Intake existing = data.findIntake(plan.id, date, slot);
        int stock = Math.max(0, med.stockMilli);
        r.stockBefore = stock;
        if (existing != null && MedRules.TAKEN.equals(existing.status)) {
            r.alreadyTaken = true;
            r.stockAfter = stock;
            return r;
        }
        int dose = Math.max(0, plan.doseMilli);
        int delta = Math.min(stock, dose);
        med.stockMilli = stock - delta;
        if (existing == null) {
            Intake in = new Intake();
            in.id = nextIntakeId(data);
            in.planId = plan.id;
            in.date = com.dsh.kit.core.Dates.ymd(date);
            in.slot = slot;
            in.status = MedRules.TAKEN;
            in.at = nowMillis;
            in.doseMilli = dose;
            in.deltaMilli = delta;
            data.intakes.add(in);
        } else {
            // skipped → taken：这次才真正扣库存
            existing.status = MedRules.TAKEN;
            existing.at = nowMillis;
            existing.doseMilli = dose;
            existing.deltaMilli = delta;
        }
        r.changed = true;
        r.deductedMilli = delta;
        r.insufficient = delta < dose;
        r.stockAfter = med.stockMilli;
        return r;
    }
```

关键点：先查已有记录再决定扣不扣（幂等）；实际扣减取 `min(stock, dose)` 并存进 `deltaMilli`（不足时撤销只回补真实扣减）；`skipped → taken` 走同一段补扣逻辑。

### 项目结构

```
portfolio/repos/med-box/            # 本地完整工程；仓库只公开白名单内容
  app/                              # 不公开：AndroidManifest、res/、src/
    src/com/dsh/kit/...             # 共享工具箱（Ui / Sheet / RingView / JsonFile / Saf / Notify / Xlsx）
    src/com/dsh/medbox/             # MainActivity、data/Store、core/（Qty / MedActions / MedRules / Reminders / ReportBuilder / DemoData）
  test/TestMain.java                # 39 个 JVM 用例（不公开）
  docs/  releases/  screenshots/    # 公开：文档、APK、截图
  README.md  LICENSE  .gitignore    # 公开
  app.properties, screenshot-plan.md, shots.txt, build/   # 本地，不公开
```

### 演示 / 自动化入口

| extra | 作用 |
| --- | --- |
| `demo=true` | 药品为空时载入示例数据（4 药 / 4 计划 / 今日 6 项，按当前时间生成状态）；已有数据不覆盖 |
| `tab=0..3` | 直接打开 今日 / 药品 / 记录 / 设置 |
| `sheet=add` | 首帧后打开「添加药品」弹层 |
| `sheet=report` | 首帧后打开「就诊报告预览」弹层 |
| `sheet=day&date=today\|yesterday\|yyyy-MM-dd` | 打开指定日期的用药明细（补记 / 跳过 / 撤销） |

```sh
am start -n com.dsh.medbox/.MainActivity --ez demo true --ei tab 0
am start -n com.dsh.medbox/.MainActivity --ez demo true --ei tab 2 --es sheet report
```

### 已知限制与 Roadmap

- **提醒依赖系统调度**：非精确闹钟在省电 / 厂商后台限制下可能延迟；只预排今天和明天，且未注册开机广播——设备重启或连着两天没打开 App，后续提醒要等下次打开 App 才会重排。
- **单档案**：只有一位用药人（称呼可改），不支持一个家庭多成员档案。
- **不做用药建议**：没有药物相互作用、禁忌或剂量推荐；只负责记录、提醒与统计，换药停药请遵医嘱。
- **无拍照 / 扫码 / 处方识别**：药品与库存靠手填；没有药盒条码扫描。
- Roadmap：开机后自动重排提醒；多成员档案；每药多次剂量（如早 1 片、晚 2 片）；按周 / 按天间隔用药；CSV 导入。
- 需求澄清、关键决策、迭代与复盘见 [`docs/开发日志.md`](docs/开发日志.md)。

---

## 版本记录

| 版本 | 内容 |
| --- | --- |
| 1.0 | 首发：今日打卡 / 跳过 / 撤销、药品与计划管理、库存扣减与剩余天数、近 7 天与 30 天依从率、每日明细补记、xlsx 就诊报告、JSON 备份恢复、本地提醒、大字模式、示例数据 |

## 常见问题

**提醒为什么不响 / 晚了几分钟？** 本应用用的是非精确本地提醒，不申请精确闹钟权限；省电模式、后台限制或设备重启都可能让它延迟或不响。到点请以「今日」清单为准，设置页可开关提醒、查看通知权限并发送测试通知。
**为什么库存变成 0 了还能打卡？** 允许打卡，但只扣到 0 并提示「库存已不足，记得补货」；该次记录会保存实际扣减量，撤销时精准回补。
**改剂量会影响以前的记录吗？** 不会。历史记录保留打卡当时的剂量快照，新剂量只影响之后的打卡。
**数据存在哪？卸载会丢吗？** 本机 App 私有目录 `files/medbox.json`，不联网、不上传；卸载会清空，请先在「设置 → 导出备份」保存 JSON，换机后导入恢复。报告 xlsx 只能查看，不能导回 App。
**给老人用有什么辅助？** 设置 → 大字模式切换到 1.2×；宽屏平板两栏展示；首页只保留「已服 / 跳过 / 撤销」几个大按钮。

## 许可证

[MIT](LICENSE)
