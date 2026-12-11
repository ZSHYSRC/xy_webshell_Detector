# 巡隐WEBSHELL扫描软件

一款**简洁全能的 WebShell 检测工具**，旨在帮助系统管理员、安全运维人员快速发现服务器上部署的 WebShell 恶意文件。<br>
检测核心采用纯 Go 实现，HTML 报告基于现代 JavaScript 与 CSS 构建，界面轻便且友好。<br>

## 功能特点

- **多语言覆盖**：PHP、ASP/ASPX、JSP、Python/Perl/ColdFusion 以及 HTML 静态页面。
- **纯 Go 实现，单文件运行**，支持 Windows、Linux、macOS，适配 amd64/arm64 等主流架构。
- **规则库内置**，无需联网，可完全离线使用。
- **自动处理编码混淆与词法混淆**，提升对加密/变形 WebShell 的检出率。
- 支持白名单规则、低危结果展示、恶意文件 MD5 显示。
- 输出纯文本（TXT）与 HTML 两种报告，支持无威胁报告。

## 支持检测的文件类型

| 文件类型 | 扩展名 |
| --- | --- |
| 动态脚本 | `.php` `.php3` `.php4` `.php5` `.php7` `.php8` `.phtml` `.phps` `.inc` `.ccc` `.htaccess` `.asp` `.asa` `.aspx` `.ascx` `.ashx` `.asmx` `.axd` `.soap` `.jsp` `.jspx` `.jspf` `.java` `.py` `.pyw` `.pl` `.cgi` `.cfm` `.cfml` `.cfswf` `.cfc` |
| 静态文件 | `.html` `.htm` `.xhtml` `.jpg` `.jpeg` `.gif` `.png` `.webp` |

> 提示：静态页面检测在命令行中对应 `--lang webpage`，随 `--lang all` 默认启用。

## 运行方式

1. 支持 Windows、Linux、macOS（纯 Go 实现，跨平台，提供 amd64 与 arm64 版本）。
2. 单文件程序，无需安装，直接运行。
3. 本地独立规则，规则库内置，无需联网，离线使用。


## 报告输出

支持纯文本报告和 HTML 报告两种输出格式；使用 `--unthreat` 还可额外生成无威胁报告。

## 检测性能

**测试集构成**：恶意样本取自 GitHub 公开 WebShell 仓库与工具集（AntSword 蚁剑、Behinder 冰蝎、Godzilla 哥斯拉、JSP-WebShells、ysrc、fuzzdb-webshell、web-malware-collection、Backdoor Dev Shells 等），以及自行整理的免杀、AI 生成变种与一句话变形。正常样本取自 WordPress、phpCMS、phpMyAdmin、Smarty、Yii、JSPGen CMS、jShop、Struts 等项目的完整源码，外加 Discuz 报错页、加解密类库、编辑器上传页、探针等易被误判的文件；这些正常样本均经人工复核，其中包含其他检测引擎报出、但确认无害的文件。

**实测样本22509**，跳过 10 个，有效样本 22499 个，检出 22493 个（**漏报 6 个，检出率 99.97%**），**平均速度: 617.4 文件/秒**。
<p align="center">
  <img src="images/%E6%A3%80%E6%B5%8B%E6%80%A7%E8%83%BD-%E5%8F%AF%E7%96%91%E6%A0%B7%E6%9C%AC%E6%A3%80%E6%B5%8B.png" width="700" alt="检测性能-可疑样本检测">
</p>

**实测正常文件110600**，**本次测试集范围内误报 0 个**，**平均速度: 582.0 文件/秒**。
<p align="center">
  <img src="images/%E6%A3%80%E6%B5%8B%E6%80%A7%E8%83%BD-%E6%AD%A3%E5%B8%B8%E6%96%87%E4%BB%B6%E6%A3%80%E6%B5%8B.png" width="700" alt="检测性能-正常文件检测">
</p>

## 使用方法

```bash
./linux-amd64 [选项] <扫描路径>
```

不带扫描路径运行时，程序会进入交互式引导，依次询问扫描路径、是否生成 HTML 报告、输出目录与输出文件名。

### 选项说明

| 选项 | 说明 |
| --- | --- |
| `-h` | 显示帮助信息 |
| `-V` | 查看版本号与有效期 |
| `-v` | 详细输出模式（显示关键代码片段等） |
| `-r=false` | 关闭递归扫描（默认递归扫描子目录） |
| `-d FILE` | 指定规则数据库文件 |
| `-o DIR` | 指定输出目录（默认：程序所在目录） |
| `-name NAME` | 指定输出文件名（同时作用于 TXT/HTML/无威胁报告） |
| `--depth NUM` | 最大递归目录深度（默认：10） |
| `--workers NUM` | 并发扫描数（默认：取 CPU 核数） |
| `--lang LIST` | 检测语言：`php`、`asp`、`jsp`、`oths`、`webpage`，可逗号分隔（默认：`all`） |
| `--max-size N` | 单文件最大扫描体积，单位 MB（默认：5） |
| `--txt=false` | 不生成 TXT 报告（默认生成） |
| `--html=false` | 不生成 HTML 报告（默认生成） |
| `--unthreat` | 额外输出无威胁报告 |
| `--md5=false` | 报告中不显示恶意文件 MD5（默认显示） |
| `--show-low=false` | 报告中不显示低危结果（默认显示） |
| `--whitelist=false` | 关闭白名单规则（默认启用） |
| `--progress=false` | 关闭扫描进度百分比显示（默认显示） |

