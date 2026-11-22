## 一、Java 基础

### Q001 ★★★ 极高 `==` 和 equals 的区别？

> [!question]- 答案（先默背，再展开）
> **一句话**：`==` 比地址或基本类型值，equals 默认同 `==`，但 String/包装类/集合重写成比内容。
>
> **骨架**
>
> 1. `==`：基本类型比数值，引用类型比是否同一对象
> 2. equals：Object 原始实现就是 this `==` obj
> 3. 重写后按业务字段比较内容
> 4. 判「同一对象」用 `==`，判「值相等」用 equals
> 5. 常量写前面：`"abc".equals(s)` 防 NPE
>
> **细节**
>
> - `==`：基本类型比数值，引用类型比是否指向同一个对象
> - equals：Object 里的原始实现就是 this `==` obj；重写后按业务字段比较内容
> - 实操原则：判断「是不是同一个对象」用 `==`，判断「值是否相等」用 equals；字符串常量建议反过来写 `"abc".equals(s)` 避免 NPE
> - 两者不等价的地方：两个 `new String("abc")` 用 `==` 是 false，用 equals 是 true
> - 和 hashCode 的关系见下一题，面试官几乎必然连着追问
>
> **口诀**：`==` 看地址，equals 看内容；基本类型只认 `==`。

#### 追问：为什么 equals 相等的对象 hashCode 必须相等？

哈希容器（HashMap/HashSet）先按 hashCode 定位桶、再按 equals 桶内找；哈希不同就落不同桶，get 找不到。反向允许：哈希冲突退化成链表。

### Q002 ★★★ 高 hashCode 与 equals 的约定是什么？只重写一个会怎样？

> [!question]- 答案（先默背，再展开）
> **一句话**：equals 相等则 hashCode 必须相等，故两者必须一起重写；只重写一个会让哈希容器行为错乱。
>
> **骨架**
>
> 1. 三条契约：自反、对称、传递
> 2. equals 相等 → hashCode 相等（必要不充分）
> 3. 只重写 equals：哈希不同落不同桶，get 取不出
> 4. 只重写 hashCode：默认 equals 比地址，容器里逻辑重复
> 5. 生成：IDE / Lombok `@EqualsAndHashCode` / record
> 6. 字段：参与 equals 的必须参与 hashCode，可变字段别参与
>
> **细节**
>
> - 三条契约：自反、对称、传递；equals 相等 → hashCode 相等（必要不充分）
> - 只重写 equals 的后果：两个「相等」对象哈希值不同，落进不同桶，HashSet.add 加得进去、HashMap.get 取不出来
> - 只重写 hashCode 的后果：哈希碰撞时用默认 equals（地址比较）判不相等，容器里出现「逻辑重复」的元素
> - 正确做法：用 IDE / Lombok `@EqualsAndHashCode` 生成，或记录类（record）自动生成
> - 字段选择上，参与 equals 的字段必须参与 hashCode；可变字段不要参与，否则对象入集合后哈希变了就找不回
>
> **口诀**：equals 相等 → hash 相等；hash 相等 ⇏ equals 相等（这叫哈希冲突）。

#### 追问：HashMap 里 key 是可变对象会怎样？

入表时按当时哈希定桶；之后改了参与哈希的字段，get 用新哈希去别的桶找，原值就丢（内存泄漏）。key 要用不可变对象，如 String、Integer。

### Q003 ★★★ 极高 String 为什么设计成不可变？

> [!question]- 答案（先默背，再展开）
> **一句话**：为了线程安全、可安全共享、哈希值可缓存、支撑字符串常量池，让 String 能像常量一样到处传递而无需拷贝。
>
> **骨架**
>
> 1. 实现：String 类 final，char[]（JDK 9 起 byte[] + coder）也 final 且不外露
> 2. 线程安全：状态不可变，多线程读无竞态
> 3. 哈希缓存：hash 首次算后缓存，最理想的 HashMap key
> 4. 常量池：字面量复用同一实例，`"a"+"b"` 编译期折叠
> 5. 安全：类加载、网络地址、连接串传入后不会被篡改
>
> **细节**
>
> - 实现手段：String 类 final，内部 char[]（JDK 9 起改为 byte[] + coder 压缩存储）也是 final 且不对外暴露
> - 线程安全：状态不可变，多线程读无竞态，天然的 immutable 对象
> - 哈希缓存：hash 字段第一次计算后缓存，使 String 成为 HashMap 最理想的 key
> - 常量池：字面量可以复用同一份实例，`"a"+"b"` 编译期即可折叠
> - 安全性：类加载、网络地址、数据库连接串等作为 String 传入后不会被中途篡改
>
> **口诀**：安全（线程/共享）+ 哈希可缓存 + 常量池复用 + 防篡改。

#### 追问：JDK 9 为什么把 char[] 换成 byte[]？

拉丁字符用 Latin-1 一字节即可，char[] 固定 2 字节浪费；byte[] + coder 让纯英文/数字字符串内存减半，中文仍 UTF-16。

### Q004 ★★★ 极高 String、StringBuilder、StringBuffer 怎么选？

> [!question]- 答案（先默背，再展开）
> **一句话**：少量拼接用 String，单线程大量拼接用 StringBuilder，多线程共享缓冲区才用 StringBuffer。
>
> **骨架**
>
> 1. String 不可变，每次拼接产生新对象
> 2. StringBuilder 可变、线程不安全、最快
> 3. StringBuffer 可变、synchronized 安全、性能中等
> 4. 循环里 `s += i` 是 O(n²) 的对象分配
> 5. 预判容量：`new StringBuilder(64)` 减少扩容拷贝
>
> **细节**
>
> | 类型 | 可变性 | 线程安全 | 性能 | 典型场景 |
> | --- | --- | --- | --- | --- |
> | String | 不可变 | 安全（因不可变） | 每次拼接产生新对象 | 常量、少量拼接、Map key |
> | StringBuilder | 可变 | 不安全 | 最快 | 循环内拼接、SQL 拼装 |
> | StringBuffer | 可变 | 安全（synchronized） | 中等 | 极少，老代码 |
>
> - 为什么循环里 `s += i` 危险：每次生成新 String，JDK 8 编译成 StringBuilder + toString，JDK 9+ 用 invokedynamic 的 StringConcatFactory，但循环内仍是 O(n²) 对象分配
> - 容量预判：`new StringBuilder(64)` 能减少扩容拷贝，扩容是 `(旧容量 << 1) + 2`
>
> **口诀**：不可变靠 String，单线程靠 Builder，多线程才 Buffer。

#### 追问："a" + "b" + "c" 编译期发生了什么？

常量折叠：javac 编译期算成「abc」一个字面量放进常量池，运行时零拼接开销；只有含变量的拼接才走 StringBuilder。

### Q005 ★★★ 高 Java 8 / 17 / 21 各有哪些值得说的新特性？

> [!question]- 答案（先默背，再展开）
> **一句话**：8 函数式（Lambda/Stream/Optional），17 密封类 + record，21 虚拟线程 + 分代 ZGC。
>
> **骨架**
>
> 1. Java 8：Stream 惰性求值 + 短路，Optional 治 NPE
> 2. Java 8 其余：新日期 API、接口默认方法、CompletableFuture
> 3. Java 11：var、HttpClient、`String.strip/isBlank`
> 4. Java 17：sealed、record、instanceof 模式匹配、文本块、ZGC 转正
> 5. Java 21：虚拟线程由 JVM 调度到少量载体线程
> 6. Java 21 其余：switch 模式匹配、record 模式、分代 ZGC、顺序集合
> 7. 面试口径：讲项目用 21 + 虚拟线程的适用边界
>
> **细节**
>
> - Java 8：最重要的分水岭。Stream 惰性求值 + 短路、Optional 治 NPE、LocalDate/LocalDateTime 替换 Date、CompletableFuture
> - Java 11：var（局部变量类型推断）、HttpClient、`String.strip/isBlank`
> - Java 17（LTS）：sealed interface 限制继承者；record 自动生成构造器/equals/hashCode/toString；instanceof 模式匹配省去强转；文本块 `"""`
> - Java 21（LTS）：虚拟线程（`Thread.ofVirtual()`，由 JVM 调度到少量载体线程，阻塞时自动让出，极大提升 IO 密集型吞吐）；switch 模式匹配；分代 ZGC；SequencedCollection 统一首尾操作
> - 面试口径：说自己项目用 Java 21 并讲虚拟线程的适用边界（见并发篇）
>
> **口诀**：8 函数式，17 密封 + record，21 虚拟线程。

#### 追问：record 和 Lombok 的 @Data 有什么区别？

record 是语言级 final 类，自动生成全参构造、访问器（`x()` 而非 `getX()`）与 equals/hashCode/toString，可作 DTO；Lombok 是注解处理器，生成可继承、可变、有 setter 的类，污染 IDE/构建。

## 二、集合框架

### Q006 ★★★ 极高 ArrayList 和 LinkedList 怎么选？

> [!question]- 答案（先默背，再展开）
> **一句话**：ArrayList 查 O(1)、中间增删贵；LinkedList 头尾 O(1)、查慢；实际默认用 ArrayList。
>
> **骨架**
>
> 1. ArrayList：`Object[] elementData`，内存连续、CPU 缓存友好
> 2. LinkedList：`Node{item, prev, next}`，多两指针、缓存不友好
> 3. 插入 O(1) 的前提是先 O(n) 找到位置
> 4. 只有 ListIterator 遍历中频繁增删才选 LinkedList
> 5. 内存：每元素多约 24 字节，1 万个多占约 240KB
> 6. FIFO 队列用 ArrayDeque，比 LinkedList 快
>
> **细节**
>
> - ArrayList：`Object[] elementData`，内存连续，CPU 缓存友好，`get(i)` 直接下标寻址
> - LinkedList：`Node{item, prev, next}`，每个节点额外两个指针，内存不连续，缓存不友好
> - 插入删除的真相：LinkedList 虽然插入是 O(1)，但先要 O(n) 找到位置；而 ArrayList 的 `add(e)` 尾部追加均摊也是 O(1)。所以只有「用 ListIterator 在遍历中频繁增删」LinkedList 才有优势
> - 内存：LinkedList 每个元素多 24 字节左右的节点开销，1 万个元素多占约 240KB
> - 队列场景：需要 FIFO 用 ArrayDeque，比 LinkedList 更快（也是 JDK 推荐）
>
> **口诀**：查多用 Array，头尾增删用 ArrayDeque，LinkedList 基本只是面试题。

#### 追问：ArrayList 线程安全吗？怎么变成线程安全？

不安全，多线程 add 会丢数据或数组越界（ArrayIndexOutOfBoundsException）。用 Collections.synchronizedList（全表锁）、CopyOnWriteArrayList（读多写少）或 java.util.concurrent 的队列。

### Q007 ★★★ 极高 ArrayList 的扩容机制？

> [!question]- 答案（先默背，再展开）
> **一句话**：默认懒加载 10，满了按 1.5 倍扩容，用 `Arrays.copyOf` 拷贝到新数组，删除不缩容。
>
> **骨架**
>
> 1. 触发点：`size + 1 > elementData.length` 时调 `grow()`
> 2. 1.5 倍是空间与拷贝次数的折中（HashMap 是 2 倍，因容量要 2 的幂）
> 3. 均摊：追加 n 个总拷贝约 2n，均摊 O(1)
> 4. 优化：`new ArrayList<>(expectedSize)` 避免多次扩容
> 5. 删除不缩容，要缩容手动 `trimToSize()`
>
> **细节**
>
> - 默认初始容量 10（第一次 add 时才分配，无参构造是懒加载空数组），扩容为原容量的 1.5 倍（`oldCapacity + (oldCapacity >> 1)`），通过 `Arrays.copyOf` 拷贝到新数组
> - 触发点：`size + 1 > elementData.length` 时调用 `grow()`
> - 1.5 倍是空间与拷贝次数的折中：太小频繁拷贝，太大浪费内存（对比 HashMap 的 2 倍，因为哈希表容量要求 2 的幂）
> - 均摊复杂度：追加 n 个元素总拷贝量约 2n，均摊 O(1)
> - 优化：已知大小时 `new ArrayList<>(expectedSize)` 避免多次扩容
> - 删除元素不会缩容（remove 只把后面元素前移、末尾置 null），需要缩容手动调 `trimToSize()`
>
> **口诀**：懒加载 10，扩容 1.5 倍，拷贝 Arrays.copyOf，删除不缩容。

#### 追问：ArrayList.remove() 在 for 循环里会有什么问题？

用 `for (int i...)` 正序删除会漏删（元素前移、i 又自增）。改倒序遍历、`Iterator.remove()` 或 `removeIf`；增强 for 会抛 ConcurrentModificationException（fail-fast）。

### Q008 ★★★ 极高 HashMap 1.8 的底层结构是什么？

> [!question]- 答案（先默背，再展开）
> **一句话**：数组 + 链表 + 红黑树：链长 ≥ 8 且容量 ≥ 64 树化，树节点 ≤ 6 退化回链表。
>
> **骨架**
>
> 1. 数组：`Node<K,V>[] table`，长度始终是 2 的幂，默认 16
> 2. 链表：Node 带 hash、key、value、next
> 3. 红黑树：查找 O(n) 降到 O(log n)，防哈希碰撞攻击
> 4. 阈值 8：泊松分布下链长到 8 的概率约 0.00000006
> 5. 退化 6 而非 7：留缓冲，避免 7/8 之间反复抖动
> 6. JDK 7 头插法可成环 → JDK 8 改尾插 + 红黑树
>
> **细节**
>
> - 数组：`Node<K,V>[] table`，长度始终是 2 的幂，默认 16
> - 链表：Node 带 hash、key、value、next
> - 红黑树：TreeNode，查找从 O(n) 降到 O(log n)，防止哈希碰撞攻击（大量 key 落同一桶导致退化）
> - 为什么阈值是 8：泊松分布下，链表长度到 8 的概率约 0.00000006，正常情况几乎不会树化，8 是「防恶意碰撞」与「树化开销」的平衡点
> - 为什么退化阈值是 6 而不是 7：留缓冲，避免在 7/8 之间反复树化与退化抖动
> - JDK 7 与 8 的差异：7 是「数组 + 链表」，头插法，扩容时可能形成环形链表导致 CPU 100%；8 改尾插法并加入红黑树
>
> **口诀**：数组 + 链表 + 红黑树；8 树化，6 退化，64 是前提。

#### 追问：为什么树化还要求数组容量 ≥ 64？

容量小时冲突源于桶太少而非哈希不好，应先扩容分散；`treeifyBin` 里若 `table.length < 64` 会先 `resize()`。

### Q009 ★★★ 极高 HashMap 的 put 流程是怎样的？

> [!question]- 答案（先默背，再展开）
> **一句话**：先扰动哈希定桶，桶空直接放，否则覆盖/树插/尾插，链长 8 树化，size 超阈值扩容。
>
> **骨架**
>
> 1. 扰动：`(h = key.hashCode()) ^ (h >>> 16)`
> 2. 数组为空先 `resize()` 初始化
> 3. 定桶 `(n-1) & hash`，桶空直接放
> 4. 桶不空：hash 相等且 equals 则覆盖 value
> 5. 树节点走红黑树插入，否则链表尾插
> 6. 链长到 8 尝试树化
> 7. `++size > threshold` 则扩容
>
> **细节**
>
> - ① 算 key 的扰动哈希 `(h = key.hashCode()) ^ (h >>> 16)`；② 数组为空先初始化；③ 定位桶 `(n-1) & hash`，桶空则直接放；④ 桶不空则比较哈希与 equals，相等就覆盖 value；⑤ 是树节点走红黑树插入；⑥ 否则遍历链表尾插，链长到 8 尝试树化；⑦ `++size > threshold` 则扩容
> - 索引计算用位运算 `(n-1) & hash` 而不是取模，因为 n 是 2 的幂时两者等价且位运算更快
> - 扰动函数把高 16 位异或到低 16 位，让高位也参与定位，减少碰撞
> - 覆盖判断：hash 相等且 `(k = e.key) == key || key.equals(k)`
> - 允许一个 null key，固定放在下标 0 的桶（hash(null) = 0）
> - 扩容后元素要么留在原位 i，要么移到 i + oldCap（因为容量翻倍，多了一个高位），这是 1.8 扩容高效的关键
>
> **口诀**：扰动 → 取模定桶 → 空放/覆盖/树插/尾插 → 超阈值扩容。

#### 追问：HashMap 的 key 为什么推荐用 String / Integer？

它们不可变且 hashCode 实现良好，String 还缓存哈希。自定义对象作 key 必须重写 equals/hashCode，且入表后字段不再变。

### Q010 ★★★ 高 HashMap 的扩容机制？为什么容量必须是 2 的幂？

> [!question]- 答案（先默背，再展开）
> **一句话**：0.75 负载因子超阈值就翻倍扩容；容量取 2 的幂才能用 `(n-1) & hash` 代替取模。
>
> **骨架**
>
> 1. 阈值 = capacity × loadFactor，默认 16 × 0.75 = 12
> 2. 0.75 折中：太小浪费空间，太大冲突变多、查询变慢
> 3. 1.8 优化：看 `hash & oldCap` 拆低位链/高位链，不 rehash
> 4. `tableSizeFor` 向上取 2 的幂（传 10 得 16）
> 5. 扩容 O(n)，预估容量用 `(expectedSize / 0.75) + 1`
>
> **细节**
>
> - 负载因子 0.75，元素数超过 容量 × 0.75 就扩容为原容量 2 倍，然后把旧数组元素重新分布到新数组
> - 阈值：`threshold = capacity * loadFactor`，默认 16 × 0.75 = 12，第 13 个元素触发扩容
> - 负载因子 0.75 的折中：太小浪费空间，太大冲突变多、查询变慢，0.75 在空间与时间上较平衡（也是泊松分布下较优的值）
> - 1.8 的扩容优化：不再重新计算哈希，而是看 `hash & oldCap` 是否为 0，把链表拆成「低位链」和「高位链」两条，分别挂到 j 和 j + oldCap，避免逐个 rehash
> - 若构造时指定了容量，`tableSizeFor` 会向上取到最近的 2 的幂（如传 10 得到 16）
> - 扩容是 O(n) 操作，频繁扩容很伤性能，预估容量时建议 `(expectedSize / 0.75) + 1`
>
> **口诀**：0.75 触发，翻倍扩容，位运算判高低位，容量 2 的幂。

