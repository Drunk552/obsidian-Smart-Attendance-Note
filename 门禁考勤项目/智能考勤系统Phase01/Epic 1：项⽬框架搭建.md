#第⼀步：创建⽬录⻣架
1.mkdir -p ~/work/SmartAttendance
2.cd ~/work/SmartAttendance

创建任务书要求的⽬录结构
3.mkdir -p src/ui src/business src/data include libs

#第⼆步：迁移 LVGL （UI层基础）
将原lvgl⼯程中的核⼼库⽂件迁移到libs⽬录，配置⽂件放到根⽬录(include)。
将 lvgl 源码拷⻉到 libs ⽬录
注意：原⼯程中 lvgl 可能在 third_party/lvgl，请根据实际解压路径调整
1.cp -r /mnt/（third_party/lvgl路径） ~/work/SmartAttendance/libs/

拷⻉ lv_conf.h 到项⽬根⽬录 (CMake中需指定此路径)
2.cp -r /mnt/(lv_conf.h路径) ~/work/SmartAttendance/

#第三步：迁移 Face 识别模块 （业务层基础）
拷⻉推流⼯具（确保在~/work/SmartAttendance路径下）
cp -r /(tools路径) ~/work/SmartAttendance/tools

#第四步：创建必要的源码占位⽂件
为了验证框架是否跑通，我们需要创建简单的源⽂件。
//src/main.cpp （主⼊⼝）
//src/ui/ui_test.c （测试LVGL链接）
//src/data/db_test.cpp （测试SQLite链接）
![[Pasted image 20251130211150.png]]

1.处理lvgl代码（main.c）

1.1.修改动作：
重命名⼊⼝：将 int main(void)改为 void ui_init(void)
移除死循环：删除底部的 循环。主循环将由系统最外层的 接管，否则程序会卡在这⾥⽆法去
执⾏⼈脸识别逻辑。while(1)main.cpp
1.2.修改后的 src/ui/ui_app.c 代码⽚段⽰例
```
#include <lvgl.h>

#include <unistd.h>

#include <stdint.h>

#include <stdio.h>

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

  

#define INDEX_TO_PTR(i) ((void *)(uintptr_t)(i))

#define PTR_TO_INDEX(p) ((uint32_t)(uintptr_t)(p))

  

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
为了让别的代码能调⽤它，你需要创建⼀个头⽂件 ： src/ui/ui_app.h
```
#ifndef UI_APP_H

#define UI_APP_H

  

#ifdef __cplusplus

extern "C" {

#endif

  

void ui_init(void);

  

#ifdef __cplusplus

}

#endif

  

#endif
```

2.修改后的 src/business/face_demo.cpp 代码⽚段⽰例：
```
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

#include "face_demo.h" // 记得引入头文件

#include "lvgl.h" // 如果将来要把图像转给 LVGL，这里以后需要加逻辑

  

using namespace cv;

using namespace cv::face;

using std::cout; using std::endl;

  

// ==========================================

// 1. 全局静态变量 (原本在 main 中的局部变量)

// ==========================================

// 这些变量必须提出来，否则每次函数调用结束它们就消失了

static VideoCapture cap;

static CascadeClassifier face_cas;

static Ptr<LBPHFaceRecognizer> recog;

// [修改前]

// static std::vector<Mat> samples;

//修改后

static std::vector<Mat> face_samples;

static std::vector<int> labels;

static std::vector<std::string> names = {"user1","user2","user3","user4","user5"};

static int current_id = 0;

static bool trained = false;

static bool show_recognition = false;

  

// ==========================================

// 2. 辅助函数 (保持不变)

// ==========================================

// 级联文件查找

static std::string find_cascade() {

    namespace fs = std::filesystem;

    std::vector<std::string> paths = {

        "./haarcascade_frontalface_default.xml",

        "/usr/share/opencv4/haarcascades/haarcascade_frontalface_default.xml",

        "/usr/share/opencv/haarcascades/haarcascade_frontalface_default.xml"

    };

    for (auto &p : paths) if (fs::exists(p)) return p;

    return "";

}

  

static bool detect_face(const Mat& frame, Rect& face, CascadeClassifier& cas) {

    std::vector<Rect> faces;

    Mat gray; cvtColor(frame, gray, COLOR_BGR2GRAY);

    equalizeHist(gray, gray);

    cas.detectMultiScale(gray, faces, 1.1, 3, 0, Size(80,80));

    if (faces.empty()) return false;

    face = *std::max_element(faces.begin(), faces.end(),

                             [](const Rect& a, const Rect& b){return a.area()<b.area();});

    return true;

}

  

