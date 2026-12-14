# 鲁班剑 · 移动端恶意流量监测系统

![logo](docs/images/logo.png)

**LuBanJian Mobile IDS** &nbsp;·&nbsp; v5.1.0 &nbsp;·&nbsp; 看见，才谈得上判断

首款把一台普通 Windows 笔记本变成移动端流量监测站的系统。手机连上它的热点，半分钟后，每台设备在访问什么域名、撞上了哪个家族的木马，全部摊在屏幕上。

手机端零安装、零 root、零越狱、零描述文件。

![platform](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011-0078D4)
![rules](https://img.shields.io/badge/rules-24%2C308-blue)
![families](https://img.shields.io/badge/families-3%2C800%2B-8b5cf6)
![version](https://img.shields.io/badge/version-5.1.0-2dd4bf)
![license](https://img.shields.io/badge/license-MIT-green)

### [⬇ 下载 LuBanJian-5.1.0.exe（50 MB，免安装）](https://github.com/ATMDS181/LuBanJian-Mobile-IDS/releases/latest)


![大屏](docs/images/dashboard.png)

---

## 为什么是"首款"

移动端安全产品不少，但要么装在手机上（要 root、要越狱、要装证书），要么属于企业 MDM（要部署、要授权、按终端收费）。

鲁班剑走的是第三条路：**不动手机，也不动网络设备，只用一台普通笔记本。** 笔记本开热点，手机连上来，流量在转发出去之前被完整看一遍——每台设备保留自己的 IP，谁在异常外联一目了然。

**手机不用 root、不用越狱、不用装证书；电脑不用虚拟机、不用额外网卡。** 一台普通笔记本开热点，手机连上，流量就已经在被看了。

## 规则库：24,308 条签名，3,800+ 家族

| 指标 | 数量 |
|---|---|
| 签名规则总数 | **24,308** 条 |
| 移动端专项规则 | **1,146** 条 |
| 覆盖恶意家族 / 攻击组织 | **3,800+** |
| 威胁类型 | **16 大类** |
| 当前最活跃的 49 个移动端家族（抽样核查） | 收录 **42 个（86%）** |

一条规则对应一个可识别的攻击特征：某个家族的 C2 域名、某次上线报到的 URI、某个木马的证书指纹、某类加载器的 JA3。命中即报出家族名，不是笼统的"发现可疑流量"。

## 收录了哪些热门家族

**安卓银行木马**——Anubis、ERMAC、SOVA、SharkBot、Cerberus、Octo / ExobotCompact、FluBot、Joker、Harly、Vultur、GoldDigger

**国家级间谍软件 / 监控**——Pegasus（NSO）、Predator、Hermit、Bahamut、APT-C-23、Arid Viper

**窃密木马**——Lumma Stealer、RedLine、Vidar、Agent Tesla、Formbook、DeerStealer、RisePro

**远控与渗透框架**——Cobalt Strike、Metasploit、Sliver、Mythic、Havoc、AsyncRAT、Quasar、NanoCore、Remcos、Medusa

**加载器 / 投放器**——Gholoader、Agent.BKY、Emotet、QakBot、IcedID、Dridex、Bazar

**僵尸网络与勒索**——Mirai、LockBit、BlackCat

**APT 组织**——Lazarus、Kimsuky、OceanLotus、Gamaredon、NOBELIUM、TA445、TA569

## 规则覆盖的 16 个面

| 检测面 | 规则量 | 能看到什么 |
|---|---:|---|
| C2 通信 / 上线心跳 | 9,182 | 木马回连、Beacon 心跳、指令拉取 |
| 凭据与数据窃取 | 5,991 | 账号密码、Cookie、钱包、通讯录外传 |
| 钓鱼与假登录页 | 3,004 | 仿冒银行 / 社交 / 支付页面 |
| 远控后门 | 1,878 | RAT 上线、屏幕控制、文件管理 |
| 加载器 / 投放器 | 1,692 | 二次载荷下载、白加黑、静默安装 |
| UA 与客户端特征 | 655 | 恶意 App 的固定 User-Agent |
| 间谍 / 监控软件 | 537 | 定位上报、通话记录、短信回传 |
| 勒索软件 | 415 | 加密器通信、赎金页、密钥协商 |
| 银行木马覆盖层 | 366 | 伪造网银界面、注入脚本 |
| 僵尸网络 | 299 | 受控主机心跳、DDoS 指令 |
| 代理 / 隧道 | 287 | 内网穿透、流量中转 |
| 漏洞利用 | 250 | 远程代码执行、提权利用 |
| TLS 指纹（JA3） | 102 | 木马专属的加密握手指纹 |
| 挖矿木马 | 98 | 矿池连接、Stratum 协议 |
| DGA / DNS 隧道 | 81 | 随机域名、隐蔽信道 |
| 广告欺诈 | 64 | 点击劫持、静默安装推广 |

## 看见之后，看到的是什么

**按设备看**——热点下每台手机、平板的流量与告警分布，哪一台在异常外联直接标出来。

**按域名看**——每台设备查过哪些域名、访问过哪些站点，带次数排行，可疑域名单独标红。

**按家族看**——命中的规则自动归到家族：Lumma Stealer 35 次、Bahamut 27 次、Agent.BKY 19 次……不用逐条读英文签名。

**按级别看**——高危 / 中危 / 低危三档，配中文说明。高危 94、中危 166、低危 27，一眼知道该先看哪一条。

**全中文**——`ET MOBILE_MALWARE Android/Spy.Bahamut Checkin` 显示为「安卓·间谍软件 Bahamut：上线报到」。家族名、CVE 号保留原文，因为翻成中文反而搜不到资料。

## 三分钟跑起来

**环境**：Windows 10 / 11 x64，管理员权限，约 100 MB 磁盘。不需要联网，不需要 Python。

1. 下载 [`LuBanJian-5.1.0.exe`](https://github.com/ATMDS181/LuBanJian-Mobile-IDS/releases/latest)（50 MB，单文件），双击
2. 点「① 一键安装环境」——Npcap 和 Suricata 已内置，全程自动，约 2–4 分钟
3. 打开「设置 → 网络和 Internet → 移动热点」，开关打开
4. 手机连上这个热点
5. 点「② 启动监测」，浏览器自动打开大屏

手机上随便刷点东西，大屏就会滚出新域名和命中的家族。

> 装完不需要重启。引擎停止、大屏关掉，热点照常工作、手机照常上网——观测失败不会变成断网事故。

## 中文研判长什么样

```
ET MOBILE_MALWARE Android/Spy.Bahamut Checkin
  → 安卓·间谍软件 Bahamut：上线报到

ET MOBILE_MALWARE Trojan-Banker.AndroidOS.Anubis.d (areadozemode.space in DNS Lookup)
  → 安卓·银行木马 Anubis：恶意域名（DNS 查询）→ areadozemode.space

ET MALWARE Cobalt Strike Beacon Observed
  → Windows·渗透框架 Cobalt Strike：心跳信标

ET DNS Query to a *.top domain - likely to be malicious
  → DNS 查询 .top 可疑域名，该类后缀常被恶意软件滥用
```

**分级口径**（本项目的判断，不是行业标准）：

| 等级 | 条件 | 例子 |
|---|---|---|
| 高危 | 有主动通信行为：上线、心跳、外连 C2、下载落地、漏洞利用 | `Cobalt Strike Beacon Observed` |
| 中危 | 情报命中但只看到查询：查了恶意域名、命中 JA3、可疑 UA | `Anubis 恶意域名（DNS 查询）` |
| 低危 | 纯观测：自写链路验证规则、策略类记录 | `[HTTP] Android App 明文请求` |

「只解析了恶意域名」刻意压在中危。DNS 查询不代表已经中招，可能只是某个 SDK 在探测。把它抬成高危，高危会占七成，反而没有重点。

## 能力边界

这一段比上面所有内容都重要。

**看得到**：DNS 查询的域名、TLS 握手里的 SNI / 证书 / JA3 指纹、明文 HTTP 的 URL 与 UA、IP 与端口、流量大小与时序。

**看不到**：HTTPS 正文、走了 DoH / DoT 的 DNS、QUIC 载荷、手机开 VPN 之后的任何特征、纯本地行为（读通讯录、录音、装应用）。

**签名检测不是杀毒软件。** 命中只证明「流量里出现了某个已知特征」，不代表设备一定中毒；没命中更不代表安全。0day、加壳变形、只对特定目标投放的样本，它认不出来。

把它当放大镜用，不要当判决书用。

## 常见问题

**为什么不做成手机 App？** 要 root / 越狱，还看不全。热点方案零侵入，代价是手机得在电脑附近。

**会不会拖慢网速？** 热点转发由系统内核完成，引擎只旁路复制一份流量。单台手机刷视频没有可感知差异。

**为什么我的 iPhone 一直在查 `.top` 域名？** 很常见。真实环境里见过一台 iPhone 每 35–45 秒查询一次 `dns.xxx.top`。这不一定是中毒，可能是某个 App 的 SDK 在探测。**这类现象正是这套工具的价值：先看见，再判断。**

**大屏上数字是 0？** 引擎还没产生日志，或者热点没开、手机没连上。先看设备卡里有没有手机 IP。

**装完提示找不到网卡？** 确认电脑拿到的是 `192.168.137.1`。不是的话说明热点没开，或者用的是别的共享方式。

## 版本记录

**v5.1.0**
- 全新品牌图标（剑盾雷达标识），exe + 窗口 + 任务栏统一更换
- 一键开启热点（WiFi 名 00000 / 密码 12345678）
- 修复抓包接口：Suricata -i 用网卡名而非 IP
- 文章页缩放按钮，正文字号加大
- 规则库 24,308 条，家族识别 3,800+

**v4.1.2**
- 修复窗口图标：spec datas 指向 src/assets（新图标），不再用旧 assets 目录
- exe 图标 + 窗口图标统一为剑盾雷达标识
- 规则库 24,308 条，家族识别 3,800+

**v4.1.1**
- 修复抓包接口错误：Suricata -i 参数改用网卡名而非 IP 地址
- 自动查找热点网卡 GUID，兜底用 -i any 抓全部流量
- 规则库 24,308 条，家族识别 3,800+

**v4.1.0**
- 新增「一键开启热点」按钮：WiFi 名 00000 / 密码 12345678
- 自动处理服务未启动、零信任软件拦截、Win10/Win11 兼容
- 全新品牌图标，文章页缩放按钮，正文字号加大
- 规则库 24,308 条，家族识别 3,800+

**v3.1.0**
- 全新品牌图标（剑尖朝下 · 512×512），exe 与程序窗口统一更换
- 文章页新增缩放按钮，正文字号加大
- 规则库 24,308 条，家族识别 3,800+

**v2.1.3**
- 修复安装包图标未更新问题：exe 与程序窗口统一使用全新品牌图标
- logo 调整为标准 512×512，剑尖朝下设计
- 文章页新增缩放按钮（60%–200%）

**v2.1.0**
- 全新品牌图标：剑盾雷达标识，应用窗口与 exe 均已更换
- 新增公众号封面与推广素材
- 规则库维持 24,308 条，家族识别持续优化

**v1.1.0**
- 大屏内置进主程序，不再依赖 Python 环境
- 规则库同步至 24,308 条，移动端专项 1,146 条
- 家族识别优化：新增国家级间谍软件与安卓银行木马识别，修正误判
- 主界面支持一键安装、启停、打开大屏，全流程不离开窗口

**v1.0.0** 首个公开版本：规则库、中文研判、Web 大屏、脚本化部署。

## 许可

程序本体 MIT，见 [LICENSE](LICENSE)。规则库版权归各上游数据提供方所有，本项目仅做合并与格式转换，遵循其原始许可，见 [NOTICE](NOTICE)。

## 免责声明

仅用于**自有设备**和**自有网络**的流量观测。抓取他人网络流量在多数司法辖区违法。使用者需自行承担合规责任。
