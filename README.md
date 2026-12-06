# Modbus RTU 多路继电器 —— Home Assistant 集成

把中盛科技 16 路（支持 1~72 路）RS485 继电器模块接入 Home Assistant。
模块经 **RS485 转 TCP 透传设备** 联网（TCP Server 模式），集成直接建立长连接发送
**Modbus RTU 原始帧**（无 MBAP 头），不依赖 pymodbus，零第三方依赖。

## 安装

**方式一：HACS（推荐）**
HACS → 右上角三个点 → 自定义存储库 → 填 `https://github.com/fengxs2018/ha-modbus-relay`，
类别选「集成」→ 添加后搜索「多路继电器」安装 → 重启 Home Assistant。

**方式二：手动**
把 `custom_components/modbus_relay/` 整个目录复制到 HA 配置目录的
`custom_components/` 下，然后重启 Home Assistant。

```bash
# 例：HA OS 上就是 /config/custom_components/modbus_relay/
cp -r custom_components/modbus_relay /config/custom_components/
```

重启后到「设置 → 设备与服务 → 添加集成」里搜索 **Modbus RTU 多路继电器**。

## 本次实测环境

| 项目 | 值 |
| --- | --- |
| 集成 domain | `modbus_relay` |
| 安装路径 | `/config/custom_components/modbus_relay/` |
| HA 中的设备名 | 灯光继电器 |
| 透传设备 | `192.168.100.254:23` |
| 模块站号 | 1（模块出厂默认） |
| 回路数量 | 16 |
| 状态轮询 | 10 秒 |

已生成的实体（`回路 1` ~ `回路 16`）：

```
switch.deng_guang_ji_dian_qi_ch1   ...   switch.deng_guang_ji_dian_qi_ch16
```

## 协议映射

来自《多路继电器输出系列使用手册》V2.1：

- 线圈 `0000H` ~ `0047H` → 通道 1 ~ 72（写 1 吸合，写 0 断开）
- 功能码 `0x01` 读线圈状态 → 轮询回读
- 功能码 `0x05` 写单个线圈 → 开关控制
- 默认参数：站号 1、波特率 38400、8N1、无校验（铁壳系列默认 9600）

示例帧（与手册逐字节核对一致）：

```
打开第 1 路： 01 05 00 00 FF 00 8C 3A
关闭第 1 路： 01 05 00 00 00 00 CD CA
读 16 路  ： 01 01 00 00 00 10 FD C6
```

## 添加/修改配置

**设置 → 设备与服务 → 添加集成 → 搜索「Modbus RTU 多路继电器」**

| 字段 | 说明 |
| --- | --- |
| IP 地址 / 主机名 | 透传设备的地址，如 `192.168.100.254` |
| TCP 端口 | 透传设备监听端口，如 `23` |
| 设备站号 | 模块地址 1~255，出厂默认 1 |
| 继电器回路数量 | 1~72，填 16 就生成 16 个实体 |
| 设备名称 | 决定实体 ID，如填「灯光继电器」→ `switch.deng_guang_ji_dian_qi_*` |
| 状态轮询间隔 | 秒；填 0 表示不轮询，只发指令不回读 |
| 回读继电器状态 | 开启后每轮用 `0x01` 读真实状态并校正 UI |

添加后可在集成的「配置」里改回路数量、轮询间隔和回读开关（会自动重载）。

## 变成真正的「灯光」实体

继电器在 HA 里是 `switch`，要走「打开客厅灯」这种语义，推荐用内置的
**Switch as Light** 辅助功能，不用写 YAML：

> 设置 → 设备与服务 → 辅助元素 → 创建辅助元素 → **Switch as Light**
> → 选择 `switch.deng_guang_ji_dian_qi_ch1`

之后就得到 `light.*` 实体，可加进房间、支持语音控制「打开灯」。

## 全开 / 全关

集成注册了一个服务 `modbus_relay.turn_all`，会逐路下发指令：

```yaml
service: modbus_relay.turn_all
data:
  state: false   # true = 全开，false = 全关
```

## 一些实测到的注意点

1. **透传设备通常只允许一个 TCP 连接。** 集成保持长连接，因此 HA 连着的时候，
   电脑上的 Modbus 调试工具会连不上（现象是连上立刻被断开）。调试时先停用集成。
2. **点按后 UI 立即变化，10 秒内由轮询校正为硬件真实状态。** 所以手动在模块上
   按按钮改变的输出，最多 10 秒后会在 HA 里同步过来。
3. **通信失败会自动重试一次**（断开重连后再发一次），适合透传设备踢掉空闲连接的情况。
   连续读失败会在日志里每 10 次报一次警告，不会刷屏。
4. 模块掉电后输出会复位，但**线圈寄存器掉电不保存**，所以重启 HA 后状态以轮询结果为准。
5. 如果模块实际波特率不是 38400（铁壳系列是 9600），透传设备侧波特率必须和模块一致，
   否则读不到任何响应。

## 文件结构

```
custom_components/modbus_relay/
├── __init__.py        集成装载、服务注册、卸载
├── config_flow.py     配置流程（IP/端口/站号/回路数）+ 选项流程
├── const.py           常量
├── coordinator.py     轮询与开关逻辑
├── modbus_rtu.py      Modbus RTU 帧构造、CRC16、TCP 长连接与重试
├── switch.py          每路一个 switch 实体
├── manifest.json
├── strings.json / translations/
└── services.yaml
```

## 新 HA 主机部署记录（2026-12-06）

当前部署环境：

- HA 2026.12.0，Debian + Docker，config 目录 `/srv/homeassistant`。
- 集成路径：`/srv/homeassistant/custom_components/modbus_relay/`。
- 已建条目：host `192.168.110.254`、port `23`、站号 `1`、16 路、名称「灯光继电器」，
  当前 `read_state=False`（模块未接电，无法回读），实体
  `switch.deng_guang_ji_dian_qi_ch1` ~ `ch16`。

**透传设备（有人物联网 USR-TCP232-304，192.168.110.254）**：

- Web 管理地址 `http://192.168.110.254/`，账号 `admin` / `admin`。
- 已把它从 TCP Client（原去连旧 HA 的 `192.168.0.201:8234`）改为
  **TCP Server + 本地端口 23**，这样 HA 才能连上。
- 串口参数目前是 `115200, 8N1, None`。

**接电后请确认（重要）**：

1. 继电器模块的波特率必须与透传设备串口参数一致。手册默认模块为 `38400`
   （铁壳系列 `9600`）。如果接电后开关无响应，先进透传设备 Web 页
   「Serial Port Setting」把波特率改成模块的值，保存后设备会重启。
2. 确认无误后，到集成的「配置」里把「回读状态」打开（read_state=True），
   点按后 UI 会在 10 秒内由轮询校正为硬件真实状态。
3. 透传设备同样只允许一个 TCP 连接，调试时先停用集成。
