# 在 1Panel 环境下新增 REALITY 节点的完整操作手册

> 适用场景：已有一台装有 1Panel 的 VPS，需要再加一台新机器，部署 VLESS + REALITY 节点，
> 并让它的 443 端口对外表现为一个正常的 HTTPS 站点。
>
> 本文所有凭据、域名、IP 均为占位符，不含任何真实信息，可安全提交到公开仓库。
>
> 最后更新：基于两台真实 VPS（美国西海岸，同一 IDC 不同机房）的完整部署与调优过程整理，
> 所有数据均为实测。

---

## 0. 先看这一节：版本约束

**服务器 Xray 必须固定为 `26.6.27`，不要升级到 `26.7.11` 及以上。**

这是整个部署里最容易踩、也最难排查的坑，务必先读。

### 现象

Xray 升级到 26.11.9 后，服务端一切正常（xray 客户端能连、TLS 握手正常、回落页面正常），
但 **mihomo / FlClash 全部认证失败**：

```
mihomo 日志：REALITY Authentication: false
服务端日志：REALITY: processed invalid connection from <ip>: authentication failed
客户端表现：测速 503 / Timeout，切换节点后完全无法上网
```

### 根因

**确定的部分（A/B 实测）**：同一组凭据、同一份配置，只换服务端二进制：

| 服务端版本 | mihomo 结果 | delay API |
|---|---|---|
| 26.11.9 | `Authentication: false` | 503 |
| 26.6.27 | `Authentication: true, AEAD: *gcm.GCM` | 200 / 526–737ms |

**推测的部分**：`26.7.11+` 对 REALITY 握手做了向后不兼容的变更。往上排查时有两个
方向的说法，都能对上现象，但未逐一验证到代码级：

1. 新增 `minClientVer` 校验（默认 `26.3.27`），而 mihomo 在 TLS REALITY 实现里
   把客户端版本硬编码成 `1.8.2`，`1.8.2 < 26.3.27` 被判过低；
2. 新增后量子能力协商（`mlkem768` / `mldsa65`），与 mihomo 的
   `X25519MLKEM768` 支持度不匹配（mihomo 自己会打印
   `is using X25519MLKEM768 for TLS' communication: false`）。

相关 issue：`MetaCubeX/mihomo#3039`、`XTLS/Xray-core#6477`。

> 结论对实践没影响：**能连 / 不能连与具体机制无关，只与版本有关**。
> 所以处置方式就是固定版本，不要去调 `minClientVer` 之类的参数。

### 已实测无效的规避手段

以下方法全部试过，都不能解决，不要再浪费时间：

| 尝试 | 结果 |
|---|---|
| 服务端加 `minClientVer` / `maxClientVer` / `maxTimeDiff` | 仍失败 |
| 客户端加 `support-x25519mlkem768: true` | 仍失败 |
| 去掉 `flow: xtls-rprx-vision` | 仍失败 |
| 更换 `client-fingerprint`（chrome/firefox/safari/ios/edge/random） | 全部失败 |
| 换新生成的密钥对 | 仍失败 |
| 调整 systemd 限制（User / CapabilityBoundingSet / NoNewPrivileges） | 无关 |

### 唯一有效方案

服务端降级并固定在 `26.6.27`，同时**保留旧二进制备份**：

```bash
# 备份当前版本（先备份，再降级）
cp -a /usr/local/bin/xray /usr/local/bin/xray.$(/usr/local/bin/xray version | awk '{print $2}').bak

# 降级
bash -c "$(curl -L https://github.com/XTLS/Xray-install/raw/main/install-release.sh)" @ install --version 26.6.27

# 验证
/usr/local/bin/xray version | head -1     # 必须是 26.6.27
systemctl restart xray
systemctl is-active xray
```

> 验证过：**同一组凭据、同一份配置，仅服务端版本不同**
> `26.11.9` → `Authentication: false`（503）
> `26.6.27` → `Authentication: true`（200 / 590ms）

因此部署时**直接安装 26.6.27**，不要用"最新版"。

### ⚠️ 备份文件会被后续操作清掉

实测踩过：降级时把 26.11.9 备份到了
`/root/xray-bin-swap-<时间戳>/xray-26.11.9.bak`，但后来执行了一次官方安装脚本，
`/usr/local/bin/xray.*.bak` 就被覆盖/清掉了。

**做法建议**：备份**不要**放在 `/usr/local/bin/` 里，放到 `/root/` 下的独立目录：

```bash
BK=/root/xray-bin-swap-$(date +%Y%m%d-%H%M%S)
mkdir -p $BK
cp -a /usr/local/bin/xray $BK/xray-$(/usr/local/bin/xray version | awk '{print $2}').bak
chmod 600 $BK/*
echo "旧二进制备份: $BK"
```

回滚：

```bash
systemctl stop xray
cp -a $BK/xray-26.11.9.bak /usr/local/bin/xray
chmod 755 /usr/local/bin/xray
systemctl start xray
```

> 但**不建议回滚到 26.11.9**，因为那会让 mihomo / FlClash 全部无法认证。
> 这个备份的意义是"万一新版有别的用处"或"未来 mihomo 修好后升级用"。

---

## 1. 架构总览

一台节点的最终形态：

```
公网 ──┬─→ :443   OpenResty 容器（1Panel 管理）→ 伪装站点，真实 Let's Encrypt 证书
       │
       └─→ :8443  Xray（systemd）→ REALITY，dest 指向自己域名的 :443
```

- **443 端口**：一个看起来完全正常的静态站点，带有效证书、正常首页、正常 404。
  任何不持有 REALITY 凭据的访问者（包括主动探测）看到的都是这个站点。
- **8443 端口**：REALITY 端口。认证失败的连接会被**转发到自己的 443**，
  表现和直接访问站点一致，不会暴露异常。
- `dest` / `serverNames` **必须指向自己的域名**，不能指向 `www.cloudflare.com` 之类的公共站点。
  否则 SNI 与 IP 归属不一致（自己机器是 IDC 的 AS，Cloudflare 是 AS13335），
  主动探测很容易发现异常。

---

## 2. 前置准备

### 2.1 域名与 DNS

准备一个子域名，A 记录指向新机器 IP。

```bash
# 确认解析已生效，且返回的是本机 IP
getent ahostsv4 <DOMAIN>
```

> 域名解析必须**先于**证书申请完成，否则 acme.sh 会失败。

### 2.2 记录关键信息

部署前先建一个只读目录保存凭据，避免散落：

```bash
mkdir -p /root/.<node>-secrets && chmod 700 /root/.<node>-secrets
```

后续所有生成的值都写进这里，**这是唯一权威来源**。

### 2.3 确认系统信息

```bash
uname -r                                   # 内核版本，决定 BBR 可用性
ip -br link show                           # 网卡名（下文以 ens7 为例，以实际为准）
ip route show default                      # 默认路由网卡
grep -c '^processor' /proc/cpuinfo         # CPU 核心数，影响 netdev_budget
sysctl -n net.ipv4.tcp_available_congestion_control   # 应包含 bbr
```

**把网卡名记下来**，后面 `fq-codel.service` 和所有 `tc` 命令都要用。识别方法：

```bash
ip -br link show | awk '$2=="UP"{print $1}'      # 状态为 UP 的
ip route show default | awk '{print $5}'         # 默认路由走的那个才是上行网卡
```

典型输出：

```
lo               UNKNOWN
ens7             UP             52:54:d4:ea:da:7d <BROADCAST,MULTICAST,UP,LOWER_UP>
docker0          DOWN           5e:67:de:8a:37:df <NO-CARRIER,...>
```

