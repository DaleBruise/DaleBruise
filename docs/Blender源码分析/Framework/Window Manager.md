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

### 3. void wm_window_events_process(const bContext *C)

此函数把这一轮能拿到的东西集中收进来，变成 `wmEvent` 放进窗口的事件队列。它不处理事件、也不画图，只负责将所有事件统计起来。

