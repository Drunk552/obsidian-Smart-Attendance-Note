2025.12.6

Epic 5 的核心目标是： 让这套系统真正“活”起来，不仅仅是能拍照，还能查看历史记录、训练模型、并进行人脸识别，形成一个完整的闭环。

我们需要完成以下 3 个关键任务：

1. 数据回显：在“List”页面显示数据库里真实保存的记录（目前是假数据）。
    
2. 功能完善：在 UI 上添加“训练模型”和“开启识别”的按钮。
    
3. 集成测试：跑通【采集 -> 训练 -> 识别 -> 查看记录】的完整流程。

# 第一步：修改数据层 (`src/data/db_storage`)

我们需要给数据库增加一个“查询所有记录”的功能，以便 UI 的 List 页面能读取数据。

==1.修改头文件 `src/data/db_storage.h` 在 前增加以下结构体和函数声明：`#endif`
```
/**

 * @file db_storage.h

 * @brief 数据层核心接口 - 负责数据库管理与图像持久化

 * @details 包含 SQLite3 数据库的初始化、资源释放以及图像数据的二进制存储功能。

 * @author SmartAttendance Team

 * @version 1.0

 * @date 2023-10-27

 */

  

#ifndef DB_STORAGE_H

#define DB_STORAGE_H

  

#include <opencv2/core.hpp>

  

// [Epic 5 新增] 历史记录结构体

/**

 * @brief 考勤/识别记录结构体

 * @details 用于在 UI 层显示的简要记录信息

 */

typedef struct {

    int id;               /**< 记录的唯一 ID (数据库主键) */

    char timestamp[64];   /**< 记录生成的时间戳字符串 (如 "2025-12-6 10:00:00") */

} RecordItem;

  

/**

 * @brief 初始化数据层

 * * 连接或创建名为 "attendance.db" 的 SQLite 数据库文件。

 * 如果数据库不存在，会自动创建，并初始化所需的数据表 (processed_images)。

 * * @return true  初始化成功 (数据库连接正常且表创建成功)

 * @return false 初始化失败 (可能是文件权限、磁盘空间或 SQL 语法错误)

 * * @note 此函数应在程序启动时尽早调用。

 */

bool data_init();

  

/**

 * @brief 关闭数据层

 * * 释放数据库连接句柄及相关资源。

 * 建议在程序退出前 (如 main 函数末尾) 显式调用。

 */

void data_close();

  

/**

 * @brief 保存图像数据到数据库

 * * 将传入的 OpenCV 图像矩阵编码为 JPG 格式的二进制流 (BLOB)，

 * 并连同当前系统时间戳一起写入到数据库中。

 * * @param[in] image 待保存的图像帧 (cv::Mat)。建议传入裁剪后的人脸区域以节省空间。

 * * @return true  保存成功

 * @return false 保存失败 (如数据库未初始化、图像为空或 SQL 执行错误)

 * * @note 这是一个 IO 密集型操作，建议避免在 UI 渲染线程中高频调用，以免造成界面卡顿。

 */

bool data_saveImage(const cv::Mat& image);

  

// [Epic 5 新增] C 语言兼容接口声明

#ifdef __cplusplus

extern "C" {

#endif

  

/**

 * @brief 获取历史记录列表

 * @details 从数据库中按 ID 倒序查询最近的记录。

 * * @param[out] items      接收记录数据的数组指针 (由调用者分配内存)

 * @param[in]  max_count  数组的最大容量 (防止缓冲区溢出)

 * @return int 实际获取到的记录数量

 */

int data_get_all_records(RecordItem* items, int max_count);

  

#ifdef __cplusplus

}

#endif

  

#endif // DB_STORAGE_H
```
![](assets/Epic%205：系统集成与测试旧版（未完成）/file-20251207114400028.png)
![](assets/Epic%205：系统集成与测试旧版（未完成）/file-20251207114400027.png)

