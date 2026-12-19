+++
date = 2026-12-18
title = "tcmalloc为什么选用基数树的"
description = "本文章参考tcmalloc"
slug = ""
authors = []
tags = ["tcmalloc", "页表"]
series = ["数据结构与算法"]
featuredImage = "assets/cover.png"
toc = true
+++

***本文以4KB为页大小***


## 1 tcmalloc 中基数树为什么能无锁访问
`tcmalloc` 是一个性能相关的项目，旨在用空间换时间，官方测试下来，能比`malloc`快2到6倍。

`tcmalloc`分为三层实现：`thread cache`无锁，`central cache`桶锁，`page cache`全局锁。

在`page cache`中，释放内存需要知道对象大小，页起始页号，页数量等信息，该信息存在`Span`结构体中。通过指针找到`Span`就需要映射，可以使用`unordered_map`或者`map`这样的现成容器，但是它们不是线程安全的。

`stl`中的容器都不是线程安全的，内部都是无锁的。当thradA在写时，threadB在读就有问题了。但是`tcmalloc`确保有效`page`映射只会读；因此真正线程不安全的地方是容器扩容，哈希冲突。

基数树不会产生哈希冲突，一个萝卜一个坑，以32位为例子，直接将`pageId`索引到桶位置。

`Span`中有一个字段`loaction`表示什么状态，当处于使用状态时，是不会对基数树对应位置修改的，这是设计上就确定的。

Q：一层基数树看起来就像一个直接映射的数组，为什么不直接使用数组呢？
A：在64位系统中，页号占有52位，需要 `2 ^ 52` 比特位大小。而三层基数树可以惰性开辟第二三层。


## 2 为什么提供三层基数树
32位下可以使用一二层，页号占20位，只用一层基数树占用2MB空间。使用二层基数树，也就多了根节点层（根据模板参数大小不唯一）。

64位系统下，页号占52位，约合4096GB，对于三层基数树，第二层和第三层可以在使用时开辟，也就是说刚开始时，只会开辟根节点层。

## 3 一层基数树如何实现的
一层结构：
![一层结构](assets/1.svg)

一层基数树起始就相当于一个指针数组，页大小4KB下，BITS位20，那么这个数组大小为：
```cpp
static const int LENGTH = 1 << BITS;
```

给定页号`k`，查询和写操作直接用`k`索引：
```cpp
array_[k];
```

判断页号是否越界：
```cpp
if((k >> BITS) > 0)
{
    // 越界
}
```

## 4 二三层基数树如何实现
二层结构：
![二层结构](assets/2.svg)
三层结构：
![三层结构](assets/3.svg)


二层下定义叶子节点比特位/数组长度，根节点比特位/数组长度。
```cpp
static const int LEAF_BITS = (BITS + 1) / 2;
static const int LEAF_LENGTH = 1 << LEAF_BITS;

static const int ROOT_BITS = BITS - LEAF_BITS;
static const int ROOT_LENGTH = 1 << ROOT_BITS;
```

三层类似，不同点在于根节点和中间节点都是使用的INTERIOR_BITS：
```cpp
static const int INTERIOR_BITS = (BITS + 2) / 3; // Round-up
static const int INTERIOR_LENGTH = 1 << INTERIOR_BITS;

static const int LEAF_BITS = BITS - 2*INTERIOR_BITS;
static const int LEAF_LENGTH = 1 << LEAF_BITS;
```

为了可读性，对于叶子节点进行封装：
```cpp
struct Leaf {
    void* values[LEAF_LENGTH];
};
```

三层转有的中间层节点：
```cpp
struct Node {
    Node* ptrs[INTERIOR_LENGTH];
};
```

下标计算通过位运算，获取对应位数就行了。

访问方式，以二层为例：
```cpp
const Number i1 = k >> LEAF_BITS;
const Number i2 = k & (LEAF_LENGTH-1);
if ((k >> BITS) > 0 || root_[i1] == NULL) {
    return NULL; // 根节点没有记录或者越界
}
return root_[i1]->values[i2];
```

## 5 总结
`tcmalloc`选用基数树是非常巧妙的，基数树本身不是线程安全的，但是项目设计上，保证了不会出现竞争访问同一位置，这就确保了线程安全。

除了`tcmalloc`，基数树的使用场景非常广泛，字典树也是一种基数树，多级页表也是基数树的思想。
