# 投屏库重构指南

## 概述

本指南详细说明如何将LVGL耦合的投屏代码库重构为纯C/C++核心库 + 可插拔UI层的架构。

## 前置条件

- 理解C/C++编程
- 熟悉LVGL框架
- 了解项目的投屏、媒体等业务逻辑
- 能够修改Makefile和构建系统

## 第1步: 建立新的项目结构

### 创建目录

```bash
mkdir -p libscreen_mirror/{include,src}
mkdir -p libscreen_mirror/src/{core,service,event,util}
mkdir -p examples/lvgl_ui
mkdir -p tests/{unit,integration}
```

### 目录说明

```
libscreen_mirror/
├── include/
│   ├── screen_mirror.h          # 主头文件
│   ├── sm_events.h              # 事件定义
│   ├── sm_config.h              # 配置定义
│   └── services/
│       ├── screencaster.h
│       ├── media.h
│       ├── network.h
│       └── system.h
├── src/
│   ├── core/                    # 纯C核心模块
│   │   ├── audio_engine.c
│   │   ├── hdmi_control.c
│   │   ├── motor_control.c
│   │   ├── ota_manager.c
│   │   ├── pq_engine.c
│   │   ├── disk_manager.c
│   │   └── db_manager.c
│   ├── service/                 # Service层实现
│   │   ├── screencaster.cpp
│   │   ├── media.cpp
│   │   ├── network.cpp
│   │   ├── system.cpp
│   │   └── settings.cpp
│   ├── event/                   # 事件系统
│   │   ├── event_manager.cpp
│   │   └── event_manager.h
│   └── util/                    # 工具函数
│       ├── logger.h
│       └── config_parser.c
├── CMakeLists.txt
└── README.md

examples/
├── lvgl_ui/
│   ├── CMakeLists.txt
│   └── main.cpp
└── minimal_example.cpp

tests/
├── unit/
│   ├── test_core.cpp
│   └── test_service.cpp
└── integration/
    └── test_full_flow.cpp
```

## 第2步: 设计公共API

### 创建主头文件 `include/screen_mirror.h`

```cpp
#ifndef SCREEN_MIRROR_H
#define SCREEN_MIRROR_H

#include <stdint.h>
#include <stdbool.h>
#include <stdlib.h>

#ifdef __cplusplus
extern "C" {
#endif

// ==================== 事件定义 ====================

typedef enum {
    SM_EVENT_SYSTEM_INIT = 0x0001,
    SM_EVENT_SYSTEM_SHUTDOWN = 0x0002,
    SM_EVENT_ERROR = 0x0003,
    
    SM_EVENT_WIRELESS_STARTED = 0x0101,
    SM_EVENT_WIRELESS_STOPPED = 0x0102,
    SM_EVENT_WIRED_STARTED = 0x0103,
    SM_EVENT_WIRED_STOPPED = 0x0104,
    
    SM_EVENT_MEDIA_STARTED = 0x0201,
    SM_EVENT_MEDIA_STOPPED = 0x0202,
    SM_EVENT_VOLUME_CHANGED = 0x0203,
    
    SM_EVENT_NETWORK_CONNECTED = 0x0301,
    SM_EVENT_NETWORK_DISCONNECTED = 0x0302,
} sm_event_type_t;

typedef struct {
    sm_event_type_t type;
    void *data;
    uint32_t data_len;
} sm_event_t;

typedef void (*sm_event_callback_t)(const sm_event_t *event, void *user_data);

// ==================== 初始化和清理 ====================

int sm_initialize(void);
int sm_shutdown(void);

// ==================== 事件管理 ====================

int sm_register_event_callback(sm_event_type_t type, 
                               sm_event_callback_t callback, 
                               void *user_data);
int sm_unregister_event_callback(sm_event_type_t type, 
                                 sm_event_callback_t callback);

// ==================== 投屏服务 ====================

int sm_screencaster_start_wireless(void);
int sm_screencaster_stop_wireless(void);
int sm_screencaster_start_wired(void);
int sm_screencaster_stop_wired(void);
int sm_screencaster_get_status(char *status, int max_len);

// ==================== 媒体服务 ====================

int sm_media_play(const char *path);
int sm_media_stop(void);
int sm_media_pause(void);
int sm_media_set_volume(uint8_t volume);
uint8_t sm_media_get_volume(void);
int sm_media_set_mute(bool mute);
bool sm_media_is_muted(void);

// ==================== 网络服务 ====================

int sm_network_connect_wifi(const char *ssid, const char *password);
int sm_network_disconnect_wifi(void);
int sm_network_get_status(char *status, int max_len);

// ==================== 系统服务 ====================

int sm_system_get_config(const char *key, char *value, int max_len);
int sm_system_set_config(const char *key, const char *value);
int sm_system_power_off(void);
int sm_system_reboot(void);

#ifdef __cplusplus
}

// C++ 便利包装
namespace ScreenMirror {

class Manager {
public:
    static Manager &instance();
    
    // 投屏
    int startWirelessProjection();
    int stopWirelessProjection();
    
    // 媒体
    int playMedia(const std::string &path);
    int setVolume(uint8_t vol);
    
    // 事件
    void onEvent(const sm_event_t &event);
    
private:
    Manager();
};

} // namespace ScreenMirror

#endif // __cplusplus

#endif // SCREEN_MIRROR_H
```

