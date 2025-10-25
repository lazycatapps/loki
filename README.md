# Loki for Lazycat Platform

本项目将 Grafana Loki 日志聚合系统移植到 Lazycat 平台,让用户能够在 Lazycat 平台上一键部署强大的开源日志聚合和查询系统。

## 项目简介

Loki 是一个水平可扩展、高可用的日志聚合系统,灵感来自 Prometheus。它的设计理念是通过标签索引而非全文索引,使得日志系统的运营更加简单、成本更低。本项目基于 Grafana Loki 官方版本,为 Lazycat 平台提供了开箱即用的日志解决方案。

## 主要功能

### 核心特性

- **基于标签的索引**:仅索引元数据标签,而非日志全文,大幅降低存储成本
- **Prometheus 集成**:使用与 Prometheus 相同的标签系统,实现指标与日志的无缝切换
- **Kubernetes 优化**:自动抓取和索引 Pod 元数据
- **Grafana 原生支持**:与 Grafana 深度集成,提供强大的可视化和查询能力
- **水平扩展**:支持分布式部署,可按需扩展以处理大规模日志

### 组件说明

本应用包含完整的日志解决方案:

- **Loki**:核心服务,负责日志存储和查询处理
- **Promtail**:日志收集代理,负责从各种来源收集日志
- **Grafana**:可视化和查询界面,提供友好的日志查询和分析体验

## 使用说明

### 在 Lazycat 平台上部署

1. 登录 Lazycat 平台
2. 在应用商店中搜索 "Loki"
3. 点击"一键部署"即可完成安装

### 访问 Grafana

部署完成后,通过以下方式访问 Grafana:

- 访问地址:`https://loki.{your-box-name}.heiyu.space`
- 默认账号:`admin`
- 默认密码:`admin`

**安全提示**:首次登录后请立即修改密码,避免安全风险。

### 推送日志数据

您可以通过 HTTP API 向 Loki 推送日志:

```bash
curl -X POST "http://loki.{box-name}.heiyu.space:3100/loki/api/v1/push" \
  -H "Content-Type: application/json" \
  -d '{
    "streams": [
      {
        "stream": {
          "job": "test",
          "level": "info"
        },
        "values": [
          ["'"$(date +%s)"'000000000", "Hello, Loki!"]
        ]
      }
    ]
  }'
```

将日志推送到 Loki 后,即可在 Grafana 中选择 Loki 数据源查询和分析日志。

### 查询日志

在 Grafana 中使用 LogQL 查询语言进行日志查询:

- 基础查询:`{job="test"}`
- 带过滤:`{job="test"} |= "error"`
- 正则匹配:`{job="test"} |~ "error|warning"`

## 致谢

- **Grafana Labs 团队**:开发和维护 Loki 开源日志聚合系统
- **Grafana 社区**:为 Grafana 生态系统贡献代码和支持
- **Lazycat Platform**:提供便捷的部署和管理能力

## 版权说明

- 本项目的配置和部署脚本使用 AGPLv3 许可证
- Grafana Loki 本身采用 AGPLv3 许可证
- Copyright (c) 2025 Lazycat Apps

## 相关链接

- **Loki 官方网站**:https://grafana.com/loki
- **Loki 官方仓库**:https://github.com/grafana/loki
- **本项目仓库**:https://github.com/lazycatapps/loki
- **快速上手指南**:https://github.com/lazycatapps/loki/blob/main/QUICKSTART.md
- **Lazycat 平台**:https://lazycat.cloud

## 许可证

本项目采用 GNU Affero General Public License v3.0 许可证。详见 [LICENSE](LICENSE) 文件。
