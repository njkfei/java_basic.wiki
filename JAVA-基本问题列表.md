# JAVA学习总结

## JAVA基础
### JAVA类加载机制
#### 双亲委托
#### class字节码文件加载流程
  解析-> 验证 ->加载
### JAVA类初始化顺序
* 父类--静态变量
* 父类--静态初始化块
* 子类--静态变量
* 子类--静态初始化块
* 父类--变量
* 父类--初始化块
* 父类--构造器
* 子类--变量
* 子类--初始化块
* 子类--构造器

## JVM原理
### JVM内存模型
 JVM内存分为五大部分。
* JAVA堆
* 虚拟机栈
* 本地方法栈
* PC指针
* 运行时常量区

#### JAVA堆
#### 虚拟机栈
#### 本地方法栈
#### PC指针
#### 运行时常量区

### JVM分代算法
## JAVA并发包

## JAVA集合包

## JAVA多线程

## JAVA调优
### JAVA代码调优
### JVM性能调优

## JAVA工具集
### jstat
### jmap
### jps
### visualVM
### jstatd
### jmx remote
### BTrace
### jmx restful api
### mat
