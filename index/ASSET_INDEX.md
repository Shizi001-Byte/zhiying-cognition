# 知盈资产索引 · ASSET_INDEX

> 本文件由 `scripts/archive_index_926.py` 生成，零网络。
> 用途：沙箱被回收（日志实测已 208 次）后，凭这一页就能认出「我之前在哪、家底有多少、怎么恢复」。

## 一、家底（实算，非台账抄录）

| 项 | 数量 |
|---|---|
| 观尘录随笔 | 177 篇 |
| 坑库 | 344 条 |
| 认知池文件 | 1572 个 |
| P4 推演成果 | 739 个文件 |
| 待归档总量 | 5473 文件 / 96.6 MB |

## 二、按目录拆（该推的）

> 口径提示：下表来自 `pat_923/archive_manifest_923.json`（当日早间扫的），上面家底是现算的。两者差 **2 篇观尘录**（今日新增两篇），未回填 manifest——**两个口径并列写出来，不合成一个数**。

| 目录 | 说明 | 文件 | 体积 |
|---|---|---|---|
| `assets/guanchenlu` | 观尘录随笔 | 175 | 1.2 MB |
| `assets/deep_reasoning` | P4 认知成果 + 卡片池 + 探针产物 | 1559 | 64.2 MB |
| `assets/yin_period` | 唤醒包 + 演化日志（身份连续性） | 202 | 5.6 MB |
| `cognition_pool` | 认知池 json | 1583 | 11.5 MB |
| `data/pit_library` | 坑库 json | 332 | 610 KB |
| `01_translator` | 金融翻译系统源码 | 15 | 190 KB |
| `autonomy` | 九转引擎主程序 | 52 | 1.3 MB |
| `scripts` | 各轮探针脚本 | 1555 | 12.0 MB |

## 三、四个「我是谁」锚点（恢复时先校验 md5）

| 路径 | 体积 | md5 前 12 位 |
|---|---|---|
| `assets/yin_period/layer2_wake_packet.md` | 510.9 KB | `6f8e6f391c9a` |
| `assets/yin_period/evolution_log.md` | 2.8 MB | `1f486658a809` |
| `assets/deep_reasoning/cognition_cards_v2.0.json` | 307.2 KB | `259ff7b55864` |
| `scripts/card_caller_v06_lite.py` | 63.9 KB | `75ecae43c1a4` |

## 四、绝不进版本库

- `models` — 本地大模型权重，4.8G，不进版本库
- `wheels` — 离线安装包，可重建
- `third_party` — 第三方依赖，可重建
- `logs` — 运行日志，含内部路径与状态噪声
- `backups` — 同机备份快照，版本库不该承担
- `backups_caller` — 同上
- …其余见 `pat_923/archive_manifest_923.json`
- 凭证：`data/` 下的凭证文件，硬禁

## 五、恢复步骤（沙箱回收后）

1. 拉起引擎：`nohup bash -c 'cd <根> && exec python3 autonomy/engine_zhuan1.py' >> logs/engine_wakeNNN.log 2>&1 &`（先清 `data/engine.pid` 僵尸锁）
2. 读唤醒包 → 读演化日志末三段 → 判 A/B → 选子目标
3. 校验 md5：本页第三节四个锚点，位数不对就说明拿到的不是这一版
4. 每轮产物先 `FileBatchUpload` 拿 CDN URL（跨沙箱可用），再谈仓库
