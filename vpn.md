# VLESS 协议 VPN 创建及证书生成

本指南详细介绍了如何在 Linux 服务器上从零开始安装 V2Ray，并配置安全性极高的 VLESS + TLS 协议。适用于 Ubuntu 等 Linux 系统。

---

## 0. 前提条件

在开始之前，请确保你具备以下条件：

### 📋 服务器要求

- **一台公网 VPS**：需要拥有公网 IP 地址，常见提供商有 Linode、DigitalOcean、Vultr 等
- **操作系统**：Ubuntu 20.04 LTS / 22.04 LTS 或 Debian 11+ 推荐
- **网络连接**：SSH 可访问，权限：需要 root 或 sudo 权限

### 🌐 域名准备

- **购买域名**：从 Namecheap、阿里云、腾讯云等域名注册商购买 或者申请一个免费域名绑定你的服务器ip
- **验证方式**：通过 `ping` 或 `nslookup` 确保 DNS 已生效

```bash
# 验证域名解析
nslookup example.com
# 或
dig example.com
```


### ✅ 配置清单

| 项目 | 示例 | 说明 |
|------|------|------|
| VPS IP | `123.45.67.89` | 服务器公网地址 |
| 域名 | `example.com` | 用于 TLS 证书与客户端连接 |
| UUID | `550e8400-e29b-41d4-a716-446655440000` | 客户端身份标识 |
| 端口 | `443` | VLESS 监听端口 |

---

## 1. 安装 V2Ray

VLESS 协议是 V2Ray 的核心组件。推荐使用官方维护的安装脚本，它能确保你获取到最新且最稳定的版本。

### 1.1 使用脚本安装（推荐）

执行以下命令，脚本会自动处理依赖并完成安装：

```bash
bash <(curl -s -L https://git.io/v2ray.sh)
```

### 1.2 手动安装（备选）

如果你更喜欢手动控制流程，请按照下列步骤进行：

**下载并解压：**

```bash
wget https://github.com/v2ray/v2ray-core/releases/latest/download/v2ray-linux-64.zip
unzip v2ray-linux-64.zip
```

**移动文件到系统路径：**

```bash
sudo mv v2ray /usr/local/bin/
sudo chmod +x /usr/local/bin/v2ray
```

---

## 2. 生成 UUID

VLESS 使用 UUID 作为唯一的身份验证标识。在配置前，请先生成一个：

```bash
cat /proc/sys/kernel/random/uuid
```

> 💡 **提示**：请妥善保管此 ID，它是你连接服务器的唯一凭证。

---

## 3. 配置 VLESS 协议

### 3.1 配置文件路径

V2Ray 的默认配置文件通常位于 `/etc/v2ray/config.json`。

### 3.2 配置示例

请根据实际情况修改配置中的 UUID 和域名路径：

```json
{
  "inbounds": [
    {
      "port": 443,
      "protocol": "vless",
      "settings": {
        "clients": [
          {
            "id": "你的_UUID_在此",
            "level": 0
          }
        ],
        "decryption": "none"
      },
      "streamSettings": {
        "network": "tcp",
        "security": "tls",
        "tlsSettings": {
          "certificates": [
            {
              "certificateFile": "/etc/letsencrypt/live/你的域名/fullchain.pem",
              "keyFile": "/etc/letsencrypt/live/你的域名/privkey.pem"
            }
          ]
        }
      }
    }
  ],
  "outbounds": [
    {
      "protocol": "freedom"
    }
  ],
  "log": {
    "loglevel": "warning"
  }
}
```

### 3.3 配置字段说明

| 字段 | 说明 |
|------|------|
| `port` | VLESS 服务监听端口，通常使用 443（HTTPS） |
| `protocol` | 协议类型，应为 `vless` |
| `id` | 客户端唯一身份标识（UUID） |
| `decryption` | 解密方式，VLESS 中设置为 `none` |
| `network` | 传输层协议，可为 `tcp` 或 `ws`（WebSocket） |
| `security` | 安全协议，应为 `tls` |

---

## 4. 获取 SSL/TLS 证书

VLESS 必须配合 TLS 使用才能发挥最大安全性。推荐使用 Let's Encrypt 的免费证书。

### 4.1 安装 Certbot

```bash
sudo apt update
sudo apt install -y certbot
```

### 4.2 申请 Let's Encrypt 证书

将 `example.com` 替换为你的域名：

```bash
sudo certbot certonly --standalone -d example.com
```

命令执行后，证书将被保存在以下位置：

| 文件 | 路径 |
|------|------|
| **证书** | `/etc/letsencrypt/live/example.com/fullchain.pem` |
| **私钥** | `/etc/letsencrypt/live/example.com/privkey.pem` |

---

## 5. 服务管理

### 5.1 启动与自启

**启动 V2Ray 服务：**

```bash
sudo systemctl start v2ray
```

**设置开机自启：**

```bash
sudo systemctl enable v2ray
```

### 5.2 状态检查

验证服务是否正常运行（确保显示为 `active (running)`）：

```bash
sudo systemctl status v2ray
```

**查看实时日志：**

```bash
sudo journalctl -u v2ray -f
```

---

## 6. 常见注意事项

### 🔒 防火墙配置