static Mat preprocess_face(const Mat& frame, const Rect& roi) {

    Mat gray, crop = frame(roi).clone();

    cvtColor(crop, gray, COLOR_BGR2GRAY);

    const int w = crop.cols, h = crop.rows;

    const int mx = std::max(0, w / 20);   // 5%

    const int my = std::max(0, h / 20);   // 5%

    const int x  = mx, y = my;

    const int ww = std::max(1, w - 2 * mx);

    const int hh = std::max(1, h - 2 * my);

    Rect tight = (Rect(x, y, ww, hh) & Rect(0, 0, w, h));

    Mat face = gray(tight);

    resize(face, face, Size(128, 128));

    equalizeHist(face, face);

    return face;

}

  

// —— 新增：通过 GStreamer 打开 SDP 推流 ——

// 返回已打开的 VideoCapture；失败则返回未打开的对象

static VideoCapture open_sdp_stream(const std::string& sdp_path) {

    // 低延迟、只取最新帧

    std::string pipe =

        "filesrc location=" + sdp_path + " ! sdpdemux "

        "! rtpjitterbuffer latency=0 "

        "! rtpvrawdepay ! videoconvert "

        "! video/x-raw,format=BGR "

        "! appsink sync=false drop=true max-buffers=1";

  

    VideoCapture cap(pipe, cv::CAP_GSTREAMER);

    return cap;

}

  

// ==========================================

// 3. 业务初始化函数 (替代 main 的前半部分)

// ==========================================

bool business_init() {

    // 1) 加载人脸检测器

    std::string cascade_path = find_cascade();

    if (cascade_path.empty() || !face_cas.load(cascade_path)) {

        std::cerr << "找不到/加载失败: haarcascade_frontalface_default.xml\n";

        return false;

    }

  

    // 2) 打开视频输入 (默认尝试打开 SDP)

    std::string sdp = "/tmp/yuyv.sdp"; // 硬编码默认路径，或从配置读取

    cap = open_sdp_stream(sdp);

    if (!cap.isOpened()) {

        std::cerr << "[WARN] 打不开 SDP 推流，回退到摄像头 0。\n";

        cap.open(0);

    }

    if (!cap.isOpened()) {

        std::cerr << "[ERR] 无法打开任何视频源。\n";

        return false;

    }

  

    // 3) 初始化识别器

    recog = LBPHFaceRecognizer::create(1,8,8,8, 80.0);

    // 初始化变量状态

    current_id = 0;

    trained = false;

    show_recognition = false;

    face_samples.clear();

    labels.clear();

  

    cout << "业务模块初始化成功。操作说明：\n"

         << "  [1~5] 切换ID, [c] 采集, [t] 训练, [r] 识别开关, [q] 退出程序\n";

    return true;

}

  

// ==========================================

// 4. 业务单次运行函数 (替代 main 的 for(;;) 循环体)

// ==========================================

void business_run_once() {

    Mat frame;

    if (!cap.isOpened()) return;

  

    // 读取一帧

    if (!cap.read(frame) || frame.empty()) {

        return;

    }

  

    // 检测人脸

    Rect face;

    bool has = detect_face(frame, face, face_cas);

    if (has) rectangle(frame, face, Scalar(0,255,0), 2);

  

    // 识别逻辑

    if (show_recognition && trained && has) {

        Mat f = preprocess_face(frame, face);

        int pred_label = -1; double conf = 0.0;

        recog->predict(f, pred_label, conf);

  

        std::string text;

        if (pred_label >= 0) {

            text = (conf <= 80.0 ? names[pred_label] : "unknown");

            text += "  dist=" + cv::format("%.1f", conf);

        } else text = "unknown";

  

        putText(frame, text, Point(face.x, std::max(0, face.y-10)),

                FONT_HERSHEY_SIMPLEX, 0.8, Scalar(0,255,0), 2);

    }

  

    // 显示提示信息

    std::string hint = "ID=" + names[current_id] + " (1-5, c, t, r)";

    putText(frame, hint, Point(10, 30), FONT_HERSHEY_SIMPLEX, 0.7, Scalar(255,255,255), 2);

  

    // 显示窗口 (注意：在最终产品中，这里应该把 frame 转给 LVGL 显示)

    imshow("LBPH Face Demo (Integration)", frame);

  

    // 处理键盘输入 (仅用于 Phase01 调试)

    char key = (char)waitKey(1); // 等待 1ms

    if (key == 'q') {

        exit(0); // 简单的退出方式

    }

    if (key >= '1' && key <= '5') {

        current_id = key - '1';

        cout << "当前ID -> " << names[current_id] << endl;

    }

    else if (key == 'c') {

        if (!has) { cout << "未检测到人脸，无法采集。\n"; }

        else {

            Mat f = preprocess_face(frame, face);

            face_samples.push_back(f); labels.push_back(current_id);

            cout << "采集: " << names[current_id] << "（总样本=" << face_samples.size() << "）\n";

        }

    } else if (key == 't') {

        if (face_samples.size() < 2) { cout << "样本过少，至少多采几张。\n"; }

        else {

            recog->train(face_samples, labels); trained = true;

            cout << "训练完成。按 [r] 开启识别显示。\n";

        }

    } else if (key == 'r') {

        if (!trained) cout << "尚未训练，先按 [t]。\n";

        else {

            show_recognition = !show_recognition;

            cout << "识别显示 = " << (show_recognition ? "ON" : "OFF") << endl;

        }

    }

}
```

为了让别的代码能调⽤它，你需要创建⼀个头⽂件 ： src/business/face_demo.h

```
// src/business/face_detect.h