==2.修改实现文件 `src/data/db_storage.cpp` 在文件末尾添加以下函数的实现：

```
// [Epic 5 新增] 查询最近的 20 条记录
int data_get_all_records(RecordItem* items, int max_count) {
    if (!db) return 0;
    
    // 查询 ID 和 时间，按 ID 倒序排列 (最新的在前)
    const char* sql = "SELECT id, created_at FROM faces ORDER BY id DESC LIMIT ?";
    sqlite3_stmt* stmt;
    
    if (sqlite3_prepare_v2(db, sql, -1, &stmt, 0) != SQLITE_OK) {
        std::cerr << "[DB] Query prepare failed: " << sqlite3_errmsg(db) << std::endl;
        return 0;
    }
    
    sqlite3_bind_int(stmt, 1, max_count);
    
    int count = 0;
    while (sqlite3_step(stmt) == SQLITE_ROW && count < max_count) {
        items[count].id = sqlite3_column_int(stmt, 0);
        
        const unsigned char* time_text = sqlite3_column_text(stmt, 1);
        if (time_text) {
            strncpy(items[count].timestamp, (const char*)time_text, 63);
        } else {
            strcpy(items[count].timestamp, "Unknown");
        }
        count++;
    }
    
    sqlite3_finalize(stmt);
    return count;
}
```
![](assets/Epic%205：系统集成与测试旧版（未完成）/file-20251207114400022.png)

# 第二步：完善业务接口 (`src/business/face_demo.h`)


我们需要把之前在 里写好的训练和识别功能暴露给 UI 层（C语言环境）。`.cpp`

==修改 `src/business/face_demo.h` 确保 块中包含这三个函数声明：`extern "C"`==
```
/**

 * @file face_demo.h

 * @brief 业务层接口定义

 * @details 提供人脸检测、识别、训练以及视频流获取的核心业务逻辑。

 * @author SmartAttendance Team

 * @version 1.1 (Epic 5 Update)

 */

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

  

/**

 * @brief 初始化业务模块

 * @details 加载人脸检测模型、初始化识别器、打开摄像头或视频流。

 * @return true 初始化成功

 * @return false 初始化失败 (如模型文件丢失、摄像头无法打开)

 */

bool business_init();

  
  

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

 * @brief 触发一次快照采集

 * @details 捕获当前帧，检测人脸，预处理并保存到数据库。

 * @return true 采集并保存成功

 * @return false 失败 (未检测到人脸或数据库错误)

 */

bool business_capture_snapshot();

  

// ==========================================

// [Epic 5 新增] 业务控制接口

// ==========================================

  

/**

 * @brief 启动人脸模型训练

 * @details 使用当前已采集的所有样本 (face_samples) 训练 LBPH 识别器。

 * 训练完成后将允许开启识别模式。

 */

void business_start_training();

  

/**

 * @brief 切换人脸识别模式开关

 * @details 在“仅预览”和“实时识别”模式之间切换。

 * 开启识别后，会在视频帧上绘制识别到的用户名和置信度。

 * @note 必须先完成模型训练 (business_start_training) 才能开启。

 */

void business_toggle_recognition();

  

/**

 * @brief 设置当前操作的用户 ID

 * @details 用于采集样本时标记当前录入的是哪个用户。

 * @param[in] id 用户 ID (0-4 对应 user1-user5)

 */

void business_set_current_id(int id);

  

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
![](assets/Epic%205：系统集成与测试旧版（未完成）/file-20251207114400026.png)
注意：`face_demo.cpp` 不需要改，因为之前的代码里已经实现了这些函数，只要确保头文件里声明了它们即可。)

# 第三步：升级 UI 层 （`src/ui/ui_app.c`)

这是改动最大的一步。我们要：

1. 在主页增加“训练”和“识别”按钮。
    
2. 在列表页调用数据库接口显示真实数据。

==修改`src/ui/ui_app.c`==
```

```