#### 追问：HashMap 初始容量传 1000 会怎样？

`tableSizeFor(1000)` 得 1024，阈值首次 put 才按 1024 × 0.75 = 768 算；数组仍懒加载。

### Q011 ★★★ 极高 HashMap 为什么线程不安全？会发生什么？

> [!question]- 答案（先默背，再展开）
> **一句话**：无任何同步措施，并发 put 会丢数据、size 不准、JDK 7 成环死循环；并发要用 ConcurrentHashMap。
>
> **骨架**
>
> 1. JDK 7 头插 + 并发扩容 → 环形链表 → get 死循环
> 2. JDK 8 尾插不再成环，但仍丢数据（同桶后写覆盖）
> 3. size 是普通 int 自增，非原子，计数不准
> 4. 扩容时 table 替换与迁移非原子，读到半迁移状态
> 5. 快速失败：迭代器 modCount 校验抛 CME
>
> **细节**
>
> - JDK 7 的头插法 + 并发扩容会形成环形链表，之后 get 死循环，CPU 打满
> - JDK 8 改尾插法后不再有环形链表，但仍会丢数据：两个线程同时往同一个空桶写，后写的覆盖先写的
> - size 是普通 int 自增，非原子，并发下计数不准
> - 扩容时 table 引用替换与元素迁移不是原子的，其他线程可能读到半迁移状态，get 甚至会拿到 null
> - 快速失败：并发修改会让迭代器抛 ConcurrentModificationException（modCount 校验）
>
> **口诀**：7 死循环，8 丢数据，size 不准；并发就用 ConcurrentHashMap。

#### 追问：Collections.synchronizedMap 和 ConcurrentHashMap 有什么区别？

前者是给整个 Map 包一层 synchronized，读写串行、并发度约 1，遍历还要手动同步；后者锁细到桶（1.8 是 CAS + 桶头节点 synchronized），读靠 volatile 基本无锁。

### Q012 ★★★ 极高 ConcurrentHashMap 1.8 是怎么实现线程安全的？

> [!question]- 答案（先默背，再展开）
> **一句话**：CAS + synchronized：空桶 CAS 写，非空只锁桶头，table 用 volatile，size 分段累加。
>
> **骨架**
>
> 1. 1.7 是 Segment 分段锁（默认 16 段），1.8 去掉 Segment
> 2. 读：get 不加锁，volatile 读 table 与 Node.val
> 3. 写：CAS 抢空桶，非空 `synchronized (f)` 锁桶首
> 4. 扩容：ForwardingNode 标记 + `helpTransfer` 多线程协助
> 5. 迭代器弱一致：不抛 CME，但不保证最新数据
> 6. 不允许 null key / null value
>
> **细节**
>
> - 与 1.7 的差别：1.7 是 Segment 分段锁（默认 16 段，锁的是段），1.8 去掉了 Segment，锁粒度更细，并且引入红黑树
> - 读操作：get 不加锁，靠 volatile 读 table 与 Node.val 保证可见
> - 写操作：put 先 CAS 抢占空桶；非空则 `synchronized (f)` 锁桶首节点，再按链表/红黑树插入
> - 扩容：支持多线程协助扩容（ForwardingNode 标记已迁移的桶，helpTransfer），迁移时每个线程领一段
> - 弱一致性迭代器：遍历时不抛 ConcurrentModificationException，但不保证看到最新数据
> - 不允许 null key / null value（无法区分「不存在」和「值为 null」，且并发下会歧义）
>
> **口诀**：空桶 CAS，非空锁桶头，size 用 CounterCell，扩容可协作。

#### 追问：为什么 ConcurrentHashMap 不允许 null？

并发下 get 返回 null 分不清「key 不存在」还是「值为 null」，containsKey 与 get 间有竞态，索性禁止。

## 三、并发编程

### Q013 ★★★ 极高 线程池的核心参数有哪些？

> [!question]- 答案（先默背，再展开）
> **一句话**：七个参数：核心数、最大数、存活时间 + 单位、任务队列、线程工厂、拒绝策略；队列满才扩到最大数。
>
> **骨架**
>
> 1. corePoolSize：常驻线程数，空闲也不回收
> 2. maximumPoolSize：队列满后才扩到该上限
> 3. keepAliveTime：超出核心数的线程空闲多久回收
> 4. workQueue：ArrayBlockingQueue 有界推荐，Linked 无界危险
> 5. threadFactory：自定义线程名，便于排查
> 6. handler：拒绝策略
>
> **细节**
>
> - corePoolSize：常驻线程数，即使空闲也不回收（除非 `allowCoreThreadTimeOut(true)`）
> - maximumPoolSize：线程数上限，只有在队列满了之后才扩到这么多
> - keepAliveTime：超过核心数的线程空闲多久被回收
> - workQueue：ArrayBlockingQueue（有界，推荐）、LinkedBlockingQueue（默认无界，危险）、SynchronousQueue（不存元素，直接交给线程）、PriorityBlockingQueue、DelayQueue
> - threadFactory：自定义线程名，强烈建议，方便排查（如 zxq-async-%d）
> - handler：拒绝策略，见后题
>
> **口诀**：核心数、最大数、存活时间、队列、工厂、拒绝策略——七参数；队列满了才扩线程。

#### 追问：Executors 提供的四种线程池为什么不建议用？

Executors 的 newFixedThreadPool / newSingleThreadExecutor 用无界 LinkedBlockingQueue，任务堆积会 OOM；newCachedThreadPool / newScheduledThreadPool 的 maximumPoolSize 是 Integer.MAX_VALUE，线程无限增长也会 OOM；阿里规约要求手动 new ThreadPoolExecutor 并指定有界队列。

### Q014 ★★★ 极高 线程池的任务提交与执行流程是怎样的？

> [!question]- 答案（先默背，再展开）
> **一句话**：核心线程未满就新建核心线程，否则入队；入队失败且未到最大数就新建非核心线程，再不行走拒绝策略。
>
> **骨架**
>
> 1. 线程数 < 核心数 → 新建核心线程执行
> 2. 否则尝试入队
> 3. 入队成功则等空闲线程取
> 4. 队列满且线程数 < 最大数 → 新建非核心线程
> 5. 还不行 → 拒绝策略
> 6. 无界队列让 4、5 永不触发，maximumPoolSize 形同虚设
> 7. 核心线程 `poll()` 阻塞，非核心 `poll(keepAliveTime)` 超时回收
>
> **细节**
>
> - 顺序口诀：核心线程 → 队列 → 扩容到最大 → 拒绝
> - 关键坑：用无界队列时，步骤 ④⑤ 永远不会触发，maximumPoolSize 形同虚设（FixedThreadPool 就是这样）
> - 空闲线程的获取：核心线程用 `poll()` 阻塞等待，非核心线程用带超时的 `poll(keepAliveTime)`，超时就回收
> - 线程复用：Worker 内部循环 `getTask()` 取任务，取到就执行，取不到（返回 null）就退出，这就是「线程池不销毁线程」的原因
>
> **口诀**：先核心，再排队，排不下才扩，扩不下就拒。

#### 追问：线程池里的线程执行完任务为什么不会死？

ThreadPoolExecutor 把线程包成 Worker extends AQS，runWorker 里是 while (task != null || (task = getTask()) != null) 循环，执行完回到 getTask() 阻塞在 poll/take 等下一个，取到 null（超时或关闭）才退出。

### Q015 ★★★ 高 线程池的核心线程数怎么设置？

> [!question]- 答案（先默背，再展开）
> **一句话**：CPU 密集型取 N+1，IO 密集型取 N × (1 + W/C)，最终以压测和监控为准。
>
> **骨架**
>
> 1. 纯计算 N+1，线程多了只增上下文切换
> 2. IO 等待型可远大于核数，2N ~ 4N 常见
> 3. 精确口径 `N × (1 + W/C)`，等待占 90% 即 10N
> 4. 还受下游承载限制（DB 连接池、对方接口 QPS）
> 5. 核心与最大设成一样，队列按可接受延迟给
>
> **细节**
>
> - 纯计算任务（加解密、复杂算法）：线程多了只会增加上下文切换，N+1 即可（+1 用于应对偶发缺页中断）
> - IO 等待任务（DB、HTTP、文件）：线程大部分时间在等，可以显著大于核数，2N ~ 4N 都常见
> - 更准确的口径：`N × (1 + W/C)`，其中 W 是等待时间、C 是计算时间。如果等待占比 90%，理论上是 10N
> - 工程约束：还要受下游承载能力限制（DB 连接池、对方接口 QPS），线程池再大也只会把下游打挂
> - 最佳实践：核心与最大设成一样（避免反复创建销毁），队列容量按可接受延迟给，并开 `allowCoreThreadTimeOut` 处理突发
>
> **口诀**：CPU 密集 N+1，IO 密集 N×(1+W/C)，最终靠压测定。

#### 追问：corePoolSize `==` maximumPoolSize 有什么好处？

规模稳定，不会突增扩容、突降销毁，省掉创建销毁开销与线程数抖动毛刺；配有界队列 + 拒绝策略可 fail-fast。

### Q016 ★★★ 极高 synchronized 的原理是什么？锁升级过程是怎样的？

> [!question]- 答案（先默背，再展开）
> **一句话**：monitorenter/monitorexit 指令 + Mark Word + Monitor；锁升级 偏向 → 轻量 → 重量，只升不降。
>
> **骨架**
>
> 1. 修饰实例方法锁 this，静态方法锁 Class，代码块锁指定对象
> 2. 偏向锁：Mark Word 记线程 ID，后续进入免 CAS（JDK 18 移除）
> 3. 轻量级锁：栈帧 Lock Record + CAS 指向，失败自旋
> 4. 重量级锁：膨胀为 ObjectMonitor，进 EntryList 阻塞
> 5. 可重入：Monitor 的 owner + recursions 计数
>
> **细节**
>
> - 实现：synchronized 编译后生成 monitorenter / monitorexit 指令，JVM 通过对象头 Mark Word + Monitor（管程）实现；重量级锁是 OS 互斥量，涉及内核态切换
> - 修饰实例方法：锁 this；修饰静态方法：锁 Class 对象；修饰代码块：锁指定对象
> - 偏向锁：只有一个线程访问时，把线程 ID 记在 Mark Word，后续进入无需 CAS（JDK 15 起默认禁用，JDK 18 移除，因为撤销代价高、现代应用几乎都有竞争）
> - 轻量级锁：多线程交替执行时，线程在栈帧里建 Lock Record，用 CAS 把 Mark Word 指向它，失败则自旋
> - 重量级锁：自旋失败后膨胀为 ObjectMonitor，未获取到锁的线程进入 EntryList 阻塞，涉及内核态切换
> - 可重入：Monitor 内有 owner 和 recursions（重入计数），同一线程再次进入只加计数
>
> **口诀**：monitorenter/exit + Mark Word + Monitor；升级链：偏向 → 轻量 → 重量，只升不降。

#### 追问：偏向锁为什么被废弃？

收益只在几乎无竞争时；一旦竞争就要 safepoint 撤销，成本高。JDK 15 默认关闭（`-XX:-UseBiasedLocking`），18 移除。

### Q017 ★★★ 极高 volatile 的作用和原理？

> [!question]- 答案（先默背，再展开）
> **一句话**：保证可见性与有序性、不保证原子性，靠内存屏障实现，写时刷主存并让其他 CPU 缓存行失效。
>
> **骨架**
>
> 1. 可见性：读强制从主存读，写强制刷主存
> 2. 有序性：禁止 volatile 写前、读后的重排，即 happens-before 传递链
> 3. 用途 1：状态标志位，一个线程改另一个立刻看到
> 4. 用途 2：DCL 单例的 instance 必须 volatile
> 5. 不原子：`i++` 是读-改-写三步，要用 AtomicInteger
>
> **细节**
>
> - 可见性：读 volatile 变量强制从主存读，写强制刷主存，绕过 CPU 缓存不一致
> - 有序性：禁止 volatile 写与之前的读写重排、禁止 volatile 读与之后的读写重排，即 happens-before 的传递链
> - 屏障四种：LoadLoad、StoreStore、LoadStore、StoreLoad；写 volatile 插 StoreStore + StoreLoad，把工作内存刷回主存并让其他 CPU 缓存行失效（MESI）
> - 经典用途 1：状态标志位 `volatile boolean running`，一个线程改、另一个线程立刻看到
> - 经典用途 2：DCL 单例的 instance 必须 volatile，否则 new 的三步（分配内存、初始化、赋引用）可能重排，另一线程拿到未初始化完的对象
> - 不保证原子：`i++` 是「读-改-写」三步，volatile 挡不住并发丢失更新，要用 AtomicInteger.incrementAndGet()（CAS）
>
> **口诀**：volatile = 可见 + 有序，不原子；DCL 单例不加它就出 bug。

#### 追问：i++ 用 volatile 修饰能保证线程安全吗？

不能。`i++` 是 getfield → iadd → putfield 三步，volatile 只保每步可见、不保原子。解决：AtomicInteger.incrementAndGet()（CAS）或 synchronized。

### Q018 ★★★ 高 JMM 是什么？happens-before 有哪些规则？

> [!question]- 答案（先默背，再展开）
> **一句话**：JMM 是线程与主内存交互的规范，线程有私有工作内存；happens-before 是判断可见性与可重排的规则集。
>
> **骨架**
>
> 1. 程序顺序：同线程内前面的操作 hb 后面的操作
> 2. 监视器锁：解锁 hb 后续对同一锁的加锁
> 3. volatile：对变量的写 hb 后续对该变量的读
> 4. 线程启动：`Thread.start()` hb 新线程中任何操作
> 5. 线程终止：线程中所有操作 hb 其他线程检测到它终止
> 6. 传递性：A hb B，B hb C ⇒ A hb C
>
> **细节**
>
> - 程序顺序规则：同一线程内，前面的操作 happens-before 后面的操作
> - 监视器锁规则：解锁 happens-before 后续对同一锁的加锁
> - volatile 规则：对 volatile 变量的写 happens-before 后续对该变量的读
> - 线程启动规则：`Thread.start()` happens-before 新线程中的任何操作
> - 线程终止规则：线程中所有操作 happens-before 其他线程检测到它终止（join 返回）
> - 传递性：A hb B，B hb C ⇒ A hb C
>
> **口诀**：程序顺序、锁、volatile、start、join、传递——六条够用。

#### 追问：JMM 里的「工作内存」是真实存在的内存吗？

不是，是抽象模型，落地就是寄存器、L1/L2 缓存与写缓冲区；JMM 屏蔽 CPU 架构差异，靠内存屏障实现语义。

### Q019 ★★★ 极高 CAS 是什么？ABA 问题怎么解决？

> [!question]- 答案（先默背，再展开）
> **一句话**：CAS（Compare And Swap）：V `==` A 才改成 B，否则重试；ABA 用版本号，自旋失败耗 CPU。
>
> **骨架**
>
> 1. 三操作数：内存值 V、期望值 A、新值 B
> 2. 优点：无锁无阻塞无上下文切换，适合竞争不激烈的计数
> 3. 缺点 1 ABA：`AtomicStampedReference` / `AtomicMarkableReference`
> 4. 缺点 2 自旋耗 CPU，竞争激烈不如锁
> 5. 缺点 3 只能保证一个变量的原子性
> 6. 应用：AtomicInteger、CHM 空桶写入、AQS 的 state
>
> **细节**
>
> - 底层是 `Unsafe.compareAndSwapInt` → CPU 的 cmpxchg 指令 + lock 前缀保证原子
> - ABA 问题指值从 A 改成 B 又改回 A，CAS 察觉不到变化
> - 优点：无锁、无阻塞、无上下文切换，适合竞争不激烈的计数场景
> - 缺点 1：ABA。解决：加版本号，用 AtomicStampedReference / AtomicMarkableReference
> - 缺点 2：自旋消耗 CPU，竞争激烈时不如锁
> - 缺点 3：只能保证一个变量的原子性，多变量要么用 AtomicReference 打包，要么加锁
> - 典型应用：AtomicInteger、ConcurrentHashMap 的空桶写入、AQS 里 state 的修改
>
> **口诀**：CAS = V`==`A ? B : 失败；ABA 用版本号；自旋耗 CPU。

#### 追问：AtomicInteger 和 synchronized 加锁哪个快？

低竞争 AtomicInteger 快（用户态 CAS、无内核切换）；高竞争 CAS 疯狂重试不如锁。高并发计数用 LongAdder 分散热点。

### Q020 ★★★ 高 AQS 是什么？ReentrantLock 怎么基于它实现？

> [!question]- 答案（先默背，再展开）
> **一句话**：AQS = volatile state + CLH 队列；抢不到锁的包成 Node 排队，park/unpark 阻塞唤醒。
>
> **骨架**
>
> 1. 独占：`tryAcquire` CAS 把 state 从 0 改成 1，失败入队 park
> 2. 释放：state--，减到 0 唤醒队首
> 3. 共享：`tryAcquireShared`，state 表示剩余许可数
> 4. 重入：state 递增，exclusiveOwnerThread 记录持有者
> 5. 公平：`hasQueuedPredecessors()` 判断有没有更早的等待者
> 6. 模板方法：子类只实现 tryAcquire / tryRelease
>
> **细节**
>
> - AQS（AbstractQueuedSynchronizer）= volatile int state + CLH 双向队列，抢不到的线程包成 Node 排队
> - 独占模式：`tryAcquire` CAS 把 state 从 0 改成 1，失败则入队 park；释放时 state--，减到 0 再唤醒队首
> - 共享模式：`tryAcquireShared`，state 表示剩余许可数（Semaphore、CountDownLatch 用它）
> - 重入：state 递增，exclusiveOwnerThread 记录持有者，释放时递减到 0 才真正释放
> - 公平锁：`hasQueuedPredecessors()` 判断队里有没有更早的等待者；非公平锁直接 CAS 抢，抢不到再排队（性能更高，但可能饥饿）
> - 模板方法：子类只需实现 tryAcquire / tryRelease，排队、阻塞、唤醒由 AQS 完成
>
> **口诀**：AQS = volatile state + CLH 队列 + park/unpark；state 含义由子类定义。