这里 `ens7` 是上行网卡。`docker0` 和 `br-xxxx` 是 Docker 网桥，**不要**给它设 qdisc。

**记录调优前的基线数据**，否则事后无法证明调优有效：

```bash
BK=/root/sysctl-tuning-$(date +%Y%m%d-%H%M%S)
mkdir -p $BK
cp -a /etc/sysctl.d/99-vps-tuning.conf $BK/ 2>/dev/null || true

# 关键参数原值
for k in net.ipv4.tcp_notsent_lowat net.core.default_qdisc net.ipv4.tcp_wmem \
         net.core.netdev_budget net.ipv4.tcp_fin_timeout net.ipv4.ip_local_port_range; do
  printf "%-36s = %s\n" "$k" "$(sysctl -n $k)"
done | tee $BK/original-values.txt

# TCP 统计基线（后续用来算增量）
nstat -az | grep -E '^TcpOutSegs|^TcpRetransSegs|TcpExtTCPLostRetransmit' | tee $BK/tcp-stats-baseline.txt

# 当前实际 qdisc
echo "actual_qdisc=$(tc qdisc show dev ens7 | head -1 | awk '{print $2}')" | tee -a $BK/original-values.txt

echo "基线已保存到 $BK"
```

> 命令输出里的**第二列是"自上次读取以来的增量"**，不是累计值。要看累计值用
> `nstat -az`（`-a` 显示绝对值）。这个区别很容易搞混。

### 2.4 端口规划

部署前先确认端口不冲突。这套方案的端口分配：

| 端口 | 用途 | 谁监听 |
|---|---|---|
| 22 | SSH | sshd |
| 80 | HTTP / 证书续期 | OpenResty 容器 |
| 443 | 伪装站点 HTTPS | OpenResty 容器 |
| 8443 | REALITY | xray（systemd） |
| 39920 | 1Panel 面板 | 1panel |

检查是否被占用：

```bash
ss -lntp | grep -E ':(80|443|8443|39920)\s'
```

> **443 必须留给 OpenResty，REALITY 走 8443。** 如果 REALITY 也占 443，
> `dest` 指向自己域名时就会形成环路（xray 转发到自己的 443 → 又是 xray）。
> REALITY 监听非 443 端口时 xray 会打印一条 GFW 警告，属正常。

---

## 3. 安装 1Panel

```bash
curl -sSL https://resource.fit2cloud.com/1panel/package/quick_start.sh -o quick_start.sh
bash quick_start.sh
```

安装时注意：

- 面板端口建议改到非常用端口（如 `39920`），避免与 80/443 冲突
- 安装脚本会**自动创建** `/usr/local/bin/docker-compose`，不需要手动建软链
- 安装完成后用 `1pctl user-info` 查看访问地址、安全入口、用户名

```bash
1pctl user-info
# 输出示例：
#   Panel address: http://<IP>:39920/<安全入口>
#   Panel user: <username>
#   Panel password: ********
```

### 3.1 立即修改默认密码

1Panel 安装脚本分配的密码是**固定默认值**（不是随机串），而且写在
`1pctl user-info` 里明文可取。这是最容易忽略的安全缺口。

```bash
# 交互式修改（推荐）
1pctl update password

# 顺便看一眼当前用户名和入口
1pctl user-info
```

`1pctl` 的可用命令：

```bash
1pctl version            # v1.10.34-lts
1pctl status             # 服务状态
1pctl update password    # 改密码
1pctl update port        # 改面板端口
1pctl update username    # 改用户名
1pctl reset              # 重置系统（危险）
```

> ⚠️ `1pctl update password` 是**交互式**的，不能通过 stdin 管道喂值
> （实测 `printf 'x\nx\n' | 1pctl update password` 会失败）。要么手动输，
> 要么在面板 UI 里改。

### 3.2 关于防火墙：默认是关的

这点必须知道，否则会误以为"面板里加了规则就安全了"。

实测 1Panel 装好后：

```bash
ufw status              # Status: inactive
systemctl is-active firewalld   # inactive
iptables -S INPUT       # -P INPUT ACCEPT
```

即**系统防火墙完全放行**，端口对公网直接可达。1Panel 面板里的「防火墙」
菜单写的是它自己的 `firewalls` 表（默认 0 条规则），**不等于**系统防火墙已启用。

因此若要收紧：

```bash
# 二选一，别同时开
ufw allow 22/tcp
ufw allow 39920/tcp      # 面板端口
ufw allow 8443/tcp       # REALITY
ufw allow 80,443/tcp     # 站点与证书续期
ufw enable
```

> 云厂商安全组是另一层，需要单独在网页控制台配。两层都要放行 8443。

### 已知无害报错

首次启动时 1Panel 日志里可能出现：

```
init port forward failed, err: chain enabled
```

这是 iptables 链已存在导致的幂等性报错，**不影响功能**，可以忽略。

---

## 4. 部署伪装站点

### 4.1 安装 OpenResty

在 1Panel 面板 → 应用商店 → 安装 **OpenResty**。

安装完成后确认容器已运行：

```bash
docker ps --format '{{.Names}}\t{{.Image}}\t{{.Status}}'
# 1Panel-openresty-xxxx  1panel/openresty:1.21.4.3-3-3-focal  Up
```

> 容器名后缀是随机的，下文用 `1Panel-openresty-xxxx` 表示，实际操作时替换成真实名字。
> 取真实名字：
>
> ```bash
> docker ps --filter name=1Panel-openresty --format '{{.Names}}'
> ```

⚠️ **1Panel 面板里可以用，但底层是 OpenResty，不是 Nginx。** 所以：

- `docker exec <容器> openresty -t` 校验，`-s reload` 重载
- 日志路径在容器内是 `/var/log/nginx/`，宿主机在
  `/opt/1panel/apps/openresty/openresty/log/`
- 站点 conf 里写的 `root /www/sites/...` 是**容器内路径**，宿主机不要照抄去 `ls`

### 4.2 创建站点

面板 → 网站 → 创建网站，类型选**静态网站**，域名填 `<DOMAIN>`，开启 HTTPS。

创建后，宿主机上的实际路径为：

```
/opt/1panel/apps/openresty/openresty/www/sites/<DOMAIN>/
├── index/          # 站点根目录
│   ├── index.html
│   └── 404.html
├── ssl/
│   ├── fullchain.pem
│   └── privkey.pem
└── log/
    ├── access.log
    └── error.log
```

站点 Nginx 配置在：

```
/opt/1panel/apps/openresty/openresty/conf/conf.d/<DOMAIN>.conf
```

> 注意：容器内路径是 `/www/sites/...`，宿主机是
> `/opt/1panel/apps/openresty/openresty/www/sites/...`，两者通过 volume 映射。
> 修改文件用宿主机路径，用 `docker exec` 进容器时用容器内路径。

**如果面板创建站点失败**（比如数据库状态异常），可以直接写文件 + 注册数据库：

```bash
W=/opt/1panel/apps/openresty/openresty/www/sites/<DOMAIN>
mkdir -p $W/index $W/ssl $W/log
# 然后按 4.3 放证书、4.4 放首页、4.5 写 conf
```

> 这样建出来的站点面板 UI 里可能不显示，但**功能完全正常**，nginx 只认
> `conf/conf.d/*.conf`。要让面板也能管理，需要往
> `/opt/1panel/db/1Panel.db` 的 `websites` / `website_domains` /
> `website_ssls` 三张表插记录——这属于绕过面板，不建议常规使用。

### 4.3 申请证书

1Panel 面板 → 网站 → 证书 → 申请 Let's Encrypt（HTTP 校验）。

申请成功后，acme.sh 的记录会是：

```bash
ls /root/.acme.sh/*_ecc
# /root/.acme.sh/<DOMAIN>_ecc
```

