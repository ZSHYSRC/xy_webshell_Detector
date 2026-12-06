# 巡隐WEBSHELL扫描软件

一款**简洁全能的 WebShell 检测工具**，旨在帮助系统管理员、安全运维人员快速发现服务器上部署的 WebShell 恶意文件。<br>
检测核心采用纯 Go 实现，HTML 报告基于现代 JavaScript 与 CSS 构建，界面轻便且友好。<br>

## 功能特点

- **多语言覆盖**：PHP、ASP/ASPX、JSP、Python/Perl/ColdFusion 以及 HTML 静态页面。
- **纯 Go 实现，单文件运行**，支持 Windows、Linux、macOS，适配 amd64/arm64 等主流架构。
- **规则库内置，无需联网**，可完全离线使用。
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

1. 支持 Windows、Linux、macOS（纯 Go 实现，跨平台，支持 amd64/arm64 等主流架构，arm64 版暂未公开）。
2. 单文件程序，无需安装，直接运行。
3. 本地独立规则，规则库内置，无需联网，离线使用。

## 报告输出

支持纯文本报告和 HTML 报告两种输出格式；使用 `--unthreat` 还可额外生成无威胁报告。

## 检测性能

**实测样本22509**，其中可疑样本22493个，**平均速度: 617.4 文件/秒**。
<p align="center">
  <img src="%E6%A3%80%E6%B5%8B%E6%80%A7%E8%83%BD-%E5%8F%AF%E7%96%91%E6%A0%B7%E6%9C%AC%E6%A3%80%E6%B5%8B.png" width="700" alt="检测性能-可疑样本检测">
</p>

**实测正常文件110600**，**平均速度: 582.0 文件/秒**。
<p align="center">
  <img src="%E6%A3%80%E6%B5%8B%E6%80%A7%E8%83%BD-%E6%AD%A3%E5%B8%B8%E6%96%87%E4%BB%B6%E6%A3%80%E6%B5%8B.png" width="700" alt="检测性能-正常文件检测">
</p>

## 使用方法

```bash
./xy-linux-amd64 [选项] <扫描路径>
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
chmod 777 xy-linux-amd64
```

```bash
./xy-linux-amd64 /var/www                          # 生成 report.txt、report.html
./xy-linux-amd64 -v /var/www                       # 生成详细结果的 TXT、HTML 报告
./xy-linux-amd64 --html --txt --name www /var/www  # 指定输出文件名
./xy-linux-amd64 --workers 8 /var/www              # 8 个并发扫描
```

### Windows 使用示例

```bat
xy-amd64.exe D:\webshell                             :: 生成 report.txt、report.html
xy-amd64.exe -v D:\webshell                          :: 生成详细结果的 report.txt、report.html
xy-amd64.exe --lang php,asp,jsp D:\webshell          :: 仅启用 PHP、ASP、JSP 检测
xy-amd64.exe --depth 15 D:\webshell                  :: 最大递归目录深度 15
```

## linux扫描示意图

<p align="center">
  <img src="linux-%E8%99%9A%E6%8B%9F%E6%9C%BA-%E6%89%AB%E6%8F%8F%E7%A4%BA%E6%84%8F%E5%9B%BE1.png" width="700" alt="linux-虚拟机-扫描示意图1">
  <br><br>
  <img src="linux-%E8%99%9A%E6%8B%9F%E6%9C%BA-%E6%89%AB%E6%8F%8F%E7%A4%BA%E6%84%8F%E5%9B%BE2.png" width="700" alt="linux-虚拟机-扫描示意图2">
  <br><br>
  <img src="linux-%E8%99%9A%E6%8B%9F%E6%9C%BA-%E6%89%AB%E6%8F%8F%E7%A4%BA%E6%84%8F%E5%9B%BE3.png" width="700" alt="linux-虚拟机-扫描示意图3">
</p>

---

## windows扫描示意图

<p align="center">
  <img src="windows-%E8%99%9A%E6%8B%9F%E6%9C%BA-%E6%89%AB%E6%8F%8F%E7%A4%BA%E6%84%8F%E5%9B%BE1.png" width="700" alt="windows-虚拟机-扫描示意图1">
  <br><br>
  <img src="windows-%E8%99%9A%E6%8B%9F%E6%9C%BA-%E6%89%AB%E6%8F%8F%E7%A4%BA%E6%84%8F%E5%9B%BE2.png" width="700" alt="windows-虚拟机-扫描示意图2">
  <br><br>
  <img src="windows-%E8%99%9A%E6%8B%9F%E6%9C%BA-%E6%89%AB%E6%8F%8F%E7%A4%BA%E6%84%8F%E5%9B%BE3.png" width="700" alt="windows-虚拟机-扫描示意图3">
</p>

## 声明

本软件**著作权**归权利人所有（**软著登记号：2026SR1088675**；**软件全称：巡隐WEBSHELL扫描软件**）。

本软件**仅供个人非商业免费使用**。未经权利人书面许可，禁止转售、倒卖、二次分发、嵌入其他产品、逆向分析或用于任何商业场景。

本项目仅发布编译后的程序，源代码不予公开。使用本软件须符合法律法规要求。
