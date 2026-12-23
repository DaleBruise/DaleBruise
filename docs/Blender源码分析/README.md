## README：Blender 5.4 Alpha版本

该分析笔记是对 **Blender** 的 5.4 发行版本进行了阅读和分析，其中主要对渲染部分和物理引擎部分着重进行了阅读和记录。

### Framework

**Blender** 的架构由“五层依赖 + 两套数据表示 + 一个中心数据库”组成；它不是 **MVC（Model View Controller）**，也不是 **ECS（Entity Component System）**。其代码结构如下所示：

```
Blender Framwork
├── 脚本层（Python & addons）
│   ├── scripts
│   ├── python/intern
│   └── scripts/modules
├── 交互层（Interaction）
│   ├── WindowManager 事件循环
│   └── editors UI + operator
├── 领域层（Domain）
│   ├── blenkernel BKE_
│   ├── depsgraph 求值
│   └── animrig · nodes
├── 基础层（Foundation）
│   ├── blenlib BLI_
│   ├── bmesh
│   ├── geometry
│   └── imbuf
├── 数据 / 后端（Data & Backends）
│   ├── makesdna · blenloader
└────── gpu · draw · cycles · ghost
```

代码运行流程是按照如上所示的代码架构从上至下运行的，五个层次与模块前缀一一对应：**BLI_** 代表基础层，**BKE_** 代表领域层，**ED_/WM_** 代表交互层。

**blender**的一共有27个模块，模块如下所示：

| 模块 | 功能 |
| --- | --- |
| `editors` | 所有编辑器的 UI 与 operator 实现（3D 视图、属性面板、NLA、节点编辑器…） |
| `blenkernel` | 内核：对象/网格/材质/场景的增删改查，全是 `BKE_*` |
| `draw` | 视口绘制：EEVEE 引擎、overlay、选择、workbench |
| `blenlib` | 通用工具库 `BLI_*` ：数学、字符串、容器、任务池、文件 |
| `makesrna` | 运行时反射层 `RNA_*` + Python 绑定生成 |
| `nodes` | 几何/着色器节点系统与求值 |
| `gpu` | 图形 API 抽象（GL/Vulkan/Metal）+ 着色器编译缓存 |
| `python` | bpy 模块、bpy.types、GIL 与脚本执行 |
| `bmesh` | 编辑模式下的半边网格 |
| `io` | 导入导出（Alembic/USD/FBX/gLTF…） |
| `windowmanager` | 窗口、事件循环、operator 调度、文件浏览器 |
| `modifiers` | 修改器实现 |
| `blenloader` | `.blend` 读写与版本迁移 |
| `makesdna` | 数据结构定义 `DNA_*.h` 与磁盘 SDNA 格式 |
| `geometry` | 几何处理算法（细分曲线、布尔、三角化…） |
| `imbuf` | 图像缓冲、色彩管理 |
| `compositor` | 合成器 |
| `depsgraph` | 依赖图与求值调度（copy-on-write） |
| `animrig` | 新动画系统（骨骼/约束/动作） |
| `render` | 渲染任务调度、输出 |
| `asset_system` `editors` | 资产管理、着色器 FX、序列器、ikplugin、freestyle、blentranslation… |


### Naming Rules

| 前缀 | 含义 |
| --- | --- |
| `BLI_` | Blender Lib，通用工具，无领域概念 |
| `BKE_` | Blender Kernel，领域核心逻辑 |
| `BLO_` | Blend Loader，文件读写 |
| `BM_` / `BMesh` | 编辑模式半边结构 |
| `CTX_` | bContext 访问宏（CTX_data_scene(C)） |
| `CLG_` | blender自带的开发者用的诊断日志 |
| `DRW_` | 实时渲染的总调度模块，位于 GPU 抽象层之上、编辑器层之下 |
| `DEG_` | Depends Graph |
| `DNA_` | 磁盘数据结构（.blend 的字节布局） |
| `ED_` | Editor，编辑器/operator |
| `GEO_` | 几何算法 |
| `GPU_` / `DRW_` | 图形 API 抽象 / 绘制管理 |
| `IMB_` / `BLF_` / `SEQ_` | 图像缓冲 / 字体 / 序列器 |
| `MEM_` | 带统计的分配器（调试用，MEM_guardedalloc） |
| `RNA_` | 运行时反射 / 属性系统 |
| `RNG_` | 伪随机数生成器 |
| `WM_` | Window Manager，事件与操作符调度 |

其中 RNA 的属性setter 在源码中搜不到。obj.location 的赋值由 makesrna 生成，源码里只有声明。

### 全局宏定义

blender源码中设置了很多的跨平台、工具用途等的宏定义设置，如下表格解释了这些定义。

| 宏定义 | 含义 |
| --- | --- |
| `WITH_PYTHON_MODULE` | Blender CMake 构建系统定义的**全局条件编译宏**，查看是否将整个blender作为一个python的模块来提供服务。在进行building的过程中，可以设置这一变量，使得最终生成的结果是可以被作为一个 `py` 库进行调用 |



--- 

**Updating……**