## 第3步: 抽取核心模块

### 示例: 音频引擎 (`src/core/audio_engine.c`)

现在的代码可能散布在各处，需要统一提取到核心模块。

```c
// src/core/audio_engine.c

#include "audio_engine.h"
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <alsa/asoundlib.h>

// 内部状态
static struct {
    snd_pcm_t *handle;
    uint32_t current_volume;
    bool is_muted;
    bool initialized;
} audio_state = {
    .handle = NULL,
    .current_volume = 50,
    .is_muted = false,
    .initialized = false
};

// 初始化音频引擎
int audio_engine_init(void)
{
    if (audio_state.initialized)
        return 0;
    
    // 初始化ALSA
    int err = snd_pcm_open(&audio_state.handle, "default", 
                           SND_PCM_STREAM_PLAYBACK, 0);
    if (err < 0) {
        fprintf(stderr, "Failed to open audio device: %s\n", 
                snd_strerror(err));
        return -1;
    }
    
    audio_state.initialized = true;
    return 0;
}

// 清理音频引擎
int audio_engine_cleanup(void)
{
    if (!audio_state.initialized)
        return 0;
    
    if (audio_state.handle) {
        snd_pcm_close(audio_state.handle);
        audio_state.handle = NULL;
    }
    
    audio_state.initialized = false;
    return 0;
}

// 设置音量 (0-100)
int audio_engine_set_volume(uint32_t volume)
{
    if (volume > 100)
        return -1;
    
    audio_state.current_volume = volume;
    // 实际设置音量
    return 0;
}

// 获取当前音量
uint32_t audio_engine_get_volume(void)
{
    return audio_state.current_volume;
}

// 设置静音
int audio_engine_set_mute(bool mute)
{
    audio_state.is_muted = mute;
    return 0;
}

// 是否静音
bool audio_engine_is_muted(void)
{
    return audio_state.is_muted;
}
```

对应的头文件 `include/core/audio_engine.h`:

```c
#ifndef AUDIO_ENGINE_H
#define AUDIO_ENGINE_H

#include <stdint.h>
#include <stdbool.h>

int audio_engine_init(void);
int audio_engine_cleanup(void);

int audio_engine_set_volume(uint32_t volume);  // 0-100
uint32_t audio_engine_get_volume(void);

int audio_engine_set_mute(bool mute);
bool audio_engine_is_muted(void);

#endif
```

## 第4步: 创建Service层

### 示例: 媒体服务 (`src/service/media.cpp`)

