## creator.cc 


### 1. int main()

该文件中的main函数是整个Blender程序中最先执行的main函数，参数解析、WM_init、WM_main全部发生在这个main函数里面。

```cpp
int main(int argc,
#ifdef USE_WIN32_UNICODE_ARGS
         const char ** /*argv_c*/
#else
         const char **argv
#endif
){}

```


### 2. Main Callback Setup

这个函数定义使用了一个全局函数指针变量的定义 + 初始化。是Blender MEM内存管理模块是西安接口与底层实现解耦的一种手法。

```cpp
static void main_callback_setup()
{
  /* Error output from the guarded allocation routines. */
  MEM_set_error_callback(callback_mem_error);
}
```

其中 `MEM_set_error_callback()` 的定义是这样的。

```cpp
void (*MEM_set_error_callback)(void (*func)(const char *)) = MEM_lockfree_set_error_callback;
```

逐个分析指针定义中的每一个量：
- 左式中第一个void是这个函数定义的**返回量为void**。
- `(*MEM_set_error_callback)` 是指这个指针指向的是一个函数。
- `(void (*func)(const char *))` 指的是指针指向函数的参数列表，非常有趣的就是这个指向的函数的参数列表中也是一个函数。
- `MEM_lockfree_set_error_callback` 就是这个函数指针。
- `(void (*func)(const char *))` 这个参数列表中：`func` 指的是参数列表中唯一一个参数——函数的函数名称，`(*func)` 即函数指针。`(const char *)` 指向的就是这个函数指针指向的函数中的参数为 `const char *` ，最后返回的值为`void`。

这么复杂的意义在哪呢？这个写法不是单纯的语法炫技，而是 Blender MEM 内存模块的架构设计需要：

1. **多后端适配的抽象接口**
Blender 的内存分配器（MEM 模块）有多种底层实现：
- 锁无分配器（lockfree，对应`MEM_lockfree_*`系列函数）
- 防护式分配器（guarded，带内存泄漏检测、越界检查）
- 系统原生 malloc 封装

`MEM_set_error_callback`是对外暴露的**统一接口**，它本身是个函数指针：编译时根据配置绑定到对应后端的实现函数（lockfree/guarded/malloc）。上层代码只需要调用`MEM_set_error_callback(我的回调函数)`，完全感知不到底层用的是哪款分配器。

2. **运行时可替换的钩子**
这种函数指针变量也支持运行时修改指向，比如调试模式下可以动态切换错误回调的实现，替换成带断点、带日志上报的版本。
3. **纯 C 实现的「多态」**
Blender 核心大量使用纯 C 编写，没有 C++ 的虚函数、类继承，函数指针就是实现「接口 - 实现分离」、「运行时多态」的标准手段，类似 C++ 里的虚函数表条目。


### 3. Initialize path to executable

程序执行之后，blender 需要找到程序执行的目录，blender的一部分资源文件可以按照这个目录去存放。其中有一个函数很关键，即 `static void where_am_i(MutableCStr program_filepath, const char *program_name)`，这个函数找到了具体指向的目录，其定义如下所示。

```cpp
static void where_am_i(MutableCStr program_filepath, const char *program_name)
{
/* Unix and non Linux. */
  if (program_name && program_name[0]) {

    STRNCPY(program_filepath, program_name);
    if (program_name[0] == '.') {
      BLI_path_abs_from_cwd(program_filepath);
    }
    else if (BLI_path_slash_rfind(program_name)) {
      /* Full path. */
      STRNCPY(program_filepath, program_name);
    }
    else {
      BLI_path_program_search(program_filepath, program_name);
    }
    /* Remove "/./" and "/../" so string comparisons can be used on the path. */
    BLI_path_normalize_native(program_filepath.data());
  }
}
```

从 `STRNCPY` 函数开始一步一步来看，其定义是这样的：

```cpp
/** Copy `src` into `dst` (an array or a #MutableCStr), see #BLI_strncpy. */
inline char *STRNCPY(MutableCStr dst, const char *src)
{
  return BLI_strncpy(dst.data(), src, dst.size());
}

char *BLI_strncpy(char *__restrict dst, const char *__restrict src, const size_t dst_maxncpy)
{
  BLI_string_debug_size(dst, dst_maxncpy);

  BLI_assert(dst_maxncpy != 0);
  size_t srclen = BLI_strnlen(src, dst_maxncpy - 1);

  memcpy(dst, src, srclen);
  dst[srclen] = '\0';
  return dst;
}
```

