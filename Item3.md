### Item3 对单例模式设置私有的构造器或使用枚举类型

- 单例的类应该是简单只创建一次，单例通常是一个没有状态的对象就像一个function（Item24）或是在系统组件中唯一固有的类。**标记一个类是单例的, 可以创建多个不同的客户端进行测试它** 因为单例实现的接口就是服务的类型，它是不可能替换它的实现

- 这里有两种通用的方法来实现单例模式，实现它们的基础都是设置构造器为私有的和提供一个公开静态成员变量来访问这个单个的实例，在一种方法中，这个成员变量是私有的

```
// 公开最终的成员变量的单例模式
public class Elvis {
    public static final Elvis INSTANCE = new Elvis();
    
    private Elvis (){
        ...
    }
    
    public void leaveTheBuilding() {
        ...
    }
}
```

- 这个私有构造器只有一种调用，是去初始化公开的静态变量Elvis.INSTANCE。它有自己的领域缺乏公开和受保护的构造方法，恰好每一个Elvis只有一个实例并不会加载很多个，然而它禁止让子类对它进行更改，客户端可以使用反射(Item 65)的方式设置AccessibleObject.setAccessible方法来获取。如果想防护这种方式，可以在两个对象不同时抛出异常说明这是创建的第二个实例。

- 在第二种实现单例的方法中，共有的成员变量是一个静态工厂方法

```
// 静态工厂的单例实现
public class Elvis {
    private static final Elvis INSTANCE =  new Elvis();
    
    private Elvis () {...}
    
    public static Elvis getInstance() {return INSTANCE};
    
    public void leaveTheBuding(){...};
}
```

全部调用Elvis.getInstance会返回相同的对象引用，并且没有其他Elvis实例将会被创建。
公开调用api主要的优势是更清晰的说明这个类是单例模式，这个公开的静态参数是终态的，所以它一直会是一个对象引用，第二点优势是它很简单。
第一个优势静态工厂它可以让你灵活的改动，可以在不改动其他api的情况下考虑是否把这个类变成单例的，工厂方法会返回单个实例对象，但是它可以进行不同的返回，隔离不同线程对它的调用，第二个优势是如果你的应用需要(Item30)可以写出一个基本的单例工厂，最后一种好处是使用工厂方法可以使用supplier, 就像是Elvis::instance。

```
// readResolve方法来保护单例模式
private Object readResolve() {
    // 返回一个Elvis并且阻碍其他人
    return INSTANCE;
}  

```
 
- 第三种实现方式去声明一个单例元素枚举

```
// 单例枚举 - 首选的方式
public enum Elvis {
    INSTANCE;
    public void leaveTheBuding() {...}
}
```

这种途径和公开字段那种方式类似，但是它更加简洁，自动提供序列化机制，并且不会有多实例的困扰，这种方式虽然看起来有些不近人情，*但是单个元素枚举类型通常是实现单例模式的最好方式*。注意如果你必须要继承一个类，使用其他的枚举(那么你可以让枚举去实现接口)