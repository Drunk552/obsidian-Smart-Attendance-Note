2025.12.6

# 第一步：修改业务层头文件

我们需要在 `src/business/face_demo.h` 中声明新的接口。

请修改 `src/business/face_demo.h`，添加 bool business_get_display_frame()和bool business_capture_snapshot()bool business_capture_snapshot()的声明
```face_demo.h
// src/business/face_detect.h

#ifndef FACE_DEMO_H

#define FACE_DEMO_H

  

// 只有 C++ 编译器能看到的区域

#ifdef __cplusplus

#include "db_storage.h"//数据层头文件

#include <opencv2/core.hpp> // 包含 cv::Mat 定义,只有 C++ 编译器才引入 OpenCV

#endif

  

//C 语言兼容接口声明

#ifdef __cplusplus

extern "C" {

#endif

  

bool business_init();// 初始化函数

  
  

// ==========================================

// Epic 4 新增接口

// ==========================================

  

/**

 * @brief 获取当前视频帧用于 UI 显示

 * * 将当前最新的摄像头帧转换为 LVGL 支持的颜色格式 (RGB24/32) 并填充到 buffer 中。

 * * @param[out] buffer 接收图像数据的内存指针 (由 UI 层分配)

 * @param[in]  w      期望的宽度 (如 240)

 * @param[in]  h      期望的高度 (如 180，留点空间给按钮)

 * @return true 获取成功, false 失败

 */

bool business_get_display_frame(void* buffer, int w, int h);

  

/**

 * @brief 触发拍照动作

 * * 捕获当前帧，进行灰度处理，并保存到数据库。

 * * @return true 成功, false 失败

 */

bool business_capture_snapshot();

  

// ==========================================

// C++ 专用接口 (C 文件不可见)

// ==========================================

  

#ifdef __cplusplus

}

#endif

  

//只有 C++ 内部使用的函数声明 (放在 extern "C" 外面)

#ifdef __cplusplus

bool business_processAndSaveImage(const cv::Mat& inputImage);//请求业务层处理并保存函数声明

cv::Mat convertToGrayscale(const cv::Mat& inputImage);

#endif

  

#endif // FACE_DEMO_H
```

![](assets/Epic%204：UI层实现%20-%20图像捕获与交互/file-20251206110008891.png)
![](assets/Epic%204：UI层实现%20-%20图像捕获与交互/file-20251206110143245.png)


# 第二步：在 Epic 4 中，业务层（Business Layer）不再负责直接弹出窗口 （） 或监听键盘 （），而是只负责返回处理后的图像给主程序（UI层），并提供接口供 UI 调用按钮。`imshow` `waitKey`


修改步骤详解
第一步：添加控制接口（替代键盘操作）
在原本的 中，你使用键盘 、、、 来控制逻辑。现在我们需要将这些逻辑提取为独立的函数，以便将来 LVGL 的按钮可以调用它们。`business_run_once` `1-5` `c` `t` `r`
我们需要添加以下函数：

1. `business_set_current_id(int id)`: 替代键盘 。`1-5`
    
2. `business_capture_sample()`: 替代键盘 。`c`
    
3. `business_start_training()`: 替代键盘 。`t`
    
4. `business_toggle_recognition()`: 替代键盘 。`r`

 第二步：改造`business_run_once`

1. 修改返回值：从 改为 。因为 UI 层需要拿到图片去显示。`void` `cv::Mat`
    
2. 删除 GUI 代码：删除 和 。`imshow(...)` `waitKey(...)`
    
3. 删除键盘逻辑：删除原本处理 的所有 代码块（因为已经移到了第一步的独立函数中）。`key` `if/else`
    
4. 返回图像：在函数末尾 。`return frame;`

 修改后的完整代码 (`face_demo.cpp`)
 