总体上来讲，主要功能函数 `BLI_string_debug_size` 是用来将需要拷贝的字符串长度复制给最终结果字符串的长度，然后将字符直接复制过去，这些都是内存层面的，没有使用CPP的库。其中有几个点需要注意一下：
- `__restrict` 关键字是告诉编译器这个指针指向的内容是唯一的，内存区域是不和其他指针重叠的。在多个指针指向内存时就可以使用这个关键字，就可以不需要讲内容再写到一个寄存器做重复的工作，可以提升 **效率** 。
- 其中 `BLI_string_debug_size` 的定义实际上是使用了模版定义了不同变量的函数，主要操作就是通过 `memset` 将指针指向的字符串内存空间中填满 `0xff`（`0xff`在UTF-8中是不合法的）。
```cpp
#ifdef WITH_STRSIZE_DEBUG
template<typename T> inline void BLI_string_debug_size(T *str, const size_t str_maxncpy)
{
  memset(str, 0xff, sizeof(T) * str_maxncpy);
}

/**
 * Fill `str` with a non-nil value after the trailing nil character,
 * use to ensure buffer sizes passed to string functions are correct.
 */
void BLI_string_debug_size_after_nil(char *str, size_t str_maxncpy);
#endif

template<typename T> inline void BLI_string_debug_size(T * /*str*/, const size_t /*str_maxncpy*/) {}

inline void BLI_string_debug_size_after_nil(char * /*str*/, const size_t /*str_maxncpy*/) {}
#endif /* !WITH_STRSIZE_DEBUG */

inline void BLI_string_debug_size(MutableCStr str)
{
  BLI_string_debug_size(str.data(), str.size());
}
inline void BLI_string_debug_size_after_nil(MutableCStr str)
{
  BLI_string_debug_size_after_nil(str.data(), str.size());
}

```


### 4. blender线程id

然后，blender检查了一次线程api验证：

```cpp
void BLI_threadapi_init()
{
  mainid = pthread_self();
}
```

具体工作是为了记录目前一开始运行的程序所在的线程id，在之后的操作过程中各个模块需要知道这个具体的线程id是哪一个，从而可以在线程之间进行通信和交换数据，验证线程id的函数为 `BLI_thread_is_main()` 在仓库里有几百处调用，主要分为三类：

- **断言和约束校验（最常见）** ​：要求该函数只能在主线程调用，例如：
`wm_window.cc、wm_surface.cc、wm_jobs.cc:552（wm_job_end should only be called from the main thread） preview_image.cc、icons.cc、blenfont/blf.cc、gpu_context.cc` 这些地方写 `BLI_assert(BLI_thread_is_main())`；调试构建中一旦工作线程误调就会立刻报错。
- **为工作线程走不同路径** ： `blenkernel/intern/icons.cc:533`：非主线程删除 icon 时，不能直接操作全局 icon 表，而是放入延迟删除队列；主线程之后再真正释放。 `python/intern/bpy_interface.cc:114：BPY_context_update()` 开头遇到 `!BLI_thread_is_main()` 直接 `return`，避免在渲染线程中改 `bContext` 造成 `race`（注释原话：“`it can cause a race condition on C->data.recursion”`）。 `wm_files.cc:2260`：只有主线程才有有效的 CTX、screen，才能现场渲染缩略图预览。
- **区分 GPU/渲染上下文的使用方式** ：`gpu_context.cc:679` 要求主线程，而 775/789 反过来要求 `!BLI_thread_is_main()`，因为后台线程会用专用的离屏 `context`，不能碰主线程的 UI GL context。

这些子系统几乎都没有用锁保护：UI 列表、GPU 上下文、Python 解释器状态、图标缓存、bContext 等全局状态主要由主线程独占，没有加锁。设计原则是“这些状态只由主线程访问”；`BLI_thread_is_main() `就是运行时的低成本判定手段，用来 assert 或分流。


### 5. blender自制类型注册

blender自己写了一套类型，例如，`bool`、`float/float2/float3/float4/float4x4`等等。blender中创建了一个容器为 `TypedBuffer<CPPType>` 。这个容器存储了注册过的blender中的类型。这个 `TypedBuffer` 类可以理解为一种单纯用于存储的容器类型，其不管任何对象的生命周期，不管构造、析构等等管理，blender使用这个容器来完成小缓冲区优化、哈希表槽位存储。

