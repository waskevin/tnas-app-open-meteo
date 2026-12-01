# Open-Meteo for TerraMaster TOS

Open-Meteo  是面向 TerraMaster TOS 的应用说明与部署文档。

## 应用简介

Open-Meteo 是可自托管的天气预报 API，提供 forecast、historical、marine、air-quality、geocoding、elevation 等路由。镜像内置 `serve` 命令，TOS 部署映射到 10086 端口。

- 上游项目：https://open-meteo.com/
- Docker 镜像：drmrbrewer/open-meteo:v27
- 项目仓库：https://github.com/waskevin/tnas-app-open-meteo

## 双架构支持

本项目按双架构准备，目标平台为：

- linux/amd64（x86_64）
- linux/arm64（aarch64）

镜像版本固定为 v27，不使用 latest。发布前应分别在 amd64 与 arm64 节点完成镜像拉取和启动检查。

## Docker 运行示例

```bash
docker run -d --name open-meteo --restart unless-stopped -e TZ=Asia/Shanghai -p 10086:8080 -v open_meteo_data:/root/data drmrbrewer/open-meteo:v27 /root/openmeteo-api serve --hostname 0.0.0.0 --port 8080
```

HTTP API 通过 `http://<NAS-IP>:10086` 提供服务；数据卷 `open_meteo_data:/root/data` 用于保存天气数据库，升级时保留数据。

## 配置与数据

- 启动命令为 `serve --hostname 0.0.0.0 --port 8080`，参数以镜像内置 CLI 为准。
- 不在仓库、镜像或 compose 文件中写入密码、令牌和私钥。
- 数据卷使用持久化目录，卸载时按用户选择保留或删除。

## 合规与维护

- 来源：上游项目和 Docker Hub 镜像。
- 版本：固定版本标签，变更时更新说明。
- 权限：默认不使用 privileged 和 host network。
- 许可证：以 Open-Meteo 上游项目许可证为准。

## 相关链接

- 上游：https://open-meteo.com/
- 镜像：https://hub.docker.com/r/drmrbrewer/open-meteo

## 仓库文件

- README.md：项目说明与双架构部署说明。
- app-metadata.json：镜像、版本和架构元数据。
- docker-compose.yml：基础容器启动示例。

## 仓库文件说明

`README.md` 为用户说明，`docker-compose.yml` 为部署配置，`app-metadata.json` 为应用元数据；其余文件按应用实际目录提供。
