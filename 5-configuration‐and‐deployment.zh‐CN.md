# 配置与部署 | n8n-io/n8n | DeepWiki

本文档介绍n8n的配置系统和部署选项。它解释了配置在不同部署模式（包括单实例和分布式扩展场景）中的结构、管理和应用方式。

有关CLI命令参考和启动过程，请参见[CLI命令和配置](https://deepwiki.com/n8n-io/n8n/5.2-cli-commands-and-configuration)。有关Docker特定的部署详细信息，请参见[Docker部署](https://deepwiki.com/n8n-io/n8n/5.1-docker-deployment)。

## 配置架构

n8n使用围绕`GlobalConfig`类构建的分层配置系统，该类聚合了多个专门的配置模块并支持环境变量覆盖。

**来源：**
- [packages/@n8n/config/src/index.ts](https://github.com/xionghao1012/n8n/blob/master/packages/@n8n/config/src/index.ts)
- [packages/cli/src/config/schema.ts](https://github.com/xionghao1012/n8n/blob/master/packages/cli/src/config/schema.ts)

## 部署模式

n8n支持两种主要执行模式，这些模式决定了工作流的处理和扩展方式。

**来源：**
- [packages/cli/src/config/schema.ts](https://github.com/xionghao1012/n8n/blob/master/packages/cli/src/config/schema.ts)
- [packages/@n8n/config/src/configs/scaling-mode.config.ts](https://github.com/xionghao1012/n8n/blob/master/packages/@n8n/config/src/configs/scaling-mode.config.ts)

## Docker部署

n8n提供官方Docker镜像，采用多阶段构建优化生产部署。

**来源：**
- [docker/images/n8n/Dockerfile](https://github.com/xionghao1012/n8n/blob/master/docker/images/n8n/Dockerfile)
- [docker/images/n8n/docker-entrypoint.sh](https://github.com/xionghao1012/n8n/blob/master/docker/images/n8n/docker-entrypoint.sh)

## 扩展配置

n8n的扩展系统围绕Redis支持的作业队列和可分布在多台机器上的工作进程。

**来源：**
- [packages/cli/src/services/redis-client.service.ts](https://github.com/xionghao1012/n8n/blob/master/packages/cli/src/services/redis-client.service.ts)
- [packages/cli/src/scaling/worker-server.ts](https://github.com/xionghao1012/n8n/blob/master/packages/cli/src/scaling/worker-server.ts)

## 环境变量系统

n8n使用全面的环境变量系统，该系统通过类型验证和基于文件的密钥支持自动映射到配置属性。

**来源：**
- [packages/@n8n/config/test/config.test.ts](https://github.com/xionghao1012/n8n/blob/master/packages/@n8n/config/test/config.test.ts)
- [packages/cli/src/services/frontend.service.ts](https://github.com/xionghao1012/n8n/blob/master/packages/cli/src/services/frontend.service.ts)

## 运行时配置管理

n8n通过`FrontendService`在运行时管理配置，该服务将后端配置转换为前端安全设置并处理动态更新。

**来源：**
- [packages/cli/src/services/frontend.service.ts](https://github.com/xionghao1012/n8n/blob/master/packages/cli/src/services/frontend.service.ts)
- [packages/@n8n/api-types/src/frontend-settings.ts](https://github.com/xionghao1012/n8n/blob/master/packages/@n8n/api-types/src/frontend-settings.ts)