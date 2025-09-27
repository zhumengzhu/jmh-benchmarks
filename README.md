# ByteArray Touch Benchmark

一个使用 JMH (Java Microbenchmark Harness) 的字节数组随机访问性能基准测试项目。

> **代码来源**: 该项目代码来源于 [Aleksey Shipilëv](https://shipilev.net/) 的文章 ["JVM Anatomy Quark #2: Transparent Huge Pages"](https://shipilev.net/jvm/anatomy-quarks/2-transparent-huge-pages/)

## 项目背景

该基准测试最初设计用于分析**透明大页(Transparent Huge Pages, THP)** 对JVM内存访问性能的影响。文章探讨了：

- **传统4K内存页**会导致TLB缓存频繁失效
- **大页(2M/4M)** 可以减少页表大小和TLB缺失，提升内存访问性能
- 当数组大小超过L3缓存（约8MB）时，启用THP能显著降低访问延迟

## 项目描述

该项目测试不同大小字节数组的随机访问性能，用于分析内存访问延迟和TLB缓存效率。

## 基准测试配置

- **预热**: 5次迭代，每次1秒
- **测量**: 5次迭代，每次1秒  
- **分叉**: 3次，JVM参数: `-Xmx1g -Xms1g`
- **测试的数组大小**: 1,000; 10,000; 1,000,000; 10,000,000; 100,000,000

## 快速开始

### 前提条件
- Java 11+
- Maven 3.6+

### 运行基准测试

```bash
# 编译项目
mvn clean compile

# 运行完整基准测试
java -cp "target/classes:$(mvn dependency:build-classpath -q -Dmdep.outputFile=/dev/stdout)" org.openjdk.jmh.Main ByteArrayTouch

# 快速测试（只测试1000大小的数组）
java -cp "target/classes:$(mvn dependency:build-classpath -q -Dmdep.outputFile=/dev/stdout)" org.openjdk.jmh.Main ByteArrayTouch -p size=1000
```

### 测试THP效果

要测试透明大页的效果，可以添加JVM参数：

```bash
# 启用透明大页
java -cp "target/classes:$(mvn dependency:build-classpath -q -Dmdep.outputFile=/dev/stdout)" -XX:+UseTransparentHugePages org.openjdk.jmh.Main ByteArrayTouch

# 启用预触处理（推荐与THP一起使用）
java -cp "target/classes:$(mvn dependency:build-classpath -q -Dmdep.outputFile=/dev/stdout)" -XX:+UseTransparentHugePages -XX:+AlwaysPreTouch org.openjdk.jmh.Main ByteArrayTouch
```

## 项目结构

```
├── src/main/java/org/openjdk/ByteArrayTouch.java  # 基准测试代码
├── pom.xml                                        # Maven配置
├── CLAUDE.md                                      # Claude Code配置
└── README.md                                      # 项目说明
```

## 预期结果

根据原文章测试结果：
- 当数组大小超过L3缓存时，启用THP可将访问延迟从32.5纳秒降低到28.7纳秒
- THP显著减少TLB缺失（dTLB-load-misses从每操作1次减少到接近0次）
- 使用`-XX:+AlwaysPreTouch`可避免运行时THP碎片整理带来的延迟波动

基准测试将测量随机访问字节数组的平均时间（纳秒/操作），随着数组大小的增加，可以观察到缓存层级和TLB效率对性能的影响。