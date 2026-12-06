# sctgdesk-server @VERSION@（Linux x86_64）

本包为 **Ubuntu 22.04 / 24.04 x86_64** 上编译的动态链接版本，内含：

| 文件 | 说明 |
| --- | --- |
| `hbbs` | ID / 会合服务器：TCP+UDP `PORT`，TCP `PORT-1`（NAT 测试），TCP `PORT+2`（WebSocket） |
| `hbbr` | 中继服务器：TCP `PORT+1` |
| `rustdesk-utils` | 运维小工具（`doctor`、`genkey` 等） |
| `.env.example` | 全部环境变量示例 |

**本构建默认关闭内置 Rocket API（21114）**，鉴权与设备数据统一交给外部 .NET rustdesk-api。
确需打开时加 `--api` 或设置 `ENABLE_API=Y`（会重新占用 21114）。

## 运行依赖

```bash
sudo apt-get install -y libsodium23
```

`ldd hbbs` 依赖：`libsodium.so.23`、`libgcc_s.so.1`、`libm.so.6`、`libc.so.6`（不含 OpenSSL）。

## 手工启动

```bash
mkdir -p /opt/sctgdesk/data
cp hbbs hbbr rustdesk-utils /opt/sctgdesk/
cp .env.example /opt/sctgdesk/data/.env          # 按需修改
SCTGDESK_DATA_DIR=/opt/sctgdesk/data PORT=21116 KEY=_ API_SERVER=http://127.0.0.1:40080 /opt/sctgdesk/hbbs &
SCTGDESK_DATA_DIR=/opt/sctgdesk/data PORT=21116 KEY=_ /opt/sctgdesk/hbbr &
```

`SCTGDESK_DATA_DIR` 不设置时用当前工作目录。首次启动生成 `id_ed25519`（公钥即客户端要填的 Key）
与 `db_v2.sqlite3`。

## 由 rustdesk-api 管理台托管（推荐）

管理台「系统 → 服务端运行」页上传本 tar.gz：解压到 `runtime/server/bin`，数据在 `runtime/server/data`，
日志在 `runtime/server/logs`，页面里可改 `.env`、启停、看端口与日志。

## 关于「重启 API 后需要重启 hbbs/hbbr」

本版回到 `sctg.14` 的校验行为：`LOGGED_IN_ONLY=Y` 时 hbbs 用客户端 token 请求 `API_SERVER/api/currentUser`，
单次超时 3 秒，非 2xx 或连不上都按“无法校验登录状态”拒绝，响应文案为中文。

因此 **重启 .NET 管理台之后，hbbs / hbbr 也需要重启一次**（客户端会重新注册、hbbs 也会重新连上新 API）。
管理台已内置自动化：API 进程启动 1.5 秒后，若 hbbs/hbbr 正在运行，会依次自动重启 hbbr、hbbs，
日志里可见 `自动重启 hbbr：…` / `自动重启 hbbs：…`，无需人工点按钮。
## 校验

```bash
./hbbs --version                  # 应输出本包版本
./hbbs --help | grep -A1 -- --api
PORT=23116 KEY=_ ./hbbs &         # 应打印 “Embedded API server disabled …”，ss -lntup 无 21114
```

## 从源码重新编译

见仓库 `docs/embedded-api.md` 与 `dev/remote-build-sctgdesk.sh`。
