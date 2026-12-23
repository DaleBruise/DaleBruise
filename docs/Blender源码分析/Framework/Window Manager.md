## wm.cc 


### 1. void WM_main(bContext *C)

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
