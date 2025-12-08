2025.12.2

# 第一步：创建数据层头文件

我们需要定义数据层的接口。根据任务书要求，核心接口是 `data_saveImage`。
请在 `src/data/` 目录下创建新文件 `db_storage.h`：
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

/**
 * @brief 初始化数据层
 * * 连接或创建名为 "attendance.db" 的 SQLite 数据库文件。
 * 如果数据库不存在，会自动创建，并初始化所需的数据表 (processed_images)。
 * * @return true  初始化成功 (数据库连接正常且表创建成功)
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
 * * @return true  保存成功
 * @return false 保存失败 (如数据库未初始化、图像为空或 SQL 执行错误)
 * * @note 这是一个 IO 密集型操作，建议避免在 UI 渲染线程中高频调用，以免造成界面卡顿。
 */
bool data_saveImage(const cv::Mat& image);

#endif // DB_STORAGE_H
```

# 第二步：创建数据层实现文件

接下来实现具体的逻辑。我们需要使用 `sqlite3` 库来操作数据库，并使用 OpenCV 的 `imencode` 将图像压缩为二进制数据 (BLOB) 存入数据库。

请在 `src/data/` 目录下创建新文件 `db_storage.cpp`：
```
/**
 * @file db_storage.cpp
 * @brief 数据层接口的具体实现
 */

#include "db_storage.h"
#include <sqlite3.h>
#include <opencv2/imgcodecs.hpp>
#include <iostream>
#include <vector>
#include <ctime>

// 数据库连接句柄 (静态全局变量，仅本文件可见)
static sqlite3* db = nullptr;

bool data_init() {
    // 1. 打开/创建数据库文件 attendance.db
    int rc = sqlite3_open("attendance.db", &db);
    if (rc) {
        std::cerr << "[Data] Can't open database: " << sqlite3_errmsg(db) << std::endl;
        return false;
    }

    // 2. 创建表 processed_images
    // 字段: id (自增主键), image_data (二进制图片), timestamp (时间戳)
    const char* sql = "CREATE TABLE IF NOT EXISTS processed_images ("
                      "id INTEGER PRIMARY KEY AUTOINCREMENT, "
                      "image_data BLOB, "
                      "timestamp INTEGER);";
    
    char* zErrMsg = 0;
    rc = sqlite3_exec(db, sql, 0, 0, &zErrMsg);
    if (rc != SQLITE_OK) {
        std::cerr << "[Data] SQL error: " << zErrMsg << std::endl;
        sqlite3_free(zErrMsg);
        return false;
    }
    
    std::cout << "[Data] Database initialized successfully." << std::endl;
    return true;
}

void data_close() {
    if (db) {
        sqlite3_close(db);
        db = nullptr;
        std::cout << "[Data] Database connection closed." << std::endl;
    }
}

bool data_saveImage(const cv::Mat& image) {
    if (!db) {
        std::cerr << "[Data] Error: Database not initialized!" << std::endl;
        return false;
    }
    if (image.empty()) {
        std::cerr << "[Data] Error: Input image is empty!" << std::endl;
        return false;
    }

    // 1. 将 OpenCV Mat 编码为 JPG 格式的字节流
    std::vector<uchar> buf;
    // 使用 .jpg 格式压缩存储，节省空间；若需无损可改用 .png
    // 参数3可以传入压缩质量参数，这里使用默认值
    if (!cv::imencode(".jpg", image, buf)) {
        std::cerr << "[Data] Error: Image encoding failed!" << std::endl;
        return false;
    }

    // 2. 准备 SQL 插入语句
    const char* sql = "INSERT INTO processed_images (image_data, timestamp) VALUES (?, ?);";
    sqlite3_stmt* stmt;
    
    // 预编译 SQL (防止 SQL 注入，提高性能)
    int rc = sqlite3_prepare_v2(db, sql, -1, &stmt, 0);
    if (rc != SQLITE_OK) {
        std::cerr << "[Data] Prepare failed: " << sqlite3_errmsg(db) << std::endl;
        return false;
    }

    // 3. 绑定参数
    // 参数1: image_data (BLOB) - 这里的 1 代表第一个问号
    sqlite3_bind_blob(stmt, 1, buf.data(), (int)buf.size(), SQLITE_STATIC);
    // 参数2: timestamp (INTEGER) - 这里的 2 代表第二个问号
    sqlite3_bind_int64(stmt, 2, std::time(nullptr));

    // 4. 执行 SQL
    rc = sqlite3_step(stmt);
    if (rc != SQLITE_DONE) {
        std::cerr << "[Data] Execution failed: " << sqlite3_errmsg(db) << std::endl;
        sqlite3_finalize(stmt); // 即使失败也要释放 stmt
        return false;
    }

    // 获取刚插入的 ID，用于日志记录
    long long last_id = sqlite3_last_insert_rowid(db);
    std::cout << "[Data] Image saved successfully! ID: " << last_id 
              << ", Size: " << buf.size() << " bytes" << std::endl;

    // 5. 清理语句句柄
    sqlite3_finalize(stmt);
    return true;
}
```

![](assets/Epic%202：数据层实现%20-%20图像存储/file-20251203100841532.png)


# 第三步：更新构建脚本 （CMakeLists.txt）

我们需要把新写的数据层代码加入到编译列表中。
请修改根目录下的 ，找到 部分：`CMakeLists.txt` `file(GLOB_RECURSE SRC_FILES ...)`
```
# ... (前文代码)