关键配置（`/root/.acme.sh/<DOMAIN>_ecc/<DOMAIN>.conf`）：

```ini
Le_Webroot='/opt/1panel/apps/openresty/openresty/root'
Le_Keylength='ec-256'
Le_API='https://acme-v02.api.letsencrypt.org/directory'
Le_RealKeyPath='/opt/1panel/apps/openresty/openresty/www/sites/<DOMAIN>/ssl/privkey.pem'
Le_RealFullChainPath='/opt/1panel/apps/openresty/openresty/www/sites/<DOMAIN>/ssl/fullchain.pem'
Le_ReloadCmd='__ACME_BASE64__START_...__ACME_BASE64__END_'   # base64 编码的重载命令
Le_NextRenewTimeStr='<下次续期时间>'
```

`Le_ReloadCmd` 解码后是容器内的重载命令，形如：

```
docker exec 1Panel-openresty-xxxx openresty -s reload
```

> 注意这里写的是**容器名**。如果以后重建 OpenResty 容器导致后缀变化，
> 续期时 reload 会失败（但证书文件本身能更新，nginx 会在下次重启时加载）。
> 从这个角度看，`ssl_protocols` 等配置改完之后重载一次并确认生效，
> 比等到续期时才发现问题要好。

自动续期由 root crontab 完成，**不需要额外配置**：

```bash
crontab -l | grep acme
# 51 1,7,13,19 * * * "/root/.acme.sh"/acme.sh --cron --home "/root/.acme.sh" > /dev/null
```

> 1Panel 安装时会自动写这条 cron。如果 `crontab -l` 里没有，说明 acme 没接管，
> 需要手动补，否则证书 90 天后就过期了。

> 如果面板里申请证书失败，可以手动用 acme.sh 走 webroot 方式签发，
> webroot 必须是 `/opt/1panel/apps/openresty/openresty/root`（该目录已映射到容器
> 的 `/usr/share/nginx/html`，站点配置里 `/.well-known/acme-challenge` 也指向它）。
>
> ⚠️ 这个 webroot 目录**不能删**。哪怕换了别的方式申请证书，
> 站点 conf 里的 `location ^~ /.well-known/acme-challenge { root /usr/share/nginx/html; }`
> 仍指向它，删了续期就会 404。

检查证书有效期：

```bash
openssl x509 -in /opt/1panel/apps/openresty/openresty/www/sites/<DOMAIN>/ssl/fullchain.pem \
  -noout -subject -issuer -dates
```

实测输出形如：

```
subject=CN = <DOMAIN>
issuer=C = US, O = Let's Encrypt, CN = YE1
notBefore=Nov 26 23:39:28 2026 GMT
notAfter=Feb 24 23:39:27 2027 GMT          # 90 天有效
```

同时看 acme.sh 自己记录的下次续期时间（约为签发后 60 天）：

```bash
grep -E 'Le_NextRenewTimeStr|Le_Keylength' /root/.acme.sh/<DOMAIN>_ecc/<DOMAIN>.conf
# Le_NextRenewTimeStr='2027-01-26T19:38:15Z'
```

### 4.4 替换默认首页（重要）

**1Panel 新建站点的默认首页是「恭喜，站点创建成功！」，这是一个非常明显的特征，必须替换。**

准备两个页面放进站点根目录：

```bash
SITE=/opt/1panel/apps/openresty/openresty/www/sites/<DOMAIN>/index
cat > $SITE/index.html <<'HTML'
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Example Cloud</title>
<meta name="description" content="Managed infrastructure and colocation services.">
</head>
<body>
  <!-- 自行编写：建议做成一个普通的企业/云服务介绍页 -->
</body>
</html>
HTML

cat > $SITE/404.html <<'HTML'
<!DOCTYPE html>
<html lang="en"><head><meta charset="utf-8"><title>404 - Not Found</title></head>
<body><h1>404</h1><p>Page not found.</p></body></html>
HTML
```

**做法建议：**

- **每台机器用不同主题**（不同配色、不同业务描述、不同文案），避免多台机器首页哈希一致
- 页面要"像真的"：有标题、描述、favicon、内部链接、页脚
- 不要留空 div、不要留模板占位符、不要用框架默认页
- 参考实现：内联 CSS、深色主题、`max-width` 居中、包含 2–4 个「服务介绍」卡片

检查是否有遗留特征：

```bash
grep -riE '恭喜|站点创建成功|1panel|welcome to openresty' $SITE/ || echo "OK: 无特征"
```

### 4.5 TLS 硬化

编辑站点配置：

```bash
vim /opt/1panel/apps/openresty/openresty/conf/conf.d/<DOMAIN>.conf
```

关键点：

```nginx
server {
    listen 80;
    listen 443 ssl http2;
    server_name <DOMAIN>;

    root /www/sites/<DOMAIN>/index;
    index index.html;

    # 证书
    ssl_certificate     /www/sites/<DOMAIN>/ssl/fullchain.pem;
    ssl_certificate_key /www/sites/<DOMAIN>/ssl/privkey.pem;

    # 只保留 TLS1.2 / TLS1.3，去掉 TLS1.0/1.1
    ssl_protocols TLSv1.3 TLSv1.2;
    ssl_ciphers ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256;
    ssl_prefer_server_ciphers on;
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 10m;

    add_header Strict-Transport-Security "max-age=31536000" always;

    # HTTP 跳 HTTPS
    if ($scheme = http) {
        return 301 https://$host$request_uri;
    }

    error_page 404 /404.html;
    location = /404.html { internal; }

    # 保留，证书续期需要
    location ^~ /.well-known/acme-challenge {
        allow all;
        root /usr/share/nginx/html;
    }
}
```

> **千万不要删掉 `/.well-known/acme-challenge` 这一块**，否则证书无法自动续期。

**关于 `server_tokens`**：默认响应头会带 `server: openresty`。这本身不算强特征
（很多站点用 OpenResty），但如果希望更接近普通 Nginx，可以在 `http` 块或本站点
`server` 块加：

```nginx
server_tokens off;
```

> 加了也不会变成 `nginx`，只是不再暴露版本号。是否要加取决于你对指纹的要求，
> 不影响功能。

校验并重载：

```bash
docker exec 1Panel-openresty-xxxx openresty -t
# 预期：test is successful

docker exec 1Panel-openresty-xxxx openresty -s reload
```

重载后确认新配置真的生效（不要只看 `-t` 通过）：

```bash
curl -sI https://<DOMAIN>/ | head -3
# 预期：HTTP/2 200

# 确认 TLS1.0/1.1 已关闭（用 curl 看 exit code，见 7.1）
curl -sI --max-time 10 --tlsv1.1 --tls-max 1.1 "https://<DOMAIN>/" >/dev/null 2>&1
echo "exit=$?"    # 预期 35
```

---

## 5. 安装并配置 Xray

### 5.1 安装指定版本

```bash
bash -c "$(curl -L https://github.com/XTLS/Xray-install/raw/main/install-release.sh)" @ install --version 26.6.27
```

确认版本：

```bash
xray version | head -1      # 必须是 26.6.27
```

安装脚本的实际行为（已实测）：

| 场景 | 结果 |
|---|---|
| 当前已是 26.6.27 | 打印 `The current version is same as the specified version`，**什么都不做**，配置与服务文件均不变 |
| 当前是更高版本 | 下载指定版本覆盖二进制，**保留** `config.json` 和 `xray.service` |
| 全新安装 | 创建 `xray` 用户，生成 `{}` 空配置和标准 service 文件 |

