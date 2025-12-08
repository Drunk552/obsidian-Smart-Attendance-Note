2025.12.2

Doxygen 是一种标准化的代码注释规范，它的最大好处是可以通过工具自动生成项目文档（如 HTML 网页或 PDF 手册），并且在 IDE（如 VSCode， CLion）中鼠标悬停在函数上时能看到漂亮的提示。

以下是 Doxygen 风格的具体写法和在本项目中的使用规则：

# 1.Doxygen 注释的基本格式
在 C/C++ 中，最常用的 Doxygen 注释块是以 开头，以 结尾，中间每行以 号对齐。`/**` `*/` `*`

核心标签 (常用)
- `@brief`： 简要说明。 用一句话描述这个函数或文件是干什么的。
- `@param`： 参数说明。 格式为 。`@param 参数名 参数描述`
	- 可以在参数名前加 (输入), (输出), (输入且输出) 来明确数据流向。`[in]` `[out]` `[in,out]`
- `@return`： 返回值说明。描述函数返回 true/false 或具体数值代表什么含义。
- `@note`： 注意。 提示调用者需要特别注意的事项（如：需要先初始化）。
- `@file`： 文件说明。 通常放在文件最顶部。

# 2.本项目中的具体应用示例

## 场景一：文件头注释 (放在 文件最顶部)`.h`

每个头文件开头都应该有一个文件描述。
```
/**
 * @file db_storage.h
 * @brief 数据层接口定义文件
 * @details 包含数据库初始化、关闭以及图像存储的核心接口声明。
 * @author SmartAttendance Team
 * @version 1.0
 * @date 2023-10-27
 */

#ifndef DB_STORAGE_H
#define DB_STORAGE_H
// ...
```

## 场景二：函数接口注释 (放在函数声明上方)
这是最重要的一环。 请看 的标准注释写法：`data_saveImage`
```
/**
 * @brief 保存图像到数据库
 * * 将传入的 OpenCV 图像矩阵编码为二进制流 (JPG格式)，并存储到数据库的 blob 字段中。
 * 同时会记录当前的系统时间戳。
 * * @param[in] image 待保存的原始图像 (cv::Mat)，不能为空。
 * @return true  保存成功
 * @return false 保存失败 (可能原因：数据库未初始化、图像为空、SQL执行错误)
 * * @note 调用此函数前，必须确保 data_init() 已成功执行。
 */
bool data_saveImage(const cv::Mat& image);
```

## 场景三：结构体/枚举/变量注释
对于单行的成员变量，可以使用 这种更简洁的写法。`///`
```
/**
 * @brief 用户信息结构体
 */
struct UserInfo {
    int id;             ///< 用户唯一ID (数据库主键)
    std::string name;   ///< 用户姓名
    int role;           ///< 角色权限: 0=普通, 1=管理员
};
```

# 3.本项目的 Doxygen 使用规则（检查表）

在接下来的开发中，请遵守以下规则：

## 3.1.位置规则：注释必须写在 头文件 （`.h`） 中。
- _原因_：头文件是给别人看的“说明书”，源文件 () 是具体的实现细节。IDE 跳转查看说明时也是优先显示头文件的注释。`.cpp`
# 3.2.必填项：
- 所有全局函数必须有 、 （如果有参数）、 （如果有返回值）。`@brief` `@param` `@return`
- 如果函数有副作用（如修改了全局变量）或依赖（如必须先调 init），必须写 。`@note`
# 3.3.语言：统一使用中文，描述要清晰准确。
# 3.4.对齐：保持 号纵向对齐，保持美观。`*`

# 4.示例：重构`db_storage.h`
以下是使用Doxygen 风格 。`src/data/db_storage.h`
```
/**
 * @file db_storage.h
 * @brief 数据层核心接口 - 负责数据库管理与图像持久化
 * @author SmartAttendance Team
 * @date 2023-10-xx
 */

#ifndef DB_STORAGE_H
#define DB_STORAGE_H

#include <opencv2/core.hpp>

/**
 * @brief 初始化数据层
 * * 连接或创建 SQLite 数据库 (attendance.db)，并自动创建所需的数据表。
 * * @return true  初始化成功
 * @return false 初始化失败 (如文件权限问题、磁盘空间不足)
 */
bool data_init();

/**
 * @brief 关闭数据层
 * * 释放数据库连接资源。建议在程序退出前调用。
 */
void data_close();

/**
 * @brief 保存图像数据
 * * 将 OpenCV 图像压缩编码后存入数据库。
 * * @param[in] image 输入的图像帧。建议传入人脸区域截图而非全帧。
 * @return true  写入数据库成功
 * @return false 写入失败
 * * @note 这是一个耗时操作，建议不要在 UI 渲染线程中高频调用。
 */
bool data_saveImage(const cv::Mat& image);

#endif // DB_STORAGE_H
```