#### 追问：ReentrantLock 的公平锁和非公平锁怎么选？

默认非公平，允许插队直接 CAS，少唤醒开销、吞吐更高；公平锁严格 FIFO 防饥饿但性能低，只在必须保序时用。

### Q021 ★★★ 极高 ThreadLocal 的原理？为什么会内存泄漏？

> [!question]- 答案（先默背，再展开）
> **一句话**：Thread 自带 ThreadLocalMap，key 弱引用 value 强引用；key 回收后 value 随线程存活即泄漏。
>
> **骨架**
>
> 1. 结构：Thread → ThreadLocalMap → `Entry[]`
> 2. key 用弱引用：ThreadLocal 无外部引用时可被 GC 回收
> 3. 泄漏链：key 为 null，value 强引用 + Entry 挂在线程 map 上
> 4. 兜底：get/set/remove 探测式清理，但不保证及时
> 5. 正确用法：try/finally 里 remove()，线程池尤其必做
>
> **细节**
>
> - 结构：Thread → ThreadLocalMap → `Entry[]` (WeakReference\<ThreadLocal\>, value)
> - 为什么 key 用弱引用：当 ThreadLocal 对象不再被外部引用，可以被 GC 回收，避免 key 泄漏
> - 泄漏链：key 被 GC 后变成 null，但 value 是强引用且 Entry 挂在线程的 map 上；若线程池里的核心线程长期存活，value 就一直回收不掉
> - 兜底机制：get/set/remove 时如果检测到 key 为 null 的 Entry 会顺手清理（探测式清理），但不保证及时
> - 正确用法：用完必须 remove()，尤其在线程池里；try/finally 包起来
>
> **口诀**：key 弱、value 强；线程活着 value 就活着；用完 remove。

#### 追问：ThreadLocal 在父子线程间怎么传递？

默认不能。InheritableThreadLocal 在 `new Thread()` 时浅拷贝父 map，线程池因复用失效；改用 TTL 在提交时快照上下文。

### Q022 ★★★ 高 CompletableFuture 的常用方法和线程池怎么指定？

> [!question]- 答案（先默背，再展开）
> **一句话**：`supplyAsync` 起任务、`then*` 编排、`allOf` 聚合；默认 commonPool，IO 任务要传池。
>
> **骨架**
>
> 1. `thenApply` 同步转换，`thenApplyAsync` 切到线程池
> 2. `thenCompose` 扁平化嵌套 CompletableFuture（类 flatMap）
> 3. `thenCombine` 合并两个独立结果
> 4. `allOf` 返 `CompletableFuture<Void>`，结果要自己遍历 join()
> 5. `exceptionally` 给兜底值，`handle` 成功失败都执行
> 6. 默认池并行度 = CPU 核数 - 1，IO 阻塞会拖垮全局
>
> **细节**
>
> - `thenApply` 是同步转换（同线程执行或由完成线程执行），`thenApplyAsync` 会切到线程池
> - `thenCompose` 用于嵌套 CompletableFuture（扁平化），类似 flatMap；`thenCombine` 合并两个独立结果
> - `allOf` 返回 `CompletableFuture<Void>`，要拿各任务结果得自己遍历 `join()`
> - 异常：`exceptionally` 只处理异常并给兜底值；`handle` 无论成功失败都执行；`whenComplete` 不改变结果
> - 默认池的坑：commonPool（`ForkJoinPool.commonPool()`）并行度 = CPU 核数 - 1，IO 阻塞会拖垮全局，必须传业务线程池
>
> ```java
> ExecutorService pool = new ThreadPoolExecutor(8, 8, 60, TimeUnit.SECONDS,
>         new ArrayBlockingQueue<>(200), new ThreadFactoryBuilder().setNameFormat("zip-%d").build(),
>         new ThreadPoolExecutor.CallerRunsPolicy());
>
> CompletableFuture<String> fetch = CompletableFuture.supplyAsync(() -> oss.download(url), pool);
> CompletableFuture<byte[]> zip  = fetch.thenApplyAsync(this::zip, pool);
> CompletableFuture<String> up   = zip.thenComposeAsync(this::upload, pool)
>         .exceptionally(e -> { log.error("zip-upload failed", e); return null; });
> ```
>
> **口诀**：supplyAsync 起任务，then\* 编排，allOf 聚合，IO 必须传自定义池。

#### 追问：CompletableFuture 的 join() 和 get() 有什么区别？

`join()` 抛非受检的 CompletionException，不用 try-catch；`get()` 抛受检异常。聚合多个用 join。

### Q023 ★★★ 高 虚拟线程是什么？它解决了什么问题？

> [!question]- 答案（先默背，再展开）
> **一句话**：JDK 21 的虚拟线程由 JVM 调度到少量载体线程，阻塞时让出，用同步写法获得接近异步的吞吐。
>
> **骨架**
>
> 1. 成本：创建约几百字节到几 KB，可开百万级
> 2. 平台线程受限于 OS，几千个就吃紧
> 3. 适用：IO 密集型（HTTP、DB、文件），代码保持同步风格
> 4. 不适用：CPU 密集型，多一层调度开销
> 5. pinning：synchronized 块内阻塞、native 调用会钉住载体线程
> 6. ThreadLocal 数量大时内存放大；混合负载要 Semaphore 限流
>
> **细节**
>
> - 调度：由少量「载体线程」（ForkJoinPool）调度，阻塞时自动让出
> - 成本：创建约几百字节到几 KB，可以开百万级；平台线程受限于 OS，几千个就吃紧
> - 适用：IO 密集型（HTTP 调用、DB 查询、文件读写），代码保持简单同步风格
> - 不适用：CPU 密集型任务，用虚拟线程不会更快，反而多一层调度开销
> - 关键限制 pinning：在 synchronized 块内阻塞、或调用 native 方法时会钉住载体线程，无法让出（JDK 24 起 synchronized 的 pinning 已大幅缓解，但容器里仍需注意）
> - 另一个坑：ThreadLocal 仍可用但数量大时内存放大；CPU 密集与 IO 混合时要配信号量限流（虚拟线程本身不是限流器）
>
> ```java
> try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
>     IntStream.range(0, 10_000).forEach(i ->
>         executor.submit(() -> { Thread.sleep(Duration.ofMillis(10)); return i; }));
> }
> ```
>
> **口诀**：虚拟线程 = 阻塞即让出，吃 IO 不吃 CPU；小心 pinning 和无限流。

#### 追问：用了虚拟线程还需要线程池吗？

不需要池化——创建极廉价，用 `newVirtualThreadPerTaskExecutor` 每任务一个；但仍需 Semaphore 限流保护下游。

## 四、JVM

### Q024 ★★★ 极高 JVM 运行时数据区有哪些？哪些线程私有？

> [!question]- 答案（先默背，再展开）
> **一句话**：五个区里堆和方法区线程共享，PC、虚拟机栈、本地方法栈线程私有；堆是 GC 主战场。
>
> **骨架**
>
> 1. 共享：堆 + 方法区（JDK 8 起是堆外元空间）
> 2. 私有：程序计数器、虚拟机栈、本地方法栈
> 3. PC 唯一不会 OOM，线程切换靠它恢复位置
> 4. 栈帧 = 局部变量表 + 操作数栈 + 动态链接 + 方法出口
> 5. 堆 = Eden + 两个 Survivor + 老年代
> 6. 方法区：JDK 7 永久代 → JDK 8 元空间（本地内存）
>
> **细节**
>
> - 程序计数器（PC）：记录当前线程执行到哪条字节码，唯一不会 OOM 的区域；线程切换后靠它恢复执行位置。
> - 虚拟机栈：每个方法调用创建一个栈帧（局部变量表、操作数栈、动态链接、方法出口）；`-Xss` 控制大小，递归过深抛 `StackOverflowError`。
> - 本地方法栈：为 native 方法服务。
> - 堆：对象实例和数组，分新生代（Eden + Survivor×2）和老年代，`-Xms`/`-Xmx` 控制。
> - 方法区：JDK 8 起用元空间（Metaspace）实现，位于本地内存，默认不限制（`-XX:MaxMetaspaceSize` 可设）；JDK 7 及以前是永久代（`-XX:MaxPermSize`），这也是 `String.intern()` 从永久代移到堆的原因。
>
> **口诀**：共享堆和方法区，私有 PC、虚拟机栈、本地方法栈；元空间在堆外。

#### 追问：JDK 8 为什么用元空间替换永久代？

永久代受堆大小限制且大小难调，容易 PermGen space OOM；元空间用本地内存，上限受物理内存约束并动态调整，字符串常量池与静态变量同时迁到堆。

### Q025 ★★★ 极高 怎么判断一个对象可以被回收？GC Roots 有哪些？

> [!question]- 答案（先默背，再展开）
> **一句话**：用可达性分析，从 GC Roots 遍历引用链，不可达才可回收；根包括栈、静态、常量、JNI、活跃线程。
>
> **骨架**
>
> 1. 可达性分析：从 GC Roots 出发遍历引用链
> 2. 根：虚拟机栈局部变量、静态属性、常量、JNI 引用
> 3. 根还包括活跃线程、同步锁持有的对象
> 4. 不用引用计数：解决不了循环引用，且有计数开销
> 5. 不可达也要两次标记，`finalize()` 给一次自救（已废弃）
> 6. 四种引用：强、软（缓存）、弱（ThreadLocalMap）、虚
>
> **细节**
>
> - 为什么不只用引用计数：无法解决循环引用（A 引用 B，B 引用 A，计数都不为 0 但实际不可达），而且计数增减有性能开销。
> - 即使不可达也不一定立刻回收：要经过两次标记，若对象重写了 `finalize()` 且未被调用过，会被放进 F-Queue 并给一次「自救」机会（现已废弃）。
> - 强引用：不回收。
> - 软引用：内存不足时回收，适合缓存。
> - 弱引用：下次 GC 必回收，如 `ThreadLocalMap` 的 key。
> - 虚引用：回收时收到通知，用于管理直接内存。
>
> **口诀**：可达性分析看 GC Roots；栈、静态、常量、JNI、活跃线程是根。

#### 追问：为什么 ThreadLocalMap 的 key 用弱引用，而 HashMap 的 key 用强引用？

key 弱引用让无外部引用的 ThreadLocal 可被回收、避免 key 泄漏（value 靠 remove 兜底）；HashMap 的 key 必须强引用，否则用着用着就没了。

### Q026 ★★★ 极高 垃圾回收算法有哪几种？各自的优缺点？

> [!question]- 答案（先默背，再展开）
> **一句话**：三种基础算法：标记-清除有碎片、复制无碎片但费一半空间、标记-整理无碎片但移动贵，分代套用。
>
> **骨架**
>
> 1. 标记-清除：标记存活 → 清除，简单但有碎片，CMS 用
> 2. 复制：存活复制到另一半，无碎片、分配快，费空间
> 3. 标记-整理：向一端移动再清理，无碎片、停顿长
> 4. 分代假说：绝大多数对象朝生夕死 → 新生代用复制
> 5. Eden : S0 : S1 = 8 : 1 : 1，只浪费 10%
> 6. 两个 Survivor 轮换，保证 Eden 每次能用满
>
> **细节**
>
> - 标记-清除：标记存活 → 清除垃圾；实现简单、不移动对象；但产生内存碎片、标记与清除效率低；CMS 使用。
> - 复制：存活对象复制到另一半；无碎片、分配快（指针碰撞）；但浪费空间、存活多时复制成本高；用于新生代（Eden + Survivor）。
> - 标记-整理：标记存活 → 向一端移动 → 清理边界；无碎片；但移动对象需更新引用、停顿长；用于老年代（Serial Old、Parallel Old）。
> - 分代假说：绝大多数对象朝生夕死（弱分代假说），所以新生代用复制算法最划算。
> - 新生代比例默认 Eden : S0 : S1 = 8 : 1 : 1（`-XX:SurvivorRatio=8`），只浪费 10%。
> - 为什么需要两个 Survivor：复制算法需要一个空的接收区，两个 Survivor 轮换，保证 Eden 每次都能用满。
>
> **口诀**：新生代复制，老年代标记整理/清除；8:1:1 双 Survivor 轮换。

#### 追问：对象什么时候进入老年代？

三条路径：① 年龄达 `-XX:MaxTenuringThreshold`（默认 15），每熬过一次 Minor GC 加 1；② 动态年龄判定：Survivor 中同年龄对象总大小过半，则大于等于该年龄的直接晋升；③ 大对象直接进老年代。

### Q027 ★★★ 极高 常见的垃圾收集器有哪些？怎么选？

> [!question]- 答案（先默背，再展开）
> **一句话**：分三代：新生代收集器、CMS（废弃）、G1（JDK 9 起默认）、ZGC/Shenandoah（亚毫秒停顿）。
>
> **骨架**
>
> 1. 新生代：Serial / ParNew / Parallel Scavenge
> 2. Parallel 吞吐优先，是 JDK 8 的默认组合
> 3. CMS：并发标记清除，低停顿但碎片，JDK 9 废弃
> 4. G1：Region 化，按回收收益优先，可预测停顿
> 5. ZGC：染色指针 + 读屏障，并发标记与转移
> 6. Shenandoah 同为低延迟；JDK 9+ 默认 G1
> 7. 大堆低延迟上 ZGC，别再答「线上用 CMS」
>
> **细节**
>
> - Serial：单线程，Stop-The-World，客户端模式或小内存场景。
> - Parallel Scavenge / Parallel Old：多线程、吞吐优先，JDK 8 的默认组合，适合批处理。
> - CMS：并发标记清除，追求低停顿，但用标记-清除有碎片、有 Concurrent Mode Failure，且 JDK 9 废弃、JDK 14 移除；现在不要再答「线上用 CMS」。
> - G1：把堆切成大小相等的 Region（1–32MB），按「回收收益」优先回收（Garbage First），用 `-XX:MaxGCPauseMillis` 设目标停顿，逻辑上仍分新生代/老年代但物理不连续。
> - ZGC：染色指针 + 读屏障，并发标记与并发转移，JDK 15 转正，JDK 21 支持分代 ZGC，停顿通常在亚毫秒级（< 1ms），适合大堆低延迟（几十 GB～TB）。
> - 面试口径：说清 G1 是默认、ZGC 是低延迟，再讲各自的并发/并行属性即可。
>
> **口诀**：JDK 8 默认 Parallel，JDK 9+ 默认 G1，超低延迟用 ZGC；CMS 已死。

#### 追问：G1 相比 CMS 的核心改进是什么？

G1 是 Region 化 + 标记-整理，不像 CMS 整堆标记-清除那样碎片严重；还能按回收收益排序做可预测停顿，且不会 Concurrent Mode Failure。

### Q028 ★★★ 极高 类加载的过程是怎样的？什么是双亲委派？

> [!question]- 答案（先默背，再展开）
> **一句话**：加载→验证→准备→解析→初始化；双亲委派是收到请求先交父加载器，父加载不了才自己加载。
>
> **骨架**
>
> 1. 五个阶段：加载、验证、准备、解析、初始化
> 2. 准备赋零值，初始化才赋真值（`<clinit>`）
> 3. 加载器：Bootstrap → Platform → Application → 自定义
> 4. 双亲委派：先委派父加载器，父加载不了才自己加载
> 5. 价值：核心类库不被篡改、类只被加载一次
>
> **细节**
>
> - 加载：通过全限定名获取二进制字节流，生成 Class 对象。
> - 验证：文件格式、元数据、字节码、符号引用验证，防止恶意字节码。
> - 准备：为静态变量分配内存并赋零值（`static int a = 10` 此时 `a = 0`，赋 10 在初始化阶段）。
> - 解析：把常量池的符号引用替换为直接引用（可延迟到首次使用时）。
> - 初始化：执行 `<clinit>`，即静态变量赋值与静态代码块，父类先于子类。
> - 类加载器层级：Bootstrap（加载 `java.*`，C++ 实现）→ Extension/Platform → Application → 自定义。
> - 双亲委派的价值：`java.lang.String` 无论谁加载，最终都是 Bootstrap 加载的那份，防止自定义同名类替换核心类。
> - 打破双亲委派的现实场景：重写 `loadClass()`；Tomcat 每个 WebApp 一个独立加载器隔离应用类；JDBC SPI 的 `DriverManager` 由 Bootstrap 加载、看不到 classpath 上的厂商 Driver，靠 TCCL 反向委派；OSGi 是网状委派。
>
> **口诀**：加载验证准备解析初始化；准备赋零值，初始化才赋真值；双亲委派防篡改防重复。

#### 追问：怎么打破双亲委派？举两个真实例子。

重写 `ClassLoader.loadClass()`（不是 findClass）：Tomcat 每个 WebApp 一个 WebappClassLoader、先加载应用类做隔离；JDBC SPI 用 TCCL 反向委派加载厂商 Driver。

### Q029 ★★★ 高 常见 OOM 有哪些？线上怎么定位？

