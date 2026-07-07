# Screen Mirror 投屏库分析报告

## 1. 库结构概览

### 1.1 核心模块

```
lv_projector/src/
├── Common/              # 通用模块
│   ├── dblist/          # 数据库列表管理
│   ├── disk_manager/    # 磁盘管理
│   ├── font/            # 字体资源
│   ├── language/        # 多语言支持
│   ├── message/         # 消息系统
│   ├── page_manager/    # 页面管理器
│   ├── parser_ini/      # INI配置解析
│   ├── setting/         # 系统设置
│   ├── sys_param/       # 系统参数
│   └── user_common/     # 用户通用模块
├── System/              # 系统模块
│   ├── audio/           # 音频系统
│   ├── display/         # 显示驱动
│   ├── hdmi/            # HDMI管理
│   ├── key/             # 按键处理
│   ├── ksc/             # KSC模块
│   ├── motor/           # 电机控制
│   ├── ota/             # OTA升级
│   └── pq/              # 画质处理
├── Network/             # 网络模块
│   └── WiFi/Bluetooth   # WiFi和蓝牙
├── Media/               # 媒体模块
├── Source/              # 信号源
├── WiredSP/             # 有线投屏
├── WirelessSP/          # 无线投屏
├── AWCast/              # AllWinner投屏
├── USBCast/             # USB投屏
├── Layer/               # UI层
│   ├── focus/           # 焦点窗口
│   ├── volume/          # 音量控制
│   ├── wifi_bt/         # WiFi/蓝牙UI
│   └── usb/             # USB UI
├── widget/              # UI组件库
├── Bluetooth/           # 蓝牙
├── Factory_test/        # 工厂测试
└── include/             # 公共头文件
```

### 1.2 文件统计

- **总文件数**: ~200+ C/C++源文件
- **代码行数**: ~50,000+ 行
- **主要依赖**: LVGL, lv_drivers
- **配置文件**: lv_conf.h, lv_drv_conf.h

## 2. LVGL相关依赖分析

### 2.1 LVGL高度耦合的模块

#### 强耦合 (直接使用LVGL对象)
- **lv_pro_launcher.c** (~880行)
  - `lv_obj_t`, `lv_group_t`, `lv_timer_t` 等
  - 事件处理: `LV_EVENT_KEY`, `LV_EVENT_FOCUSED`
  - UI创建: grid layout, buttons, labels
  
- **Network/lv_pro_wifi_activity.c** (~2000行)
  - WiFi列表UI
  - 连接状态显示
  - 事件驱动