### Linux 使用示例

国际惯例，使用前先赋权，例如：

```bash
chmod +x linux-amd64
```

```bash
./linux-amd64 /var/www                              # 生成 report.txt、report.html
./linux-amd64 -v /var/www                           # 生成详细结果的 TXT、HTML 报告
./linux-amd64 --html --txt --name www /var/www      # 指定输出文件名
./linux-amd64 --workers 8 /var/www                  # 8 个并发扫描
```

### Windows 使用示例

```bat
windows-amd64.exe D:\webshell                         :: 生成 report.txt、report.html
windows-amd64.exe -v D:\webshell                      :: 生成详细结果的 report.txt、report.html
windows-amd64.exe --lang php,asp,jsp D:\webshell      :: 仅启用 PHP、ASP、JSP 检测
windows-amd64.exe --depth 15 D:\webshell              :: 最大递归目录深度 15
```

## windows扫描示意图

<p align="center">
  <img src="images/windows-%E8%99%9A%E6%8B%9F%E6%9C%BA-%E6%89%AB%E6%8F%8F%E7%A4%BA%E6%84%8F%E5%9B%BE1.png" width="700" alt="windows扫描示意图1">
  <br><br>
  <img src="images/windows-%E8%99%9A%E6%8B%9F%E6%9C%BA-%E6%89%AB%E6%8F%8F%E7%A4%BA%E6%84%8F%E5%9B%BE2.png" width="700" alt="windows扫描示意图2">
  <br><br>
  <img src="images/windows-%E8%99%9A%E6%8B%9F%E6%9C%BA-%E6%89%AB%E6%8F%8F%E7%A4%BA%E6%84%8F%E5%9B%BE3.png" width="700" alt="windows扫描示意图3">
</p>

---

## linux扫描示意图

<p align="center">
  <img src="images/linux-%E8%99%9A%E6%8B%9F%E6%9C%BA-%E6%89%AB%E6%8F%8F%E7%A4%BA%E6%84%8F%E5%9B%BE1.png" width="700" alt="linux扫描示意图1">
  <br><br>
  <img src="images/linux-%E8%99%9A%E6%8B%9F%E6%9C%BA-%E6%89%AB%E6%8F%8F%E7%A4%BA%E6%84%8F%E5%9B%BE2.png" width="700" alt="linux扫描示意图2">
  <br><br>
  <img src="images/linux-%E8%99%9A%E6%8B%9F%E6%9C%BA-%E6%89%AB%E6%8F%8F%E7%A4%BA%E6%84%8F%E5%9B%BE3.png" width="700" alt="linux扫描示意图3">
</p>

## 下载与文件校验

本版本直接发布各平台可执行文件。下载后建议先核对校验值，确认文件完整、未被篡改后再运行。

| 文件 | 平台 / 架构 | 大小 | SHA256 | MD5 |
| --- | --- | --- | --- | --- |
| `windows-amd64.exe` | Windows / x86-64 | 23.79 MiB | `56dc4807e1d9810cecd0bb682412568436c3950704d2d20914e72eacad2c7f6c` | `5c820b3729156be486b6f5f3470e9cec` |
| `linux-amd64` | Linux / x86-64 | 21.47 MiB | `6c05d5d748e9345a61121ac2986e71041eafce73102cad516104c71bed7e8b5f` | `e2adc28acbd98cdf22dab13bececbe68` |
| `linux-arm64` | Linux / ARM64 | 19.94 MiB | `1c23ebc6e7667c09359fbed7e96fbd82a502b051061fada2ea9f6016941cb828` | `9ec4d34d5babe1e85919e640e5e91a5c` |
| `darwin-amd64` | macOS / x86-64 | 21.93 MiB | `342f5362f522c4494242b85216629eef4d1619b5aece3d7f8c1a012c338bb0f3` | `7da8e1c9016f97dc33faee82535c81d0` |
| `darwin-arm64` | macOS / Apple Silicon | 20.27 MiB | `61dbd3080d2733046602ad10091a2adae08b94850aa172c14783d9bc7379c614` | `b0095370c420e7df9adbff17c49bfdc5` |

> **建议以 SHA256 为准**；MD5 仅便于与既有流程或报告中的 MD5 习惯对照，不作为完整性判断依据。校验值不一致的文件请勿运行。

## 声明

本软件著作权归权利人所有（软著登记号：2026SR1088675；软件全称：巡隐WEBSHELL扫描软件）。

本软件**仅供个人非商业使用**。