> [!question]- 答案（先默背，再展开）
> **一句话**：常见堆、元空间、GC overhead、无法建线程、直接内存五类；定位靠留现场 + 堆转储 + MAT 找引用链。
>
> **骨架**
>
> 1. 五类 OOM：heap space、Metaspace、GC overhead
> 2. 还有 native thread 溢出、Direct buffer 溢出
> 3. 第一步留现场：`-XX:+HeapDumpOnOutOfMemoryError`
> 4. 第二步 `jmap -dump` 导出、`jmap -histo` 看直方图
> 5. 第三步 MAT：Dominator Tree、Path to GC Roots
> 6. 高频成因：静态集合无限增长、ThreadLocal 没 remove
>
> **细节**
>
> - 常见 Java heap space：堆溢出，对象太多/泄漏。
> - Metaspace：元空间溢出，动态生成类太多。
> - GC overhead limit exceeded：GC 占时超 98% 且回收不到 2%。
> - unable to create new native thread：线程数超系统限制。
> - Direct buffer memory：堆外内存。
> - 第一步：保留现场，`-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/logs/`，OOM 时自动 dump。
> - 第二步：`jmap -dump:format=b,file=heap.hprof <pid>` 手动导出，`jmap -histo:live <pid> | head -20` 看对象直方图。
> - 第三步：MAT / JProfiler 打开 hprof，看 Dominator Tree 找占用最大的对象，用 Path to GC Roots 排除弱引用/软引用后找到意外的强引用链。
> - 高频成因：静态集合无限增长（本地缓存没设上限）、ThreadLocal 没 remove、监听器未注销、大 SQL 一次查全表、String 拼接、循环里创建大对象。
> - 元空间 OOM：常见于 CGLIB 动态代理类暴涨、Groovy/脚本引擎、热部署。
>
> **口诀**：堆溢出看 MAT 找 GC Roots 引用链；元空间看类加载数量；线程溢出看 ulimit。

#### 追问：内存泄漏和内存溢出有什么区别？

OOM 是结果，泄漏是原因之一（对象该回收却回收不掉，逐渐累积）；另一种是瞬时大对象。先看「持续增长」还是「尖峰」：前者查泄漏，后者查业务代码。

### Q030 ★★★ 高 JVM 调优常用命令和工具？

> [!question]- 答案（先默背，再展开）
> **一句话**：jps 找进程、jstat 看 GC、jmap 看对象、jstack 看线程，Arthas 查链路。
>
> **骨架**
>
> 1. `jps` 看进程，`jstat -gcutil` 看 GC 频率与各代占用
> 2. `jmap` 导堆与对象直方图，`jstack` 看线程栈
> 3. `jcmd` 是新统一入口，Arthas 是线上排查神器
> 4. CPU 100%：top → top -Hp → printf %x → jstack
> 5. 线上别轻易 `jmap -dump`（STW 久），优先 `jcmd`
>
> **细节**
>
> - `jstat -gcutil <pid> 1000 10`：每秒一次，看 YGC/FGC 次数、GCT 总耗时、O（老年代使用率）。
> - CPU 100% 排查链路：先 `top` 找到高 CPU 的 Java 进程 → `top -Hp <pid>` 找最耗 CPU 的线程 → `printf '%x' <tid>` 转 16 进制 → `jstack <pid> > stack.log`，用 `nid=0x<hex>` 搜该线程栈；看栈顶是业务代码（死循环、正则回溯）还是 GC 线程（`GCTaskThread` 说明 GC 压力大，要查内存）；线程频繁变化就连采 3 次或用 `Arthas thread -n 3`。
> - `jstack` 也能看线程数是否异常、有没有 BLOCKED、有没有死锁。
> - Arthas 的 `dashboard` 看全局、`thread` 看线程，`trace ClassName methodName` 能看到方法内部每个调用的耗时，定位慢接口非常高效；`watch` 可以看方法入参出参。
> - 线上不要轻易用 `jmap -dump`（会 STW 很久），优先 `jcmd GC.heap_dump` 或低版本用 `-XX:+HeapDumpOnOutOfMemoryError` 自动留。
>
> **口诀**：jps 找进程，jstat 看 GC，jmap 看对象，jstack 看线程，Arthas 看链路。

#### 追问：线上 CPU 飙高怎么排查？说清楚完整步骤。

① top 找进程 PID；② top -Hp 找最耗 CPU 的 TID；③ printf '%x' 转十六进制；④ jstack 后按 nid=0x 搜栈；⑤ 看栈顶是业务代码还是 GC 线程，必要时连采 3 次。

## 五、Spring 与 Spring Boot

### Q031 ★★★ 极高 Spring Bean 的生命周期？

> [!question]- 答案（先默背，再展开）
> **一句话**：实例化 → 属性填充 → Aware → 初始化前后置处理（AOP 在此生成代理）→ 使用 → 销毁回调。
>
> **骨架**
>
> 1. 四步主干：实例化 → 属性赋值 → 初始化 → 销毁
> 2. 初始化三回调：`@PostConstruct` → `afterPropertiesSet`
> 3. 再到 `init-method`；销毁顺序对称
> 4. `BeanPostProcessor` 对所有 Bean 生效，AOP 靠它生成代理
> 5. `BeanFactoryPostProcessor` 实例化前改 BeanDefinition
> 6. Aware 拿容器自身；单例启动时创建，原型每次 getBean
> 7. 销毁只对单例生效
>
> **细节**
>
> - 完整顺序：实例化 → 属性填充 → Aware 回调 → `BeanPostProcessor.postProcessBeforeInitialization` → `@PostConstruct` → `InitializingBean.afterPropertiesSet` → `init-method` → `BeanPostProcessor.postProcessAfterInitialization`（AOP 代理在这里生成）→ 使用 → `@PreDestroy` → `DisposableBean.destroy` → `destroy-method`。
> - 关键扩展点：`BeanPostProcessor`（对所有 Bean 生效，AOP 靠它生成代理）、`BeanFactoryPostProcessor`（在 Bean 实例化前修改 BeanDefinition，如 `PropertySourcesPlaceholderConfigurer` 解析占位符）。
> - 三回调的出处：`@PostConstruct` 属 JSR-250（由 `CommonAnnotationBeanPostProcessor` 调用），`afterPropertiesSet()` 来自 `InitializingBean`，`init-method` 可在 XML 或 `@Bean(initMethod)` 里指定，三者功能重叠、现代代码多用 `@PostConstruct`。
> - Aware 接口：`BeanNameAware`、`BeanFactoryAware`、`ApplicationContextAware`，用于拿到容器自身。
> - 单例 Bean 在容器启动时创建（ApplicationContext 默认），原型 Bean 每次 `getBean` 都走完整流程。
> - 销毁只在单例上生效；原型 Bean 的销毁容器不管。
>
> **口诀**：实例化 → 填充 → 初始化（三回调）→ 使用 → 销毁（两回调）；AOP 在初始化后置处理生成。

#### 追问：@PostConstruct、afterPropertiesSet、init-method 三个的执行顺序？

顺序 `@PostConstruct` → `afterPropertiesSet()` → `init-method`；销毁对称 `@PreDestroy` → `destroy()` → `destroy-method`。

### Q032 ★★★ 极高 Spring 如何解决循环依赖？三级缓存分别是什么？

> [!question]- 答案（先默背，再展开）
> **一句话**：三级缓存：一级成品、二级半成品、三级 ObjectFactory；A 提前暴露工厂，B 依赖时取到并打破循环。
>
> **骨架**
>
> 1. 一级 `singletonObjects` 放成品
> 2. 二级 `earlySingletonObjects` 放提前暴露的半成品/代理
> 3. 三级 `singletonFactories` 放 ObjectFactory
> 4. A 实例化后把工厂放三级，B 依赖时取并升级到二级
> 5. 三级的意义：延迟决定是否生成 AOP 代理
> 6. 只支持 singleton + setter/字段注入
> 7. 构造器注入、prototype 不支持；Boot 2.6+ 默认禁止
>
> **细节**
>
> - 为什么需要三级而不是两级：如果 A 需要 AOP 代理，B 拿到的必须是代理对象而不是原始对象；三级缓存的 ObjectFactory 提供了「延迟决定是否生成代理」的能力，只有在真的发生循环依赖时才提前调 `getEarlyBeanReference` 生成代理。
> - 只支持 singleton + setter/字段注入；构造器注入的循环依赖无法解决（对象都造不出来，更谈不上提前暴露）。
> - prototype 作用域的循环依赖也不支持，直接抛 `BeanCurrentlyInCreationException`。
> - Spring Boot 2.6+ 默认禁止循环依赖（`spring.main.allow-circular-references=false`），这是官方在推「别写循环依赖」。
> - 正确做法：重构，抽出公共依赖到第三个 Bean，或用 `@Lazy` 延迟注入。
>
> **口诀**：一级成品、二级半成品、三级工厂；三级是为了 AOP 代理能延迟生成。

#### 追问：为什么官方从 2.6 开始默认禁止循环依赖？

循环依赖本质是设计问题（职责边界不清），三级缓存也只覆盖 setter 单例场景，构造器/prototype/@Async 都会失效；官方选择「启动即失败」，让问题早暴露。

### Q033 ★★★ 极高 Spring AOP 的原理？JDK 动态代理和 CGLIB 怎么选？

> [!question]- 答案（先默背，再展开）
> **一句话**：AOP 靠动态代理：有接口用 JDK Proxy，无接口用 CGLIB 生成子类，Boot 2 起统一 CGLIB。
>
> **骨架**
>
> 1. JDK 代理：`Proxy` + `InvocationHandler`，只能代理接口方法
> 2. CGLIB：生成子类做字节码增强，不能代理 final 类/方法
> 3. Boot 2.x 起 `proxyTargetClass=true`，统一 CGLIB
> 4. 通知：`@Before`/`@After`/`@AfterReturning`/`@AfterThrowing`/`@Around`
> 5. Spring AOP 运行期织入；AspectJ 编译期/加载期，能力更强
>
> **细节**
>
> - JDK 代理限制：只能代理接口方法，代理对象与目标对象不是同一类型（不能强转成实现类）。
> - CGLIB 限制：不能代理 final 类/final 方法，因为要继承并重写。
> - 通知类型：`@Before`、`@After`、`@AfterReturning`、`@AfterThrowing`、`@Around`（最强大，可控制是否执行目标方法）。
> - 织入时机：运行期织入（Spring AOP），不是编译期（AspectJ）；AspectJ 用 ajc 编译期/加载期织入，能力更强（可织入字段访问、构造器）。
>
> **口诀**：有接口 JDK，无接口 CGLIB；Boot 2 起统一 CGLIB；final 类不行。

#### 追问：同一个类里 A 方法调用 B 方法，B 上的 @Transactional / @Cacheable 会生效吗？

不会，`this.b()` 不经过代理，AOP 拦不到。解决：把 B 抽到另一个 Bean、注入自身代理（`@Lazy` 或 `AopContext.currentProxy()`，需 exposeProxy=true）、或 TransactionTemplate。

### Q034 ★★★ 高 Spring 事务的传播行为有哪几种？

> [!question]- 答案（先默背，再展开）
> **一句话**：七种传播行为，常用三个：REQUIRED 加入或新建、REQUIRES_NEW 独立、NESTED 存盘。
>
> **骨架**
>
> 1. `REQUIRED`（默认）：有则加入，无则新建
> 2. `REQUIRES_NEW`：挂起外层，新建独立事务
> 3. `NESTED`：建 savepoint 子事务，外层回滚连带
> 4. `SUPPORTS` 加入/不用；`NOT_SUPPORTED` 挂起
> 5. `MANDATORY` 无事务抛异常；`NEVER` 有事务抛异常
> 6. REQUIRES_NEW 占两个连接，嵌套深易耗尽连接池
>
> **细节**
>
> - REQUIRED（默认）：有外层加入，无外层新建；绝大多数业务。
> - REQUIRES_NEW：挂起外层、新建独立事务；记录日志、发通知，不受主流程回滚影响。
> - NESTED：建 savepoint 子事务；部分失败可单独回滚。
> - SUPPORTS：有外层加入，无外层不用事务；查询。
> - NOT_SUPPORTED：挂起外层，不用事务；必须非事务的操作。
> - MANDATORY：有外层加入，无外层抛异常；强制要求在事务中。
> - NEVER：有外层抛异常，无外层不用事务；禁止在事务中。
> - REQUIRES_NEW 的关键：内层事务提交后，外层回滚不会回滚内层（这就是「记日志不受主流程影响」的实现方式），但要注意连接会占两个，嵌套太深容易耗尽连接池。
> - NESTED 依赖数据库的 savepoint 支持（MySQL InnoDB 支持），外层回滚会连带内层。
>
> **口诀**：REQUIRED 加入，REQUIRES_NEW 独立，NESTED 存盘回滚分段。

#### 追问：REQUIRES_NEW 和 NESTED 的本质区别？

REQUIRES_NEW 是两个独立事务（两个连接），互不影响；NESTED 是同一事务内的 savepoint（同一连接），外层回滚会连带丢掉。留痕用前者，分段回滚用后者。

### Q035 ★★★ 极高 @Transactional 什么情况下会失效？

> [!question]- 答案（先默背，再展开）
> **一句话**：六个高频失效点：自调用、非 public、异常被 catch、受检异常、类非 Spring 管理、引擎不支持事务。
>
> **骨架**
>
> 1. 同类内部方法直接调用，不走代理
> 2. 方法不是 public（CGLIB 下 private/final 无法代理）
> 3. 异常被自己 catch 了没抛出
> 4. 抛受检异常：默认只回滚 `RuntimeException`/`Error`
> 5. 类没被 Spring 管理（自己 new 的）
> 6. 数据库引擎不支持事务（MyISAM）
>
> **细节**
>
> - 显式指定回滚异常：`@Transactional(rollbackFor = Exception.class)`，这是写业务代码的标配。
> - `@Transactional` 加在接口上时，CGLIB 代理可能不生效（Boot 2 起统一 CGLIB，加在实现类的方法上更稳）。
> - 多数据源时事务管理器要指定 `transactionManager`，否则可能用错。
> - `@Transactional` 遇到 try-catch：要么重新抛出，要么手动 `TransactionAspectSupport.currentTransactionStatus().setRollbackOnly()`。
>
> **口诀**：自调用、非 public、被 catch、受检异常、非 Bean、引擎不支持——六个失效点。

#### 追问：为什么默认只对 RuntimeException 回滚？怎么改？

Spring 约定：受检异常多表示可预期的业务分支（如余额不足），调用方可能要继续处理；非受检异常表示程序错误，应整体回滚。改成 `rollbackFor = Exception.class`。

### Q036 ★★★ 极高 Spring Boot 自动装配的原理？

> [!question]- 答案（先默背，再展开）
> **一句话**：启动类注解触发读 imports 文件，再按 `@Conditional` 条件筛选注册 Bean。
>
> **骨架**
>
> 1. 入口：`@SpringBootApplication` 里的 `@EnableAutoConfiguration`
> 2. `@Import(AutoConfigurationImportSelector.class)`
> 3. 读各 jar 的 `AutoConfiguration.imports` 文件
> 4. `@ConditionalOnClass`：类路径有才生效
> 5. `@ConditionalOnMissingBean`：用户没定义才生效
> 6. `@ConditionalOnProperty`：配置开关
> 7. 自定义 starter = 配置类 + imports + 属性类
>
> **细节**
>
> - 读取路径：`META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`（Boot 2.7 之前是 `spring.factories`）。
> - 2.7 的动机：把「自动配置」与其他扩展点（如 `EnvironmentPostProcessor`、`Listener`）解耦，启动更快。
> - 自动配置类本身用 `@AutoConfiguration` + `@EnableConfigurationProperties`，把 application.yml 的配置绑定到 `@ConfigurationProperties` 类。
> - 三大条件注解：`@ConditionalOnClass`（类路径有某个类才生效）、`@ConditionalOnMissingBean`（用户没自己定义才生效，这是「约定优于配置 + 可覆盖」的关键）、`@ConditionalOnProperty`（配置开关）。
> - 加载顺序：`@AutoConfiguration` 支持 before/after 排序，用户自定义 Bean 优先于自动配置。
> - 自定义 starter：写配置类 + `AutoConfiguration.imports` 文件 + 自动配置属性类，打成 jar 即可。
> - 调试：`--debug` 启动会打印 CONDITIONS EVALUATION REPORT，能看到哪些自动配置生效、为什么没生效。
>
> **口诀**：@EnableAutoConfiguration → 读 imports 文件 → 条件注解筛选 → 注册 Bean。

#### 追问：Spring Boot 2.7 / 3.0 在自动装配上有什么变化？

2.7 用 `AutoConfiguration.imports` 替代 spring.factories（3.0 移除）；3.0 把 javax 迁到 jakarta、要求 JDK 17+。

### Q037 ★★★ 极高 过滤器、拦截器、AOP 的区别？

> [!question]- 答案（先默背，再展开）
> **一句话**：Filter 拦所有请求、最早；Interceptor 在 MVC 内有 HandlerMethod；AOP 只管方法。
>
> **骨架**
>
> 1. Filter：Servlet 规范，拦所有请求（含静态资源），最早
> 2. Interceptor：MVC 层、Handler 前后，能拿 HandlerMethod
> 3. AOP：方法级，拦任意 Bean 方法，不限 Web 请求
> 4. 顺序：Filter → preHandle → AOP → Controller
> 5. 鉴权常放拦截器/AOP：能拿注解与方法参数
>
> **细节**
>
> - 所属：Filter 是 Servlet 规范（在 `DispatcherServlet` 之前）；Interceptor 是 Spring MVC（`DispatcherServlet` 内、Handler 前后）；AOP 是 Spring AOP。
> - 作用范围：Filter 所有请求；Interceptor Controller 请求；AOP 任意 Bean 方法。
> - 能否拿到方法信息：Filter 否；Interceptor 能（HandlerMethod）；AOP 能（Method + 参数）。
> - 典型用途：Filter 做编码、跨域、XSS 过滤、请求日志；Interceptor 做登录校验、权限、日志；AOP 做事务、缓存、幂等、限流。
> - 执行顺序：Filter → `Interceptor.preHandle` → AOP → Controller → AOP → `Interceptor.postHandle`/`afterCompletion` → Filter。
> - 简历里「自定义注解 + AOP 做角色鉴权」属于 AOP 层，能拿到方法上的注解参数；如果只是拦 URL 用拦截器更轻。
> - 拦截器里抛异常不会回滚事务（事务在 Service 层），这也是鉴权通常前置到拦截器/AOP 的原因。
> - 统一登录态校验用 Filter 也完全够用，且能覆盖非 MVC 的请求；只有要拿到方法/注解做细粒度鉴权，才需要拦截器或 AOP。
>
> **口诀**：Filter 在外层管请求，Interceptor 在 MVC 层管 Handler，AOP 在方法层管 Bean。

