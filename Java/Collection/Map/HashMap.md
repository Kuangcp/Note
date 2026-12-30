---
title: Java中的HashMap
date: 2019-04-16 15:35:58
tags: 
categories: 
    - Java
---

💠

- 1. [HashMap](#hashmap)
    - 1.1. [结构](#结构)
    - 1.2. [构造函数](#构造函数)
    - 1.3. [put](#put)
    - 1.4. [putAll](#putall)
    - 1.5. [resize](#resize)
    - 1.6. [get](#get)
    - 1.7. [remove](#remove)
    - 1.8. [HashMap 与 HashTable](#hashmap-与-hashtable)
    - 1.9. [总结](#总结)
- 2. [Tips](#tips)
    - 2.1. [扩容死循环问题](#扩容死循环问题)
    - 2.2. [栈溢出问题](#栈溢出问题)

💠 2026-12-30 16:52:17
****************************************
# HashMap 
> [API: HashMap](https://docs.oracle.com/javase/8/docs/api/java/util/HashMap.html)

> [参考: Java 8系列之重新认识HashMap](https://tech.meituan.com/2016/06/24/java-hashmap.html)  

> [参考: 死磕 java集合之HashMap源码分析](https://juejin.im/post/5cb163bee51d456e46603dfe#heading-17)  
> [Java HashMap工作原理及实现 ](http://yikun.github.io/2015/04/01/Java-HashMap%E5%B7%A5%E4%BD%9C%E5%8E%9F%E7%90%86%E5%8F%8A%E5%AE%9E%E7%8E%B0/)  
> [HashMap 怎么 hash？又如何 map？](https://my.oschina.net/editorial-story/blog/2396106)  
> [参考: Java 8系列之重新认识HashMap](https://zhuanlan.zhihu.com/p/21673805)

注意: JDK1.8 才引入了红黑树的实现
- 最坏时间复杂度从O（n）到O（logn）, 一定程度上避免了哈希碰撞导致的DOS攻击 Hash Flooding DoS
    - 例如 Aa和BB的hashcode是一致的，那么就可以排列组合自身构造出一堆 hashcode一样的值，旧实现里就会导致hashmap退化成链表
    - 原本 O(1) 的插入和查找瞬间退化为 **O(n²) 级别的遍历**，几 KB 的恶意请求就能让服务器 CPU 飙升到 100% 并瘫痪（即著名的 CVE-2011-4858 漏洞）。
- 当同一个哈希桶中的链表长度超过阈值（默认 `8`），且整个数组的容量达到 `64` 时，链表会自动转化为**红黑树**。
- 红黑树把最坏情况下的查询与插入时间复杂度从 O(n) 压缩到了 **\\(O(\\log n)\\)**。即便攻击者构造了 10 万个碰撞的 Key，红黑树也只需要最多十几次比较就能完成定位，CPU 占用几乎毫无波澜。
- 红黑树需要比较节点大小来决定左右子树。对于 `"Aa"` 和 `"BB"` 这种 `String` 类型（实现了 `Comparable` 接口），红黑树直接按字典序比较它们的大小；但如果攻击者针对的是**没有实现 `Comparable` 的自定义对象**，JDK 8 还会调用 `System.identityHashCode()`（基于对象内存地址的哈希值）作为最终兜底排序依据，确保任何类型都能成功树化，不给攻击留死角。

## 结构 
HashMap的数据结构是 数组(称为bucket)加单链表 (数组是只放一个Node对象, 单链表是为了放通过hash计算得到的index一致的元素包装成的Node对象)

![](https://raw.githubusercontent.com/Kuangcp/ImageRepos/master/Tech/Java/Collection/Map/HashMap.png)
![HashMap主要数据结构](https://github.com/dragonhht/GitImgs/blob/master/Notes/HashMap_1.png?raw=true)

这种设计的好处是, 如果 hash 足够分散, get 时的时间复杂度为 O(1), 反之则是 链表 O(n) 红黑树 O(log n)

## 构造函数
默认初始容量 16 和 默认负载因子 0.75

> [java - What is the significance of load factor in HashMap? - Stack Overflow](https://stackoverflow.com/questions/10901752/what-is-the-significance-of-load-factor-in-hashmap%EF%BC%89)
- 数学依据应约等于0.7 设置0.75可以使得临界值threshold一直是整数,因为容量capacity始终是2的幂
- 这个时候 capacity*0.75 会被 JIT 优化成 2 条整数指令, 乘 0.7 只能走 浮点乘 + 转换，即使结果无小数也省不掉  

- 其中如果手动指定了初始容量, 会根据 tableSizeFor 方法计算得到一个大于初始容量的最小的2的指数值. 例如: 3->4 4->8 . 
    - 这么设计是为了 capacity 始终是2的幂, 扩容时也是如此.   
    - 如果为了时间考虑, 初始容量并不是设置为实际业务容量, 需参考 putAll中的实现逻辑 `(int) ((float) expectedSize / 0.75F + 1.0F);`计算出应该要传入的初始容量, 或者使用Guava `Maps.newHashMapWithExpectedSize(7);` 本质是空间换时间
    - 例如 需要放7个元素, 如果初始容量传入7 最终容量会设置为8, 当添加到第7个元素时就会触发一次扩容了. 

## put
> 得到 key 的数组下标: `(n - 1) & key 的 hash 值`, 其中 n 为数组大小

学习队列的时候有种简单的思路就是直接将 key 的值 对数组大小取余, 就得到了key的正确下标  
但是HashMap采用这种设计的优点是性能更好,因为Java中的取余实际上是 `a - (a / b) * b`  
使用与运算会更好, 并且为了数据足够分散, HashMap的数组大小都是2的指数, 是为了数据足够分散

1. 计算key的hash值(先计算hashCode 然后进行 高低位做异或运算 (高16和低16做异或) `(h = key.hashCode()) ^ (h >>> 16)`)；
1. `if` 桶（数组）大小为0，则初始化桶；
1. `if` 桶中key的下标上没有节点对象，则直接插入；
1. `else` 如果有节点对象
    1. `if` key的下标上有节点对象 转 `#` 流程；
    1. `else if` 有节点对象且为树节点，则调用树节点的putTreeVal()插入key对应的节点对象；
    1. `else` 则遍历桶对应的链表查找key是否存在于链表中；
        1. `if` 找到了对应key的节点，则转 `#` 流程；
        1. `if` 没找到对应key的节点，则尾插法插入节点 并判断是否需要树化；

1. 每当插入新节点，则 ++size 并判断是否需要扩容, 扩容扩的是数组；

- `#` 如果找到了对应key的元素，则判断是否需要替换旧值，并直接返回旧值；

## putAll
1. 可用于复制map内容

## resize
1. 如果旧容量capacity 大于0，则新容量等于旧容量的2倍，但不超过最大容量2的30次方，新扩容阈值为旧扩容阈值的*2倍*；
1. 创建一个新容量的桶；
1. 移动元素
    1. `if` 该下标只有一个节点, 就rehash下直接放过去 `newTab[e.hash & (newCap - 1)] = e;`
    1. `if` 该下标上是一个树节点 则打散成两棵树 `((TreeNode<K, V>) e).split(this, newTab, j, oldCap);`
    1. `else` 也就是说将原链表分化成两个链表，低位链表存储在原来桶的位置，高位链表搬移到原来位置加旧容量偏移的位置上去；
        - 例如桶的原大小4 , 节点的hash 3、7、11、15 `index = ((4-1) & hash)`
        - 扩容一次 3和11保持不变(因为`hash&oldCap == 0`)， 而 7和15要搬移到`(4-1) & hash + oldCap`中去 

## get

## remove
> 删除指定 key 对应的键值对

1. 计算 key 的 hash 值: `hash(key)` 
2. 定位到对应的桶: `tab[(n - 1) & hash]`
3. 遍历链表或红黑树查找目标节点
4. 找到节点后执行删除操作
5. 删除后判断是否需要进行反树化（链表长度 < 6 时）

```java
final Node<K,V> removeNode(int hash, Object key, Object value, 
                           boolean matchValue, boolean movable) {
    Node<K,V>[] tab; Node<K,V> p; int n, index;
    // 1. 检查table不为空且有元素
    if ((tab = table) != null && (n = tab.length) > 0 &&
        (p = tab[index = (n - 1) & hash]) != null) {
        Node<K,V> node = null, e; K k; V v;
        // 2. 查找目标节点
        if (p.hash == hash && 
            ((k = p.key) == key || (key != null && key.equals(k))))
            node = p;  // 桶的第一个节点就是目标
        else if ((e = p.next) != null) {
            if (p instanceof TreeNode)  // 红黑树查找
                node = ((TreeNode<K,V>)p).getTreeNode(hash, key);
            else {  // 链表遍历查找
                do {
                    if (e.hash == hash && 
                        ((k = e.key) == key || (key != null && key.equals(k)))) {
                        node = e;
                        break;
                    }
                    p = e;
                } while ((e = e.next) != null);
            }
        }
        // 3. 执行删除
        if (node != null && (!matchValue || (v = node.value) == value 
                            || (value != null && value.equals(v)))) {
            if (node instanceof TreeNode)  // 红黑树删除
                ((TreeNode<K,V>)node).removeTreeNode(this, tab, movable);
            else if (node == p)  // 删除的是桶的第一个节点
                tab[index] = node.next;
            else  // 删除的是链表中间的节点
                p.next = node.next;
            ++modCount;
            --size;
            afterNodeRemoval(node);
            return node;
        }
    }
    return null;
}
```

- `matchValue` 参数: 为 true 时只有 value 也匹配才删除（用于 `remove(key, value)` 方法）
- 删除红黑树节点后会调用 `afterNodeRemoval` 进行平衡调整
- 删除后如果桶内节点数减少到阈值以下，不会立即反树化，等待后续操作触发

## HashMap 与 HashTable

- HashMap 是线程不安全的，HashTable 线程安全，因为它在 get、put 方法上加了 synchronized 关键字。
- HashMap 和 HashTable 的 hash 值是不一样的，所在的桶的计算方式也不一样。HashMap 的桶是通过 & 运算符来实现 (tab.length - 1) & hash，
    - 而 HashTable 是通过取余计算，速度更慢（hash & 0x7FFFFFFF) % tab.length （当 tab.length = 2^n 时，因为 HashMap 的数组长度正好都是 2^n，所以两者是等价的）
- HashTable 的 synchronized 是方法级别的，也就是它是在 put() 方法上加的，这也就是说任何一个 put 操作都会使用同一个锁，而实际上不同索引上的元素之间彼此操作不会受到影响；
    - ConcurrentHashMap 相当于是 HashTable 的升级，它也是线程安全的，只有在多个线程操作同一个数组索引的时候才出现锁等待，降低了锁竞争情况

## 总结
1. HashMap是一种散列表，采用（数组 + 链表 + 红黑树）的存储结构；
1. HashMap的默认初始容量为16（1<<4），默认装载因子为0.75f，容量总是2的n次方；
1. HashMap扩容时每次容量变为原来的两倍；
1. 当桶的数量小于64时不会进行树化，只会扩容；
1. 当桶的数量大于64且单个桶中元素的数量大于8时，对应的桶进行树化；
1. 当单个桶中元素数量小于6时，对应的桶进行反树化；
1. HashMap是非线程安全的容器；
1. HashMap查找添加元素的时间复杂度都为O(1)；

# Tips
> 发生 ConcurrentModificationException 时:
1. 使用 ConcurrentHashMap 替换掉 HashMap (推荐)
1. 使用 synchronized 限制迭代或修改方法 

hashmap的实现原理，从负载因子，冲突处理，equals，hashcode一口气讲下来，中间没卡壳儿的。虽然这不是什么太高深的东西，但还是可以感觉得到理论基础特别扎实。  
好多工作五六年的人解释不清楚equals和hashcode这两个函数在hashmap中干嘛用的。回答模式一般都是先从理论，原理层面把这个问题讲清楚，然后再从最佳实践方面讲一下不同的应用场景会涉及哪些问题，最后是他做过的项目怎么用的。

> [参考: HashMap为什么是线程不安全的？](https://blog.csdn.net/mydreamongo/article/details/8960667)

数据竞争: put, resize, rehash, fail fast

## 扩容死循环问题
> [参考: HashMap的死循环](https://www.jianshu.com/p/1e9cf0ac07f4)

```java
    // JDK7 
    void transfer(Entry[] newTable, boolean rehash) {
        int newCapacity = newTable.length;
        for (Entry<K,V> e : table) {
            while(null != e) {
                Entry<K,V> next = e.next; // 1
                if (rehash) {
                    e.hash = null == e.key ? 0 : hash(e.key);
                }
                int i = indexFor(e.hash, newCapacity);

                e.next = newTable[i];
                newTable[i] = e;
                e = next;
            }
        }
    }
```
- 出现的场景
    - 假设容量为4 负载因子0.5, 插入三个节点, 且三个节点的hash值一致, 那么在插入第三个节点时就需要扩容
    - 如果有两个线程在执行这个插入操作, 也就是会同时进行扩容, 且线程1执行完 `1` 后被挂起了
        -  线程2执行完了这个while循环, 完成了扩容, 但是对于线程1来说还需要继续执行
        - 且转移节点时采用的是头插法, 于是就容易导致链表出现了环, 那么之后对这个下标的链表进行 get 时, CPU 就满载死循环了
    - 并且如果线程2执行完了该方法, 且将自己new的桶覆盖了原有的桶, 线程1才继续执行 还会导致数据丢失

```java
    // JDK8
    Node<K,V> loHead = null, loTail = null;
    Node<K,V> hiHead = null, hiTail = null;
    Node<K,V> next;
    do {
        next = e.next;
        if ((e.hash & oldCap) == 0) {
            if (loTail == null)
                loHead = e;
            else
                loTail.next = e;
            loTail = e;
        }
        else {
            if (hiTail == null)
                hiHead = e;
            else
                hiTail.next = e;
            hiTail = e;
        }
    } while ((e = next) != null);
    if (loTail != null) {
        loTail.next = null;
        newTab[j] = loHead;
    }
    if (hiTail != null) {
        hiTail.next = null;
        newTab[j + oldCap] = hiHead;
    }
```
JDK8 扩容时采用的方式是将一个链表按原有顺序拆分成两个链表 而且采用的是尾插法, 即使是出现了并发问题, 只是重复执行了操作, 不会出现环

## 栈溢出问题
Flink 中 大量集合进行 union 操作时, 由于 HashMap空间不够而导致的 hashCode hash put 函数递归调用
