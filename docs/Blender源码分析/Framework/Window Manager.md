## Window Manager Main Function


### 1. `void WM_main(bContext *C)`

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


### 2. Depsgraph

`Depsgraph` 的全称为 *Dependency graph*，由于blender中的很多操作是需要进行实时计算和同步的。例如一个模型在运动的时候，有以下事情在“同时”进行计算：1. 运动时的操作输入；2. 模型发生变化时的三角形形片的光线拓扑情况；3. 模型发生变化后后续的一些条件判断和运行逻辑等等。而这些事情可以很明显地看出是按照一定的顺序执行，所以blender中使用 `Depsgraph` 是一个非常好的决策。同时对于我这种初次学习 `Depsgraph` 的同学来讲，这个图肯定是要使用有向图来描述这种拓扑关系。

`Depsgraph` 的结构模型为：三层 **Node** + 有向边，我们先按照这个大致的结构，从三层节点来看。

#### 三层节点

`Depsgraph` 中的三个主要节点都继承了一个基本节点 `Node`，在这个结构体中定义了一些节点的层级和类型，主要介绍一下层级：


```cpp
enum class NodeClass {
  /* Types generally unassociated with user-visible entities,
   * but needed for graph functioning. */
  GENERIC = 0,
  /* [Outer Node] An "aspect" of evaluating/updating an ID-Block, requiring
   * certain types of evaluation behavior. */
  COMPONENT = 1,
  /* [Inner Node] A glorified function-pointer/callback for scheduling up
   * evaluation operations for components, subject to relationship
   * requirements. */
  OPERATION = 2,
};

/* All nodes in Depsgraph are descended from this. */
struct Node {
  /* Helper class for static typeinfo in subclasses. */
  struct TypeInfo {
    TypeInfo(NodeType type, const char *type_name, int id_recalc_tag = 0);
    NodeType type;
    const char *type_name;
    int id_recalc_tag;
  };
  struct Stats {
    Stats();
    /* Reset all the counters. Including all stats needed for average
     * evaluation time calculation. */
    void reset();
    /* Reset counters needed for the current graph evaluation, does not
     * touch averaging accumulators. */
    void reset_current();
    /* Time spent on this node during current graph evaluation. */
    double current_time;
  };
  /* Relationships between nodes
   * The reason why all depsgraph nodes are descended from this type (apart
   * from basic serialization benefits - from the typeinfo) is that we can
   * have relationships between these nodes. */
  using Relations = Vector<Relation *>;

  /* Identifier to differentiate multiple nodes of the same type, can be an empty string. For bones
   * this matches the bone name. */
  std::string name;
  NodeType type;      /* Structural type of node. */
  Relations inlinks;  /* Nodes which this one depends on. */
  Relations outlinks; /* Nodes which depend on this one. */
  Stats stats;        /* Evaluation statistics. */

  /* Generic tags for traversal algorithms and such.
   *
   * Actual meaning of values depends on a specific area. Every area is to
   * clean this before use. */
  int custom_flags;

  /* Methods. */
  Node();
  virtual ~Node();

  /** Generic identifier for Depsgraph Nodes. */
  virtual std::string identifier() const;

  virtual void init(const ID * /*id*/, const char * /*subdata*/) {}

  virtual void tag_update(Depsgraph * /*graph*/, eUpdateSource /*source*/) {}

  virtual OperationNode *get_entry_operation() { return nullptr; }
  virtual OperationNode *get_exit_operation() { return nullptr; }

  virtual NodeClass get_class() const;

  MEM_CXX_CLASS_ALLOC_FUNCS("Node");
};
```

上面`enum`中保存了节点的三层结构，即将所有节点的类型分成了三类，这三类使用三个不同的结构体来保存：`IDNode` `OperationNode` `ComponentNode` 。

- `IDNode`：代表一个数据块（Object、Mesh、Scene、Material…）。
- `ComponentNode`：一个 ID 的某个“方面”。
- `OperationNode`：组件的内部节点，构造时绑定一个回调，并标识“是什么操作”。


#### 边（Relation）：方向和语义

`Relation` 的结构很简单，重要的就是从哪个节点到哪一个节点。并且边可以表明任何层级之间的节点。其定义如下所示：

```cpp
/* B depends on A (A -> B) */
struct Relation {
  Relation(Node *from, Node *to, const char *description) : from(from), to(to), name(description) {}

  void unlink();

  /* the nodes in the relationship (since this is shared between the nodes) */
  Node *from; /* A */
  Node *to;   /* B */

  /* relationship attributes */
  const char *name; /* label for debugging */
  int flag = 0;     /* Bitmask of RelationFlag. */
};
```

#### 时间源

`TimeSourceNode` 是在创建依赖图 `Depsgraph` 时创建的唯一时间根节点，改帧、播放动画时所有“随时间变化”的节点都通过它被标记。