其中有一个关键函数如下定义所示：

```cpp
namespace detail {
template<typename T, CPPTypeFlags FLAGS> inline void register_cpp_type(const StringRef type_name)
{
  /* Check that it was not registered before already. */
  BLI_assert(!is_cpp_type_registered<T>);
  is_cpp_type_registered<T> = true;
  static CPPType *cpp_type = new (detail::cpp_type_impl<T>.ptr())
      CPPType(TypeTag<T>(), TypeForValue<CPPTypeFlags, FLAGS>(), type_name);

  /* Call destructor on exit. */
  struct CPPTypeDestructor {
    ~CPPTypeDestructor()
    {
      std::destroy_at(cpp_type);
    }
  };
  static CPPTypeDestructor cpp_type_destructor;
}
}
```

这个函数中最关键的定义就是 `cpp_type` 这个变量。该变量使用 placement new 指定了存储地址为 `detail::cpp_type_impl<T>` 的地址。该函数的定义为

```cpp
template<typename T> inline TypedBuffer<CPPType> cpp_type_impl{};
```

可以看到，其实就是TypedBuffer这个类的位置。那为什么不用最省事的方式，直接写成 CPPType cpp_type_impl; 呢？这里有几个必须满足的条件：

- **CPPType 的构造函数是模板**：`CPPType(TypeTag<T>, TypeForValue<CPPTypeFlags, Flags>, StringRef)`。只有拿到编译期的 `T` 和 `Flags`，才能填出 `sizeof(T)`、`alignof(T)` 以及 `default_construct_cb<T>` 这些函数指针。因此每种类型的说明书必须由模板现场生成，不能只写一个普通默认构造。
- **每类型恰好一份，且只能构造一次**：它就是“`CPPType` 的地址就是类型身份”（`operator==` 只比较指针）。如果用 `new CPPType(...)` 放堆上也可以，但就得有人 delete，还要处理指针表、退出顺序、重复注册；用每类型静态变量 + `inline` 合并，最省心。
- **不能在 main 之前乱构造**：全局对象的构造顺序跨 `.cpp` 是不确定的（`static initialization order fiasco`），而 `CPPType` 构造时还要引用别的类型的 `CPPType*`（`base_type/generic_type`，所以才有 `get_pre_register`）。所以它把构造时机统一挪到 `main`早期 `BKE_cpp_types_init()` 里、单线程状态下显式注册，顺序完全可控。
- **存储只做“对齐的地皮”，构造由注册去做**：这就是 `TypedBuffer<CPPType>` + placement new 的意义——`TypedBuffer` 只有对齐好的零值字节（可以常量初始化、进 __DATA、无构造无析构开销），真正的 `CPPType` 对象在注册时原地构造，退出时 `destroy_at`。这样既得到“静态存储期 + 地址稳定”，又得到“构造时机可控 + 只构造一次”。

我认为最关键的原因应该就是后面两个点，这是因为在复杂的程序环境中构造顺序最好是进行统一的操作，从而能够得到顺畅和正确的编译过程。C++标准库中部分类型也是这么做的，例如`function`，以及一些容器的SBO，用了「内联对齐字节+容量为0时不用+吵了就搬到堆去」这样一个流程。


### 6. Render Engines Texture and RNG Initiation

`RNG` 的全称叫做 Random Number Generator，即是一个随机数生成器，准确地说是一个伪随机数生成器。计算机本身是确定的：同样的输入永远得到同样的输出。所以软件里说的随机，其实是伪随机，即一套数学公式生成一串看起来杂乱无章、分布均匀、统计上很像随机的数字。它有两个关键概念：

- **种子（seed）** ​：一个起点数字。同一个种子必然生成同一串序列；换个种子，序列就变了。
- **状态（state）** ​：发生器内部记着“当前算到哪了”。Blender 的 `RandomNumberGenerator`就是一个 8 字节的 `uint64_t x_`：

在Blender中，`RNG` 的作用主要是生成随机的噪声纹理生成，以及一些路径追踪渲染中随机取某一个方向上的光线上的蒙特卡洛积分。并且，Blender基本上为每一个线程都提供了 `RNG` 的访问和修改。如果说使用一个随机数然后使用锁来进行控制的话，那么其热循环中的开销会很大：