```cpp
// src/service/media.cpp

#include "screen_mirror/services/media.h"
#include "core/audio_engine.h"
#include "event/event_manager.h"
#include <iostream>

namespace ScreenMirror {

class MediaService::Impl {
public:
    Impl() : is_playing(false), volume(50) {}
    
    bool is_playing;
    std::string current_media;
    uint8_t volume;
};

MediaService::MediaService() 
    : impl_(std::make_unique<Impl>()) {}

MediaService::~MediaService() {}

int MediaService::play(const std::string &path) {
    if (impl_->is_playing) {
        stop();
    }
    
    impl_->current_media = path;
    impl_->is_playing = true;
    
    // 发送事件
    sm_event_t event = {
        .type = SM_EVENT_MEDIA_STARTED,
        .data = nullptr,
        .data_len = 0
    };
    EventManager::instance().publish(event);
    
    return 0;
}

int MediaService::stop() {
    if (!impl_->is_playing)
        return 0;
    
    impl_->is_playing = false;
    impl_->current_media.clear();
    
    // 发送事件
    sm_event_t event = {
        .type = SM_EVENT_MEDIA_STOPPED,
        .data = nullptr,
        .data_len = 0
    };
    EventManager::instance().publish(event);
    
    return 0;
}

int MediaService::setVolume(uint8_t volume) {
    if (volume > 100)
        return -1;
    
    impl_->volume = volume;
    audio_engine_set_volume(volume);
    
    // 发送事件
    sm_event_t event = {
        .type = SM_EVENT_VOLUME_CHANGED,
        .data = &impl_->volume,
        .data_len = sizeof(impl_->volume)
    };
    EventManager::instance().publish(event);
    
    return 0;
}

uint8_t MediaService::getVolume() const {
    return impl_->volume;
}

} // namespace ScreenMirror
```

## 第5步: 创建LVGL适配器

### LVGL适配器 (`examples/lvgl_ui/lvgl_adapter.hpp`)

```hpp
#ifndef LVGL_ADAPTER_HPP
#define LVGL_ADAPTER_HPP

#include "lvgl/lvgl.h"
#include "screen_mirror.h"
#include <functional>
#include <map>

namespace ScreenMirror {

class LVGLAdapter {
public:
    static LVGLAdapter &instance();
    
    // 初始化
    int initialize();
    
    // 关键事件回调 (从C回调转为C++)
    void onScreenMirrorEvent(const sm_event_t *event);
    
    // UI更新
    void updateVolumeDisplay(uint8_t volume);
    void updateStatusDisplay(const std::string &status);
    void showNotification(const std::string &message);
    
private:
    LVGLAdapter();
    ~LVGLAdapter();
    
    // UI对象
    lv_obj_t *volume_label = nullptr;
    lv_obj_t *status_label = nullptr;
    
    // 禁止拷贝
    LVGLAdapter(const LVGLAdapter &) = delete;
    LVGLAdapter &operator=(const LVGLAdapter &) = delete;
};

} // namespace ScreenMirror

#endif
```

实现:

```cpp
// examples/lvgl_ui/lvgl_adapter.cpp

#include "lvgl_adapter.hpp"
#include <stdio.h>

namespace ScreenMirror {

LVGLAdapter &LVGLAdapter::instance() {
    static LVGLAdapter instance;
    return instance;
}

LVGLAdapter::LVGLAdapter() {}

LVGLAdapter::~LVGLAdapter() {}

int LVGLAdapter::initialize() {
    // 注册事件回调
    // sm_register_event_callback(SM_EVENT_VOLUME_CHANGED, 
    //     [](const sm_event_t *evt, void *ud) {
    //         LVGLAdapter::instance().onScreenMirrorEvent(evt);
    //     }, nullptr);
    
    return 0;
}

void LVGLAdapter::onScreenMirrorEvent(const sm_event_t *event) {
    if (!event) return;
    
    switch (event->type) {
        case SM_EVENT_VOLUME_CHANGED: {
            if (event->data && event->data_len == sizeof(uint8_t)) {
                uint8_t volume = *(uint8_t *)event->data;
                updateVolumeDisplay(volume);
            }
            break;
        }
        case SM_EVENT_MEDIA_STARTED:
            showNotification("Media Started");
            break;
        case SM_EVENT_MEDIA_STOPPED:
            showNotification("Media Stopped");
            break;
        default:
            break;
    }
}

void LVGLAdapter::updateVolumeDisplay(uint8_t volume) {
    if (!volume_label) {
        volume_label = lv_label_create(lv_scr_act());
        lv_obj_align(volume_label, LV_ALIGN_TOP_RIGHT, -10, 10);
    }
    
    char buf[32];
    snprintf(buf, sizeof(buf), "Volume: %d%%", volume);
    lv_label_set_text(volume_label, buf);
}

void LVGLAdapter::updateStatusDisplay(const std::string &status) {
    if (!status_label) {
        status_label = lv_label_create(lv_scr_act());
        lv_obj_align(status_label, LV_ALIGN_TOP_LEFT, 10, 10);
    }
    
    lv_label_set_text(status_label, status.c_str());
}

void LVGLAdapter::showNotification(const std::string &message) {
    // 创建临时通知
    lv_obj_t *msgbox = lv_msgbox_create(NULL);
    lv_msgbox_add_title(msgbox, "Notification");
    lv_msgbox_add_text(msgbox, message.c_str());
    lv_msgbox_add_footer_button(msgbox, "OK");
}

} // namespace ScreenMirror
```

