# HomeKit Bridge 指南

通过 HAP-Python 实现 HomeKit 桥接，让 iPhone、Mac 用户在 Apple 家庭 App 和 Siri 中直接控制米家设备。

## 架构

```
Apple 家庭 / Siri  →  HomeKit Bridge (HAP-Python)  →  Flask REST API  →  米家设备
                    独立进程，端口 51826                  python run.py
```

Bridge 作为**独立进程**运行，通过 HTTP 调用 Flask REST API 控制设备（与 MCP Server 相同模式）。

---

## 安装

```bash
pip install -e ".[homekit]"
```

会安装以下依赖：
- `HAP-python[QRCode]` >= 5.0 — HomeKit 协议实现
- `httpx` >= 0.27 — HTTP 客户端
- `pyyaml` >= 6.0 — YAML 配置解析

> **Windows 用户**：需要安装 [Bonjour Print Services](https://developer.apple.com/bonjour/)，否则 Bridge 无法被 Apple 设备发现。

---

## 配置

### 环境变量

在 `.env` 中添加：

```env
HOMEKIT_ENABLED=true
HOMEKIT_PORT=51826
HOMEKIT_PIN=123-45-678
```

| 变量 | 默认值 | 说明 |
|------|--------|------|
| `MIJIA_TOKEN` | 无（必填） | JWT Token，通过 `mijia-control login` 获取 |
| `MIJIA_API_URL` | `http://127.0.0.1:5000/api` | Flask API 地址 |
| `HOMEKIT_PORT` | `51826` | HAP 服务端口 |
| `HOMEKIT_PIN` | `123-45-678` | 配对 PIN 码 |

> `MIJIA_TOKEN` 的获取方式详见 [[AI Integration]] 中的「获取 JWT Token」章节。

---

## 启动

```bash
# 终端 1：启动 Web 服务
python run.py

# 终端 2：启动 HomeKit Bridge
python -m app.homekit
```

启动后终端会显示 QR 码和 PIN：

```
正在启动 HomeKit Bridge (端口=51826, PIN=123-45-678)...
发现 15 台设备
添加设备: 客厅灯 (model=yeelink.light.ceil26, aid=2)
添加设备: 卧室插座 (model=chuangmi.plug.m1, aid=3)
...
成功桥接 10 台设备到 HomeKit
HomeKit Bridge 已启动，在 iPhone 家庭 App 中搜索 '米家智能家居' 即可配对
```

---

## 配对

1. 确保 iPhone/Mac 和电脑在**同一局域网**
2. 打开 **家庭 App** → 点击「添加设备」→ 更多选项
3. 扫描终端显示的 QR 码，或手动输入 PIN `123-45-678`
4. 配对成功后，设备会以「米家智能家居」桥接器的形式出现

配对信息保存在 `homekit.state` 文件中，删除此文件需要重新配对。

---

## 支持的设备类型

| HomeKit 类型 | 米家设备 | 控制能力 |
|---|---|---|
| Lightbulb | 灯泡、灯带 | 开关、亮度、色温 |
| Outlet | 插座、智能开关 | 开关 |
| Switch | 扫地机、净化器等 | 开关 |
| TemperatureSensor | 温湿度传感器 | 温度、湿度读取 |
| Thermostat | 空调伴侣、除湿机 | 开关、目标温度 |
| HeaterCooler | 取暖器 | 开关、目标温度 |
| Camera | 摄像头 | *暂不支持（需要 RTP 流，后续配合 go2rtc 实现）* |

---

## 设备映射系统

Bridge 使用三级映射策略确定每个设备的 HomeKit 类型：

### 1. 用户自定义规则（最高优先级）

通过 `homekit_mapping.yaml` 文件定义：

```bash
cp homekit_mapping.yaml.example homekit_mapping.yaml
```

```yaml
# homekit_mapping.yaml
devices:
  zhimi.airp.mb4a: switch           # 精确 model 匹配
  lumi.sensor_magnet.aq2: ignored   # 忽略不需要的设备
```

### 2. 内置 Model 规则

基于设备 model 字符串匹配，内置 30+ 种常见型号：

| 关键词 | 类型 |
|--------|------|
| `yeelink.light`, `philips.light` | Light |
| `chuangmi.plug`, `lumi.switch` | Outlet |
| `zhimi.airpurifier`, `roborock.vacuum` | Switch |
| `acpartner`, `derh` | Thermostat |
| `heater` | Heater |
| `ht.sen`, `sensor_ht` | Temperature Sensor |
| `chuangmi.camera` | Camera |
| `router`, `cardvr`, `kettle` | Ignored（不桥接） |

### 3. Spec Data 智能推断

当 model 未匹配任何规则时，自动分析设备的 `spec_data` 属性列表推断类型：

| 属性组合 | 推断类型 |
|----------|----------|
| 有 `brightness` | Light |
| 有 `temperature` + `target-temperature` + `power` | Thermostat |
| 有 `temperature` + `target-temperature` | Heater |
| 有 `temperature`/`humidity`，无 `power` | Temperature Sensor |
| 有 `power`/`on`/`switch` | Switch |

### 兜底策略

在 `homekit_mapping.yaml` 中配置：

```yaml
fallback: auto    # auto=从 spec_data 推断（默认）
                  # switch=未知设备全部映射为开关
                  # ignore=忽略未知设备
```

可用类别：`light`、`outlet`、`switch`、`temperature_sensor`、`thermostat`、`heater`、`camera`、`ignored`

---

## 状态同步

| 方向 | 方式 | 延迟 |
|------|------|------|
| HomeKit → 米家 | 实时（setter_callback 直接调用 API） | <1 秒 |
| 米家 → HomeKit | 定时轮询（每 10 秒） | 3-10 秒 |

---

## 属性自动发现

Bridge 会自动从设备的 `spec_data` 中发现属性名，无需手动配置：

| HomeKit 属性 | 候选属性名（按优先级） |
|---|---|
| 开关 | `on`, `power`, `switch` |
| 亮度 | `brightness` |
| 色温 | `color_temperature`, `color-temp`, `color_temp` |
| 当前温度 | `temperature`, `environment-temperature`, `current-temperature` |
| 目标温度 | `target-temperature`, `target_temperature` |
| 湿度 | `relative-humidity`, `humidity` |

同时会根据属性类型自动处理值转换：
- `type: bool` → `true/false`
- `type: string` → `"on"/"off"`

---

## 故障排除

详见 [[FAQ]] 中的「HomeKit」章节。

---

返回 [[Home]]。
