# OPPO Find X8 睡眠自动同步

OPPO 手表（欢太健康）没有公开的云端 API，电脑无法直接拉取。自动同步需要从手机端发起。

## 方案一：ColorOS 健康连接 + MacroDroid/Tasker（推荐）

1. 在 Find X8 的「设置」搜索「健康连接」/「Health Connect」。
2. 打开「应用权限」，检查欢太健康是否在列表里，并允许读取睡眠数据。
3. 如果欢太健康支持写入健康连接，用 MacroDroid 或 Tasker 设置：
   - 触发：每天早上 08:30（或解锁后）
   - 动作：读取健康连接中前一晚的睡眠（床时间、起床时间、深睡、REM、清醒）
   - HTTP POST：`http://<电脑局域网IP>:3000/api/health/sleep/sync`
   - Header：`Authorization: Bearer health-sync-secret`、`Content-Type: application/json`
   - Body：

```json
{
  "date": "2026-12-23",
  "bedTime": "23:30",
  "wakeTime": "07:10",
  "deepSleep": 1.5,
  "coreSleep": 5.2,
  "remSleep": 1.6,
  "awakeTime": 0.2
}
```

`duration` 可由 bedTime/wakeTime 自动计算，也可直接传 `duration`。

## 方案二：欢太健康导出 + 批量导入

如果欢太健康提供「数据导出 / 健康数据导出」，把手表数据导出为 JSON/CSV 后：

```bash
node scripts/import-sleep.mjs sleep.json --dry-run
node scripts/import-sleep.mjs sleep.json
```

脚本会把睡眠合并进 `.data/health/YYYY-MM-DD.json`，不覆盖当天其他数据。CSV 导出可以先把样例发来，再补一个转换器。

## 方案三：低摩擦手动补录

如果前三步都不可用，可以在看板录入页或聊天里用一行文本补录（不需要截图）。看板后续还会加「睡眠一行粘贴」入口。
