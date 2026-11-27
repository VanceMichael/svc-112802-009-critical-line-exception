# 来源资料

每个资料类型对应 `fixtures/` 下同名的 UTF-8 JSON 文件。顶层是记录数组，`id` 是这份来源资料内的行号。
文件中的时间字符串如果含 `Z` 则使用 UTC，其他完整时刻含本地偏移。资料保留各来源分别报告的事实，某个来源版本可能先于另一个来源取得。
不同来源的业务字段按下表对应。空值表示该记录未提供该字段。

| 文件 | 字段说明 |
| --- | --- |
| `warning.json` | districts 是预警影响范围，fromAt/ until 为区间，version 表示同一预警更新 |
| `line.json` | district 表示生产归属区，products 列出可生产项目，sharedGroup 是不同线共用的限额组 |
| `supply.json` | deadline 之前需求侧要取得 agreedUnits，clinicStock 是确认已可用量 |
| `run.json` | units 指该班次产生的合格产量，proofState 表示记录是否已由园区核实 |
| `limit.json` | group 指共享排口对应组，maxUnits 给出桌面演练期间每小时的产量上限 |