#### 追问：为什么鉴权通常放在拦截器或 AOP，而不是 Filter？

Filter 只有 `HttpServletRequest`，拿不到方法与注解（如 `@RequireRole("ADMIN")`）；拦截器能拿 HandlerMethod，AOP 能拿方法参数。

## 六、MyBatis

### Q038 ★★★ 极高 #{} 和 ${} 的区别？

> [!question]- 答案（先默背，再展开）
> **一句话**：`#{}` 是预编译占位符变 `?`、能防注入；`${}` 是字符串直拼、有注入风险；能用 `#{}` 就用。
>
> **骨架**
>
> 1. `#{}` → `?` + PreparedStatement，防 SQL 注入
> 2. `${}` 原样拼进 SQL，有注入风险
> 3. `#{}` 按参数类型做 JDBC 推断，字符串自动加引号
> 4. `#{}` 可指定 `javaType`/`jdbcType`/`typeHandler`
> 5. `${}` 只用于表名、列名、ORDER BY、LIMIT 偏移
> 6. 用 `${}` 必须在 Java 层做白名单校验
>
> **细节**
>
> - `#{}` 会按参数类型做 JDBC 类型推断，字符串自动加引号；`${}` 不加引号，所以字符串要自己写 `'${xxx}'`。
> - `#{}` 可以指定 `javaType`、`jdbcType`、`typeHandler`；`${}` 不行。
> - `${}` 的合法场景：动态表名、动态列名、ORDER BY 字段、LIMIT 偏移 —— 这些是 SQL 结构的一部分，无法用 `?` 占位。
> - 用 `${}` 时必须在 Java 层做白名单校验（表名/字段名枚举），绝不能直接透传前端参数。
> - 面试延伸：`ORDER BY ${sortField}` 是最常见的注入点，正确做法是枚举校验，所以要白名单。
>
> **口诀**：#{} 预编译防注入，${} 直接拼；${} 只用于表名列名排序，必须白名单。

#### 追问：为什么 ORDER BY 不能用 #{}？

`#{}` 会变成 `?`，而预编译参数只能绑值，不能绑标识符/关键字等 SQL 结构；`ORDER BY ?` 会被当成按常量排序，语法也非法。所以只能拼字符串 + 白名单。

### Q039 ★★★ 高 MyBatis 的一级缓存和二级缓存？

> [!question]- 答案（先默背，再展开）
> **一句话**：一级是 SqlSession 级、默认开；二级是 namespace 级、默认关，跨 SqlSession 共享但易脏。
>
> **骨架**
>
> 1. 一级：SqlSession 级，默认开，`PerpetualCache` + HashMap
> 2. 二级：namespace 级，默认关，需 `cacheEnabled` + `<cache/>`
> 3. 一级失效：关闭、任意写、`clearCache()`、事务提交/回滚
> 4. 二级脏读：跨 namespace 的写不清别的 namespace
> 5. 生产基本不开二级，改用 Redis 自己控制
> 6. Spring 无事务时每次查询新 SqlSession，一级等于没有
>
> **细节**
>
> - 开启与命中：一级默认开，同一 SqlSession 内相同 SQL 与参数命中；二级需 `cacheEnabled=true` + Mapper 里加 `<cache/>` 才生效，跨 SqlSession 共享。
> - 一级缓存失效场景：SqlSession 关闭、执行了 insert/update/delete（任意写操作会清空整个一级缓存）、手动 `clearCache()`、事务提交/回滚（Spring 下每个事务一个 SqlSession）。
> - 二级缓存问题：跨 namespace 的写不会清空别的 namespace 的缓存，多表关联时容易读到脏数据；所以生产环境基本不开二级缓存，改用 Redis 自己控制。
> - 二级缓存需要实体实现 `Serializable`（可配置为内存引用，但默认可能序列化）。
> - Spring 集成下没有事务时每次查询都是新 SqlSession，一级缓存直接失效——这是「明明同一个方法为什么没命中缓存」的常见原因，也解释了「加了 `@Transactional` 之后某些查询行为变了」。
>
> **口诀**：一级 SqlSession 默认开，写就清空；二级 namespace 默认关，多表会脏，生产别开。

#### 追问：一级缓存和 Spring 事务有什么关系？

Spring 用 SqlSessionTemplate 管 SqlSession，同一事务内复用、一级缓存才生效；无事务（autocommit）时每个 Mapper 方法新开新关，缓存等于不存在。

### Q040 ★★★ 高 PageHelper 的分页原理？有什么坑？

> [!question]- 答案（先默背，再展开）
> **一句话**：MyBatis 插件 PageHelper 拦 `Executor.query`，先 count 再按方言 LIMIT。
>
> **骨架**
>
> 1. 拦截 `Executor.query`，参数放 ThreadLocal
> 2. 先执行 `SELECT COUNT(*)` 得到总数
> 3. 按数据库方言改写原 SQL 加上 LIMIT
> 4. 关键类：`PageInterceptor`、`Page`、`PageInfo`
> 5. 坑：`startPage` 必须紧跟第一条查询
> 6. 坑：复杂 SQL 的 count 慢或不准，可关自动 count
> 7. 坑：ThreadLocal 残留会污染后续请求
>
> **细节**
>
> - 原理链路：`PageHelper.startPage(pageNum, pageSize)` 把分页参数放进 ThreadLocal → 插件拦截到 query 时取出、清除 → 生成 count SQL 与分页 SQL。
> - 关键实现类：`PageInterceptor`（拦截）、`Page`（继承 ArrayList，携带 total/pages 等）、`PageInfo`（封装给前端）。
> - 坑 1（最经典）：`startPage` 必须紧跟第一条查询语句，中间不能插入其他查询，否则分页会作用到错误的那条 SQL 上（因为参数在 ThreadLocal 里，谁先执行谁消费）。
> - 坑 2：count 查询在复杂 SQL（多表 join、group by）下可能很慢或结果不准，可关掉自动 count（`pageHelper.count=false`）自己写 count。
> - 坑 3：ThreadLocal 没清理会污染后续请求（PageHelper 在 finally 里 clear，但如果查询抛异常前未消费，可能残留）。
> - 坑 4：和 foreach/复杂子查询混用偶发改写错误，需要看日志确认最终 SQL。
>
> **口诀**：插件拦 Executor，先 count 再 LIMIT，参数走 ThreadLocal，startPage 必须紧跟查询。

#### 追问：为什么用 PageHelper 而不是直接写 LIMIT？

优势是业务代码不感知分页、自动算 total 并适配方言；缺点是 ThreadLocal 隐式行为易踩坑、count SQL 未必最优，数据量大或复杂报表我更倾向手写 count + limit。

## 七、MySQL

### Q041 ★★★ 极高 为什么 MySQL 索引用 B+ 树而不是 B 树、红黑树、哈希？

> [!question]- 答案（先默背，再展开）
> **一句话**：B+ 树非叶子只存键，扇出大、树矮、IO 少；叶子用双向链表相连，范围查询顺序扫描。
>
> **骨架**
>
> 1. 非叶子只存键 → 单页约 1170 项，扇出极大、树更矮
> 2. 3 层可支撑约 2000 万行，查一行只要 3 次磁盘 IO
> 3. 叶子存整行（聚簇）或主键（二级），且双向链表相连
> 4. 哈希：等值 $O(1)$，不支持范围、排序、最左前缀
> 5. 红黑树：每节点只存一个键，树高 $\log_2 n$，千万行要 20 多层
> 6. B 树：非叶子也存数据，扇出小、树更高，范围查询要反复回溯
>
> **细节**
>
> - 对比哈希索引：等值查询 $O(1)$ 很快，但不支持范围查询、排序、最左前缀，还会因冲突退化
> - 对比红黑树/二叉搜索树：每个节点只存一个键，树高 $\log_2 n$，1000 万行要 20 多层，每层一次磁盘 IO，不可接受
> - 对比 B 树：B 树的非叶子节点也存数据，单页能放的键更少、树更高；且范围查询需要在树中反复上下移动
> - B+ 树叶子节点存完整行数据（聚簇索引）或主键值（二级索引），非叶子只存「索引列 + 子页指针」
> - 为什么是 3 层 ≈ 2000 万：InnoDB 页 16KB，一条索引项约 13 字节（bigint 8 + 指针 6，取整），一页约 1170 个；叶子页一行按 1KB 算可放 16 行
> - $1170 \times 1170 \times 16 \approx 2190$ 万行
>
> **口诀**：B+ 树矮胖 + 叶子有链表；3 层 = 1170×1170×16 ≈ 2000 万，3 次 IO 能查到。

#### 追问：为什么非叶子节点不存数据就能存更多？具体算一下。

存整行（1KB）一页仅 16 条、扇出 16；只存主键 + 6 字节指针，一页约 1170 个键，扇出翻 70 倍，树高 6 层降到 3 层。

### Q042 ★★★ 极高 聚簇索引和二级索引有什么区别？什么是回表？

> [!question]- 答案（先默背，再展开）
> **一句话**：聚簇索引叶子存整行、一表一个；二级索引叶子存索引列 + 主键，要整行就得回表。
>
> **骨架**
>
> 1. 聚簇索引 = 主键索引，叶子存整行，一张表只有一个
> 2. 选主键顺序：主键 → 第一个非空唯一索引 → 隐式 6 字节 row_id
> 3. 二级索引叶子存「索引列 + 主键值」
> 4. 回表 = 一次二级索引查询 + N 次聚簇索引查询（随机 IO）
> 5. 避免回表：覆盖索引，或直接用主键查询
> 6. MyISAM 非聚簇：索引与数据分离，叶子存行地址
>
> **细节**
>
> - InnoDB 必须有聚簇索引：有主键用主键；没主键找第一个非空唯一索引；都没有则隐式生成 6 字节 row_id
> - 回表代价：一次二级索引查询 + N 次聚簇索引查询（N = 命中行数），是随机 IO
> - 避免回表：用覆盖索引（查询的列全在索引里），或用主键查询
> - 为什么二级索引不直接存行数据：太占空间、维护成本高（每次更新都要改所有索引的行数据副本）
> - MyISAM 是非聚簇索引，索引和数据分离，叶子存的是行地址
>
> **口诀**：聚簇索引叶子存整行，二级索引叶子存主键；拿主键再查一次就是回表。

#### 追问：为什么推荐用自增主键而不是 UUID？

自增顺序写入，B+ 树只右侧追加、页分裂少；UUID 随机写页分裂频繁，36 字节 vs 8 字节使二级索引膨胀；无序 ID 可用雪花算法（bigint）。

### Q043 ★★★ 高 什么是覆盖索引？怎么判断用上了？

> [!question]- 答案（先默背，再展开）
> **一句话**：查询要的列全在索引里、不用回表就是覆盖索引，EXPLAIN 的 Extra 出现 `Using index` 即命中。
>
> **骨架**
>
> 1. 定义：需要的列全部能从索引取到，无需回表
> 2. 判断：EXPLAIN 的 Extra 出现 `Using index`
> 3. 例：`idx_name_age` 查 `name, age` 覆盖
> 4. 价值：省回表，减少随机 IO 与锁竞争
> 5. 坑：`SELECT *` 几乎不可能覆盖索引
> 6. 区分：`Using index` 覆盖，ICP 仍会回表
>
> **细节**
>
> - 例子：`idx_name_age(name, age)`，查 `SELECT name, age FROM t WHERE name = 'x'` 就是覆盖索引
> - 价值：省掉回表，减少随机 IO 与锁竞争，是最高性价比的优化手段之一
> - 坑：`SELECT *` 几乎不可能覆盖索引；把常用查询列加进联合索引可以做「索引覆盖优化」
> - 区分：`Using index` 是覆盖索引；`Using index condition` 是索引下推（ICP），仍可能回表，两者不同
>
> **口诀**：要的列全在索引里 = 覆盖索引 = Using index；SELECT \* 永远不是。

#### 追问：Using index 和 Using index condition 有什么区别？

`Using index` 是不回表的覆盖索引；`Using index condition` 是索引下推，引擎层先用索引列过滤减少回表行数，但仍要回表取列。

### Q044 ★★★ 极高 什么是最左前缀原则？哪些情况索引会失效？

> [!question]- 答案（先默背，再展开）
> **一句话**：联合索引 (a,b,c) 按 a、b、c 依次排序，条件须从最左列起且不跳列；函数、隐式转换、前导 % 等会让索引失效。
>
> **骨架**
>
> 1. (a,b,c) 先按 a、再按 b、再按 c 排序
> 2. 能用：a、a,b、a,b,c、a+c（c 只靠 ICP 过滤）
> 3. 不能用：b、c、b,c（跳过最左列）
> 4. 失效：函数/运算包列、隐式类型转换、`LIKE '%x'` 前导模糊
> 5. 失效：OR 连非索引列、范围查询之后的列
> 6. `!=`、`NOT IN` 看优化器成本估算，不能一概而论
>
> **细节**
>
> - 能用：a、a,b、a,b,c、a + c（c 用不上索引但 a 能用，ICP 可能帮上忙）
> - 不能用：b、c、b,c（跳过最左列）
> - 失效 1：`WHERE DATE(create_time) = '2024-01-01'` → 改成范围 `create_time >= '2024-01-01' AND < '2024-01-02'`
> - 失效 2：`WHERE phone = 13800000000`（phone 是 varchar，传数字）→ 隐式类型转换，索引失效并可能扫描全表
> - 失效 3：`WHERE name LIKE '%张%'` → 无法用索引，只能改为前缀 `'张%'` 或走全文/ES
> - 失效 4：`WHERE a = 1 OR b = 2` 且 b 无索引 → 全表扫描
> - 失效 5：范围查询后的列失效——`WHERE a > 1 AND b = 2`，(a,b) 索引中 b 用不上（5.6+ 可用 ICP 过滤，但仍不回表优化）
> - 不失效的例外：`!=`、`NOT IN` 是否失效取决于优化器对回表率与全表扫描成本的估算，不能一概而论
>
> **口诀**：最左不跳列；函数、类型转换、前导 %、OR、范围后续列——五个失效点。

#### 追问：为什么隐式类型转换会让索引失效？

索引按排序规则（collation）建；varchar 列与数字比较时 MySQL 会转索引列，等于加 `CAST` 破坏有序性只能全表扫，int 列 vs 字符串则转常量仍可用。

### Q045 ★★★ 高 EXPLAIN 关键字段怎么看？

> [!question]- 答案（先默背，再展开）
> **一句话**：看 type/key/rows/Extra/key_len，type 到 index 或 ALL 就该优化。
>
> **骨架**
>
> 1. type：访问类型，衡量好坏，`index`/`ALL` 要优化
> 2. key：实际用的索引，NULL 说明没走索引
> 3. rows：预估扫描行数，结合 filtered 估算实际返回
> 4. Extra：是否回表、排序、临时表
> 5. key_len：联合索引用到了几列
> 6. type 序：const 最好、ALL 最差
>
> **细节**
>
> - type 好坏排序：system > const > eq_ref > ref > range > index > ALL。出现 index（全索引扫描）和 ALL（全表扫描）就要优化
> - key 为 NULL 说明没走索引；possible_keys 有但 key 为 NULL 说明优化器放弃了它（常因回表率太高）
> - Extra 常见值：Using index（覆盖索引，好）、Using where（服务层过滤）、Using temporary（临时表，常见于 GROUP BY）、Using filesort（额外排序）、Using index condition（ICP）
> - rows 是估算值不是精确值，结合 filtered 列可估算实际返回行数
> - 进阶：EXPLAIN ANALYZE（8.0.18+）真实执行并给出实际耗时与行数，EXPLAIN FORMAT=JSON 能看到成本模型细节
>
> **口诀**：type 看访问方式，key 看有没有用索引，rows 看扫多少，Extra 看回表排序临时表。

#### 追问：type = index 和 ALL 有什么区别？哪个更好？

ALL 读聚簇索引全部叶子页（整行）；index 只读某二级索引全部叶子，数据量小得多，但仍是全量扫描、无法快速定位。两者都要优化，index 更便宜。

### Q046 ★★★ 极高 事务的 ACID 是怎么实现的？

> [!question]- 答案（先默背，再展开）
> **一句话**：A 靠 undo log 回滚，D 靠 redo log 重放，I 靠锁 + MVCC，C 是三者共同保证的目标。
>
> **骨架**
>
> 1. A 原子性 → undo log 记录反向操作
> 2. D 持久性 → redo log（WAL，先写日志再写数据页）
> 3. I 隔离性 → 锁（行锁/间隙锁）+ MVCC 快照读
> 4. C 一致性 → 是结果不是机制，由 A、I、D 共同保证
> 5. redo 是物理日志（某页某偏移改成什么），顺序写、成本低
> 6. undo 存旧版本，既回滚也供 MVCC 版本链读
>
> **细节**
>
> - undo log：记录数据的旧版本，既用于回滚（原子性），也用于 MVCC 的版本链读取
> - redo log：物理日志，记录「某页某偏移改成了什么」，顺序写，保证崩溃后能重放恢复（持久性）
> - 锁：行锁/间隙锁保证并发写不互相污染；MVCC 让读不加锁也能读一致性快照
> - 一致性是「结果」，不是某个机制：转账前后总额不变，需要应用层 + 数据库共同保证（如约束、事务）

> - 面试加分点：先写 redo log 再刷脏页（WAL）是因为 redo 是顺序写、成本低，而数据页是随机写；崩溃时用 redo 重放未刷盘的事务
> - 落盘参数：事务提交只需 redo 落盘（`innodb_flush_log_at_trx_commit=1`），数据页异步刷，这就是 InnoDB 的 WAL（Write-Ahead Logging）
>
> **口诀**：A 靠 undo，D 靠 redo，I 靠锁 + MVCC，C 是目的。

#### 追问：为什么需要 redo log，直接写数据页不行吗？

InnoDB 按 16KB 页读写，直接改页是随机写；redo 顺序追加，提交只需它落盘，数据页异步刷，崩溃重放即 WAL。

