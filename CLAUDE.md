# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Java microbenchmark project using JMH (Java Microbenchmark Harness) for performance testing. The project contains a single benchmark class that measures memory access performance for byte arrays of various sizes.

## Key Files

- `ByteArrayTouch.java` - JMH benchmark class that tests random access performance on byte arrays

## Benchmark Configuration

The benchmark is configured with:
- 5 warmup iterations, 1 second each
- 5 measurement iterations, 1 second each  
- 3 forks with JVM arguments: `-Xmx1g -Xms1g`
- Tests byte arrays of sizes: 1,000; 10,000; 1,000,000; 10,000,000; 100,000,000

## Building and Running

### Using Maven (推荐方法)

1. 编译并运行基准测试:
   ```bash
   mvn clean compile exec:java -Dexec.mainClass="org.openjdk.jmh.Main" -Dexec.args="ByteArrayTouch"
   ```

2. 或者先编译再运行:
   ```bash
   mvn clean compile
   java -cp "target/classes:$(mvn dependency:build-classpath -q -Dmdep.outputFile=/dev/stdout)" org.openjdk.jmh.Main ByteArrayTouch
   ```

### 手动下载JAR文件方法

1. 下载JMH JAR文件:
   ```bash
   # 下载核心JAR
   wget https://repo1.maven.org/maven2/org/openjdk/jmh/jmh-core/1.37/jmh-core-1.37.jar
   wget https://repo1.maven.org/maven2/org/openjdk/jmh/jmh-generator-annprocess/1.37/jmh-generator-annprocess-1.37.jar
   ```

2. 编译:
   ```bash
   javac -cp "jmh-core-1.37.jar" ByteArrayTouch.java
   ```

3. 运行:
   ```bash
   java -cp ".:jmh-core-1.37.jar" org.openjdk.jmh.Main ByteArrayTouch
   ```

### 依赖管理

项目已配置Maven pom.xml，会自动下载JMH依赖。使用Maven是最简单的方法。

### 快速测试（只运行一个参数）

如果只想快速测试，可以只运行一个参数配置：
```bash
java -cp "target/classes:$(mvn dependency:build-classpath -q -Dmdep.outputFile=/dev/stdout)" org.openjdk.jmh.Main ByteArrayTouch -p size=1000
```