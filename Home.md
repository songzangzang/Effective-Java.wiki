![](https://github.com/songzangzang/pricture-repository/blob/master/effective_java.jpg?raw=true)
### 1. 介绍
>* Effective Java 第三版里面包含大量Jdk8和Jdk9新增的内容，作者本身拥有丰富的经验，书中提供了日常编码的一些最佳实践，个人觉得代码在实现之余更应该考虑阅读简洁、清晰，保证日后的可维护性，在要求高性能的情况下有些优化条款使用者可以自行取舍。
### 2. 创建和销毁对象
>* 主要关注的是创建和销毁对象；在什么时候创建他们，在什么时候销毁这些对象，如何保证所采用的方法能销毁它们，并且如何保证操作在毁灭前调用。
- [Item1 - 考虑使用静态工厂方法来替代构造方法](Item1)
- [Item2 - 考虑当构造方法过多(参数)时使用构造器](Item2)
- [Item3 - 对单例模式设置私有的构造器或使用枚举类型](Item3)
- [Item4 - 对不需要实例化的的情况使用私有构造器](Item4)
- [Item5 - 推荐依赖注入管理资源](Item5)
- [Item6 - 避免创建不需要创建的对象](Item6)
- [Item7 - 消除废弃的对象引用](Item7)
- [Item8 - 避免使用finalizers和cleaners](Item8)
- [Item9 - 推荐使用try-with-resource替代try-finally](Item9)
### 3. 所有对象拥有的通用方法
>*  虽然Object是一个具体的类，它的设计是有拓展性的。它拥有所有对象都拥有的基本方法(equals, hashCode, toString, clone, finalize)。这些方法可以按照具体实现类进行重写。
>* 这章主要说明如何重写Object类中的方法。finalize在Item8中已经讨论过了所以就不涵盖这部分内容，Comparable.compareTo也会进行说明，因为它和上面所说的内容很相似。
- [Item10 - 重写equals方法时要服从基本原则](Item10)
- [Item11 - 当你重写equals方法时总是要重写hashCode](Item11)
- [Item12 - 大多数情况需要对toString方法进行重写](Item12)
- [Item13 - 重写clone是明智的](Item13)
- [Item14 - 考虑实现Comparable](Item14)
### 4. 类和接口
>* 类和接口在 Java 语言中有着举足轻重的作用。它们是组成的程序的基础，类和接口对设计提供了支持。本章主要包含如何帮助你更好使用它们。并且保证可用性、健壮性和灵活性。
- [Item15 - 控制对类和成员的访问](Item15)
- [Item16 - 在公共类提供访问字段的方法不要直接访问成员变量](Item16)
- [Item17 - 减少可变性](Item17)
- [Item18 - 推荐组成拒绝继承](Item18)
- [Item19 - 使用继承时需要书写文档或者直接禁止它](Item19)