## 第6步: 更新主程序

### 新的 main.cpp

```cpp
#include "lvgl/lvgl.h"
#include "screen_mirror.h"
#include "lvgl_adapter.hpp"
#include <signal.h>
#include <stdio.h>
#include <unistd.h>

using namespace ScreenMirror;

static void signal_handler(int sig) {
    printf("Received signal %d, shutting down...\n", sig);
    sm_shutdown();
    exit(0);
}

int main(int argc, char *argv[]) {
    // 安装信号处理
    signal(SIGINT, signal_handler);
    signal(SIGTERM, signal_handler);
    
    // 初始化LVGL
    lv_init();
    
    // 初始化显示驱动
    // ... (existing display init code)
    
    // 初始化屏幕镜像库
    if (sm_initialize() != 0) {
        fprintf(stderr, "Failed to initialize screen mirror\n");
        return 1;
    }
    
    // 初始化LVGL适配器
    LVGLAdapter::instance().initialize();
    
    // 创建UI
    // ... (existing UI code)
    
    // 主循环
    while (1) {
        lv_task_handler();
        usleep(10000);
    }
    
    return 0;
}
```

## 第7步: 编译和测试

### CMakeLists.txt 示例

```cmake
cmake_minimum_required(VERSION 3.10)
project(screen_mirror)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_C_STANDARD 99)

# 核心库
add_library(screen_mirror_core STATIC
    src/core/audio_engine.c
    src/core/hdmi_control.c
    # ... 其他核心模块
)

# Service层
add_library(screen_mirror_service STATIC
    src/service/media.cpp
    src/service/screencaster.cpp
    src/service/network.cpp
    # ... 其他服务
)

target_link_libraries(screen_mirror_service 
    screen_mirror_core
)

# 主库
add_library(screen_mirror STATIC
    src/screen_mirror.cpp
    src/event/event_manager.cpp
)

target_link_libraries(screen_mirror
    screen_mirror_service
    screen_mirror_core
)

# LVGL应用
add_executable(projector_app
    examples/lvgl_ui/main.cpp
    examples/lvgl_ui/lvgl_adapter.cpp
)

target_link_libraries(projector_app
    screen_mirror
    lvgl
    lv_drivers
    # ... 其他依赖
)
```

## 检查清单

- [ ] 公共API定义完成
- [ ] 核心模块抽取并编译通过
- [ ] Service层实现
- [ ] 事件系统集成
- [ ] LVGL适配器创建
- [ ] 主程序更新
- [ ] 编译通过
- [ ] 单元测试编写
- [ ] 集成测试
- [ ] 文档更新

## 常见问题

### Q: 如何处理循环依赖?
A: 使用依赖注入或接口抽象。

### Q: 如何测试?
A: 编写单元测试，不依赖LVGL。

### Q: 是否需要保持向后兼容?
A: 可以在新分支上进行，保持原有分支不变。

## 下一步

1. 克隆到 `refactor/pure-cpp-core` 分支
2. 按步骤逐个实施
3. 为每个步骤编写测试
4. 验证功能完整性
5. 性能优化
6. 文档完善
