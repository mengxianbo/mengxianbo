<!--
  MENGXIANBO | CYBER / NEON PROFILE
  Featured open-source projects: OpenRung + WARP-MASQUE + Cloudflare-Tunnel + cloud-docker-node
-->

<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=260&text=MENGXIANBO&fontSize=68&fontColor=EAFBFF&fontAlignY=38&desc=OPEN%20SOURCE%20%E2%80%A2%20NETWORK%20ENGINEERING%20%E2%80%A2%20AUTOMATION&descSize=14&descAlignY=59&animation=twinkling&color=0:050816,30:101B3B,65:241B52,100:00D9FF" alt="MENGXIANBO cyber neon banner"/>

<br/>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=19&duration=2600&pause=850&color=00E5FF&center=true&vCenter=true&width=720&lines=DESIGNING+NETWORK+TOOLS.;OPENWRT+%2F+LINUX+%2F+WARP+%2F+MASQUE;BUILD.+TEST.+OPTIMIZE.+REPEAT." alt="Animated tagline"/>

<br/><br/>

<a href="https://github.com/mengxianbo"><img src="https://img.shields.io/badge/GITHUB-mengxianbo-0B1020?style=for-the-badge&logo=github&logoColor=00E5FF" alt="GitHub profile"/></a>
<a href="https://github.com/mengxianbo?tab=followers"><img src="https://img.shields.io/github/followers/mengxianbo?style=for-the-badge&logo=github&logoColor=C6A7FF&label=FOLLOWERS&color=241B52" alt="GitHub followers"/></a>
<a href="https://github.com/mengxianbo?tab=repositories"><img src="https://img.shields.io/badge/OPEN%20SOURCE-探索项目-17122E?style=for-the-badge&logo=git&logoColor=00E5FF" alt="Open source projects"/></a>

### 把想法变成工具，让网络技术更简单、更可靠。

专注于 OpenWrt、Linux、网络连接与自动化工具开发。  
重视真实环境验证、稳定性、兼容性与持续迭代。