```face_demo.cpp
#include <opencv2/core.hpp>

#include <opencv2/imgproc.hpp>

#include <opencv2/highgui.hpp>

#include <opencv2/videoio.hpp>

#include <opencv2/objdetect.hpp>

#include <opencv2/face.hpp>

#include <iostream>

#include <vector>

#include <string>

#include <filesystem>

#include <algorithm>

#include "face_demo.h" // 人脸识别演示模块的头文件

#include "lvgl.h" // 嵌入式图形库头文件（预留接口，当前未使用）

#include "db_storage.h"//数据层头文件

  

using namespace cv;

using namespace cv::face;

using std::cout; using std::endl;

  

// ==========================================

//全局静态变量 原本在 main 中的局部变量)

// ==========================================

  

static VideoCapture cap;// 视频捕获对象，用于读取摄像头或视频流

static CascadeClassifier face_cas;// Haar级联分类器，用于人脸检测

static Ptr<LBPHFaceRecognizer> recog; // LBPH人脸识别器对象

static std::vector<Mat> face_samples;// 存储所有人脸训练样本（预处理后的灰度图像）

static std::vector<int> labels;// 对应的标签ID（与face_samples一一对应）

static std::vector<std::string> names = {"user1","user2","user3","user4","user5"};// 用户名映射

static int current_id = 0;// 当前选中的用户ID（用于采集样本）

static bool trained = false;// 标识是否已完成训练

static bool show_recognition = false;// 控制是否显示识别结果

  

static Mat current_frame;// [Eoic4新增] 用于在函数间共享最新一帧画面

  

/**

 * @brief 查找Haar级联分类器XML文件的路径

 * @return 找到的文件路径，如果找不到则返回空字符串

 * @note 在多个预设路径中查找人脸检测器文件

 */

  

static std::string find_cascade() {

    namespace fs = std::filesystem;

    std::vector<std::string> paths = {

        "./haarcascade_frontalface_default.xml",// 当前目录

        "/usr/share/opencv4/haarcascades/haarcascade_frontalface_default.xml",// OpenCV4路径

        "/usr/share/opencv/haarcascades/haarcascade_frontalface_default.xml",//OpenCV路径

    };

    for (auto &p : paths) if (fs::exists(p)) return p;

    return "";

}

  

/**

 * @brief 在图像中检测人脸

 * @param current_frame 输入图像

 * @param face 输出参数，检测到的人脸矩形区域

 * @param cas 人脸检测器（Haar级联分类器）

 * @return true-检测到人脸，false-未检测到人脸

 * @note 检测最大的人脸区域，适合单人脸场景

 */

  

static bool detect_face(const Mat& current_frame, Rect& face, CascadeClassifier& cas) {

    std::vector<Rect> faces;// 存储所有检测到的人脸

    Mat gray; cvtColor(current_frame, gray, COLOR_BGR2GRAY);// 转为灰度图（Haar检测需要灰度图）

    equalizeHist(gray, gray);// 直方图均衡化，增强对比度

    cas.detectMultiScale(gray, faces, 1.1, 3, 0, Size(80,80));// 检测人脸，参数：1.1-缩放因子，3-最小邻居数，0-标志，Size(80,80)-最小人脸尺寸

    if (faces.empty()) return false;// 未检测到人脸

    face = *std::max_element(faces.begin(), faces.end(),

    [](const Rect& a, const Rect& b){return a.area()<b.area();}); // 选择面积最大的人脸（假设场景中只有一个人）

    return true;

}

  

/**

 * @brief 预处理人脸图像

 * @param current_frame 原始图像

 * @param roi 人脸区域矩形

 * @return 预处理后的人脸图像（128x128灰度图，直方图均衡化）

 * @note 包括裁剪边界、尺寸归一化、直方图均衡化

 */

  

static Mat preprocess_face(const Mat& current_frame, const Rect& roi) {

    Mat gray, crop = current_frame(roi).clone();// 克隆人脸区域，避免修改原图

    cvtColor(crop, gray, COLOR_BGR2GRAY);// 转为灰度图

    const int w = crop.cols, h = crop.rows;

    const int mx = std::max(0, w / 20);   // 计算5%的边界（左右）

    const int my = std::max(0, h / 20);   // 计算5%的边界（上下）

    const int x  = mx, y = my;

    const int ww = std::max(1, w - 2 * mx);//裁剪后的宽度

    const int hh = std::max(1, h - 2 * my);//裁剪后的高度

    Rect tight = (Rect(x, y, ww, hh) & Rect(0, 0, w, h));// 确保不越界

    Mat face = gray(tight);

    resize(face, face, Size(128, 128)); // 统一尺寸为128x128

    equalizeHist(face, face);// 直方图均衡化，增强对比度

    return face;

}

  

/**

 * @brief 通过GStreamer打开SDP推流

 * @param sdp_path SDP文件路径

 * @return 已打开的VideoCapture对象，如果失败则返回未打开的对象

 * @note 用于接收网络视频流，配置为低延迟模式

 */

  

static VideoCapture open_sdp_stream(const std::string& sdp_path) {

    // GStreamer管道配置：

    // filesrc: 从文件读取SDP描述

    // sdpdemux: 解析SDP，提取媒体流

    // rtpjitterbuffer: 抖动缓冲，latency=0表示最低延迟

    // rtpvrawdepay: RTP载荷解析

    // videoconvert: 格式转换

    // appsink: 输出到OpenCV，配置为异步、丢弃旧帧、只保留最新一帧

    std::string pipe =

        "filesrc location=" + sdp_path + " ! sdpdemux "

        "! rtpjitterbuffer latency=0 "

        "! rtpvrawdepay ! videoconvert "

        "! video/x-raw,format=BGR "

        "! appsink sync=false drop=true max-buffers=1";

  

    VideoCapture cap(pipe, cv::CAP_GSTREAMER);// 使用GStreamer后端

    return cap;

}

  

/**

 * @brief 业务模块初始化函数

 * @return true-初始化成功，false-初始化失败

 * @note 初始化所有组件：人脸检测器、视频源、识别器

 */

  

bool business_init() {

    //加载人脸检测器（Haar级联分类器）

    std::string cascade_path = find_cascade();

    if (cascade_path.empty() || !face_cas.load(cascade_path)) {

        std::cerr << "找不到/加载失败: haarcascade_frontalface_default.xml\n";

        return false;

    }

  

    //打开视频输入 (默认尝试打开 SDP)

    std::string sdp = "/tmp/yuyv.sdp"; // 硬编码默认路径，或从配置读取

    cap = open_sdp_stream(sdp);// 尝试打开GStreamer流

    if (!cap.isOpened()) {

        std::cerr << "[WARN] 打不开 SDP 推流，回退到摄像头 0。\n";

        cap.open(0);// 回退到默认摄像头（索引0）

    }

    if (!cap.isOpened()) {

        std::cerr << "[ERR] 无法打开任何视频源。\n";

        return false;

    }

  

    //初始化LBPH人脸识别器

    recog = LBPHFaceRecognizer::create(1,8,8,8, 80.0);// 参数：半径=1, 邻域=8, 网格X=8, 网格Y=8, 阈值=80.0

    // 初始化变量状态

    current_id = 0;// 默认选择第一个用户

    trained = false;// 未训练状态

    show_recognition = false;// 不显示识别结果

    face_samples.clear();// 清空样本

    labels.clear();// 清空标签

  

    cout << "业务模块初始化成功。操作说明：\n"

         << "  [1~5] 切换ID, [c] 采集, [t] 训练, [r] 识别开关, [q] 退出程序\n";

    return true;

}

  

/**

 * @brief 将BGR图像转换为灰度图像

 * @param inputImage 输入图像（BGR或BGRA格式）

 * @return 灰度图像

 * @note Epic 3要求实现的独立函数

 */

cv::Mat convertToGrayscale(const cv::Mat& inputImage) {

    if (inputImage.empty()) {

        std::cerr << "[Business] 输入图像为空，无法转换灰度" << std::endl;

        return cv::Mat();// 返回空矩阵

    }

    cv::Mat gray;

    if (inputImage.channels() == 3) {

        cvtColor(inputImage, gray, cv::COLOR_BGR2GRAY);

    }

     else if (inputImage.channels() == 4) {

        cvtColor(inputImage, gray, cv::COLOR_BGRA2GRAY);

    }

    else if (inputImage.channels() == 1) {

        inputImage.copyTo(gray);// 已经是灰度图，直接复制

    }

    else {

        std::cerr << "[Business] 不支持的图像通道数: " << inputImage.channels() << std::endl;

        return cv::Mat();

    }

    return gray;

}

  

/**

 * @brief 请求业务层处理并保存图像

 * @param inputImage - 从摄像头捕获的原始图像（BGR格式，与OpenCV一致）

 * @return bool - 处理及保存是否成功

 * @note 严格遵循接口定义 2.2.1：UI层 -> 业务层

 */

  

bool business_processAndSaveImage(const cv::Mat& inputImage) {

    if (inputImage.empty()) {

        std::cerr << "[Business] 输入图像为空，无法处理和保存。" << std::endl;

        return false;

    }//校验输入图像有效性

  

    cv::Rect face_roi;  // 存储检测到的人脸区域

    bool face_detected = detect_face(inputImage, face_roi, face_cas);

    if (!face_detected) {

        std::cerr << "[Business] 未检测到人脸，无法保存图像。" << std::endl;

        return false;

    }//检测人脸

  

    //输出人脸位置

    std::cout << "[Business] 检测到人脸，位置: ("

              << face_roi.x << "," << face_roi.y << ") "

              << face_roi.width << "x" << face_roi.height << std::endl;

  

    cv::Mat preprocessed_face = preprocess_face(inputImage, face_roi);

    if (preprocessed_face.empty()) {

        std::cerr << "[Business] 人脸预处理失败，图像为空。" << std::endl;

        return false;

    }//预处理人脸图像

  

    //添加到样本集合和标签

    face_samples.push_back(preprocessed_face);

    labels.push_back(current_id);

  

    //输出样本信息

    if (current_id >= names.size()) {

        std::cerr << "[Business] 警告：当前ID(" << current_id << ")超出用户名映射范围！" << std::endl;

    } else {

        std::cout << "[Business] 人脸处理完成，用户: " << names[current_id]

                  << "，总样本数: " << face_samples.size() << std::endl;

    }

  

    //保存图像到数据层

    bool save_success = data_saveImage(preprocessed_face);

    if (save_success) {

        std::cout << "[Business] 图像保存成功。" << std::endl;

        return true;

    } else {

        std::cerr << "[Business] 图像保存失败。" << std::endl;

        return false;

    }

}

  

// ==========================================

// Epic 4: 新增控制接口 (供 UI 按钮调用)

// ==========================================

// 切换当前用户 ID

void business_set_current_id(int id) {

    if (id >= 0 && id < names.size()) {

        current_id = id;

        cout << "[Business] 当前用户切换为: " << names[current_id] << endl;

    } else {

        std::cerr << "[Business] ID 超出范围" << endl;

    }

}

  

// 触发一次采集 (替代键盘 'c')

// 注意：这需要依赖 business_run_once 中最新获取的帧，或者重新获取一帧

// 使用 current_frame 进行采集，确保所见即所得

bool business_capture_snapshot() {

    if (!current_frame.empty()) {

         std::cout << ">>> [Business] 触发采集..." << std::endl;

         return business_processAndSaveImage(current_frame);

    } else {

        std::cerr << "[Business] 采集失败：当前没有画面帧" << endl;

        return false;

    }

}

  

// 触发训练 (替代键盘 't')

void business_start_training() {

    if (face_samples.size() < 2) {

        cout << "[Business] 样本过少 (<2)，无法训练。\n";

    } else {

        recog->train(face_samples, labels);

        trained = true;

        cout << "[Business] 模型训练完成。\n";

    }

}

  

// 切换识别开关 (替代键盘 'r')

void business_toggle_recognition() {

    if (!trained) {

        cout << "[Business] 尚未训练，无法开启识别。\n";

        show_recognition = false;

    } else {

        show_recognition = !show_recognition;

        cout << "[Business] 识别功能: " << (show_recognition ? "开启" : "关闭") << endl;

    }

}

  

// ==========================================

// Epic 4: 改造后的运行函数

// ==========================================

  

/**

 * @brief 业务单次运行函数（Epic 4 修改版）

 * @return cv::Mat 处理后的图像（带有人脸框和文字），用于 UI 显示

 * @note 移除了 imshow 和 waitKey，不再阻塞，不再直接处理键盘

 */

cv::Mat business_get_frame() { // 函数名建议修改，原名 business_run_once 也可以保留但返回值要改

    if (!cap.isOpened()) return Mat();

  

    // 1. 读取一帧

    if (!cap.read(current_frame) || current_frame.empty()) {

        return Mat();

    }

  

    // 2. 检测人脸

    Rect face;

    bool has = detect_face(current_frame, face, face_cas);

    if (has) rectangle(current_frame, face, Scalar(0,255,0), 2);

  

    // 3. 识别逻辑 (如果开启)

    if (show_recognition && trained && has) {

        Mat f = preprocess_face(current_frame, face);

        int pred_label = -1; double conf = 0.0;

        recog->predict(f, pred_label, conf);

  

        std::string text;

        if (pred_label >= 0 && pred_label < names.size()) {

            text = (conf <= 80.0 ? names[pred_label] : "unknown");

            text += " " + cv::format("%.0f", conf);

        } else {

            text = "unknown";

        }

  

        putText(current_frame, text, Point(face.x, std::max(0, face.y-10)),

                FONT_HERSHEY_SIMPLEX, 0.8, Scalar(0,255,0), 2);

    }

  

    // 4. 在图像上绘制状态信息 (OSD)

    // 注意：在更高级的集成中，这些文字应该由 LVGL 绘制在 Label 控件上，而不是画在图里。

    // 但为了 Epic 4 的过渡，我们先保留在图上绘制。

    std::string status = "User: " + names[current_id];

    status += trained ? " [Trained]" : " [No Model]";

    status += show_recognition ? " [Recog ON]" : "";

    putText(current_frame, status, Point(10, 30), FONT_HERSHEY_SIMPLEX,

            0.6, Scalar(0, 255, 255), 2);

  

    // 5. 返回图像给 UI 层

    return current_frame;

}

  

// [Epic4新增] 实现获取显示帧接口

/**

 * @brief LVGL 专用的显示接口

 * @param buffer LVGL 的 Framebuffer 或 Canvas 缓冲区

 * @param w 目标宽度

 * @param h 目标高度

 */

bool business_get_display_frame(void* buffer, int w, int h) {

  

    cv::Mat frame = business_get_frame();

  

    if (current_frame.empty()) return false;

  

    Mat resized, rgb;

    // 1. 缩放到 UI 指定的大小

    cv::resize(current_frame, resized, Size(w, h));

  

    // 2. 颜色转换: OpenCV 默认是 BGR，LVGL 需要 RGB

    // 注意：根据你的 LV_COLOR_DEPTH，如果是 32位可能需要转 BGRA/RGBA

    // 这里假设 LVGL 配置为 RGB888 (24位) 或 ARGB8888 (32位)

    // 简单起见，我们转成 BGR -> RGB (24位)

    cv::cvtColor(resized, rgb, COLOR_BGR2RGB);

  

    // 3. 内存拷贝

    // 确保 buffer 足够大 (w * h * 3)

    memcpy(buffer, rgb.data, w * h * 3);

    return true;

}
```
![](assets/Epic%204：UI层实现%20-%20图像捕获与交互/file-20251206105231335.png)
![](assets/Epic%204：UI层实现%20-%20图像捕获与交互/file-20251206105307919.png)
![](assets/Epic%204：UI层实现%20-%20图像捕获与交互/file-20251206105332388.png)
![](assets/Epic%204：UI层实现%20-%20图像捕获与交互/file-20251206105354666.png)