### Q047 ★★★ 极高 四种隔离级别分别解决什么问题？MySQL 默认是哪个？

> [!question]- 答案（先默背，再展开）
> **一句话**：RU 脏读、RC 解脏读、RR 解不可重复读（MySQL 默认）、串行化全解；RR 靠 MVCC + 间隙锁基本消幻读。
>
> **骨架**
>
> 1. RU：脏读、不可重复读、幻读都可能
> 2. RC：解决脏读，仍有不可重复读、幻读
> 3. RR（InnoDB 默认）：解决不可重复读，幻读基本不可能
> 4. 串行化：三类全解决，读写加锁、性能最差
> 5. 脏读 = 读到未提交；不可重复读 = 两次读同一行结果不同
> 6. 幻读 = 两次范围查询行数不同
> 7. 默认 RR：历史原因 + statement 复制更安全
>
> **细节**
>
> - RU：脏读可能、不可重复读可能、幻读可能
> - RC：脏读不可能、不可重复读可能、幻读可能
> - RR（默认）：脏读不可能、不可重复读不可能、幻读在 InnoDB 下基本不可能
> - 串行化：脏读、不可重复读、幻读全部不可能
> - 脏读：读到了别的事务未提交的数据
> - 不可重复读：同一事务内两次读同一行，结果不同（别人改了并提交）
> - 幻读：同一事务内两次范围查询，行数不同（别人插入并提交）
> - 串行化：读加共享锁、写加排他锁，等于串行执行，性能最差
> - 为什么 MySQL 默认 RR 而 Oracle 默认 RC：历史与主从复制（statement 格式下 RR 更安全），RR 配合 MVCC 性能也不错
>
> **口诀**：RU 脏、RC 不重复、RR 不幻、串行全解决；MySQL 默认 RR。

#### 追问：RR 和 RC 在加锁上有什么不同？

RC 每条 SQL 执行完即释放行锁、无间隙锁，并发高但可能幻读；RR 行锁持有到事务结束并用间隙锁防幻读，并发低、死锁更多。

### Q048 ★★★ 极高 MVCC 的原理是什么？ReadView 里有什么？

> [!question]- 答案（先默背，再展开）
> **一句话**：每行隐藏 DB_TRX_ID 与 DB_ROLL_PTR 串起版本链，ReadView 判断哪个版本可见。
>
> **骨架**
>
> 1. 隐藏列：DB_TRX_ID + DB_ROLL_PTR（版本链指针）
> 2. 版本链：undo log 把每次修改的旧值串成链表
> 3. ReadView 四字段：m_ids/min/max/creator
> 4. 可见性：< min 可见，≥ max 不可见，居中看 m_ids
> 5. RC 每次 SELECT 新建 ReadView，RR 只第一次建、之后复用
> 6. 快照读走 MVCC；当前读走锁 + 最新版本
>
> **细节**
>
> - 版本链：undo log 把每次修改的旧值串成链表，DB_ROLL_PTR 就是链指针
> - ReadView 四个核心字段：m_ids（活跃事务 id 集合）、min_trx_id（最小活跃事务 id）、max_trx_id（下一个将分配的事务 id）、creator_trx_id（当前事务 id）
> - 可见性判断：行的 trx_id < min_trx_id → 可见（已提交）；≥ max_trx_id → 不可见（ReadView 之后才开的事务）；落在中间则看是否在 m_ids 里，在里面说明还活跃 → 不可见，不在 → 可见
> - RC 与 RR 的唯一区别：RC 每次 SELECT 都新建 ReadView（所以能看到别人新提交的数据）；RR 只在第一次 SELECT 时建一次 ReadView，之后复用（所以可重复读）
> - 快照读（普通 SELECT）走 MVCC；当前读（`SELECT ... FOR UPDATE`、UPDATE、DELETE）走锁 + 读最新版本
>
> **口诀**：版本链 + ReadView；RC 每次建、RR 建一次；四个字段记 m_ids/min/max/creator。

#### 追问：MVCC 能解决幻读吗？

不能完全解决。MVCC 只对快照读有效，看不到新插入的行；当前读要靠间隙锁（Gap Lock）阻止插入。InnoDB 的 RR 两者配合才基本消除幻读。

### Q049 ★★★ 高 有哪些锁？间隙锁和临键锁是什么？

> [!question]- 答案（先默背，再展开）
> **一句话**：行锁分记录锁、间隙锁（仅 RR）、临键锁（记录 + 前间隙，RR 默认单位），另有表级意向锁 IS/IX。
>
> **骨架**
>
> 1. 粒度：表锁 / 行锁
> 2. 记录锁：锁索引记录，如 `WHERE id = 1 FOR UPDATE`
> 3. 间隙锁：锁开区间 (1,5)，防插入、仅 RR 存在，彼此不互斥
> 4. 临键锁 = 记录锁 + 前面的间隙锁，左开右闭 (1,5]
> 5. 意向锁 IS/IX：表级标记，加表锁时快速判断有无行锁
> 6. 加锁规则：唯一等值命中→记录锁；未命中→间隙锁；范围/非唯一→临键锁
> 7. 死锁高发：RR 间隙锁 + 不同加锁顺序
>
> **细节**
>

> - 记录锁（Record Lock）：`WHERE id = 1 FOR UPDATE` 锁住 id=1 这条记录
> - 间隙锁（Gap Lock，只存在于 RR）：锁住 (1, 5) 这个开区间，防止别的事务插入 id=3，从而防幻读；间隙锁之间不互斥，两个事务可同时持有同一间隙的间隙锁
> - 临键锁（Next-Key Lock = 记录锁 + 前面的间隙锁，RR 默认加锁单位）：左开右闭区间 (1, 5]，RR 下范围查询默认加这个
> - 意向锁：表级，IS（打算加共享行锁）、IX（打算加排他行锁），作用只是让「加表锁」时能快速判断有没有行锁，避免逐行检查
> - 加锁规则（简化版）：唯一索引等值命中 → 退化为记录锁；唯一索引等值未命中 → 间隙锁；非唯一索引/范围 → 临键锁
> - 死锁高发点：RR 下的间隙锁 + 不同加锁顺序
>
> **口诀**：记录锁锁行、间隙锁锁空、临键锁 = 记录 + 左间隙；意向锁是表级「我要加行锁」的标记。

#### 追问：为什么 RR 下「唯一索引等值查询命中」只加记录锁而不加间隙锁？

唯一索引等值最多命中一行，不加间隙锁就能防幻读，这是 InnoDB 的优化；范围查询或非唯一索引必须用临键锁（Next-Key Lock）。

### Q050 ★★★ 高 redo log、undo log、binlog 有什么区别？为什么要两阶段提交？

> [!question]- 答案（先默背，再展开）
> **一句话**：redo 管崩溃恢复、undo 管回滚与 MVCC、binlog 管复制备份；两阶段提交保两者一致。
>
> **骨架**
>
> 1. redo：引擎层物理页修改，循环写、固定大小，崩溃恢复
> 2. undo：引擎层反向逻辑操作，追加写，回滚 + MVCC
> 3. binlog：Server 层逻辑 SQL/行变更，追加、可归档，复制 + 恢复
> 4. 2PC：redo prepare → binlog → redo commit
> 5. 恢复：prepare + binlog 完整→提交，否则回滚
> 6. 不 2PC 的后果：主库已提交但 binlog 缺失 → 从库丢数据
> 7. binlog 格式：STATEMENT / ROW（推荐）/ MIXED
>
> **细节**
>
> - redo log：InnoDB 引擎层，物理页修改，循环写、固定大小，作用是崩溃恢复（持久性）
> - undo log：InnoDB 引擎层，反向逻辑操作，追加写，作用是回滚 + MVCC
> - binlog：Server 层，逻辑 SQL / 行变更，追加写、可归档，作用是主从复制、备份恢复
> - 两阶段提交流程：① 写 redo log 并标记 prepare；② 写 binlog；③ 写 redo log 标记 commit
> - 崩溃恢复判断：redo 是 prepare 且 binlog 完整 → 提交；redo 是 prepare 但 binlog 不完整 → 回滚
> - 为什么需要：如果先写 redo 后写 binlog 且中间崩溃，主库已提交但 binlog 没有，从库就会丢数据，主从不一致
> - binlog 格式：STATEMENT（记 SQL，可能不一致）、ROW（记行变更，推荐）、MIXED
> - 组提交（group commit）：多个事务的 binlog 一起 fsync，提升吞吐
>
> **口诀**：redo 管崩溃恢复（物理），undo 管回滚与 MVCC（逻辑），binlog 管复制与备份（Server 层）；两阶段提交保两者一致。

#### 追问：innodb_flush_log_at_trx_commit 和 sync_binlog 怎么配？

都设 1 即「双 1」：每次提交 redo 与 binlog 都刷盘，最安全但慢，金融级必须；可容忍极少丢数据时设 2 / 100 折中，绝不设 0。

### Q051 ★★★ 极高 慢 SQL 怎么优化？给出完整套路。

> [!question]- 答案（先默背，再展开）
> **一句话**：定位 → EXPLAIN 找 type=ALL、key=NULL 的点 → 优化索引 → 改写 SQL → 改架构。
>
> **骨架**
>
> 1. 定位：慢查询日志 / performance_schema / APM
> 2. EXPLAIN：找 type=ALL、key=NULL、rows 大
> 3. 索引：加/改联合索引、覆盖索引、消除索引失效
> 4. SQL：去 `SELECT *`、深分页改游标、拆大事务、IN 改 join
> 5. 架构：缓存、读写分离、分库分表、异步化
> 6. 索引优先级：WHERE/JOIN/ORDER BY/GROUP BY 列
>
> **细节**
>

> - 五步：① 定位（慢查询日志 / performance_schema / APM）② `EXPLAIN` 看 type=ALL、key=NULL、rows 过大、`Using filesort`/`Using temporary` ③ 优化索引（加/改联合索引、覆盖索引、消除索引失效）④ 优化 SQL（避免 `SELECT *`、深分页改游标、大事务拆分、IN 改 join）⑤ 改架构（缓存、读写分离、分库分表、异步化）
> - 慢查询日志：`slow_query_log=ON`，`long_query_time=1`，用 mysqldumpslow 或 pt-query-digest 聚合分析

> - 加索引优先级：WHERE / JOIN / ORDER BY / GROUP BY 涉及的列，按区分度高的在前
> - 优化器选错索引：统计信息过期用 `ANALYZE TABLE` 更新，或用 `FORCE INDEX` 验证是否真是优化器选错
> - 排序优化：ORDER BY 尽量走索引顺序，避免 filesort；ORDER BY 与 WHERE 用同一个联合索引可避免排序
> - 大表 DDL：用 pt-online-schema-change 或 MySQL 8.0 的 `ALGORITHM=INPLACE`，避免长时间锁表
> - 打回开发的口径：单表超千万行、单 SQL 扫描行数超百万、单事务超 1 秒，都是要治理的信号
>
> **口诀**：定位 → explain → 索引 → SQL 改写 → 架构；先看 rows 和 type，再想加什么索引。

#### 追问：EXPLAIN 显示 key 有索引但查询还是很慢，可能是什么原因？

① 优化器选错索引（统计信息过期）② 回表巨大且无覆盖索引 ③ 区分度低 ④ 锁等待或 Buffer Pool 小 ⑤ 排序临时表开销。

### Q052 ★★★ 高 深分页为什么慢？怎么优化？

> [!question]- 答案（先默背，再展开）
> **一句话**：`LIMIT 1000000, 10` 要先扫描并丢弃前 100 万行，代价与偏移量成正比；用游标分页或延迟关联。
>
> **骨架**
>
> 1. 慢因：先扫 offset 行再丢弃，只留 10 行
> 2. 游标：`WHERE id > 上页最大 id LIMIT 10`
> 3. 延迟关联：子查询用覆盖索引取主键，再 join 回表
> 4. 延迟关联把 100 万次随机 IO 降为 10 次
> 5. 游标限制：只能上下页、不能跳页，排序字段须唯一有序
> 6. 业务兜底：限制最大页码 + 搜索结果上限
> 7. count 也贵：可缓存总数或用近似值
>
> **细节**
>
> - 优化 ①：游标/延迟关联——`WHERE id > 上一页最大 id ORDER BY id LIMIT 10`
> - 优化 ②：子查询先取主键再关联——`SELECT * FROM t JOIN (SELECT id FROM t ORDER BY id LIMIT 1000000, 10) x USING(id)`
> - 延迟关联的本质：让子查询走覆盖索引只取主键（不用回表），再用这 10 个主键回表，把 100 万次随机 IO 降为 10 次
> - 游标分页的限制：只能「上一页/下一页」，不能跳页；且排序字段必须唯一且有序
> - 业务层限制：大多数产品不需要跳到第 10 万页，直接限制最大页码 + 搜索结果上限，比技术优化更划算
> - 分页 count 也贵：`SELECT COUNT(*)` 在无索引条件时要全表扫，可以缓存总数或用近似值
>

> **口诀**：深分页慢在「扫描丢弃」；延迟关联借覆盖索引，游标分页彻底 O(1)。

#### 追问：为什么 COUNT(\*) 比 COUNT(字段) 快？

`COUNT(*)` 走最小的二级索引统计行数、不判 NULL；`COUNT(字段)` 要读字段判 NULL，无索引还得回表，MySQL 专门优化过。

### Q053 ★★★ 极高 索引怎么设计？联合索引的字段顺序怎么定？

> [!question]- 答案（先默背，再展开）
> **一句话**：区分度高的列在前、等值列在前范围/排序列在后、尽量覆盖索引，单表索引控制在 5–6 个。
>
> **骨架**
>
> 1. 原则一：区分度高的列在前，过滤掉最多行
> 2. 原则二：WHERE 等值条件在前，范围/排序列在后
> 3. 原则三：高频查询尽量走覆盖索引
> 4. 数量：单表 5–6 个，控制写入放大与空间
> 5. (a,b,c)：a、b 等值在前、c 排序在最后
> 6. 区分度近 1 才适合建索引
> 7. 前缀索引省空间；一个联合索引顶多个单列索引；注意冗余索引
>
> **细节**
>
> - 联合索引顺序：(a, b, c)，若查询是 `a = ? AND b = ? ORDER BY c`，则 a、b 等值在前、c 在最后，这样能同时用到过滤与排序
> - 区分度：`COUNT(DISTINCT col) / COUNT(*)`，越接近 1 越适合做索引（如手机号、订单号）；性别这种小于 0.1 的列没必要单独建索引
> - 前缀索引：长字符串（如 URL、标题）用 `INDEX(url(20))`，在选择性可接受的前提下省空间
> - 最左前缀的利用：就算查询只用到 a，(a,b,c) 也能用；所以「一个联合索引顶多个单列索引」
> - 冗余索引：已有 (a,b) 就不需要 (a)；(a,b) 与 (b,a) 是不同索引，按查询模式选一个
> - 注意：UPDATE/DELETE 的 WHERE 也依赖索引，别只优化查询
>
> **口诀**：区分度高的在前，等值在前范围在后，覆盖索引优先，索引别超 5 个。

#### 追问：为什么索引不是越多越好？

每个索引都是一棵 B+ 树占磁盘与 Buffer Pool；增删改都要维护全部索引，写入放大；优化器可选空间变大可能选错；频繁更新列加剧页分裂。

## 八、Redis

### Q054 ★★★ 极高 Redis 为什么快？为什么用单线程？

> [!question]- 答案（先默背，再展开）
> **一句话**：纯内存 + epoll + 单线程免锁免切换 + 高效结构（SDS/跳表/listpack）；单线程只指命令执行。
>
> **骨架**
>
> 1. 纯内存：纳秒级读写，比磁盘快几个数量级
> 2. epoll：一个线程管大量连接，事件驱动，无「一连接一线程」开销
> 3. 单线程：无锁、无并发安全问题、CPU 缓存友好、命令天然原子
> 4. 结构：SDS、跳表、listpack
> 5. 边界：慢命令阻塞全局（`KEYS *`、大 key `DEL`）
> 6. 6.0 IO 多线程：只管 socket 读写与协议解析，命令执行仍单线程
>
> **细节**
>
> - 内存操作：数据在内存里，读写耗时是纳秒级，比磁盘快几个数量级
> - epoll：一个线程管理大量连接，事件驱动，没有「一连接一线程」的阻塞与切换开销
> - 单线程的好处：无需加锁、无并发安全问题、CPU 缓存友好、命令原子性天然保证
> - 单线程的边界：慢命令会阻塞全局（`KEYS *`、`FLUSHALL`、大 key 的 `HGETALL`、`DEL` 大集合），生产要禁用或用 `SCAN` 替代，删除大 key 用 `UNLINK`
> - 6.0 的多线程：只用于 socket 读写与协议解析（io-threads），命令执行仍是单线程，因此不改变「命令原子性」的语义
>
> **口诀**：内存 + epoll + 单线程无锁 + 好数据结构；命令执行永远单线程。

#### 追问：既然单线程，Redis 怎么会成为性能瓶颈？

① 网络带宽/CPU 花在协议解析与序列化（6.0 因此加 IO 多线程）② 慢命令阻塞（大 key、KEYS、复杂 Lua）。真正写瓶颈常是单核打满。

### Q055 ★★★ 极高 Redis 有哪些数据结构？底层编码是什么？