- **System/** 目录下UI模块
  - 音量显示 (volume.c)
  - WiFi/蓝牙状态 UI
  - 按键处理 UI

- **Widget/** 目录
  - 自定义UI组件
  - 样式定义
  - 资源管理

#### 中等耦合 (部分使用LVGL)
- **Common/** 通用模块
  - 页面管理器使用LVGL对象管理
  - 消息系统与UI交互
  - 参数管理（可独立）

- **Media/, Source/** 
  - UI绑定的业务逻辑
  - 数据模型相对独立

#### 弱耦合 (可完全独立)
- **System/audio/** - 纯音频处理
- **System/motor/** - 电机控制
- **System/hdmi/** - HDMI处理
- **System/ota/** - OTA升级逻辑
- **System/pq/** - 画质处理算法
- **Common/disk_manager/** - 磁盘管理
- **Common/dblist/** - 数据库操作
- **Common/parser_ini/** - 配置解析

### 2.2 LVGL依赖清单

```c
// 头文件
#include "lvgl/lvgl.h"
#include "lv_drivers/display/sunxifb.h"
#include "lv_drivers/indev/evdev.h"

// 关键对象类型
lv_obj_t          // 对象
lv_color_t        // 颜色
lv_event_t        // 事件
lv_group_t        // 焦点组
lv_timer_t        // 定时器
lv_indev_t        // 输入设备

// 关键API
lv_obj_create()           // 创建对象
lv_obj_set_size()         // 设置大小
lv_obj_set_style_*()      // 样式设置
lv_event_send()           // 发送事件
lv_scr_load_anim()        // 加载屏幕
lv_group_*()              // 焦点组管理
lv_timer_create()         // 创建定时器
```

## 3. 主程序入口分析

### main.c 流程

```c
main()
  ├── install_sig_handler()      // 信号处理（纯C）
  ├── lv_init()                  // LVGL初始化 ★ LVGL
  ├── sunxifb_init()             // 显示驱动初始化
  ├── keypad_int()               // 按键初始化
  ├── system_init_early()        // 系统早期初始化
  ├── lv_pro_res_init()          // 资源初始化 ★ LVGL
  ├── lv_projector_ui_init()     // UI初始化 ★ LVGL
  ├── system_init_late()         // 系统晚期初始化
  └── while(1) {
      ├── system_message_process()
      ├── lv_task_handler()       // ★ LVGL
      └── usleep()
    }
```

## 4. 重构目标

### 4.1 目标1: 完全剥离LVGL

**核心思想**: 将业务逻辑从UI层分离

```
现状:
UI层 ←→ 业务逻辑 ←→ 系统驱动
(LVGL)   (LVGL耦合)  (纯C)

目标:
UI层 ←→ API层 ←→ 业务逻辑 ←→ 系统驱动
(任何UI)  (纯C++)  (纯C)    (纯C)
```

### 4.2 目标2: 创建清晰的模块接口

#### 模块分类

1. **Core层** (纯C，无依赖)
   - 音频处理
   - HDMI控制
   - 电机控制
   - OTA升级
   - 画质处理
   - 磁盘管理
   - 数据库操作

2. **Service层** (纯C++，依赖Core)
   - 投屏服务
   - 网络服务
   - 媒体服务
   - 设置服务

3. **Interface层** (C++ API)
   - 统一接口
   - 事件系统
   - 配置管理

4. **UI层** (可选，依赖Interface)
   - LVGL实现
   - Qt实现
   - Web UI实现

## 5. 具体清理步骤

### 步骤1: 剥离LVGL头文件依赖

**文件**: `include/screen_mirror_api.h`

```cpp
#ifndef SCREEN_MIRROR_API_H
#define SCREEN_MIRROR_API_H

#include <stdint.h>
#include <stdbool.h>

// 事件回调类型
typedef void (*EventCallback)(uint32_t event_id, void *data);

// 核心API
int screen_mirror_init();
int screen_mirror_deinit();
int screen_mirror_set_event_callback(EventCallback cb);

// 投屏服务
int screen_mirror_start_wireless();
int screen_mirror_stop_wireless();
int screen_mirror_start_wired();
int screen_mirror_stop_wired();

// 媒体服务
int screen_mirror_play_media(const char *path);
int screen_mirror_stop_media();
int screen_mirror_set_volume(uint8_t vol);

// 网络服务
int screen_mirror_connect_wifi(const char *ssid, const char *password);
int screen_mirror_get_network_status(char *status, int len);

#endif
```

### 步骤2: 核心模块重构

**策略**: 
1. 提取业务逻辑到独立模块
2. 定义清晰的模块接口
3. 移除LVGL依赖

**涉及文件**:
- `System/` - 重构为纯C模块
- `Common/` - 提取数据模型
- `Network/` - 分离WiFi/蓝牙核心逻辑
- `Media/` - 分离播放控制逻辑

### 步骤3: UI解耦

**移除LVGL对象和事件处理**:

从:
```c
static void event_handler(lv_event_t *e) {
    lv_event_code_t code = lv_event_get_code(e);
    if (code == LV_EVENT_KEY) { ... }
}
```

改为:
```cpp
class ScreenMirrorUI {
    void on_key_event(uint32_t key_code);
    void on_state_changed(const StateChangedEvent &event);
};
```

### 步骤4: 事件系��重设计

**替代LVGL事件系统**:

```cpp
class EventManager {
public:
    void subscribe(EventType type, EventCallback cb);
    void publish(const Event &event);
private:
    std::map<EventType, std::vector<EventCallback>> listeners;
};
```

## 6. 新的架构设计

### 6.1 层级结构

```
┌─────────────────────────────┐
│     UI Layer (Optional)     │
│  LVGL / Qt / Web Frontend   │
└────────────┬────────────────┘
             │
┌────────────▼────────────────┐
│    Screen Mirror API        │  ← 统一接口
│  (C++ Header Only)          │
└────────────┬────────────────┘
             │
┌────────────▼────────────────┐
│  Service Layer (C++)        │
│  ┌────────────────────────┐ │
│  │ ScreencastService      │ │
│  │ MediaService           │ │
│  │ NetworkService         │ │
│  │ SettingService         │ │
│  └────────────────────────┘ │
└────────────┬────────────────┘
             │
┌────────────▼────────────────┐
│  Core Layer (Pure C)        │
│  ┌────────────────────────┐ │
│  │ Audio Engine           │ │
│  │ HDMI Control           │ │
│  │ Motor Control          │ │
│  │ OTA Manager            │ │
│  │ PQ Engine              │ │
│  │ Disk Manager           │ │
│  │ DB Manager             │ │
│  └────────────────────────┘ │
└────────────┬────────────────┘
             │
┌────────────▼────────────────┐
│   System Drivers (C)        │
│   (kernel interfaces)       │
└─────────────────────────────┘
```

### 6.2 模块依赖图

```
UI Layer
   ↓
API Layer
   ↓
Service Layer ←→ Event Manager
   ↓             ↓
Core Layer ──→ Logger
   ↓
System Drivers
```

## 7. API设计示例

### 7.1 主API头文件

```cpp
// screen_mirror.hpp
#pragma once

#include <cstdint>
#include <string>
#include <functional>
#include <memory>

namespace ScreenMirror {

// 事件定义
enum class EventType : uint32_t {
    // 系统事件
    SystemInitialized = 0x0001,
    SystemShutdown    = 0x0002,
    ErrorOccurred     = 0x0003,
    
    // 投屏事件
    WirelessStarted   = 0x0101,
    WirelessStopped   = 0x0102,
    WiredStarted      = 0x0103,
    WiredStopped      = 0x0104,
    
    // 媒体事件
    MediaStarted      = 0x0201,
    MediaStopped      = 0x0202,
    MediaPaused       = 0x0203,
    
    // 网络事件
    NetworkConnected  = 0x0301,
    NetworkDisconnected = 0x0302,
    
    // 用户界面事件
    VolumeChanged     = 0x0401,
    BrightnessChanged = 0x0402,
};

// 事件数据结构
struct Event {
    EventType type;
    void *data;     // 事件特定数据
    uint32_t size;  // 数据大小
};

// 事件回调
using EventCallback = std::function<void(const Event &)>;

// 主API类
class ScreenMirrorManager {
public:
    static ScreenMirrorManager &instance();
    
    // 生命周期
    int initialize();
    int shutdown();
    
    // 事件管理
    void subscribe(EventType type, EventCallback cb);
    void unsubscribe(EventType type, EventCallback cb);
    
    // 投屏控制
    int startWirelessProjection();
    int stopWirelessProjection();
    int startWiredProjection();
    int stopWiredProjection();
    
    // 媒体控制
    int playMedia(const std::string &path);
    int stopMedia();
    int pauseMedia();
    
    // 音量控制
    int setVolume(uint8_t volume);
    uint8_t getVolume() const;
    int setMute(bool mute);
    bool isMuted() const;
    
    // 网络管理
    int connectWifi(const std::string &ssid, const std::string &password);
    int disconnectWifi();
    
    // 获取状态
    std::string getStatus(const std::string &key) const;
    
private:
    ScreenMirrorManager();
    ~ScreenMirrorManager();
    
    // 禁止拷贝
    ScreenMirrorManager(const ScreenMirrorManager &) = delete;
    ScreenMirrorManager &operator=(const ScreenMirrorManager &) = delete;
};

} // namespace ScreenMirror
```

### 7.2 服务接口

```cpp
// screencaster_service.hpp
namespace ScreenMirror {

class IScreencasterService {
public:
    virtual ~IScreencasterService() = default;
    
    virtual int startWireless() = 0;
    virtual int stopWireless() = 0;
    virtual int getWirelessStatus(std::string &status) = 0;
    
    virtual int startWired() = 0;
    virtual int stopWired() = 0;
    virtual int getWiredStatus(std::string &status) = 0;
};

class ScreencasterService : public IScreencasterService {
    // 实现
};

} // namespace ScreenMirror
```

## 8. 迁移路径

### Phase 1: 分析与设计 (当前)
- [x] 代码结构分析
- [x] 依赖关系识别
- [x] API设计
- [ ] 测试框架建立

### Phase 2: 核心模块重构
- [ ] System/ 模块独立
- [ ] Common/ 数据模型提取
- [ ] 纯C核心库构建

### Phase 3: Service层创建
- [ ] 创建Service基类
- [ ] 实现各Service
- [ ] 事件系统集成

### Phase 4: UI解耦
- [ ] 创建LVGL Adapter
- [ ] 逐步移除直接依赖
- [ ] 创建示例UI适配器

### Phase 5: 验证与优化
- [ ] 单元测试
- [ ] 集成测试
- [ ] 性能优化

## 9. 关键文件修改清单

| 文件 | 修改 | 优先级 |
|------|------|--------|
| `lv_pro_launcher.c` | 完全重构，分离UI和逻辑 | P0 |
| `main.c` | 更新初始化流程 | P0 |
| `System/system_init.c` | 独立化，移除LVGL依赖 | P0 |
| `Network/lv_pro_wifi*.c` | 分离UI和网络逻辑 | P1 |
| `Common/*` | 提取数据模型 | P1 |
| `Media/*` | 分离播放逻辑 | P2 |
| `widget/*` | 创建适配器层 | P2 |

## 10. 预期收益

### 可复用性
- ✅ 可用于任何UI框架 (Qt, Web, CLI)
- ✅ 可用于不同平台
- ✅ 可作为库被其他项目集成

### 可维护性
- ✅ 清晰的模块边界
- ✅ 易于单元测试
- ✅ 更新UI不影响业务逻辑

### 性能
- ✅ 减少不必要的UI更新
- ✅ 可以实现后台服务
- ✅ 更容易优化关键路径

## 11. 参考实施

本仓库的 `refactor/pure-cpp-core` 分支包含实施示例：

- `include/screen_mirror_api.h` - 公共API
- `src/core/` - 纯C核心库
- `src/service/` - 服务层实现
- `src/adapters/` - UI适配器示例
- `examples/` - 使用示例
