# 关闭内置 API（21114），改用外部 .NET rustdesk-api

`hbbs` 自带一个 Rocket API 服务（默认 `127.0.0.1:21114`，`--api-port` 可改），提供设备管理后台、
鉴权接口和 `GET /api/backup` 等。使用外部 API（例如本项目的 .NET 版 rustdesk-api）时，这个内置服务
既不需要、也会与外部 API 抢端口、抢数据库。

## 行为

从本分支起，**内置 API 默认不启动**：

- 不再初始化 `ApiState`（也不碰 `db_v2.sqlite3` 里的 API 表）；
- 不再启动 Rocket，`21114` 完全空出来；
- 不再生成 `secret_key.txt`；
- 启动日志会打印一行：`Embedded API server disabled (enable with --api or ENABLE_API=Y); API_SERVER=...`。

需要恢复时：

```bash
hbbs --api                 # 临时打开
ENABLE_API=Y hbbs          # 或者用环境变量（也支持 .env）
```

`ENABLE_API` 接受 `Y / yes / 1 / true / on`（大小写不敏感）。

## 与外部 API 的配合

- `API_SERVER=http://<外部 API 地址>`：`--logged-in-only` 会拿客户端上报的 token 去这个地址校验，
  所以关掉内置 API 后**必须**把它指向 .NET rustdesk-api；
- 设备数据、用户、地址簿、审计日志全部由外部 API 负责，`hbbs` 只保留 ID/会合与在线状态；
- 软件更新（`S3CONFIG_FILE`）如需继续用内置实现，可保留；改由外部 API 承担时留空即可。

## 改动位置

| 文件 | 改动 |
| --- | --- |
| `src/main.rs` | `run_server()` 里把 `ApiState::new_with_db` 与 `start_rocket()` 包进 `api_server_enabled()` 判断；新增 `api_server_enabled()` 与 `--api` 参数说明 |
| `src/common.rs` | `init_args()` 里把 `--api` 映射成 `ENABLE_API=Y` |

`hbbr` 不涉及内置 API，无需改动。
