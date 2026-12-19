## creator.cc 

###  int main()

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

### main_callback_setup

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