#ifndef FACE_DEMO_H

#define FACE_DEMO_H

  

#ifdef __cplusplus

extern "C" {

#endif

  

// 初始化函数

bool business_init();

  

// 单次运行函数

void business_run_once();

  

#ifdef __cplusplus

}

#endif

  

#endif // FACE_DEMO_H
```

3.创建新的总指挥 (src/main.cpp)

现在两个原来的 main 已经被拆解了，你需要⼀个新的 src/main.cpp 来把它们串起来 。

src/main.cpp 内容如下：

```
#include <iostream>

#include <unistd.h> // for usleep

#include <vector>

  

// 1. 引入第三方库头文件 (验证头文件路径配置是否正确)

#include "lvgl.h"

#include <opencv2/core.hpp>

#include <sqlite3.h>

  

// 2. 引入我们自己的模块头文件 (验证内部模块链接是否正确)

#include "ui/ui_app.h"          // 对应 src/ui/ui_app.c

#include "business/face_demo.h" // 对应 src/business/face_demo.cpp

  

int main() {

    std::cout << "==========================================" << std::endl;

    std::cout << "   智能考勤系统 - 框架启动 & 依赖自检" << std::endl;

    std::cout << "==========================================" << std::endl;

  

    // ---------------------------------------------------------

    // 第一步：验证第三方依赖库 (验收标准：依赖已正确配置并链接)

    // ---------------------------------------------------------

    // 1. 验证 OpenCV

    std::cout << "[Check 1] OpenCV Version: " << CV_VERSION << std::endl;

    // 2. 验证 SQLite3

    std::cout << "[Check 2] SQLite3 Version: " << sqlite3_libversion() << std::endl;

  

    // 3. 验证 LVGL (通过调用 lv_init)

    // 注意：UI初始化通常已经包含了 lv_init，但这里打印版本确认一下

    std::cout << "[Check 3] LVGL Version: "

              << lv_version_major() << "."

              << lv_version_minor() << "."

              << lv_version_patch() << std::endl;

  

    std::cout << "------------------------------------------" << std::endl;

  

    // ---------------------------------------------------------

    // 第二步：初始化各层模块 (验证三层架构集成)

    // ---------------------------------------------------------

  

    // A. 初始化 UI 层

    std::cout << ">>> 正在初始化 UI 层..." << std::endl;

    ui_init();

    std::cout << "[OK] UI 层初始化完成" << std::endl;

  

    // B. 初始化 业务层

    std::cout << ">>> 正在初始化 业务层..." << std::endl;

    if (!business_init()) {

        std::cerr << "[Warning] 业务层初始化遇到问题 (如摄像头未连接)，但在模拟环境中继续运行..." << std::endl;

        // 在正式产品中可能需要 return -1; 但开发阶段允许继续跑 UI

    } else {

        std::cout << "[OK] 业务层初始化完成" << std::endl;

    }

  

    // ---------------------------------------------------------

    // 第三步：进入主循环 (The Super Loop)

    // ---------------------------------------------------------

    std::cout << ">>> 系统主循环启动" << std::endl;

    while (1) {

        // 1. 驱动 LVGL (UI刷新、动画、输入响应)

        // lv_timer_handler 返回距离下一次任务还需要多少毫秒

        uint32_t time_till_next = lv_timer_handler();

  

        // 2. 驱动 业务逻辑 (人脸检测、识别)

        business_run_once();

  

        // 3. 线程休眠

        // 为了平衡 CPU 占用和 UI 流畅度

        // 如果 LVGL 没什么事做，我们可以多睡会儿，但不能超过 time_till_next

        // 同时为了保证摄像头帧率，休眠时间不宜过长 (例如 5ms ~ 10ms)

        if (time_till_next > 5) time_till_next = 5;

        usleep(time_till_next * 1000);

    }

  

    return 0;

}
```

4.核⼼构建脚本 （CMakeLists.txt）

这是最关键的⼀步。请在SmartAttendance根⽬录下创建,内容如下：CMakeLists.txt

```
cmake_minimum_required(VERSION 3.16)

