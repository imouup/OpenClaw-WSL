# OpenClaw-WSL
利用部署了OpenClaw的WSL镜像实现OpenClaw的一键安装

## 为什么要用WSL
首先，WSL全称Windows Subsystem for Linux, 其允许用户直接在Windows上运行一个非常接近原生Linux的Linux环境。目前，其与Windows已几乎完美融合，WSL可以与Windows共用网络，WSL和Windows都可以访问对方文件系统中的文件，这对于OpenClaw这种Agent而言非常方便。 

同时，在WSL安装相较于在Windows直接安装又多了一层隔离性，这允许你通过控制WSL的权限，限制OpenClaw的行为；并且可以更方便地完全剥离OpenClaw。

并且，WSL的export和import非常方便，很适合用来打包镜像。🥰

## WSL镜像详细信息
> - Linux发行版：Debian 13
> - OpenClaw版本：2026.2.26
> - 已预装部分常用skills, 可使用`openclaw skills list`查看
> - 已预装mihomo网络代理服务，默认关闭，代理使用**TUN**模式
> - 已配置browser，默认使用/usr/bin/chromium

## 一键包使用指南
### 下载一键包
* 123云盘：[https://www.123865.com/s/oRVuVv-DbBCd](https://www.123865.com/s/oRVuVv-DbBCd)
* Nya盘：[https://pan.nyaku.moe/s/oeOUo](https://pan.nyaku.moe/s/oeOUo)
* 萌盘：[https://pan.moe/s/db84C4](https://pan.moe/s/db84C4)

### 安装
#### 0.确保你的电脑已经打开硬件虚拟化
可以在 任务管理器->性能->CPU处查看虚拟化是否已经启用。若未启用可以检索该品牌电脑启用虚拟化的方法。

#### 1.安装WSL
在搜索栏搜索“功能”，打开“启用或关闭Windows功能”面板
勾选：
- Windows虚拟机监控平台
- 适用于Linux的Windows子系统
- 虚拟机平台
点击确定后等待进度条跑完，然后 `重启电脑`

#### 2.一键安装
双击 `一键安装` 即可完成安装。
**注意：** OpenClaw-WSL会被安装在当前目录下的src目录内，因此请直接将一键包解压到你想要安装的位置。
* 安装完成后，**桌面会生成快捷方式**，可双击进入OpenClaw WSL
* 若你正在使用Windows Terminal, WSL会生成一个终端配置文件

### 网络代理
镜像已预装mihomo网络代理服务, 可使用 `mihomo-status` 查看代理状态，使用 `mihomo-setting` 配置代理。
* 注意：若要使用代理，请在`WSl Settings`的`网络`选项卡内将网络模式改为`Mirrored`（镜像模式）。WSL Setting可以在搜索栏搜到。
![将网络模式改为Mirrored（镜像模式）](https://pic-oss.mouup.top/pic/2026/02/8562161e8d11579ac6ba843257691480.png)

### 配置模型服务
请参考官方文档：[https://docs.openclaw.ai/zh-CN/providers](https://docs.openclaw.ai/providers)

#### 🍰最简单的模型服务配置指南
1. 在终端输入 `openclaw onboard`
2. 确认
![确认](https://pic-oss.mouup.top/pic/2026/02/a27334351536722fa1d77f88c576b12c.png)
3. 选择QuickStart
4. **选择Update values** (⚠️重要，否则会覆盖掉原有配置)
![选择Update values](https://pic-oss.mouup.top/pic/2026/02/e1647e3fc92dedcbb68cadcfe63e631b.png)
5. 选择模型服务配置即可
![选择模型服务并配置](https://pic-oss.mouup.top/pic/2026/02/5a29ff476d75d00bd31fb1c144186f80.png)
6. 模型配置后的所有配置可以全部skip

### 聊天
#### 1. WebUI
打开WebUI需要网关令牌 (gateway token) ，使用以下命令获取
```bash
python3 -c "import json; print(json.load(open('/home/claw/.openclaw/openclaw.json'))['gateway']['auth']['token'])"
```

获取后使用以下命令获取OpenClaw Dashboard的地址
```bash
openclaw gateway status | grep "Dashboard:"
```

打开该地址，并在"概览"内的“网关令牌”处填入令牌，并点击连接
![概览](https://pic-oss.mouup.top/pic/2026/02/cc33b506d99562919ee12606e95dfa97.png)

随后即可在WebUI处和bot聊天

#### 2. 在CLI聊天
```bash
openclaw tui
```

#### 3.在其他channel聊天
参考官方的消息渠道配置文档：[https://docs.openclaw.ai/zh-CN/channels](https://docs.openclaw.ai/zh-CN/channels)

### 浏览器配置
```
  "browser": {
    "enabled": false, //默认为false，若要使用浏览器请改为true
    "remoteCdpTimeoutMs": 1500,
    "remoteCdpHandshakeTimeoutMs": 3000,
    "color": "#FF4500",
    "executablePath": "/usr/bin/chromium",
    "headless": false,
    "noSandbox": false,
    "attachOnly": false,
    "defaultProfile": "chrome", 
    "profiles": {
      "openclaw": {
        "cdpPort": 18800,
        "color": "#FF4500"
      },
      "mychrome": {
        "cdpUrl": "http://127.0.0.1:18792",
        "driver": "extension",
        "color": "#00AA00"
      }
    }
  },
```

**⚠️上述配置文件中的defaultProfile要改成openclaw！！！**