> [!question]- 答案（先默背，再展开）
> **一句话**：五基础 String/Hash/List/Set/ZSet + 四扩展 Bitmap/HLL/Geo/Stream。
>
> **骨架**
>
> 1. 五种基础：String、Hash、List、Set、ZSet
> 2. 四扩展：Bitmap、HLL、Geo、Stream
> 3. String：int/embstr/raw（SDS），缓存/计数/锁
> 4. Hash：listpack→hashtable；List：→quicklist
> 5. ZSet→skiplist+dict；Set：intset→hashtable
> 6. ZSet = 跳表（范围/排序）+ 字典（按成员查分数 $O(1)$）
> 7. 7.0 起小对象编码统一 listpack（替代 ziplist）
>
> **细节**
>
> - String：int / embstr / raw（SDS）——缓存对象、计数器、分布式锁、限流
> - Hash：listpack → hashtable——存对象字段（用户信息）、购物车
> - List：listpack → quicklist——消息队列、最新列表、栈/队列
> - Set：intset → listpack → hashtable——去重、共同好友（交集）
> - ZSet：listpack → skiplist + dict——排行榜、延时队列（score 时间戳）
> - Bitmap：String 的位操作——签到、在线状态、布隆过滤器
> - HyperLogLog：概率算法——UV 统计（误差 0.81%，12KB 固定）
> - Stream：支持消费组、ACK——消息队列
> - SDS（简单动态字符串）：记录 len 和 free，$O(1)$ 取长度、二进制安全、预分配减少扩容
> - ZSet 用跳表 + 字典：字典保证 $O(1)$ 按成员查分数，跳表保证 $O(\log n)$ 按分数范围查与排序
> - 为什么用跳表不用红黑树：跳表实现简单、范围查询天然有序链表、并发场景更好改（Redis 单线程其实无所谓，但代码更简洁）
> - 版本注意：Redis 7.0 起 Hash/List/ZSet 的小对象编码统一为 listpack（替代 ziplist）
>
> **口诀**：五基础 + 四扩展；ZSet = 跳表 + 字典；Bitmap 省空间，HLL 算 UV。

#### 追问：跳表和红黑树都能做有序结构，为什么 ZSet 选跳表？

① 跳表底层是有序链表，`ZRANGE` 定位后顺链走；红黑树要中序遍历 ② 插删只改局部指针、不用旋转 ③ 层数概率 p 可调。

### Q056 ★★★ 高 Redis 的持久化机制？RDB 和 AOF 怎么选？

> [!question]- 答案（先默背，再展开）
> **一句话**：RDB 快照体积小恢复快但会丢最后一段，AOF 追加日志更安全但文件大恢复慢；生产用混合持久化。
>
> **骨架**
>
> 1. RDB：二进制快照，体积小、恢复快、可能丢最后一段
> 2. AOF：命令追加日志，可配 fsync、更安全、文件大、恢复慢
> 3. RDB 触发：`BGSAVE`（fork）、`save 900 1`
> 4. fork 代价：短暂阻塞 + COW 下大量写入内存翻倍
> 5. AOF fsync：always / everysec（默认）/ no
> 6. AOF 重写：`BGREWRITEAOF` 用最小命令集，解决膨胀
> 7. 4.0+ 混合：先 RDB 快照，再重放 AOF 增量
>
> **细节**
>
> - RDB 触发：SAVE（阻塞主线程，禁用）、BGSAVE（fork 子进程）、配置 `save 900 1` 等
> - fork 的代价：fork 本身会短暂阻塞，且写时复制（COW）在大量写入时会翻倍占用内存，所以单机内存不要超过物理内存的一半

> - AOF 三种 `appendfsync`：always（每条命令都刷盘，最安全最慢）、everysec（每秒刷，默认，最多丢 1 秒）、no（交给 OS，最快但可能丢很多）
> - AOF 重写：`BGREWRITEAOF` 用最小命令集重写，解决 AOF 膨胀；`auto-aof-rewrite-percentage` 控制触发
> - 4.0+ 混合持久化：`aof-use-rdb-preamble yes`，重启时先加载 RDB 部分再重放 AOF 增量，兼顾速度与安全
> - 选择口径：纯缓存可以只开 RDB 甚至不持久化（从库重建）；有业务数据必须开 AOF everysec + RDB 备份
>
> **口诀**：RDB 快照快恢复但会丢，AOF 日志安全但慢；生产用混合持久化。

#### 追问：BGSAVE 时主线程还能处理请求吗？为什么？

能。fork 出子进程持有 fork 时刻的内存快照并负责写盘，主线程继续服务；但 fork 拷贝页表会阻塞，父进程写数据触发 COW 额外占内存。

### Q057 ★★★ 极高 Redis 的过期删除策略和内存淘汰策略？

> [!question]- 答案（先默背，再展开）
> **一句话**：过期删除用惰性 + 定期组合（不保证立即删），内存满按 `maxmemory-policy` 从 8 种策略里淘汰。
>
> **骨架**
>
> 1. 惰性删除：访问时检查过期，不访问的 key 永远占内存
> 2. 定期删除：每 100ms 随机抽查过期 key，耗时不超过 25%
> 3. 8 种 = 4 策略 × allkeys/volatile
> 4. LRU 近似：采样 N 个 key 淘汰最久未用
> 5. LFU：按访问频次淘汰，4.0 引入，抗批量扫描冲掉热点
> 6. volatile-* 只淘汰有过期时间的 key
> 7. 生产：纯缓存 allkeys-lru；重要数据 volatile-lru
>
> **细节**
>
> - 惰性删除：访问 key 时检查是否过期，过期就删。缺点：不访问的 key 永远占内存
> - 定期删除：每 100ms 随机抽查一部分设置了过期时间的 key，删掉过期的，限制耗时不超过 25%
> - 淘汰策略共 8 种：noeviction、allkeys-lru、allkeys-lfu、allkeys-random、volatile-lru、volatile-lfu、volatile-random、volatile-ttl
> - LRU（最近最少使用）：Redis 用近似 LRU（采样 maxmemory-samples 个 key，淘汰最久未使用的），不维护完整链表以省内存
> - LFU（最不经常使用）：按访问频次淘汰，4.0 引入，适合「偶发批量扫描会冲掉热点」的场景
> - volatile-* 只淘汰设置了过期时间的 key；allkeys-* 淘汰所有 key
> - 生产建议：纯缓存用 allkeys-lru 或 allkeys-lfu；有重要数据用 volatile-lru 并配合持久化
>
> **口诀**：过期 = 惰性 + 定期；淘汰 8 种 = 4 策略 ×（allkeys/volatile）+ noeviction。

#### 追问：为什么 Redis 的 LRU 是「近似」的？有什么影响？

完整双向链表每次访问都要移动节点、加锁，内存 CPU 开销大；改为采样 N 个 key 淘汰最久未用，可能漏掉实际还热的 key。

### Q058 ★★★ 极高 缓存穿透、缓存击穿、缓存雪崩分别是什么？怎么解决？

> [!question]- 答案（先默背，再展开）
> **一句话**：穿透查不存在的数据、缓存与 DB 都没有；击穿是热点 key 失效；雪崩是大批 key 同时失效。
>
> **骨架**
>
> 1. 穿透：数据不存在，缓存永不命中 → 空值 + 布隆 + 参数校验/限流
> 2. 击穿：单热点 key 失效瞬间 → 互斥锁重建 / 逻辑过期 / 永不过期
> 3. 雪崩：大批 key 失效或 Redis 挂 → 随机 TTL + 多级缓存
> 4. 布隆：说不存在一定准，说存在可能误判；删除困难
> 5. 互斥锁：`SETNX` 抢锁 → 查 DB 回填 → 重试
> 6. 逻辑过期：value 存 expireTime，过期打标记异步刷新、返回旧值
> 7. 兜底：Caffeine 本地缓存挡住绝大部分请求
>
> **细节**
>
> - 穿透：数据不存在、缓存永远不命中 → ① 缓存空值（短 TTL）② 布隆过滤器提前拦截 ③ 接口参数校验、限流
> - 击穿：单个热点 key 失效瞬间 → ① 互斥锁/分布式锁重建缓存 ② 逻辑过期（不设 TTL，异步刷新）③ 热点永不过期
> - 雪崩：大量 key 同时失效 / Redis 故障 → ① TTL 加随机值打散 ② 多级缓存（本地 + Redis）③ 集群高可用（哨兵/Cluster）④ 熔断降级、限流
> - 布隆过滤器：用多个哈希函数映射到位数组，判断「不存在」一定准确，判断「存在」可能误判，适合做「白名单前置拦截」；删除困难，可用 Counting Bloom 或定时重建
> - 击穿的互斥锁写法：缓存未命中 → `SETNX` 抢锁 → 抢到的查 DB 并回填 → 没抢到的短暂 sleep 后重试读缓存
> - 逻辑过期：value 里存 expireTime，读到过期就打标记异步刷新，返回旧值，保证高可用但可能读到旧数据
> - 雪崩的兜底：本地缓存（Caffeine）挡住绝大部分请求，Redis 挂了也能撑一段时间
>
> **口诀**：穿透用布隆 + 空值，击穿用互斥锁 + 逻辑过期，雪崩用随机 TTL + 多级缓存。

#### 追问：为什么缓存空值要设短 TTL？能不能不设？

必须设短 TTL（如 30–60 秒），否则随机的不存在请求会堆满空值、占内存，且数据之后被创建时用户长期看到「不存在」。

### Q059 ★★★ 极高 缓存和数据库的一致性怎么保证？

> [!question]- 答案（先默背，再展开）
> **一句话**：首选 Cache Aside：先更新数据库、再删除缓存（不是更新），兜底靠 TTL，强一致用 binlog 订阅异步删。
>
> **骨架**
>
> 1. 首选：Cache Aside，先更新 DB、再删缓存
> 2. 为什么是删不是更新：并发下更新缓存可能被旧值覆盖
> 3. 为什么先更库再删：反过来读请求会回填旧值，长期脏数据
> 4. 延迟双删：更新前删一次、更新后延迟约 500ms 再删
> 5. binlog：Canal 订阅变更后删缓存，解耦、失败可重试
> 6. 兜底：缓存设 TTL 自动过期；极高一致走 DB + 本地短 TTL
>
> **细节**
>
> - 为什么是「删」不是「更新」：更新缓存在并发下可能被旧值覆盖（两个线程的写顺序与缓存写入顺序不一致）；删除更简单，下次读自然回源
> - 为什么「先更新 DB 再删缓存」：如果先删缓存再更新 DB，中间有读请求会把旧值重新加载进缓存，导致长期脏数据；先更新 DB 则最坏情况只是短暂的旧缓存
> - 延迟双删：更新 DB 前删一次、更新后延迟（如 500ms，略大于一次读的耗时）再删一次，处理「更新期间有读请求回填旧值」的极端情况
> - binlog 方案（推荐用于重要业务）：Canal 订阅 MySQL binlog，解析出变更后删对应缓存，做到与业务代码解耦、失败可重试
> - 兜底：缓存设 TTL，即使不一致也会自动过期；对一致性要求极高的走「读写都走 DB + 本地缓存短 TTL」
>
> **口诀**：Cache Aside：先更库、再删缓存；兜底靠 TTL；强一致靠 binlog 订阅。

#### 追问：为什么不用「先删缓存，再更新数据库」？

删完缓存到 DB 更新完成之间有空窗，读请求会把旧值写回缓存，此后旧值一直留到 TTL 过期，属长期不一致；先更库再删最坏只是短暂旧缓存。

### Q060 ★★★ 极高 Redis 分布式锁怎么实现？有哪些坑？

> [!question]- 答案（先默背，再展开）
> **一句话**：`SET NX PX` 原子加锁带过期 + 唯一 value + Lua 校验后删；生产用 Redisson 看门狗。
>
> **骨架**
>
> 1. 加锁：`SET key uuid NX PX 30000`，原子且防死锁
> 2. 唯一 value：防「A 的锁过期被 B 拿到，A 却删了 B 的锁」
> 3. 释放：Lua 比对 value 再删，保证「判断 + 删除」原子
> 4. 看门狗：默认 30 秒锁，每 10 秒（1/3）检查业务在跑就续期
> 5. 可重入：Redisson 用 Hash `{threadId: count}`
> 6. 主从致命问题：主库加锁未同步就宕机，从库升主后锁丢失
> 7. 更稳：ZooKeeper/etcd（CP）或数据库唯一索引兜底
>
> **细节**
>
> - 基础版：`SET key value NX PX 30000`（原子加锁 + 过期防死锁），value 存唯一标识（如 UUID），释放时用 Lua 脚本校验标识再删除
> - 为什么 value 要唯一：防止「A 的锁过期了、B 拿到了锁，A 执行完把 B 的锁删了」，所以必须 Lua 比对 value
> - 为什么必须设过期时间：防止持锁进程崩溃导致死锁；但过期时间又带来「业务没执行完锁就释放」的问题
> - 看门狗（watchdog）：Redisson 默认锁 30 秒，后台线程每 10 秒（1/3 过期时间）检查业务是否还在执行，在则续期——解决「业务超时」与「死锁」的矛盾
> - 不可重入问题：基础 SETNX 版本不可重入，同一线程再次加锁会失败；Redisson 用 Hash 结构（key → {threadId: count}）实现可重入

> - 主从架构的致命问题：主库加锁成功后还没同步到从库就宕机，从库升主后锁丢失，两个客户端同时持锁，这就是 Redlock 想解决的问题；工程上更推荐普通主从 + 业务幂等，而非追求 Redlock 的强一致
> - 更稳妥的方案：对一致性要求极高的场景，用 ZooKeeper / etcd（基于 CP 的共识），或用数据库唯一索引兜底
>
> **口诀**：SET NX PX + 唯一 value + Lua 释放；生产上用 Redisson 看门狗。

#### 追问：Redlock 是什么？为什么有争议？

Redlock 向 N 个（常 5 个）独立节点加锁，多数成功且总耗时小于有效期才算成功；Martin Kleppmann 批评它依赖时钟，长 GC 破坏安全性。

### Q061 ★★★ 极高 你项目里用 Redis 做浏览量聚合，怎么保证不丢数据？

> [!question]- 答案（先默背，再展开）
> **一句话**：用 `HINCRBY` 在 Redis 原子累加，定时任务批量刷进 MySQL，刷成功后再扣减增量，失败留到下一轮重试。
>
> **骨架**
>
> 1. 累加：Hash 存 `{id: delta}`，`HINCRBY` 原子加
> 2. 刷库：定时取增量，批量 `UPDATE views + delta`
> 3. 扣减：成功后 `HDEL`/`DECRBY` 清掉对应增量
> 4. 顺序：先累加 → 后批量落库 → 落库成功再扣减
> 5. 防丢：刷库失败就不扣减，下一轮重试
> 6. 防重：用 `HINCRBY` 返回值判断本轮增量，或分布式锁保证单任务
> 7. 展示：Redis 实时值 + MySQL 基准值相加
>
> **细节**
>
> - 为什么不在浏览器每次直接 `UPDATE count = count + 1`：2 万次浏览就是 2 万次行锁更新，热行锁竞争严重、redo log 暴涨；改成 Redis 聚合后 MySQL UPDATE 从 2 万次压到 1 次
> - 关键实现：用 Hash 存 `{projectId: delta}`，定时任务 `HGETALL` 拿到所有增量，批量 `UPDATE ... SET views = views + delta`，成功后 `HDEL`/`DECRBY` 清掉对应增量
> - 防丢：刷库失败就不扣减，下一轮重试；Redis 挂了会丢最近一个周期的增量，可接受（浏览量是非核心业务）。要更稳可以加「本地内存 buffer + 定时上报」双写
> - 防重：用 `HINCRBY` 的返回值判断本轮增量，或用分布式锁保证同一时刻只有一个刷库任务
> - 阈值控制：如果某 key 增量超过阈值（如 1000）立即触发刷库，避免内存堆积和丢失范围过大
> - 展示时用「Redis 实时值 + MySQL 基准值」相加，保证用户看到的数是准的
>
> **口诀**：INCR 累加 → 定时批量 UPDATE → 成功后扣减；失败不扣、下轮重试。

#### 追问：如果定时任务执行期间 Redis 挂了，会怎样？

丢最近一个周期（最多一个刷库间隔）的增量，浏览量会回退一点：缩短间隔、增量先写日志/MQ 再落库、或接受误差。

### Q062 ★★★ 极高 多级缓存怎么设计？为什么需要 Caffeine + Redis？

> [!question]- 答案（先默背，再展开）
> **一句话**：本地 Caffeine 扛超热点、Redis 管全量共享、DB 兜底；关键是本地缓存的一致性与失效广播。
>
> **骨架**
>
> 1. 分层：本地（超热点、省网络）→ Redis（共享/跨实例）→ DB（最终源）
> 2. 读顺序：本地 → Redis → DB，回填 Redis 再回填本地
> 3. Caffeine：W-TinyLFU，命中率高于 LRU
> 4. 本地问题：多实例不共享，一个实例更新后其他实例还是旧值
> 5. 解法：短 TTL（1–5 秒）或 Redis 发布订阅 / MQ 广播失效
> 6. 提升原理：进程内内存访问纳秒级，省掉网络往返与序列化
> 7. 约束：只放极热小数据，`maximumSize` 严控
>
> **细节**
>
> - Caffeine 用 W-TinyLFU 算法，命中率高于 LRU，支持 maximumSize、expireAfterWrite、refreshAfterWrite（异步刷新，避免击穿）
> - 本地缓存的问题：多实例之间不共享，一个实例更新了，其他实例的本地缓存还是旧的。解决：① 短 TTL（如 1–5 秒，用时间换一致性）；② 通过 Redis 发布订阅 / MQ 广播失效消息，各实例收到后失效本地 key
> - 为什么热点吞吐能提升十几倍：本地缓存是进程内内存访问（纳秒级），省掉了 Redis 的网络往返与序列化，热点 key 几乎不打 Redis
> - 数据量约束：本地缓存只能放「极热且小」的数据，内存占用要严格限制（如 `maximumSize = 1000`），否则会 OOM 或引发长 GC
> - 更新策略：先更 DB → 删 Redis → 广播本地失效；或用 refreshAfterWrite 做定时兜底刷新
>
> **口诀**：本地抗热点、Redis 管共享、DB 兜底；本地一致性靠短 TTL + 广播失效。

#### 追问：本地缓存会不会导致不同机器返回的数据不一致？

会。本地缓存是每实例一份副本，无法强一致：秒级不一致可接受的数据用短 TTL；必须一致的不放本地。这是性能 vs 一致性的 trade-off。

### Q063 ★★★ 高 大 key 和热 key 怎么发现和处理？

