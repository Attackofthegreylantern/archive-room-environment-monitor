# 智能档案室温湿度监测系统

Archive Room Environment Monitor · 范书湘

北京邮电大学《物联网技术导论》综合实验项目。使用 RS-WS-ETH-6 系列传感器、FastAPI、SQLite 和 React。设备通过 TCP 2404 接入，网页和 API 使用 HTTP 8000。浏览器会按北京时间显示采样和预警时间。

## 快速启动

在项目目录打开 PowerShell。首次安装需要 Python 3.12 和互联网。交付包包含已构建的网页，启动时只需要 Python。若通过 Git 克隆源码，先按下文「前端开发」运行 `npm.cmd ci` 和 `npm.cmd run build`。若 Windows 找不到 Python，可从 [Python for Windows](https://www.python.org/downloads/windows/) 安装并添加到 PATH。

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\Start-ArchiveMonitor.ps1 -Mode Setup
powershell -NoProfile -ExecutionPolicy Bypass -File .\Start-ArchiveMonitor.ps1 -Mode All
```

打开 [监控网页](http://127.0.0.1:8000/) 或 [Swagger API 文档](http://127.0.0.1:8000/docs)。在 PowerShell 按 Ctrl+C 可以停止本次启动。接收日志位于 `data/logs/receiver.log`，Web 服务日志显示在控制台。命令中的执行策略只对当前 PowerShell 进程生效。

所有依赖可在接网线前装好。运行、转发、入库、SSE 和查看网页都走本机或传感器所在局域网。无需在断开 VPN 后重新安装依赖。

需要分开观察服务时，在两个 PowerShell 窗口分别运行以下命令。

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\Start-ArchiveMonitor.ps1 -Mode Receiver
powershell -NoProfile -ExecutionPolicy Bypass -File .\Start-ArchiveMonitor.ps1 -Mode Api
```

## 无设备时演示

进入「系统设置」，打开「演示模式」并保存。后端生成单独的演示设备与历史记录，展示页面和 CSV 都带有演示来源标记。设置任意需要测试的阈值后，可以查看、确认及处理预警。阈值初始为空。

关闭演示模式可以查看真实设备和真实历史。演示数据保留在同一数据库的独立数据来源中，并拥有独立设备 ID。

## 接入第一次实验用的传感器

### 1. 恢复实验时的连线与配置

给传感器通电，用网线直连电脑的以太网口或接到同一交换机。在 Windows 按 Win+R，输入 `ncpa.cpl`，打开「以太网」的 IPv4 属性。直连时可以填写报告中已验证的值，默认网关留空。实验一最终配置如下。

| 项目 | 第一次实验记录 |
| --- | --- |
| 电脑以太网 IP | `192.168.1.127` |
| 传感器静态 IP | `192.168.1.9` |
| 两端子网掩码 | `255.255.255.0` |
| 传感器「服务器 1」目标地址 | `192.168.1.127` |
| 传感器「服务器 1」目标端口 | `2404` |
| 传感器终端地址 | `10089534` |
| 传感器工作模式 | 温湿度探头 |

用 `RSETH-DXT-XV33` 搜索设备，查看工具显示的本机 IP 是否为以太网 IP。若工具选到 Wi-Fi 或 VPN 虚拟网卡，可暂时关闭 VPN，再读回设备参数。电脑以太网静态 IPv4 的变更只涉及该网卡。使用其他现场地址时，两端保持同一网段，同时修改传感器目标地址和项目 `.env`。参数写入后读回核对，按厂家说明断电重启设备，使配置生效。

```powershell
ipconfig
ping 192.168.1.9
```

`ping` 能确认 IP 层是否通畅。接下来用「原始报文诊断」确认设备是否实际连到了 TCP 2404。

### 2. 配置厂家平台的本地解析端口

在 RS-RJ-K 环境监控平台打开「系统 → 系统属性 → 通讯配置」。把你第一次实验使用的「2.0 监听设备」端口从 `2404` 改为 `2405`，保存。确保该端口能从本机回环地址 `127.0.0.1` 访问。

在原有网络设备中核对终端地址和节点 1，开启历史记录并使用 SQLite 数据库。把正常记录间隔设为平台支持的最短合适值，同时按需要调整报警记录间隔。点击平台的「运行」。实验电脑上安装的平台历史库已核对为以下文件。

```text
C:/Program Files (x86)/山东仁科测控技术有限公司/山东仁科环境监控平台/data.db
```

设备端仍向电脑的以太网 IP 和 TCP `2404` 发送。项目的接收器透传整个 TCP 数据流及厂家应答到本机 `2405`。厂家平台识别终端、解码并写历史库。项目每 5 秒检查该库是否新增数据，实际更新速度取决于厂家平台写记录的间隔。本机实验数据库原设置为每 5 分钟记录，界面判定离线的时间应大于厂家实际写入周期。

### 3. 运行项目并验证新读数

将 `.env.example` 复制为 `.env`。安装脚本首次运行时会自动创建该文件。如果沿用上面的实验配置，将下面的值对应填入 `.env`，然后运行启动脚本。在别的电脑上应以设备读回值和当地安装目录填写。

```dotenv
RECEIVER_MODE=renke_bridge
RECEIVER_TRANSPORT=tcp
RECEIVER_HOST=0.0.0.0
RECEIVER_PORT=2404
SENSOR_TERMINAL_ADDRESS=10089534
SENSOR_IP=192.168.1.9
SENSOR_SERVER_IP=192.168.1.127
RENKE_FORWARD_PORT=2405
RENKE_NODE_ID=1
RENKE_SQLITE_PATH='C:/Program Files (x86)/山东仁科测控技术有限公司/山东仁科环境监控平台/data.db'
```

1. 关闭本系统的「演示模式」。打开「设备管理 → 原始报文诊断」，查看传感器 IP 发起的连接、入站报文和厂家平台应答。
2. 看厂家平台中设备是否在线，并等待该平台写下新记录。
3. 在本系统「实时监测」确认采样时间持续更新、设备显示在线。对照传感器屏幕和网页读数。
4. 拔线后等待设置中的离线判定时间，检查设备状态是否转为离线。接回时观察下一条新记录。
5. 若需要把验收结果带回有互联网时检查，保存网页截图或导出的 CSV。本地原始报文及采样已写入 SQLite，重连后仍可查看。

若只想检测设备送出的字节，使用 `RECEIVER_MODE=diagnostic`。实验正式传输用 TCP，诊断可用 `RECEIVER_TRANSPORT=udp` 或 `both`。纯诊断会写原始报文和十六进制日志。换回厂家解析链路后才能生成该型号的真实读数。

## 排查设备接入

| 现象 | 检查 |
| --- | --- |
| 搜索到设备，但始终没有连接记录 | 读回「服务器 1」目标地址和目标端口。第一次实验中，目标曾误填为 `192.168.0.100`。确认本机以太网当前地址和 `.env` 一致 |
| 2404 无法监听 | 使用 `netstat -ano \| findstr :2404` 查看占用。旧的 RS-RJ-K 实验设置可能依旧使用 2404 |
| 接收器在监听，但直连无法接入 | 检查以太网链路、网段和 Windows 防火墙入站规则。可将 TCP 2404 规则限定到传感器 IP |
| 原始字节出现，厂家平台未就绪 | 检查 RS-RJ-K 已「运行」、2.0 端口为 2405。用 `Test-NetConnection 127.0.0.1 -Port 2405` 检查 |
| 厂家平台有实时值，但本系统仍显示旧值 | 检查点位是节点 1、启用了历史记录、数据路径正确，等待厂家平台写入一个完整记录周期 |
| 实验旧记录可见，设备仍离线 | 在线状态只依据最新有效记录的时间。等待一条时间在离线窗口内的新记录 |
| 网页接口不可用 | 打开 `/api/v1/health` 并核对 Web 端口 8000，检查两个 PowerShell 服务的日志 |

在设备连网前，可用只读历史导入检查数据库适配器。此命令按 `.env` 的终端和节点筛选，导入相同记录多次也只保留一份。

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\Start-ArchiveMonitor.ps1 -Mode Import
```

### 协议确认范围

实验指导书第 1.1 节、第一次实验报告、随附传感器手册 V3.4 第 5 章和 RS-RJ-K 平台手册共同确认了 TCP 入口、八位终端地址、登录帧、心跳帧、主动上送以及探头模式。公开资料未给出这一实验型号各帧的边界、长度、类型码、终端地址编码、温湿度偏移与倍率、校验算法、设备时间和登录/心跳应答格式。厂商另外销售 Modbus-TCP 版本，它有对应的型号标签和文档。实验使用的 RS-RJ-K 2.0 链路按厂家平台解析，直连解码接口保留在 `backend/protocol.py`。参见[厂商传感器手册](https://save.jnrsmcu.com/%E4%BA%A7%E5%93%81%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E%E4%B9%A6/%E7%BD%91%E7%BB%9C%E5%9E%8B%E4%BA%A7%E5%93%81/%E7%BD%91%E7%BB%9C%E5%9E%8B/RS-WS-ETH-6%E7%B3%BB%E5%88%97%E4%BB%A5%E5%A4%AA%E7%BD%91%E5%9E%8B%E6%B8%A9%E6%B9%BF%E5%BA%A6%E5%8F%98%E9%80%81%E5%99%A8%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.pdf)和[厂商监控平台手册](https://save.jnrsmcu.com/%E4%BA%A7%E5%93%81%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E%E4%B9%A6/%E7%BD%91%E7%BB%9C%E5%9E%8B%E4%BA%A7%E5%93%81/%E7%BD%91%E7%BB%9C%E5%9E%8B/RS-RJ-K%E5%B1%B1%E4%B8%9C%E4%BB%81%E7%A7%91%E7%8E%AF%E5%A2%83%E7%9B%91%E6%8E%A7%E5%B9%B3%E5%8F%B0%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E%E4%B9%A6.pdf)。

在实机安装的数据库中已验证 `tbHistory` 的 `DeviceAddr`、`NodeId`、`Tem`、`Hum`、`RecordTime`、`Source` 和 `ID` 字段。导入采用实验记录使用的 `Source = 0`，并核对终端地址、节点、时间和数值。厂家记录时间解释为北京时间。设备自身时间无法确认，保留为空。系统单独记录实际导入时间和 TCP 接收时间。

TCP 原始报文按会话和接收片段保存，完整十六进制可在诊断 API 查看；一个 TCP 片段可能包含任意数量的设备帧。诊断表保留最近 10,000 条。厂家桥接的样本和单个 TCP 片段没有已证实的一一映射，样本的 `raw_payload` 留空，原始字节在诊断表中按会话及收包时间查找。若来源 IP 与配置不符，TCP 连接不会被转发。

## 四层系统架构

```mermaid
flowchart LR
    subgraph A["感知层"]
        Probe["RS-WS-ETH-6 温湿度探头"]
    end
    subgraph B["网络层"]
        Ethernet["以太网 · TCP 2404"]
    end
    subgraph C["平台处理层"]
        Receiver["Python 接收器与十六进制诊断"]
        Vendor["RS-RJ-K 本机 TCP 2405 · 厂家解码"]
        Importer["只读 SQLite 同步 · 数值校验"]
        DB[("项目 SQLite · 样本 / 预警 / 设置 / 报文")]
        API["FastAPI · HTTP 8000"]
        Demo["演示采样生成器"]
    end
    subgraph D["应用层"]
        Browser["React 网页 · 总览 / 实时 / 历史 / 预警 / 设备 / 设置"]
    end
    Probe --> Ethernet --> Receiver
    Receiver <--> Vendor
    Receiver --> DB
    Vendor --> Importer --> DB
    Demo --> DB
    DB <--> API
    API <-->|REST / CSV / SSE| Browser
```

## 项目目录

```text
archive-monitor/
├── backend/                配置、协议适配、接收服务、SQLite、API
│   ├── schema.sql          数据库结构及索引
│   ├── receiver.py         独立传感器接收进程
│   ├── protocol.py         解析接口及厂家历史库适配器
│   └── api.py              REST、CSV 和 SSE
├── frontend/
│   ├── src/                React 页面、组件、样式与 API 客户端
│   ├── dist/               已构建网页，由 FastAPI 提供
│   └── e2e/                浏览器端到端测试
├── tests/                  后端与网络测试
├── docs/                   API 说明和测试结果
├── .env.example            配置示例
├── requirements.txt        Python 依赖
└── Start-ArchiveMonitor.ps1
```

## 前端开发

另开 PowerShell，在项目根目录运行。开发服务通过 Vite 把 `/api` 代理到本机 `8000`，SSE 使用同一路径。修改 API 端口时可通过 `ARCHIVE_API_PROXY` 修改代理地址。

```powershell
cd frontend
npm.cmd ci
npm.cmd run dev
```

打开终端显示的 `http://localhost:5173`。重新构建最终网页可运行 `npm.cmd run build`。若启动 API 后才首次生成 `dist`，重启 API 即可看到网页。

## 测试与接口

- [API 接口说明](docs/API.md)
- [测试结果](docs/TESTS.md)

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\Start-ArchiveMonitor.ps1 -Mode Test
```

