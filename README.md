## Realm 转发脚本 (Alpine)

用于 Alpine Linux 上一键部署 [Realm](https://github.com/zhboner/realm) 转发服务，支持容器与裸机。

## 部署：容器

宿主机准备目录并下载脚本：

```sh
mkdir -p ./realm-data/{bin,cfg}
curl -fsSL https://raw.githubusercontent.com/zincles/realm-alpine-cli/main/realm.sh -o realm.sh
```

创建 `entrypoint.sh`：

```sh
#!/bin/sh
if ! command -v bash >/dev/null 2>&1; then
  apk add --no-cache bash curl || exit 1
fi

if [ ! -x /root/realm/realm ]; then
  bash /realm.sh --install-binary || exit 1
fi

bash /realm.sh --set-forward "${FORWARD:-443:1.2.3.4:8443}" --no-restart || exit 1

exec /root/realm/realm -c /root/.realm/config.toml
```

启动容器：

```sh
podman run -d --name realm \
  --init \
  -m 128m --restart=unless-stopped \
  -p 1234:1234 \
  -e FORWARD=1234:1.1.1.1:443 \
  -v "$PWD/realm.sh:/realm.sh:ro" \
  -v "$PWD/entrypoint.sh:/entrypoint.sh:ro" \
  -v "$PWD/realm-data/bin:/root/realm" \
  -v "$PWD/realm-data/cfg:/root/.realm" \
  alpine:3.22 /bin/sh /entrypoint.sh
```

规则通过 `-e FORWARD=` 传入，格式 `<本机端口>:<远程IP或域名>:<远程端口>`。

注意事项：

- `-p` 必须发布每个 `listen` 端口，否则宿主机访问报 `Connection refused`；UDP 加 `/udp`
- `--init` 建议加：realm 作 PID 1 时不响应 SIGTERM，`podman stop` 会被 SIGKILL
- 用 `podman stop && podman start`，不要用 `podman restart`（端口未释放会导致 pasta 绑定失败）
- 数据卷持久化后支持离线重启，不会重新下载

## 部署：Alpine 裸机 / 虚拟机

```sh
apk add --no-cache bash curl &&
  curl -fsSL https://raw.githubusercontent.com/zincles/realm-alpine-cli/main/realm.sh -o realm.sh &&
  chmod +x realm.sh &&
  ./realm.sh --set-forward '443:192.0.2.10:8443'
```

把示例规则中的端口和目标换成实际值。无参数运行时进入交互菜单，选 `1` 安装、选 `3` 添加规则。裸机使用 OpenRC 管理并自动启动 Realm。

脚本通过支持 IPv6 的 GitHub Pages 下载固定版本的官方 Realm musl 安装包，支持 `x86_64` 和 `aarch64`，安装前校验 SHA-256。已有安装可通过菜单 `1` 更新到脚本指定的版本。

## 命令行参数

```sh
./realm.sh --set-forward 443:1.2.3.4:8443                    # 自动启用并重启
./realm.sh --set-forward 80:example.com:8080 --set-forward 443:1.2.3.4:8443
./realm.sh --set-forward 80:example.com:8080 '443:[2001:db8::1]:8443'
./realm.sh --set-forward 443:1.2.3.4:8443 --no-restart       # 仅写配置
./realm.sh --set-forward 443:1.2.3.4:8443 --listen-addr 0.0.0.0
./realm.sh --set-forward '8443:[2001:db8::1]:443'            # IPv6 远程地址用方括号
./realm.sh --install-binary                               # 仅安装或更新二进制
```

| 选项 | 说明 |
| --- | --- |
| `--set-forward <本机端口>:<远程IP或域名>:<远程端口>` | 后面可接多条规则，也可重复使用该选项 |
| `--listen-addr <地址>` | 本机监听地址，默认 `[::]`，本机无 IPv6 地址时为 `0.0.0.0` |
| `--no-restart` | 仅写配置，不启用/重启服务 |
| `--install-binary` | 安装或更新二进制，不写转发配置或启动服务，可单独使用 |
| `-h`, `--help` | 显示帮助 |

- 同端口同远程时可重复执行。显式指定 `--listen-addr` 可更新监听地址，无 IPv6 地址时会把该端口已有的 `[::]` 监听改为 `0.0.0.0`。同端口不同远程时会替换规则。
- 规则先全部校验，任一无效则整体不落盘
- 默认自动 `rc-update add realm default` 并重启 realm，二进制缺失时先自动安装
- 退出码：成功 `0`，失败 `1`

## 配置文件

脚本首次运行创建 `/root/.realm/config.toml`：

```toml
[network]
no_tcp = false
use_udp = true
```

设置规则后追加：

```toml
[[endpoints]]
listen = "[::]:1234"
remote = "1.2.3.4:8443"
```

更多参数（`balance`、`through`、`interface`、`extra_remotes` 等）见 [Realm 官方文档](https://github.com/zhboner/realm)。

## 更新 Realm 版本

在 `releases/<版本>/SHA256SUMS` 添加对应的两个官方 musl 安装包的 SHA-256，保留仍在使用的旧版本目录。推送后，`Publish Realm packages` 工作流会校验并发布安装包。确认发布成功后，再更新 `realm.sh` 中的 `REALM_VERSION` 和脚本版本。
