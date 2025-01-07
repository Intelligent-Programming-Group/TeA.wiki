TeA是一个结合 **程序分析前端模块** 、 **静态分析模块** 、 **插桩测试模块** 、 **概率推断模块** 的程序分析框架。

整体架构借鉴Chord，但使用Java 17以上属性重写了一遍；

基于gradle组织代码并构建

与Chord不同的是，TeA每个组件都是一个grpc server，互相之间通过grpc通信来进行交互，从而使得组件实现可以松耦合实现（例如，tea-llvm-codemanager就是用C++写的）

每个grpc server实例有两组接口
* 第一组接口传递组件的描述信息（输入的domains和relations/输出的domains和relations）
* 第二组接口则为组件工作的内容（输入domains和relatiosn的实例，进行分析并产生新的domains和relations）

主要组件：
1. tea-core: 框架核心，使用类似chord的调度系统，基于grpc机制读取各个模块的信息，并将模块串联为workflow；
1. tea-llvm-codemanager: C/C++程序分析前段，给定ir文件，解析为domains/relations
  a) 使用llvm作为分析前端，解析ir文件（需要事先使用[wllvm](https://github.com/travitch/whole-program-llvm)将c/c++项目编译为单个llvm-ir文件;
  b) 提取出ir代码的（几乎）所有信息，分为若干domains和relations;
  c) 同时，还会保存domain到ir数据结构的映射关系，可以实现基于relation tuple的插桩；
  d) 插桩之后，还会调用命令行进行编译和执行（基于Makefile控制）
1. tea-absdomain:  抽象域构造模块，输入已知的domains和relations，输出新的domains和relations
  a) 包含若干个不同的分析，通过java代码构造
  b) 每个分析都是通过一个`AbstractAnalysis`抽象类的子类来实现
  c) 子类分为`domPhase`和`relPhase`，先通过domPhase构造新的domains，再通过relPhase构造新的relations，这么设计的原因是：早期设计基于BDDBDDB存储relations，必须先知道domains大小才能构造relation数据结构）
  d) tea-core通过annotations机制获取分析信息，并且通过反射来控制分析执行（初始化/读取输入/domPhase/relPhase/dump输出），但出于内存占用优化的考虑，具体的读入和写出是手动控制的（参考已经实现的分析，如IntervalGenerator等
1. tea-jsouffle: datalog模块，根据souffle代码产生分析实例
  a) 构建jdk时会将souffle (.dl文件) 代码编译为.so文件，在通过swig来加载souffle运行时并加载.so
  b) 框架将souffle分析封装为AbstractAnalysis，同样输入dom/rel，分析并输出dom/rel。不过由于souffle不会产生新的domain，所以domPhase实际上为空
  c) 不仅会进行分析，还会实现provenance（带`_wP`后缀的.so文件），基于Date-of-birth生成provenance
1，tea-jlibdai: 概率推断模块
  a) 通过swig加载libdai库，基于loopyBP进行概率推断
  b) 不是独立模块，是tea-core在基于provenance构造出贝叶斯网后直接调用进行的
1. 其他：tea-commons实现了若干公用的结构体/工具类，被各个模块依赖；tea-clients是一个python组件，对已经启动的tea-core模块发起请求，从而执行一个分析的workflow；ir为一些公用的CFG、Expr类的结构体protobuf定义（实际上没有完全遵循）；proto则为所有模块的rpc接口的定义

> tea-cdt-codemanager为已经弃用的模块