```cpp
Depsgraph::Depsgraph(Main *bmain, Scene *scene, ViewLayer *view_layer, eEvaluationMode mode)
    : time_source(nullptr),
      has_animated_visibility(false),
      need_update_relations(true),
      need_update_nodes_visibility(true),
      need_tag_id_on_graph_visibility_update(true),
      need_tag_id_on_graph_visibility_time_update(false),
      bmain(bmain),
      scene(scene),
      view_layer(view_layer),
      mode(mode),
      frame(BKE_scene_frame_get(scene)),
      ctime(BKE_scene_ctime_get(scene)),
      scene_cow(nullptr),
      is_active(false),
      use_visibility_optimization(true),
      is_evaluating(false),
      is_render_pipeline_depsgraph(false),
      use_editors_update(false),
      physics_relations_effector(nullptr),
      update_count(0),
      sync_writeback(DEG_EVALUATE_SYNC_WRITEBACK_NO)
{
  BLI_spin_init(&lock);
  memset(id_type_updated, 0, sizeof(id_type_updated));
  memset(id_type_updated_backup, 0, sizeof(id_type_updated_backup));
  memset(id_type_exist, 0, sizeof(id_type_exist));
  memset(physics_relations_collision, 0, sizeof(physics_relations_collision));

  dynamic_override_ctx_ = std::make_shared<bke::dynoverride::DepsgraphCtx>(scene, view_layer);

  add_time_source();
}
```

#### 图的形态：允许环的 DAG

依赖关系在语义上应无环，但 Blender 允许用户构造“看起来有环”的关系（例如两个骨骼彼此跟随、两个物体互相约束）。因此：

- 建图末尾调用 `deg_graph_detect_cycles()`（`intern/builder/deg_builder_cycle.cc`）找出环并标记环边；
- 被标为环的边不参与“等待上游完成”的计数（`schedule_children` 中仅对非 CYCLIC 边递减 `num_links_pending`），从而保证求值能继续；
- 可选地做传递约简（`deg_graph_transitive_reduction`）删掉可由其他边推出的冗余边，但默认不启用，仅在 `G.debug_value == 799` 时执行（`pipeline.cc:167-169`）。

##### To be Continued...


### 3. `void wm_window_events_process(const bContext *C)`

此函数把这一轮能拿到的东西集中收进来，变成 `wmEvent` 放进窗口的事件队列。它不处理事件、也不画图，只负责将所有事件统计起来。

blender通过使用 `GHOST_ISystem` 抽象平台层来和操作系统要事件。然后查看后台运行的线程任务，通过使用 `wm_jobs_handle_finished(C)` 收割后台任务。`wm.jobs` 是 `WM` 管理的线程化后台任务（打开/保存 `.blend`、渲染、导入导出、大文件读取等，见 `wm_jobs.cc:777`）。它们在工作线程跑，主线程不能在那里碰 UI。这里每轮检查：已完成的任务调用其 end 回调、释放数据、必要时重新启动或移除，并补发 `NC_WM | ND_JOB` 等 notifier。这样后台任务结束时界面能及时刷新，而不用另开线程碰 UI。

还有一些比较关键的函数例如：`GPU_render_begin()`，`GPU_render_end()`这两个函数就是用来将这一段中产生的临时图形对象得到释放。具体来讲，对于MacOS的Metal来说，主要就是在每一次render之前也就是需要使用GPU资源之前，进行一次边界声明：使用一个线程局部的嵌套深度计数器，一开始的时候，必须要分配资源，从而才能在这个线程中再次开辟空间去使用。然后就通过这些手动释放GPU资源完成图形资源的释放。


### 4. `void wm_event_do_handlers(bContext *C)`

##### To be Continued...


### 5. `wm_draw_update(bContext *C)`

当我们完成对于整个程序事件的扫描和修改后，就需要在图形层面进行的修改和处理进行渲染，无论是软件界面上的，还是说实际图形、模型渲染上的，都需要在这个函数上进行修改和操作。

首先是要打开GPU的锁，在对buffer进行处理的过程中，就不能允许GPU写入数据了，同样的，也有一些GPU的上下文也不能进行修改，而且也是为了不影响Depsgraph的正常运作。然后打开GPU的资源池，并为其配置一个新的空间。

#### 1️⃣ `GPU_shader_compiler_reset_frame_pipeline_tracking()`

首先我们要查看画面中是否有动画在进行播放，或者说是有用户在拖动播放条进行逐帧浏览。如果有，就要执行着色，该函数就是进充值按需编译的管线计数，让 `bpy.app.is_job_running("SHADER_COMPILATION")` 能够反映上一帧上在编译上使用的资源情况。

#### 2️⃣ `wm_window_clear_drawable(wm)`

其次，强制每一帧至少激活一次GPU的上下文，保证默认的framebuffer指向最新的backbuffer，这是MacOS中的Metal的强制要求。



##### To be Continued...
