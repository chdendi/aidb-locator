<div align="right">

**中文** | [English](./README_en.md)

</div>

<h1 align="center">aidb-locator</h1>

<p align="center">
  <strong>脱离 Android Studio 的 Android UI 调试桥 —— Web Inspector · MCP Server · CLI 三位一体</strong>
</p>

<p align="center">
  <a href="https://github.com/chdendi/aidb-locator/actions/workflows/ci.yml">
    <img src="https://github.com/chdendi/aidb-locator/actions/workflows/ci.yml/badge.svg" alt="CI">
  </a>
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat&logo=python&logoColor=white" alt="Python 3.10+">
  <img src="https://img.shields.io/badge/MCP-Compatible-6E56CF?style=flat" alt="MCP Compatible">
  <a href="./LICENSE">
    <img src="https://img.shields.io/badge/License-Apache_2.0-blue.svg" alt="License: Apache-2.0">
  </a>
</p>

<p align="center">
  基于字节跳动 <a href="https://github.com/bytedance/CodeLocator">CodeLocator</a> 协议构建：让开发者在浏览器里像 Figma 一样检查并实时修改真机 View，也让 AI Coding Agent 通过 MCP 直接看见、定位并验证 Android UI。
</p>

---

![aidb-ui screenshot](docs/img/aidb-ui-screenshot.png)

<!-- 📸 可选补充交互 GIF（录屏：点击截图命中 View → Figma 测距 → 实时改文字/Padding → 一键撤销）：
![aidb-ui interactive demo](docs/img/aidb-ui-demo.gif)
-->

## 为什么做它？

- **对开发者**：不需要打开沉重的 Android Studio Layout Inspector，一条 `aidb-ui` 即可在浏览器中查看 View 树、透明层穿透点选、Figma 风格间距测量、所见即所得修改属性与一键撤销。
- **对 AI Agent**：补齐移动端视觉与 UI 操控原语——通过标准 MCP Server 暴露 10 个结构化工具，支持抓取 View 树、坐标命中、实时属性修改、单 View 渲染截图、深度链接跳转与应用文件读写。
- **工程克制**：一套协议核心（`adb → protocol → models → commands`）同时驱动 Web UI、MCP Server 与 CLI，全命令采用 `shlex.quote` 参数转义与安全临时文件自动清理，兼容 QEMU 模拟器截图超时回退。

---

## 快速开始

### 1. 安装（前置：`adb` 在 PATH 中，被测 Debug 包已集成 CodeLocator SDK）

```bash
pip install git+https://github.com/chdendi/aidb-locator.git
```

### 2. 三种使用方式

| 入口 | 启动命令 | 适用场景 |
|------|----------|----------|
| **Web UI（推荐）** | `aidb-ui` | 浏览器可视化检查、Figma 标尺测距、所见即所得改样式、导出独立 HTML 快照 |
| **MCP Server** | `aidb serve` | 接入 Claude Code / Cursor，让 AI Agent 自动查布局、验证 UI 修改与截单 View |
| **CLI** | `aidb layout` / `aidb edit` | 终端脚本、自动化验证与快速定位 |

---

## Web UI 核心交互

```bash
aidb-ui                  # 自动选端口并打开浏览器
aidb-ui --port 8888      # 指定端口
aidb-ui --no-browser     # 仅启动服务
aidb-ui --host 0.0.0.0   # 局域网共享（打印安全警告）
```

- **三栏布局与精准命中**：左 View 树 + 中间真机截图 + 右侧属性/编辑面板；点击截图任意位置自动跳过透明 overlay 容器命中目标 View；悬停展示红虚框及 **selected ↔ hover 间的 Figma 风格距离标尺**；选中节点自动展开树并叠加 padding（绿）/ margin（黄）可视化层；支持触控板双指捏合缩放与平移。
- **所见即所得编辑 + 撤销状态机**：实时修改文字、Padding、Margin、透明度、背景色、文字色/字号、可见性、宽高、位移与缩放；修改后自动刷新并按 `mem_addr` 保持焦点，支持一键撤销。
- **AI 协作导出**：一键 **Copy element**（完整层级链 + Activity/Fragment + 属性 Markdown，直接喂给 AI）、**Copy 改动**（原值 → 新值汇总）、导出离线独立 HTML 快照与单 View 渲染截图。

> 没看到 View 树？右侧会有橙色提示（常见原因：非 Debug 包 / 当前页面不是目标 App / 未集成 CodeLocator SDK）。截图功能不依赖 SDK，仍可独立使用。

---

## MCP Server：让 AI Agent 直接操控与验证 UI

在 Claude Code / Cursor 中注册：

```json
{
  "mcpServers": {
    "aidb-locator": {
      "command": "aidb",
      "args": ["serve"]
    }
  }
}
```

**典型 AI 协作闭环示例**：