```cpp
RNG_THREAD_ARRAY *rngarr = MEM_new<RNG_THREAD_ARRAY>("random_array");
```

具体是如何设置随机数如下段代码所示：

```cpp
RNG_THREAD_ARRAY *BLI_rng_threaded_new() {
  uint i;
  RNG_THREAD_ARRAY *rngarr = MEM_new<RNG_THREAD_ARRAY>("random_array");

  for (i = 0; i < BLENDER_MAX_THREADS; i++)
    BLI_rng_srandom(&rngarr->rng_tab[i], uint(clock()));

  return rngarr;
}

void BLI_rng_srandom(RNG *rng, uint seed) {
  rng->rng.seed_random(seed);
}

void RandomNumberGenerator::seed_random(uint32_t seed) {
  this->seed(seed + hash[seed & 255]);
  seed = this->get_uint32();
  this->seed(seed + hash[seed & 255]);
  seed = this->get_uint32();
  this->seed(seed + hash[seed & 255]);
}

/**
  * Set the seed for future random numbers.
*/
void seed(uint32_t seed) {
  constexpr uint64_t lowseed = 0x330E;
  x_ = (uint64_t(seed) << 16) | lowseed;
}
```

`this->get_uint32()` 是把相邻结果之差对 `2^31` 取模，几乎都是常数 `0x6f767336`（只差最低位的进位）——因为 `X_1(s)` 是关于 `s` 的仿射函数。后果是：如果调用者传 `seed=0,1,2,...`（帧号、循环变量、物体编号、几何节点 ID 都是这种小整数），前几个随机数会呈近似等差数列而不是彼此独立，立刻就能看出规律或条纹。`seed_random` 正是解决这一点：

- `seed + hash[seed & 255]`：按低 8 位查表加偏移，把原本的线性关系打乱成非线性的；
- `get_uint32()`：做一次 LCG 乘法加常数并取高位，让 32 位种子的每一位扩散到整个 48 位状态；
- 重复三轮：让“种子变化 1 → 初始状态、前几个输出全都大变”，即爱好者所谓的 avalanche（雪崩）效果。


### 7. `void WM_init_splash_on_startup(bContext *C)`

Splash就是一打开blender之后弹出来的提示窗口，这个窗口可以让用户选择是新建文件还是选择打开之前打开过的文件。但是一般来讲，Splash作为欢迎窗口就是说明在上一次关闭Blender之前没有打开或者保存过一个文件。函数本身是很简单的逻辑，比较关键的函数是 `void WM_init_splash(bContext *C)`，其定义如下所示：

```cpp
void WM_init_splash(bContext *C)
{
  wmWindowManager *wm = CTX_wm_manager(C);
  /* NOTE(@ideasman42): this should practically never happen. */
  if (wm->windows.is_empty()) [[unlikely]] {
    return;
  }

  wmWindow *prevwin = CTX_wm_window(C);
  CTX_wm_window_set(C, wm->windows.first());
  WM_operator_name_call(C, "WM_OT_splash", wm::OpCallContext::InvokeDefault, nullptr, nullptr);
  CTX_wm_window_set(C, prevwin);
}
```

其功能就是将这个 `window` 添加到 `bContext` 中的一个位置上。这样在进行绘制的时候就可以将这个部分进行统一的绘制。这个函数中没有任何的关于GPU绘制的部分，只有将splash模块放进上下文的操作。


### 8. WM_main

`WM_main` 函数是整个程序最关键的主循环，整个程序的所有功能基本上从这个程序中执行和完成。具体这个函数中的内容放在别的文件中解释和记录，其函数定义如下所示：

```cpp
void WM_main(bContext *C)
{
  PRF_scope(ProfileCategory::Core);
  /* Single refresh before handling events.
   * This ensures we don't run operators before the depsgraph has been evaluated. */
  wm_event_do_refresh_wm_and_depsgraph(C);

  while (true) {

    /* Get events from ghost, handle window events, add to window queues. */
    wm_window_events_process(C);

    /* Per window, all events to the window, screen, area and region handlers. */
    wm_event_do_handlers(C);

    /* Events have left notes about changes, we handle and cache it. */
    wm_event_do_notifiers(C);

    /* Execute cached changes draw. */
    wm_draw_update(C);

    PRF_frame_mark;
  }
}
```