> 覆盖前建议先备份原二进制（见第 0 节）。
>
> ⚠️ 安装脚本**不会**备份旧二进制。实测发现 `xray.26.11.9.bak` 这类文件需要
> 自己手动 `cp` 出来；脚本只覆盖 `/usr/local/bin/xray`。

**为什么不用不带 `--version` 的命令**：那会装最新版，直接踩第 0 节的坑。

### 5.2 生成 REALITY 凭据

```bash
UUID=$(xray uuid)
KEYS=$(xray x25519)
PRIVATE_KEY=$(echo "$KEYS" | grep -i 'PrivateKey'     | sed 's/.*: *//')
PUBLIC_KEY=$(echo  "$KEYS" | grep -iE 'PublicKey|Public key' | sed 's/.*: *//')
SHORT_ID=$(head -c 8 /dev/urandom | xxd -p)

cat > /root/.<node>-secrets/reality.env <<EOF
UUID=$UUID
PRIVATE_KEY=$PRIVATE_KEY
PUBLIC_KEY=$PUBLIC_KEY
SHORT_ID=$SHORT_ID
SNI=<DOMAIN>
PORT=8443
EOF

cat /root/.<node>-secrets/reality.env
```

> 不同 Xray 版本输出字段名不同：新版是 `Password (PublicKey)`，旧版是 `Public key`，
> 上面的正则已兼容两种（`grep -iE 'PublicKey|Public key'`）。
> **务必用私钥反推一次公钥校验**：
>
> ```bash
> xray x25519 -i "$PRIVATE_KEY"
> # 输出里的 PublicKey 必须和 $PUBLIC_KEY 完全一致
> ```
>
> 实测 `xray x25519` 输出三行：`PrivateKey` / `Password (PublicKey)` / `Hash32`。
> `Hash32` 没用，别拿去当 shortId。

**每台机器的凭据必须完全独立**，不要复用其他节点的 UUID / 密钥 / shortId。

**配置写完后先校验语法**，别等重启才发现：

```bash
xray run -test -config /usr/local/etc/xray/config.json
# 预期最后一行：Configuration OK.

# 旧式写法也兼容：xray -test -config ...
```

> 会看到一条 `[Warning] REALITY: Listening on non-443 ports may get your IP
> blocked by the GFW`。这是正常提示，因为我们故意把 REALITY 放在 8443
> （443 留给伪装站点），不影响使用。

### 5.3 写配置

`/usr/local/etc/xray/config.json`：

```json
{
  "log": {
    "loglevel": "warning",
    "access": "/var/log/xray/access.log",
    "error": "/var/log/xray/error.log"
  },
  "inbounds": [
    {
      "port": 8443,
      "listen": "0.0.0.0",
      "protocol": "vless",
      "settings": {
        "clients": [
          { "id": "<UUID>" }
        ],
        "decryption": "none"
      },
      "streamSettings": {
        "network": "tcp",
        "security": "reality",
        "realitySettings": {
          "show": false,
          "dest": "<DOMAIN>:443",
          "xver": 0,
          "serverNames": ["<DOMAIN>"],
          "privateKey": "<PRIVATE_KEY>",
          "shortIds": ["<SHORT_ID>"]
        }
      },
      "sniffing": {
        "enabled": false,
        "destOverride": ["http", "tls", "quic"]
      }
    }
  ],
  "outbounds": [
    { "protocol": "freedom",   "tag": "direct" },
    { "protocol": "blackhole", "tag": "block"  }
  ],
  "routing": {
    "rules": [
      { "type": "field", "ip": ["geoip:private"], "outboundTag": "block" }
    ]
  }
}
```

**配置要点：**

| 项 | 值 | 说明 |
|---|---|---|
| `flow` | **不设置** | `xtls-rprx-vision` 实测使 TTFB 增加约 0.65s，且对 mihomo 兼容性更差 |
| `dest` | `<DOMAIN>:443` | 必须是自己域名的 443，见第 1 节 |
| `serverNames` | `["<DOMAIN>"]` | 必须与 `dest` 的域名一致 |
| `xver` | `0` | 不做 PROXY protocol 透传 |
| `sniffing.enabled` | `false` | 只做纯转发，减少特征与开销 |
| `loglevel` | `warning` | debug 会刷大量日志，排查完记得改回 |

> `sniffing.enabled=false` 时 `destOverride` 不起作用，保留它只是留着以后要用时
> 不用再查写法。纯转发场景不需要嗅探。
>
> 需要按域名分流（比如让某些站走 direct）时才开 sniffing，代价是每个连接多一次
> 包解析。当前配置是"全部走 freedom"，所以关掉最省。

权限设置（**容易漏，漏了 xray 用户读不到配置**）：

```bash
chown root:xray /usr/local/etc/xray/config.json
chmod 640        /usr/local/etc/xray/config.json

# 目录也要对
chown root:xray /usr/local/etc/xray
chmod 750        /usr/local/etc/xray
```

> 实测权限：`/usr/local/etc/xray` 是 `root:xray 750`，`config.json` 是
> `root:xray 640`。官方安装脚本会自动设置，自己手写配置时要记得补。

**`geoip:private` 这条 routing 规则依赖 `geoip.dat`。** 官方安装脚本默认会装到
`/usr/local/share/xray/`：

```bash
ls /usr/local/share/xray/
# geoip.dat  geosite.dat
```

如果用 `--without-geodata` 安装过，这条规则会让 xray 启动失败
（`failed to load geoip`）。要么补装数据文件，要么删掉这条规则。

### 5.4 systemd 加固

`/etc/systemd/system/xray.service`：

```ini
[Unit]
Description=Xray Service
Documentation=https://xtls.github.io/
After=network.target nss-lookup.target

[Service]
User=xray
Group=xray
CapabilityBoundingSet=CAP_NET_ADMIN CAP_NET_BIND_SERVICE CAP_NET_RAW
AmbientCapabilities=CAP_NET_ADMIN CAP_NET_BIND_SERVICE CAP_NET_RAW
NoNewPrivileges=yes
UMask=0077
ExecStart=/usr/local/bin/xray run -config /usr/local/etc/xray/config.json
Restart=on-failure
RestartPreventExitStatus=23
LimitNPROC=10000
LimitNOFILE=1000000
RuntimeDirectory=xray
RuntimeDirectoryMode=0755

[Install]
WantedBy=multi-user.target
```

```bash
systemctl daemon-reload
systemctl enable --now xray
systemctl is-active xray
```

> 注意 `ExecStart` 用的是 `-config`（单横线），这是官方脚本的写法，不要改成 `-c`，
> 也不要在 `xray.service.d/` 之外直接改 `ExecStart`——`10-donot_touch_single_conf.conf`
> 会覆盖它。要改就改那个 drop-in 文件。

### 5.5 放行端口

```bash
# 本机防火墙（如果启用了 ufw/firewalld）
ufw allow 8443/tcp 2>/dev/null || true

# 云厂商安全组也需要放行 8443，这一步在网页控制台做
```

确认监听：

```bash
ss -lntp | grep 8443
```

---

## 6. 系统调优

### 6.1 为什么需要调优

跨境链路 RTT 通常 150–220ms，默认内核参数下 BBR 会表现得很差。
实测数据（优化前）：

| 指标 | 优化前 | 说明 |
|---|---|---|
| 累计重传率 | 1.69% ～ **4.66%** | 后者已属严重劣化 |
| `TCPLostRetransmit` | 最高 12 万次 | 重传的包**又**丢了 |
| 时延 p90 / max | 374 / 577ms | 明显尖峰 |

### 6.2 写入 sysctl

`/etc/sysctl.d/99-vps-tuning.conf`：