> 你：“检查当前 Android 详情页主按钮的 padding 和文字颜色，把左右 padding 临时调成 24dp 截张图给我确认。”
>
> Agent 自动调用：`aidb_grab_layout`（定位目标按钮的 `mem_addr` 与当前属性）→ `aidb_edit_view(edit_type="P", value="24,12,24,12")`（真机实时生效）→ `aidb_capture_view`（返回修改后的 View 渲染 PNG 供核对）。

| MCP Tool | 对应 CLI | 能力说明 |
|----------|----------|----------|
| `aidb_grab_layout` | `aidb layout` | 获取完整 View 层级树 + Activity / Fragment / Schema |
| `aidb_edit_view` | `aidb edit` | 实时编辑 View 属性（文字、边距、颜色、可见性等） |
| `aidb_get_touch_view` | `aidb touch` | 按屏幕坐标定位命中的 View |
| `aidb_mock_touch` | `aidb click` | 模拟点击指定坐标 |
| `aidb_send_schema` | `aidb schema` | 发送 Deep Link Schema 跳转页面 |
| `aidb_list_files` | `aidb files` | 获取应用沙箱文件目录树 |
| `aidb_operate_file` | `aidb file-op` | 复制、移动、删除应用内文件 |
| `aidb_capture_view` | `aidb capture` | 抓取单个 View 渲染截图（返回 PNG） |
| `aidb_get_view_data` | `aidb view-data` | 读取 View 绑定数据 |
| `aidb_set_view_data` | `aidb view-data --set` | 写入 View 绑定数据 |

---

## 架构设计

```mermaid
flowchart LR
    subgraph Interfaces["薄适配层 (Thin Adapters)"]
        UI["Web UI<br/>FastAPI + Canvas<br/>(ui/server.py)"]
        MCP["MCP Server<br/>Claude Code / Cursor<br/>(mcp_server.py)"]
        CLI["Click CLI<br/>终端与脚本<br/>(cli.py)"]
    end

    subgraph Core["协议与能力核心"]
        CMD["CodeLocator API<br/>10 项高层能力<br/>(commands.py)"]
        PROTO["Protocol Codec<br/>Base64 / Zlib / JSON<br/>(protocol.py + models.py)"]
        ADB["AdbClient<br/>shlex.quote 安全封装<br/>+ QEMU 截图超时回退<br/>(adb.py)"]
    end

    DEV["Android 设备 / 模拟器<br/>CodeLocator SDK (Broadcast)"]

    UI --> CMD
    MCP --> CMD
    CLI --> CMD
    CMD --> PROTO --> ADB --> DEV
```

---

<details>
<summary><strong>CLI 常用命令与 EditType 速查表（点击展开）</strong></summary>

### 常用命令

```bash
# 设备与 UI 检查
aidb devices                            # 列出已连接设备
aidb layout [--json]                    # 查看 View 层级树
aidb activity                           # 查看当前 Activity + Fragment
aidb touch 540 960                      # 定位坐标 (540, 960) 的 View

# 操控、跳转与文件
aidb click 540 960                      # 模拟点击
aidb edit <view_addr> T "新文字"         # 修改 View 文字
aidb edit <view_addr> P "16,8,16,8"     # 修改 padding
aidb schema "myapp://home"              # 发送深度链接
aidb files                              # 浏览应用文件
aidb file-op <source> <target> copy     # 文件操作
aidb capture <view_addr> -o shot.png    # 单 View 截图
aidb view-data <view_addr> [--set "..."] # 读写 View 数据
```

全局选项：`--device / -d <serial>`（多设备指定序列号）、`--json`（JSON 输出）。

### EditType 代码速查

| 代码 | 属性 | 示例 |
|------|------|------|
| `T` | 文字 | `aidb edit <addr> T "Hello"` |
| `P` | Padding | `aidb edit <addr> P "16,8,16,8"` |
| `M` | Margin | `aidb edit <addr> M "0,16,0,16"` |
| `A` | 透明度 | `aidb edit <addr> A "0.5"` |
| `B` | 背景色 | `aidb edit <addr> B "#FF0000"` |
| `TC` | 文字颜色 | `aidb edit <addr> TC "#333333"` |
| `TS` | 文字大小 | `aidb edit <addr> TS "16"` |
| `VF` | 可见性 | `aidb edit <addr> VF "V/I/G"` |
| `LP` | 宽高 | `aidb edit <addr> LP "200,100"` |
| `TXY` | 位移 | `aidb edit <addr> TXY "10,20"` |
| `SCXY` | 缩放 | `aidb edit <addr> SCXY "1.5,1.5"` |

</details>

## 本地开发与测试

```bash
git clone https://github.com/chdendi/aidb-locator.git
cd aidb-locator
pip install -e ".[dev]"

pytest                                # Python 单元测试与 UI API 测试
node --test tests/ui/test_findViewAt.mjs  # 前端 View 命中算法单测
```

## License

Apache 2.0 — 详见 [LICENSE](./LICENSE)。

本项目是 [CodeLocator](https://github.com/bytedance/CodeLocator) 协议的独立 CLI / MCP / Web UI 客户端，CodeLocator 由 ByteDance 开发。
