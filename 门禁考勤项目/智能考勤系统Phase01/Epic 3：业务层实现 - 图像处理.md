目标拆解
1.灰度转换：实现 `convertToGrayscale`，将彩色 RGB/BGR 图像转换为单通道灰度图（人脸识别通常只需要灰度信息，能减小存储体积）。
2.业务串联：实现 `business_processAndSaveImage`，作为 UI 层调用的“一键保存”接口，内部串联“处理”和“存储”两个动作。

# 第一步：修改业务层头文件
我们需要在 `src/business/face_demo.h` 中声明新的公共接口。

请修改 `src/business/face_demo.h`，添加 `business_processAndSaveImage` 的声明（记得使用 Doxygen 注释）。
```
// src/business/face_demo.h
#ifndef FACE_DEMO_H
#define FACE_DEMO_H

#ifdef __cplusplus
extern "C" {
#endif

#include <opencv2/core.hpp> // 需要识别 cv::Mat

// 初始化函数
bool business_init();

// 单次运行函数 (用于主循环中的实时检测)
void business_run_once();

// ==========================================
// Epic 3 新增接口
// ==========================================

/**
 * @brief 处理并保存图像 (核心业务接口)
 * * 1. 将输入的原始图像转换为灰度图 (convertToGrayscale)。
 * * 2. 调用数据层接口将灰度图保存到数据库。
 * * @param[in] inputImage 从摄像头或 UI 获取的原始彩色图像
 * @return true  处理并保存成功
 * @return false 失败 (图像为空或数据库保存失败)
 */
bool business_processAndSaveImage(const cv::Mat& inputImage);

#ifdef __cplusplus
}
#endif

#endif // FACE_DEMO_H
```

# 第二步：修改业务层实现文件
接下来在 `src/business/face_demo.cpp` 中实现具体的逻辑。
我们需要：

1. 引入数据层头文件 `data/db_storage.h`（为了调用 `data_saveImage`）。
    
2. 实现 `convertToGrayscale`（作为内部辅助函数）。
    
3. 实现 `business_processAndSaveImage`。
请修改 `src/business/face_demo.cpp`：

```
// src/business/face_demo.cpp
// ... (保留原有的 include)
#include "face_demo.h"
#include "lvgl.h"

// [新增] 引入数据层，以便调用保存接口
#include "data/db_storage.h" 

// ... (保留全局静态变量定义: cap, face_cas 等) ...

// ... (保留 find_cascade, detect_face, preprocess_face 等辅助函数) ...

// ==========================================
// Epic 3 实现: 图像处理与保存
// ==========================================

/**
 * @brief 内部辅助函数：灰度转换
 * 根据任务书验收标准 1: 实现 cv::Mat convertToGrayscale(...)
 */
static cv::Mat convertToGrayscale(const cv::Mat& inputImage) {
    cv::Mat gray;
    // 如果是 3 通道 (彩色)，则转换；否则直接拷贝
    if (inputImage.channels() == 3) {
        cv::cvtColor(inputImage, gray, cv::COLOR_BGR2GRAY);
    } else {
        gray = inputImage.clone();
    }
    return gray;
}

/**
 * @brief 核心业务接口：处理并保存
 * 根据任务书验收标准 2: 内部调用灰度转换和数据层保存接口
 */
bool business_processAndSaveImage(const cv::Mat& inputImage) {
    if (inputImage.empty()) {
        std::cerr << "[Business] Error: Input image is empty!" << std::endl;
        return false;
    }

    // 1. 图像处理：转为灰度图
    cv::Mat grayImage = convertToGrayscale(inputImage);

    // 2. 数据持久化：调用数据层保存
    // 这里体现了分层架构：业务层只管逻辑，存取数据交给 Data 层
    bool success = data_saveImage(grayImage);

    if (success) {
        std::cout << "[Business] Process & Save Sequence Complete." << std::endl;
    } else {
        std::cerr << "[Business] Save failed in Data Layer." << std::endl;
    }

    return success;
}

// ... (保留 business_init, open_sdp_stream 等函数) ...
// ... (保留 business_run_once 函数) ...
```
**⚠️ 注意：** 请将上述新增代码插入到合适的位置（例如 `business_run_once` 之前），不要覆盖掉原有的初始化和检测逻辑

# 第三步：更新主程序进行验证测试
为了满足验收标准 “能通过独立测试”，我们需要在 `src/main.cpp` 中添加针对 Epic 3 的测试代码。

请修改 `src/main.cpp`，在之前的 Epic 2 测试代码下方，添加 Epic 3 的测试逻辑：
```
// src/main.cpp
// ... (保留头文件引入) ...

int main() {
    // ... (保留之前的版本检查和 Epic 2 数据层测试) ...

    // ---------------------------------------------------------
    // [新增] Epic 3 业务层独立测试 (验收标准：业务逻辑打通)
    // ---------------------------------------------------------
    std::cout << ">>> [Test] Epic 3: 业务层图像处理测试..." << std::endl;
    
    // 1. 创建一个模拟的彩色图片 (蓝色背景)
    cv::Mat color_img(100, 100, CV_8UC3, cv::Scalar(255, 0, 0));
    
    std::cout << ">>> [Test] 调用 business_processAndSaveImage..." << std::endl;
    // 2. 调用业务接口
    if (business_processAndSaveImage(color_img)) {
        std::cout << "[OK] Epic 3 业务流程测试通过！(彩色 -> 灰度 -> 数据库)" << std::endl;
    } else {
        std::cerr << "[Failed] Epic 3 业务流程测试失败！" << std::endl;
    }
    std::cout << "------------------------------------------" << std::endl;

    // ... (保留后续的 UI/业务初始化 和 主循环) ...
}
```

# 第四步：编译与运行
预期结果
如果一切顺利，你应该能看到 Epic 2 和 Epic 3 的测试依次通过：
```
...
[OK] data_saveImage 测试通过！
------------------------------------------
>>> [Test] Epic 3: 业务层图像处理测试...
>>> [Test] 调用 business_processAndSaveImage...
[Data] Image saved successfully! ID: 2, Size: ... bytes  <-- 这里证明调用到了数据层
[Business] Process & Save Sequence Complete.
[OK] Epic 3 业务流程测试通过！(彩色 -> 灰度 -> 数据库)
------------------------------------------
...
```