```ini
# ---------- 拥塞控制 ----------
net.core.default_qdisc = fq_codel
net.ipv4.tcp_congestion_control = bbr

# ---------- 发送侧 ----------
# 默认 4294967295 等于禁用限制，BBR 会把大量数据一次性推入网络
# 造成 RTT 抖动与重传。设为 >= 2x BDP
net.ipv4.tcp_notsent_lowat = 131072
# 默认 16384 起始对高 RTT 链路过小，BBR 拿不到足够数据填满 BDP
net.ipv4.tcp_wmem = 4096 65536 33554432

# ---------- 接收侧 ----------
net.ipv4.tcp_rmem = 4096 131072 33554432
net.core.rmem_max = 33554432
net.core.wmem_max = 33554432

# ---------- 队列与软中断 ----------
net.core.netdev_max_backlog = 16384
# 2 核机器 300 偏小，处理不及时会走 backlog 丢包
net.core.netdev_budget = 600
net.core.netdev_budget_usecs = 8000

# ---------- 连接管理 ----------
net.core.somaxconn = 8192
net.ipv4.tcp_max_syn_backlog = 8192
net.ipv4.tcp_fastopen = 3
net.ipv4.tcp_tw_reuse = 1
net.ipv4.tcp_fin_timeout = 15
# 代理并发出站多，扩大本地端口范围避免高峰期耗尽
net.ipv4.ip_local_port_range = 10240 65000

# ---------- 其他 ----------
net.ipv4.tcp_ecn = 0
net.ipv4.tcp_slow_start_after_idle = 0
net.ipv4.tcp_mtu_probing = 1
net.ipv4.tcp_sack = 1
net.ipv4.tcp_timestamps = 1
```

**`tcp_notsent_lowat` 取值怎么算**

这个值是"允许滞留在发送缓冲里、尚未交给网卡的上限"。设太小会限制吞吐
（应用被卡住写不进），设太大等于禁用（BBR 一次性推太多）。

按 2x BDP 估算：

```bash
# BDP(B) = 带宽(bps) / 8 × RTT(s)
# 例：50Mbps × 200ms → 50e6/8*0.2 = 1.25MB
python3 -c "print('BDP = %.0f KB' % (50e6/8*0.2/1024))"   # 1220 KB
```

131072（128KB）是保守值，适合百兆以内、RTT 200ms 左右的链路。
如果你的机器是 1Gbps 端口且实际能跑满，可以适当放大到 `262144`。

> 顺带说明：`tcp_sack` 和 `tcp_timestamps` 在主流内核上**默认就是 1**，
> 写进配置只是防止被其他调优脚本改掉，不是在"开启"什么新特性。

应用并验证：

```bash
sysctl -p /etc/sysctl.d/99-vps-tuning.conf

for k in net.ipv4.tcp_notsent_lowat net.core.default_qdisc \
         net.ipv4.tcp_wmem net.core.netdev_budget; do
  printf "%-34s = %s\n" "$k" "$(sysctl -n $k)"
done
```

### 6.3 qdisc 必须单独持久化（关键坑）

**`net.core.default_qdisc = fq_codel` 这一行可能不生效。**

原因：`systemd-networkd` 启动时会用自己的 qdisc 覆盖 sysctl 的全局默认值。
实测在两台机器上看到了两种不同结果，正好说明了这个不确定性：

| 机器 | `sysctl` 显示 | `tc qdisc show` 实际 | 说明 |
|---|---|---|---|
| A（2 网卡） | `fq` | `fq_codel` | sysctl 写 fq，实际却是 fq_codel（状态混乱） |
| B（1 网卡） | `fq` | `fq` | sysctl 生效了，但值本身不对（BBR + fq 过冲） |

**判断方法（唯一的权威来源是 `tc`，不是 `sysctl`）：**

```bash
echo "sysctl: $(sysctl -n net.core.default_qdisc)"
echo "实际  : $(tc qdisc show dev ens7 | head -1 | awk '{print $2}')"
# 两者不一致，就说明被覆盖了
```

**解决办法**：加一个 systemd unit，在网络就绪后强制设置。

`/etc/systemd/system/fq-codel.service`：

```ini
[Unit]
Description=Set fq_codel qdisc on WAN interfaces
After=network-online.target
Wants=network-online.target

[Service]
Type=oneshot
RemainAfterExit=yes
# 网卡名用第 2.3 节确认的实际名字。
# 只有一个物理网卡就只写一个，不要凭猜测写 ens7 ens8
ExecStart=/bin/sh -c 'for i in ens7 ens8; do tc qdisc replace dev $i root fq_codel || true; done'

[Install]
WantedBy=multi-user.target
```

> 列表里写了不存在的网卡不会报错（有 `|| true`），但会掩盖网卡名写错的问题。
> 建议先 `ip -br link show` 确认，只写实际存在的上行网卡。
> `lo` 和 `docker0` 不需要设置。

```bash
systemctl daemon-reload
systemctl enable --now fq-codel.service
systemctl is-active fq-codel.service
```

**验证持久化**（必须做，不要假设）：

```bash
# 1. 删掉 qdisc，让 unit 重建
tc qdisc del dev ens7 root 2>/dev/null
systemctl restart fq-codel.service
tc qdisc show dev ens7 | head -1     # 应为 fq_codel

# 2. 确认 networkd 重启后不会抢回
systemctl restart systemd-networkd
sleep 3
tc qdisc show dev ens7 | head -1     # 仍应为 fq_codel
```

### 6.4 为什么用 fq_codel 而不是 fq

机器 B（单网卡）的实测对比（同一台机器，切换 qdisc 前后，`ens7`）：

| 指标 | `fq`（优化前） | `fq_codel`（优化后） |
|---|---|---|
| 累计重传率 | **4.66%**（358021 / 7677432） | 窗口内降至约 2.8% |
| `TCPLostRetransmit` | **121665**（历史累计） | 增量 **0** |
| 时延 p90 / max | 374 / 577ms（有明显尖峰） | 563 / 564ms（p90 与 max 几乎重合） |
| 时延成功率 | 有波动 | 15/15 全成功 |

**怎么读这张表**：

- 重传率是**累计值 vs 窗口值**，不可直接相减。样本窗口只有几百个段，
  2.8% 的置信度不高，不要当成"降到 2.8%"。
- `TCPLostRetransmit` 的对比才是硬证据：这个计数器表示"重传出去的包**又**丢了"。
  优化前累计 12 万次，优化后新增 **0**。它归零说明链路不再持续劣化。
- 时延的 p90 与 max 几乎相等（563 vs 564），说明尖峰消失——这比平均值更有意义。

`fq` 会让 BBR 的 pacing 过冲，在高 RTT 链路上把大量重传包打出去；
`fq_codel` 的公平队列更适配这种场景。

> ⚠️ 关于机器 A：它的重传计数器在排查期间被重置过（数值从 353237 掉到 202306），
> 因此机器 A 的"1.69% → 0.55%"这个对比**不可作为证据**。只采信机器 B 的数据。

### 6.5 让参数作用于新连接

`tcp_notsent_lowat` 等参数只对**新建连接**生效，已建立的连接仍用旧值。改完必须重启服务：

```bash
systemctl restart xray
systemctl is-active xray
```

> 判断 xray 是否真的重载了新参数：看进程 PID 是否变了
> （`systemctl show xray -p MainPID`），或直接看新连接的表现。

### 6.6 吞吐测试的正确做法

**测吞吐前必须先测"直连基线"。** 如果本地宽带有抖动，代理的吞吐数据毫无意义。

```bash
# 1. 先测直连（完全不经过代理）
for i in 1 2 3; do
  curl -s -o /dev/null -m 60 --noproxy "*" \
    -w "直连%d: %{speed_download} B/s | %{time_total}s\n" \
    "https://speed.cloudflare.com/__down?bytes=10000000"
done
```

