+++
date = '2026-12-26T14:55:24+08:00'
draft = false
title = '2026 最新 V2Ray 搭建图文教程(小白专用)：RackNerd VPS + 一键脚本，15分钟从零开始'
tags = ["V2Ray", "VPS", "RackNerd", "科学上网"]
categories = ["tech"]
+++
> 这是一篇写给**零基础小白**的 V2Ray 搭建教程。从购买 VPS、连接服务器，到一条命令装好 V2Ray、手机电脑都能用，每一步都有图、每一句话都告诉你该点哪里、该敲什么。
>
> 全程大约 **15 分钟**，只需要一台电脑（或手机）+ 一张能付款的卡或支付宝。老鸟请直接跳到 [第四步](#第四步一键安装-v2ray)。

![V2Ray 搭建全流程](/images/v2ray-flow.png)

## 目录

- [写在前面：你需要准备什么](#写在前面你需要准备什么)
- [第一步：购买一台 VPS（RackNerd 年付特惠）](#第一步购买一台-vpsracknerd-年付特惠)
- [第二步：找到你的 VPS 连接信息](#第二步找到你的-vps-连接信息)
- [第三步：用 SSH 连接到 VPS](#第三步用-ssh-连接到-vps)
- [第四步：一键安装 V2Ray](#第四步一键安装-v2ray)
- [第五步：复制节点链接，导入客户端](#第五步复制节点链接导入客户端)
- [第六步：测试是否成功](#第六步测试是否成功)
- [进阶：开启 BBR 加速](#进阶开启-bbr-加速)
- [常用命令速查表](#常用命令速查表)
- [常见问题 FAQ](#常见问题-faq)
- [不想自己动手？代部署服务](#不想自己动手代部署服务)
- [写在最后](#写在最后)

---

## 写在前面：你需要准备什么

| 需要的东西 | 说明 |
| --- | --- |
| 一台 VPS 服务器 | 就是这台教程里要买的 RackNerd，相当于一台 24 小时不关机的海外电脑 |
| 一个 SSH 工具 | 用来"遥控"这台电脑。Windows / Mac / 手机都有免费方案，见第三步 |
| 一个 V2Ray 客户端 | 装在你自己的手机或电脑上，用来连接服务器。见第五步 |
| ¥160 左右的预算 | RackNerd 最便宜的年付套餐 $21.99，折合人民币约 ¥160 / 年 |

> 💡 **小白先理解这三样东西的关系**：VPS 是一台放在海外的电脑（服务器），V2Ray 是装在这台电脑上的"翻译官"软件，你手机上的 v2rayN / v2rayNG 是和这个"翻译官"对话的"对讲机"。三者缺一不可。

---

## 第一步：购买一台 VPS（RackNerd 年付特惠）

### 为什么推荐 RackNerd？

搭建 V2Ray 的第一步是拥有一台 VPS。市面上的 VPS 商家很多，这篇教程推荐 **RackNerd**，理由很简单：

- 💰 **便宜**：最便宜的年付套餐只要 **$21.99 / 年**（折合每月约 ¥13），而且**终身同价续费**，不会第二年涨价
- 🔧 **KVM 虚拟化 + 完整 root 权限**：想装什么装什么，V2Ray 一键脚本无压力
- 🌐 **1 Gbps 大带宽 + 独立 IPv4**：每个套餐都带一个独立公网 IP，搭建节点必备
- 📍 **多机房可选**：美国西海岸（洛杉矶、圣何塞）到国内延迟相对较低
- 🖥️ **自研 ctrl 控制面板**：重装系统、重置密码、重启服务器都有按钮，不用敲命令
- 💳 **支持支付宝 / PayPal / 信用卡**：付款方便
- ⏱️ **秒级开通**：付完款几分钟内就能用

### 套餐一览（点击"购买"直接进入下单页）

下表是 RackNerd 官网当前活动页的全部年付特惠套餐，**所有套餐均含 1 Gbps 端口、独立 IPv4、完整 root 权限、KVM 虚拟化、ctrl 面板、多机房可选、终身同价续费**：

| 套餐 | CPU | 内存 | SSD 硬盘 | 月流量 | 价格 | 适合谁 | 购买链接 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 GB KVM VPS | 1 核 | 1 GB | 20 GB | 3 TB / 月 | **$21.99 / 年** | 单纯搭 V2Ray、轻度使用 | [🛒 购买](https://my.racknerd.com/aff.php?aff=23194&pid=952) |
| **2 GB KVM VPS** ⭐ | 2 核 | 2 GB | 35 GB | 5 TB / 月 | **$35.99 / 年** | **搭 V2Ray 首选**，多人共用 / 跑点小服务 | [🛒 购买](https://my.racknerd.com/aff.php?aff=23194&pid=953) |
| 4 GB KVM VPS | 3 核 | 4 GB | 60 GB | 7 TB / 月 | **$59.99 / 年** | 建站 + V2Ray 一起用 | [🛒 购买](https://my.racknerd.com/aff.php?aff=23194&pid=954) |
| 6 GB KVM VPS | 6 核 | 6 GB | 100 GB | 12 TB / 月 | **$89.99 / 年** | 小型网站 / 自建网盘等 | [🛒 购买](https://my.racknerd.com/aff.php?aff=23194&pid=955) |
| 8 GB KVM VPS | 7 核 | 8 GB | 150 GB | 20 TB / 月 | **$119.99 / 年** | 重度使用 / 多人共享 / 跑 Docker | [🛒 购买](https://my.racknerd.com/aff.php?aff=23194&pid=956) |

![RackNerd 年付套餐一览](/images/racknerd-plans.png)

> 💡 **不知道选哪个？** 只是搭 V2Ray 自己用，选最便宜的 **1 GB（$21.99/年）** 完全够用；如果预算允许、想和朋友一起用或者以后还想折腾点别的（建站、网盘），直接上 **2 GB（$35.99/年）**，省得以后再迁移。
>
> 📌 想看 RackNerd 官网全部在售套餐：[RackNerd 官网（推广链接）](https://my.racknerd.com/aff.php?aff=23194)

### 购买步骤（5 分钟搞定）

**① 点击上面的"购买"链接**，会打开 RackNerd 的产品配置页（页面标题是 *Cart* 或 *Configure Server*）。

![RackNerd 下单页面](/images/racknerd下单页面.png)
**② 按下面的说明填写配置：**

| 页面选项 | 怎么填 | 说明                                                                                                   |
| --- | --- |--------------------------------------------------------------------------------------------------------|
| **Location**（机房） | 选 `Los Angeles` 或 `San Jose` | 美国西海岸，到国内延迟最低（通常 150–200ms）。其他机房也能用，但会慢一些                               |
| **Operating System**（操作系统） | 选 **`Debian 12`** 或 `Ubuntu 22.04` | ⚠️ **一定要选这两个之一**，脚本只支持 Ubuntu / Debian / CentOS。不要选 Windows（要加钱而且没法跑脚本） |
| **Billing Cycle**（付款周期） | 保持默认 `Annually`（年付） | 活动价格就是年付价                                                                                     |
| **Hostname**（主机名） | 随便填，比如 `myvps` | 建议只用小写字母和数字（别用中文、空格、特殊符号），这是服务器的"名字"                                 |
| **Root Password**（root 密码） | 自己设一个**强密码**，**一定记下来** | 建议 12 位以上，大小写字母 + 数字 + 符号。这是以后登录服务器的密码                                     |
| 其他附加选项 | 全部不选 / 保持默认 | 不需要                                                                                                 |

填完后点页面底部的 **`Add to Cart`** / **`Continue`** 按钮。

**③ 结算页面**：会显示购物车，确认套餐和价格无误后，点右下角 **`Checkout`**。

**④ 注册账号**（新用户）：
- 填写姓名、邮箱、地址等基本信息（地址随便填一个即可，不影响使用）
- **Country 选 `China`**，方便用支付宝付款
- 勾选 `I have read and agree to the Terms of Service`
- 点 **`Complete Order`**

**⑤ 付款**：
- 在付款方式里选 **`Alipay`（支付宝）** / `PayPal` / 信用卡
- 点 **`Pay Now`**，跳转到支付宝扫码完成支付即可

**⑥ 等待开通**：付款成功后，通常 **1–5 分钟** VPS 就开通了。你会收到一封来自 RackNerd 的邮件，标题一般包含 *Server Information* 之类，里面就有你的服务器信息。

> ⚠️ **注意**：如果页面显示 *Out of Stock*，说明这个机房的这个套餐暂时卖完了，换个机房或者换个套餐即可。

---

## 第二步：找到你的 VPS 连接信息

连接服务器需要三样东西，先找出来记在记事本里：

| 信息 | 在哪里找 | 示例 |
| --- | --- | --- |
| **IP 地址** | 开通邮件里的 `IP Address`；或登录 [my.racknerd.com](https://my.racknerd.com) → **Services** → 点你的 VPS → `IP Address` | `203.0.113.42` |
| **root 密码** | 就是你购买时填的 `Root Password` | `MyStr0ng!Pass` |
| **SSH 端口** | RackNerd 默认是 **22**，不用找 | `22` |

> 💡 **找不到或忘了密码？** 登录 [my.racknerd.com](https://my.racknerd.com) → **Services** → 点你的 VPS → 进入 **ctrl** 控制面板 → 找到 **Root Password** 相关选项重置一个新的。ctrl 面板里还可以 **Restart**（重启）、**Reinstall**（重装系统）、**Console**（网页版终端，不用 SSH 工具也能登录）。

---

## 第三步：用 SSH 连接到 VPS

SSH 就是"远程登录服务器的工具"。根据你的设备选一种即可：

| 设备 | 推荐工具 | 是否需要安装 |
| --- | --- | --- |
| **Windows 10 / 11** | 系统自带的 **终端 / PowerShell** | ❌ 不用装，直接用 |
| Windows（想要图形界面） | **Termius**（免费，界面好看）或 **Xshell**（家庭/学校免费） | ✅ 需安装 |
| **Mac** | 系统自带的 **终端（Terminal）** | ❌ 不用装 |
| **Android / iOS** | **Termius** 或 **ServerBox** | ✅ 需安装 |

### 方式一：Windows 自带终端（最推荐，零安装）

1. 按键盘 `Win + X`，选 **终端**（或 **Windows PowerShell**）；也可以在开始菜单搜索 "PowerShell"
2. 输入下面的命令，把 `203.0.113.42` 换成**你自己的 IP**，然后回车：

```bash
ssh root@203.0.113.42
```

3. 接下来会发生这些事，对照图片看：

![SSH 登录 VPS](/images/01-ssh-login.png)

| 序号 | 发生了什么 | 你要做什么 |
| --- | --- | --- |
| ① | 你输入了连接命令 | 回车 |
| ② | 第一次连接会问 "Are you sure you want to continue connecting?" | 输入 `yes` 回车（只需这一次，以后不会再问） |
| ③ | 提示输入密码 `root@xxx's password:` | 输入你的 root 密码，回车。**⚠️ 屏幕上不会显示任何字符（连 `*` 都没有），这是正常的，盲打完直接回车** |
| ④ | 看到 `root@myvps:~#` | 🎉 登录成功！这个 `#` 就是 Linux 的命令提示符，后面所有命令都在这里敲 |

### 方式二：Mac 终端

打开 **应用程序 → 实用工具 → 终端**（或 `Command + 空格` 搜索 "终端"），输入 `ssh root@你的IP` 回车，后续步骤和 Windows 完全一样。

### 方式三：手机（Android / iOS）

以 **Termius** 为例（App Store / Google Play 都有，国内安卓应用商店也能搜到）：

1. 打开 Termius，点 **+** → **New Host**
2. **Alias** 随便填（如 `我的VPS`），**Hostname** 填你的 IP，**Port** 填 `22`
3. 勾选 **Use password**，输入 root 密码
4. 保存后点击这个主机，第一次连接选 **Continue**，输入密码即可

> 💡 **连不上？** 先检查三件事：① IP 有没有抄错；② 密码对不对；③ 登录 ctrl 面板看服务器是不是 `Running` 状态。还不行就重启一下服务器再试。详见 [FAQ](#常见问题-faq)。

---

## 第四步：一键安装 V2Ray

登录成功后，把下面这**一整条命令**复制，粘贴到终端里回车，然后等待 15–30 秒即可。

> 📋 **怎么粘贴**：Windows Terminal 里按 `Ctrl + Shift + V` 或**鼠标右键**；Xshell 里按 `Shift + Insert`；Termius 手机端长按屏幕选粘贴。

```bash
bash <(wget -qO- -o- https://github.com/233boy/v2ray/raw/master/install.sh)
```

这是V2Ray一键安装脚本，是目前**最省心**的方案：自动下载安装 V2Ray、自动生成配置、自动开 BBR、自动设置开机启动，全程不用你做任何选择。

正常情况下你会看到类似下面的输出：

![V2Ray 一键安装成功](/images/02-v2ray-install.png)

| 序号 | 看到了什么 | 意思 |
| --- | --- | --- |
| ① | 你粘贴的安装命令 | 回车后就会自动跑，期间不用管 |
| ② | 绿色的 `生成配置文件...` | 马上就好了 |
| ③ | 一段配置信息：地址、端口、用户ID…… | 这是脚本**自动生成**的一个 VMess 节点，**不用记**，下一步有更简单的方法 |
| ④ | 一段很长的 `vmess://.....` 链接 | 🎉 **这就是你的节点"钥匙"**，复制它就能导入手机 / 电脑的客户端 |

> ✅ **看到 ④ 这段 vmess 链接，就代表 V2Ray 已经安装成功并正在运行了！** 是不是很简单？

### V2Ray 管理面板

以后想管理 V2Ray，只需在终端输入 `v2ray` 回车，就会打开管理面板：

![V2Ray 管理面板](/images/03-v2ray-panel.png)

| 序号 | 菜单项 | 用途 |
| --- | --- | --- |
| ① | 输入 `v2ray` 回车 | 打开面板；`V5.x: running` 表示正在运行 |
| ② | `1) 添加配置` | 想加一个新的协议 / 端口 / Shadowsocks 节点时用 |
| ③ | `3) 查看配置` | 随时查看当前节点的地址、端口、UUID、链接 |

> 💡 不想执行任何操作的话，直接按回车就能退出面板。更多命令见 [常用命令速查表](#常用命令速查表)。

---

## 第五步：复制节点链接，导入客户端

### 第 1 小步：生成节点链接

在服务器终端输入：

```bash
v2ray url
```

会打印出一整段 `vmess://` 开头的链接（很长，终端会自动换行显示）。**用鼠标从 `vmess://` 开头一直选到最后一行的结尾**，然后复制（Windows Terminal 选中后按 `Ctrl + C` 或直接点鼠标右键；Xshell / Termius 等工具选中后按 `Ctrl + C` 即可）。

![v2ray url 和 v2ray bbr](/images/04-v2ray-url-bbr.png)

| 序号 | 操作 | 说明 |
| --- | --- | --- |
| ① | 输入 `v2ray url` | 生成节点链接 |
| ② | 完整选中 vmess:// 链接并复制 | 注意要选完整，中间不能少字符 |
| ③ | 输入 `v2ray bbr` | 顺手开启 BBR 加速（可选但强烈推荐，见下一节） |
| ④ | 看到 `..已经启用 BBR 优化....` | BBR 开启成功 |

> 💡 **手机不方便复制？** 可以让服务器生成二维码，手机扫码导入：先安装二维码工具 `apt install qrencode -y`，再输入 `v2ray qr`，用 v2rayNG / 小火箭的扫一扫即可。

### 第 2 小步：导入客户端（选你的设备）

#### 🖥️ Windows：v2rayN

1. 下载：[v2rayN GitHub 发布页](https://github.com/2dust/v2rayN/releases)，选文件名含 **`With-Core`** 或 **`Self-Contained`** 的 `windows-64.zip`（自带运行核心，解压即用）
2. 解压到任意目录（路径最好别有中文），双击 **`v2rayN.exe`** 启动
3. **导入节点**：先在服务器上复制好 vmess 链接，回到 v2rayN 主窗口直接按 **`Ctrl + V`**（或菜单 **服务器 → 从剪贴板导入批量 URL**），节点就自动出现了
4. 右下角任务栏找到 **V 字图标**，右键：
   - **系统代理 → 自动配置系统代理**
   - **路由 → 绕过大陆**（这样访问国内网站不走代理，又快又省流量）
   - **服务器 → 选你刚导入的节点**（有 ✓ 即可）

#### 📱 Android：v2rayNG

1. 下载：[v2rayNG GitHub 发布页](https://github.com/2dust/v2rayNG/releases)，一般手机选 **`v2rayNG_x.x.x_arm64-v8a.apk`**；也可以在 Google Play 搜索 v2rayNG
2. 先把 vmess 链接复制到手机（微信/QQ 文件传输助手发给自己即可）
3. 打开 v2rayNG → 点右上角 **`+`** → **从剪贴板导入**
4. 点底部中间的 **V 图标** 启动，首次会请求 VPN 权限，点确定
5. 打开浏览器试试！

#### 🍎 iOS / macOS

- **iOS**：App Store 搜索 **Shadowrocket（小火箭）**（付费，几美元，最经典）或免费的 **Streisand**。复制 vmess 链接后打开 App，会自动提示"检测到剪贴板有节点，是否导入"，点添加即可
- **macOS**：推荐 **V2RayU**（[GitHub 下载](https://github.com/yanue/V2RayU/releases)）或 **FoXray**（App Store）。复制链接后在菜单栏选择"从剪贴板导入"

#### 🐧 Linux 桌面

推荐 **Nekoray**（[GitHub 下载](https://github.com/MatsuriDayo/nekoray/releases)）或 **v2rayL**（[GitHub 下载](https://github.com/jiangxufeng/v2rayL/releases)），操作类似 v2rayN。

> 💡 **一个链接可以导入多台设备**：手机、电脑、平板都可以用同一个 vmess 链接，不需要重复搭建。

---

## 第六步：测试是否成功

打开浏览器，访问 [https://www.google.com](https://www.google.com)，能打开就说明成功了！🎉

再试试 [https://www.youtube.com](https://www.youtube.com) 看个视频，测一下速度：[https://fast.com](https://fast.com)。

> ⚠️ 如果打不开，先检查：① 客户端里节点有没有选中（打勾）；② 系统代理 / VPN 开关有没有打开；③ 路由模式是否选了"绕过大陆"。还不行就看 [FAQ](#常见问题-faq)。

---

## 进阶：开启 BBR 加速

BBR 是 Google 开发的 TCP 拥塞控制算法，能明显提升 VPS 的网速和稳定性，**一条命令就能开**：

```bash
v2ray bbr
```

看到绿色的 `..已经启用 BBR 优化....` 就成功了（就是上面图 04 的 ③④ 两步）。验证一下：

```bash
lsmod | grep bbr
```

有 `tcp_bbr` 字样输出即表示 BBR 已在运行。

> 💡 新装的 Debian 12 / Ubuntu 22.04 内核都 ≥ 4.9，直接支持 BBR。如果提示 `不支持启用 BBR 优化`，说明系统太老，建议在 ctrl 面板重装为新版系统。

---

## 常用命令速查表

所有管理操作都是 `v2ray xxx` 的形式，在服务器终端输入即可：

| 命令 | 作用 |
| --- | --- |
| `v2ray` | 打开图形化文字管理面板 |
| `v2ray info` | 查看所有节点的配置信息 |
| `v2ray url` | 生成 vmess:// 节点链接（复制导入客户端） |
| `v2ray qr` | 生成节点二维码（需先 `apt install qrencode -y`） |
| `v2ray add` | 添加新配置（交互式） |
| `v2ray add ss` | 一键添加一个 Shadowsocks 节点（连不上时用来测试） |
| `v2ray add kcp` | 添加 mKCP 协议节点（速度差 / 被 TCP 阻断时可以试试） |
| `v2ray add ws` | 添加 VMess-WS-TLS（需要域名，进阶玩法） |
| `v2ray change` | 更改配置（交互式） |
| `v2ray change tcp port auto` | 自动换一个端口（端口被阻断时用） |
| `v2ray change tcp id auto` | 自动换一个新的 UUID |
| `v2ray del tcp` | 删除 TCP 配置（⚠️ 谨慎，删了不可恢复） |
| `v2ray bbr` | 开启 BBR 加速 |
| `v2ray status` | 查看运行状态 |
| `v2ray start` / `v2ray stop` / `v2ray restart` | 启动 / 停止 / 重启 V2Ray |
| `v2ray log` | 实时查看日志（Ctrl + C 退出） |
| `v2ray ip` | 查看服务器公网 IP |
| `v2ray update` | 更新 V2Ray 内核到最新版 |
| `v2ray update.sh` | 更新管理脚本本身 |
| `v2ray uninstall` | 卸载 V2Ray |
| `v2ray help` | 查看完整帮助 |

---

## 常见问题 FAQ

**Q1：SSH 连不上服务器（Connection timed out / refused）**

- 检查 IP 有没有抄错，命令是不是 `ssh root@IP`
- 登录 ctrl 面板看服务器是不是 `Running`，不是就点 Restart
- 用 [tcp.ping.pe](https://tcp.ping.pe/) 测试 `你的IP:22` 能不能通。如果不通，可能是 IP 被墙了，联系 RackNerd 客服申请换 IP（或重装系统试试）

**Q2：安装脚本报错 `此脚本仅支持 (Ubuntu or Debian or CentOS)`**

系统选错了。去 ctrl 面板 **Reinstall** 重装为 Debian 12 或 Ubuntu 22.04，再重新执行安装命令。

**Q3：安装脚本报错 `当前非 ROOT用户`**

先执行 `sudo -i` 切换到 root，再运行安装命令。

**Q4：服务器装好了，但客户端连不上**

按顺序排查：
1. **端口通不通**：打开 [tcp.ping.pe](https://tcp.ping.pe/)，输入 `你的IP:端口`（端口用 `v2ray info` 查看），显示 `successful` 才正常
2. **ctrl 面板防火墙**：如果你在 ctrl 的 *Network Firewall* 里添加过规则，记得放行 V2Ray 的端口；没动过就不用管
3. **换个协议试试**：服务器输入 `v2ray add ss` 添加一个 Shadowsocks 节点，用 `v2ray url` 生成新链接导入客户端。能连说明是协议被针对了，不能连就是网络问题
4. **客户端内核太旧**：把 v2rayN / v2rayNG 更新到最新版；确保"额外 ID / AlterId"填的是 `0`

**Q5：能连上但速度很慢**

- 确认已经执行 `v2ray bbr` 开启了加速
- 客户端路由选"绕过大陆"，别让国内流量绕地球一圈
- 晚高峰（20–23 点）美国线路普遍会慢一些，属于正常现象
- 预算充足可以换 RackNerd 其他机房试试，或者上 2 GB 以上套餐

**Q6：IP 被墙了怎么办？**

表现为：SSH 突然连不上、tcp.ping.pe 测 22 端口不通。解决办法：在 [my.racknerd.com](https://my.racknerd.com) 提交工单（Support Ticket）申请更换 IP，或在 ctrl 面板重装系统碰运气。

**Q7：流量够用吗？**

1 GB 套餐每月 3 TB 流量，按每天看 2 小时 1080P 视频（约 5 GB/天）算，一个月 150 GB，绰绰有余。重度 4K 用户建议 2 GB 套餐起。

**Q8：脚本默认屏蔽了国内 IP，会不会有问题？**

不会。这是脚本的安全设计（防止被滥用），客户端开了"绕过大陆"后，国内网站走直连、国外网站走代理，互不影响。

**Q9：怎么更新 / 卸载？**

更新内核：`v2ray update`；更新脚本：`v2ray update.sh`；完全卸载：`v2ray uninstall`。

**Q10：可以在一台 VPS 上给多个朋友用吗？**

可以。同一个 vmess 链接发给朋友导入就行，或者每个人用 `v2ray add` 建一个独立节点（独立 UUID），方便单独管理。

---

## 不想自己动手？代部署服务

如果你看完教程还是觉得**麻烦、怕搞坏、没时间折腾**，也可以直接找专业人士代劳。我提供 **VPS 代部署 / 环境搭建服务**：帮你买好 VPS、装好 V2Ray、开好 BBR，交付开箱即用的节点链接，还附带使用指导，**1 对 1 微信对接、极速交付**。

**👉 微信扫码加我，备注「代部署」：**

![微信扫码添加，备注代部署](/images/weixin-qr.jpg)

> 💡 **适合谁**：完全零基础、按教程操作卡住了、手上的 VPS 折腾不明白，或者单纯想省时间的人。
>
> 📌 **怎么收费**：按需报价，部署完验货满意再确认，中间任何问题随时微信问我。自己动手装不成功也没关系，可以先照着教程买好 VPS，加微信发我 IP 和密码，剩下的交给我。

---

## 写在最后

到这里，你已经拥有了一个**完全属于自己的、年付只要 ¥160 左右的 V2Ray 节点**。回顾一下整个流程：

1. ✅ 在 RackNerd 买一台年付 VPS（$21.99 起）
2. ✅ 找到 IP、密码、端口
3. ✅ 用 SSH 登录服务器
4. ✅ 一条命令装好 V2Ray
5. ✅ `v2ray url` 复制链接，导入手机 / 电脑
6. ✅ 开启 BBR，访问 Google 测试

> ⚠️ **免责声明**：本教程仅供技术学习与交流，请遵守当地法律法规，不要利用 V2Ray 从事任何违法活动，否则后果自负。低调使用，且用且珍惜。

> 📌 **套餐价格说明**：本文 RackNerd 套餐信息采集于 2026 年 12 月，活动价格可能随时调整，以官网实际显示为准。本文中的购买链接为作者推广链接，通过链接购买作者可获得少量佣金，**不会增加你的任何成本**，感谢支持！

如果这篇教程帮到了你，欢迎分享给需要的朋友！

---