project(SmartAttendance_Phase01 LANGUAGES C CXX)

  

# ==========================================

# 1. 编译选项配置

# ==========================================

set(CMAKE_CXX_STANDARD 17)

set(CMAKE_C_STANDARD 11)

set(CMAKE_CXX_STANDARD_REQUIRED ON)

# 开启调试符号

set(CMAKE_BUILD_TYPE Debug)

  

# ==========================================

# 2. 查找依赖库

# ==========================================

# 2.1 基础工具

find_package(PkgConfig REQUIRED)

  

# 2.2 LVGL 依赖 (SDL2, Freetype)

pkg_check_modules(SDL2 REQUIRED sdl2)

find_package(Freetype REQUIRED)

  

# 2.3 OpenCV 依赖 (包含 face 模块)

find_package(OpenCV 4 REQUIRED COMPONENTS core imgproc videoio highgui objdetect face)

  

# 2.4 SQLite3 依赖

find_package(SQLite3 REQUIRED)

# 如果 find_package 找不到，可以使用: pkg_check_modules(SQLITE3 REQUIRED sqlite3)

  

# ==========================================

# 3. 第三方库配置 (LVGL)

# ==========================================

# [关键修正] 在引入子目录之前，设置变量告诉 LVGL 的构建脚本去 include 目录找配置文件

#//set(LV_CONF_PATH "${CMAKE_SOURCE_DIR}/include/lv_conf.h" CACHE STRING "" FORCE)

# 引入 libs/lvgl 子目录

add_subdirectory(libs/lvgl)

  

# 定义 LV_CONF_PATH 宏，指向根目录的配置文件

# 注意：这里必须是绝对路径或相对于构建目录的正确路径

target_compile_definitions(lvgl PUBLIC LV_CONF_PATH="${CMAKE_SOURCE_DIR}/lv_conf.h")

  

# 配置 LVGL 的头文件和链接库

target_include_directories(lvgl PUBLIC

    ${SDL2_INCLUDE_DIRS}

    ${FREETYPE_INCLUDE_DIRS}

)

target_link_libraries(lvgl PUBLIC

    ${SDL2_LIBRARIES}

    Freetype::Freetype

)

  

# ==========================================

# 4. 主程序配置

# ==========================================

# 自动查找 src 下的源文件 (实际开发建议显式列出以避免遗漏)

file(GLOB_RECURSE SRC_FILES

    "src/main.cpp"

    "src/ui/*.c"

    "src/ui/*.cpp"

    "src/business/*.cpp"

    "src/data/*.cpp"

)

  

add_executable(attendance_app ${SRC_FILES})

  

# 包含头文件路径

target_include_directories(attendance_app PRIVATE

    ${CMAKE_SOURCE_DIR}/include

    ${CMAKE_SOURCE_DIR}/libs/lvgl

    # [新增这一行] 添加 lv_freetype.h 所在的目录

    ${CMAKE_SOURCE_DIR}/libs/lvgl/src/libs/freetype

  

    ${SDL2_INCLUDE_DIRS}

    ${OpenCV_INCLUDE_DIRS}

)

  

# 链接所有库

target_link_libraries(attendance_app PRIVATE

    lvgl                # UI 库

    ${OpenCV_LIBS}      # 图像处理库

    SQLite::SQLite3     # 数据库

    ${SDL2_LIBRARIES}   # 驱动支持

)

  

# 编译信息输出

message(STATUS "Build Setup:")

message(STATUS "  OpenCV Dir: ${OpenCV_DIR}")

message(STATUS "  SQLite3 Lib: ${SQLite3_LIBRARIES}")

message(STATUS "  LVGL Conf: ${CMAKE_SOURCE_DIR}/lv_conf.h")
```

5.编译与运⾏

在 根⽬录下执⾏：SmartAttendance

```
mkdir build

cd build

cmake ..

make -j4
```

预期结果：

cmake过程中应该显⽰ Found OpenCV， Found SQLite3， Found Freetype 等信息。

make过程应该能够编译 库，并成功链接⽣成 可执⾏⽂件。lvglattendance_app

运⾏ 应输出上述验证信息。./attendance_app

#目录结构 

![[Pasted image 20251130212752.png]]

#项目运行
先双击windows的faze的run.bat文件

![[Pasted image 20251130213038.png]]
在运行生成的attendance_app
![[Pasted image 20251130213330.png]]