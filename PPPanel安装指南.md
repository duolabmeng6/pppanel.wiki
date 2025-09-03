# PPPanel 安装指南

本指南将帮助您完成 PPPanel 的安装和初步设置，让您快速开始使用这个现代化的 Docker 容器管理面板。


### 1. 系统要求

在开始之前，请确保您的服务器满足以下条件：

-   一台拥有 `root` 或 `sudo` 权限的 Linux 服务器（推荐使用 Ubuntu, Debian, 或 CentOS）。
-   稳定的网络连接。
-   建议至少 1GB 内存和 10GB 硬盘空间。

### 2. 第一步：安装 Docker

PPPanel 是基于 Docker 的，因此您需要先在服务器上安装 Docker。如果您尚未安装，可以使用 Docker 官方提供的一键安装脚本来快速完成。

**通过 SSH 连接到您的服务器，然后执行以下命令：**

```bash
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
```

这个脚本会自动检测您的 Linux 发行版并安装最新稳定版的 Docker。

安装完成后，您可以运行以下命令来验证 Docker 是否成功安装并正在运行：

```bash
docker --version
```

如果能看到版本号输出，说明 Docker 已准备就绪。

### 3. 第二步：安装 PPPanel

安装好 Docker 后，您只需一条命令即可安装 PPPanel。

**继续在您的服务器终端中执行以下命令：**

```bash
curl -fsSL https://www.pppanel.com/install.sh -o install.sh && bash install.sh
```

**这个脚本会做什么？**

-   **快速安装**: 自动从镜像仓库拉取 PPPanel 所需的 Docker 镜像。
-   **自动配置**: 智能检测您的服务器环境，并完成基础配置。
-   **即刻使用**: 安装过程非常迅速，完成后您就可以立即开始使用。

安装脚本执行完毕后，会显示访问面板所需的端口号和初始登录信息，请留意终端的输出。

### 4. 访问和使用

安装成功后，打开您的浏览器，输入 `http://<您的服务器IP地址>:15001` 即可访问 PPPanel 的登录界面。

例如，如果您的服务器 IP 是 `192.168.1.100`，安装后提示的端口是 `15001`，那么您就在浏览器中访问 `http://192.168.1.100:15001`。

现在，您已经成功部署了 PPPanel！可以开始享受它带来的便捷容器管理体验了。如果想了解如何使用面板的各项功能，请参考创建第一个应用。