实测教训：某次排查时直连 10MB 下载分别是 **12 KB/s / 745 KB/s / 2.4 MB/s**，
波动两个数量级。这种情况下测出的代理吞吐完全不可用，**不能归因于服务器**。

**确认服务器本身没问题的方法**（在服务器上测出口）：

```bash
# 服务器到公网的实际带宽
curl -s -o /dev/null -m 60 -w "%{speed_download} B/s\n" \
  "https://speed.cloudflare.com/__down?bytes=25000000"
```

实测两台机器都是 **118 MB/s（约 945 Mbps）**，说明瓶颈在客户端链路，不在服务器。

**排除 Docker 测量偏差**：在 WSL 里跑 mihomo 容器测出的延迟会比真实高
300–400ms（mihomo → Docker NAT → WSL 虚拟网卡 → Windows → 公网）。
真实体验要用宿主机原生客户端（FlClash）测。

---

## 7. 验证清单

按顺序做完，缺一不可。

### 7.1 TLS 与回落

```bash
# 证书链有效
openssl s_client -connect 127.0.0.1:8443 -servername <DOMAIN> -tls1_3 2>&1 \
  | grep -E 'Protocol|Verify return'
# 预期：Protocol : TLSv1.3 ； Verify return code: 0 (ok)

# 站点正常
curl -sI https://<DOMAIN>/ | head -3
# 预期：HTTP/2 200

# 404 页面是自建的，不是 1Panel 默认页
curl -s https://<DOMAIN>/this-does-not-exist | grep -qi '站点创建成功' \
  && echo "FAIL: 仍是默认页" || echo "OK: 自定义 404"
```

**TLS 1.0 / 1.1 是否已禁用**

⚠️ 不要用 `openssl s_client -tls1_1` 判断。Ubuntu 22.04 自带 OpenSSL 3，
它**在本地就会拒绝**发起 TLS1.1 握手，报
`no protocols available`，和服务端配置毫无关系——这条命令永远"通过"，是个假阳性。

用 curl 看退出码才准：

```bash
# TLS1.2 应该成功
curl -sI --max-time 10 --tlsv1.2 --tls-max 1.2 "https://<DOMAIN>/" >/dev/null
echo "TLS1.2 exit=$?"      # 预期 0

# TLS1.1 / TLS1.0 应该失败
curl -sI --max-time 10 --tlsv1.1 --tls-max 1.1 "https://<DOMAIN>/" >/dev/null 2>&1
echo "TLS1.1 exit=$?"      # 预期 35（SSL connect error）

curl -sI --max-time 10 --tlsv1   --tls-max 1.0 "https://<DOMAIN>/" >/dev/null 2>&1
echo "TLS1.0 exit=$?"      # 预期 35
```

> 注意 `curl ... | grep` 取到的是 `grep` 的退出码，拿不到 curl 的。要先重定向
> 再用 `$?`，或者用 `PIPESTATUS[0]`。

### 7.2 Reality 回落一致性

非 Reality 客户端访问 8443，应该拿到和直接访问 443 **完全相同**的内容：

```bash
curl -sk https://<DOMAIN>:8443/ | md5sum
curl -sk https://<DOMAIN>/    | md5sum
# 两个 md5 必须一致
```

### 7.3 用 mihomo 实测（最关键）

**不要只用 xray 客户端验证。** xray 客户端能连不代表 mihomo 能连（见第 0 节）。

```bash
mkdir -p /tmp/mihomo-test
cat > /tmp/mihomo-test/config.yaml <<'YAML'
mixed-port: 7890
external-controller: 0.0.0.0:9090
mode: rule
log-level: debug
proxies:
  - name: test
    type: vless
    server: <SERVER_IP>
    port: 8443
    uuid: <UUID>
    tls: true
    servername: <DOMAIN>
    client-fingerprint: chrome
    reality-opts:
      public-key: <PUBLIC_KEY>
      short-id: <SHORT_ID>
    network: tcp
proxy-groups:
  - name: G
    type: select
    proxies: [test]
rules:
  - MATCH,G
YAML

docker run -d --name mihomo-test \
  -p 9090:9090 -p 7890:7890 \
  -v /tmp/mihomo-test:/root/.config/mihomo \
  metacubex/mihomo:latest -f /root/.config/mihomo/config.yaml
sleep 5

# 测速
curl -s "http://127.0.0.1:9090/proxies/test/delay?timeout=10000&url=http%3A%2F%2Fwww.gstatic.com%2Fgenerate_204"
# 预期：{"delay":123}

# 认证结果
docker logs mihomo-test 2>&1 | grep -E 'Authentication|localAddr'
# 预期：REALITY Authentication: true

docker rm -f mihomo-test
```

**判读要点：**

| 返回值 | 含义 |
|---|---|
| `{"delay":N}` + `Authentication: true` | 正常 |
| `503` + `Authentication: false` | **服务端版本问题，见第 0 节** |
| `504 Timeout` + 无认证日志 | 链路问题，检查端口/防火墙/MTU |

**两个必须知道的陷阱：**

1. **`mode: global` 会绕过你定义的策略组。** global 模式下 mihomo 走内置
   `GLOBAL` 组（默认 DIRECT），你的 `G` 组根本不生效。这时"实际能上网"是完全
   正常的（走的直连），并不代表节点通。必须用 `mode: rule` + `rules: [MATCH,G]`，
   或者直接看 `Authentication` 日志。

2. **9090 端口经常被占用。** 宿主机上跑过别的 mihomo 容器就会冲突，容器起不来但
   不会报错。把 `-p 9090:9090` 换成高端口（如 `-p 19298:19298`），同时把 YAML 里的
   `external-controller` 改成 `0.0.0.0:19298`。

真实验证输出（Docker 环境，日志已脱敏）：

```
{"delay":737}
REALITY localAddr: <SERVER_IP>:8443 is using X25519MLKEM768 for TLS' communication: false
REALITY Authentication: true, AEAD: *gcm.GCM
```

> 注意 `X25519MLKEM768 ... false` 这一行**不代表失败**，26.6.27 下它同样是 false
> 但认证成功。不要被它误导。
>
> 另外日志里 `Authentication: true` 后面跟的 `AEAD: *gcm.GCM` 说明加密套件协商成功，
> 这是比 delay 数值更可信的成功标志。

### 7.4 只测一次不够

连续测 20 次确认稳定，偶发失败要能解释：

```bash
for i in $(seq 1 20); do
  curl -s -m 25 "http://127.0.0.1:9090/proxies/test/delay?timeout=8000&url=http%3A%2F%2Fwww.gstatic.com%2Fgenerate_204"
  echo
done
```

### 7.5 对照链路的理论下限

```bash
ss -tin state established '( sport = :8443 )' | grep -oE 'minrtt:[0-9.]+' | sort -u | head
```

`minrtt` 是内核采样到的链路基线。**FlClash 里测出的延迟应该接近这个值**
（通常高出 0–30ms 属于正常调度余量）。如果高出 300ms 以上，说明有问题。

实测参考（两台机器）：

| 节点 | 内核 minrtt | FlClash 实测 | 差值 |
|---|---|---|---|
| 机器 A | 156–160ms | 157ms | +0ms（已到链路下限） |
| 机器 B | 167ms | 186ms | +19ms（正常调度余量） |

> **判断标准**：FlClash 的数值如果只比 `minrtt` 高 0–30ms，说明一次完整握手加请求
> 只用了约 1 个 RTT，没有额外排队或重传拖累——这就是链路的物理下限，
> **继续调内核参数不会再有延迟收益**。

---

## 8. 接入 subconverter

### 8.1 节点链接格式