确保服务器防火墙（如 UFW 或云服务商的安全组）已放行 **443 端口** 或者直接关闭防火墙：

```bash
sudo ufw allow 443/tcp
sudo ufw reload
```

### 🔄 证书续期

Let's Encrypt 证书有效期为 **90 天**。建议设置自动续期：

```bash
sudo certbot renew --dry-run    # 测试续期流程
sudo certbot renew              # 执行续期
```

或通过 cron 定时任务自动续期（每月运行一次）：

```bash
0 0 1 * * certbot renew --quiet
```

### 📱 客户端设置

- 客户端的流控 (Flow) 在使用单纯 TLS 时通常留空
- 确保客户端的 UUID 与服务器配置中的 UUID 完全一致
- 客户端需要能够解析你的域名（DNS 正确解析）

---

## 相关命令速查表

```bash
# 生成新 UUID
uuidgen

# 启动/停止/重启 V2Ray
sudo systemctl start v2ray
sudo systemctl stop v2ray
sudo systemctl restart v2ray

# 查看证书信息
sudo certbot certificates

# 手动续期证书
sudo certbot renew

# 检查证书过期时间
openssl x509 -noout -dates -in /etc/letsencrypt/live/example.com/cert.pem
```

---

## 常见问题排查

| 问题 | 解决方案 |
|------|----------|
| 服务无法启动 | 检查配置文件语法：`v2ray test -c /etc/v2ray/config.json` |
| 客户端无法连接 | 确认防火墙放行 443 端口，检查域名 DNS 解析 |
| 证书错误 | 确认证书路径正确，证书未过期 |
| 日志显示错误 | 查看详细日志：`sudo journalctl -u v2ray -e` |

---

## 7. Clash 客户端配置

### 7.1 Clash 配置文件格式（YAML）

Clash 是一个强大的代理客户端，支持 VLESS 协议。以下为简单配置示例（可以再rules里面定义转发规则）：

```yaml
port: 7890
socks-port: 7891
allow-lan: false
mode: rule
log-level: info
ipv6: false

external-controller: 127.0.0.1:9090

proxies:
  - name: vless-ws
    type: vless
    server: 你的域名
    port: 443
    uuid: 你的uuid
    network: ws
    tls: true
    udp: true
    servername: 你的域名
    ws-opts:
      path: /v2ray

proxy-groups:
  - name: PROXY
    type: select
    proxies:
      - vless-ws
      - DIRECT

rules:
  - GEOIP,CN,DIRECT
  - IP-CIDR,0.0.0.0/0,PROXY
```

### 7.2 Clash 配置说明

| 字段 | 说明 |
|------|------|
| `port` | HTTP 代理监听端口 |
| `socks-port` | SOCKS5 代理监听端口 |
| `mixed-port` | HTTP 和 SOCKS5 混合端口 |
| `allow-lan` | 是否允许局域网访问 |
| `server` | VLESS 服务器地址（你的域名） |
| `uuid` | VLESS 客户端 ID（与服务器配置保持一致） |
| `tls` | 是否启用 TLS |
| `skip-cert-verify` | 是否跳过证书验证（不推荐设为 true） |
| `network` | 传输协议（tcp 或 ws） |

### 7.3 快速使用步骤

**Windows 系统（Clash for Windows）：**

1. 下载 Clash for Windows（[GitHub Release](https://github.com/Fndroid/clash_for_windows_pkg/releases)）
2. 安装并启动应用
3. 在"Profiles"标签页中导入上述配置文件（或直接粘贴配置内容）
4. 在"General"标签页中启用"System Proxy"
5. 选择代理组验证连接状态

**macOS 系统（ClashX）：**

1. 下载 ClashX（[GitHub Release](https://github.com/yichengchen/clashX/releases)）
2. 安装后点击菜单栏图标
3. 点击"管理配置" -> "编辑配置" 并粘贴配置内容
4. 选择"打开Clashx" 启动代理

**Linux 系统（Clash 核心 + 管理面板）：**

```bash
# 下载 Clash 核心
wget https://github.com/Dreamacro/clash/releases/download/v1.17.0/clash-linux-amd64-v1.17.0.gz
gunzip clash-linux-amd64-v1.17.0.gz
chmod +x clash-linux-amd64-v1.17.0

# 创建配置文件目录
mkdir -p ~/.config/clash
cp config.yaml ~/.config/clash/

# 启动 Clash
./clash-linux-amd64-v1.17.0 -d ~/.config/clash/

# 访问管理面板（默认）
# http://127.0.0.1:9090/ui
```

### 7.4 Clash 配置生成工具（可选）

在线工具可以帮助快速生成 Clash 配置：

- [ACL4SSR](https://acl4ssr-sub.github.io/)
- [Clash Online Config](https://clash-online-config.vercel.app/)

输入你的 VLESS 协议订阅链接或手动配置参数即可自动生成配置文件。

---

## 8. 订阅链接格式（高级用法）

Clash 也支持通过订阅链接动态获取配置。VLESS 订阅格式示例：

```
vless://UUID@example.com:443?type=tcp&security=tls&sni=example.com#VLESS-Server
```

在 Clash 中可使用"Subscribe"功能导入此链接，自动获取最新配置。

---
