# S.Tian · C++ / 图形渲染

2029 届本科在校生。方向是**图形渲染与系统级 C++**，习惯先读实现再动手：改别人的东西之前，先把它原本怎么做的读清楚。

### 项目

| 项目 | 一句话 | 技术点 |
|---|---|---|
| [cpu-rasterizer](https://github.com/TianShuai-NUIST/cpu-rasterizer) | 不依赖图形库的软件光栅渲染器，169 行 C | 手写透视除法 `x/z`、NDC 映射、OBJ 网格解析、画家算法排序 |
| [opengl-practice](https://github.com/TianShuai-NUIST/opengl-practice) | OpenGL 3.3 可编程管线练习，把 shader 生命周期封成类 | VAO / VBO / EBO、`Shader` 类封装、uniform setter、CMake + vcpkg |
| [raylib-player](https://github.com/TianShuai-NUIST/raylib-player) | 2D 实体系统，只把绘制交给 raylib | `EntityVtbl` 函数表分发、X-macro、速度积分消除帧率漂移 |
| [reload-image-generator](https://github.com/TianShuai-NUIST/reload-image-generator) | C 写的 PPM 图像生成器，改配置不重启即生效 | `inotify` 事件驱动、信号 + 原子写入、perf 分析 |
| [plugin-system](https://github.com/TianShuai-NUIST/plugin-system) | 运行时插件加载器，版本不匹配就拒绝加载 | `dlopen` / `dlsym` / `dlerror`、接口结构体约定、生命周期分段 |
| [lox](https://github.com/TianShuai-NUIST/lox) | 按 Crafting Interpreters 复刻的解释器 | 词法扫描 → 递归下降解析 → AST 求值、作用域链 |

### 技能

C（熟练）· C++ · Java · Python　|　Make / CMake / vcpkg　|　GDB / perf / Git　|　Linux

### 联系方式

邮箱：tianshuai.dev@outlook.com