```
vless://<UUID>@<SERVER_IP>:8443?encryption=none&security=reality&sni=<DOMAIN>&fp=chrome&pbk=<PUBLIC_KEY>&sid=<SHORT_ID>&type=tcp#<节点名>
```

**注意：URL 里不要带 `flow=xtls-rprx-vision`**（与第 5.3 节一致）。

### 8.2 写入 nodes.txt

本项目 `base/nodes.txt` 有严格格式要求：**单行 base64，末尾不能有换行**。

原因（`base/nodes.txt.example` 里也有说明）：
- `subconverter` 的 `explodeSub()` 会对非 Clash/Surge 内容无条件执行 `urlSafeBase64Decode`，
  明文 `vless://` 会被当成 base64 解码而破坏
- 多行 base64 也不行，`base64Decode` 会把换行原样拷进 URI

正确写法：

```bash
cd /path/to/subconverter
printf '%s' 'vless://节点1...#名称1
vless://节点2...#名称2' | base64 -w 0 > base/nodes.txt
```

> `-w 0` 禁用换行。macOS 用 `| base64 | tr -d '\n'`。

验证：

```bash
# 解码后应得到干净的明文，且行数正确
base64 -d base/nodes.txt | cat -A | head
# 不应出现 ^M、不应有行尾多余空格
```

`base/nodes.txt` 已在 `.gitignore` 中，不会被提交。

### 8.3 重启与验证

```bash
docker compose restart
```

验证时**最容易踩的坑是路径**。`pref.ini` 里 `base_path=base`，所以 `url=` 参数
是**相对 `base/` 目录**的，只能写文件名：

```bash
# 正确
curl -s 'http://127.0.0.1:25500/sub?target=clash&url=nodes.txt' | grep -c 'type: vless'
# 预期：2

# 错误（会被解析成 base/base/nodes.txt）
curl -s 'http://127.0.0.1:25500/sub?target=clash&url=base/nodes.txt'
```

写错的典型表现是返回纯文本（不是 YAML）：

```
No nodes were found!
```

容器日志里对应这一行：

```
[WARN] The following link doesn't contain any valid node info: base/nodes.txt
```

> 同理 `config=` 也是相对 `base/`：`config=config/AI_auto.ini`，不是
> `base/config/AI_auto.ini`。

完整验证（带策略组）：

```bash
OUT=$(curl -s 'http://127.0.0.1:25500/sub?target=clash&url=nodes.txt&config=config/AI_auto.ini')
echo "字节数: ${#OUT}"
echo "vless 节点数: $(echo "$OUT" | grep -c 'type: vless')"

# 逐条打印生成的节点，核对字段
echo "$OUT" | sed -n '/^proxies:/,/^proxy-groups:/p'
```

预期单节点输出形如：

```yaml
  - {name: <节点名>, server: <IP>, port: 8443, type: vless, uuid: <UUID>,
     tls: true, servername: <DOMAIN>, client-fingerprint: chrome,
     reality-opts: {public-key: <PUBLIC_KEY>, short-id: <SHORT_ID>}}
```

重点核对四项，任何一项错都会导致连不上：

| 字段 | 应与什么一致 |
|---|---|
| `servername` | `realitySettings.serverNames` |
| `public-key` | `xray x25519` 输出的 PublicKey（**不是** privateKey） |
| `short-id` | `realitySettings.shortIds` |
| `port` | xray 的 `inbound.port` |

**关于缓存**：`pref.ini` 里 `cache_subscription=3600`，但改 `nodes.txt` 后
`docker compose restart` 会让缓存失效重建，不需要手动清 `base/cache/`。
实测重启后请求耗时 ~85ms，正常。

**不要用 `target=v2ray` 验证。** 该 fork 对 `target=v2ray` 返回 0 字节，
这是上游既有行为（用示例节点同样为 0），与节点配置无关。用 `target=clash`。

---

## 9. 故障排查速查表

| 现象 | 最可能原因 | 处理 |
|---|---|---|
| mihomo `Authentication: false` + 503 | Xray 版本 ≥ 26.7.11 | 降级到 26.6.27（第 0 节） |
| `504 Timeout`，无认证日志 | 端口不通 / 防火墙 / 安全组 | `ss -lntp`、云控制台安全组 |
| TLS 握手正常但认证失败 | `privateKey` 与客户端 `public-key` 不匹配 | `xray x25519 -i <私钥>` 反推校验 |
| 回落页面和 443 不一致 | `dest` 配错 | `dest` 应为 `<DOMAIN>:443` |
| 证书续期失败 | 删掉了 `/.well-known/acme-challenge` | 恢复 location 块 |
| 延迟正常但吞吐极差 | `fq` 而非 `fq_codel` | 第 6.3 节 |
| 延迟有规律尖峰 | `tcp_notsent_lowat` 被禁用 | 第 6.2 节 |
| xray 启动失败：config 读不到 | 文件权限 | `chown root:xray` + `chmod 640` |
| 1Panel 日志 `init port forward failed` | iptables 链已存在 | 无害，忽略 |
| subconverter 返回 `No nodes were found!` | `url=` 路径多写了 `base/` | 改成 `url=nodes.txt`（第 8.3 节） |
| 测速 503 但"实际能上网" | mihomo `mode: global` 绕过策略组 | 改 `mode: rule`（第 7.3 节） |
| `openssl -tls1_1` 说 `no protocols available` | OpenSSL 3 本地拒绝，非服务端配置 | 改用 curl 看 exit code（第 7.1 节） |

### 排查手段优先级

1. **客户端日志**（mihomo debug）—— 最快定位，看 `Authentication: true/false`
2. **服务端日志**（`loglevel: debug`）—— 确认是拒绝还是超时
3. `ss -tin` —— 看 RTT、重传、cwnd
4. `nstat -az` —— 看全局重传率、`TCPLostRetransmit`
5. `curl` 直连 —— 排除代理层

> 排查完记得把 `loglevel` 改回 `warning`，debug 日志量很大。

---

## 10. 回滚

所有改动都应可回滚。建议的备份点：

```bash
# 调优前
BK=/root/sysctl-tuning-$(date +%Y%m%d-%H%M%S)
mkdir -p $BK
cp -a /etc/sysctl.d/99-vps-tuning.conf $BK/
sysctl -a > $BK/sysctl-all-before.txt 2>/dev/null
nstat -az | grep -E 'TcpOutSegs|TcpRetransSegs|TCPLostRetransmit' > $BK/tcp-stats.txt

# 换二进制前（放 /root，别放 /usr/local/bin）
XB=/root/xray-bin-swap-$(date +%Y%m%d-%H%M%S)
mkdir -p $XB
cp -a /usr/local/bin/xray $XB/xray-$(/usr/local/bin/xray version | awk '{print $2}').bak

# 改站点配置前
cp -a /opt/1panel/apps/openresty/openresty/conf/conf.d/<DOMAIN>.conf \
      /root/<DOMAIN>.conf.bak

# 改 xray 配置前
cp -a /usr/local/etc/xray/config.json /root/xray-config.json.bak
```

回滚调优：

```bash
# 1. 恢复 sysctl
cp -a /root/sysctl-tuning-*/99-vps-tuning.conf /etc/sysctl.d/99-vps-tuning.conf
sysctl -p /etc/sysctl.d/99-vps-tuning.conf

# 2. 恢复 qdisc（fq 是系统默认，fq_codel 是优化值）
tc qdisc replace dev ens7 root fq

# 3. 停掉持久化 unit，避免重启又被改回去
systemctl disable --now fq-codel.service

# 4. 让新参数作用于新连接
systemctl restart xray
```

回滚 xray 版本：

