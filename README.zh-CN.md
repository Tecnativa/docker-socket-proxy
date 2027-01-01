[![Last image-template](https://img.shields.io/badge/last%20template%20update-v0.1.3-informational)](https://github.com/Tecnativa/image-template/tree/v0.1.3)
[![GitHub Container Registry](https://img.shields.io/badge/GitHub%20Container%20Registry-latest-%2324292e)](https://github.com/orgs/Tecnativa/packages/container/package/docker-socket-proxy)
[![Docker Hub](https://img.shields.io/badge/Docker%20Hub-latest-%23099cec)](https://hub.docker.com/r/tecnativa/docker-socket-proxy)

# Docker Socket Proxy

[English](README.md) | 简体中文

## 是什么？

这是一个用于 Docker Socket 的安全增强代理。

## 为什么？

把 Docker socket 的访问权限交出去，可能意味着把宿主机、甚至整个 swarm 的 root 权限交出去；但有些服务又必须接入这个 socket 才能响应事件等。使用这个代理，可以屏蔽掉你认为这些服务不应该做的任何操作。

## 如何实现？

我们使用官方基于 [Alpine][alpine] 的 [HAProxy][haproxy] 镜像，加一个很小的配置文件。

它会根据你设置的环境变量，拦截对 Docker socket API 的访问。对于那些绝不应该发生的危险请求，它会返回 `HTTP 403 Forbidden` 状态码。

## 安全建议

- 永远不要把本容器的端口暴露到公网。只暴露给仅包含代理自身及其使用方服务的 Docker 网络。
- 撤销你认为你的服务不需要的任何 API 分区的访问权限。
- 本镜像不包含 TLS 支持，只是指向宿主机 Docker Unix socket 的纯 HTTP 代理（即使你为宿主机配置了 TLS 保护，该 Unix socket 本身也没有 TLS 保护）。这是有意为之：你应当通过 Docker 内置的防火墙来限制对它的访问。
- 阅读你所使用 API 版本的[文档](#支持的-api-版本)，并且**清楚自己在做什么**。

## 用法

1.  运行 API 代理（这里需要 `--privileged` 标志，因为它要连接 docker socket，在某些 SELinux/AppArmor 上下文中这是特权连接，否则会被锁定）：

        $ docker container run \
            -d --privileged \
            --name dockerproxy \
            -v /var/run/docker.sock:/var/run/docker.sock \
            -p 127.0.0.1:2375:2375 \
            tecnativa/docker-socket-proxy

2.  将本地 docker 客户端连接到该 socket：

        $ export DOCKER_HOST=tcp://localhost:2375

3.  你可以查看 docker 版本：

        $ docker version
        Client:
         Version:      17.03.1-ce
         API version:  1.27
         Go version:   go1.7.5
         Git commit:   c6d412e
         Built:        Mon Mar 27 17:14:43 2017
         OS/Arch:      linux/amd64

        Server:
         Version:      17.03.1-ce
         API version:  1.27 (minimum version 1.12)
         Go version:   go1.7.5
         Git commit:   c6d412e
         Built:        Mon Mar 27 17:14:43 2017
         OS/Arch:      linux/amd64
         Experimental: false

4.  你无法查看运行中的容器：

        $ docker container ls
        Error response from daemon: <html><body><h1>403 Forbidden</h1>
        Request forbidden by administrative rules.
        </body></html>

任何使用该代理的 `2375` 端口访问 Docker socket API 的容器，也会遇到同样的情况。

## 授予或撤销对特定 API 分区的访问权限

你可以通过环境变量授予或撤销对 Docker API 某些功能的访问权限。

通常这些变量与 URL 前缀对应（例如 `AUTH` 控制 `/auth/*` 这部分 API 的访问权限，等等）。

这些变量可能的取值：

- `0` 表示**撤销**访问。
- `1` 表示**授予**访问。

### 默认授予访问

这些 API 分区基本无害，而且几乎所有使用 API 的服务都需要，因此默认授予访问：

- `EVENTS`
- `PING`
- `VERSION`

### 默认撤销访问

#### 安全关键项

这些 API 分区被视为安全关键项，因此默认撤销访问。启用它们时请务必格外谨慎。

- `AUTH`
- `SECRETS`
- `POST`：禁用时只允许 `GET` 和 `HEAD` 操作，即 API 的任何分区都是只读的。

#### 并非总是需要

你可能需要授予对其中某些 API 分区的访问权限。它们并非极其关键，但会暴露一些你的服务并不需要的信息。

- `BUILD`
- `COMMIT`
- `CONFIGS`
- `CONTAINERS`
- `ALLOW_START`（containers/`id`/`start`）
- `ALLOW_STOP`（containers/`id`/`stop`）
- `ALLOW_RESTARTS`（containers/`id`/`stop`|`restart`|`kill`）
- `ALLOW_PAUSE`（containers/`id`/`pause`）
- `ALLOW_UNPAUSE`（containers/`id`/`unpause`）
- `DISTRIBUTION`
- `EXEC`
- `GRPC`
- `IMAGES`
- `INFO`
- `NETWORKS`
- `NODES`
- `PLUGINS`
- `SERVICES`
- `SESSION`
- `SWARM`
- `SYSTEM`
- `TASKS`
- `VOLUMES`

## 使用不同的 Docker socket 路径

如果你的操作系统把 Docker socket 放在其他位置，而你又无法在容器配置中绑定挂载它，可以通过 `SOCKET_PATH` 环境变量来指定。

例如，[balenaOS](https://www.balena.io/os/) 的 socket 位于 `/var/run/balena-engine.sock`。为了适配这种情况，只需把 `SOCKET_PATH` 环境变量设为 `/var/run/balena-engine.sock` 即可。

## 开发

开发本项目所需的全部依赖（除 Docker 本身外）都由 [uv](https://docs.astral.sh/uv/) 管理。

要搭建开发环境，请运行：

```
uv sync
```

要在本地构建镜像，可以使用 [Docker Bake](https://docs.docker.com/build/bake/)，也可以直接用 docker build 构建：

```
# check docker-bake.hcl for configurable variables
docker bake --var TAG_SUFFIX=-local-only
# docker build
docker image build . -f Dockerfile -t custom_tag
```

### 测试

要在本地运行测试，加上 `--prebuild` 可以在测试前自动构建镜像：

```sh
uv run pytest --prebuild
```

默认情况下，测试使用（并可选预构建）的镜像名为 `tecnativa/docker-socket-proxy:lts-testonly`。如果你愿意，也可以在测试前单独构建它，然后去掉 `--prebuild` 标志，用你构建的镜像来运行测试：

```sh
docker bake --var TAG_SUFFIX=-testonly
uv run pytest
```

如果想使用其他镜像，请使用 pytest 的 `--image` 标志，并提前构建好该镜像：

```sh
docker image build -t my_custom_image .
uv run pytest --image=my_custom_image
```

## 日志

你可以用 `LOG_LEVEL` 环境变量设置要记录的消息的日志级别或严重级别。默认值为 info。可选取值为：debug、info、notice、warning、err、crit、alert 和 emerg。

## 支持的 API 版本

- [1.27](https://docs.docker.com/engine/api/v1.27/)
- [1.28](https://docs.docker.com/engine/api/v1.28/)
- [1.29](https://docs.docker.com/engine/api/v1.29/)
- [1.30](https://docs.docker.com/engine/api/v1.30/)
- [1.37](https://docs.docker.com/engine/api/v1.37/)
- [1.51](https://docs.docker.com/engine/api/v1.51/)

## 镜像标签

目前，我们的容器镜像只支持符合以下规则的标签：

1. `:lts` 基于 haproxy:lts 构建的最新镜像。
1. `:latest` 与 lts 相同。
1. `:3.4` 基于 haproxy:3.4 构建的最新镜像。

镜像每周构建一次。如果你需要始终使用同一个镜像，请使用其 [sha](https://docs.docker.com/dhi/explore/security-concepts/digests/) 固定版本。

你在 [Docker Hub 镜像][dh-img]或 [GitHub Container Registry][ghcr-img] 上看到的其他任何标签都已弃用。

## 反馈

请将任何问题提交到[问题跟踪器][issue tracker]。其他类型的反馈可以使用[我们的论坛][our forum]。

如果你想了解重要新闻和变更，请关注 [News and announcements](https://github.com/Tecnativa/docker-socket-proxy/discussions/197) 讨论帖。

[alpine]: https://alpinelinux.org/
[dh-img]: https://hub.docker.com/r/tecnativa/docker-socket-proxy
[ghcr-img]:
    https://github.com/tecnativa/docker-socket-proxy/pkgs/container/docker-socket-proxy
[haproxy]: http://www.haproxy.org/
[issue tracker]: https://github.com/Tecnativa/docker-socket-proxy/issues
[our forum]: https://github.com/Tecnativa/docker-socket-proxy/discussions