# 第三步：UI 层 （）：全新的可视化实现`ui_app.c`

1.新增摄像头显示相关变量与配置：
![](assets/Epic%204：UI层实现%20-%20图像捕获与交互/file-20251206110753485.png)

2.新增`create_main_screen` 中的摄像头部分：

- `lv_image_create`创建图像控件。
    
- 配置 指向 。`img_dsc``cam_buf`

3.新增定时器机制： 这是实现“实时视频流”的关键。
![](assets/Epic%204：UI层实现%20-%20图像捕获与交互/file-20251206111034553.png)
4.新增按钮交互逻辑：
![](assets/Epic%204：UI层实现%20-%20图像捕获与交互/file-20251206111119024.png)


以下是修改后的`src/ui/ui_app.c`代码
```ui_app.c
//src/ui/ui_app.c

#include"ui_app.h"

#include <lvgl.h>

#include <unistd.h>

#include <stdint.h>

#include <stdio.h>

#include"../business/face_demo.h"//引入业务接口

#include <string.h>

#include "lv_conf.h"

  

#if LV_USE_FREETYPE

#include "lv_freetype.h"

#endif

  

#define SCREEN_COUNT 3

static lv_obj_t *screens[SCREEN_COUNT];

static uint32_t current_screen_idx = 0;

  

static lv_font_t *g_font_zh = NULL;

static lv_style_t st_body;   /* 中文正文字体 */

static lv_style_t st_symbol; /* 符号/图标字体（内置默认） */

  

// [Epic4新增] 摄像头显示相关的变量

#define CAM_W 200

#define CAM_H 150

// 图像缓冲区: 宽 * 高 * 3字节(RGB888)

static uint8_t cam_buf[CAM_W * CAM_H * 3];

static lv_obj_t *img_camera = NULL;

static lv_image_dsc_t img_dsc; // LVGL 图像描述符

  

#define INDEX_TO_PTR(i) ((void *)(uintptr_t)(i))

#define PTR_TO_INDEX(p) ((uint32_t)(uintptr_t)(p))

  

// [Epic4新增] 拍照按钮回调

static void capture_btn_cb(lv_event_t *e) {

    lv_obj_t *label = lv_event_get_user_data(e);

    // 调用业务层接口

    if (business_capture_snapshot()) {

        lv_label_set_text(label, "Saved!");

    } else {

        lv_label_set_text(label, "Failed");

    }

}

  

// [Epic4新增] 定时器回调：刷新摄像头画面

static void camera_timer_cb(lv_timer_t *timer) {

    if (!img_camera) return;

  

    // 1. 从业务层获取最新一帧数据

    if (business_get_display_frame(cam_buf, CAM_W, CAM_H)) {

        // 2. 通知 LVGL 图片源数据变了，需要重绘

        lv_obj_invalidate(img_camera);

    }

}

  

/* ===== 辅助：动画回调，尽量用 translate，避免触发布局重排 ===== */

static void anim_translate_x_cb(void *obj, int32_t v)

{

    lv_obj_set_style_translate_x((lv_obj_t *)obj, v, 0);

}

static void anim_opa_cb(void *obj, int32_t v)

{

    lv_obj_set_style_opa((lv_obj_t *)obj, (lv_opa_t)v, 0);

}

  

/* ===== 事件 ===== */

static void btn_event_cb(lv_event_t *e)

{

    static uint32_t cnt = 0;

    lv_obj_t *label = lv_event_get_user_data(e);

    cnt++;

    char buf[48];

    lv_snprintf(buf, sizeof(buf), "Clicked %u", (unsigned)cnt);

    lv_label_set_text(label, buf);

}

  

static void switch_screen_event_cb(lv_event_t *e)

{

    uint32_t target_idx = PTR_TO_INDEX(lv_event_get_user_data(e));

    if (target_idx >= SCREEN_COUNT || target_idx == current_screen_idx)

        return;

    lv_scr_load_anim_t anim = (target_idx > current_screen_idx) ? LV_SCR_LOAD_ANIM_MOVE_LEFT

                                                                : LV_SCR_LOAD_ANIM_MOVE_RIGHT;

    current_screen_idx = target_idx;

    lv_screen_load_anim(screens[current_screen_idx], anim, 260, 0, false);

}

  

static void update_slider_label(lv_obj_t *slider, lv_obj_t *label)

{

    if (!slider || !label)

        return;

    char buf[32];

    lv_snprintf(buf, sizeof(buf), "Brightness: %d%%", (int)lv_slider_get_value(slider));

    lv_label_set_text(label, buf);

}

static void slider_value_changed_cb(lv_event_t *e)

{

    update_slider_label(lv_event_get_target(e), lv_event_get_user_data(e));

}

  

/* ===== 底部导航 ===== */

static void add_navbar(lv_obj_t *root_scr)

{

    lv_obj_t *bar = lv_obj_create(root_scr);

    lv_obj_set_scroll_dir(bar, LV_DIR_NONE);

    lv_obj_set_width(bar, lv_pct(100));

    lv_obj_set_height(bar, 40);

    lv_obj_set_style_bg_opa(bar, LV_OPA_80, 0);

    lv_obj_set_style_bg_color(bar, lv_color_hex(0x222222), 0);

    lv_obj_set_style_pad_all(bar, 4, 0);

    lv_obj_set_style_radius(bar, 0, 0);

    lv_obj_set_flex_flow(bar, LV_FLEX_FLOW_ROW);

    lv_obj_set_flex_align(bar, LV_FLEX_ALIGN_SPACE_EVENLY, LV_FLEX_ALIGN_CENTER, LV_FLEX_ALIGN_CENTER);

  

    const char *names[3] = {"Home", "List", "Ctrl"};

    for (uint8_t i = 0; i < 3; ++i)

    {

        lv_obj_t *btn = lv_button_create(bar);

        lv_obj_set_size(btn, 68, 32);

        lv_obj_add_event_cb(btn, switch_screen_event_cb, LV_EVENT_CLICKED, INDEX_TO_PTR(i));

        lv_obj_t *label = lv_label_create(btn);

        lv_label_set_text(label, names[i]);

        /* 导航文字用中文字体： */

        if (g_font_zh)

            lv_obj_add_style(label, &st_body, 0);

        lv_obj_center(label);

    }

}

  

// [Epic4修改] create_main_screen: 添加摄像头显示

/* ===== 三个界面 ===== */

/* 根容器统一：列布局（内容 + 导航），根不滚动；内容区用 flex_grow(1) 填满剩余高度 */

static lv_obj_t *create_main_screen(uint32_t idx)

{

    lv_obj_t *scr = lv_obj_create(NULL);

    lv_obj_set_scroll_dir(scr, LV_DIR_NONE);

    lv_obj_set_style_pad_all(scr, 6, 0);

    lv_obj_set_flex_flow(scr, LV_FLEX_FLOW_COLUMN);

    lv_obj_set_flex_align(scr, LV_FLEX_ALIGN_START, LV_FLEX_ALIGN_CENTER, LV_FLEX_ALIGN_CENTER);

  

    lv_obj_t *content = lv_obj_create(scr);

    lv_obj_set_scroll_dir(content, LV_DIR_VER);

    lv_obj_set_width(content, lv_pct(100));

    lv_obj_set_flex_grow(content, 1);

    lv_obj_set_style_pad_all(content, 6, 0);

    lv_obj_set_flex_flow(content, LV_FLEX_FLOW_COLUMN);

    lv_obj_set_flex_align(content, LV_FLEX_ALIGN_START, LV_FLEX_ALIGN_CENTER, LV_FLEX_ALIGN_CENTER);

    lv_obj_set_style_pad_row(content, 6, 0);

    lv_obj_set_scrollbar_mode(content, LV_SCROLLBAR_MODE_AUTO);

  

    lv_obj_t *title = lv_label_create(content);

    lv_label_set_text(title, "LVGL 中文测试");

    if (g_font_zh)

        lv_obj_add_style(title, &st_body, 0);

    lv_obj_set_width(title, lv_pct(100));

    lv_obj_set_style_text_align(title, LV_TEXT_ALIGN_CENTER, 0);

  

    // --------------------------------------------------------

    // [Epic4 插入区域 START] 摄像头画面和拍照按钮

    // --------------------------------------------------------

    // A. 初始化缓冲区

    memset(cam_buf, 0, sizeof(cam_buf));

  

    // B. 配置图像描述符

    img_dsc.header.magic = LV_IMAGE_HEADER_MAGIC;

    img_dsc.header.cf = LV_COLOR_FORMAT_RGB888;

    img_dsc.header.w = CAM_W;

    img_dsc.header.h = CAM_H;

    img_dsc.header.stride = CAM_W * 3;

    img_dsc.data = cam_buf;

    img_dsc.data_size = sizeof(cam_buf);

  

    // C. 创建图像控件

    img_camera = lv_image_create(content);

    lv_image_set_src(img_camera, &img_dsc);

    lv_obj_set_size(img_camera, CAM_W, CAM_H);

    lv_obj_set_style_radius(img_camera, 8, 0);

    lv_obj_set_style_border_width(img_camera, 2, 0);

    lv_obj_set_style_border_color(img_camera, lv_palette_main(LV_PALETTE_BLUE), 0);

  

    // D. 启动定时器刷新画面

    lv_timer_create(camera_timer_cb, 33, NULL);

  

    // E. 添加“拍照”按钮 (新增的，独立于你原本的动画按钮)

    lv_obj_t *btn_capture = lv_button_create(content);

    lv_obj_set_size(btn_capture, 100, 36);

    lv_obj_set_style_bg_color(btn_capture, lv_palette_main(LV_PALETTE_RED), 0);

    lv_obj_t *lbl_cap = lv_label_create(btn_capture);

    lv_label_set_text(lbl_cap, "拍照/Capture");

    if (g_font_zh) lv_obj_add_style(lbl_cap, &st_body, 0);

    lv_obj_center(lbl_cap);

    // 绑定拍照事件

    lv_obj_add_event_cb(btn_capture, capture_btn_cb, LV_EVENT_CLICKED, lbl_cap);

  

    // --------------------------------------------------------

    // [Epic4 插入区域 END]

    // --------------------------------------------------------

  

    // 分隔线，为了美观

    lv_obj_t *line = lv_obj_create(content);

    lv_obj_set_size(line, 150, 2);

    lv_obj_set_style_bg_color(line, lv_color_hex(0x888888), 0);

  

    //原有的动画按钮

    lv_obj_t *btn = lv_button_create(content);

    lv_obj_set_size(btn, 120, 40);

    lv_obj_t *lbl = lv_label_create(btn);

    lv_label_set_text(lbl, "点击我");

    if (g_font_zh)

    lv_obj_add_style(lbl, &st_body, 0);

    lv_obj_center(lbl);

    lv_obj_add_event_cb(btn, btn_event_cb, LV_EVENT_CLICKED, lbl);

  

    /* 使用 translate_x 做动画，避免触发布局 */

    lv_obj_update_layout(content);

    lv_coord_t w_content = lv_obj_get_width(content);

    lv_coord_t btn_w = lv_obj_get_width(btn);

    lv_coord_t span = w_content - btn_w - 16;

    if (span < 0)

        span = 0;

  

    lv_anim_t a;

    lv_anim_init(&a);

    lv_anim_set_var(&a, btn);

    lv_anim_set_values(&a, 0, span);

    lv_anim_set_time(&a, 1200);

    lv_anim_set_playback_time(&a, 1200);

    lv_anim_set_repeat_count(&a, LV_ANIM_REPEAT_INFINITE);

    lv_anim_set_path_cb(&a, lv_anim_path_ease_in_out);

    lv_anim_set_exec_cb(&a, anim_translate_x_cb);

    lv_anim_start(&a);

  

    lv_anim_t a2;

    lv_anim_init(&a2);

    lv_anim_set_var(&a2, title);

    lv_anim_set_values(&a2, 80, 255);

    lv_anim_set_time(&a2, 800);

    lv_anim_set_playback_time(&a2, 800);

    lv_anim_set_repeat_count(&a2, LV_ANIM_REPEAT_INFINITE);

    lv_anim_set_path_cb(&a2, lv_anim_path_linear);

    lv_anim_set_exec_cb(&a2, anim_opa_cb);

    lv_anim_start(&a2);

  

    add_navbar(scr);

    return scr;

}

  

/* 关键：不用 lv_list，自己做一个可滚动面板 + 行按钮，图标使用内置默认字体 */

static lv_obj_t *create_list_screen(uint32_t idx)

{

    lv_obj_t *scr = lv_obj_create(NULL);

    lv_obj_set_scroll_dir(scr, LV_DIR_NONE);

    lv_obj_set_style_pad_all(scr, 6, 0);

    lv_obj_set_flex_flow(scr, LV_FLEX_FLOW_COLUMN);

    lv_obj_set_flex_align(scr, LV_FLEX_ALIGN_START, LV_FLEX_ALIGN_CENTER, LV_FLEX_ALIGN_CENTER);

  

    /* 顶部标题（根不滚动） */

    lv_obj_t *title = lv_label_create(scr);

    lv_label_set_text(title, "任务列表");

    lv_obj_set_width(title, lv_pct(100));

    lv_obj_set_style_text_align(title, LV_TEXT_ALIGN_CENTER, 0);

    lv_obj_add_style(title, &st_body, 0);

  

    /* 唯一滚动层：panel 自己滚动，外层不滚动；隐藏滚动条避免宽度变动 */

    lv_obj_t *panel = lv_obj_create(scr);

    lv_obj_set_width(panel, lv_pct(100));

    lv_obj_set_flex_grow(panel, 1);

    lv_obj_set_style_pad_all(panel, 0, 0);

    lv_obj_set_scroll_dir(panel, LV_DIR_VER);

    lv_obj_set_scrollbar_mode(panel, LV_SCROLLBAR_MODE_OFF);

    lv_obj_set_flex_flow(panel, LV_FLEX_FLOW_COLUMN);

    lv_obj_set_flex_align(panel, LV_FLEX_ALIGN_START, LV_FLEX_ALIGN_START, LV_FLEX_ALIGN_START);

    lv_obj_set_style_pad_row(panel, 4, 0);

  

    /* 固定高的行，文本不换行，避免测量重入 */

    const struct

    {

        const char *icon;

        const char *txt;

    } items[] = {

        {LV_SYMBOL_OK, "测试1"},

        {LV_SYMBOL_EDIT, "测试2"},

        {LV_SYMBOL_REFRESH, "测试3"},

        {LV_SYMBOL_UPLOAD, "测试4"},

        {LV_SYMBOL_DOWNLOAD, "测试5"},

    };

  

    for (size_t i = 0; i < sizeof(items) / sizeof(items[0]); ++i)

    {

        lv_obj_t *row = lv_button_create(panel);

        lv_obj_set_width(row, lv_pct(100));

        lv_obj_set_height(row, 36);                     /* 关键：固定高度 */

        lv_obj_clear_flag(row, LV_OBJ_FLAG_SCROLLABLE); /* 行自身不可滚 */

        lv_obj_set_style_pad_hor(row, 8, 0);

        lv_obj_set_style_pad_ver(row, 6, 0);

        lv_obj_set_flex_flow(row, LV_FLEX_FLOW_ROW);

        lv_obj_set_flex_align(row, LV_FLEX_ALIGN_START, LV_FLEX_ALIGN_CENTER, LV_FLEX_ALIGN_CENTER);

  

        lv_obj_t *icon = lv_label_create(row);

        lv_label_set_text(icon, items[i].icon);

        lv_obj_add_style(icon, &st_symbol, 0); /* 符号用内置字体 */

  

        lv_obj_t *txt = lv_label_create(row);

        lv_label_set_text(txt, items[i].txt);

        lv_obj_add_style(txt, &st_body, 0);              /* 中文用 FreeType 字体 */

        lv_label_set_long_mode(txt, LV_LABEL_LONG_CLIP); /* 不换行，防止测量重入 */

        lv_obj_set_width(txt, lv_pct(100));              /* 占满剩余宽度 */

    }

  

    add_navbar(scr);

    return scr;

}

  

static lv_obj_t *create_controls_screen(uint32_t idx)

{

    lv_obj_t *scr = lv_obj_create(NULL);

    lv_obj_set_scroll_dir(scr, LV_DIR_NONE);

    lv_obj_set_style_pad_all(scr, 6, 0);

    lv_obj_set_flex_flow(scr, LV_FLEX_FLOW_COLUMN);

    lv_obj_set_flex_align(scr, LV_FLEX_ALIGN_START, LV_FLEX_ALIGN_CENTER, LV_FLEX_ALIGN_CENTER);

  

    lv_obj_t *content = lv_obj_create(scr);

    lv_obj_set_scroll_dir(content, LV_DIR_VER);

    lv_obj_set_width(content, lv_pct(100));

    lv_obj_set_flex_grow(content, 1);

    lv_obj_set_style_pad_all(content, 6, 0);

    lv_obj_set_flex_flow(content, LV_FLEX_FLOW_COLUMN);

    lv_obj_set_flex_align(content, LV_FLEX_ALIGN_START, LV_FLEX_ALIGN_CENTER, LV_FLEX_ALIGN_CENTER);

    lv_obj_set_style_pad_row(content, 6, 0);

    lv_obj_set_scrollbar_mode(content, LV_SCROLLBAR_MODE_AUTO);

  

    lv_obj_t *title = lv_label_create(content);

    lv_label_set_text(title, "参数调节");

    if (g_font_zh)

        lv_obj_add_style(title, &st_body, 0);

    lv_obj_set_width(title, lv_pct(100));

    lv_obj_set_style_text_align(title, LV_TEXT_ALIGN_CENTER, 0);

  

    lv_obj_t *slider = lv_slider_create(content);

    lv_obj_set_width(slider, lv_pct(100));

    lv_slider_set_range(slider, 0, 100);

    lv_slider_set_value(slider, 50, LV_ANIM_OFF);

  

    lv_obj_t *value_label = lv_label_create(content);

    if (g_font_zh)

        lv_obj_add_style(value_label, &st_body, 0);

    lv_obj_add_event_cb(slider, slider_value_changed_cb, LV_EVENT_VALUE_CHANGED, value_label);

    update_slider_label(slider, value_label);

  

    add_navbar(scr);

    return scr;

}

  

/* ===== 字体初始化：只给正文中文字体；符号用默认字体 ===== */

static void init_fonts(void)

{

#if LV_USE_FREETYPE

    if (lv_freetype_init(256) == LV_RESULT_OK)

    {

        printf("lv_freetype_init failed\n");

        return;

    }

    const char *cands[] = {

        "/usr/share/fonts/opentype/noto/NotoSansCJK-Regular.ttc",

        "/mnt/c/Windows/Fonts/msyh.ttc",

        "/usr/share/fonts/truetype/wqy/wqy-zenhei.ttc",

        NULL};

    const char *path = NULL;

    for (int i = 0; cands[i]; ++i)

        if (access(cands[i], R_OK) == 0)

        {

            path = cands[i];

            break;

        }

    if (path)

    {

        g_font_zh = lv_freetype_font_create(path,

                                            LV_FREETYPE_FONT_RENDER_MODE_BITMAP, 14, LV_FREETYPE_FONT_STYLE_NORMAL);

    }

#endif

    lv_style_init(&st_body);

    if (g_font_zh)

    lv_style_set_text_font(&st_body, g_font_zh);

  

    lv_style_init(&st_symbol);

    lv_style_set_text_font(&st_symbol, LV_FONT_DEFAULT); /* 内置默认字体，含符号 */

}

  

/* ===== main ===== */

//[修改1]将main改为ui_init,供外部调用

void ui_init(void)

{

  

    lv_init();

    lv_display_t *disp = lv_sdl_window_create(240, 320);

    (void)disp;

    lv_sdl_mouse_create();

    lv_sdl_keyboard_create();

  

    init_fonts(); /* 先准备字体样式，再创建界面，逐个给到需要的对象 */

  

    screens[0] = create_main_screen(0);

    screens[1] = create_list_screen(1);

    screens[2] = create_controls_screen(2);

  

    current_screen_idx = 0;

    lv_screen_load(screens[current_screen_idx]);

  

    printf("UI: Init done. Camera buffer: %d bytes\n", (int)sizeof(cam_buf));

  

    //[修改2]删除了原本这里的while(1)循环

    //这里的任务只是“初始化”，干完活就返回，让主程序继续往下跑

    /*

    while (1)

    {

        uint32_t ms = lv_timer_handler();

        usleep(ms * 1000);

    }

    return 0;

    */

}
```

