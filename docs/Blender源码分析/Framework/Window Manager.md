## Window Manager Main Function


### 1. void WM_main(bContext *C)

接着上一个部分，我们再次从`WM_main`函数来将具体在程序运行过程中发生了什么，其定义我们再放出来：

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

可以看到程序由死循环中的五个函数来定义，我们从`wm_event_do_refresh_wm_and_depsgraph`来开始。


### 2. void wm_event_do_refresh_wm_and_depsgraph(bContext *C)

