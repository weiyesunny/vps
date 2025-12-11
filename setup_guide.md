# 个人代理服务器搭建指南 (DMIT + Debian + Xray + REALITY)

这是一个基于你所提供的基础设施规划的详细搭建指南。

## 1. 方案评估与建议

你目前的计划非常稳健，属于“高性能 + 高稳定性”的组合。

*   **VPS (DMIT)**: DMIT 是目前公认针对中国大陆连接质量最好的商家之一（尤其是 CN2 GIA 线路）。
    *   **建议**: 购买时请务必确认线路类型。如果是美西（LAX），请购买 **LAX.Pro** 系列（走 CN2 GIA），不要买 LAX.Eyeball（普通线路，晚高峰会卡）。如果是香港（HKG），同样建议 Pro 系列，虽然贵但延迟极低。
*   **域名 (Porkbun + Cloudflare)**: 这里的组合很标准。
    *   **注意**: 既然选用了优质线路的 DMIT，**通常不建议**开启 Cloudflare 的 CDN (小黄云代理模式)，因为这会让你原本昂贵的 CN2 GIA 线路变成普通的 Cloudflare 线路，速度反而变慢。
    *   **策略**: 我们将使用 Cloudflare 做单纯的 DNS 解析（灰云模式），或者作为备用方案。
*   **系统 (Debian)**: 强烈推荐 Debian 11 或 12。相比 CentOS，它更轻量、软件源更新更及时，是目前代理服务器的主流选择。
*   **软件 (Xray)**: 目前最强的核心。我们将采用 **VLESS + Vision + REALITY** 协议。这是目前性能最强（几乎无损耗）且抗封锁能力最好的协议。

---

## 2. 准备工作

1.  **购买 VPS**: 在 DMIT 后台获取服务器 IP 地址 (例如: `1.2.3.4`) 和 `root` 密码。
2.  **域名解析**:
    *   登录 Cloudflare 面板。
    *   添加一条 **A 记录**。
    *   Name (名称): `vps` (或者你喜欢的前缀，比如 `s1`)。
    *   Content (内容): 填入你的 VPS IP `1.2.3.4`。
    *   **Proxy status (代理状态)**: **必须关闭** (也就是变成灰色的 "DNS Only")。*注意：REALITY 协议不需要域名解析其实也能用，但为了方便记忆和管理，解析一下更好。*

---

## 3. 服务器端部署 (SSH 操作)

请使用终端 (macOS/Linux) 或 PuTTY/Xshell (Windows) 连接你的 VPS：
`ssh root@1.2.3.4`

### 第一步：基础环境更新与优化

```bash
# 更新软件包列表并升级系统
apt update && apt upgrade -y

# 安装常用工具 (编辑器、curl等)
apt install curl wget nano socat -y

# 开启 BBR 拥塞控制 (对速度提升极其重要)
echo "net.core.default_qdisc=fq" >> /etc/sysctl.conf
echo "net.ipv4.tcp_congestion_control=bbr" >> /etc/sysctl.conf
sysctl -p

# 检查 BBR 是否开启 (输出应包含 bbr)
lsmod | grep bbr
```

### 第二步：安装 Xray 核心

我们将使用官方脚本安装：

```bash
bash -c "$(curl -L https://github.com/XTLS/Xray-install/raw/main/install-release.sh)" @ install
```

### 第三步：生成必要的密钥

Xray 的 REALITY 协议需要一对密钥。在终端执行：

```bash
xray x25519
```

**请务必保存输出的内容！** 你会看到两行：
*   `Private Key`: (私钥，填入服务器配置，**绝对保密**)
*   `Public Key`: (公钥，填入客户端配置)

### 第四步：配置 Xray

使用 nano 编辑配置文件：

```bash
nano /usr/local/etc/xray/config.json
```

**清空原有内容，粘贴以下配置 (注意修改中文备注部分):**

```json
{
  "log": {
    "loglevel": "warning"
  },
  "inbounds": [
    {
      "port": 443,
      "protocol": "vless",
      "settings": {
        "clients": [
          {
            "id": "REPLACE_WITH_YOUR_UUID", 
            "flow": "xtls-rprx-vision"
          }
        ],
        "decryption": "none"
      },
      "streamSettings": {
        "network": "tcp",
        "security": "reality",
        "realitySettings": {
          "show": false,
          "dest": "www.microsoft.com:443",
          "xver": 0,
          "serverNames": [
            "www.microsoft.com",
            "microsoft.com"
          ],
          "privateKey": "REPLACE_WITH_YOUR_PRIVATE_KEY",
          "shortIds": [
            "1688",
            "4433"
          ]
        }
      },
      "sniffing": {
        "enabled": true,
        "destOverride": [
          "http",
          "tls",
          "quic"
        ]
      }
    }
  ],
  "outbounds": [
    {
      "protocol": "freedom",
      "tag": "direct"
    },
    {
      "protocol": "blackhole",
      "tag": "block"
    }
  ]
}
```

**修改说明：**
1.  `REPLACE_WITH_YOUR_UUID`: 在终端运行 `xray uuid` 生成一个新的 UUID 并填入。
2.  `REPLACE_WITH_YOUR_PRIVATE_KEY`: 填入刚才 `xray x25519` 生成的 **Private Key**。
3.  `dest` 和 `serverNames`: 这里使用的是偷取微软的证书（伪装）。你也可以改为 `www.apple.com` 或 `www.amazon.com` 等国外大厂域名。

按 `Ctrl+O` 保存，`Enter` 确认，`Ctrl+X` 退出。

### 第五步：重启并检查服务

```bash
# 重启 Xray
systemctl restart xray

# 查看状态 (确保是 active (running))
systemctl status xray
```

---

## 4. 客户端配置 (以 Windows v2rayN 为例)

1.  **服务器地址 (address)**: 填入你的 VPS IP (或者你解析的域名 `vps.yourdomain.com`)。
2.  **端口 (port)**: `443`
3.  **用户 ID (id)**: 填入上面的 UUID。
4.  **流控 (flow)**: 选择 `xtls-rprx-vision`。
5.  **传输协议 (network)**: `tcp`
6.  **伪装类型 (type)**: `none`
7.  **传输层安全 (tls)**: `reality`
8.  **SNI**: `www.microsoft.com` (必须与服务器配置的 serverNames 里的其中一个一致)。
9.  **Fingerprint (指纹)**: 选择 `chrome`。
10. **PublicKey**: 填入 `xray x25519` 生成的 **Public Key**。
11. **ShortId**: `1688` (填入服务器配置里 shortIds 中的一个)。
12. **SpiderX**: 空置。

---

## 5. 常见问题排查

*   **连不上？**
    *   检查 VPS 防火墙是否放行了 443 端口。在 Debian 上如果是 UFW：
        `ufw allow 443`
    *   确认 Cloudflare 里的云朵是**灰色**的。
    *   确认客户端的 Public Key 是否填错（最常见的错误）。
*   **关于 CDN**:
    *   如果为了救急（IP 被封），你可以修改配置为 VLESS+WS+TLS，然后开启 Cloudflare 的小黄云。但在 IP 正常时，REALITY 是最优解。
*   **安全建议**:
    *   不要与他人分享节点。
    *   定期更新 VPS 系统 (`apt upgrade`)。

此方案在 DMIT 线路的加持下，观看 4K/8K 视频通常非常流畅。
