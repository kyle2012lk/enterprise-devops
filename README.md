
# Enterprise DevOps

> 🚀 一套面向 Kubernetes 的企业级 CI/CD 自动化发布平台  
> 支持 GitLab、Jenkins、Docker BuildKit、Helm、Argo Rollouts、Prometheus、Grafana、企业微信/钉钉通知、自动回滚、多集群管理。

![Go](https://img.shields.io/badge/Go-1.25-blue)
![Vue](https://img.shields.io/badge/Vue-3.x-green)
![Kubernetes](https://img.shields.io/badge/Kubernetes-1.28+-326CE5)
![Helm](https://img.shields.io/badge/Helm-v3-blueviolet)
![License](https://img.shields.io/badge/License-Apache%202.0-green)

---

# 项目简介

Enterprise DevOps 是一套完整的企业级 DevOps 发布平台。

目标：

- 自动构建
- 自动部署
- 自动灰度
- 自动回滚
- 自动健康检测
- 自动通知
- 多集群管理
- 多环境发布
- 可视化发布中心

无需手工执行 Bash 脚本，即可完成整个 CI/CD 流程。

---

# 架构图

```text
                 GitLab
                  │
          Push / Merge Request
                  │
            GitLab Webhook
                  │
                  ▼
             Jenkins Pipeline
                  │
     ┌────────────┼─────────────┐
     │            │             │
     ▼            ▼             ▼
 Code Check   Unit Test   SonarQube扫描
     │
     ▼
 Docker BuildKit
     │
     ▼
 Push SWR Harbor
     │
     ▼
 Version Center
(Commit+Tag+BuildNo)
     │
     ▼
 Helm Package
     │
     ▼
 Argo Rollouts
     │
     ▼
 Canary发布
10%
 ↓
30%
 ↓
50%
 ↓
100%
     │
     ▼
 Prometheus
     │
     ▼
 AI健康判断
     │
 ┌───┴─────────────┐
 │                 │
 ▼                 ▼
成功           自动Rollback
 │
 ▼
企业微信通知
```

---

# 核心功能

## GitLab 自动触发

支持：

- Push
- Merge Request
- Tag Release

自动触发 Jenkins Pipeline。

---

## Jenkins Pipeline

支持：

- Shared Library
- Multi Branch
- Parallel Build
- BuildKit
- Helm Deploy
- Rollback

Pipeline：

```
Checkout

↓

Code Scan

↓

Unit Test

↓

Build Image

↓

Push Registry

↓

Deploy

↓

Health Check

↓

Notify
```

---

## Docker BuildKit

支持：

- Layer Cache
- Buildx
- Multi Stage Build
- 多架构镜像

支持：

```
linux/amd64

linux/arm64
```

---

## Kubernetes

支持：

- Deployment
- StatefulSet
- DaemonSet
- Job
- CronJob

支持：

- Rolling Update
- Canary
- Blue Green

---

## Helm

支持：

```
helm upgrade --install
```

模板：

- Deployment
- Service
- ConfigMap
- Secret
- Ingress
- HPA
- PVC
- ServiceMonitor

---

## Argo Rollouts

支持：

Canary：

```
10%

↓

30%

↓

50%

↓

100%
```

Blue Green：

```
Blue

↓

Switch

↓

Green
```

失败自动回滚。

---

## 自动健康检查

自动检测：

- Deployment
- Pod
- Service
- Endpoint
- Ingress
- HTTP
- Redis
- RabbitMQ
- MySQL
- Prometheus

评分：

```
Health Score

0~100
```

低于：

```
80
```

自动回滚。

---

## 自动回滚

支持：

- Rollout Undo
- 指定版本恢复
- Helm Rollback

无需人工操作。

---

## 发布审批

支持：

- 开发
- 测试
- 运维
- Leader

审批后自动发布。

---

## 发布通知

支持：

- 企业微信
- 钉钉
- Slack
- Email

通知：

- 发布开始
- 发布完成
- 发布失败
- 自动回滚

---

## 发布历史

记录：

- 发布人
- Commit
- Branch
- Image
- Cluster
- Namespace
- 发布时间
- 回滚记录

支持一键恢复。

---

## 多环境

支持：

```
dev

test

staging

prod
```

支持不同：

- Values
- Namespace
- Registry
- Cluster

---

## 多集群

支持：

```
IDC

↓

华为云

↓

阿里云

↓

腾讯云

↓

AWS

↓

Azure
```

统一管理。

---

# 技术栈

## Backend

- Go
- Gin
- GORM
- JWT
- Redis
- MySQL
- Swagger

## Frontend

- Vue3
- Vite
- TypeScript
- Pinia
- Axios
- Element Plus
- ECharts

## DevOps

- GitLab
- Jenkins
- Docker BuildKit
- Helm
- Kubernetes
- Argo Rollouts

## Monitoring

- Prometheus
- Alertmanager
- Grafana

---

# 项目结构

```
enterprise-devops/

├── backend/
├── frontend/
├── gateway/
├── helm/
├── jenkins/
├── scripts/
├── deploy/
├── monitoring/
├── ai-engine/
├── sql/
├── docs/
├── examples/
├── docker-compose.yml
├── Makefile
├── LICENSE
└── README.md
```

---

# 快速开始

## 1、克隆项目

```bash
git clone https://github.com/enterprise-devops/enterprise-devops.git

cd enterprise-devops
```

---

## 2、启动依赖

```bash
docker compose up -d
```

启动：

- MySQL
- Redis
- Jenkins
- MinIO
- Backend
- Frontend

---

## 3、初始化数据库

```bash
make init-db
```

---

## 4、启动后台

```bash
make backend
```

---

## 5、启动前端

```bash
make frontend
```

---

## 6、访问系统

```
Web Console

http://localhost:8080
```

---

# 默认账号

```
admin

Password

admin123456
```

首次登录请立即修改密码。

---

# 支持的发布模式

| 发布方式 | 支持 |
|----------|------|
| Rolling Update | ✅ |
| Canary | ✅ |
| Blue Green | ✅ |
| Helm Upgrade | ✅ |
| Helm Rollback | ✅ |

---

# 支持的镜像仓库

- Harbor
- 华为云 SWR
- 阿里云 ACR
- 腾讯云 TCR
- Docker Hub
- AWS ECR

---

# 支持的 Kubernetes

- Kubernetes
- OpenShift
- 华为云 CCE
- 阿里云 ACK
- 腾讯云 TKE
- Rancher

---

# Roadmap

## v1.0

- GitLab
- Jenkins
- Helm
- BuildKit
- Kubernetes

## v2.0

- Web Console
- RBAC
- Approval
- Release History

## v3.0

- Argo Rollouts
- AI Health Engine
- Auto Rollback

## v4.0

- Multi Cluster
- Multi Tenant
- Plugin System
- OpenAPI
- SSO

---

# 文档

详见：

```
docs/

architecture.md

install.md

jenkins.md

helm.md

rollout.md

rollback.md

api.md
```

---

# License

Apache License 2.0

---

# Star History

如果本项目对你有帮助，欢迎：

⭐ Star

🍴 Fork

🛠 提交 PR

共同完善 Enterprise DevOps。