> [!question]- 答案（先默背，再展开）
> **一句话**：大 key 看 value 体积（String > 10KB），热 key 看 QPS；分别拆 key 与本地缓存。
>
> **骨架**
>
> 1. 大 key：String > 10KB 或集合元素 > 5000
> 2. 热 key：单 key 的 QPS 过高（如秒杀商品）
> 3. 发现：`--bigkeys`、`MEMORY USAGE`、RDB 分析
> 4. 大 key 危害：网络阻塞、`DEL` 阻塞主线程、集群倾斜
> 5. 治理：拆小 key、`HMGET` 分字段、`UNLINK` 删
> 6. 热 key 治理：本地缓存（最有效）、复制多份随机读、读写分离、限流降级
>
> **细节**
>

> - 发现：大 key 用 `redis-cli --bigkeys`、`MEMORY USAGE`、分析 RDB；热 key 用 `--hotkeys`（需开 LFU）、客户端统计、或在代理层（如 京东 hotkey）探测
> - 大 key 的危害：网络阻塞（一次读几百 KB）、删除阻塞（`DEL` 大 hash 会卡主线程，用 `UNLINK` 异步删）、集群倾斜（整个 key 落一个 slot）
> - 大 key 的治理：拆分成多个小 key（如 `user:1:info`、`user:1:ext`）、改用 Hash 分字段读写（`HMGET`）、压缩 value、把大集合拆成 list 分片
> - 热 key 的危害：单个分片 CPU 打满、集群倾斜，其他请求被拖慢
> - 热 key 的治理：① 本地缓存（最有效）；② 把热 key 复制多份（key:0、key:1… 随机读）打散；③ 读写分离/多副本；④ 限流降级
> - 大 key 删除：Redis 4.0+ 用 `UNLINK`（后台线程释放内存），或分批 `HDEL`/`SREM`
>
> **口诀**：大 key 拆 + UNLINK 异步删；热 key 本地缓存 + 复制多份打散。

#### 追问：为什么集群模式下大 key 更危险？

Cluster 按 hash slot 分片，大 key 只落一个节点，该节点内存流量远高于其他节点形成倾斜，扩容也无法缓解，只能改 key 设计。

## 九、计算机网络与 Web

### Q064 ★★★ 极高 TCP 三次握手和四次挥手的过程？

> [!question]- 答案（先默背，再展开）
> **一句话**：握手 SYN→SYN+ACK→ACK 双向确认收发能力并同步 ISN；挥手 FIN→ACK→FIN→ACK 因全双工。
>
> **骨架**
>
> 1. 握手三步：`SYN` → `SYN+ACK` → `ACK`
> 2. 目的：双向确认收发能力 + 同步初始序列号 ISN
> 3. 挥手四步：`FIN` → `ACK` → `FIN` → `ACK`
> 4. 中间两次不能合并：收到 FIN 先回 ACK，自己数据发完再发 FIN
> 5. 主动关闭方进 TIME_WAIT，等 2MSL 后 CLOSED
> 6. 主动方：FIN_WAIT_1→2→TIME_WAIT→CLOSED
> 7. 被动方：CLOSE_WAIT→LAST_ACK→CLOSED
>
> **细节**
>
> - 握手：客户端 `SYN=1, seq=x` → 服务端 `SYN=1, ACK=1, seq=y, ack=x+1` → 客户端 `ACK=1, seq=x+1, ack=y+1`
> - 挥手的中间两次不能合并：服务端收到 FIN 后先回 ACK（表示「我知道你要关了」），但自己可能还有数据要发，等发完再发自己的 FIN
> - 主动关闭方进入 TIME_WAIT，等待 2MSL 后进入 CLOSED
> - 状态流转：ESTABLISHED → FIN_WAIT_1 → FIN_WAIT_2 → TIME_WAIT → CLOSED（主动方）；ESTABLISHED → CLOSE_WAIT → LAST_ACK → CLOSED（被动方）
> - 面试延伸：CLOSE_WAIT 大量堆积说明应用层没调用 `close()`（代码 bug），TIME_WAIT 大量堆积说明主动关闭连接太多（可用连接池、SO_REUSEADDR 缓解）
>
> **口诀**：握手 SYN / SYN+ACK / ACK；挥手 FIN / ACK / FIN / ACK；TIME_WAIT 等 2MSL。

#### 追问：为什么握手是三次而不是两次？

两次无法确认客户端接收能力与服务端发送能力：滞留的旧 SYN 延迟到达会让服务端直接进 ESTABLISHED，浪费资源。

### Q065 ★★★ 高 为什么挥手需要 TIME_WAIT？2MSL 是多久？

> [!question]- 答案（先默背，再展开）
> **一句话**：TIME_WAIT 保证最后 ACK 能到达对端并让残留报文消散；2MSL 在 Linux 上约 60 秒。
>
> **骨架**
>
> 1. 作用一：最后 ACK 丢失时对端会重发 FIN，此时还能响应
> 2. 作用二：让本次连接的所有报文在网络消散，不污染复用四元组的新连接
> 3. 2MSL = 报文最大生存时间的两倍
> 4. Linux MSL=30 秒，TIME_WAIT 固定 60 秒
> 5. 危害：占用本地端口（约 6.4 万个），短连接高并发可能耗尽
> 6. 优化：长连接/连接池（最根本）、`tcp_tw_reuse=1`
> 7. 禁 `tcp_tw_recycle`（NAT 下出问题，已移除）
>
> **细节**
>
> - MSL（Maximum Segment Lifetime）：报文在网络中的最大存活时间，Linux 内核 `TCP_TIMEWAIT_LEN` 固定为 60 秒（$2 \times 30$ 秒）
> - 大量 TIME_WAIT 的影响：占用本地端口（约 6.4 万个），高并发短连接服务端可能端口耗尽
> - 优化手段：① 用长连接/连接池（最根本）；② `net.ipv4.tcp_tw_reuse=1`（允许复用 TIME_WAIT 连接，仅对客户端有效）；③ 扩大端口范围 `ip_local_port_range`；④ 服务端作为被动关闭方可以减少主动 TIME_WAIT
> - 不要用 `tcp_tw_recycle`（NAT 环境下会出严重问题，Linux 4.12 起已移除）
>
> **口诀**：TIME_WAIT = 保 ACK 到 + 清残留报文；2MSL ≈ 60 秒；优化靠长连接。

#### 追问：服务端出现大量 CLOSE_WAIT 说明什么？

说明被动关闭方没调用 `close()`：内核回了 ACK 进入 CLOSE_WAIT，应用层不关就一直停在这。是代码 bug，不是网络问题。

### Q066 ★★★ 高 HTTP/1.1、HTTP/2、HTTP/3 有什么区别？

> [!question]- 答案（先默背，再展开）
> **一句话**：1.1 文本协议有 HTTP 层队头阻塞；2 二进制分帧多路复用解 HTTP 层；3 用 QUIC 解 TCP 层。
>
> **骨架**
>
> 1. HTTP/1.1：文本、keep-alive 长连接、管线化，仍有队头阻塞
> 2. HTTP/2：二进制分帧 + 多路复用 + HPACK 头压缩 + 服务端推送
> 3. HTTP/2 遗留：TCP 单一有序流，丢包阻塞该连接所有 stream
> 4. HTTP/3：QUIC over UDP，各流独立，天然多路复用
> 5. QUIC：内置 TLS 1.3，1-RTT，支持连接迁移
> 6. 1.1 优化：合并资源（雪碧图/打包）、域名分片（突破 6 连接限制）
>
> **细节**
>
> - HTTP/1.1 的优化手段：`Connection: keep-alive` 长连接、合并资源（雪碧图、打包）、域名分片（突破浏览器 6 连接限制）
> - HTTP/2 的多路复用：一个 TCP 连接上并行多个 stream，每个 stream 有 id，帧可以交错发送
> - HTTP/2 的遗留问题：TCP 层仍是单一有序流，一个包丢失会阻塞该连接上所有 stream（TCP 队头阻塞）
> - HTTP/3：QUIC 在 UDP 上实现可靠传输，天然支持多路复用且各流独立；内置 TLS 1.3，握手 1-RTT（会话恢复 0-RTT）；支持连接迁移（手机切换 WiFi/4G 不断连）
> - 注意：HTTP/2 的服务端推送（Server Push）实际已被主流浏览器废弃，因为收益不及预期
>
> **口诀**：1.1 文本 + 队头阻塞；2 二进制多路复用解决 HTTP 层；3 用 QUIC 解决 TCP 层。

#### 追问：HTTP/2 的队头阻塞和 HTTP/1.1 的有什么区别？

1.1 的队头阻塞在应用层：前一个响应没回，后面请求排队。2 在应用层解决了，但 TCP 有序流仍会因丢包阻塞所有 stream。

### Q067 ★★★ 高 HTTPS 的握手过程？为什么能保证安全？

> [!question]- 答案（先默背，再展开）
> **一句话**：HTTPS = HTTP + TLS：证书链验证服务端身份，非对称加密协商出会话密钥，再用对称加密传输数据。
>
> **骨架**
>
> 1. 核心：证书验身份 + 非对称协商密钥 + 对称传数据
> 2. TLS 1.2 需 2-RTT，1.3 只需 1-RTT（恢复 0-RTT）
> 3. 流程：ClientHello → ServerHello（含证书）
> 4. 客户端验证证书 → 用公钥加密预主密钥发送
> 5. 三随机数算会话密钥 → Finished
> 6. 为什么对称传数据：非对称（RSA/ECC）开销大只适合协商，AES 快得多
> 7. 1.3：RSA 换 ECDHE（前向安全），握手合并
>
> **细节**
>
> - TLS 1.2 流程：ClientHello（支持的加密套件 + 随机数）→ ServerHello（选定套件 + 随机数 + 证书）→ 客户端验证证书、用公钥加密预主密钥发送 → 双方用三个随机数算出会话密钥 → ChangeCipherSpec + Finished
> - 证书验证：浏览器用内置根 CA 公钥验签证书链，确认域名匹配、未过期、未被吊销
> - 三个随机数的作用：前两个明文随机数 + 一个用公钥加密的预主密钥，保证每次会话密钥都不同
> - 为什么用对称加密传数据：非对称加密（RSA/ECC）计算开销大，只适合协商密钥；AES 对称加密快得多，适合大数据量
> - TLS 1.3 的改进：只保留更安全的套件（废弃 RSA 密钥交换，改用 ECDHE 前向安全）、握手合并为 1-RTT、支持 0-RTT 恢复
>
> **口诀**：证书验身份，非对称换密钥，对称传数据；1.3 一次往返。

#### 追问：什么是前向安全性（Forward Secrecy）？

长期私钥泄露后历史通信仍无法解密。RSA 密钥交换不具前向安全；ECDHE 每次会话临时密钥对、用完即弃，所以 1.3 强制 (EC)DHE。

### Q068 ★★★ 极高 Cookie、Session、Token、JWT 有什么区别？

> [!question]- 答案（先默背，再展开）
> **一句话**：Cookie 是浏览器键值对，Session 是服务端会话，Token 是凭证，JWT 是自包含可验签的 Token。
>
> **骨架**
>
> 1. Cookie：浏览器存键值对，同域为主，删 cookie 即注销
> 2. Session：服务端存状态，客户端只存 sessionId
> 3. Token：客户端保存，服务端可无状态校验，天然跨域、易水平扩展
> 4. JWT：`Header.Payload.Signature`，验签即可，不用查库
> 5. 缺点：无法主动失效、payload 体积大、密钥泄露风险高
> 6. 缓解：短有效期 + 刷新令牌 + 黑名单/版本号
> 7. 双 Token：Access 15 分钟 + Refresh 7 天一次性
>
> **细节**
>
> - Cookie：状态存浏览器，同域为主，注销就是删 cookie
> - Session：状态存服务端（内存/Redis），跨域需额外处理，水平扩展需共享存储，注销就是删服务端状态
> - Token/JWT：状态存客户端，天然支持跨域，无状态易扩展，注销难（需黑名单）
> - JWT 结构：`Header.Payload.Signature`，Header 声明算法，Payload 放声明（base64 可解码，不要放敏感信息），Signature 用密钥签名防篡改
> - JWT 的缺点：无法主动失效（签发后到期前一直有效）、payload 体积大、密钥泄露风险高。解决：短有效期 + 刷新令牌 + 黑名单/版本号
> - 你简历里的「JWT 双 Token 轮换」：Access Token 短效（如 15 分钟）用于业务请求，Refresh Token 长（如 7 天）只用来换新 Access Token，且 Refresh Token 一次性使用（用完即换新的），这样即使被盗也能通过「重放检测」发现
> - 存储位置：localStorage 有 XSS 风险，HttpOnly Cookie 有 CSRF 风险，需要配合 SameSite 与 CSRF Token
>
> **口诀**：Cookie/Session 是服务端状态，Token/JWT 是客户端凭证；JWT 无状态但难注销。

#### 追问：JWT 怎么做主动注销（强制下线）？

① 黑名单：jti 存 Redis（TTL=剩余有效期）② 用户表存 tokenVersion，JWT 带版本，下线时递增使旧 token 失效 ③ 缩短 Access 时长。

### Q069 ★★★ 极高 WebSocket、SSE、轮询怎么选？

> [!question]- 答案（先默背，再展开）
> **一句话**：单向流式推送用 SSE（基于 HTTP、自动重连、实现简单），双向实时通信用 WebSocket，别用轮询做实时。
>
> **骨架**
>
> 1. 短轮询：客户端拉、实时性差、复杂度最低，适合低频状态
> 2. 长轮询：客户端拉、实时性中，兼容性好的简单推送
> 3. SSE：服务端推、`text/event-stream`、自动重连、单向、只文本
> 4. WebSocket：全双工、独立协议（HTTP 升级）、实时性最好、复杂度高
> 5. SSE 限制：单向、只文本、1.1 下 6 连接
> 6. WS 要处理：握手升级、心跳 ping/pong、断线重连、握手鉴权
> 7. 项目口径：AI 流式回答用 SSE，任务进度与通知用 WebSocket
>
> **细节**
>
> - 短轮询：客户端拉、HTTP、实时性差（取决于间隔）、复杂度最低，适合低频状态查询
> - 长轮询：客户端拉、HTTP、实时性中、复杂度低，适合兼容性要求高的简单推送
> - SSE：服务端推、HTTP/1.1 长连接、实时性好、复杂度低，适合流式输出/进度/通知（单向）
> - WebSocket：全双工、独立协议（HTTP 升级）、实时性最好、复杂度高，适合聊天/协同编辑/游戏

> - SSE（Server-Sent Events）：基于 HTTP 的单向服务端推送，自动重连、文本协议、实现简单
> - SSE 的本质：响应头 `Content-Type: text/event-stream`，服务端持续写 `data: xxx\n\n`，浏览器 EventSource 自动解析并重连（可设 retry）
> - SSE 的限制：单向（服务端→客户端）、只支持文本（二进制要 base64）、HTTP/1.1 下有 6 连接数限制（HTTP/2 无此问题）
> - WebSocket 需要处理：握手升级（`Upgrade: websocket`）、心跳保活（ping/pong）、断线重连、鉴权（握手时带 token）
> - 你的项目口径：AI 流式回答用 SSE（模型输出是单向流，SSE 天然合适且能穿透大多数代理）；任务进度与通知用 WebSocket（需要握手鉴权与推送，且可能双向）
> - 选型口诀：单向流式用 SSE，双向实时用 WebSocket
>
> **口诀**：单向推 SSE（简单、自动重连），双向通信用 WebSocket，别用轮询做实时。

#### 追问：为什么大模型流式输出普遍用 SSE 而不是 WebSocket？

模型是单向输出，SSE 语义正好匹配；标准 HTTP 能穿多数代理与 CDN；EventSource 自带重连，用事件 id + Last-Event-ID 断点续传。

### Q070 ★★★ 极高 接口幂等怎么设计？

> [!question]- 答案（先默背，再展开）
> **一句话**：幂等是同一请求执行多次、结果与执行一次相同，靠唯一业务键、幂等 Token、状态机、乐观锁来保证。
>
> **骨架**
>
> 1. 天然幂等：查询、`DELETE` 按 id、`PUT`、`SET`
> 2. 不幂等：`POST`、`balance = balance - 100`
> 3. 方案 1：幂等 token，先取后校验，`SETNX`/Lua 原子校验并删除
> 4. 方案 2：唯一索引，捕获 `DuplicateKeyException`
> 5. 方案 3：状态机只允许合法流转，支付回调必用
> 6. 方案 4：乐观锁 `WHERE status = 1` 看影响行数
> 7. MQ：消息唯一 id 去重表，或消费逻辑本身幂等（设置而非累加）
>
> **细节**
>
> - 天然幂等的操作：查询、DELETE（按 id 删）、PUT（全量覆盖）、SET 类赋值
> - 不幂等：POST 创建、`UPDATE ... SET balance = balance - 100`、INCR
> - 方案 1（最常用）：客户端下单前请求「获取幂等 token」，服务端存 Redis；提交时带 token，服务端用 Lua 或 SETNX 原子校验并删除，重复请求直接被拒

> - 方案 2：业务唯一键（订单号、请求 id）建唯一索引，重复插入直接失败，捕获 `DuplicateKeyException` 返回已有结果；或 `INSERT ... ON DUPLICATE KEY UPDATE` 幂等写入
> - 方案 3：状态机——订单只能「待支付 → 已支付」，重复回调发现状态已是「已支付」就直接返回成功（支付回调必须这么处理）
> - 方案 4：乐观锁 `UPDATE ... SET status = 2 WHERE id = ? AND status = 1`，看影响行数判断是否抢到
> - MQ 消费幂等：用消息唯一 id 做去重表，或让消费逻辑本身幂等（如「设置」而非「累加」）
>
> **口诀**：唯一键、幂等 token、状态机、乐观锁；支付回调必用状态机。

#### 追问：为什么「先查再插」不能保证幂等？

「查」和「插」之间有并发窗口：两个请求同时查到不存在、都插入，就产生两条记录。必须靠唯一索引兜底，或用 SETNX 等原子操作。