# 第四步主程序 ()：驱动方式的改变`main.cpp`

Epic 3 通常在 main 里写 。Epic 4 将主循环的控制权交给了 LVGL。`while(true) { business_run(); }`

- 修改 初始化顺序： 必须先 （打开摄像头），再 （启动 UI 定时器），否则 UI 定时器一启动就会读取空指针或未初始化的摄像头。`business_init()` `ui_init()`
    
- 修改 主循环 （The Super Loop）： 现在的 核心是驱动 UI，而不是驱动业务。`while(1)`
![](assets/Epic%204：UI层实现%20-%20图像捕获与交互/file-20251206112002558.png)
![](assets/Epic%204：UI层实现%20-%20图像捕获与交互/file-20251206112041785.png)

以下是src/main.cpp修改后的代码
```main.cpp
#include <iostream>

#include <unistd.h> // for usleep

#include <vector>

  

// 1. 引入第三方库头文件 (验证头文件路径配置是否正确)

#include "lvgl.h"

#include <opencv2/core.hpp>

#include <opencv2/imgcodecs.hpp>

#include <opencv2/highgui.hpp>  

#include <sqlite3.h>

  

// 2. 引入我们自己的模块头文件 (验证内部模块链接是否正确)

#include "ui/ui_app.h"          // 对应 src/ui/ui_app.c

#include "business/face_demo.h" // 对应 src/business/face_demo.cpp

#include "data/db_storage.h"  // 引入数据层头文件

  

// ==========================================

// 测试函数定义区域

// ==========================================

  

/**

 * @brief Epic 1 测试: 框架依赖自检

 * 验证 OpenCV, SQLite3, LVGL 是否正确链接

 */

void test_epic1_framework() {

    std::cout << "------------------------------------------" << std::endl;

    std::cout << ">>> [Test] Epic 1: 框架依赖自检" << std::endl;

    // 验证 OpenCV

    std::cout << "[Check] OpenCV Version: " << CV_VERSION << std::endl;

    // 验证 SQLite3

    std::cout << "[Check] SQLite3 Version: " << sqlite3_libversion() << std::endl;

  

    // 验证 LVGL

    std::cout << "[Check] LVGL Version: "

              << lv_version_major() << "."

              << lv_version_minor() << "."

              << lv_version_patch() << std::endl;

    std::cout << "[OK] Epic 1 依赖检查完成" << std::endl;

}

  

/**

 * @brief Epic 2 测试: 数据层独立测试

 * 验证数据库初始化和图像存储功能

 */

void test_epic2_data_layer() {

    std::cout << "------------------------------------------" << std::endl;

    std::cout << ">>> [Test] Epic 2: 数据层独立测试" << std::endl;

  

    std::cout << ">>> 初始化数据库..." << std::endl;

    // 1. 测试初始化接口

    // 注意：data_init 会创建数据库连接，如果初始化成功，连接会保持打开状态

    if (data_init()) {

        std::cout << "[OK] 数据库连接成功" << std::endl;

  

        // 2. 创建一个测试图像 (纯黑色 100x100)

        cv::Mat test_img = cv::Mat::zeros(100, 100, CV_8UC3);

        std::cout << ">>> 尝试保存测试图像..." << std::endl;

        // 3. 测试保存接口

        if (data_saveImage(test_img)) {

            std::cout << "[OK] data_saveImage 测试通过！" << std::endl;

        } else {

            std::cerr << "[Failed] data_saveImage 测试失败！" << std::endl;

        }

    } else {

        std::cerr << "[Failed] 数据库初始化失败！" << std::endl;

    }

}

  

/**

 * @brief 测试business_processAndSaveImage接口

 * @param imagePath 测试图像路径

 * @return 测试是否通过

 */

bool test_epic3_business_processAndSaveImage(const std::string& imagePath) {

    std::cout << "=== 开始测试business_processAndSaveImage接口 ===" << std::endl;

    cv::Mat testImage = cv::imread(imagePath);

    if (testImage.empty()) {

        std::cerr << "测试失败：无法加载测试图像 " << imagePath << std::endl;

        return false;

    }//读取本地图片

  

    std::cout << "测试图像加载成功，尺寸: " << testImage.cols << "x" << testImage.rows << std::endl;

    std::cout << "正在调用business_processAndSaveImage接口..." << std::endl;

    bool result = business_processAndSaveImage(testImage);//调用业务层接口

    if (result) {

        std::cout << " 业务层接口测试通过" << std::endl;

    }

    else {

        std::cerr << "业务层接口测试失败" << std::endl;

    }// 验证结果

    std::cout << "=== 测试完成 ===" << std::endl;

    return result;

}

  

/**

 * @brief 测试convertToGrayscale函数

 * @param imagePath 测试图像路径

 * @return 测试是否通过

 */

bool test_epic3_convertToGrayscale(const std::string& imagePath) {

    std::cout << "=== 开始测试convertToGrayscale函数 ===" << std::endl;

    cv::Mat testImage = cv::imread(imagePath);

    if (testImage.empty()) {

        std::cerr << "测试失败：无法加载测试图像" << std::endl;

        return false;

    }

  

    cv::Mat grayImage = convertToGrayscale(testImage);

    if (grayImage.empty()) {

        std::cerr << "BGR转灰度测试失败" << std::endl;

        return false;

    } // 测试BGR图像转换

  

    std::cout << "BGR转灰度测试成功,灰度图尺寸: " << grayImage.cols << "x" << grayImage.rows << "，通道数: " << grayImage.channels() << std::endl;

  

    cv::Mat grayCopy = convertToGrayscale(grayImage);

    if (grayCopy.empty()) {

        std::cerr << "灰度图转灰度测试失败" << std::endl;

        return false;

    }// 测试灰度图像转换

  

    std::cout << "灰度图转灰度测试成功" << std::endl;

    std::cout << "=== 测试完成 ===" << std::endl;

    return true;

}

  

// ==========================================

// 主程序入口

// ==========================================

int main() {

    std::cout << "==========================================" << std::endl;

    std::cout << "   智能考勤系统 - 启动" << std::endl;

    std::cout << "==========================================" << std::endl;

  

    // ---------------------------------------------------------

    // 第一步：执行单元测试 (Epic 1 )

    // ---------------------------------------------------------

    test_epic1_framework();

  

    // ---------------------------------------------------------

    // 第二步：执行单元测试 (Epic 2 )

    // ---------------------------------------------------------

    test_epic2_data_layer();

  

    std::cout << "------------------------------------------" << std::endl;

    std::cout << ">>> 测试阶段结束，进入系统初始化..." << std::endl;

  

    // ---------------------------------------------------------

    // 第三步：执行单元测试 (Epic 3 )

    // ---------------------------------------------------------  

  

    // ---------------------------------------------------------

    // 必须先初始化业务层，才能进行 Epic 3 的业务测试

    // ---------------------------------------------------------

    std::cout << ">>> 正在初始化 业务层..." << std::endl;

    if (!business_init()) {

        std::cerr << "[Error] 业务层初始化失败，程序退出。" << std::endl;

        return -1;

    }

    std::cout << "[OK] 业务层初始化完成" << std::endl;

    std::cout << ">>> 执行 Epic 3 业务功能测试..." << std::endl;

    std::string testImagePath = "./test_images/test1.jpg";//测试图像路径

  

    bool testResult1 = test_epic3_business_processAndSaveImage(testImagePath);//测试business_processAndSaveImage接口

    bool testResult2 = test_epic3_convertToGrayscale(testImagePath);//测试convertToGrayscale函数

  

    if(testResult1 && testResult2) {

     std::cout << "[All Tests Passed] 业务层功能测试全部通过" << std::endl;//所有测试通过

    }

  

    else {

        std::cerr << "[Some Tests Failed] 业务层功能测试存在失败项" << std::endl;//部分测试未通过  

        if (! testResult1)std::cerr << " - business_processAndSaveImage测试未通过" << std::endl;//测试business_processAndSaveImage接口

        if (! testResult2)std::cerr << " - convertToGrayscale测试未通过" << std::endl;//测试convertToGrayscale函数

}

  

    // ---------------------------------------------------------

    // 第四步：初始化UI并进入主循环

    // ---------------------------------------------------------

  

    // 初始化 UI 层

    std::cout << ">>> 正在初始化 UI 层..." << std::endl;

    ui_init();

    std::cout << "[OK] UI 层初始化完成" << std::endl;

    // ---------------------------------------------------------

    // 第五步：进入主循环 (The Super Loop)

    // ---------------------------------------------------------

    std::cout << ">>> 系统主循环启动" << std::endl;

    while (1) {

        // 1. 驱动 LVGL (UI刷新、动画、输入响应)

        uint32_t time_till_next = lv_timer_handler();

  

        // 2. 线程休眠

        if (time_till_next > 5) time_till_next = 5;

        usleep(time_till_next * 1000);

  

        // 3. [关键] 告诉 LVGL 过了 5ms (心跳)

        // 如果没有这一行，UI 里的定时器永远不会触发，画面会静止！

        lv_tick_inc(time_till_next); // 传入实际流逝的时间

    }

  

    // 程序退出前清理

    data_close();

  

    return 0;

}
```

