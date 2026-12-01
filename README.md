# hwmon-telemetry

面向多台 Windows 主机的硬件遥测、大模型调用统计与前台应用时长采集聚合工具，由 Windows 采集端（Agent）与网关聚合服务（Router Hub）两部分组成。前端通过统一 Web 入口访问，支持多设备切换、离线数据回放与局域网唤醒控制。

## 功能

- 硬件监控 `/`：实时采集 CPU、GPU、内存、功耗与频率，支持单核温度/频率/电压明细。短期窗口（5 分钟 / 1 小时 / 今日）直连主机 Agent，长期窗口（7 天 / 30 天）读取网关归档库；主机离线时自动回放最近归档曲线。
- 模型用量 `/llm`：扫描本地 `~/.workbuddy/projects/<slug>/<session>.jsonl` 中含 `providerData.rawUsage` 的会话记录，统计 Token 用量、缓存命中率、思考 Token 与 Top 10 会话，支持多机加权汇总。
- 应用时长 `/app`：通过 Win32 API 采集前台窗口与进程 CPU/内存占用，统计专注率、应用分类占比与进程 Top 10；无键鼠输入超过 180 秒记为 AFK。
- 工具箱 `/tools`：提供 WOL 魔术包唤醒（经由 `uhttpd` CGI）、DNS 切换/恢复以及 EasyTier 节点状态查看。

界面支持多套主题切换，配置保存在浏览器 `localStorage.hwmon_theme`。

## 架构与目录

```
Browser
  │ HTTP :8089
  ▼
Router / Gateway (Docker + uhttpd)
  ├─ hwmon-hub (:8089)   前端托管、/hw/<dev>/* 反代、多机聚合、长期归档
  ├─ uhttpd (:8088)      WOL / DNS / EasyTier 节点 CGI
  └─ Agents (:8090)      Windows 主机采集端（agent.py + LHM / GPU-Z）
```

根目录为 Windows 采集端：

- `agent.py`：HTTP 服务与采集主程序，默认监听 `0.0.0.0:8090`（支持 `--port` 与 `--dump` 参数）
- `ui.html`、`llm.html`、`app.html`、`tools.html`、`common-nav.css`、`common-nav.js`：前端页面与公共导航样式/脚本

`router-hub/` 为网关聚合端：

- `router_hub.py`：聚合与长期归档服务
- `monitor.html`、`index.html`、`llm.html`、`app.html`、`common-nav.css`、`common-nav.js`：聚合端前端资源
- `run-on-router.sh`、`docker-compose.yml`：容器部署脚本与 Compose 配置
- `push_config.example.json`：消息推送配置模板

详细接口定义、数据表结构与运维说明见 [docs/architecture.md](docs/architecture.md) 与 [docs/operations.md](docs/operations.md)。

## 运行与部署

### Windows 采集端

依赖 Python 3、LibreHardwareMonitor（Web Server 端口 `8085`）以及可选的 GPU-Z CSV 日志。将根目录文件放入工作目录后启动：

```bash
python agent.py --port 8090
```

运行时会在工作目录生成 `hwmon.db`（保留 7 天）、`llm_usage.db` 与 `app_usage.db`。可通过 `HWMON_DB` 指定硬件库路径。

### 网关聚合端

将 `router-hub/` 部署至网关持久化存储目录后执行：

```bash
cd router-hub
sh run-on-router.sh
```

若环境支持 Docker Compose，也可使用 `docker-compose.yml` 启动。容器需挂载三个可写目录用于持久化：

- `cache/`：主机离线时的模型用量缓存
- `data/`：`hub_longterm.db` 长期归档库（分钟采样保留 90 天，日汇总永久保留）
- `state/`：推送去重状态与日志

常用环境变量：

| 变量 | 说明 | 示例 |
| --- | --- | --- |
| `HWMON_LAPTOP` / `HWMON_DESKTOP` | 各主机 Agent 地址 | `http://192.0.2.11:8090` |
| `HWMON_WOL` | WOL CGI 接口地址 | `http://192.0.2.1:8088/cgi-bin/wol` |
| `HWMON_PORT` | 聚合服务监听端口 | `8089` |
| `HWMON_STATE_DIR` | 状态目录路径 | `/state` |
| `HWMON_LTX_SYNC` / `HWMON_LTX_HOURS` | 同步开关与周期（小时） | `1` / `6` |
| `TZ` | 时区设置（影响跨天分桶统计） | `Asia/Shanghai` |

部署后可通过以下接口验证服务状态：

```bash
curl http://192.0.2.1:8089/health
curl http://192.0.2.1:8089/api/hw/longterm/status
```

## 注意事项

- 根目录与 `router-hub/` 下的 `common-nav.css`、`common-nav.js` 需保持同步。
- 含真实 Webhook 的 `push_config.json` 勿提交至版本库，仅保留 `push_config.example.json`。
- `.gitattributes` 已配置 `.cgi`、`.sh`、`.py`、`.html` 使用 LF 换行符。
- `8088` 与 `8089` 端口默认无鉴权，且模型页包含会话标题信息，请勿直接暴露至公网。

## License

[MIT](LICENSE)