```bash
systemctl stop xray
cp -a /root/xray-bin-swap-*/xray-*.bak /usr/local/bin/xray
chmod 755 /usr/local/bin/xray
systemctl start xray
/usr/local/bin/xray version | head -1
```

> 回滚到 26.11.9 会导致 mihomo / FlClash 认证失败。只在确实需要该版本新功能时使用。

回滚站点配置：

```bash
cp -a /root/<DOMAIN>.conf.bak \
      /opt/1panel/apps/openresty/openresty/conf/conf.d/<DOMAIN>.conf
docker exec 1Panel-openresty-xxxx openresty -t && \
docker exec 1Panel-openresty-xxxx openresty -s reload
```

> ⚠️ **`tc qdisc replace` 在 `fq-codel.service` 还 enabled 的情况下只能撑到下次重启。**
> 回滚时必须先 `disable`，否则重启后又被设回 fq_codel——这个顺序容易错。

---

## 11. 交付物清单

每台节点部署完成后，应该有这些文件：

| 路径 | 内容 | 权限 |
|---|---|---|
| `/root/.<node>-secrets/reality.env` | UUID / 私钥 / 公钥 / shortId | `700` 目录 |
| `/usr/local/etc/xray/config.json` | Xray 配置 | `root:xray 640` |
| `/etc/systemd/system/xray.service` | 服务定义 | `644` |
| `/etc/systemd/system/fq-codel.service` | qdisc 持久化 | `644` |
| `/etc/sysctl.d/99-vps-tuning.conf` | 内核调优 | `644` |
| `/opt/1panel/apps/openresty/openresty/conf/conf.d/<DOMAIN>.conf` | 站点配置 | `644` |
| `/opt/1panel/apps/openresty/openresty/www/sites/<DOMAIN>/index/` | 首页 + 404 | `755` |
| `/root/<NODE>-DEPLOY-LOG.txt` | 本次部署记录与回滚命令 | `644` |

> 建议在服务器上留一份 `DEPLOY-LOG.txt`，记录：做了什么改动、备份在哪、如何回滚。
> 半年后回来看，这份记录的价值的远超当时的十分钟。

---

## 12. 检查清单（部署完逐项打勾）

```
【基础设施】
[ ] 域名 A 记录已指向本机，getent ahostsv4 能解析到本机 IP
[ ] 记录上行网卡名（ip route show default），后面所有 tc 命令都用它
[ ] 端口规划确认：443=OpenResty，8443=xray，无冲突（ss -lntp）

【1Panel】
[ ] 1Panel 已安装，端口/安全入口已确认（1pctl user-info）
[ ] 默认密码已修改（1pctl update password，注意是交互式）
[ ] 了解系统防火墙实际状态（ufw/firewalld 可能是 inactive）

【伪装站点】
[ ] OpenResty 容器运行中（docker ps --filter name=1Panel-openresty）
[ ] 站点创建成功，证书为 Let's Encrypt 且有效期正常
[ ] 证书 acme cron 存在（crontab -l | grep acme）
[ ] 默认首页已替换为自建页面（每台主题不同）
[ ] 404 页面已替换，grep 不到「站点创建成功」
[ ] ssl_protocols 只含 TLSv1.2 / TLSv1.3
[ ] /.well-known/acme-challenge 保留（续期依赖）
[ ] openresty -t 通过，且已 -s reload

【Xray】
[ ] xray 版本 = 26.6.27
[ ] 旧二进制备份在 /root/ 下（不是 /usr/local/bin/）
[ ] 凭据全新生成，与其他节点无复用
[ ] 公钥已用私钥反推校验一致（xray x25519 -i）
[ ] dest / serverNames 都是自己的域名
[ ] 未设置 flow
[ ] config.json 权限 root:xray 640，目录 750
[ ] geoip.dat 存在（否则路由规则会启动失败）
[ ] xray run -test 输出 Configuration OK
[ ] systemd 加固项齐全，服务 enabled + active
[ ] 8443 本机 + 云安全组均放行

【TLS 验证】
[ ] openssl 握手验证 TLS1.3 + verify=0
[ ] TLS1.2 curl exit=0，TLS1.1/TLS1.0 curl exit=35（不是用 openssl 判断）
[ ] 8443 回落内容与 443 一致（md5 相同）

【内核调优】
[ ] 调优前已备份 sysctl 与 nstat 基线
[ ] sysctl -p 后所有参数符合预期
[ ] tc qdisc 实际为 fq_codel（不是只看 sysctl）
[ ] fq-codel.service 已 enabled
[ ] 删 qdisc 后 restart unit 能重建
[ ] systemd-networkd restart 后 qdisc 仍是 fq_codel
[ ] xray 已重启（新参数作用于新连接）

【客户端验证】
[ ] mihomo 用 mode: rule + MATCH,G（不是 global）
[ ] mihomo 日志 Authentication: true
[ ] delay API 返回数值而非 503/504
[ ] 连续 20 次测速全部成功
[ ] FlClash 实测延迟接近内核 minrtt（高出 0-30ms 属正常）
[ ] 测吞吐前先跑过直连基线，确认本地网络稳定

【订阅接入】
[ ] nodes.txt 是单行 base64、末尾无换行
[ ] url=nodes.txt（不带 base/ 前缀）
[ ] subconverter 输出 type: vless 数量正确
[ ] servername / public-key / short-id / port 四项核对无误
```

---

## 附录 A：常见误区

1. **`sysctl` 显示成功 ≠ 已生效。** qdisc 会被 networkd 覆盖，必须用 `tc qdisc show` 确认。

2. **xray 客户端能连 ≠ mihomo 能连。** 两者 REALITY 实现不同，必须用 mihomo 验证。

3. **「现在能连」不等于问题已解决。** 版本不兼容可能导致偶发失败，
   要连续测 20 次以上。

4. **`ss -tin` 的 `bytes_retrans` 不是重传率。** 重传率要看
   `TcpRetransSegs / TcpOutSegs`，`TCPLostRetransmit` 更重要（重传包再次丢失）。

5. **`nstat` 默认输出的第二列是增量，不是累计值。** 要累计值加 `-a`（`nstat -az`）。
   不知道这点会把增量和累计混着比，得出错误结论。

6. **重传率不能跨窗口比较。** "累计 4.66% → 窗口 2.8%"不是"改善了 1.86 个点"，
   两个数字的分母完全不同。

7. **计数器可能被重置。** 实测遇到过某台机器的 `TcpOutSegs` 从 353237 掉到 202306，
   原因是排查期间重启过服务/清过统计。数值变小就说明不可用，换别的节点验证。

8. **Docker 容器里测出的延迟偏高是正常的。** 多一层 NAT + 虚拟网卡，
   实测会多 300ms 以上。要测真实体验，用宿主机或客户端直连。

9. **本地网络抖动会污染吞吐测试。** 测速前先用「直连（不经代理）」跑一次基线，
   如果直连本身就不稳，代理的吞吐数据无意义。

10. **不要在多台机器上用同一套凭据。** 一台泄露等于全部泄露。

---

## 附录 B：本次实践中确认无效的优化项

记录下来避免重复踩坑：

| 项目 | 结论 |
|---|---|
| `flow: xtls-rprx-vision` | TTFB 增加约 0.65s，去掉 |
| 服务端 `minClientVer` 调低 | 无法绕过 26.7.11+ 的兼容问题 |
| 客户端 `support-x25519mlkem768` | 无帮助 |
| 更换 `client-fingerprint` | 与认证失败无关 |
| systemd `CapabilityBoundingSet` / `NoNewPrivileges` | 与认证失败无关 |
| 把 `dest` 指向 `www.cloudflare.com` | 会暴露 AS 不一致，不安全 |