# 第五步：编译与提交

1.编译运行
在 WSL2 终端中执行：
```
# 加载环境快捷指令
source env/env.sh

# 编译
make

# 运行
run
```

成功的标志:
- 证据 1 （UI 显示）：LVGL 模拟器窗口成功弹出，且不再是破损图标，而是显示了实时的摄像头画面（能看到摄像头画面）。
    
- 证据 2 （交互反馈）：模拟器上的红色按钮文字变成了 “Saved！”。这意味着你点击了按钮，触发了回调。
    
- 证据 3 （闭环验证）：日志最下方显示：
    
    - `[Business] 触发采集...`（UI 调用了业务层）
        
    - `[Business] 检测到人脸...`（业务层执行了 OpenCV 检测）
        
    - `[Data] Image saved successfully! ID: 10`(业务层调用数据层写入了数据库)

![](assets/Epic%204：UI层实现%20-%20图像捕获与交互/file-20251206114635413.png)

2.提交代码（Git Flow）
测试通过后，提交你的成果。
```
#1. 查看所有修改
git status

# 2. 添加所有文件
git add .

# 3. 提交
git commit -m "完成Epic 4：UI层实现 - 图像捕获与交互"

# 5. 推送
git push -u origin feature/phse01-ui-Epic4
```

![](assets/Epic%204：UI层实现%20-%20图像捕获与交互/file-20251206120118588.png)