# 自动查找 src 下的源文件
file(GLOB_RECURSE SRC_FILES 
    "src/main.cpp"
    "src/ui/*.c" 
    "src/ui/*.cpp"
    "src/business/face_demo.cpp"  # 你的业务层代码 (已确认改名)
    "src/data/db_storage.cpp"     # <--- [新增] 确保这一行被包含
)

# ... (后文代码)
```

![](assets/Epic%202：数据层实现%20-%20图像存储/file-20251203100841531.png)


# 第四步：验证测试 （在 main.cpp 中调用）

为了满足验收标准 “能通过独立测试”，我们需要在主程序中调用这些接口。
请修改 ：src/main.cpp
```
#include <iostream>
#include <unistd.h>
#include <vector>

// 1. 引入依赖头文件
#include "lvgl.h"
#include <opencv2/core.hpp>
#include <sqlite3.h>

// 2. 引入各层模块
#include "ui/ui_app.h"
#include "business/face_demo.h"
#include "data/db_storage.h"  // <--- [新增] 引入数据层头文件

int main() {
    std::cout << "==========================================" << std::endl;
    std::cout << "   智能考勤系统 - Epic 2 数据层测试" << std::endl;
    std::cout << "==========================================" << std::endl;

    // ... (之前的版本检查代码略，可保留) ...

    // ---------------------------------------------------------
    // 单元测试：Epic 2 数据层
    // ---------------------------------------------------------
    std::cout << ">>> [Test] 初始化数据库..." << std::endl;
    if (data_init()) {
        std::cout << "[OK] 数据库连接成功" << std::endl;

        // 创建一个纯黑色的测试图像 (100x100 像素)
        cv::Mat test_img = cv::Mat::zeros(100, 100, CV_8UC3);
        
        std::cout << ">>> [Test] 尝试保存测试图像..." << std::endl;
        if (data_saveImage(test_img)) {
            std::cout << "[OK] data_saveImage 测试通过！" << std::endl;
        } else {
            std::cerr << "[Failed] data_saveImage 测试失败！" << std::endl;
        }
    } else {
        std::cerr << "[Failed] 数据库初始化失败！" << std::endl;
    }
    
    // ---------------------------------------------------------
    // 初始化其他模块
    // ---------------------------------------------------------
    ui_init();
    if (!business_init()) {
        std::cerr << "[Warning] 业务层初始化遇到问题..." << std::endl;
    }

    // 进入主循环
    while (1) {
        lv_timer_handler();
        business_run_once();
        usleep(5000); 
    }
    
    // 程序退出前清理 (虽然 while(1) 永远不会到这，但这是好习惯)
    data_close(); 
    return 0;
}
```

![](assets/Epic%202：数据层实现%20-%20图像存储/file-20251203100841529.png)
![](assets/Epic%202：数据层实现%20-%20图像存储/file-20251203100841528.png)
![](assets/Epic%202：数据层实现%20-%20图像存储/file-20251203100841527%201.png)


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
1.1.终端输出 。`[OK] data_saveImage 测试通过！`
1.2.项目build目录下生成了 文件。`attendance.db`
![](assets/Epic%202：数据层实现%20-%20图像存储/file-20251203100841527.png)
![](assets/Epic%202：数据层实现%20-%20图像存储/file-20251203100841526.png)


2.提交代码（Git Flow）
测试通过后，提交你的成果。
```
# 1. 确保在 develop 分支
git checkout develop
git pull origin develop

# 2. 创建 Epic 2 功能分支
git checkout -b feature/phase01-database

# 3. 添加所有文件
git add .

# 4. 提交
git commit -m "Epic 2: 完成数据层实现 (含 Doxygen 注释)"

# 5. 推送
git push -u origin feature/phase01-database
```
![](assets/Epic%202：数据层实现%20-%20图像存储/file-20251203100841524.png)

这样，就完成了 Epic 2，并且代码注释符合 Doxygen 规范