[![OpenRung video](./assets/openrung-video-cover.svg)](https://mengxianbo.github.io/mengxianbo/video/)

[![Proton VPN video](./assets/protonvpn-video-cover.svg)](https://mengxianbo.github.io/mengxianbo/video/#protonvpn)

</div>

---

## ◈ FEATURED OPEN-SOURCE PROJECTS

<div align="center">

<a href="https://github.com/mengxianbo/openwrt-openrung"><img src="./assets/openrung-card.svg" width="49%" alt="OpenRung — OpenWrt network connectivity and LuCI management"/></a>
<a href="https://github.com/mengxianbo/WARP-MASQUE"><img src="./assets/warp-masque-card.svg" width="49%" alt="WARP-MASQUE — Cloudflare WARP and MASQUE network tools"/></a>
<a href="https://github.com/mengxianbo/Cloudflare-Tunnel"><img src="https://img.shields.io/badge/03%20%2F%20CLOUDFLARE--TUNNEL-MULTI--TUNNEL%20MANAGER-F38020?style=for-the-badge&logo=cloudflare&logoColor=white" alt="Cloudflare-Tunnel — OpenWrt multi-tunnel LuCI manager"/></a>
<a href="https://github.com/mengxianbo/cloud-docker-node"><img src="https://img.shields.io/badge/04%20%2F%20CLOUD--DOCKER--NODE-ARGO%20PROXY%20NODE-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="cloud-docker-node — Dockerized proxy node with Argo Tunnel"/></a>

</div>

<table>
<tr>
<td width="50%" valign="top">

### <a href="https://github.com/mengxianbo/openwrt-openrung">01 / OpenRung</a>

**OpenWrt 网络连接与 LuCI 管理**

面向 OpenWrt 的网络连接工具，提供 LuCI Web 管理界面，强调易用性、运行稳定与系统兼容。

当前正式版本：OpenRung Universal 9.9.9.5（通用架构版）
Release：openrung-universal 9.9.9.5
通用目标：x86_64（opkg/IPK、apk-tools v3/APKv3）、ARM64、ARMv7、ARMv5（opkg/IPK）。所有目标共用同一套安装器；按设备架构、包管理器和 ABI 自动选择软件包。9.9.9.5 的既有 Release、Tag 和附件保持不变

<a href="https://github.com/mengxianbo/openwrt-openrung"><img src="https://img.shields.io/badge/OPEN%20PROJECT-00D9FF?style=for-the-badge&logo=github&logoColor=07111F" alt="Explore OpenRung"/></a>

</td>
<td width="50%" valign="top">

### <a href="https://github.com/mengxianbo/WARP-MASQUE">02 / WARP-MASQUE</a>

**Cloudflare WARP / MASQUE 网络工具**

围绕 Cloudflare WARP 与 MASQUE 的网络连接工具，持续完善连接体验、兼容性与自动化能力。

WARP-MASQUE 3.0.1 Universal（OpenWrt 多固件 / 多架构正式版）

x86_64 对应 linux/amd64。
ARM64 对应 linux/arm64。
ARMv7 对应 linux/arm GOARM=7。
ARMv5/ARMv6 不在支持范围。
IPK 与 APK 不可互换；必须与设备实际包管理器匹配。

<a href="https://github.com/mengxianbo/WARP-MASQUE"><img src="https://img.shields.io/badge/OPEN%20PROJECT-9D7BFF?style=for-the-badge&logo=github&logoColor=FFFFFF" alt="Explore WARP-MASQUE"/></a>

</td>
</tr>
</table>


### <a href="https://github.com/mengxianbo/Cloudflare-Tunnel">03 / Cloudflare-Tunnel</a>

**OpenWrt · Cloudflare Tunnel · LuCI 多隧道管理**

基于 Cloudflare 官方 `cloudflared` 的独立中文 LuCI 插件，支持多条 Tunnel 独立配置与管理，可分别设置 Token、目标服务、传输协议及开机自启动。默认直连 Cloudflare，不依赖其他代理插件。

当前正式版：**v0.3.0**（LuCI 0.3.0-r1，cloudflared 2026.12.2-r1）

支持平台：OpenWrt 24.10.8 SDK 构建；x86_64、ARM64（aarch64_generic）、ARMHF（arm_cortex-a7_neon-vfpv4）。

<a href="https://github.com/mengxianbo/Cloudflare-Tunnel"><img src="https://img.shields.io/badge/OPEN%20PROJECT-F38020?style=for-the-badge&logo=github&logoColor=FFFFFF" alt="Explore Cloudflare-Tunnel"/></a>
<a href="https://github.com/mengxianbo/Cloudflare-Tunnel/releases/latest"><img src="https://img.shields.io/badge/LATEST%20RELEASE-v0.3.0-0B1020?style=for-the-badge&logo=github&logoColor=FFFFFF" alt="Latest Cloudflare-Tunnel release"/></a>


### <a href="https://github.com/mengxianbo/cloud-docker-node">04 / cloud-docker-node</a>

**Docker · Cloudflare Argo Tunnel · Proxy Node**

基于 Docker 镜像 `ghcr.io/mengxianbo/cloudmxb:latest` 的云端代理节点项目，通过 Cloudflare Argo Tunnel 提供连接入口，支持 VLESS、VMess、Trojan 节点路径，并提供订阅路径及环境变量配置。

主要配置包括 UUID、Argo 固定隧道域名与认证信息（ARGO_DOMAIN、ARGO_AUTH），可选配置 Nezha 面板、优选域名/IP、节点端口、订阅上传地址及自动访问保活等。

默认 Argo 端口：**8001**；默认 HTTP 服务端口：**3000**。

<a href="https://github.com/mengxianbo/cloud-docker-node"><img src="https://img.shields.io/badge/OPEN%20PROJECT-2496ED?style=for-the-badge&logo=docker&logoColor=FFFFFF" alt="Explore cloud-docker-node"/></a>
<a href="https://github.com/mengxianbo/cloud-docker-node/pkgs/container/cloudmxb"><img src="https://img.shields.io/badge/GHCR-cloudmxb-0B1020?style=for-the-badge&logo=github&logoColor=FFFFFF" alt="cloudmxb container image"/></a>

---

## ◈ TECHNOLOGY MATRIX

<div align="center">

**SYSTEMS / NETWORKING**

<img src="https://skillicons.dev/icons?i=linux,debian,ubuntu,bash,docker,nginx&theme=dark" alt="Systems and networking technologies"/>

<br/><br/>

**DEVELOPMENT / AUTOMATION**

<img src="https://skillicons.dev/icons?i=python,lua,c,git,github,githubactions,vscode&theme=dark" alt="Development and automation technologies"/>

<br/><br/>

<img src="https://img.shields.io/badge/OpenWrt-0B1020?style=for-the-badge&logo=openwrt&logoColor=00E5FF" alt="OpenWrt"/>
<img src="https://img.shields.io/badge/Cloudflare-0B1020?style=for-the-badge&logo=cloudflare&logoColor=F38020" alt="Cloudflare"/>
<img src="https://img.shields.io/badge/WireGuard-0B1020?style=for-the-badge&logo=wireguard&logoColor=00E5FF" alt="WireGuard"/>
<img src="https://img.shields.io/badge/sing--box-0B1020?style=for-the-badge&logo=shadowsocks&logoColor=9D7BFF" alt="sing-box"/>

</div>

---

## ◈ DEVELOPMENT FOCUS

<div align="center">

<table>
<tr>
<td width="50%" align="center">

### OPENRUNG

**OpenWrt · Network Connectivity · LuCI**

持续完善网络连接、服务稳定性与设备兼容性。

<a href="https://github.com/mengxianbo/openwrt-openrung">VIEW REPOSITORY →</a>

</td>
<td width="50%" align="center">

### WARP-MASQUE

**Cloudflare WARP · MASQUE · Networking**

持续完善连接体验、兼容性与自动化能力。

<a href="https://github.com/mengxianbo/WARP-MASQUE">VIEW REPOSITORY →</a>

</td>
</tr>
<tr>
<td colspan="2" align="center">

### CLOUD-DOCKER-NODE

**Docker · Cloudflare Argo · VLESS / VMess / Trojan**

维护容器化云端代理节点与 Argo Tunnel 接入配置。

<a href="https://github.com/mengxianbo/cloud-docker-node">VIEW REPOSITORY →</a>

</td>
</tr>
<tr>
<td colspan="2" align="center">

### CLOUDFLARE-TUNNEL

**OpenWrt · Cloudflare Tunnel · Multi-Tunnel · LuCI**

独立管理多条 Cloudflare Tunnel，支持 HTTP/HTTPS、SSH、TCP、RDP、SMB 等服务类型配置。

<a href="https://github.com/mengxianbo/Cloudflare-Tunnel">VIEW REPOSITORY →</a>

</td>
</tr>
</table>

<sub>贡献记录直接使用 GitHub 个人主页原生贡献日历展示，不再依赖第三方活动图生成服务。</sub>

</div>

---

<div align="center">

### THINK DEEPER · BUILD SMARTER · KEEP EXPLORING

<sub>OPEN SOURCE / NETWORK ENGINEERING / AUTOMATION</sub>

<br/><br/>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=130&section=footer&color=0:00D9FF,45:31205F,100:050816" alt="Neon footer"/>

</div>
