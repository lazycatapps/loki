# Loki 快速入门指南

本文档面向已经在懒猫平台（一键部署）运行 Loki + Promtail + Grafana 的用户，帮助你快速完成健康检查、手工推送日志到 3100 端口以及在 Loki/Grafana 中完成查询。无需在本地执行 `docker run` 一类的命令，所有操作均围绕已部署的服务展开。

## 1. 环境概览与持久化目录

- **Loki API**：`http://loki.{box-name}.heiyu.space:3100`（若在懒猫上自定义域名或端口，请替换为实际值）。
- **Grafana Web**：`https://loki.{box-name}.heiyu.space`，匿名登录已启用，可直接打开 Explore 查询，默认账号密码为 `admin/admin`，首次登录后请立即修改。
- **Promtail 配置**：在懒猫容器内挂载到 `/config`（对应宿主机 `/lzcapp/var/config/promtail`），默认会采集 `/var/log` 或自定义路径。
- **持久化目录（需在宿主机提前创建并保持可写）**：
  - `/lzcapp/var/data/loki`：对应容器内 `/loki`，保存 Loki 的 chunk、索引、规则等数据，避免日志存储随重启丢失。
  - `/lzcapp/var/promtail/positions`：对应容器内 `/positions`，保存 `positions.yaml`，确保 Promtail 重启后可以增量采集。
  - `/lzcapp/var/grafana`：对应容器内 `/var/lib/grafana`，保存 Grafana 的用户、密码、Dashboard、数据源等信息。
- **最简验证流程**：向 Loki 推送日志 → 使用 Loki HTTP API 或 Grafana Explore 查询同一批数据，确认链路闭环。

## 2. 服务状态与健康检查

部署完成后，可以在懒猫控制台的「应用日志」或「服务状态」中确认三大组件都处于运行状态。额外可用以下 HTTP 检查 Loki 是否就绪：

```bash
curl -s http://loki.{box-name}.heiyu.space:3100/ready
```

若返回 `ready` 或 `200 OK`，说明 Loki 的读写入口正常。如果需要进一步确认，可以访问 `/metrics` 或在 Grafana 中查看 Loki 数据源健康度。

## 3. 手工推送日志到 3100 端口

为了验证外部系统能直接向 Loki 写入日志，可使用 Loki 官方的 `/loki/api/v1/push` 接口。以下示例会生成 `job=manual-test`、`env=manifest` 的测试日志（注意时间戳需要纳秒精度）：

```bash
cat <<EOF >/tmp/loki-push.json
{
  "streams": [
    {
      "stream": {
        "job": "manual-test",
        "env": "manifest"
      },
      "values": [
        ["$(date +%s%N)", "hello from curl"]
      ]
    }
  ]
}
EOF

curl -X POST \
  -H "Content-Type: application/json" \
  --data-binary @/tmp/loki-push.json \
  http://loki.{box-name}.heiyu.space:3100/loki/api/v1/push
```

返回 `{"status":"success"}` 即表示数据已经写入 Loki。今后只要替换 `stream` 标签和 `values` 中的内容，就能模拟任意来源的日志。

## 4. 通过 HTTP API 验证查询

手工推送后，马上执行范围查询，确认刚才的日志已经存储：

```bash
START=$(date -u -d '5 minutes ago' +%Y-%m-%dT%H:%M:%SZ)
END=$(date -u +%Y-%m-%dT%H:%M:%SZ)

curl -G "http://loki.{box-name}.heiyu.space:3100/loki/api/v1/query_range" \
  --data-urlencode 'query={job="manual-test",env="manifest"}' \
  --data-urlencode "start=$START" \
  --data-urlencode "end=$END" \
  --data-urlencode 'step=10s'
```

若 `data.result` 中出现包含 `hello from curl` 的日志流，说明读写链路完整。若结果为空，请检查时间范围是否覆盖、服务时钟是否同步，或查看 Loki/Promtail 日志。

## 5. 在 Grafana Explore 中查看

1. 打开 `https://loki.{box-name}.heiyu.space`，匿名模式已默认启用，可直接进入。
2. 进入 **Explore**，数据源选择 **Loki**（启动脚本已预置）。
3. 输入 `{job="manual-test", env="manifest"}`，时间范围选择「最近 15 分钟」。
4. 点击 **Run query**，即可看到与 HTTP API 一致的结果，并能进一步使用 LogQL 过滤/聚合。

## 6. 常见问题排查

- **推送无响应**：确认懒猫应用的 `ingress` 已暴露 3100 端口（见 `lzc-manifest.yml`），并允许外部访问。
- **查询结果为空**：检查 `curl /ready` 是否返回 `ready`；在 Grafana → Loki data source → `Test` 可确认是否连通；另外 `query_range` 比 `query` 更适合日志场景。
- **Promtail 未采集到主机日志**：验证 `/lzcapp/var/config/promtail/config.yaml` 中是否包含对应路径，必要时在懒猫中调整挂载或配置后重新部署。
- **Grafana 无数据源**：`lzc-manifest.yml` 中的 `grafana.setup_script` 会自动生成数据源；若被误删，可在容器内重新执行脚本或直接通过 UI 添加。

完成以上步骤，就可以在懒猫环境中快速验证 Loki 对外写入（3100 端口）以及通过 Loki/Grafana 查询数据的完整链路。需要测试其他场景时，只需替换推送命令中的标签或内容即可。*** End Patch
